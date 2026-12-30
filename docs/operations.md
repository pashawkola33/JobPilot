# Operations

Telegram setup, running, internal endpoints, backups and limits. Variables are listed in [configuration](configuration.md).

## Telegram setup

Every Telegram feature works only in the owner's private chat. Set `LEGACY_TELEGRAM_USER_ID` first; channels and groups receive nothing. Docker Compose also needs one extra line to pass it into the container: see [the owner ID](configuration.md#the-owner-id).

### Create the bot

1. Open the verified `@BotFather` in Telegram. Impostor accounts with similar names exist.
2. Send `/newbot` and choose a display name and a username ending in `bot`.
3. Put the token in your local `.env` as `TELEGRAM_BOT_TOKEN`. It grants full control of the bot, so never commit it or paste it into an issue or a log.
4. Send any message to the new bot, then get your numeric user ID through a trusted setup step. In a private chat the chat ID is the same number.

### Notifications

Set `TELEGRAM_CHANNEL_ID` and `LEGACY_TELEGRAM_USER_ID` to your user ID. An excellent match is posted right away and good matches are grouped in the 09:00 digest. With a blank token or ID, delivery is off and ingestion continues.

### Review bot

Set `TELEGRAM_BOT_ENABLED=true` and `TELEGRAM_ALLOWED_CHAT_IDS` to your user ID, then recreate the application container with `docker compose up -d --force-recreate app`. Never use `docker compose down -v`, which deletes the database. Send `/start` and `/stats` to check that the bot answers.

A chat is authorized only when it is the owner's private chat and its ID is listed. Every command and button press is checked separately. Unauthorized chats get no reply.

### Tracker commands

