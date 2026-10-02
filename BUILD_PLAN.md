# FSI AI Gateway -- Build Plan

## Context

The gateway ([app/main.py](app/main.py)) already intercepts every LLM request, routes it to MaaS or Anthropic, enforces budgets, caches responses, and exposes Prometheus counters. What is missing is **persistent, queryable telemetry** and the APIs and UI to consume it. Models.corp provides no consumer-facing usage API, so the gateway must capture and store all usage data itself as requests flow through.

Three RH AI Quickstart repos inform the design:

- **ai-observability-summarizer** -- reusable vLLM PromQL patterns and metrics catalogue (read-only observer, not in request path)
- **lls-observability** -- FSI compliance tracing stack (OTel + Tempo + Grafana)
- **vllm-semantic-router** -- Envoy-based semantic routing reference

When customers move from Models.corp to self-hosted OpenShift AI, the gateway will also scrape vLLM Prometheus metrics directly (TTFT, TPOT, KV-cache). The architecture must accommodate both modes.

---

## Architecture

```mermaid
flowchart TB
  subgraph clients [Clients]
    fsiApp[FSI Apps]
    dashboard[Admin Dashboard]
    devAPI[Developer API]
  end

  subgraph gateway [FSI AI Gateway - FastAPI]
    router[Semantic Router]
    security[Security Layer]
    cache[Semantic Cache - Redis]
    budget[Budget Manager]
    telCollector[Telemetry Collector]
    usageAPI[Usage and Billing API]
    promMetrics[Prometheus /metrics]
  end

  subgraph providers [LLM Providers]
    maas[Models.corp - MaaS]
    anthropic[Anthropic]
    future[Future: Self-Hosted RHOAI vLLM]
  end

  subgraph storage [Persistent Storage]
    pg[(PostgreSQL)]
    redis[(Redis)]
  end

  subgraph monitoring [Observability]
    prom[Prometheus]
    grafana[Grafana]
  end

  fsiApp -->|POST /v1/chat| router
  devAPI -->|POST /v1/chat| router
  dashboard -->|GET /v1/usage/*| usageAPI

  router --> security --> cache
  cache --> budget --> telCollector
  telCollector --> maas
  telCollector --> anthropic
  telCollector --> future

  telCollector -->|async write| pg
  budget --> redis
  cache --> redis
  usageAPI --> pg
  promMetrics --> prom --> grafana
```

---

## Phase 1: Telemetry Foundation

### 1a. PostgreSQL Schema

Add `app/database.py` (async SQLAlchemy + asyncpg) and `app/models.py` with these tables:

**`request_log`** -- one row per gateway request:

| Column | Type | Purpose |
|--------|------|---------|
| `id` | UUID PK | Unique request identifier |
| `timestamp` | TIMESTAMPTZ | Request time |
| `department` | VARCHAR | Tenant / department identifier |
| `user_id` | VARCHAR | Originating user |
| `route_classification` | VARCHAR | CX_SIMPLE, IT_COMPLEX, etc. |
| `provider` | VARCHAR | maas / anthropic |
| `model_name` | VARCHAR | Model used for inference |
| `prompt_tokens` | INTEGER | Input tokens |
| `completion_tokens` | INTEGER | Output tokens |
| `total_tokens` | INTEGER | Combined tokens |
| `estimated_cost_usd` | NUMERIC(10,6) | Cost from per-model rate table |
| `latency_ms` | INTEGER | End-to-end latency |
| `time_to_first_token_ms` | INTEGER | TTFT (streaming only) |
| `cache_hit` | BOOLEAN | Semantic cache hit |
| `pii_detected` | BOOLEAN | PII found in request |
| `safety_flagged` | BOOLEAN | Llama Guard flagged content |
| `status` | VARCHAR | success / error / blocked |

**`cost_rates`** -- per-model cost configuration:

| Column | Type | Purpose |
|--------|------|---------|
| `model_name` | VARCHAR PK | Model identifier |
| `input_cost_per_million` | NUMERIC(10,6) | Cost per 1M input tokens |
| `output_cost_per_million` | NUMERIC(10,6) | Cost per 1M output tokens |
| `provider` | VARCHAR | maas / anthropic |
| `effective_date` | DATE | When this rate takes effect |

**`deployment_config`** -- T-shirt size presets:

| Column | Type | Purpose |
|--------|------|---------|
| `size_name` | VARCHAR PK | small / medium / large |
| `max_replicas` | INTEGER | Pod replica ceiling |
| `cpu_limit` | VARCHAR | CPU limit per pod |
| `memory_limit` | VARCHAR | Memory limit per pod |
| `gpu_count` | INTEGER | GPUs per pod |
| `max_concurrent_requests` | INTEGER | Concurrency ceiling |

Indexes: `(department, timestamp)`, `(model_name, timestamp)`, `(provider, timestamp)`.

### 1b. Instrument the Request Pipeline

In [app/main.py](app/main.py), after the LLM response is received and the budget is recorded (around the existing `budget_manager.record_usage()` call), add an async write to PostgreSQL via the telemetry collector. This must be non-blocking (`asyncio.create_task()` with error handling) so a database outage does not break inference.

### 1c. Database Lifecycle

- Add `alembic` for schema migrations.
- Add OpenShift manifest `openshift/postgres.yaml` (StatefulSet, PVC, Service).
- Add `DATABASE_URL` to [app/config.py](app/config.py) settings.

**Files to create or modify:**

| Action | File |
|--------|------|
| Create | `app/database.py`, `app/models.py`, `app/telemetry.py` |
| Create | `alembic/` directory with initial migration |
| Create | `openshift/postgres.yaml` |
| Modify | `app/config.py`, `app/main.py`, `requirements.txt` |

