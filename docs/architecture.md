# CynoGuard Server Architecture

This document describes the design of the CynoGuard API as it exists in this repository. It covers the runtime, request flow, modules, data model, scheduled work, integrations, configuration, and known gaps.

## 1. Purpose

CynoGuard Server is the backend for the CynoGuard platform. It provides:

- a bot-detection API for customer websites;
- domain-impersonation monitoring for customer brands;
- social brand-mention monitoring on X;
- tenant, project, API-key, onboarding, and dashboard APIs;
- real-time alerts over Socket.IO.

## 2. System context

```mermaid
flowchart LR
  subgraph Clients
    SDK[Client SDK on customer site]
    Console[CynoGuard Console]
    Verify[cynoguard-verify]
  end

  API[CynoGuard Server<br/>Fastify :4000]

  subgraph Data
    PG[(PostgreSQL)]
  end

  subgraph External
    FB[Firebase Auth / Admin]
    XAPI[X API]
    GEM[Google Gemini]
    RDAP[RDAP.org]
    GEO[geoip-lite]
  end

  SDK -->|x-api-key| API
  Console -->|Firebase ID token| API
  Verify -->|verification flow| API
  Console <-->|Socket.IO /ws| API
  API --> PG
  API --> FB
  API --> XAPI
  API --> GEM
  API --> RDAP
  API --> GEO
  Cron[node-cron] --> API
```

## 3. Runtime and layering

The process is started by `src/server.ts`:

1. Create a Fastify instance with logging enabled.
2. Register CORS with an explicit origin list.
3. Decorate the instance with `prisma`.
4. Register Swagger and Swagger UI (served at `/docs`).
5. Register the application and feature route plugins.
6. Listen on `0.0.0.0:4000`.
7. Attach Socket.IO to the underlying HTTP server.
8. Start the domain-monitoring cron job.
9. Start the social-monitoring scheduler.

The code is organised in layers:

| Layer | Location | Responsibility |
| --- | --- | --- |
| Bootstrap | `src/server.ts`, `src/app.ts` | Process startup, plugin registration, health checks |
| Plugins | `src/plugins` | Prisma client, Swagger, Socket.IO, domain cron |
| Routes | `src/routes` | HTTP paths, schemas, handlers |
| Middleware / hooks | `src/middleware`, `src/lib/auth-hook.ts` | API-key and Firebase authentication, protection rules |
| Services | `src/services` | Business logic and external integrations |
| Libraries | `src/lib` | Crypto, encryption, Firebase, domain similarity and TLD helpers |
| Scheduler | `src/scheduler` | Social monitoring schedule |
| Persistence | `prisma/schema.prisma` | Data model and migrations |

Route handlers are intentionally thin. They validate input through schemas and delegate to a service.

## 4. Modules

### 4.1 Bot detection

**Entry point:** `POST /api/v1/bot-detection/verify`

Request flow:

1. An `onRequest` hook (`apiKeyValidation` in `src/middleware/auth.middleware.ts`) reads `x-api-key`.
2. The key is SHA-256 hashed with `getHash` and looked up in `ApiKey`.
3. On success, `request.projectId` and `request.apiKeyId` are attached.
4. `ruleMiddleware` loads the key's `ApiKeyRule` and resolves:
   - `strictness` (`passive`, `balanced`, `aggressive`);
   - session `persistence` hours;
   - which signals are enabled;
   - whitelist entries (IP, subnet, user agent, search crawler).
5. `verifyHuman` scores the submitted browser signals:
   - starts at 100;
   - `webdriver` subtracts 70;
   - missing WebGL or canvas subtracts 30;
   - low `hardwareConcurrency` subtracts 20 when enabled;
   - headless user agent subtracts 20 when enabled.
