# Architecture

SkillCheck has two apps in this repository, built around the same interview panel and the same privacy guard.

- **Platform** (repository root): portals for jobseekers, companies and the City of Espoo. Events, bookings, skill checks, results, decisions and the audit log.
- **Demo** (`demo/`): a short story of how it works, a live skill check and finished results, for judges and visitors.

## 1. System, as it ran during Junction 2026

One GPU server in Finland ran everything except the database and Gemini. Only Caddy was open to the internet.

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#ffffff','primaryTextColor':'#0b1b33','primaryBorderColor':'#003580','secondaryColor':'#dce8f8','tertiaryColor':'#f3f7fd','lineColor':'#4478c8','edgeLabelBackground':'#dce8f8','clusterBkg':'#f3f7fd','clusterBorder':'#003580','titleColor':'#003580','actorBkg':'#003580','actorBorder':'#001a40','actorTextColor':'#ffffff','actorLineColor':'#4478c8','signalColor':'#4478c8','signalTextColor':'#4478c8','labelBoxBkgColor':'#dce8f8','labelBoxBorderColor':'#003580','labelTextColor':'#0b1b33','loopTextColor':'#4478c8','sequenceNumberColor':'#ffffff','attributeBackgroundColorOdd':'#ffffff','attributeBackgroundColorEven':'#f3f7fd'}}}%%
flowchart TB
  B["Browser<br/>jobseeker, company, City staff"]

  subgraph FI["Finland"]
    subgraph VM["Verda server, one A100 80 GB, Docker Compose"]
      CADDY["Caddy<br/>HTTPS and routing"]
      APP["Platform<br/>Next.js 16, three portals, API"]
      PANEL["Interview panel<br/>Rust service"]
      DEMO["Demo<br/>Rust server, SvelteKit"]
      GEMMA["Gemma 4 26B on vLLM<br/>privacy guard"]
      WHISPER["Whisper large-v3-turbo on vLLM<br/>speech to text"]
      FILES[("JSON files<br/>demo interviews")]
    end
    PG[("Aiven PostgreSQL<br/>accounts, bookings, answers,<br/>decisions, audit log")]
  end

  subgraph GOOGLE["Google cloud"]
    GEMINI["Gemini 4<br/>Hydrogen, Argon, Carbon"]
  end

  B -->|HTTPS| CADDY
  CADDY -->|"/en, /fi, /sv and platform API"| APP
  CADDY -->|"front page and demo API"| DEMO
  APP -->|audio| WHISPER
  APP -->|raw answer| GEMMA
  APP -->|pseudonymised answer| PANEL
  APP --> PG
  PANEL --> PG
  DEMO -->|raw answer| GEMMA
  DEMO --> FILES
  PANEL -->|pseudonymised text only| GEMINI
  DEMO -->|pseudonymised text only| GEMINI

  classDef people fill:#dce8f8,stroke:#003580,color:#0b1b33
  classDef ours fill:#ffffff,stroke:#003580,color:#0b1b33
  classDef guard fill:#001a40,stroke:#001a40,color:#ffffff
  classDef gemini fill:#003580,stroke:#001a40,color:#ffffff
  classDef store fill:#f3f4f6,stroke:#5b6577,color:#0b1b33
  class B people
  class CADDY,APP,PANEL,DEMO,WHISPER ours
  class GEMMA guard
  class GEMINI gemini
  class PG,FILES store
```

Raw answers stay on servers in Finland. Gemini only ever reads answers after the privacy guard.

## 2. One answer, step by step

This is the platform. The demo works the same way, but with text only and JSON files in place of the database.

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#ffffff','primaryTextColor':'#0b1b33','primaryBorderColor':'#003580','secondaryColor':'#dce8f8','tertiaryColor':'#f3f7fd','lineColor':'#4478c8','edgeLabelBackground':'#dce8f8','clusterBkg':'#f3f7fd','clusterBorder':'#003580','titleColor':'#003580','actorBkg':'#003580','actorBorder':'#001a40','actorTextColor':'#ffffff','actorLineColor':'#4478c8','signalColor':'#4478c8','signalTextColor':'#4478c8','labelBoxBkgColor':'#dce8f8','labelBoxBorderColor':'#003580','labelTextColor':'#0b1b33','loopTextColor':'#4478c8','sequenceNumberColor':'#ffffff','attributeBackgroundColorOdd':'#ffffff','attributeBackgroundColorEven':'#f3f7fd'}}}%%
sequenceDiagram
  autonumber
  participant J as Jobseeker
  participant A as Platform
  participant W as Whisper
  participant G as Gemma 4
  participant P as Panel service
  participant M as Three Gemini 4 models
  participant D as PostgreSQL

  J->>A: Answer by voice or text
  A->>A: Check computer, person and time slot
  opt Voice
    A->>W: Audio
    W-->>A: Text in Finnish, Swedish or English
    A-->>J: Show the text so it can be corrected
    J->>A: Send the corrected text
  end
  A->>A: Patterns remove emails, phones and links
  A->>G: Remaining text
  G-->>A: Text with tags such as [NAME]
  A->>P: Pseudonymised answer only
  par At the same time
    P->>M: Hydrogen, job knowledge
    P->>M: Argon, reasoning
    P->>M: Carbon, real experience
  end
  M-->>P: Three private notes
  P->>M: Lead model reads all notes
  M-->>P: Next question, or finish
  P->>D: Save the panel notes
  P-->>A: Next question
  A->>D: Save raw and pseudonymised answer
  A-->>J: Next question
```

