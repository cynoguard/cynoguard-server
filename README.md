# CynoGuard Server

The central API and background monitoring engine for [CynoGuard](https://cynoguard.com), a security platform for small and mid-sized businesses.

CynoGuard helps a company watch its own name online: it detects suspicious lookalike domains, analyses bot traffic on its websites, and tracks brand mentions and phishing signals on X (Twitter).

## What this repository does

- **Bot detection API** — verifies browser sessions with a lightweight scoring model, issues challenges when risk is elevated, and records every detection.
- **Domain impersonation monitoring** — generates likely typo and lookalike domains for a watchlist entry, checks registration status through RDAP, and raises alerts.
- **Social brand monitoring** — scans X for configured keywords, scores posts for risk and sentiment, and stores mentions for review.
- **Tenant and dashboard APIs** — users, organizations, projects, API keys, onboarding, and settings.
- **Scheduled work** — domain and social monitoring cycles every six hours, with real-time alerts over Socket.IO.

## Architecture

```mermaid
flowchart LR
  SDK[Client SDK / customer site] -->|API key| API[CynoGuard Server]
  Console[CynoGuard Console] -->|Firebase ID token| API
  API --> DB[(PostgreSQL)]
  API --> FB[Firebase Auth / Admin]
  API --> X[X API]
  API --> GM[Gemini API]
  API --> RDAP[RDAP.org]
  API -->|Socket.IO /ws| Console
  Cron[node-cron] --> API
```

See [docs/architecture.md](docs/architecture.md) for the full design, request flows, data model, and configuration.

## Tech stack

| Area | Choice |
| --- | --- |
| Runtime | Node.js, TypeScript (ESM) |
| Framework | Fastify 5 |
| Database | PostgreSQL through Prisma 7 (driver adapters) |
| Auth | Firebase Auth / Firebase Admin, API keys, JWT |
| Realtime | Socket.IO |
| Scheduling | node-cron |
| External services | X API, Google Gemini, RDAP.org, GeoIP, UA Parser |
| API docs | Swagger UI at `/docs` |
| Process manager | PM2 |

## Quick start

Requirements: Node.js 20 or newer (CI uses Node 24), npm, and PostgreSQL.

```bash
git clone https://github.com/cynoguard/cynoguard-server.git
cd cynoguard-server
npm install
npm run dev
```

The API listens on `http://localhost:4000`; Swagger UI is served at `http://localhost:4000/docs`.

> **Do not connect a local checkout to production.** This snapshot still contains deployment-specific database and Firebase configuration in source. Read [Configuration](docs/architecture.md#8-configuration) and replace those values with your own before starting the server.

### Environment variables

The code reads these variables from the environment:

| Variable | Required | Purpose |
| --- | --- | --- |
| `ENCRYPTION_KEY` | Yes, for encryption helpers | Exactly 32 characters; used by `src/lib/encryption.ts` |
| `X_BEARER_TOKEN` | Yes, for social scanning | Bearer token for the X API |
| `GEMINI_API_KEY` | No | Enables AI-generated candidate domains; generation is skipped without it |
| `RDAP_BASE_URL` | No | Defaults to `https://rdap.org/domain/` |
| `SIMILARITY_THRESHOLD` | No | Defaults to `0.85` |

Database and Firebase credentials are not yet read from the environment in this snapshot. See [Configuration](docs/architecture.md#8-configuration).

### Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start with `tsx watch` |
| `npm run build` | Compile TypeScript to `dist/` |
| `npm start` | Run `dist/server.js` |
| `npm test` | Run the Jest suite |
| `npm run generate` | Regenerate the Prisma client |
| `npm run db:seed` | Seed development data |

## Project layout

```text
src/
  server.ts              app bootstrap, plugins, route registration
  app.ts                 health and database health endpoints
  plugins/               Prisma, Swagger, Socket.IO, cron
  middleware/            API-key auth, protection rules
  routes/                route registration and handlers
    v1/                  bot detection, domain, social, alerts, candidates
  services/              business logic and integrations
  lib/                   crypto, encryption, Firebase, domain helpers
  scheduler/             social monitoring schedule
prisma/
  schema.prisma          data model
  migrations/            database migrations
```

## Documentation

- [Architecture](docs/architecture.md)
- [Contributing](CONTRIBUTING.md)
- [License](LICENSE)

## Related repositories

| Repository | Role |
| --- | --- |
| [cynoguard-server](https://github.com/cynoguard/cynoguard-server) | API and monitoring engine (this repo) |
| [cynoguard-console](https://github.com/cynoguard/cynoguard-console) | Customer-facing security console |
| [cynoguard-main](https://github.com/cynoguard/cynoguard-main) | Public marketing website |
| [cynoguard-client-sdk](https://github.com/cynoguard/cynoguard-client-sdk) | Browser bot-detection snippet |
| [cynoguard-verify](https://github.com/cynoguard/cynoguard-verify) | Hosted verification surface |
| [cynoguard-dev](https://github.com/cynoguard/cynoguard-dev) | Internal development workspace |

## License

[MIT](LICENSE) © CynoGuard
