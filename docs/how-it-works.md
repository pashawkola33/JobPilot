# How JobPilot works

Pipeline, screening rules and the guarantees each feature gives. For settings see [configuration](configuration.md), for running it see [operations](operations.md).

## Architecture

The application uses a layered flow:

```text
provider adapters -> RawJob -> fact normalization -> workplace/location/scope eligibility
    -> seniority/experience/early-career eligibility -> canonicalization -> deduplication
    -> deterministic extraction/scoring -> PostgreSQL
    -> excellent notification / daily good-match digest -> Telegram

manual public URL -> URL/DNS/redirect safety policy -> known ATS API or bounded HTTP fetch
    -> JSON-LD / supported metadata parsing -> the same normalizer, deduplication,
       deterministic extraction, scoring, and PostgreSQL pipeline

Telegram getUpdates -> explicit chat + user authorization -> typed command dispatcher
    -> short application/history transaction -> best-effort confirmation -> persistent offset

persisted job + deterministic requirements + optional verified candidate facts
    -> cache lookup + committed database budget reservation
    -> optional provider call outside transactions -> strict structured/truth validation
    -> atomic analysis, usage, and reservation reconciliation OR deterministic fallback

persisted job + validated analysis + exact verified candidate facts
    -> short IN_PROGRESS claim transaction -> canonical truth validation
    -> private DOCX/PDF render, structural validation, hash, and atomic file move
    -> short COMPLETED transaction -> preview/metadata API -> human document selection

human Telegram/internal command -> save -> analyze -> generate -> inspect metadata/previews
    -> select completed compatible documents -> explicit APPLIED transition
    -> interview/follow-up/outcome -> ordered immutable application history

bounded scheduler -> expired reservation reconciliation + stale document recovery
    -> bounded symlink-safe partial/orphan cleanup -> safe ID/count-only logs and counters
```

Integrations implement `JobSource`; persistence is isolated behind Spring Data repositories. `JobProcessor` gives one vacancy a transaction, while `JobIngestionService` contains failures so one bad source or posting cannot abort the complete fetch. `JobSchedulingService` prevents overlapping fetches with an atomic guard.

## Location eligibility

Location is a hard gate before deduplication, scoring, persistence, or notification. Accepted jobs are either explicitly located in Bucharest (onsite, hybrid, or remote) or fully remote with an explicit Romania-compatible scope: Romania, EU, EEA, Europe, EMEA, or worldwide. A bare `Remote` label remains `REMOTE_ELIGIBILITY_UNKNOWN`; US/Canada/UK/single-country/APAC/Americas restrictions, incompatible timezones or work authorization, temporary remote work, and required non-Bucharest office attendance are rejected. `Bucuresti`, `București`, Romanian country spelling, and Bucharest Metropolitan Area normalize to Bucharest. Ilfov remains separate and is disabled by default.

Typed settings live under `jobpilot.eligibility`. Core normalization and restriction rules remain in code rather than configurable regular expressions. Flyway migration `V6__location_eligibility.sql` stores the normalized decision and evidence on accepted jobs. The daily digest also queries only the two accepted eligibility categories, so legacy unknown rows cannot leak into notifications. A manually submitted out-of-market vacancy returns `LOCATION_INELIGIBLE` without being persisted.

## Early-career eligibility

Seniority and mandatory experience form a second hard gate. Accepted levels are internship, trainee/apprentice, working student, graduate, entry level, and junior. A role without an early-career title can still qualify when structured provider facts or its requirements explicitly say no prior experience, students/recent graduates accepted, or 0–2 years. Projects, coursework, internships, a GitHub portfolio, and basic familiarity are not treated as mandatory full-time commercial experience; experience described as preferred but not required does not disqualify an otherwise early-career role.