---

## Phase 2: Usage and Billing API

New endpoints in `app/usage_routes.py`, registered on the FastAPI app:

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/v1/usage/summary` | GET | Aggregated totals (tokens, cost, request count) grouped by department, model, provider; filterable by time range |
| `/v1/usage/details` | GET | Paginated per-request log with filters (department, model, date range, status) |
| `/v1/usage/models` | GET | Per-model breakdown: total tokens, request count, p50/p95/p99 latency, cache-hit rate |
| `/v1/billing/estimate` | GET | Estimated cost by department and period, using `cost_rates` table |
| `/v1/billing/budget-status` | GET | Current period spend vs configured budget per department (joins PostgreSQL aggregates with Redis budget counters) |
| `/v1/usage/export` | GET | CSV export of usage data for a given department and time range (show-back reporting) |

**Files to create or modify:**

| Action | File |
|--------|------|
| Create | `app/usage_routes.py`, `app/billing.py` |
| Modify | `app/main.py` (register new router) |

---

## Phase 3: Dashboard

Extend the React app in `demo/src/` with new views:

- **Usage Overview** -- time-series charts (tokens, requests, cost) with department and model filters; use the existing tab-based layout in App.jsx
- **Billing View** -- department-level cost table, budget burn-rate gauge, export-to-CSV button
- **Model Performance** -- latency percentiles, cache-hit rates, error rates per model
- **Admin Panel** -- deployment size selector (S/M/L), cost-rate editor, budget configuration

All views consume the Phase 2 API endpoints. Use Chart.js (already loaded via CDN in the demo).

**Files to create or modify:**

| Action | File |
|--------|------|
| Modify | `demo/src/App.jsx` -- add new tabs and views |
| Create | `demo/src/UsageDashboard.jsx` |
| Create | `demo/src/BillingView.jsx` |
| Create | `demo/src/ModelPerformance.jsx` |
| Create | `demo/src/AdminPanel.jsx` |

---

## Phase 4: Deployment Sizes and OpenShift

### 4a. T-Shirt Sizing

Create three OpenShift deployment overlays (Kustomize) under `openshift/sizes/`:

| Size | Replicas | CPU | Memory | Redis | PostgreSQL PVC | Target Workload |
|------|----------|-----|--------|-------|----------------|-----------------|
| Small | 1 | 500m | 512Mi | 256MB | 1Gi | Dev/POC, under 100 req/min |
| Medium | 3 | 1000m | 1Gi | 1GB | 10Gi | Department-level, under 1000 req/min |
| Large | 5+ | 2000m | 2Gi | 2GB HA | 50Gi HA | Enterprise-wide, 1000+ req/min |

### 4b. Updated deploy.sh

Extend [deploy.sh](deploy.sh) to accept a `--size` flag and apply the corresponding overlay.

**Files to create or modify:**

| Action | File |
|--------|------|
| Create | `openshift/sizes/{small,medium,large}/` with kustomization overlays |
| Modify | `deploy.sh` |

---

## Phase 5: Developer Experience and Quality

| Deliverable | Description |
|-------------|-------------|
| `README.md` | Architecture overview, quickstart, API reference, deployment guide |
| `.env.example` | All required and optional environment variables with comments |
| OpenAPI spec | Export and commit the auto-generated spec from FastAPI (`/openapi.json`) |
| Test suite | `tests/` with pytest fixtures; unit tests for telemetry collector, billing calculations, usage API; integration tests against a test PostgreSQL |
| CI pipeline | `.github/workflows/ci.yml`: lint (ruff), type-check (mypy), test (pytest), container build |
| Cleanup | Remove root `App.jsx` (stray duplicate of `demo/src/App.jsx`) |

---

## Phase 6: Future -- OpenShift AI Native Telemetry (Design Only)

When FSI customers self-host models on OpenShift AI (instead of using Models.corp), the gateway can additionally:

- **Scrape vLLM Prometheus metrics** (TTFT, TPOT, KV-cache utilization, queue depth) using the metric patterns from `ai-observability-summarizer`
- **Ingest OpenTelemetry traces** from vLLM for distributed tracing (following the `lls-observability` pattern)
- **Expose a NL-to-PromQL interface** (inspired by `ai-observability-summarizer`'s "chat with Prometheus") so admins can query infrastructure metrics in plain language
- **Integrate with RHOAI MaaS CRDs** (`MaaSSubscription`, `TokenRateLimitPolicy`) for native quota and rate-limit enforcement

This phase is design-only for now; implementation depends on customer deployment topology.

---

## Dependency Additions

Add to `requirements.txt`:

| Package | Purpose |
|---------|---------|
| `sqlalchemy[asyncio]>=2.0` | Async ORM |
| `asyncpg>=0.29` | PostgreSQL async driver |
| `alembic>=1.13` | Schema migrations |
| `greenlet>=3.0` | Required by async SQLAlchemy |

---

## Key Design Decisions

1. **PostgreSQL over TimescaleDB** -- standard PostgreSQL is sufficient for the expected query patterns (time-range aggregations with department/model filters). TimescaleDB can be added later if hypertable partitioning becomes necessary at scale.

2. **Async writes** -- telemetry writes must not block the response path. Use `asyncio.create_task()` with error handling so a database outage does not break inference.

3. **Dual storage** -- Redis remains for ephemeral budget counters and semantic cache (sub-millisecond access). PostgreSQL handles durable, queryable telemetry.

4. **Cost model is gateway-defined** -- since Models.corp has no per-model pricing and self-hosted models have infrastructure-based costs, the gateway maintains its own `cost_rates` table that admins configure per deployment.
