# AI Support Automation System

[![CI](https://github.com/huss-huss/ai-support-automation-system/actions/workflows/ci.yml/badge.svg)](https://github.com/huss-huss/ai-support-automation-system/actions/workflows/ci.yml)

A backend service that takes in customer support tickets, uses an LLM to classify them (priority, category, sentiment, whether a human is needed), routes each one to a team with an SLA, and drafts a reply for an agent to review. It's built with FastAPI, PostgreSQL, Celery/Redis, and pluggable LLM providers: OpenAI, Anthropic, or an offline fake.

The interesting part is what happens around the LLM calls: they fail, they're slow, they cost money, and you have to check what they return. So the pipeline is idempotent and safe to retry, every call records tokens and estimated cost, the output schema is strict and validated, and there's a labeled eval set so triage quality is measured instead of assumed.

## The problem

Support queues mix outages, billing errors, legal threats and "how do I change my email" in one stream. The first minutes of handling a ticket are spent on the same things every time: decide how urgent it is, what it's about, who should own it, whether a person must step in, and write a first reply. This service automates that first pass and leaves a full audit trail. A human still owns the final answer.

## Architecture

```mermaid
flowchart TD
    C["Client / dashboard"] -->|"POST /tickets<br/>X-API-Key (read/write scope)<br/>Idempotency-Key"| API["FastAPI API (app/main.py)"]
    API -->|"ticket + ticket_created event,<br/>one transaction"| PG[("PostgreSQL<br/>tickets, audit_logs, idempotency_keys")]
    API -->|"enqueue ticket_id"| R["Redis broker"]
    R --> W["Celery worker: process_ticket"]
    W --> T["1. Triage agent<br/>strict JSON schema, TriageResult validation"]
    T --> RT["2. Routing rules<br/>category to team, priority to SLA bucket"]
    RT --> D["3. Drafting agent<br/>reply draft for human review"]
    T --> LLM["LLMProvider<br/>OpenAI | Anthropic | fake"]
    D --> LLM
    T & RT & D -->|"step status + audit event<br/>(tokens, latency, cost_usd)"| PG
    API --> M["Prometheus metrics<br/>/metrics (API), :9101 (worker)"]
    W --> M
    E["Eval harness (evals/run_eval.py)<br/>34 labeled tickets"] --> T
```

`POST /tickets` authenticates the API key and its scope, honours an optional `Idempotency-Key`, commits the ticket to Postgres and only then enqueues it on Redis. The Celery worker runs triage, routing and drafting as idempotent steps; each step writes its result, its status and an audit event (with provider, model, tokens and estimated cost for LLM calls) in one transaction. Both processes expose Prometheus metrics, and the eval harness scores the triage agent against a labeled dataset.

```
                 X-API-Key                         ┌──────────────────────────┐
  client ──POST /tickets──▶ FastAPI ──commit──────▶│ PostgreSQL               │
  dashboard ◀─GET /tickets── (app.main)            │  tickets (+ step status) │
                  │   ▲                            │  audit_logs (JSONB)      │
                  │   ├── /healthz /readyz         └──────────▲───────────────┘
                  │   └── /metrics (Prometheus)               │
                  │ enqueue(ticket_id, request_id)            │ one transaction per step
                  ▼                                           │
               Redis ───────────▶ Celery worker: process_ticket(ticket_id)
               (broker)            │
                                   ├─ 1. triage   ──▶ LLMProvider ──▶ OpenAI | Anthropic | fake
                                   │     strict JSON schema -> TriageResult (pydantic)
                                   ├─ 2. routing  ──▶ rules: category -> team, priority -> SLA
                                   └─ 3. drafting ──▶ LLMProvider (free text)
                                   retries: transient LLM errors, exponential backoff + jitter
                                   :9101/metrics (worker's own metrics server)
```

Code map:

| Path | Responsibility |
|---|---|
| `app/main.py` | HTTP API, request-ID middleware, enqueueing, dashboard |
| `app/tasks.py` | `process_ticket` orchestration, idempotency, retries, failure handling |
| `app/agents_triage.py`, `app/agents_drafting.py` | Prompt construction and output validation |
| `app/llm/` | Provider interface, OpenAI/Anthropic/fake implementations, pricing |
| `app/routing.py` | Deterministic routing rules |
| `app/security.py`, `app/limits.py` | API-key auth and scopes, request body size limit |
| `app/idempotency.py` | `Idempotency-Key` handling for ticket creation |
| `app/health.py`, `app/logging_config.py` | Readiness checks, structured logging |
| `app/metrics.py` | Prometheus metrics, label hygiene, the worker's metrics server |
| `deploy/prometheus/` | Prometheus scrape config for the compose `monitoring` profile |
| `migrations/` | Alembic schema migrations |
| `evals/` | Labeled dataset and triage eval harness |

## Design decisions and trade-offs

**Postgres is the source of truth, not Celery.** Ticket state, per-step status and the audit log live in the database. Celery results are turned off (`task_ignore_result`) because nothing reads them. Because of that, a broker outage can't lose a ticket: `POST /tickets` commits first, then tries to enqueue. If the enqueue fails it records `enqueue_failed`, still returns 201, and the ticket can be re-queued with `POST /tickets/{id}/reprocess`. Before task results were turned off, a Redis outage made `POST /tickets` hang for about 19 s while the result backend retried. With results off and publish retries bounded, it returned in 0.27 s in a local test with Redis down.

**Idempotent steps instead of exactly-once delivery.** Workers ack late and requeue tasks if the worker dies, so a task can run more than once. Each step (triage, routing, drafting) writes its output, its `*_status = completed`, and its audit event in one transaction. A rerun skips completed steps, so a retry after a drafting timeout doesn't pay for triage again. Before committing, a step re-reads the row with `SELECT ... FOR UPDATE`, so if two runs race, the second one discards its result instead of overwriting or duplicating. The cost: two simultaneous runs can still both pay for the same LLM call before one of them loses at commit. Preventing that would mean holding a lock or lease for the whole LLM call, which this doesn't do yet.

**Retry only what's worth retrying.** Providers map SDK errors to two types. `TransientLLMError` covers 408/409/429/5xx, connection errors and timeouts, and Celery retries it with exponential backoff and jitter (`TASK_MAX_RETRIES`, default 5). `LLMError` covers bad requests, auth failures, refusals, truncated output and schema violations, and fails fast. When the task finally gives up, `on_failure` marks the ticket `failed` and the step that was running `failed`, exactly once. SDK-level retries are kept low (`LLM_SDK_MAX_RETRIES=1`) so the two retry layers don't multiply. Each LLM request has a timeout, and each task has a soft and a hard time limit.

**Strict structured output, then validate anyway.** Triage asks the provider for JSON matching a schema generated from the `TriageResult` pydantic model, with `additionalProperties: false` and every field required. That's OpenAI `json_schema` strict mode and Anthropic `output_config.format`. The response is validated again with pydantic. Category comes from a closed list (`billing`, `technical`, `account`, `sales`, `general`). It used to be free text, routing matched it by substring, and quality couldn't be measured. The labeling rubric is written into the schema's field descriptions, so the model sees the same definitions the eval labels use.

**Provider abstraction is deliberately thin.** `LLMProvider.complete(LLMRequest) -> LLMResponse` (text plus usage) is all the agents need. Prompts stay in the agents, and SDK-specific details stay in the providers:

- OpenAI: Chat Completions.
- Anthropic: Messages API. Default model `claude-opus-5-5`, effort set explicitly (`low` by default, because these are classification and short-reply tasks), and server-side refusal fallback on by default.
- Fake: a deterministic keyword heuristic, so tests, CI and local development need no API key.

`LLM_PROVIDER=auto` picks a real provider when a key is present. It refuses to fall back to the fake in `ENVIRONMENT=production`.

**Cost is recorded per call, not inferred later.** Every `triage_completed` and `draft_created` audit event stores the provider, the model that actually served the request, input and output tokens, latency, and an estimated USD cost from a small price table. If a model's price isn't in the table, `cost_usd` is `null` rather than a guess. `LLM_PRICE_OVERRIDES` fixes or extends prices without a deploy. The estimate prices all input tokens at the uncached rate.

**Auth is simple on purpose.** Every endpoint that returns or changes ticket data needs an `X-API-Key` that matches one of `API_KEYS`. Only `/healthz`, `/readyz`, the dashboard's HTML page and the OpenAPI docs are public. `/metrics` takes a read key by default and can use a separate token instead; see Observability. The list is comma-separated, so keys can be rotated with an overlap. Each entry is either a bare `key`, the original format, which is a read-write key, or `name:key:scope` with scope `read` or `write`:

| Scope | `GET /tickets`, `GET /tickets/{id}`, `GET /tickets/{id}/audit` | `POST /tickets`, `POST /tickets/{id}/reprocess` |
|---|---|---|
| `read` | allowed | `403` |
| `write` (and bare keys) | allowed | allowed |

A missing or unknown key is a `401` with `WWW-Authenticate: ApiKey`, and authentication runs before anything else, so an unauthenticated caller can't tell whether a ticket ID exists and a read-only key gets `403` before its body is validated. Malformed entries (`ops:secret`, an unknown scope such as `ops:secret:admin`, a repeated name or key) stop the API at start-up with an error that names the entry's position, not its secret. The name is used in log messages; it's never sent by clients. Comparison is constant-time and checks every configured key, so timing doesn't reveal which one matched. The audit log records a SHA-256 fingerprint of the key, never the key or its name. The fingerprint depends only on the secret, so changing `abc123` to `ci:abc123:write` keeps the same fingerprint and the same `Idempotency-Key` scope. With no keys configured, every ticket endpoint is refused (503) unless `AUTH_DISABLED=true`, which opens reads and writes alike. See Limitations.

The dashboard asks for a key when it loads, keeps it in `sessionStorage` (this browser tab only, cleared when the tab closes; it never writes to `localStorage`, and it removes a key an older version left there), sends it with every request, and asks again whenever the API answers `401`. A read-only key can browse tickets; trying to create one shows a "read-only" message.

Upgrading from a version with open reads: existing `API_KEYS` values keep working unchanged and stay read-write, but clients that read tickets without a key (scripts, monitoring that polled `GET /tickets`) now get `401` and need a key; give them a `read` one. A deployment with no `API_KEYS` and `AUTH_DISABLED=false` used to serve reads and now answers `503` everywhere except the probes.

**Ingestion is idempotent when the client asks for it.** `POST /tickets` accepts an optional `Idempotency-Key` header. The key is stored in an `idempotency_keys` table together with the caller's API-key fingerprint, a SHA-256 hash of the validated request body, the ticket it created and an expiry (`IDEMPOTENCY_KEY_TTL_SECONDS`, default 24 h). The ticket, its `ticket_created` audit event and the key record are committed in one transaction, so a key never points at a ticket that doesn't exist. A retry with the same key and body returns the original ticket with `200` and `Idempotent-Replayed: true`, and doesn't enqueue it again. The same key with a different body is a `422`. Keys are scoped per API key, so two clients can't collide or read each other's tickets through a shared key. Two first requests racing with the same key are settled by a unique constraint on `(api_key, key)`: the loser's insert fails, it rolls back and returns the winner's ticket (or `422` if its body differs). The body hash is computed after validation, so key order, an explicit `null` versus an omitted optional field, and whitespace that's stripped anyway count as the same request.

## Running it

### Docker Compose

```bash
export API_KEYS=$(openssl rand -hex 16)        # required: a read-write key for every ticket endpoint
# or several keys with scopes: API_KEYS="ops:$(openssl rand -hex 16):write,viewer:$(openssl rand -hex 16):read"
export OPENAI_API_KEY=...                       # or ANTHROPIC_API_KEY=..., or neither (fake provider)
docker compose up --build
```

The API runs `alembic upgrade head` before starting. The worker waits until the API is healthy. The dashboard is at http://localhost:8000 (it asks for an API key; a read key is enough to browse, creating tickets needs a write key), and Swagger is at http://localhost:8000/docs.

To also run Prometheus, scraping the API and the worker with a dedicated token:

```bash
export METRICS_TOKEN=$(openssl rand -hex 32)
docker compose --profile monitoring up --build   # Prometheus at http://127.0.0.1:9090
```

### Local (without Docker for the app)

```bash
uv venv .venv --python 3.12
uv pip install --python .venv/bin/python -r requirements-dev.txt
cp .env.example .env                            # then set API_KEYS and, optionally, an LLM key
docker compose up -d postgres redis             # or point DATABASE_URL / CELERY_BROKER_URL elsewhere
.venv/bin/alembic upgrade head
.venv/bin/uvicorn app.main:app --port 8000
.venv/bin/celery -A app.celery_app worker --loglevel=info   # add --pool=solo on macOS
```

On macOS, Celery's default prefork pool runs in spawn mode, and in a local run tasks failed with `ValueError: not enough values to unpack`. `--pool=solo` works. The Linux containers use fork and don't need this.

**Existing databases** created by the old `create_all` start-up code already have the initial schema. Mark them with `alembic stamp 0001`, then run `alembic upgrade head`. Migration `0002` backfills step status for tickets that were already processed.

### Configuration

Environment variables take precedence over `.env`.

| Variable | Default | Purpose |
|---|---|---|
| `DATABASE_URL` | compose Postgres | SQLAlchemy URL (`postgresql+psycopg://...`) |
| `CELERY_BROKER_URL` | `redis://redis:6379/1` | Celery broker; `/readyz` pings it if it is Redis |
| `CELERY_RESULT_BACKEND` | `redis://redis:6379/2` | Configured for Celery, but results are not stored |
| `ENVIRONMENT` | `development` | `production` forbids the implicit fake provider |
| `API_KEYS` | empty | Comma-separated keys accepted in `X-API-Key`: `key` (read-write) or `name:key:scope` with scope `read` or `write` |
| `AUTH_DISABLED` | `false` | Allow reads and writes without a key (local experiments only) |
| `CORS_ORIGINS` | empty | Comma-separated allowed origins; empty = same-origin only |
| `MAX_REQUEST_BYTES` | `65536` | Request body limit (413 above it) |
| `IDEMPOTENCY_KEY_TTL_SECONDS` | `86400` | How long an `Idempotency-Key` is remembered (24 h) |
| `LLM_PROVIDER` | `auto` | `auto`, `openai`, `anthropic`, `fake` |
| `OPENAI_API_KEY` | | OpenAI credentials |
| `OPENAI_MODEL_TRIAGE`, `OPENAI_MODEL_DRAFTING` | `gpt-4o-mini` | OpenAI models per step |
| `ANTHROPIC_API_KEY` | | Anthropic credentials |
| `ANTHROPIC_MODEL_TRIAGE`, `ANTHROPIC_MODEL_DRAFTING` | `claude-opus-5-5` | Anthropic models per step |
| `ANTHROPIC_EFFORT` | `low` | `output_config.effort` for both steps |
| `ANTHROPIC_REFUSAL_FALLBACK` | `true` | Server-side refusal fallback (beta endpoint) |
| `LLM_TIMEOUT_SECONDS` | `30` | Per-request timeout for LLM SDK clients |
| `LLM_SDK_MAX_RETRIES` | `1` | SDK-level retries (Celery handles longer backoff) |
| `LLM_PRICE_OVERRIDES` | `{}` | JSON `{"model": [input_usd_per_mtok, output_usd_per_mtok]}` |
| `TASK_MAX_RETRIES` | `5` | Celery retries for transient failures |
| `TASK_RETRY_BACKOFF_SECONDS` / `TASK_RETRY_BACKOFF_MAX_SECONDS` | `2` / `300` | Backoff factor and cap |
| `TASK_SOFT_TIME_LIMIT_SECONDS` / `TASK_TIME_LIMIT_SECONDS` | `120` / `150` | Per-task time limits |
| `LOG_LEVEL` / `LOG_FORMAT` | `INFO` / `json` | `LOG_FORMAT=text` for terminals |
| `METRICS_ENABLED` | `true` | Serve `/metrics` (API) and start the worker's metrics server |
| `METRICS_TOKEN` | empty | When set (16+ chars), metrics need `Authorization: Bearer <token>` instead of an API key |
| `METRICS_PUBLIC` | `false` | Serve metrics without credentials; only on a private network. Can't be combined with `METRICS_TOKEN` |
| `WORKER_METRICS_PORT` / `WORKER_METRICS_ADDR` | `9101` / `127.0.0.1` | Worker metrics server; port `0` disables it. Compose binds `0.0.0.0` without publishing the port |
| `PROMETHEUS_MULTIPROC_DIR` | unset | Empty, process-private directory for prometheus_client's multiprocess mode. Needed by the worker with the prefork pool, and by the API with `uvicorn --workers N` |

## API

```bash
API=http://localhost:8000
KEY=your-api-key        # write scope: everything below
READ_KEY=viewer-key     # read scope: GET requests only

# Create a ticket (processing happens asynchronously)
curl -s -X POST $API/tickets \
  -H "Content-Type: application/json" -H "X-API-Key: $KEY" -H "X-Request-ID: demo-1" \
  -d '{"subject": "Charged twice", "body": "I was billed twice for March.", "channel": "email"}'

# Safe to retry: the same Idempotency-Key and body return the original ticket
# (201 the first time, then 200 with "Idempotent-Replayed: true"); the same key
# with a different body is a 422. Keys are per API key and expire after 24 h.
curl -s -i -X POST $API/tickets \
  -H "Content-Type: application/json" -H "X-API-Key: $KEY" -H "Idempotency-Key: order-1234-retry" \
  -d '{"subject": "Charged twice", "body": "I was billed twice for March."}'

# Read it back: triage, routing, draft, plus status / triage_status / routing_status /
# drafting_status / attempts / last_error. Reads need a key too; read scope is enough.
curl -s $API/tickets/<id> -H "X-API-Key: $READ_KEY"

# Audit trail, including per-call tokens and estimated cost
curl -s $API/tickets/<id>/audit -H "X-API-Key: $READ_KEY"

# List the 100 newest tickets
curl -s $API/tickets -H "X-API-Key: $READ_KEY"

# Without a key: 401. A read-only key on a write endpoint: 403.
curl -s -o /dev/null -w "%{http_code}\n" $API/tickets                                  # 401
curl -s -o /dev/null -w "%{http_code}\n" -X POST $API/tickets -H "X-API-Key: $READ_KEY" \
  -H "Content-Type: application/json" -d '{"subject": "s", "body": "b"}'               # 403

# Re-queue a failed or never-enqueued ticket (completed steps are kept); 409 if already done
curl -s -X POST $API/tickets/<id>/reprocess -H "X-API-Key: $KEY"

# Probes (public, no key)
curl -s $API/healthz    # liveness, no dependencies
curl -s $API/readyz     # 200 when DB and Redis broker respond, otherwise 503 with per-check detail
```

Example audit event:

```json
{"event_type": "triage_completed",
 "payload": {"priority": "urgent", "category": "technical", "sentiment": "neutral",
             "needs_human": true, "summary": "Since 09:10 UTC every call returns HTTP 500.",
             "llm": {"provider": "fake", "model": "fake-heuristic-v1", "input_tokens": 110,
                     "output_tokens": 37, "latency_ms": 0, "cost_usd": 0.0}}}
```

Error responses: `401` missing or invalid key, `403` read-only key on a write endpoint, `413` body too large, `422` validation (subject 1-300 chars, body 1-20,000 chars, unknown fields rejected, `Idempotency-Key` not 1-255 printable ASCII characters, or a key reused with a different body), `503` no API keys configured.

Logs are JSON lines with `request_id` and `ticket_id` on every record. The request ID is either the caller's `X-Request-ID` or a generated one, it's echoed in the response, and it's passed to the worker, so one ID ties together the API and worker logs for a ticket.

## Observability

Logs are JSON lines with `request_id` and `ticket_id` on every record (see API above), the audit trail records every step and LLM call, and both processes expose Prometheus metrics.

**Two processes, two scrape targets.** The API serves `GET /metrics` on its own port. The Celery worker is a different process (a different container in compose), so it runs a small metrics server of its own on `WORKER_METRICS_PORT` (9101), started from the `worker_ready` signal in the worker's main process. Prometheus scrapes both and adds them up; `deploy/prometheus/prometheus.yml` has one job for each.

The worker's default prefork pool runs tasks in child processes, and a counter a child increments is invisible to the parent. So the worker container sets `PROMETHEUS_MULTIPROC_DIR` to a tmpfs directory: every process writes its samples to files there and the worker's metrics server merges them on each scrape (prometheus_client's multiprocess mode). I chose a per-service server over one shared multiprocess directory read by the API for three reasons. The API and the worker are separate containers, so a shared directory would need a shared volume, and the files are named by PID, so two containers' processes with the same low PID would write into the same file. A worker on another host couldn't share it at all. And a scrape of the API shouldn't fail or slow down because of worker files. The cost is a second scrape target and a second port to keep off the internet. The tmpfs mount is private to the worker container and empty on every start, which multiprocess mode needs. Only counters and histograms are used, because multiprocess gauges would need clean-up when pool processes exit. The API runs as a single uvicorn process, so it needs none of this; with `uvicorn --workers N`, give it its own `PROMETHEUS_MULTIPROC_DIR` and `/metrics` merges its workers the same way.

**Access.** Metrics reveal traffic, error rates and spend, so `/metrics` is not public by default. The rules, applied the same way by the API and the worker's server:

| Setting | What a scrape needs |
|---|---|
| default | a read-scoped `X-API-Key` (or a write key), exactly like `GET /tickets`; `503` with no `API_KEYS`, open with `AUTH_DISABLED=true` |
| `METRICS_TOKEN=<16+ chars>` | `Authorization: Bearer <token>`; API keys are not accepted, and the token can't read tickets. This is what Prometheus sends (`authorization.credentials_file`) |
| `METRICS_PUBLIC=true` | nothing; for a private network where the port isn't reachable from outside. Only `/metrics` opens; tickets still need a key |
| `METRICS_ENABLED=false` | `/metrics` is `404` and the worker starts no server |

Setting both `METRICS_TOKEN` and `METRICS_PUBLIC` stops the API at start-up (the worker logs the error and serves no metrics). The worker's server binds to `127.0.0.1` unless `WORKER_METRICS_ADDR` says otherwise; compose binds `0.0.0.0` inside the container and doesn't publish 9101, and Prometheus itself is published on `127.0.0.1` only. `/metrics` is left out of the OpenAPI schema.

**Labels stay low-cardinality.** HTTP metrics use the route template (`/tickets/{ticket_id}`), never the raw path; requests that match no route are `route="unmatched"`, and unusual methods are `method="other"`. Step, outcome and result labels come from closed sets. Provider and model names are checked against a conservative pattern and capped at 25 distinct values per label per process; anything beyond that is `other`. No ticket ID, request ID, key or customer text is ever a label value, and the tests check that.

| Metric | Type | Labels | Meaning |
|---|---|---|---|
| `support_http_requests_total` | counter | `method`, `route`, `status` | API requests |
| `support_http_request_duration_seconds` | histogram | `method`, `route` | API latency |
| `support_tickets_ingested_total` | counter | `result`: `created`, `replayed`, `conflict` | `POST /tickets` outcomes, including `Idempotency-Key` replays and key-reused-with-another-body rejections |
| `support_ticket_enqueue_failures_total` | counter | | Tickets saved but not queued (broker down) |
| `support_pipeline_step_duration_seconds` | histogram | `step`: `triage`, `routing`, `drafting`; `outcome`: `completed`, `discarded`, `transient_error`, `error` | One run of one step. `discarded`: a concurrent run committed the step first |
| `support_pipeline_retries_total` | counter | `step` | Celery retries scheduled after a transient failure |
| `support_tickets_processed_total` | counter | `outcome`: `completed`, `failed`, `already_completed` | Task runs that finished a ticket, gave up on it, or found it already done (redelivery) |
| `support_llm_calls_total` | counter | `provider`, `model`, `purpose` | Successful LLM calls |
| `support_llm_tokens_total` | counter | `provider`, `model`, `purpose`, `kind`: `input`, `output` | Tokens |
| `support_llm_cost_usd_total` | counter | `provider`, `model`, `purpose` | Estimated cost, same price table as the audit log |
| `support_llm_unpriced_calls_total` | counter | `provider`, `model` | Calls whose model has no price, so they add nothing to the cost |
| `support_llm_call_duration_seconds` | histogram | `provider`, `model`, `purpose` | LLM latency as measured by the provider wrapper |

The API process also exports prometheus_client's default process and Python metrics. Some useful queries:

```promql
# p95 duration of each step over 5 minutes
histogram_quantile(0.95, sum by (le, step) (rate(support_pipeline_step_duration_seconds_bucket[5m])))
# Estimated spend per model over the last day
sum by (model) (increase(support_llm_cost_usd_total[1d]))
# Share of step runs hitting transient errors
sum by (step) (rate(support_pipeline_step_duration_seconds_count{outcome="transient_error"}[15m]))
  / sum by (step) (rate(support_pipeline_step_duration_seconds_count[15m]))
```

## Tests

```bash
.venv/bin/ruff check .
.venv/bin/python -m pytest                                    # SQLite, about 1 s
TEST_DATABASE_URL=postgresql+psycopg://user:pass@localhost:5432/support_test \
  .venv/bin/python -m pytest                                  # same suite on Postgres
```

226 tests cover:

- routing rules and legacy-category normalization
- strict schema generation and validation
- both SDK providers against fake clients (request shape, error classification, refusal and truncation handling)
- provider selection
- the Celery task run eagerly: idempotent reruns, resuming after completed steps, transient retries, exhausted retries, fail-fast permanent errors, the concurrent-completion guard
- the HTTP API through TestClient: auth, size limits, reprocess, enqueue failure
- read authentication and scopes: every read endpoint without a key, with a wrong key, with a read key and with each kind of write key; read-only keys on every write endpoint; public probes; the OpenAPI security scheme; `API_KEYS` parsing, malformed entries and backward compatibility of bare keys; the constant-time comparison checking every key
- idempotency keys: replay, body mismatch, per-API-key scoping, expiry and its setting, malformed keys, and a lost insert race (both simulated and with two concurrent requests)
- logging and health probes
- metrics: tickets processed by the eager task move step, retry, outcome, token and cost series (including retries, exhausted retries, permanent errors, a step lost to a concurrent run, replays and enqueue failures); route templates instead of raw paths, no ticket IDs in any series, closed label sets and the provider/model cap; `/metrics` auth in every mode on both the API and the worker's server; and samples from forked processes merged in multiprocess mode
- pricing
- migrations: models match the migrations, downgrade is clean, the `0002` backfill
- the eval harness

The schema used in tests is built by running the Alembic migrations, not `create_all`.

CI (`.github/workflows/ci.yml`) runs ruff, the suite on SQLite, and the suite on a Postgres 16 service after `alembic upgrade` / `check` / `downgrade` / `upgrade`. It also runs the eval harness with the fake provider.

## Evaluation

`evals/tickets.jsonl` has 34 synthetic tickets I wrote by hand (no customer data), labeled for priority, category and needs_human using the rubric in the triage schema. Some are deliberately ambiguous (a nonprofit-discount question, a GDPR deletion request, a lawyer's notice).

```bash
.venv/bin/python -m evals.run_eval                                # offline fake provider
.venv/bin/python -m evals.run_eval --provider openai --json report.json
.venv/bin/python -m evals.run_eval --provider anthropic
```

The report shows:

- per-field accuracy and exact match
- needs_human precision and recall
- confusion matrices for priority and category
- every mismatch
- total tokens and estimated cost

Real providers make one paid call per ticket.

These are the results with the fake keyword heuristic. They're a baseline and a check that the harness works, not a measure of LLM quality:

| Field | Fake provider |
|---|---|
| priority | 58.8% (20/34) |
| category | 79.4% (27/34) |
| needs_human | 76.5% (26/34); precision 0.83, recall 0.42 |
| all three correct | 38.2% (13/34) |

I haven't published numbers for OpenAI or Anthropic because I haven't run those evals. Run the commands above with your own key to get them.

## Limitations

- API keys are shared secrets from the environment. There are two scopes (`read`, `write`) but no per-tenant keys: any valid key sees every ticket. There's no rate limiting, so nothing slows down key guessing; use long random keys. Changing keys needs a restart.
- The dashboard is a single static page. Its key sits in `sessionStorage`, which any script running on the page can read, so it relies on the page loading only its own code and the scripts it pulls from CDNs (Tailwind's CDN build, unpinned). The key travels in a header on every request, so serve the API over HTTPS outside a local machine.
- A bare key can't contain `:` any more, because a colon now marks the `name:key:scope` format. Most such keys fail at start-up; one shaped exactly like `a:b:read` or `a:b:write` would be read as a named key with secret `b`. Keys generated with `openssl rand -hex` are unaffected.
- Two workers running the same ticket at once can both pay for an LLM call (correctness is protected; cost isn't).
- `Idempotency-Key` is opt-in: a client that retries `POST /tickets` without one still creates duplicates. Keys are scoped to the API key, so a client that rotates its key between a request and its retry gets a new ticket, and with `AUTH_DISABLED=true` every caller shares one scope. Expired rows are only replaced when the same key is reused; nothing purges them in the background yet (`expires_at` is indexed so a periodic `DELETE ... WHERE expires_at < now()` is cheap). A replay returns the ticket's current state, not a byte-for-byte copy of the first response.
- Triage is evaluated on only 34 synthetic tickets, labeled by one person. The drafting quality isn't evaluated at all.
- The cost estimate uses a hand-maintained price table and ignores cache discounts.
- Metrics are Prometheus only (no OpenTelemetry traces), and there are no alerting rules or dashboards in the repository. Counters start from zero when a process restarts, as usual for Prometheus; use `rate()` / `increase()`. Failed LLM calls report no usage, so they appear as `transient_error` / `error` step outcomes rather than in the LLM counters. When two runs race on a step, both calls are counted, because both were paid for. The cost metric has the same caveats as the audit log's estimate.
- The scrape config targets one worker by name. Several worker containers each serve their own metrics and would need DNS service discovery in `prometheus.yml`. Multiprocess mode writes one file per pool process, so with `--max-tasks-per-child` the directory grows until the worker restarts.
- I couldn't run Docker Compose in the environment where this was built. The compose file was checked with `docker compose config`, and the app and worker were run end to end with a real Celery worker, using Postgres as both the database and (through kombu's SQLAlchemy transport) the broker. Redis-specific behaviour is covered by unit tests with a stubbed client. The Prometheus service and its scrape config have only been checked with `docker compose config`; the worker's metrics server was checked against a real worker (solo pool, multiprocess mode on), and the merge across forked pool processes by a test.
- `docs/` contains the original planning notes (SRS, deployment sketch). They describe intentions, such as a Next.js frontend, that this repository doesn't implement.

## Roadmap

- Per-tenant keys; rate limiting
- Periodic purge of expired idempotency keys
- Per-step leases so concurrent duplicates don't pay twice
- Human approval workflow for drafts (approve/edit/send) with the audit trail
- Larger eval set with inter-annotator agreement, and a drafting rubric graded by people or an LLM judge
- Webhook/email ingestion

## License

MIT, see [LICENSE](LICENSE).
