# Airline Revenue Management — Phased Development Plan

> Project: 372-airline-revenue-management · Created: 2026-05-30
> Purpose: Provide sufficient detail for Claude Code (Opus) to implement each phase end-to-end.

This plan synthesises `research.md`, `features.md`, `standards.md`, `README.md`, and the three
`data-model-suggestion-*.md` files into a concrete, phased implementation specification for an
open, AI-native airline revenue management (RM) platform. The target user is the long tail of
regional, low-cost, and start-up carriers priced out of Amadeus / Sabre / PROS, plus full-service
carriers wanting an open alternative to rule-based optimisation.

---

## Core Architectural Decision: Event-Sourced Core + Projection Read Models

The single most important architectural decision is to adopt the **event-sourced / audit-first**
model (`data-model-suggestion-3.md`) as the system of record, combined with the
**flight-aggregate projection** read model (the spirit of `data-model-suggestion-2.md`) for the
low-latency pricing API path.

Rationale — every differentiator the project is built on maps directly onto event sourcing:

| Requirement (from research/features) | Why event sourcing serves it |
|--------------------------------------|------------------------------|
| Simulation / back-test environment for RM policy evaluation | Replay a flight's event stream under an alternative policy — native, not bolted on |
| Glass Box explainability per pricing decision | `causation_id` chains trace forecast → booking → competitive signal → price |
| ML training corpus (deep learning forecaster, RL overbooking) | Event streams *are* the training sequences |
| Full pricing provenance / ISO 27001 audit trail | Immutable, append-only, tamper-evident event log |
| Sub-millisecond pricing reads | `rm_flight_control` projection is a single-row pre-aggregate read |
| Model governance / drift monitoring | `rm_forecast_accuracy` projection captures forecast-vs-actual over the booking curve |

The classical normalized model (`suggestion-1`) is *not* chosen as the primary store, but its
ATPCO-aligned `fare_classes` field conventions and AIDM entity naming are adopted inside event
payloads and projections to keep fare-filing interoperability.

---

## Technology Decisions

| Concern | Choice | Rationale |
|---------|--------|-----------|
| Primary language | **Python 3.12** | The heart of the product is ML demand forecasting, Bayesian/RL overbooking, and LLM-driven explainability. Python owns this ecosystem (PyMC, scikit-learn, PyTorch, statsmodels, OR-Tools). It also has mature airline/IATA tooling and the Anthropic SDK. |
| Performance-critical pricing path | **Python with optional Rust extension (PyO3) deferred** | Bid-price reads come from a pre-computed projection + Redis cache, so Python + async is sufficient for the MVP latency target (p99 < 50 ms). A Rust hot-path is noted as a backlog optimisation, not an MVP need. |
| API framework | **FastAPI** | Native async (needed for high-throughput pricing requests), automatic **OpenAPI 3.1** generation (a `standards.md` requirement), Pydantic v2 request/response validation, and first-class dependency injection for auth. |
| Data validation / DTOs | **Pydantic v2** | Single source of truth for event payloads, API schemas, and config. Serialises to JSON Schema (Draft 2020-12) for contract testing. |
| System-of-record DB | **PostgreSQL 16** | Event store needs append-only writes, JSONB event payloads, table partitioning by time, and strong consistency for the optimistic-concurrency `(stream_type, stream_id, sequence_no)` constraint. All three data models assume Postgres semantics. |
| Migrations | **Alembic** | Standard for SQLAlchemy; versioned, reviewable DDL. |
| DB access | **SQLAlchemy 2.0 (async) + asyncpg** | Async driver to match FastAPI; Core (not heavy ORM) for the event store to keep writes fast; ORM for projection reads. |
| Read-path cache / pricing hot store | **Redis 7** | Sub-millisecond bid-price / continuous-price lookups; also backs the task queue and pub/sub for projection invalidation. |
| Task queue / async workers | **Celery + Redis broker** (or **arq** for lighter footprint) | Forecast computation, projection rebuilds, ATPCO sync, and competitive-feed ingestion are async background jobs. Celery chosen for mature scheduling (Celery Beat) needed for the periodic forecast/optimisation cron. |
| Stream / projection processing | **In-process projection workers** (Celery tasks reading `event_store` via `projection_checkpoints`) | Avoids a Kafka dependency for the MVP while keeping the event-sourced design. Kafka noted as a scale-out backlog item. |
| ML — forecasting | **statsmodels + scikit-learn (MVP); PyTorch (v1.1 deep learning)** | Start with explainable classical models (ARIMA/ETS booking curves, gradient-boosted regressors) and an ensemble; add deep learning once data volume justifies it. |
| Optimisation — bid prices / EMSR / network LP | **OR-Tools (LP/MIP) + NumPy/SciPy (EMSR-b closed form)** | EMSR-b is a closed-form heun computation; network displacement is a deterministic LP. OR-Tools is open-source, fast, and battle-tested. |
| Bayesian / probabilistic overbooking | **SciPy / NumPy (MVP closed-form); PyMC (Bayesian update); RL via Stable-Baselines3 (backlog)** | No-show modelling is a binomial/normal-approximation closed form for MVP; Bayesian updating layered on; RL agent is a backlog differentiator. |
| LLM / explainability + analyst copilot | **Anthropic Claude API (Messages API, with prompt caching)** | "Glass Box" narratives and the conversational analyst interface. Provider-pluggable behind an interface so self-hosted carriers can swap in a local model. |
| AI tool exposure | **MCP server (Model Context Protocol)** | `standards.md` flags MCP as the emerging RM↔LLM integration standard (Sabre 2026). Expose RM read models + safe actions as MCP tools. |
| Frontend | **Next.js 15 (React, App Router) + TypeScript + shadcn/ui + Tailwind** | Analyst workbench is a data-dense dashboard SPA; server components for fast initial loads, client components for interactive drill-down. Recharts/visx for KPI charts. |
| Auth | **OAuth 2.0 (RFC 6749) + OpenID Connect** via **Authlib** (server) / NextAuth (client) | `standards.md` mandates OAuth2 for partner/PSS access and OIDC for analyst login. JWT access tokens, scope-based authorisation. |
| Multi-tenancy | **Row-level `airline_id` scoping + Postgres RLS policies** | Every table carries `airline_id`; RLS enforces tenant isolation defence-in-depth. |
| Distribution standards | **IATA NDC 21.3 / ONE Order XML; ATPCO fare records; CloudEvents 1.0 event envelope** | NDC/ONE Order for offer/order output; ATPCO for fare filing; CloudEvents for the event envelope (from `suggestion-3`). |
| Serialisation (internal hot path) | **Protocol Buffers (protobuf)** for the pricing wire format | `standards.md` notes binary protocols for high-throughput pricing; protobuf for the optional gRPC pricing endpoint. |
| Containerisation | **Docker + docker-compose (dev), Helm chart (prod, backlog)** | Self-hosted + cloud deployment are both first-class (README). |
| Testing | **pytest + pytest-asyncio + hypothesis + testcontainers** | Property-based tests for optimisation invariants; testcontainers for real-Postgres/Redis integration tests. Playwright for frontend E2E. |
| Code quality | **ruff (lint+format), mypy (strict), pre-commit** | Standard modern Python toolchain. |
| Package manager | **uv** | Fast, reproducible Python dependency management. |
| Observability | **OpenTelemetry + Prometheus + structured JSON logging** | Pricing latency SLA monitoring is a hard requirement; trace every pricing decision. |
| CI | **GitHub Actions** | Lint, type-check, test, build, publish OpenAPI spec. |