6. The score maps to `low`, `medium`, or `high` risk and to an action: `allow`, `uncertain`, or `challenge`. Thresholds depend on strictness.
7. An `allow` result returns a signed session JWT. A `challenge` result returns a challenge context, a required word position, and a short-lived challenge JWT.
8. An `onResponse` hook persists audit data into `Detection`.

Additional endpoints:

- `POST /api/v1/verify-challenge` — checks the submitted word against the challenge JWT and records a `ChallengeAttempt`.
- `GET /api/v1/retake-challenge` — issues a replacement challenge.
- `GET /api/v1/verify-session` — validates an existing session cookie.
- `GET /api/v1/orgs/:orgId/dashboard` and `GET /api/v1/projects/:projectId/dashboard` — dashboard aggregates.

Whitelisted requests bypass scoring and are still audited.

### 4.2 Bot analytics and dashboard

Registered in `src/routes/bot-analytics/index.ts` and `src/routes/dashboard/index.ts`.

- Overview metrics, recent detections, per-key metrics, and geographic distribution.
- Protection-rule read and upsert.
- Whitelist add and remove.
- Organization project listing.
- Project-ID lookup by organization and project name (used by the console in place of localStorage).
- API-key creation, inspection, connection status, update, and revocation.
- Organization lookup by Firebase auth ID.

### 4.3 Domain impersonation monitoring

**Watchlist**

A `WatchlistEntry` belongs to a project and stores the official domain, scan interval, candidate count, similarity threshold, TLD strategy, and TLD lists.

When an entry is created, candidates are generated immediately:

1. `algorithmic generation` produces 1-character deletions, adjacent swaps, and a small homoglyph map, combined with the selected TLDs.
2. If fewer than the requested count were produced, Gemini generates additional candidates.
3. Each candidate is normalised, deduplicated, and stored in `CandidateDomain` with its source (`ALGO`, `GEMINI`, or `MANUAL`) and similarity score.

**Scanning**

`runMonitoringCycle` in `src/services/monitoring.service.ts`:

1. Loads active `WatchlistEntry` rows whose `nextRunAt` is due.
2. Loads each entry's active candidates.
3. Calls RDAP for each candidate. Requests time out after 8 seconds and are limited to 5 in flight.
4. Persists registration status and raw RDAP data on the candidate.
5. Skips candidates that are not registered.
6. Evaluates suspiciousness using the entry's TLD strategy, TLD allowlist and suspicious list, similarity score, and threshold.
7. Updates the candidate's risk level and counts suspicious findings.
8. Updates the entry's scan metadata and writes a `DomainScanLog` audit row.

**Scheduling**

`src/plugins/cron.ts` runs the domain cycle every six hours (`0 */6 * * *`).

**Alerts**

`src/services/alert.service.ts` creates `Alert` rows for suspicious domains, deduplicating by watch domain and candidate within 24 hours. New alerts are emitted over Socket.IO to the `user:<id>` room as `domain.alert.created`.

**HTTP surface**

The domain-monitoring router exposes watchlist CRUD, manual scan trigger, candidate listing and addition, findings, and scan logs under `/api/v1/orgs/:orgId/projects/:projectId/watchlist/...`.

There is also an older watch-domain and candidate surface (`/api/v1/watch-domains`, `/api/v1/watch-domains/:id/candidates`) guarded by Firebase authentication. Both surfaces exist in the codebase.

### 4.4 Social brand monitoring

**Scanning**

`src/services/social-monitoring.service.ts`:

1. Loads active `MonitoringKeyword` rows for a project.
2. Builds an X search query: quoted keywords joined with `OR`, excluding retweets and replies, restricted to English.
3. Fetches up to 100 recent posts.
4. Scores each post with a local heuristic:
   - phishing phrases add 20 each;
   - a URL adds 10;
   - a very short `@handle` adds 10;
   - the score is capped at 100 and mapped to `LOW`, `MEDIUM`, or `HIGH`.
5. Detects sentiment from positive and negative word lists.
6. Upserts `BrandMention` rows keyed by project and external post ID.
7. Writes a `ScanLog` row for every scan.