Mid-level, senior, staff, principal, lead, architect, manager, head, director, VP, and executive roles are rejected. Mandatory experience above two years and primary people/team/department leadership, technical leadership, architecture ownership, mentoring, or senior-stakeholder management are also rejected. Description requirements override a junior title. Ambiguous vacancies remain `UNKNOWN` for diagnostics and never reach scoring, persistence, or automatic notification.

Flyway migration `V7__early_career_eligibility.sql` stores `seniorityLevel`, the normalized experience range and mandatory flag, `earlyCareerEligibility`, and its reason. Provider adapters retain structured source facts but do not decide eligibility. The daily digest requires both an accepted location category and `earlyCareerEligibility=ELIGIBLE`; manual submissions return `EARLY_CAREER_INELIGIBLE` for both unknown and rejected career decisions.

## Candidate profile

Flyway migration `V2__phase_2_persistence_and_candidate_profile.sql` adds normalized tables for:

- versioned candidate profiles, skills, languages, projects, and immutable verified project bullets;
- application records;
- resume versions and their selected candidate-fact references;
- cover notes;
- LLM usage accounting metadata;
- the Telegram long-polling offset singleton.

The verified profile source is `src/main/resources/candidate-profile.yml`. Typed configuration binding and Bean Validation validate the complete resource before the transactional bootstrap writes anything. Re-running the same `profile-version` with the same facts is idempotent. Changing facts without increasing the version is rejected; a higher version creates a new active row and preserves the previous version and its fact rows for audit.

The database enforces one active profile, stable-key uniqueness within each parent, one application per job, resume-to-fact foreign keys, and explicit cascade/restrict behavior. No personal contact details are stored in the profile tables.

See [the workflow architecture](phase-2-architecture.md) and [the résumé truth source](resume-truthfulness.md).

## Source health

Every configured Greenhouse, Lever, Ashby, Recruitee, and SmartRecruiters tenant fetch is recorded as one immutable attempt row plus a current roll-up, so a failing board is diagnosable instead of appearing as a bare `ExternalHttpException`. Failures are classified into a closed taxonomy (`INVALID_TENANT`, `AUTHORIZATION_ERROR`, `RATE_LIMITED`, `CLIENT_ERROR`, `SERVER_ERROR`, `TIMEOUT`, `NETWORK_ERROR`, `RESPONSE_PARSE_ERROR`, `RESPONSE_TOO_LARGE`, `CONFIGURATION_ERROR`, `UNKNOWN_ERROR`) from structured exception metadata and nested causes, never from message-string matching. Each ingestion run gets one UUID that correlates the aggregate source logs, every tenant attempt, and the summary log lines.

Flyway migration `V10__source_tenant_health.sql` adds `source_tenant_fetch_logs` (immutable history), `source_tenant_health` (current roll-up, unique on `provider + tenant`), and a nullable `ingestion_run_id` on the existing `source_fetch_logs` so legacy rows stay valid.

## HTTP response limits

`jobpilot.http.max-response-bytes` defaults to 10485760 (10 MiB) and is overridable with `JOBPILOT_HTTP_MAX_RESPONSE_BYTES`. The accepted range is 1048576 (1 MiB) to 33554432 (32 MiB); a value outside it fails startup with a message naming the property and the range rather than being silently clamped.

Raising the limit does not disable the size protection. A declared `Content-Length` above the limit is refused from the response header before the body is consumed; chunked responses and responses that declare no length are bounded by the same streaming cap, which reads at most one byte past the limit purely to detect overflow. On breach the partial buffer is discarded, the stream is closed, and nothing from the body reaches an exception, a log, or the database.

An oversized response is classified `RESPONSE_TOO_LARGE`, deliberately distinct from `RESPONSE_PARSE_ERROR` (malformed JSON, unexpected content type, mapping failure): the board is reachable and answering, only the local bound was exceeded. The distinction comes from structured exception state, never from message text, and the failure is deterministic and never retried.