### Project Structure

```
airline-revenue-management/
├── pyproject.toml
├── uv.lock
├── Dockerfile
├── docker-compose.yml                 # postgres, redis, api, worker, frontend
├── alembic.ini
├── .pre-commit-config.yaml
├── README.md
├── openapi/
│   └── airline-rm.openapi.json        # generated, committed for partner SDKs
├── proto/
│   └── pricing.proto                  # protobuf wire format for hot-path pricing
├── migrations/                        # Alembic versions
│   └── versions/
├── src/
│   └── arm/                           # "airline revenue management" package
│       ├── __init__.py
│       ├── config.py                  # Pydantic Settings (env-driven)
│       ├── main.py                    # FastAPI app factory
│       ├── db.py                      # async engine/session, RLS context
│       ├── auth/                      # OAuth2/OIDC, scopes, RLS tenant context
│       │   ├── deps.py
│       │   └── scopes.py
│       ├── events/                    # event-sourcing core
│       │   ├── envelope.py            # CloudEvents envelope (Pydantic)
│       │   ├── types.py               # event type registry + payload models
│       │   ├── store.py               # append, read_stream, optimistic concurrency
│       │   ├── snapshots.py
│       │   └── replay.py              # generic stream replay
│       ├── projections/               # read-model builders
│       │   ├── base.py                # checkpoint-driven projector ABC
│       │   ├── flight_control.py
│       │   ├── market_dashboard.py
│       │   ├── pricing_history.py
│       │   ├── forecast_accuracy.py
│       │   └── analyst_workbench.py
│       ├── domain/                    # aggregates + command handlers
│       │   ├── airline.py
│       │   ├── market.py
│       │   ├── flight.py
│       │   ├── booking.py
│       │   └── group.py
│       ├── forecasting/               # demand forecasting engine
│       │   ├── base.py                # ForecastModel protocol
│       │   ├── booking_curve.py       # unconstraining + curve models
│       │   ├── classical.py           # ARIMA/ETS
│       │   ├── ensemble.py
│       │   ├── thin_route.py          # cluster/pooled/prior fallbacks
│       │   ├── deep.py                # PyTorch (v1.1)
│       │   └── bias.py                # bias detection + recalibration trigger
│       ├── optimization/              # inventory + pricing optimisation
│       │   ├── emsr.py                # EMSR-b leg-level
│       │   ├── network_lp.py          # O&D network bid prices (v1.1)
│       │   ├── bid_price.py           # bid-price computation + control
│       │   ├── continuous.py          # classless continuous pricing
│       │   └── overbooking.py         # no-show/cancel models + booking limits
│       ├── pricing_api/               # real-time pricing
│       │   ├── service.py             # read projection + cache, decide price
│       │   ├── cache.py               # Redis hot store
│       │   └── grpc_server.py         # optional protobuf endpoint (v1.1)
│       ├── ai/                        # LLM layer
│       │   ├── client.py              # provider-pluggable LLM interface
│       │   ├── explain.py             # Glass Box narrative generation
│       │   ├── copilot.py             # NL analyst interface (backlog)
│       │   └── prompts/               # prompt templates
│       ├── connectors/                # external integrations
│       │   ├── base.py                # PSSConnector protocol
│       │   ├── amadeus.py
│       │   ├── sabre.py
│       │   ├── navitaire.py
│       │   ├── atpco.py               # fare filing (v1.1)
│       │   ├── ndc.py                 # NDC 21.3 / ONE Order offer output (v1.1)
│       │   ├── oag.py                 # schedule ingestion
│       │   └── competitive.py         # INFARE/competitive feed ingestion (v1.1)
│       ├── simulation/                # back-test environment (v1.1)
│       │   └── backtest.py
│       ├── mcp/                       # MCP server exposing RM data/actions
│       │   └── server.py
│       ├── api/                       # FastAPI routers
│       │   ├── flights.py
│       │   ├── markets.py
│       │   ├── forecasts.py
│       │   ├── pricing.py
│       │   ├── overbooking.py
│       │   ├── overrides.py
│       │   ├── suggestions.py
│       │   ├── reports.py
│       │   └── webhooks.py            # booking/competitive ingestion
│       ├── workers/                   # Celery tasks + Beat schedule
│       │   ├── celery_app.py
│       │   ├── forecasting_tasks.py
│       │   ├── optimization_tasks.py
│       │   └── projection_tasks.py
│       └── telemetry.py               # OpenTelemetry + Prometheus setup
├── frontend/                          # Next.js analyst workbench
│   ├── package.json
│   ├── app/
│   │   ├── (dashboard)/
│   │   │   ├── workbench/             # exception list
│   │   │   ├── flights/[id]/          # flight control page
│   │   │   ├── markets/[id]/
│   │   │   └── reports/
│   │   └── api/auth/                  # NextAuth OIDC
│   ├── components/
│   └── lib/api-client.ts             # generated from OpenAPI spec
├── tests/
│   ├── unit/
│   ├── integration/
│   ├── e2e/
│   └── fixtures/                      # sample flights, bookings, fare data
└── scripts/
    ├── seed_demo_airline.py
    └── generate_synthetic_bookings.py
```

---

## Phase 1: Foundation — Project Skeleton, Config, DB, Event Store

### Purpose
Establish the runnable skeleton: the FastAPI app, configuration, the Postgres event store with
optimistic concurrency, the CloudEvents envelope, and the typed event registry. After this phase
the system can append and read events for any stream — the substrate every later phase builds on.

### Tasks

#### 1.1 — Project scaffolding, config, and tooling

**What**: Create the package, dependency manifest, Docker setup, and a typed settings object.

**Design**:
- `pyproject.toml` with dependencies (fastapi, uvicorn, pydantic, sqlalchemy[asyncio], asyncpg, alembic, redis, celery, anthropic, or-tools, statsmodels, scikit-learn, authlib, opentelemetry-*). Dev extras: pytest, pytest-asyncio, hypothesis, testcontainers, ruff, mypy.
- `arm/config.py`:

```python
from pydantic_settings import BaseSettings, SettingsConfigDict

class Settings(BaseSettings):
    model_config = SettingsConfigDict(env_prefix="ARM_", env_file=".env")
    database_url: str
    redis_url: str = "redis://localhost:6379/0"
    environment: str = "development"          # development|staging|production
    jwt_issuer: str = "https://auth.local"
    jwt_audience: str = "airline-rm"
    oidc_jwks_url: str | None = None
    llm_provider: str = "anthropic"           # anthropic|local|none
    anthropic_api_key: str | None = None
    pricing_cache_ttl_seconds: int = 300
    default_currency: str = "USD"

def get_settings() -> Settings: ...           # lru_cache'd
```

