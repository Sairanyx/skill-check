# Servers

How SkillCheck ran during Junction 2026. The servers are switched off now. Use this to host it again.

| Part | What ran there |
|---|---|
| **GPU server** (Verda A100 80GB, Finland) | Gemma, Whisper, the platform, the panel, the demo and Caddy for HTTPS, all in Docker Compose |
| **PostgreSQL** (Aiven, Finland) | The platform database |

| Service | What it does | Reachable from |
|---|---|---|
| `gemma` | Gemma 4 26B-A4B-it on vLLM: the privacy guard | The server only, port 8000 |
| `whisper` | Whisper large-v3-turbo on vLLM: speech to text in Finnish, Swedish and English | The server only, port 8002 |
| `app` | The Next.js platform | Docker network |
| `panel` | The interview panel for the platform | Docker network |
| `demo` | The demo server and front end | Docker network |
| `caddy` | HTTPS with automatic certificates | Internet, ports 80 and 443 |

## Set up a server

You need a Linux server with an NVIDIA GPU (80 GB was enough for both models), Docker with the NVIDIA runtime, and a domain that points to it.

```bash
ufw allow 22/tcp && ufw allow 80/tcp && ufw allow 443/tcp && ufw --force enable
mkdir -p /opt/skill-check
(umask 077 && nano /opt/skill-check/.env)
```

The `.env` file on the server needs `VLLM_API_KEY`, `DATABASE_URL`, `BETTER_AUTH_SECRET`, `BETTER_AUTH_URL`, `GEMINI_API_KEY`, `PANEL_URL=http://panel:8010`, `PANEL_API_KEY`, `SITE_HOST` and `REDIRECT_HOSTS`. See [.env.example](../.env.example).

## Deploy

Only committed code is shipped.

```bash
export SKILLCHECK_SERVER=root@your-server
./infra/deploy.sh
```

The script builds and starts the apps. The first start also downloads the models (about 25 GB) when `gemma` and `whisper` come up.

## Develop against the models

```bash
export SKILLCHECK_SERVER=root@your-server
./infra/tunnel.sh             # Gemma on localhost:8001, Whisper on localhost:8003
npm run dev -- -p 3100
```

## Good to know

| Task | How |
|---|---|
| **Change a secret** | Edit `.env` on the server, then `docker compose up -d --force-recreate app panel demo` |
| **Change a model** | Edit `infra/docker-compose.yml`, then `docker compose up -d gemma` |
| **Gemma is down** | New answers are refused, so nothing reaches Gemini without the privacy guard |
| **Logs** | `docker compose logs app --since 1h`. Answers are not written to the logs |
| **Audit log** | City portal, or the `audit_events` table |
