<p align="center">
  <img src="public/logo.svg" alt="SkillCheck" height="52">
</p>

<p align="center"><b>No CV. No cover letter. Just talk about your skills.</b><br>
Fair, supervised skill checks for recruitment events.</p>

<p align="center">
  <a href="https://github.com/Sairanyx/skill-check/actions/workflows/ci.yml"><img src="https://github.com/Sairanyx/skill-check/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-003580" alt="MIT license"></a>
  <img src="https://img.shields.io/badge/built%20at-Junction%202026-003580" alt="Built at Junction 2026">
</p>

![A finished skill check: the score, the recommendation and the verdicts of three AI models](docs/assets/screenshots/result.png)

> **A hackathon project.** Two people built SkillCheck in one weekend at [Junction 2026](https://www.hackjunction.com) (13 to 15 November) for the City of Espoo challenge "Rethinking Recruitment". It ran on rented cloud GPUs that are now switched off, so there is no live site. All people and companies in it are synthetic.

## The problem

City recruitment events bring hundreds of jobseekers and dozens of companies together. CVs are now often written by AI and read by AI, so companies cannot see who can do the job.

## The idea

Before the event, each jobseeker talks through one real task from a company on a supervised computer, like the EXAM rooms Finnish universities use. Companies then meet the people who showed the skills.

1. **A company describes a real task**, not a job ad.
2. **The jobseeker talks it through** in an EXAM room, by voice or text, in Finnish, Swedish or English.
3. **Gemma 4 removes personal details** such as name, age, employer and origin.
4. **Three Gemini 4 models interview and score** only the skills. Every score needs a quote from the candidate, and code checks that the quote is real.
5. **People decide.** The company sees an alias and the evidence, and chooses whom to meet.

```mermaid
flowchart LR
  A["Answer"] --> G["Gemma 4 removes<br/>personal details"]
  G --> P["Three Gemini 4 models<br/>interview and score"]
  P --> R["Result with<br/>checked quotes"]
  R --> H{"People decide"}
  H --> S["Sit-down at<br/>the event"]
```

## What it looks like

| The jobseeker starts a skill check | Personal details are removed first |
|---|---|
| ![EXAM room start page with a choice of jobs](docs/assets/screenshots/exam-room.png) | ![An answer before and after the privacy guard](docs/assets/screenshots/privacy-guard.png) |

**The company sees an alias and the evidence, never a name**

![Company view of a candidate with match, level, confidence and panel verdicts](docs/assets/screenshots/company-view.png)

## How it is built

| Part | What it does | Built with |
|---|---|---|
| [`src/`](src) | **Platform.** Portals for jobseekers, companies and the City: events, bookings, skill checks, decisions, audit log | Next.js 16, TypeScript, Tailwind CSS, Drizzle, PostgreSQL |
| [`panel/`](panel) | **Interview panel.** The three-model interview service behind the platform | Rust, axum |
| [`demo/`](demo) | **Demo.** A standalone app with the story, a live skill check and sample results | Rust, axum, SvelteKit |
| [`infra/`](infra) | **Servers.** Model serving, HTTPS and deploy | Docker Compose, vLLM, Caddy |

| AI job | Model | Where it ran |
|---|---|---|
| Privacy guard | Gemma 4 26B-A4B-it | Verda GPU server, Finland |
| Interview and scoring | Gemini 4 Hydrogen, Argon and Carbon | Google, pseudonymised text only |
| Speech to text | Whisper large-v3-turbo | Verda GPU server, Finland |

## How the implementation works

**Privacy guard.** Two layers. Fixed patterns remove emails, phone numbers and links. Gemma 4 then replaces names, employers, schools, places, origin, revealing years and other protected details with tags like `[NAME]`. If Gemma is configured but does not answer, the message is refused, so nothing reaches Gemini unredacted.

**Interview panel.** After every answer all three Gemini models write a private note at the same time: how they read the answer, what to ask next and how ready they are to score. One of them then asks the next question. The interview never runs past 30 messages. In the demo version it ends when the panel reaches 85 out of 100 readiness after at least three real answers.

| Gemini 4 model | Looks at | Weight in the demo |
|---|---|---|
| Carbon | Real experience | 1.5 |
| Hydrogen | Job knowledge | 1 |
| Argon | Reasoning | 1 |

**Hard to fool.** Clarifying questions are free, because asking well is a skill. Stalling and fishing for answers use up a limited budget.

**Checked evidence.** Each model gives its verdict on its own. A quote that is not found in the candidate's answers is dropped by code, not by another prompt.

**Supervised computers.** On the platform a skill check opens only on an enrolled computer, for the person who booked it, during their 30-minute slot.

**Audit log.** PostgreSQL triggers reject every update, delete and truncate on the audit and decision tables.

## Responsible by design

- **No automated decisions about people.** The AI gathers evidence. When the three models disagree, City staff look first.
- **Less room for bias.** Personal details are removed before scoring. Accent and grammar do not count.
- **Private.** Raw answers stay on servers in Finland. Contact details are shared only with consent.
- **Traceable.** Decisions and access to personal data go to an append-only audit log.

Each choice is explained with research, pros and cons in the [decision log](docs/DECISIONS.md).

## Run it locally

The code is here mainly to read. The demo can still run on its own with Docker and a Gemini API key that has access to the Gemini 4 models:

```bash
docker build -t skillcheck-demo demo
docker run --rm -p 8020:8020 -e GEMINI_API_KEY=your-key skillcheck-demo   # http://localhost:8020
```

Without a Gemma server only the pattern layer of the privacy guard runs, so do not enter real personal details.

<details>
<summary>Run the full platform</summary>

You need Node.js 22 and PostgreSQL. Skill checks also need the model servers and the panel, see [infra/README.md](infra/README.md).

```bash
cp .env.example .env.local
npm install
npm run db:push && npm run db:audit
npm run db:seed && npm run db:demo
npm run dev -- -p 3100
```

</details>

## Limits

This is a prototype. Scoring was tested only with synthetic answers, never with real jobseekers. A real pilot would need a fairness test with consented answers, a data processing agreement for Gemini and a security review.

## Documentation

| | |
|---|---|
| [Challenge](docs/CHALLENGE.md) | The Espoo challenge and how SkillCheck answers it |
| [Architecture](docs/ARCHITECTURE.md) | The system, one skill check and who decides, as diagrams |
| [Decisions](docs/DECISIONS.md) | Design choices with research, pros and cons |
| [Research](docs/RESEARCH.md) | Facts and sources |
| [Database](docs/DATABASE.md) | Every table and how personal data is protected |
| [Panel API](docs/PANEL_API.md) and [Demo API](demo/SERVER_API.md) | The two interview services |

## Team

Team SkillCheck: **Eduard Rednic** ([@Sairanyx](https://github.com/Sairanyx)) and **Chris Petaroudis**.

## License

The code is under the [MIT license](LICENSE). The City of Espoo name and logo belong to the City of Espoo and are not covered by it. SkillCheck is not an official City of Espoo service.