- `docker-compose.yml` services: `postgres:16`, `redis:7`, `api`, `worker`, `frontend`.
- `Dockerfile` multi-stage (uv build → slim runtime).

**Testing**:
- `Unit: get_settings() with env vars set → Settings with correct typed values`
- `Unit: missing ARM_DATABASE_URL → ValidationError naming the field`
- `Integration: docker-compose up → /healthz returns 200` (smoke, CI-gated)

#### 1.2 — CloudEvents envelope and event type registry

**What**: Pydantic models for the event envelope plus a registry mapping `event_type` → payload model.

**Design**:

```python
from pydantic import BaseModel
from datetime import datetime
from uuid import UUID
from typing import Literal, Any

StreamType = Literal["airline","market","flight","forecast",
                     "pricing","booking","competitive","ai","config"]
ActorType  = Literal["analyst","system","ai","pss_connector","gds",
                     "ndc_channel","api_client","scheduler","atpco_sync","competitive_feed"]

class EventEnvelope(BaseModel):
    stream_type: StreamType
    stream_id: UUID
    sequence_no: int                      # expected sequence for optimistic concurrency
    event_type: str                       # e.g. "rm.pricing.bid_price_updated"
    event_data: dict[str, Any]
    metadata: dict[str, Any] = {}
    ce_source: str
    ce_type: str
    ce_specversion: str = "1.0"
    ce_time: datetime
    actor_id: UUID | None = None
    actor_type: ActorType
    airline_id: UUID
    correlation_id: UUID | None = None
    causation_id: UUID | None = None

# registry
EVENT_PAYLOADS: dict[str, type[BaseModel]] = {}
def register_event(event_type: str):
    def deco(model: type[BaseModel]): EVENT_PAYLOADS[event_type] = model; return model
    return deco
```

- Each event payload (e.g. `FlightScheduled`, `BookingCreated`, `BidPriceUpdated`) is a Pydantic model registered against its `event_type`, drawn from the Event Taxonomy in `data-model-suggestion-3.md`.

**Testing**:
- `Unit: register_event + validate known payload → payload model instance`
- `Unit: unknown event_type lookup → KeyError surfaced as RegistryError`
- `Unit: envelope round-trips JSON (model_dump_json → model_validate_json) identically`

#### 1.3 — Event store schema, append, and read

**What**: Postgres DDL + async append/read with optimistic concurrency control.

**Design**:
- Migration creates `event_store` (partitioned by `ce_time` monthly), `stream_snapshots`, `projection_checkpoints` per `suggestion-3` DDL, plus a default partition + a partition-creation helper.
- `events/store.py`:

```python
class ConcurrencyError(Exception): ...

class EventStore:
    async def append(self, env: EventEnvelope) -> UUID:
        """Insert with UNIQUE(stream_type,stream_id,sequence_no).
        On unique violation → ConcurrencyError."""
    async def append_batch(self, envs: list[EventEnvelope]) -> list[UUID]: ...
    async def read_stream(self, stream_type: StreamType, stream_id: UUID,
                          from_seq: int = 0) -> list[EventEnvelope]: ...
    async def read_by_correlation(self, correlation_id: UUID) -> list[EventEnvelope]: ...
    async def current_sequence(self, stream_type, stream_id) -> int: ...
```

- Sequence assignment: caller reads `current_sequence`, passes `sequence_no = current+1`; DB unique constraint is the concurrency guard.
- Append validates `event_data` against `EVENT_PAYLOADS[event_type]` before insert.

**Testing**:
- `Integration (testcontainers PG): append 3 events to a stream → read_stream returns them ordered by sequence_no`
- `Integration: two concurrent appends at same sequence_no → exactly one succeeds, other raises ConcurrencyError`
- `Integration: append with payload failing its registered model → ValidationError, nothing written`
- `Integration: read_by_correlation returns cross-stream events sharing correlation_id ordered by ce_time`
- `Unit: append rejects event_type absent from registry`

#### 1.4 — Generic stream replay + snapshotting

**What**: Replay a stream into an aggregate state; snapshot to bound replay cost.

**Design**:

```python
class Aggregate(Protocol):
    sequence_no: int
    def apply(self, env: EventEnvelope) -> None: ...

async def load_aggregate(store, snapshots, agg_cls, stream_type, stream_id) -> Aggregate:
    snap = await snapshots.latest(stream_type, stream_id)
    agg = agg_cls.from_snapshot(snap) if snap else agg_cls.empty()
    for env in await store.read_stream(stream_type, stream_id, from_seq=agg.sequence_no):
        agg.apply(env)
    return agg
```

- Snapshot policy: write a snapshot every N events (configurable, default 100).

**Testing**:
- `Unit: load_aggregate with no snapshot replays all events`
- `Unit: load_aggregate with snapshot at seq 100 replays only events > 100`
- `Property (hypothesis): for any event sequence, replay-from-snapshot == replay-from-zero`

---

## Phase 2: Domain Aggregates — Airlines, Markets, Flights, Bookings

### Purpose
Model the core RM entities as event-sourced aggregates with command handlers. After this phase the
system can onboard an airline, define markets and flights, and ingest bookings as events — giving
the demand signal that forecasting and pricing consume.

### Tasks

#### 2.1 — Airline (tenant) aggregate and onboarding

**What**: Commands to register an airline and update RM policy/config; emits config-stream events.

**Design**:
- Commands: `RegisterAirline`, `UpdateRMPolicy`, `ConfigurePSSConnector`.
- Events: `airline.registered`, `config.rm_policy_updated`, `config.pss_connector_configured`.
- `Airline` aggregate state holds `iata_code`, `airline_type`, `pss_provider`, and a `settings` dict mirroring `suggestion-2`'s `settings_json` (default_overbooking_pct, forecast_model, pricing_mode, min_bid_price_cents, spill/spoilage thresholds, competitive_data_sources).
- Settings validated by a `RMPolicy` Pydantic model with defaults.

**Testing**:
- `Unit: RegisterAirline → airline.registered event with iata_code, type`
- `Unit: UpdateRMPolicy with out-of-range overbooking_pct (>30) → ValidationError`
- `Integration: register then load_aggregate → settings reflect last policy update`

#### 2.2 — Market aggregate

**What**: O&D market creation and demand/competition characterisation.

**Design**:
- Commands: `CreateMarket`, `UpdateDemandPattern`, `AssessCompetition`, `FlagThinRoute`.
- Events: `market.created`, `market.demand_pattern_updated`, `market.competition_assessed`, `market.thin_route_flagged`.
- State carries `characteristics` (distance, competition_level, seasonality, tags), `demand_patterns` (dow_factor, elasticity_estimate, channel_mix, connecting_pct), per `suggestion-2` market JSON.
- `is_thin_route` derived: set when `data_points_available < thin_route_threshold` (default 200 historical bookings) — recorded explicitly via `market.thin_route_flagged`.