## 3. From the last answer to a decision

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#ffffff','primaryTextColor':'#0b1b33','primaryBorderColor':'#003580','secondaryColor':'#dce8f8','tertiaryColor':'#f3f7fd','lineColor':'#4478c8','edgeLabelBackground':'#dce8f8','clusterBkg':'#f3f7fd','clusterBorder':'#003580','titleColor':'#003580','actorBkg':'#003580','actorBorder':'#001a40','actorTextColor':'#ffffff','actorLineColor':'#4478c8','signalColor':'#4478c8','signalTextColor':'#4478c8','labelBoxBkgColor':'#dce8f8','labelBoxBorderColor':'#003580','labelTextColor':'#0b1b33','loopTextColor':'#4478c8','sequenceNumberColor':'#ffffff','attributeBackgroundColorOdd':'#ffffff','attributeBackgroundColorEven':'#f3f7fd'}}}%%
flowchart TB
  END["Interview ends"] --> V1["Hydrogen verdict"] & V2["Argon verdict"] & V3["Carbon verdict"]
  END --> REP["Evidence report<br/>score and quotes per skill"]
  REP --> Q{"Quote found in<br/>the answers?"}
  Q -->|No| DROP["Dropped by code"]
  Q -->|Yes| RES["Result"]
  V1 & V2 & V3 --> AG["Agreement becomes<br/>the confidence"]
  AG --> RES
  RES --> SPLIT{"Do the models<br/>disagree?"}
  SPLIT -->|Yes| CITY["City staff<br/>review first"]
  SPLIT -->|No| CO["Company sees alias,<br/>scores and quotes"]
  CITY --> CO
  CO --> DEC{"Company decides"}
  DEC -->|Invite| MEET["Sit-down at the event"]
  DEC -->|Not now| LOG["Recorded, no automatic rejection"]
  CITY & DEC -.-> AUDIT[("Append-only audit log")]

  classDef people fill:#dce8f8,stroke:#003580,color:#0b1b33
  classDef ours fill:#ffffff,stroke:#003580,color:#0b1b33
  classDef guard fill:#001a40,stroke:#001a40,color:#ffffff
  classDef gemini fill:#003580,stroke:#001a40,color:#ffffff
  classDef store fill:#f3f4f6,stroke:#5b6577,color:#0b1b33
  class END,REP,Q,DROP,RES,AG,SPLIT ours
  class V1,V2,V3 gemini
  class CITY,CO,DEC,MEET,LOG people
  class AUDIT store
```

The AI gathers evidence. People decide. Nothing is accepted or rejected automatically.

## 4. Who can see what

| | Raw answer | Pseudonymised answer | Name and contact |
|---|---|---|---|
| Jobseeker | Yes | In their data download | Yes |
| City staff | No | Yes | With a recorded reason |
| Company | No | Yes | Contact only with consent |
| Gemini | No | Yes | No |

## 5. The panel

| Model | Role |
|---|---|
| Gemini 4 Hydrogen | Lead interviewer, job knowledge |
| Gemini 4 Argon | Problem solving, how the candidate reasons |
| Gemini 4 Carbon | Authenticity, real experience |

After every answer each model writes a private note and proposes a question. One of them asks the next question. The interview ends when the panel can assess every skill, within a set limit of questions. Agreement between the three becomes the confidence. A split panel suggests a human review.

## 6. Where things are

| Area | Where |
|---|---|
| Platform pages and portals | `src/app/[lang]` |
| Business rules | `src/lib/services` |
| Privacy guard, speech, panel client | `src/lib/ai` |
| Database tables | `src/db/schema.ts` and [DATABASE.md](DATABASE.md) |
| Interview panel service | `panel/` and [PANEL_API.md](PANEL_API.md) |
| Demo server and front end | `demo/` and [demo/SERVER_API.md](../demo/SERVER_API.md) |
| Servers and deploy | `infra/` |
| Decisions and research | [DECISIONS.md](DECISIONS.md), [RESEARCH.md](RESEARCH.md) |