Set `TELEGRAM_COMMANDS_ENABLED=true`, `TELEGRAM_BOT_USERNAME`, and both `TELEGRAM_ALLOWED_CHAT_ID` and `TELEGRAM_ALLOWED_USER_ID` to your user ID. Run only one polling replica. The commands are listed in [how it works](how-it-works.md#application-tracking).

### Review bot commands

`/start`, `/help`, `/matches`, `/review`, `/saved`, `/applied`, `/stats`,
`/job <id>`, `/note <id> <text|clear>`, and `/reset <id>`. Queue commands accept an
optional 1-based page (`/review 2`). `/applied` with no argument lists the applied
queue; `/applied <jobId>` records an application in the tracker.

Each vacancy card carries Open vacancy, Save, Applied, Dismiss, and Reset buttons, and
each queue page carries Next while more pages remain. Callback payloads contain only an
action letter and one numeric job or page value; no title, URL, note, token, or chat ID
is ever placed in callback data. Only canonical `https://` vacancy URLs are linked.

Triage state lives in `job_workflow_state`. A vacancy with no row is UNREVIEWED; rows
hold SAVED, APPLIED, or DISMISSED plus an optional bounded note. Queues list active
MATCH and REVIEW vacancies only, ordered UNREVIEWED first, then SAVED, then by score,
then recency, then job ID. REJECT vacancies, expired vacancies, and dismissed vacancies
never appear in the triage queues. `/note` on an untriaged vacancy also saves it,
because a note needs a workflow row to live in.

After each ingestion run the bot pushes cards for **newly persisted** MATCH vacancies
(capped by `TELEGRAM_MAX_JOBS_PER_MESSAGE`, with a single summary message beyond the
cap) and one compact REVIEW digest. Enabling the bot never replays the existing
backlog. A delivery row in `telegram_job_delivery` is written only after Telegram
confirms the send, so a successful delivery is never repeated and a failed one is
retried on the next run. A Telegram outage can never fail or roll back ingestion.

## Running with Docker Compose

```bash
cp .env.example .env
docker compose up --build
curl http://localhost:8080/health
```

Compose waits for a bounded PostgreSQL 16 health check before starting the app, binds HTTP to `127.0.0.1`, runs the app as UID/GID `10001`, drops Linux capabilities, uses a read-only root filesystem, mounts an explicit private temporary directory, and persists documents in `jobpilot-documents`. Optional Telegram, LLM, documents, and maintenance remain disabled unless explicitly enabled. Graceful shutdown stops new polling, ingestion, digest, and maintenance work; the scheduler and server have bounded termination windows.

The stale-score preview is also disabled by default. It performs one bounded, repeatable-read
comparison at application startup and logs sanitized score and queue projections without
updating any row. A separate `PREVIEW`/`WRITE` command mode is one-shot, refuses to run while
scheduled tasks are registered, and keeps write capability behind an additional default-off
gate plus exact count, fingerprint, cap and confirmation guards. See
[the zero-score diagnosis](scoring-zero-diagnosis.md#13-phase-4b3c-b--guarded-one-time-write-back)
for the architecture and operator procedure. Never store execution guards in `.env`.

Historical source-log cleanup preview is independently default-off. `PREVIEW` is a bounded,
one-shot, repeatable-read/read-only command: scheduling and Telegram must be disabled, the
operator must temporarily supply the exact complete `RUNNING` ID set, and the process exits
after logging a sanitized immutable plan and before/after database proof. A separate `WRITE`
mode needs its own capability flag, a fresh plan fingerprint and a confirmation phrase. Run it only after proving
that no ingestion is active; keep expected IDs and the optional expected count out of `.env`.
The complete safety model and production procedure are in
[the orphan diagnosis](orphaned-source-runs-diagnosis.md#phase-4b4c-a-read-only-cleanup-preview).

Stop without deleting PostgreSQL data:

```bash
docker compose down
```

## Build and test

```bash
./mvnw test      # unit tests
./mvnw verify    # also runs PostgreSQL integration tests, needs Docker
```

`mvnw` downloads Maven into the project; `MAVEN_REPO_LOCAL` or `MAVEN_USER_HOME` change where.

The Mini App needs Node.js 22. In `mini-app/`, `npm ci && npm run dev` serves it with sample data on `http://localhost:5173`, without a backend. Its checks are `npm run lint`, `npm run typecheck`, `npm run build` and `npm test` (run `npx playwright install chromium` once before the tests). See the [Mini App README](../mini-app/README.md).

## Running on the JVM

You need your own PostgreSQL 16; the Compose database publishes no host port. Point `DATABASE_URL` at it in `.env`, then:

```bash
set -a
source .env
set +a
./mvnw spring-boot:run
```

Flyway applies the schema at startup. Without source or Telegram settings the application starts, fetches no boards and sends nothing.

## Access to internal endpoints

The complete internal administrative surface is:

- `POST /internal/v1/jobs/manual-url` and `POST /internal/v1/jobs/{jobId}/analysis`;
- `POST /internal/v1/jobs/{jobId}/documents`;
- `GET /internal/v1/resumes/{id}` and `/docx` or `/pdf`;
- `GET /internal/v1/cover-notes/{id}` and `/docx` or `/pdf`;
- `PUT /internal/v1/applications/{jobId}/documents` for document selection;
- `PUT /internal/v1/applications/{jobId}/status`, `/follow-up`, and `/notes`;
- `GET /internal/v1/applications/{jobId}`, `/{jobId}/history`, and `GET /internal/v1/applications?status=...`;
- `GET /internal/v1/operations/metrics` for fixed-label runtime counters plus persisted status counts.

These endpoints and `/api/sources/**` have no authentication. They return `403` while the Mini App API or the identity API is enabled. Otherwise, keep the port on loopback or behind a trusted private network.

## Backup, restore and troubleshooting

Back up PostgreSQL and the private document volume together. Also preserve `DOCUMENT_CONTACT_CACHE_HMAC_KEY` in a secure secret backup; it is required to reproduce contact-dependent cache identity. A consistent restore must pair database artifact metadata with the same document-volume snapshot. After restore, keep documents disabled until storage is mounted and `/health` reports it ready; metadata without files is rejected, files without metadata remain inaccessible and become cleanup candidates only after the configured grace period. Restoring with a different HMAC key is safe but deliberately causes new document cache identities.

If startup fails, check PostgreSQL health, Flyway validation, and fail-closed configuration for whichever optional integration was enabled. If document generation reports an invalid artifact, verify private-volume ownership/writability and restore consistency; do not edit stored hashes or paths. If Telegram stops advancing, inspect sanitized update IDs, retry/dead-letter counters, and ensure exactly one active poller. If analysis falls back, inspect only the typed failure category and budget counters; prompts/provider bodies are intentionally unavailable.

## Security boundaries

- Secrets and generated personal documents are ignored by Git.
- Tokens are read only from environment variables and are not logged.
- LLM prompts and raw provider responses are neither logged nor persisted; accounting stores sanitized metadata only.
- Runtime document contacts are injected only into private final artifacts; previews, audit content, hashes of canonical models, provider requests, and logs exclude them.
- Private document paths are server-generated, relative, symlink-checked, size-bounded, structurally validated, and Git-ignored.
- Remote calls have connection/read timeouts, manual bounded redirects, response content-type validation, streaming byte limits, and transient retries.
- Only expected public Greenhouse, Lever, Ashby, Recruitee, SmartRecruiters, and Telegram API hosts are queried; every redirect remains within its original provider family and is revalidated. SmartRecruiters permits only the exact `api.smartrecruiters.com` request host, not a wildcard subdomain family.
- Manual URL fetches allow only `http`/`https`, reject credentials, validate every original and redirected hostname through DNS, and block loopback, private, link-local, multicast, unspecified, reserved, benchmarking, and cloud-metadata destinations. IPv4 destinations embedded in 6to4, Teredo, NAT64, IPv4-compatible, or IPv4-mapped IPv6 addresses are decoded and checked by the same IPv4 policy.
- Manual fetches send only fixed `Accept` and `User-Agent` headers (never cookies, authorization, provider tokens, or user-supplied headers) and accept only bounded HTML, XHTML, text, or JSON responses.
- Only public LinkedIn guest detail/search markup is parsed; protected portals are not scraped, and CAPTCHAs, authentication, robots controls, and rate limits are never bypassed.
- JobPilot discovers and ranks vacancies only. Every application remains a deliberate manual action.
- Internal HTTP endpoints have no authentication and require loopback or a trusted network boundary.
- LLM budgets and document contact details are global, not per account.
- Back up PostgreSQL, private document storage, and the document contact HMAC key with restore consistency.

## Limitations

- External provider calls use the JDK HTTP client with redirects disabled by default and a bounded, validated redirect loop.
- Manual ingestion supports known ATS links, schema.org `JobPosting`, and confidently identified public job metadata; arbitrary company-page scraping, Jooble, and RSS adapters are not implemented.
- Telegram command polling is single-instance only; webhooks and distributed poller coordination are not implemented.
- Maintenance has safe database locking but no distributed scheduler lease; prefer one active maintenance replica.
- Optional LLM analysis supports one documented Responses-compatible provider adapter; it is disabled by default and deterministic analysis remains available.
- LLM delivery is at-most-one active caller per cache key under normal database operation, not exactly-once provider delivery; a crash after provider acceptance can leave only conservative abandoned-reservation accounting.
- Document generation supports the committed profile's verified student/project truth model; it does not model unverified employment history or arbitrary résumé section templates.
- ATS-friendly output is deliberately conservative, but no universal ATS parsing/format-compatibility guarantee is possible.
- Strict schemas and fact validation reduce unsupported LLM selections but cannot guarantee perfect hallucination prevention; human review remains mandatory.
- JobPilot never submits applications, uploads documents to employers, contacts recruiters, or answers screening questions.
- The optional Crawlee + CloakBrowser browser-rendering fallback (`scraper-worker`) is disabled by default and is used only for an explicitly safe public JS-required case; deterministic Java extraction always runs first. It supports bounded public LinkedIn guest detail/search extraction but performs no CAPTCHA/challenge bypass, login automation, pagination queue, or protected-portal scraping.
- CloakBrowser is an optional third-party stealth-Chromium dependency; its Chromium binary is downloaded from the vendor at image-build time and is never committed. Review CloakBrowser's license and Chromium redistribution terms before production use. The full `playwright` package is not installed (only `playwright-core`).
- There are no Romanian-specific source adapters.
- Accounts for invited users are off by default. Document contacts and LLM budgets are not per user.
- The standard Java HTTP client performs its own connection-time DNS lookup after policy validation, leaving a narrow DNS-rebinding race; production deployments should also block private and metadata ranges at the network layer.
- PostgreSQL Testcontainers integration tests require a working Docker environment.
- Board-wide APIs are filtered after retrieval; configure only permitted boards and respect provider policies.