**Testing**:
- `Unit: CreateMarket nonstop JFK-LAX → market.created with correct O&D`
- `Unit: FlagThinRoute records reason + data_points_available`
- `Integration: replay market stream → characteristics + demand_patterns merged correctly`

#### 2.3 — Flight aggregate and lifecycle

**What**: Flight scheduling and lifecycle state machine.

**Design**:
- State machine: `scheduled → open_for_sale → closed → departed` (with `cancelled` reachable from any pre-departure state).
- Commands: `ScheduleFlight`, `OpenForSale`, `ChangeEquipment`, `AddCodeshare`, `CloseFlight`, `DepartFlight`, `CancelFlight`.
- Events: `flight.scheduled`, `flight.opened_for_sale`, `flight.equipment_changed`, `flight.codeshare_added`, `flight.cancelled`, `flight.departed`, `flight.performance_calculated`.
- `flight.scheduled` payload: flight_number, departure_date, origin, destination, aircraft_type, total_capacity, `cabin_config` (`{"J":42,"Y":180}`), legs.
- Invalid transitions (e.g. `OpenForSale` on a `departed` flight) raise `InvalidTransition`.

**Testing**:
- `Unit: ScheduleFlight → flight.scheduled; status == scheduled`
- `Unit: DepartFlight before OpenForSale → InvalidTransition`
- `Unit: ChangeEquipment emits equipment_changed with capacity_delta; cabin_config updated`
- `Property: any valid command sequence leaves status in the allowed state set`

#### 2.4 — Booking ingestion (aggregated, GDPR-safe)

**What**: Ingest booking lifecycle events carrying counts and revenue only — never passenger PII.

**Design**:
- Commands/events from the Booking Stream: `booking.created`, `booking.cancelled`, `booking.no_show`, `booking.upgraded`, `booking.ancillary_added`, `booking.group_block_requested`, `booking.group_confirmed`, `booking.group_released`.
- `booking.created` payload: flight_id, booking_class, cabin, pax_count, revenue_cents, currency, channel (`gds|ndc|direct_web|direct_app|ota|corporate|group`), advance_purchase_days, length_of_stay_days, is_connecting, connection_flight_ids.
- **GDPR guard**: a payload-validation hook rejects any field matching a PII blocklist (name, email, passport, dob, frequent_flyer_number) — enforces data minimisation at the boundary.

**Testing**:
- `Unit: booking.created with PII field → ValidationError (PIIRejected)`
- `Unit: booking.cancelled references prior booking event; reduces booked count on replay`
- `Integration: ingest 50 booking events for a flight → flight booking aggregate counts match`

---

## Phase 3: Projections — Flight Control & Analyst Workbench Read Models

### Purpose
Build the checkpoint-driven projection workers that turn the event stream into the fast read models
(`rm_flight_control`, `rm_market_dashboard`, `rm_analyst_workbench`). This is what makes the
analyst workbench and the pricing API fast. After this phase, querying current flight state is a
single indexed row read.

### Tasks

#### 3.1 — Projection framework (checkpoint-driven projector)

**What**: A base projector that consumes new events since its checkpoint and updates a read model idempotently.

**Design**:

```python
class Projector(ABC):
    name: str
    handled_streams: set[StreamType]
    @abstractmethod
    async def apply(self, env: EventEnvelope, conn) -> None: ...
    async def run_once(self, store, conn) -> int:
        cp = await load_checkpoint(self.name, conn)
        events = await store.read_after(cp.last_event_id, self.handled_streams)
        for env in events:
            await self.apply(env, conn)            # idempotent upsert
            await save_checkpoint(self.name, env, conn)
        return len(events)
```

- Runs as a Celery Beat task every few seconds (configurable) and on-demand after writes via Redis pub/sub for low projection lag.
- Idempotency: every `apply` is an UPSERT keyed by the read model's PK; re-processing an event is a no-op.

**Testing**:
- `Integration: process same event twice → read model identical (idempotent)`
- `Integration: checkpoint advances; second run_once processes only new events`
- `Integration: crash mid-batch (simulated) → re-run resumes without data loss`

#### 3.2 — `rm_flight_control` projection

**What**: The primary flight read model powering the workbench and pricing API.

**Design**:
- Schema per `suggestion-3` `rm_flight_control` (cabin_snapshot, fare_class_snapshot, forecast fields, bid_prices, continuous_prices, wtp_estimates, booking metrics, overbooking, performance, competitor_fares, active_overrides).
- Event handlers: `flight.scheduled` → insert row; `booking.created/cancelled` → update `cabin_snapshot.booked`, `total_booked`, `total_revenue_cents`, `booking_pace`; `forecast.computed` → update forecast fields; `pricing.*` → update price fields; `pricing.overbooking_limit_set` → overbooking fields.
- `available = capacity + overbooking_limit - booked`.

**Testing**:
- `Integration: schedule + 10 bookings → cabin_snapshot.booked == 10, total_revenue_cents correct`
- `Integration: forecast.computed → forecast_by_cabin + no_show_rate populated`
- `Integration: booking then cancellation → available count restored`

#### 3.3 — `rm_market_dashboard` and `rm_analyst_workbench` projections

**What**: Market-level rollup and the pre-computed exception list.

**Design**:
- `rm_market_dashboard` aggregates competitor fares, demand patterns, and rolling performance per `suggestion-3` schema.
- `rm_analyst_workbench`: computes `attention_score` (0–100) and typed `exceptions`. Attention score is a weighted sum:

```
attention_score = clamp(0,100,
    40 * spill_risk_norm        # high load factor far from departure
  + 30 * spoilage_risk_norm     # low load factor near departure
  + 20 * forecast_bias_norm     # |bias| above threshold
  + 10 * competitive_alert_norm # competitor moved beyond threshold
)
```

- Each exception is `{type, severity, detail}` (spill_risk, spoilage_risk, forecast_bias, competitive_alert, pending_ai_suggestion).

**Testing**:
- `Unit: 95% load 14 days out → spill_risk exception, high severity, attention_score > 70`
- `Unit: 50% load 2 days out → spoilage_risk exception`
- `Integration: workbench query ordered by attention_score DESC returns worst flights first`

---

## Phase 4: Demand Forecasting Engine (Core Value #1)

### Purpose
Deliver the forecasting heart of RM: per-flight, per-cabin booking-curve and final-demand
forecasts, no-show/cancellation rates, bias detection with automated recalibration, and explicit
thin-route handling. This is the first half of the "heart of the product."

### Tasks

#### 4.1 — Forecast model interface + classical booking-curve model

**What**: A pluggable forecast interface and an MVP classical model (unconstraining + booking curve).

**Design**:

```python
@dataclass
class ForecastInput:
    flight_id: UUID
    cabin: str
    days_before_departure: int
    historical_bookings: list[BookingCurvePoint]   # (dbd, cumulative_booked)
    market_pattern: MarketPattern                  # seasonality, dow, elasticity
    capacity: int

@dataclass
class ForecastOutput:
    forecast_type: str        # booking_curve|final_demand|no_show|cancellation
    model_type: str
    model_version: str
    mean: float
    std: float | None
    by_fare_class: dict[str, float]
    confidence_interval: dict[str, float]
    elasticity: float | None
    input_features: dict[str, float]   # feature importances for explainability

class ForecastModel(Protocol):
    def forecast(self, inp: ForecastInput) -> ForecastOutput: ...
```

- Classical model: unconstrain censored historical demand (sold-out detection), fit an exponential/ETS booking curve, project to departure; scale by market seasonality/dow factors.
- Emits `forecast.computed` events (model provenance preserved).

**Testing**:
- `Unit: monotone-increasing booking curve → final_demand >= current booked`
- `Unit: sold-out (censored) history → unconstrained demand > observed`
- `Property: doubling historical demand scales forecast mean proportionally (no seasonality)`

#### 4.2 — Ensemble model + no-show / cancellation models

**What**: An ensemble combining classical + GBM regressor; closed-form no-show/cancellation rates.

**Design**:
- Ensemble: weighted blend of ETS booking-curve and a gradient-boosted regressor over features (dbd, dow, seasonality, channel_mix, competitive_factor). Weights tuned on holdout MAPE.
- No-show/cancellation: binomial rate estimate per (flight, cabin, market) with shrinkage toward the market prior; emits `forecast.no_show_updated`, `forecast.cancellation_updated`.

**Testing**:
- `Unit: ensemble forecast lies between component forecasts when both agree on direction`
- `Unit: no-show rate with <30 samples shrinks toward market prior`
- `Integration: forecast events update rm_flight_control + rm_forecast_accuracy snapshots`

#### 4.3 — Bias detection and automated recalibration

**What**: Detect systematic forecast bias and trigger recalibration.

**Design**:
- After actuals land (post-departure, via `flight.departed`), compute MAPE, bias, RMSE into `rm_forecast_accuracy` at standard intervals (90/60/30/14/7/3/1 dbd).
- If rolling `|bias| > bias_threshold` (default 0.10) over the last K flights of a (model, market), emit `forecast.bias_detected` and apply a correction factor on the next `forecast.recalibrated`.

**Testing**:
- `Unit: consistent 12% under-forecast → bias_detected (direction=under, suggested_correction≈+0.12)`
- `Unit: bias within threshold → no recalibration event`
- `Integration: recalibration changes subsequent forecast mean by the correction factor`

#### 4.4 — Thin-route fallback

**What**: Handle sparse-data markets where ML systematically underperforms (a stated opportunity).

**Design**:
- When `market.is_thin_route` or historical points < threshold: fall back via, in order, (1) cluster pooling (borrow from similar markets by distance/seasonality/competition tags), (2) pooled regional prior, (3) hierarchical Bayesian prior.
- Emit `forecast.thin_route_fallback` with the method used — making thin-route handling transparent and auditable.

**Testing**:
- `Unit: market with 50 data points → fallback engaged, method=cluster`
- `Unit: brand-new market (0 points) → method=prior`
- `Integration: thin_route_fallback event recorded with reason + data_points_available`

---

## Phase 5: Inventory Control & Bid-Price Optimisation (Core Value #2)

### Purpose
Convert forecasts into seat-inventory decisions: EMSR-b leg-level booking limits, bid-price
computation, and class open/close decisions. This is the second half of the core engine — it
produces the controls the pricing API serves.

### Tasks

#### 5.1 — EMSR-b leg-level optimisation

**What**: Compute protection levels and booking limits per fare class using EMSR-b.

**Design**:

```python
@dataclass
class FareClassDemand:
    booking_class: str       # Y,B,M,H,Q
    fare_cents: int
    mean: float
    std: float

def emsr_b(classes: list[FareClassDemand], capacity: int) -> dict[str, int]:
    """Return authorisation level (booking limit) per class.
    Classes sorted by fare desc; protection level for top-j classes via
    EMSR-b: find protection so that fare_{j+1} == fare_bar_j * P(D_agg > y)."""
```

- Aggregate demand for top-j classes uses weighted-average fare and pooled variance (EMSR-b standard).
- Emits `availability_controls` of type `booking_class_au` and `pricing.class_opened/closed` events when AU crosses zero.

**Testing**:
- `Unit: single fare class → AU == capacity`
- `Unit: two classes, high-fare demand exceeds capacity → low class protected to ~0`
- `Property: higher-fare class always has AU >= lower-fare class (nested protection)`
- `Fixture: known textbook EMSR-b example → matches published protection levels within rounding`

#### 5.2 — Bid-price computation and control

**What**: Compute a leg bid price (marginal value of the last seat) for accept/deny decisions.

**Design**:
- Bid price = expected marginal revenue of the seat at current remaining capacity, derived from the demand distribution (EMSRb dual / displacement-adjusted value).
- Emits `pricing.bid_price_updated` (cabin, old_cents, new_cents, forecast_id, displacement_cost_cents).
- Control rule: accept a booking request iff `offered_fare_cents >= bid_price_cents`.

**Testing**:
- `Unit: low remaining capacity + strong demand → higher bid price than ample capacity`
- `Unit: bid price respects airline min_bid_price_cents floor`
- `Integration: bid_price_updated event → rm_flight_control.bid_prices updated`

#### 5.3 — Overbooking optimisation (MVP closed-form)

**What**: Set authorised capacity above physical capacity to offset no-shows/cancellations, capping denied-boarding cost.

**Design**:
- Objective: maximise `E[revenue] - E[denied_boarding_cost]`, with DB cost reflecting EC 261 / DOT compensation bands (a research/standards requirement).
- Closed form: choose overbooking limit b maximising expected net revenue under a binomial show-up model with show-up prob `p = 1 - no_show_rate`.
- Emits `pricing.overbooking_limit_set` (limit, authorized_capacity, model_type, db_cost_cents) and writes `overbooking_profiles`-style data to the projection.

**Testing**:
- `Unit: no_show_rate=0 → overbooking_limit == 0`
- `Unit: higher DB cost → lower overbooking limit (more conservative)`
- `Property: expected net revenue at chosen b >= at b±1 (local optimum)`

#### 5.4 — Periodic optimisation scheduler

**What**: Celery Beat job that recomputes forecasts + controls for active flights on a cadence.

**Design**:
- Beat schedule: run per airline at configurable interval (default hourly), nearer flights more frequently (tiered by days-to-departure).
- Pipeline per flight: load aggregate → forecast → EMSR-b/bid-price → overbooking → append events.
- Idempotent: re-running produces the same controls for unchanged inputs.

**Testing**:
- `Integration: scheduler run over a seeded airline → all open_for_sale flights get fresh forecast + bid_price events`
- `Integration: flight closed/departed is skipped`

---

## Phase 6: REST API, OpenAPI, Auth, and Real-Time Pricing

### Purpose
Expose the engine over a standards-compliant REST API with OAuth2/OIDC, publish the OpenAPI 3.1
spec, and ship the low-latency real-time pricing endpoint (the classless continuous-pricing
differentiator). After this phase, external PSS/distribution systems can integrate.