`GET /api/sources/health` returns read-only per-tenant diagnostics ordered by provider then tenant, filterable with `provider` and `onlyUnhealthy`. A tenant is `healthy` when its latest attempt was `SUCCESS` or `EMPTY_SUCCESS`, and `degraded` after three consecutive failures. Persisted error text is bounded, control-character free, and stripped of query strings, credentials, response bodies, and stack traces. No tenant is ever disabled or removed automatically, and a failing external tenant never makes the application-wide `/health` endpoint report `DOWN`.

## Adding a vacancy by URL

`POST /internal/v1/jobs/manual-url` accepts one public `http` or `https` vacancy URL. Known Greenhouse and Lever job links are resolved through their existing public API adapters. Other public pages are fetched with strict time, redirect, content-type, and response-size bounds, then parsed in this order:

1. schema.org `JobPosting` JSON-LD, including object, array, `@graph`, multiple-script, and escaped forms;
2. supported job metadata plus readable page content;
3. otherwise a typed failure, except for positive JavaScript-shell evidence that may enter the optional browser fallback; there is no heuristic or LLM fallback.

Successful vacancies enter the existing normalization, deduplication, deterministic requirement extraction, scoring, and persistence pipeline. Tracking parameters are removed without reordering the remaining query parameters. Generic manual sources are scoped by canonical hostname so common external IDs cannot collide across sites. Duplicate protection uses the existing application checks and database uniqueness constraints, including concurrent submissions.

Response statuses are `CREATED`, `ALREADY_EXISTS`, `LOCATION_INELIGIBLE`, `EARLY_CAREER_INELIGIBLE`, `UNSUPPORTED_SOURCE`, `INVALID_URL`, `FETCH_FAILED`, `PARSE_FAILED`, or `BLOCKED_OR_PROTECTED`. Example:

```bash
curl --request POST http://localhost:8080/internal/v1/jobs/manual-url \
  --header 'Content-Type: application/json' \
  --data '{"url":"https://boards.greenhouse.io/example/jobs/123"}'
```

The endpoint returns the canonical URL, persisted job ID, score, strengths, and risks when processing succeeds. It does not log submitted URLs or response content.