`scanAllProjects` finds every project with active keywords and scans them in sequence.

`src/scheduler/monitoring.scheduler.ts` runs this cycle every six hours.

**HTTP surface**

Under `/api/v1/projects/:projectId`:

- keywords: list, create, toggle, delete;
- mentions: list, stats, get, update;
- scan trigger.

These routes are also proxied by the console's Next.js route handlers.

There is a second, richer scorer in `src/services/risk-scoring.service.ts` (critical/high/medium keyword sets, suspicious-link patterns, obfuscation detection, excessive caps, sentiment). The live scan path does not use it. Unifying the two scorers is a sensible refactor target.

### 4.5 Authentication, onboarding, and settings

- `POST /api/auth/sync` — creates or synchronises a Firebase account.
- `GET /api/auth/user` — returns the user, organization membership, and projects for a Firebase ID token.
- `PUT /api/onboarding/sync` — persists onboarding answers.
- Settings routes expose organization and user settings.
- `authPreHandler` verifies a Firebase Bearer token, resolves the local user and organization membership, and attaches `userId`, `tenantId`, and `email` to the request.

Routes that serve tenant data use either API-key authentication or Firebase authentication. The exact guard is declared in each route registration file.

## 5. Data model

Prisma models in `prisma/schema.prisma`:

| Model | Role |
| --- | --- |
| `User` | Local user mapped to a Firebase UID |
| `Organization` | Tenant |
| `OrganizationMember` | User-to-organization membership and role |
| `Project` | Monitored property inside an organization |
| `ApiKey` | Hashed API key scoped to a project |
| `ApiKeyRule` | Strictness, persistence, enabled signals, and whitelist per key |
| `Detection` | One bot-detection result with denormalised summary fields |
| `ChallengeBank` | Challenge phrases and success/failure counters |
| `ChallengeAttempt` | Timeline of issued and answered challenges |
| `MonitoringKeyword` | Social keyword per project |
| `BrandMention` | Scanned X post with risk and sentiment |
| `ScanLog` | Social scan summary |
| `WatchlistEntry` | Official domain and scan configuration |
| `CandidateDomain` | Generated or manual lookalike domain |
| `DomainScanLog` | Domain scan summary |
| `TargetDomain` / `WatchDomain` | Older domain-monitoring models retained in the schema |
| `Alert` | Suspicious-domain alert with read state |

Enums cover roles, device types, risk levels, sentiment, scan status, TLD strategy, candidate source, alert type, and alert severity.

## 6. Scheduled work

| Schedule | Registered in | Work |
| --- | --- | --- |
| `0 */6 * * *` | `src/plugins/cron.ts` | Domain watchlist scan cycle |
| `0 */6 * * *` | `src/scheduler/monitoring.scheduler.ts` | Social keyword scan across all projects |

Both jobs run in the API process. Running more than one API instance would schedule duplicate work.

## 7. External integrations

| Integration | Used for | Configuration |
| --- | --- | --- |
| PostgreSQL | Primary data store | Prisma with the `pg` driver adapter |
| Firebase Admin | Token verification and account creation | Admin service account |
| X API | Keyword search for brand mentions | Bearer token |
| Google Gemini | Additional candidate-domain generation | `GEMINI_API_KEY` |
| RDAP.org | Domain registration checks | `RDAP_BASE_URL` override |
| geoip-lite | Country and city from IP | Local GeoIP database |
| UA Parser | Device type from user agent | Library data |
| Socket.IO | Real-time alerts | `/ws` namespace |

## 8. Configuration

### Environment variables read by the code

| Variable | Required | Notes |
| --- | --- | --- |
| `ENCRYPTION_KEY` | Yes, for encryption helpers | Must be exactly 32 characters |
| `X_BEARER_TOKEN` | Yes, for social scanning | Used by the X client |
| `GEMINI_API_KEY` | No | Without it, AI candidate generation is skipped |
| `RDAP_BASE_URL` | No | Default: `https://rdap.org/domain/` |
| `SIMILARITY_THRESHOLD` | No | Default: `0.85` |