### Tasks

#### 6.1 — OAuth2 / OIDC auth and tenant scoping

**What**: JWT bearer auth with scopes and RLS-enforced tenant isolation.

**Design**:
- `auth/deps.py`: validate JWT via JWKS (`oidc_jwks_url`), extract `airline_id` claim + scopes (`pricing:read`, `flights:write`, `overrides:write`, `reports:read`, `admin`).
- Set Postgres session var `app.current_airline_id` so RLS policies filter every query.
- OWASP API Security Top 10: rate limiting (Redis token bucket), object-level authorisation checks, no mass-assignment (Pydantic strict models).

**Testing**:
- `Integration: request without bearer → 401`
- `Integration: token for airline A querying airline B's flight → 404 (RLS hides it)`
- `Integration: pricing:read scope cannot POST an override → 403`

#### 6.2 — Core REST routers (flights, markets, forecasts, overbooking, reports)

**What**: CRUD/query endpoints over projections + command endpoints over aggregates.

**Design** (selected endpoints; all documented in OpenAPI 3.1):
- `POST /v1/flights` → ScheduleFlight command → 201 with flight id.
- `GET /v1/flights/{id}` → `rm_flight_control` row (the single-row flight view).
- `GET /v1/workbench?date_from&date_to&min_attention` → ranked exception list.
- `GET /v1/markets/{id}` → market dashboard.
- `POST /v1/bookings` (or webhook) → booking events.
- `GET /v1/flights/{id}/forecast`, `GET /v1/reports/performance?...` (RASK, load factor, yield, spill, spoilage).
- Request/response models are Pydantic; errors follow RFC 7807 problem+json.

**Testing**:
- `Integration: POST /v1/flights → GET returns it; status scheduled`
- `Integration: GET /v1/workbench respects min_attention filter and ordering`
- `Contract: generated OpenAPI validates against OAS 3.1 meta-schema`

#### 6.3 — Real-time pricing endpoint (classless continuous price)

**What**: Sub-50ms pricing per shopping request returning a continuous (classless) price.

**Design**:
- `POST /v1/pricing/quote`:

```jsonc
// request
{ "airline":"AA","origin":"JFK","destination":"LAX","departure_date":"2026-06-15",
  "cabin":"Y","pax":1,"channel":"ndc","shopping_context":{"trip_type":"round_trip","ap_days":21} }
// response
{ "price_cents":22400,"currency":"USD","control_type":"continuous_price",
  "decision_id":"...","explanation_ref":"...","latency_ms":7 }
```

- Path: read `rm_flight_control` from Redis cache (TTL `pricing_cache_ttl_seconds`, refreshed on projection update) → apply continuous-pricing function (interpolate WTP percentiles vs. bid price, clamp to floor/ceiling, apply overrides) → emit `pricing.continuous_price_set` (async, off the response path) → return.
- WTP-based continuous price: choose price on the demand curve maximising `price * P(sell at price)` bounded by `[floor, ceiling]` and `>= bid_price`.
- Latency recorded; SLA metric exported to Prometheus.

**Testing**:
- `Unit: continuous price clamped to floor when WTP optimum below floor`
- `Unit: active analyst override forces price within override bounds`
- `Integration: quote for seeded flight returns price; pricing event appended asynchronously`
- `Load: p99 latency < 50ms over 1k cached requests (CI perf gate, mocked DB)`

#### 6.4 — Publish OpenAPI spec + generate frontend client

**What**: Emit `openapi/airline-rm.openapi.json` in CI and generate the TS client.

**Design**:
- FastAPI `app.openapi()` dumped to file; CI fails if committed spec is stale (diff check).
- `openapi-typescript` generates `frontend/lib/api-client.ts`.

**Testing**:
- `CI: committed spec == generated spec (no drift)`
- `CI: spec passes OAS 3.1 validation`

---

## Phase 7: AI Layer — Glass Box Explainability + AI Suggestions

### Purpose
Deliver the AI-native differentiators: human-readable "Glass Box" justifications for every pricing
decision (built from the causation chain), and an AI suggestion workflow (price recommendations,
competitive responses, spill/spoilage warnings) with accept/reject feedback. Regulatory and
analyst-oversight blocker for automated pricing is directly addressed here.

### Tasks

#### 7.1 — Provider-pluggable LLM client with prompt caching

**What**: An LLM interface defaulting to Claude, swappable for a local model or disabled.

**Design**:

```python
class LLMClient(Protocol):
    async def generate(self, system: str, messages: list[Msg],
                       max_tokens: int, cache: bool = True) -> LLMResult: ...

class AnthropicClient:  # uses Messages API with cache_control on the system prompt
    ...
class NullClient:       # returns template-only narratives when llm_provider="none"
    ...
```

- Prompt caching on the stable system prompt (RM domain context) to cut cost/latency.

**Testing**:
- `Unit (mocked SDK): generate returns parsed narrative; system prompt marked cache-eligible`
- `Unit: llm_provider="none" → NullClient produces deterministic template narrative`

#### 7.2 — Glass Box explainability from causation chains

**What**: Generate a per-decision explanation tracing inputs → forecast → competitive signal → price.