This is an internal administrative endpoint. See [access to internal endpoints](operations.md#access-to-internal-endpoints).

## Browser rendering fallback (`scraper-worker`)

Java extraction is always attempted first, in this order: (1) a known ATS/public API, (2) a safe Java HTTP fetch, (3) JSON-LD, (4) deterministic HTML parsing. Only when that reaches a page but cannot extract a vacancy from an explicitly safe public JS-required case does JobPilot optionally call the out-of-process `scraper-worker` (Crawlee + CloakBrowser via playwright-core). The worker renders one already-validated public URL and returns bounded typed JSON, which re-enters the same Java normalization, deduplication, scoring, and PostgreSQL pipeline. The worker's URL and any identifier are never trusted: the vacancy is persisted against the operator-submitted, SSRF-validated URL.

The fallback is disabled by default and is invoked only for `JS_RENDERING_REQUIRED`: a nearly empty script-heavy page, an SPA root, an explicit JavaScript-required `noscript`, or a known provider vacancy shell. `PARSE_FAILED`, `UNSUPPORTED_SOURCE`, generic pages, ordinary 404s, and malformed HTML without positive JS evidence never launch the worker. It is also never invoked for an invalid/prohibited URL, an SSRF rejection, an authentication requirement, a CAPTCHA/Cloudflare challenge, an explicit block, a rate limit, a protected portal, an unsupported scheme, or when Java already has sufficient data. Public LinkedIn guest detail and bounded guest search extraction are supported, but login/session automation, challenge bypass, pagination queues, and protected LinkedIn pages are not. The worker holds no database, LLM, or Telegram access. See [`scraper-worker/README.md`](../scraper-worker/README.md).

Enabled mode fails startup closed unless a valid worker base URL and a shared secret of at least 32 bytes are present. Configuration: `SCRAPER_WORKER_ENABLED` (default `false`), `SCRAPER_WORKER_BASE_URL` (default `http://scraper-worker:3000`), `SCRAPER_WORKER_SHARED_SECRET` (runtime-only; never committed; distinct from Telegram/OpenAI/database/document-HMAC secrets), `SCRAPER_WORKER_CONNECT_TIMEOUT`, `SCRAPER_WORKER_RESPONSE_TIMEOUT`, `SCRAPER_WORKER_MAX_RESPONSE_BYTES`, `SCRAPER_WORKER_MAX_DESCRIPTION_CHARACTERS`. The Java client targets only the single configured worker endpoint with redirects disabled and a bounded, typed response.

Run it with the optional Compose profile (no host port; internal network only):

```bash
docker compose --profile scraper up --build
```

The CloakBrowser stealth-Chromium binary is prepared during the image build and is never downloaded on a request path; the binary and browser cache are never committed. Chromium's process sandbox remains enabled and sandbox-disabling launch arguments are removed. Authenticated render requests are admitted into a fixed number of active slots with no waiting queue; excess work receives `503 BUSY`. Every main-frame redirect and every subresource origin is re-screened before network access. Compose keeps the worker off the PostgreSQL network and applies CPU, memory, PID, file-descriptor, shared-memory, and temporary-storage limits. As with the manual-URL path, application DNS validation cannot entirely remove the narrow time-of-check/time-of-use DNS-rebinding window, so infrastructure egress controls should also deny private and metadata ranges in production.

## Application tracking

The supported human lifecycle is: ingest or add a public vacancy; normalize, deduplicate, extract, and score; save it; explicitly analyze it; explicitly generate a résumé and optional cover note; inspect bounded previews/metadata; select a completed compatible version on an existing application; explicitly mark `APPLIED`; then record interview, follow-up, rejection, offer, or withdrawal and inspect ordered history. Analysis and generation do not create an application. Generation and selection do not edit vacancy content. Selection is idempotent, creates no status-history entry, and leaves the current status unchanged. `REJECTED` and `WITHDRAWN` remain terminal.

Long polling is disabled by default. When enabled, JobPilot authorizes both the numeric chat ID and the numeric sender/user ID; `TELEGRAM_CHANNEL_ID` is only the notification destination and is never reused implicitly as command authorization. Enabled command polling fails startup validation unless a bot token, the bot username, and both explicit authorization IDs are present. `TELEGRAM_BOT_USERNAME` accepts the Telegram username with or without its leading `@`; commands explicitly addressed to a different bot are ignored as save/apply actions and resolve to help without calling `getMe`.

Supported commands are `/help`, `/add <public vacancy URL>`, `/save <jobId>`, `/applied <jobId>`, `/interview <jobId> <ISO-8601 datetime with offset>`, `/rejected <jobId> [reason]`, `/offer <jobId>`, `/withdraw <jobId>`, `/followup <jobId> <YYYY-MM-DD|clear>`, `/note <jobId> <text|clear>`, `/status <jobId>`, and `/applications [status]`. Telegram `@BotName` suffixes are accepted only when they case-insensitively match `TELEGRAM_BOT_USERNAME`; suffixless commands still work. `/add` delegates to the manual URL service and its existing safety/persistence pipeline. Excellent-match notifications always include Open vacancy and include Save and Applied only when commands are enabled; callback data contains only the action and numeric job ID.

The allowed status graph is: new to `SAVED` or `APPLIED`; `SAVED` to `APPLIED` or `WITHDRAWN`; `APPLIED` to `INTERVIEW`, `REJECTED`, `OFFER`, or `WITHDRAWN`; `INTERVIEW` to `INTERVIEW`, `REJECTED`, `OFFER`, or `WITHDRAWN`; and `OFFER` to `WITHDRAWN`. `REJECTED` and `WITHDRAWN` are terminal. Same-status requests are idempotent and create no history row, except changing an existing interview datetime is a real `INTERVIEW` to `INTERVIEW` reschedule with one history row. Every actual status mutation and its immutable application-level history row commit together. The application restricts repository operations and database cascade deletion, but a database principal with direct privileged SQL access could still alter history. Application and Telegram state rows use optimistic locking.

Telegram delivery is at-least-once, not exactly-once. Polling asks for `lastProcessedUpdateId + 1`, processes sorted update IDs, and advances past successful, invalid, unauthorized, and unsupported updates. Unauthorized callbacks fail closed: they are neither dispatched nor replied to or acknowledged, but their update offset advances without retry or dead-letter state. Unexpected internal failures retain the offset and increment persistent retry state; after the configured attempt limit the update is dead-lettered by advancing the offset. Application mutations commit before confirmations, and confirmation failures still advance the offset, so a failed reply cannot repeat a committed mutation. Replays after a crash are safe because same-state application operations are idempotent.

On the first start without a state row, `TELEGRAM_DISCARD_PENDING_ON_FIRST_START=true` drains and records the existing backlog without executing it; `false` processes it normally. The in-JVM atomic guard prevents overlapping local polls, but the tracker supports only one active polling application instance. There are no webhooks and no cross-replica poller lock.

The authorized long-poll command path also accepts `/analyze <jobId>`, `/documents <jobId> [resume|all] [docx|pdf|both]`, `/resumes <jobId>`, `/covernotes <jobId>`, `/selectdocs <jobId> <resumeVersionId> [coverNoteId|none]`, and `/history <jobId>`. Long operations receive a bounded acknowledgement, then reuse the analysis and document cache and claim identities. Authorization, bot-name suffix rules, offset persistence, retry/dead-letter behavior, and commit-before-confirmation semantics are unchanged. Dynamic HTML is escaped and assembled only from complete bounded sections. Telegram returns numeric IDs and trusted internal metadata/download routes; it does not send file bytes and never exposes storage paths or artifact hashes.

## LLM job analysis

`POST /internal/v1/jobs/{jobId}/analysis` requests a candidate-specific analysis by default; pass `candidateSpecific=false` for a job-only analysis. The internal response uses typed statuses: `CREATED`, `CACHED`, `FALLBACK`, `DISABLED`, `BUDGET_EXCEEDED`, `JOB_NOT_FOUND`, `PROFILE_NOT_FOUND`, `PROVIDER_FAILED`, or `INVALID_PROVIDER_RESPONSE`. It exposes only the validated canonical analysis and sanitized category, never prompts, provider bodies, headers, secrets, full vacancy text, or candidate contact data. Keep this endpoint behind the same trusted administrative boundary as the manual-URL endpoint.

LLM execution is disabled by default. Enabled mode currently supports the official OpenAI [Responses API](https://developers.openai.com/api/reference/resources/responses/methods/create) and [Structured Outputs](https://developers.openai.com/api/docs/guides/structured-outputs) shape through the provider-neutral `LlmProvider` interface. For `provider=openai`, `LLM_BASE_URL` is restricted to the exact case-insensitive `api.openai.com` hostname and `/v1` base path over HTTPS, with no credentials, query, fragment, non-default port, IP literal, subdomain, or redirect. Immediately before constructing the authorization-bearing request, every DNS answer is checked with the shared public-address policy and any loopback, private, link-local, multicast, unspecified, reserved, benchmarking, documentation, carrier-grade NAT, or metadata address rejects the call. The JDK client cannot pin that validated address while retaining normal TLS hostname verification, so a connection-time DNS re-resolution race remains; redirects stay disabled and the exact host is revalidated before every physical attempt.

The adapter requests strict JSON Schema output, disables provider-side storage, bounds request and response bytes, and retries only bounded `429`/`5xx` failures outside database transactions. Only a root `status=completed` response with exactly one usable `output_text` block is accepted; incomplete/truncated, non-completed, refusal-only, missing, and multiple-output responses become sanitized fallback failures. Input estimation uses a deliberately conservative code-point upper bound, not an emulation of provider tokenization, and retains a hard configured maximum. Unicode format/bidirectional controls are removed from vacancy and candidate strings while normal international text is preserved. Evidence excerpts require at least eight normalized characters.

Before network I/O, one short transaction locks the `llm_budget_control` singleton, checks request/day/month caps, persists a unique reservation and an in-progress cache row, and commits. A reservation covers `maximum single-attempt cost × (LLM_MAX_RETRIES + 1)`. The provider call and retry sleep run with no active transaction or budget lock. Final accounting uses the reported final usage plus a conservative maximum for earlier attempts whose billing is unknown; missing usage and ambiguous delivered failures never become zero. This is deliberately conservative and does not claim exact provider billing knowledge.

A final short transaction stores the validated analysis, reconciles the locked reservation, and creates or updates the single sanitized usage event atomically. Expired reservations never marked provider-started are released at zero without a fake timeout event; started reservations remain conservatively `ABANDONED`. A valid late success locks the abandoned reservation and existing event, stores the structured result, transitions to `LATE_SETTLED`, and updates rather than duplicates accounting. Days and months are UTC buckets fixed at reservation time.

The canonical result is bounded typed JSON: role summary, requirement/responsibility lists, experience/education/language/location/authorization fields, candidate gaps and ambiguities, evidence references, confidence, and candidate strengths represented only as verified stable fact keys plus `MATCH`/`PARTIAL_MATCH`. Evidence excerpts must originate in the supplied vacancy or exact verified fact. Unsupported fact keys, strengthened language evidence, positive invented candidate assertions, unknown fields/enums, invalid bounds, and repeated prompt-injection instructions are rejected. These controls reduce unsupported output but are not a guarantee of perfect hallucination prevention.

The cache key hashes job content, candidate truth/profile version (or generic mode), operation, prompt version, normalized provider, and configured model. A completed valid provider analysis is returned as `CACHED` without a fake usage row. Changing any identity component invalidates the key. Provider/validation failures persist deterministic fallback with a five-minute cooldown; concurrent identical work returns fallback while the winning request is in progress and never starts a second provider call.

## Application documents

`POST /internal/v1/jobs/{jobId}/documents` explicitly requests DOCX, PDF, or both and whether to include a cover note. Generation is disabled by default. When enabled, the service loads the active profile and a validated job analysis, creates renderer-neutral `ResumeDocumentModel` and `CoverNoteDocumentModel` values, validates every candidate selection against exact verified fact IDs/stable keys, then passes the same canonical wording to both renderers. The database stores the selected skill, project, bullet, language, and cover-note fact references. Contact values never enter those models' persisted truth fields, previews, hashes, change summaries, interview claims, logs, or provider requests; they are validated from runtime configuration and injected only into private artifacts.

Deterministic generation ranks verified facts using normalized vacancy/analysis terms, keywords, project technologies, and verified bullets. Optional `RESUME_DRAFT` and `COVER_NOTE_DRAFT` operations reuse the job analysis provider, strict schema, reservation, accounting, and sanitized fallback infrastructure. Provider output may select only supplied stable keys; application validation reconstructs all prose. Disabled LLM, budget exhaustion, provider failure, malformed output, and unsupported selections fall back to conservative student-level documents and are marked as fallback metadata.

Apache POI renders macro-free, one-column Office Open XML without tables, headers, footers, hidden text, comments, external relationships, or embedded objects. Apache PDFBox renders selectable text with one or two deterministic pages and no forms, annotations, actions, JavaScript, encryption, or attachments. Both use the same headings: name/contact, target title, summary, technical skills, projects, education, and languages. This conservative structure improves portability but does not guarantee compatibility with every ATS.

Artifacts live below a validated private storage root using server-generated relative names. The lifecycle is a short `IN_PROGRESS` claim transaction, rendering and validation with no transaction, temporary files and atomic moves where supported, followed by a short `COMPLETED` transaction containing SHA-256 hashes, byte sizes, and PDF page count. Missing/tampered cached files are rejected; failed or stale claims may be retried; partial files are removed; and orphan cleanup is bounded. Cache identity includes job content, exact profile truth, analysis, operation, templates, renderer, requested formats, requested provider/model path, and only an opaque HMAC-SHA256 contact identity. Raw contact values and the HMAC secret are never persisted.

Metadata and fixed-name downloads are available from `GET /internal/v1/resumes/{id}`, `/docx`, `/pdf` and the corresponding `/internal/v1/cover-notes/{id}` routes. `PUT /internal/v1/applications/{jobId}/documents` selects a completed, structurally valid résumé and compatible cover note in a short locked transaction. It is idempotent and never changes application status. These remain internal administrative endpoints and must stay behind a trusted network or authentication boundary.

Truth validation rejects invented employment, commercial experience, metrics, employers, certifications, strengthened language levels, practical claims for theoretical knowledge, inactive/CV-disallowed facts, unrelated prose attached to a valid key, and senior/professional titles. Cover notes use a neutral salutation, vacancy-evidenced company/role statements, explicit project-level truth boundaries, and material-gap acknowledgment. These controls reduce hallucination risk but do not provide a perfect prevention guarantee; every document still requires human review.

## Maintenance and health

Maintenance is disabled by default. When enabled, one JVM uses a local atomic guard to prevent overlap and stops accepting new scheduled work during shutdown. Each run has one item budget and one wall-time budget. It reuses the reservation reconciliation from job analysis and the failure and storage methods from document generation, rechecks rows under database locks, then performs filesystem work outside those transactions. Cleanup never follows symlinks, scans a bounded depth/candidate count, isolates item failures, and database-checks artifact references before deleting old final files. The singleton LLM budget lock and pessimistic document-row locks make duplicate recovery safe across instances, but there is no distributed schedule lease; multiple replicas may perform redundant scans. Run one maintenance scheduler where possible.

`GET /health` performs no provider or Telegram call. It reports only `READY`/`NOT_READY` or `ENABLED`/`DISABLED` for database, Flyway schema, Telegram commands, LLM, documents, artifact storage, and maintenance, plus configured build version/commit tokens. It never exposes credentials, paths, contacts, document hashes, candidate facts, vacancy text, prompts, or provider output. Readiness is `DOWN` when the database, schema, or enabled artifact storage is not ready.

## Database migrations

Flyway remains forward-only: V1 is the initial vacancy/application schema, V2 adds candidate truth and workflow persistence, V3 adds authorized Telegram/application history hardening, V4 adds structured analysis and budget accounting, V5 adds truthful document artifacts and fact references, V6 adds location eligibility evidence, V7 adds early-career eligibility evidence, and V8 persists `provider_tenant`, migrates legacy rows to the safe `legacy` tenant, replaces `(source, external_id)` uniqueness with `(source, provider_tenant, external_id)`, and adds safe enum checks. V9 records screening dispositions, V10 adds per-tenant source health, V11 adds the response-too-large category, and V12 adds the Telegram review workflow (`job_workflow_state`) and confirmed-delivery ledger (`telegram_job_delivery`). V13 adds the Mini App mutation ledger, V14 and V15 add candidate ownership of profiles, V16 adds Telegram identity sessions, V17 adds per-candidate workflow ownership, V18 adds search profiles, and V19 adds personalized matching. Published migration files are never edited.

## Accounts and personalized matching

The multi-user features have their own documents: [accounts and the owner boundary](phase-1-identity.md), [per-candidate workflows](phase-2-workflows.md), [search profiles](phase-3-search-profiles.md) and [personalized matching](phase-4-personalized-matching.md).
