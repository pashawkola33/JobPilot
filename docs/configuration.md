# Configuration

Copy the example and edit your copy:

```bash
cp .env.example .env
```

## The owner ID

The review bot, tracker commands, Telegram notifications, the Mini App and the identity API all belong to one owner, identified by `LEGACY_TELEGRAM_USER_ID`. If you enable the bot, commands, Mini App or identity API without it, startup fails. Notifications are sent only when `TELEGRAM_CHANNEL_ID` equals it.

`.env.example` does not list this variable, and neither Compose file passes it into the container. With Docker Compose, add it under `services.app.environment`:

```yaml
LEGACY_TELEGRAM_USER_ID: ${LEGACY_TELEGRAM_USER_ID:-}
```

## What Docker Compose forwards

The container sees only the variables listed in the Compose file. `docker-compose.yml` does not list `LEGACY_TELEGRAM_USER_ID`, the `IDENTITY_*` and `MINI_APP_*` settings, the `JOBPILOT_TARGET_*`, `JOBPILOT_ACCEPT_*`, `JOBPILOT_INCLUDE_ILFOV` and `JOBPILOT_REJECT_UNKNOWN_REMOTE_SCOPE` eligibility settings, or `DOCUMENT_CONCURRENT_COMPLETION_TIMEOUT`. Setting them in `.env` has no effect until you add them there. `docker-compose.prod.yml` does forward `MINI_APP_*`.

## Variables

Important variables:

| Variable | Required | Purpose |
|---|---:|---|
| `POSTGRES_DB` | Docker default provided | PostgreSQL database |
| `POSTGRES_USER` | Docker default provided | PostgreSQL user |
| `POSTGRES_PASSWORD` | Production: yes | PostgreSQL password |
| `DATABASE_URL` | Local JVM: yes | JDBC PostgreSQL URL |
| `JOBPILOT_VERSION` | No | Safe health build version token; default `unknown` |
| `BUILD_COMMIT` | No | Safe health commit token; default `unknown` |
| `JOBPILOT_SCORE_RESCORE_PREVIEW_ENABLED` | No | Runs one read-only stale-score preview at startup; default `false` |
| `JOBPILOT_SCORE_RESCORE_PREVIEW_MAX_JOBS` | No | Preview cap, `1`–`1000`; default `250` |
| `JOBPILOT_SCORE_RESCORE_COMMAND_MODE` | No | Dedicated one-shot mode: `OFF`, `PREVIEW`, or `WRITE`; default `OFF` |
| `JOBPILOT_SCORE_RESCORE_WRITE_ENABLED` | No | Independent write capability gate; default `false` |
| `JOBPILOT_SCORE_RESCORE_EXPECTED_CHANGED_COUNT` | Write only | Fresh plan's exact changed-row count; no default |
| `JOBPILOT_SCORE_RESCORE_EXPECTED_PLAN_FINGERPRINT` | Write only | Fresh plan's exact SHA-256 fingerprint; no default |
| `JOBPILOT_SCORE_RESCORE_MAX_JOBS` | One-shot command | Explicit inspection/write ceiling, `1`–`1000`; no default |
| `JOBPILOT_SCORE_RESCORE_CONFIRMATION` | Write only | Exact one-time confirmation phrase documented in the operator procedure; no default |
| `JOBPILOT_SOURCE_LOG_CLEANUP_MODE` | No | Dedicated historical source-log command: `OFF`, `PREVIEW`, or guarded `WRITE`; default `OFF` |
| `JOBPILOT_SOURCE_LOG_CLEANUP_WRITE_ENABLED` | No | Independent write capability gate; default `false` |
| `JOBPILOT_SOURCE_LOG_CLEANUP_MINIMUM_AGE` | One-shot command | Minimum candidate age; default `6h` |
| `JOBPILOT_SOURCE_LOG_CLEANUP_MAX_CANDIDATES` | One-shot command | Candidate ceiling, `1`–`100` hard maximum; default `20` |
| `JOBPILOT_SOURCE_LOG_CLEANUP_EXPECTED_RUNNING_IDS` | One-shot command | Exact comma-separated complete `RUNNING` ID set; no default and never persist it in `.env` |
| `JOBPILOT_SOURCE_LOG_CLEANUP_EXPECTED_RUNNING_COUNT` | One-shot command | Exact complete `RUNNING` count; write requires the approved count; no default |
| `JOBPILOT_SOURCE_LOG_CLEANUP_EXPECTED_PLAN_FINGERPRINT` | Write only | Fresh preview plan's exact SHA-256 fingerprint; no default |
| `JOBPILOT_SOURCE_LOG_CLEANUP_CONFIRMATION` | Write only | Exact one-time phrase `RECONCILE_HISTORICAL_SOURCE_LOG_ORPHANS_ONCE`; no default |
| `JOBPILOT_SCHEDULING_ENABLED` | No | Registers ingestion, digest, Telegram-polling and maintenance schedules; default `true`; must be `false` for one-shot rescore commands |
| `GREENHOUSE_BOARD_TOKENS` | At least one source | Comma-separated Greenhouse board tokens |
| `LEVER_COMPANY_IDS` | At least one source | Comma-separated Lever company identifiers |
| `ASHBY_BOARD_NAMES` | At least one source | Comma-separated Ashby board names |
| `RECRUITEE_COMPANY_IDS` | At least one source | Comma-separated Recruitee company identifiers |
| `SMARTRECRUITERS_COMPANY_IDENTIFIERS` | No; empty unless set | Comma-separated SmartRecruiters company identifiers, maximum 100 |
| `WORKDAY_CAREER_SITES` | No; empty unless set | Comma-separated Workday career sites as `tenant:shard:careerSite`, maximum 25. Empty disables the provider entirely |
| `TELEGRAM_BOT_TOKEN` | Notifications only | BotFather token; never commit it |
| `TELEGRAM_CHANNEL_ID` | Notifications only | Target channel ID, usually beginning with `-100` |
| `TELEGRAM_BOT_USERNAME` | Commands: yes | Bot username, with or without leading `@`; used locally for command addressing |
| `TELEGRAM_COMMANDS_ENABLED` | No | Enables long polling; default `false` |
| `TELEGRAM_ALLOWED_CHAT_ID` | Commands: yes | Explicit authorized numeric chat ID |
| `TELEGRAM_ALLOWED_USER_ID` | Commands: yes | Explicit authorized numeric sender/user ID |
| `TELEGRAM_POLL_TIMEOUT` | No | Bounded long-poll timeout; default `15s`. Must stay below `jobpilot.http.response-timeout` (20s) |
| `TELEGRAM_POLL_DELAY` | No | Delay between local polls; default `2s` |
| `TELEGRAM_POLL_LIMIT` | No | Updates per request, `1`–`100`; default `50` |
| `TELEGRAM_MAX_UPDATE_FAILURES` | No | Attempts before dead-lettering; default `3` |
| `TELEGRAM_DISCARD_PENDING_ON_FIRST_START` | No | Drain old backlog on first start; default `true` |
| `TELEGRAM_BOT_ENABLED` | Review bot only | Enables the private review bot; default `false` |
| `TELEGRAM_ALLOWED_CHAT_IDS` | Review bot: yes | Comma-separated numeric private chat IDs; no default |
| `TELEGRAM_MATCH_NOTIFICATIONS_ENABLED` | No | Push new MATCH cards after ingestion; default `true` |
| `TELEGRAM_REVIEW_DIGEST_ENABLED` | No | Push one REVIEW digest after ingestion; default `true` |
| `TELEGRAM_MAX_JOBS_PER_MESSAGE` | No | Queue page size and notification cap, `1`-`10`; default `5` |
| `TELEGRAM_MAX_NOTE_LENGTH` | No | Maximum review note length, `1`-`1000`; default `500` |
| `TELEGRAM_POLLING_TIMEOUT_SECONDS` | No | Whole-second form of `TELEGRAM_POLL_TIMEOUT`; default `15` |
| `JOB_FETCH_CRON` | No | Default `0 0 */6 * * *` |
| `DAILY_DIGEST_CRON` | No | Default `0 0 9 * * *` |
| `STALE_DAYS` | No | Default `30` |
| `MANUAL_URL_CONNECT_TIMEOUT` | No | Manual fetch connection timeout; default `5s` |
| `MANUAL_URL_RESPONSE_TIMEOUT` | No | Manual fetch response timeout; default `15s` |
| `MANUAL_URL_MAX_REDIRECTS` | No | Validated redirect limit; default `3` |
| `MANUAL_URL_MAX_RESPONSE_BYTES` | No | Response body limit; default `1048576` |
| `MANUAL_URL_MAX_TITLE_LENGTH` | No | Parsed title limit; default `500` |
| `MANUAL_URL_MAX_DESCRIPTION_LENGTH` | No | Parsed description limit; default `100000` |
| `LLM_ENABLED` | No | Enables optional provider analysis; default `false` |
| `LLM_PROVIDER` | Enabled: yes | Supported provider identifier (`openai`) |
| `LLM_BASE_URL` | Enabled: yes | OpenAI only: exact `https://api.openai.com/v1` base; no default |
| `LLM_API_KEY` | Enabled: yes | Provider secret; never commit or log it |
| `LLM_MODEL` | Enabled: yes | Configured provider model; no default |
| `LLM_CONNECT_TIMEOUT` | No | Bounded provider connection timeout; default `5s` |
| `LLM_RESPONSE_TIMEOUT` | No | Bounded provider response timeout; default `60s` |
| `LLM_MAX_INPUT_TOKENS` | Enabled: yes | Maximum bounded input used for reservation/estimation |
| `LLM_MAX_OUTPUT_TOKENS` | Enabled: yes | Maximum requested output and conservative estimate |
| `LLM_MAX_RETRIES` | No | Adapter-level transient retries, `0`–`3`; default `1` |
| `LLM_REQUEST_BUDGET_USD` | Enabled: yes | Maximum reserved retry exposure for one logical request |
| `LLM_DAILY_BUDGET_USD` | Enabled: yes | UTC daily committed/reserved cap |
| `LLM_MONTHLY_BUDGET_USD` | Enabled: yes | UTC monthly committed/reserved cap |
| `LLM_INPUT_COST_PER_MILLION_TOKENS` | Enabled: yes | Explicit input price used for accounting |
| `LLM_OUTPUT_COST_PER_MILLION_TOKENS` | Enabled: yes | Explicit output price used for accounting |
| `DOCUMENTS_ENABLED` | No | Enables private document generation; default `false` |
| `DOCUMENT_STORAGE_ROOT` | Documents: yes | Private non-source/non-public root; default `./data/documents` |
| `DOCUMENT_MAX_DOCX_BYTES` | No | DOCX byte bound, 1 KiB–20 MiB; default `2097152` |
| `DOCUMENT_MAX_PDF_BYTES` | No | PDF byte bound, 1 KiB–20 MiB; default `2097152` |
| `DOCUMENT_RESUME_TEMPLATE_VERSION` | No | Résumé cache/template identity |
| `DOCUMENT_COVER_NOTE_TEMPLATE_VERSION` | No | Cover-note cache/template identity |
| `DOCUMENT_RENDERER_VERSION` | No | Renderer cache identity |
| `DOCUMENT_MAX_PREVIEW_CHARACTERS` | No | Contact-free preview bound; default `4000` |
| `DOCUMENT_STALE_AFTER` | No | Stale `IN_PROGRESS` retry threshold; default `10m` |
| `DOCUMENT_CONTACT_CACHE_HMAC_KEY` | Documents: yes | Runtime-only Base64 secret containing at least 32 decoded bytes; no default |
| `DOCUMENT_CONTACT_EMAIL` | Documents: yes | Runtime-only bounded syntactic email; never persisted |
| `DOCUMENT_CONTACT_PHONE` | No | Runtime-only optional bounded phone |
| `DOCUMENT_CONTACT_GITHUB_URL` | No | Runtime-only safe HTTPS link |
| `DOCUMENT_CONTACT_LINKEDIN_URL` | No | Runtime-only safe HTTPS link |
| `DOCUMENT_CONTACT_PORTFOLIO_URL` | No | Runtime-only safe HTTPS link |
| `MAINTENANCE_ENABLED` | No | Enables bounded maintenance recovery; default `false` |
| `MAINTENANCE_INTERVAL` | No | Fixed delay, `1m`–`1d`; default `15m` |
| `MAINTENANCE_MAX_ITEMS_PER_RUN` | No | Shared item limit, `1`–`1000`; default `100` |
| `MAINTENANCE_MAX_DURATION_PER_RUN` | No | Shared duration, `1s`–`5m`; default `30s` |
| `MAINTENANCE_ORPHAN_GRACE_PERIOD` | No | Minimum artifact age before cleanup, `10m`–`30d`; default `1h` |
| `LEGACY_TELEGRAM_USER_ID` | Bot, commands, Mini App, identity: yes | Numeric Telegram user ID of the owner. See [the owner ID](#the-owner-id) |
| `MINI_APP_API_ENABLED` | Mini App only | Enables the Mini App API; default `false` |
| `MINI_APP_ALLOWED_USER_IDS` | Mini App: yes | Comma-separated numeric Telegram user IDs; must include the owner |
| `MINI_APP_MAX_AUTH_AGE` | No | Accepted age of Telegram launch data, at most `24h`; default `1h` |
| `IDENTITY_API_ENABLED` | No | Enables the multi-user v2 API; default `false`. [Details](phase-1-identity.md) |

Screening is controlled by `JOBPILOT_TARGET_CITY`, `JOBPILOT_TARGET_COUNTRY`, the `JOBPILOT_ACCEPT_*` flags and `JOBPILOT_ACCEPTED_REMOTE_REGIONS`; defaults are in `.env.example`. The browser fallback settings start with `SCRAPER_WORKER_` and are described in [how it works](how-it-works.md#browser-rendering-fallback-scraper-worker). Personalized matching is off by default (`jobpilot.personalized-matching.enabled`).

Scoring facts live under `jobpilot.candidate` in `application.yml`. The versioned truth source for documents is `candidate-profile.yml`; increase `profile-version` whenever verified facts change. Candidate rows are not placed in Flyway migrations.

Generate `DOCUMENT_CONTACT_CACHE_HMAC_KEY` independently from all other credentials using at least 32 random bytes and Base64 encoding. Enabled document generation fails closed when it is absent, malformed, or too short; disabled mode requires no key. The key is runtime-only and must never be logged or committed. Keep it consistent and back it up securely if document-cache reuse across deployments is desired; rotation intentionally invalidates cache identity without exposing the underlying contacts.

## Job sources

### Greenhouse

For a board URL such as `https://boards.greenhouse.io/acme`, the token is `acme`:

```dotenv
GREENHOUSE_BOARD_TOKENS=acme,another-company
```

### Lever

For a postings URL such as `https://jobs.lever.co/acme`, the identifier is `acme`:

```dotenv
LEVER_COMPANY_IDS=acme,another-company
```

Greenhouse, Lever, Ashby, Recruitee, and SmartRecruiters tenant values all use the startup-validated grammar `[a-zA-Z0-9][a-zA-Z0-9._-]{0,62}`. Empty, whitespace-padded, oversized, path-like, percent-encoded, or hostname-manipulating values fail startup. Recruitee requests are always constructed as exactly `<tenant>.recruitee.com`. SmartRecruiters preserves declaration order and case, rejects duplicates, and caps configuration at 100 companies. Its public Posting API adapter queries `country=ro` and `q=remote` in fixed order, allows at most ten list pages and 500 unique postings across the complete tenant attempt, hydrates each unique ID once, and discards the tenant's complete partial result if any page or detail fails. The existing 10 MiB per-response bound applies unchanged.

### Workday

Configured as `WORKDAY_CAREER_SITES=tenant:shard:careerSite`, comma separated , for example
`db:wd3:DBWebsite,nxp:wd3:careers,lseg:wd3:Careers`. A single company identifier is not
enough: one Workday host can serve several career sites and the shard differs per tenant, so
all three parts are required. The provider is **empty by default** and makes no HTTP request
at all until at least one site is configured.

Each site is read through the public, unauthenticated Workday CXS endpoints
(`POST /wday/cxs/{tenant}/{site}/jobs` and `GET /wday/cxs/{tenant}/{site}{externalPath}`).
No cookies, CSRF tokens, JavaScript, authentication, or session state are involved, and
`/refreshFacet/`, the one path `robots.txt` disallows, is never called.

Fetching is bounded server-side first: the adapter discovers this tenant's country facet at
runtime (the parameter name differs per tenant, the Romania GUID does not) and applies it, so
Workday returns only Romania-matching postings before any detail request is made. Safety
limits per career site, all failing closed as a categorized tenant attempt:

| Limit | Value |
|---|---|
| Page size | 20 (Workday rejects more with HTTP 400) |
| Unique postings | 300 |
| Search pages | 20 |
| Detail requests | 300 |
| Runtime | 3 minutes |

Hostnames are allowlisted as exactly `<tenant>.<shard>.myworkdayjobs.com`; the bare apex,
extra label depth, lookalike suffixes, user-info URLs and non-HTTPS URLs are all rejected,
and redirects are pinned to the same validated hostname. The canonical link stored for a
vacancy is always the employer's own Workday application URL. A detail `externalUrl`
pointing anywhere else is discarded and rebuilt.

Because the Romania facet matches *any* location on a posting, a vacancy whose primary
office is outside Romania but which lists Bucharest among its additional locations is kept
and passed to screening with every location Workday supplied. See
[the Workday design notes](workday-provider-design.md) for the per-site evidence,
the compatibility matrix, and the validation decision.

### SmartRecruiters

The SmartRecruiters adapter uses the public `api.smartrecruiters.com` Posting API with list pagination and detail requests. No company is active until `SMARTRECRUITERS_COMPANY_IDENTIFIERS` is set. Validation records: [live validation](smartrecruiters-live-validation.md) and [response compatibility](smartrecruiters-response-compatibility.md).

### Checking source volume

The `development` Spring profile (`application-development.yml`) has a ready list of public tenants. See [the source audit](source-expansion-audit.md) for how they were checked. With network access, this read-only test fetches live vacancies and reports how many pass each screen, without storing them:

```bash
./mvnw test -q -DargLine=-Djobpilot.live-smoke=true -Dtest=LiveVacancySmokeTest
```

It reports fetched and unique raw totals; Bucharest-local, Romania-compatible remote, unknown remote, restricted remote, and outside-Bucharest onsite/hybrid counts; early-career eligible, unknown, and rejected counts after the location gate; final combined eligible volume; productive provider/tenant IDs; the original 500-raw/150-location-eligible volume targets; and the estimated additional-board shortfall. It never fabricates vacancies and does not persist or score the live results.