**Design**:
- Given a `pricing.*` event id, `events.replay.read_by_correlation` + causation traversal collects the causal chain (booking pace, forecast, competitor fare, days-to-departure, load factor).
- Compute factor weights (from the model's `input_features`) and feed a structured prompt to produce the narrative; store as `pricing.decision_explained` / `ai.explanation_generated` with the structured `explanation` JSON from `suggestion-1`:

```jsonc
{ "primary_driver":"high_demand_business_segment",
  "factors":[{"factor":"demand_forecast","weight":0.45,"signal":"above_average"}, ...],
  "narrative":"Price increased due to above-average business demand 5 days before departure..." }
```

**Testing**:
- `Unit: factor weights sum to ~1.0; primary_driver == max-weight factor`
- `Integration: explanation references the actual upstream forecast + competitive events`
- `Unit (mocked LLM): narrative includes top factor and days-to-departure`

#### 7.3 — AI suggestion workflow + feedback loop

**What**: Generate, store, and let analysts accept/reject AI suggestions; feed decisions back.

**Design**:
- Suggestion types per `suggestion-1`/`suggestion-3` AI stream: `price_recommendation`, `competitive_response`, `spill_warning`, `spoilage_warning`, `demand_shift_detected`, `overbooking_adjustment`, `group_quote`.
- `ai.*` events recorded; `ai.suggestion_accepted/rejected` capture analyst feedback (training signal).
- API: `GET /v1/suggestions?status=pending`, `POST /v1/suggestions/{id}/accept|reject`.
- Auto-apply vs. propose governed by airline policy (`pricing_mode`, confidence threshold).

**Testing**:
- `Integration: demand surge in events → ai.demand_shift_detected suggestion created`
- `Integration: accept a price_recommendation → pricing event appended; suggestion status=accepted`
- `Unit: confidence below auto-apply threshold → status stays pending (proposed only)`

#### 7.4 — MCP server exposing RM read models + safe actions

**What**: An MCP server so LLM analyst tools can query RM state and propose actions.

**Design**:
- Tools: `get_flight_control(flight_id)`, `list_attention_flights(date_range)`, `get_market(market_id)`, `propose_override(...)` (writes a *pending* suggestion, never auto-applies).
- All tools tenant-scoped via the same auth/RLS context; read tools require `pricing:read`, action tools create suggestions only.

**Testing**:
- `Integration: MCP get_flight_control returns the projection row`
- `Integration: propose_override creates a pending ai_suggestion, no direct state change`

---

## Phase 8: Analyst Workbench Frontend

### Purpose
Build the exception-based analyst UI: the workbench list, the single-page flight control view, the
market dashboard, and reporting — matching the "manage-by-exception" UX pattern of incumbents.

### Tasks

#### 8.1 — App shell, OIDC login, generated API client

**What**: Next.js app with NextAuth OIDC and the OpenAPI-generated client.

**Design**: App Router layout, protected route group, session-bearer token attached to API calls, tenant context from the session.

**Testing**:
- `E2E (Playwright): unauthenticated user redirected to login`
- `E2E: authenticated user sees workbench`

#### 8.2 — Exception workbench list

**What**: Ranked list of flights needing attention with typed exception chips.

**Design**: Table from `GET /v1/workbench`, sortable by attention_score, exception-type filters, severity colour coding, drill-down link to flight control.

**Testing**:
- `E2E: workbench shows highest-attention flight first`
- `E2E: filtering by spill_risk hides non-matching rows`

#### 8.3 — Flight control page (single-row view)

**What**: One page showing forecast, bookings by class, bid/continuous prices, overbooking, competitive landscape, and the Glass Box explanation.

**Design**: Fetches `GET /v1/flights/{id}` (single projection row). Sections: cabin/fare-class table, booking curve chart (forecast vs actual), pricing panel with WTP percentiles, overbooking panel, competitor fares, explanation panel rendering the narrative + factor weights. Override action opens a modal → `POST /v1/overrides`.

**Testing**:
- `E2E: flight page renders forecast chart + current bid prices`
- `E2E: submitting an override calls the API and the new override appears in active overrides`

#### 8.4 — Market dashboard + reports

**What**: Market competitive view and KPI reports (RASK, load factor, yield, spill, spoilage).

**Design**: Market page from `GET /v1/markets/{id}`; reports page with date-range KPI charts from `GET /v1/reports/performance`.

**Testing**:
- `E2E: market page shows competitor fare positions`
- `E2E: report renders load-factor trend for selected range`

---

## Phase 9: PSS / Schedule / Distribution Connectors

### Purpose
Connect the engine to the outside world: ingest schedules and bookings from PSS/OAG, and push
availability/prices back. This makes the platform usable by a real carrier regardless of PSS.

### Tasks

#### 9.1 — Connector interface + OAG schedule ingestion

**What**: A `PSSConnector` protocol and an OAG schedule importer.

**Design**:

```python
class PSSConnector(Protocol):
    async def pull_schedules(self, since: datetime) -> list[FlightSchedule]: ...
    async def pull_bookings(self, since: datetime) -> list[BookingSignal]: ...
    async def push_availability(self, controls: list[AvailabilityControl]) -> None: ...
```

- OAG importer maps OAG schedule fields → `ScheduleFlight` commands.

**Testing**:
- `Integration (mocked OAG): pull_schedules → flight.scheduled events for each schedule`
- `Unit: malformed schedule record → skipped + logged, batch continues`

#### 9.2 — Amadeus / Sabre / Navitaire connector adapters

**What**: Concrete adapters mapping each PSS's booking/availability formats to the connector interface.

**Design**: Per-PSS auth (OAuth2 client-credentials), format mappers, `pss_config_json` driving endpoints. Booking pulls → `booking.created` events; availability pushes from `availability_controls`.

**Testing**:
- `Integration (mocked Amadeus API): booking pull → GDPR-safe booking events (no PII)`
- `Integration (mocked): availability push sends correct AU/bid-price payload`
- `Unit: connector selected by airline.pss_provider`

#### 9.3 — Booking/competitive ingestion webhooks

**What**: Inbound webhooks for real-time booking and competitive-fare events.

**Design**: `POST /v1/webhooks/bookings` and `/v1/webhooks/competitive` with HMAC signature verification; valid → events appended + projection refresh; invalid signature → 401, nothing written.

**Testing**:
- `Integration: valid-signature booking webhook → event appended, 200`
- `Integration: invalid signature → 401, no event`

---

## Phase 10: Simulation / Back-Test Environment

### Purpose
Ship the native back-testing differentiator: replay historical flight event streams under an
alternative RM policy and compare outcomes — letting analysts validate policy changes without
production risk (a clear gap in incumbents).

### Tasks

#### 10.1 — Policy abstraction + deterministic replay engine

**What**: Encapsulate forecasting/optimisation parameters as a `Policy`; replay a flight's events under it.

**Design**:

```python
@dataclass
class Policy:
    forecast_model: str
    overbooking_model: str
    pricing_mode: str            # bid_price|continuous
    bid_price_floor_cents: int
    overbooking_aggressiveness: float

@dataclass
class BacktestResult:
    revenue_cents: int; load_factor: float; spill: int; spoilage: int
    denied_boardings: int; vs_actual_delta_cents: int

async def backtest(flight_stream: list[EventEnvelope], policy: Policy) -> BacktestResult: ...
```

- Replays booking arrivals against the policy's accept/deny + pricing logic, recomputing what *would* have happened. Deterministic given the same seed.

**Testing**:
- `Unit: replaying actual policy reproduces actual revenue within tolerance`
- `Property: more aggressive overbooking → higher load factor (monotone) on a fixed stream`
- `Integration: backtest two policies on one historical flight → comparable BacktestResults`

#### 10.2 — Back-test API + workbench integration

**What**: Run and view back-tests from the API/UI.

**Design**: `POST /v1/backtests` (flight or market scope, policy A vs B) → async job → `GET /v1/backtests/{id}` with comparison metrics; workbench page renders the A/B comparison.

**Testing**:
- `Integration: submit backtest job → completes → comparison metrics returned`
- `E2E: backtest page shows revenue delta between policies`

---

## Phase 11: O&D Network Optimisation, ATPCO/NDC, Ancillary (v1.1 Differentiators)

### Purpose
Add the should-have differentiators: network-level (O&D) bid prices to avoid revenue dilution,
ATPCO fare filing, NDC 21.3 / ONE Order offer output, and integrated ancillary pricing.

### Tasks

#### 11.1 — O&D network LP bid prices

**What**: Replace leg-level bid prices with network displacement-aware bid prices across connecting itineraries.

**Design**: Build the deterministic LP (OR-Tools) maximising network revenue subject to leg capacity; dual values are leg bid prices; an itinerary's bid price = sum of leg duals. Emits `pricing.bid_price_updated` with `displacement_cost_cents` reflecting the network cost.

**Testing**:
- `Unit: two-leg connecting itinerary bid price == sum of leg duals`
- `Property: opening a high-yield connection raises displacement cost on the constrained leg`
- `Fixture: textbook network example → matches expected bid prices`

#### 11.2 — ATPCO fare filing connector

**What**: File resulting fares in ATPCO-standard records.

**Design**: Map fare decisions to ATPCO fare records (fare basis code, booking designator, rule categories, tariff/rule numbers per `suggestion-1` `fare_classes`); emit `pricing.fare_filed` with `atpco_record_id`.

**Testing**:
- `Unit: fare decision → valid ATPCO record (fare basis, booking designator present)`
- `Integration (mocked ATPCO): fare_filed event records returned record id`

#### 11.3 — NDC 21.3 / ONE Order offer output

**What**: Produce NDC-compatible offers and ONE Order records.

**Design**: Serialise pricing decisions into NDC `OfferPrice`/`AirShopping` response shapes and ONE Order `Order` records (XSD-validated against IATA schemas).

**Testing**:
- `Unit: offer output validates against NDC 21.3 XSD`
- `Unit: order record validates against ONE Order XSD`

#### 11.4 — Integrated ancillary pricing

**What**: Price seat/bag ancillaries jointly with the fare (total-revenue view — an identified gap).

**Design**: Ancillary WTP model per product; `pricing.ancillary_price_set` events; pricing quote optionally returns bundled ancillary prices.

**Testing**:
- `Unit: ancillary price responds to remaining ancillary inventory + demand`
- `Integration: quote with ancillaries returns fare + ancillary breakdown`

---

## Phase 12: Advanced AI, Hardening, and Deployment

### Purpose
Add the backlog AI differentiators and production-readiness: deep-learning forecasting, RL
overbooking, the NL analyst copilot, security hardening, and deployment artefacts.

### Tasks

#### 12.1 — Deep-learning forecaster + RL overbooking agent

**What**: PyTorch sequence forecaster for irregular demand; RL agent adapting overbooking limits.

**Design**: Train on event-stream booking sequences (the native corpus). DL model implements `ForecastModel`; RL agent (Stable-Baselines3) replays flight lifecycles, reward = net revenue, emitting `ai.overbooking_adjusted` with `rl_reward`. Both gated behind model-governance checks (drift/MAPE thresholds) before deployment via `config.model_deployed`.

**Testing**:
- `Unit: DL model satisfies ForecastModel protocol; output schema valid`
- `Integration: RL agent on a simulated flight set increases net revenue vs static baseline`
- `Governance: model with MAPE above threshold blocked from config.model_deployed`

#### 12.2 — NL analyst copilot (conversational RM)

**What**: A chat interface over the MCP tools ("which JFK flights are at spill risk this week?").

**Design**: LLM + MCP tools; read-only by default, actions create pending suggestions. Conversation grounded in projection data; cites the flights/markets referenced.

**Testing**:
- `Integration (mocked LLM + real MCP): "spill risk this week" → calls list_attention_flights, returns grounded answer`
- `Integration: action request creates a pending suggestion, never auto-applies`

#### 12.3 — Security hardening + observability

**What**: OWASP API Top 10 pass, rate limiting, audit completeness, tracing dashboards.

**Design**: Per-token rate limits, input fuzzing, dependency scanning in CI, OpenTelemetry traces from pricing request → decision event, Prometheus dashboards for pricing latency SLA and forecast drift.

**Testing**:
- `Security: OWASP API Top 10 checklist pass (BOLA, mass assignment, rate limit, auth)`
- `Integration: every state-changing API call produces an audit event`
- `Load: sustained pricing throughput meets p99 latency target`

#### 12.4 — Deployment artefacts

**What**: Production Docker images, Helm chart, migration runbook, demo seed.

**Design**: Multi-arch images, Helm chart (api/worker/beat/redis/postgres), `scripts/seed_demo_airline.py` + `generate_synthetic_bookings.py` for a turnkey demo carrier.

**Testing**:
- `Integration: docker-compose up + seed → workbench shows demo flights with forecasts + prices`
- `CI: Helm chart lints; images build for amd64/arm64`

---

## Phase Summary & Dependencies

```
Phase 1: Foundation (event store)        ─── required by everything
    │
Phase 2: Domain Aggregates               ─── requires P1
    │
Phase 3: Projections (read models)       ─── requires P2
    │
    ├── Phase 4: Demand Forecasting      ─── requires P3   ┐
    │       │                                              │ P4 then P5
    │   Phase 5: Inventory/Bid-Price Opt ─── requires P4   ┘
    │       │
    │   Phase 6: REST API + Pricing API  ─── requires P5
    │       ├── Phase 7: AI Layer / Glass Box ─ requires P6  (parallel with P8)
    │       └── Phase 8: Frontend Workbench  ─ requires P6  (parallel with P7)
    │
Phase 9: PSS/Distribution Connectors     ─── requires P2/P3 (can start after P3, parallel with P4–P8)
    │
Phase 10: Simulation / Back-Test         ─── requires P1 + P5 (uses event store + policy/opt)
    │
Phase 11: Network Opt / ATPCO / NDC      ─── requires P5 + P9 (v1.1 differentiators)
    │
Phase 12: Advanced AI + Hardening + Deploy ─ requires P7 + P10 + P11 (final)
```

Parallelism opportunities:
- **Phase 9 (connectors)** depends only on Phases 2–3 and can be built concurrently with Phases 4–8 by a separate developer.
- **Phases 7 and 8** can be developed concurrently once Phase 6 lands.
- **Phase 10 (back-test)** needs only the event store (P1) plus the optimisation engine (P5); it can proceed in parallel with Phases 6–9.

MVP cut line: **Phases 1–6 + 8** deliver the must-have feature set (forecasting, inventory control, overbooking, analyst dashboard, REST API, PSS ingestion via P9.1). **Phase 7** adds the AI-native explainability that is the project's headline differentiator and is strongly recommended for v1.0.

---

## Definition of Done (per phase)

A phase is complete only when **all** of the following hold:

1. All tasks in the phase are implemented.
2. All unit and integration tests for the phase pass; new tests cover happy path and edge cases.
3. `ruff check` and `ruff format --check` pass with no errors.
4. `mypy --strict` passes for the phase's modules.
5. Docker image builds and `docker-compose up` starts the affected services healthily.
6. The phase's feature works end-to-end (demonstrable via API call, CLI script, or E2E test).
7. New configuration options are documented in `README.md` / `.env.example` with defaults.
8. New API endpoints appear in the generated `openapi/airline-rm.openapi.json` and the committed
   spec matches the generated one (no drift).
9. Alembic migrations are created, reversible, and applied cleanly on a fresh database.
10. New event types are registered in `EVENT_PAYLOADS` and validated by tests.
11. Any state-changing operation emits an audit/event record (provenance is never bypassed).
12. For phases touching the pricing path, the p99 latency budget (< 50 ms cached) is verified.
```