### Deployment-specific configuration currently in source

This snapshot is not yet fully environment-driven. The following files contain deployment-specific values that must be replaced with your own before running a local or separate deployment:

- `src/plugins/prisma.ts` — PostgreSQL connection, credentials, and CA path.
- `prisma.config.ts` — the migration datasource URL.
- `src/lib/firebase.ts` — Firebase Admin project, client email, and private key.
- `src/routes/v1/bot-detection/bot-detection.handler.ts` and `src/services/global.service.ts` — the JWT signing secret.
- `src/services/social-monitoring.service.ts` — fallback X bearer token.
- `docker-compose.yml` — local development database credentials.

Do not reuse or publish these values. Moving all of them to environment variables is the highest-priority refactor for this repository.

### CORS

`src/server.ts` registers an explicit origin list plus `"*"`. Wildcard origin combined with `credentials: true` is not a valid production configuration and should be tightened.

## 9. Deployment

The GitHub Actions workflow `.github/workflows/node.js.yml` runs on pushes and pull requests to `main` and `dev`:

1. Check out the repository on a self-hosted runner.
2. Install Node 24.
3. Write `.env` from the `CYNOGUARD_SECRETS` secret and repair the Firebase private-key formatting.
4. Run `npm ci`.
5. Generate the Prisma client.
6. Build the TypeScript project.
7. Download the AWS RDS CA bundle.
8. Run `prisma migrate deploy`.
9. Start or reload the app with PM2 using `ecosystem.config.cjs`.

Local development can use `docker-compose.yml`, which starts PostgreSQL and Adminer.

## 10. Security considerations

- API keys are stored as SHA-256 hashes, and comparison uses `timingSafeEqual` in `src/lib/crypto.ts`.
- Firebase ID tokens are verified through the Admin SDK before tenant data is returned.
- Alert reads are scoped by tenant.
- The webhook-like bot endpoints are authenticated by API key, not by user session.
- The current snapshot contains hardcoded credentials and a shared JWT secret. Rotate and move them to environment variables before any public deployment.
- Socket.IO authenticates the handshake with a Firebase token and joins a per-user room.
- The rule middleware fails open on database errors. This keeps the customer site working but means a rule-store outage disables protection.

## 11. Known limitations and refactor targets

- Move all secrets and deployment configuration to environment variables; add `.env.example`.
- Remove the hardcoded fallback tokens.
- Tighten CORS and remove the wildcard entry.
- Unify the two social risk scorers.
- Remove the duplicate/legacy watch-domain and candidate surface once clients migrate.
- Fix the `/api/bot-dtection/...` route spelling or provide a compatibility alias.
- Add route-level authorisation consistently; guards are currently declared route by route.
- Add integration tests for the challenge flow, domain scan cycle, and alert deduplication. The repository currently has one unit test file and a test route.
- Ensure scheduled jobs run once when the API is horizontally scaled (for example, move cron to a dedicated worker or add a distributed lock).

## 12. Related repositories

| Repository | Role |
| --- | --- |
| [cynoguard-server](https://github.com/cynoguard/cynoguard-server) | API and monitoring engine (this repo) |
| [cynoguard-console](https://github.com/cynoguard/cynoguard-console) | Customer-facing security console |
| [cynoguard-main](https://github.com/cynoguard/cynoguard-main) | Public marketing website |
| [cynoguard-client-sdk](https://github.com/cynoguard/cynoguard-client-sdk) | Browser bot-detection snippet |
| [cynoguard-verify](https://github.com/cynoguard/cynoguard-verify) | Hosted verification surface |
| [cynoguard-dev](https://github.com/cynoguard/cynoguard-dev) | Internal development workspace |
