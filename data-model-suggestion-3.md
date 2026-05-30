# Data Model Suggestion 3: Event-Sourced / Audit-First

> Project: Airline Revenue Management · Created: 2026-05-26

## Philosophy

Every pricing decision, every forecast recalibration, every booking, every competitive fare change, every analyst override is an immutable event in a continuous stream. The event store is the single source of truth; current flight availability, bid prices, and performance metrics are derived projections that can be rebuilt from scratch at any time.

This architecture is natural for airline RM because revenue management is fundamentally about responding to a sequence of signals over time: bookings arrive, competitors change fares, forecasts update, analysts intervene. Each signal changes the system's state. By recording every signal as an event, the platform gains three capabilities that traditional architectures struggle with: (1) full temporal replay — "what was the bid price for flight AA1234 at 3pm last Tuesday, and why?" — which is critical for back-testing RM policies; (2) complete audit provenance for every pricing decision, showing the chain from demand signal to forecast to bid price to fare filing; and (3) native support for the simulation/back-test environment that analysts need to evaluate policy changes without production risk.

The event stream also directly feeds AI model training. Deep learning demand forecasters consume booking event sequences. Reinforcement learning overbooking agents replay historical flight lifecycles. The Glass Box explainability layer generates narratives by tracing the causal chain of events that led to each pricing decision.

**Best for:** Carriers committed to AI-native continuous pricing who need full decision provenance, back-testing capability, and a native training corpus for ML models.

**Trade-offs:**
- Pro: Complete pricing decision audit trail — every decision traceable to its inputs
- Pro: Native back-testing: replay historical events with different RM policies
- Pro: Event streams feed AI model training directly
- Pro: New read models (new dashboard, new report) without touching the event store
- Con: Higher write amplification (event + projection updates per booking/price change)
- Con: Eventual consistency between event store and read models
- Con: Event schema versioning requires careful management
- Con: Real-time pricing API must read from projections, not the event store

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| IATA AIDM | Entity naming in event payloads (flight, offer, order concepts) |
| IATA NDC 21.3 | Shopping and offer events align with NDC message types |
| ATPCO | Fare filing events carry fare basis codes, booking designators, rule categories |
| CloudEvents 1.0 | Event envelope format (ce_source, ce_type, ce_specversion, ce_time) |
| OAG | Schedule events use OAG field conventions |
| GDPR | Booking events anonymisable; passenger-level data never stored |
| ISO 27001 | Event immutability provides tamper-evident audit trail |
| OpenAPI 3.1 | Read model APIs documented with OpenAPI |
| MCP | Read models exposed via MCP for LLM analyst copilot |

---

## Infrastructure Tables

### event_store

```sql
CREATE TABLE event_store (
  id             UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  stream_type    TEXT NOT NULL CHECK (stream_type IN (
                   'airline', 'market', 'flight', 'forecast',
                   'pricing', 'booking', 'competitive', 'ai', 'config'
                 )),
  stream_id      UUID NOT NULL,
  sequence_no    BIGINT NOT NULL,
  event_type     TEXT NOT NULL,
  event_data     JSONB NOT NULL,
  metadata       JSONB NOT NULL DEFAULT '{}',

  -- CloudEvents envelope
  ce_source      TEXT NOT NULL,          -- e.g., 'airline-rm/AA/flight/AA1234-2026-06-15'
  ce_type        TEXT NOT NULL,          -- e.g., 'rm.pricing.bid_price_updated'
  ce_specversion TEXT NOT NULL DEFAULT '1.0',
  ce_time        TIMESTAMPTZ NOT NULL DEFAULT now(),

  -- Actor provenance
  actor_id       UUID,
  actor_type     TEXT NOT NULL CHECK (actor_type IN (
                   'analyst', 'system', 'ai', 'pss_connector',
                   'gds', 'ndc_channel', 'api_client',
                   'scheduler', 'atpco_sync', 'competitive_feed'
                 )),

  -- Tenant context
  airline_id     UUID NOT NULL,

  -- Correlation
  correlation_id UUID,
  causation_id   UUID,

  created_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
  UNIQUE (stream_type, stream_id, sequence_no)
) PARTITION BY RANGE (ce_time);

CREATE INDEX idx_events_stream ON event_store(stream_type, stream_id);
CREATE INDEX idx_events_type ON event_store(event_type);
CREATE INDEX idx_events_airline ON event_store(airline_id);
CREATE INDEX idx_events_time ON event_store(ce_time);
CREATE INDEX idx_events_actor ON event_store(actor_id);
CREATE INDEX idx_events_correlation ON event_store(correlation_id) WHERE correlation_id IS NOT NULL;
```

### stream_snapshots

```sql
CREATE TABLE stream_snapshots (
  stream_type    TEXT NOT NULL,
  stream_id      UUID NOT NULL,
  sequence_no    BIGINT NOT NULL,
  snapshot_data  JSONB NOT NULL,
  created_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
  PRIMARY KEY (stream_type, stream_id, sequence_no)
);
```

### projection_checkpoints

```sql
CREATE TABLE projection_checkpoints (
  projection_name TEXT PRIMARY KEY,
  last_event_id   UUID NOT NULL,
  last_sequence   BIGINT NOT NULL,
  updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

---

## Event Taxonomy

### Flight Stream
| Event Type | Key Fields |
|------------|------------|
| `flight.scheduled` | flight_number, departure_date, origin, destination, aircraft_type, capacity, cabin_config |
| `flight.opened_for_sale` | initial_fare_classes, initial_au_levels |
| `flight.equipment_changed` | old_aircraft, new_aircraft, capacity_delta |
| `flight.codeshare_added` | partner_carrier, partner_flight_number, inventory_type |
| `flight.cancelled` | reason |
| `flight.departed` | final_pax_count, final_revenue_cents, denied_boardings |
| `flight.performance_calculated` | load_factor, yield, rask, spill, spoilage |

### Booking Stream
| Event Type | Key Fields |
|------------|------------|
| `booking.created` | flight_id, booking_class, cabin, pax_count, revenue_cents, channel, advance_purchase_days |
| `booking.cancelled` | flight_id, booking_class, pax_count, refund_cents, reason |
| `booking.no_show` | flight_id, booking_class, pax_count |
| `booking.upgraded` | flight_id, from_class, to_class, upgrade_revenue_cents |
| `booking.ancillary_added` | flight_id, product (seat/bag/meal), revenue_cents |
| `booking.group_block_requested` | flight_id, pax_count, class, group_name |
| `booking.group_confirmed` | flight_id, group_id, final_pax, revenue_cents |
| `booking.group_released` | flight_id, group_id, released_seats |

### Forecast Stream
| Event Type | Key Fields |
|------------|------------|
| `forecast.computed` | flight_id, cabin, model_type, model_version, mean, std, by_fare_class, elasticity |
| `forecast.recalibrated` | flight_id, old_mean, new_mean, trigger (bias_detected/demand_shift/event_change) |
| `forecast.no_show_updated` | flight_id, cabin, old_rate, new_rate, model_type |
| `forecast.cancellation_updated` | flight_id, cabin, old_rate, new_rate |
| `forecast.bias_detected` | flight_id, bias_score, direction (over/under), suggested_correction |
| `forecast.thin_route_fallback` | flight_id, reason, fallback_method (cluster/pooled/prior) |

### Pricing Stream
| Event Type | Key Fields |
|------------|------------|
| `pricing.bid_price_updated` | flight_id, cabin, old_cents, new_cents, forecast_id, displacement_cost_cents |
| `pricing.continuous_price_set` | flight_id, cabin, price_cents, wtp_estimate, request_context |
| `pricing.class_opened` | flight_id, booking_class, au_level, reason |
| `pricing.class_closed` | flight_id, booking_class, reason |
| `pricing.fare_filed` | flight_id, fare_basis_code, fare_cents, atpco_record_id |
| `pricing.overbooking_limit_set` | flight_id, cabin, limit, authorized_capacity, model_type, db_cost_cents |
| `pricing.ancillary_price_set` | flight_id, product, price_cents, model_id |
| `pricing.decision_explained` | flight_id, decision_event_id, explanation (Glass Box narrative) |

### Competitive Stream
| Event Type | Key Fields |
|------------|------------|
| `competitive.fare_captured` | market_id, competitor, fare_cents, cabin, source, departure_date |
| `competitive.fare_alert` | market_id, competitor, change_pct, direction (up/down), threshold_breached |
| `competitive.capacity_change` | market_id, competitor, old_frequency, new_frequency |
| `competitive.market_entry` | market_id, new_competitor, service_details |
| `competitive.market_exit` | market_id, departing_competitor |

### Market Stream
| Event Type | Key Fields |
|------------|------------|
| `market.created` | origin, destination, market_type, characteristics |
| `market.demand_pattern_updated` | seasonality, dow_factors, elasticity, channel_mix |
| `market.competition_assessed` | level, primary_competitors |
| `market.thin_route_flagged` | reason, data_points_available |

### AI Stream
| Event Type | Key Fields |
|------------|------------|
| `ai.price_recommended` | flight_id, cabin, recommended_cents, model_id, confidence, explanation |
| `ai.demand_shift_detected` | flight_id, expected, actual, shift_type (surge/collapse/pattern_break) |
| `ai.competitive_response_suggested` | market_id, competitor, their_action, suggested_response |
| `ai.overbooking_adjusted` | flight_id, cabin, old_limit, new_limit, rl_reward |
| `ai.spill_warning` | flight_id, cabin, spill_probability, days_to_departure |
| `ai.spoilage_warning` | flight_id, cabin, spoilage_probability, suggested_action |
| `ai.group_quote_generated` | flight_id, pax_count, quote_cents, displacement_analysis |
| `ai.explanation_generated` | decision_event_id, narrative, factors, confidence |
| `ai.suggestion_accepted` | suggestion_id, accepted_by |
| `ai.suggestion_rejected` | suggestion_id, rejected_by, reason |

### Config Stream
| Event Type | Key Fields |
|------------|------------|
| `config.rm_policy_updated` | setting_name, old_value, new_value |
| `config.pss_connector_configured` | pss_provider, connection_details |
| `config.model_deployed` | model_id, model_type, version, performance_metrics |
| `config.model_retired` | model_id, reason |

---

## Read Model Tables

### rm_flight_control

The primary read model for the analyst workbench and real-time pricing API.

```sql
CREATE TABLE rm_flight_control (
  flight_id      UUID PRIMARY KEY,
  airline_id     UUID NOT NULL,
  flight_number  TEXT NOT NULL,
  departure_date DATE NOT NULL,
  origin         CHAR(3) NOT NULL,
  destination    CHAR(3) NOT NULL,
  aircraft_type  TEXT NOT NULL,
  total_capacity INTEGER NOT NULL,
  status         TEXT NOT NULL,

  -- Current availability by cabin and class
  cabin_snapshot JSONB NOT NULL DEFAULT '{}',
  -- {
  --   "J": {"capacity": 42, "booked": 28, "available": 14, "au": 42, "overbooking_limit": 2},
  --   "Y": {"capacity": 180, "booked": 142, "available": 38, "au": 180, "overbooking_limit": 10}
  -- }

  fare_class_snapshot JSONB NOT NULL DEFAULT '[]',
  -- [{"class": "Y", "au": 180, "booked": 12, "bid_price_cents": 45000, "status": "open"}, ...]

  -- Current forecast
  forecast_model TEXT,
  forecast_by_cabin JSONB DEFAULT '{}',
  no_show_rate   NUMERIC(6, 4),
  cancellation_rate NUMERIC(6, 4),
  forecast_bias  NUMERIC(6, 4),
  booking_curve_position TEXT,

  -- Current pricing
  bid_prices     JSONB DEFAULT '{}',
  continuous_prices JSONB DEFAULT '{}',
  wtp_estimates  JSONB DEFAULT '{}',
  pricing_updated_at TIMESTAMPTZ,

  -- Booking metrics
  total_booked   INTEGER DEFAULT 0,
  total_revenue_cents BIGINT DEFAULT 0,
  total_ancillary_cents BIGINT DEFAULT 0,
  bookings_by_channel JSONB DEFAULT '{}',
  booking_pace   JSONB DEFAULT '{}',
  connecting_pax INTEGER DEFAULT 0,
  group_blocks   JSONB DEFAULT '[]',
  last_booking_at TIMESTAMPTZ,

  -- Overbooking
  overbooking_by_cabin JSONB DEFAULT '{}',
  total_authorized INTEGER DEFAULT 0,

  -- Performance
  load_factor_pct NUMERIC(5, 2),
  yield_cents_rpm NUMERIC(8, 2),
  spill_risk     TEXT,
  spoilage_risk  TEXT,
  attention_score INTEGER,

  -- Competitive
  competitor_fares JSONB DEFAULT '[]',
  market_position TEXT,

  -- Active overrides
  active_overrides JSONB DEFAULT '[]',

  updated_at     TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_rm_fc_airline ON rm_flight_control(airline_id);
CREATE INDEX idx_rm_fc_date ON rm_flight_control(departure_date);
CREATE INDEX idx_rm_fc_od ON rm_flight_control(origin, destination);
CREATE INDEX idx_rm_fc_status ON rm_flight_control(status);
CREATE INDEX idx_rm_fc_attention ON rm_flight_control(attention_score) WHERE attention_score > 50;
```

### rm_market_dashboard

```sql
CREATE TABLE rm_market_dashboard (
  market_id      UUID PRIMARY KEY,
  airline_id     UUID NOT NULL,
  origin         CHAR(3) NOT NULL,
  destination    CHAR(3) NOT NULL,
  market_type    TEXT NOT NULL,
  is_thin_route  BOOLEAN NOT NULL DEFAULT false,

  -- Competitive landscape
  competitors    JSONB DEFAULT '{}',
  market_position TEXT,
  fare_gap_pct   NUMERIC(6, 2),
  competitive_alerts JSONB DEFAULT '[]',

  -- Demand characteristics
  avg_demand_daily NUMERIC(8, 1),
  seasonality    TEXT,
  elasticity     NUMERIC(6, 4),
  channel_mix    JSONB DEFAULT '{}',
  booking_curve_shape TEXT,

  -- Performance (rolling period)
  period         TEXT,
  avg_load_factor NUMERIC(5, 2),
  avg_yield      NUMERIC(8, 2),
  total_revenue_cents BIGINT DEFAULT 0,
  spill_pct      NUMERIC(5, 2),
  spoilage_pct   NUMERIC(5, 2),
  forecast_accuracy_mape NUMERIC(6, 2),

  -- Flight count
  active_flights INTEGER DEFAULT 0,
  flights_needing_attention INTEGER DEFAULT 0,

  updated_at     TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_rm_market_airline ON rm_market_dashboard(airline_id);
CREATE INDEX idx_rm_market_od ON rm_market_dashboard(origin, destination);
CREATE INDEX idx_rm_market_thin ON rm_market_dashboard(is_thin_route) WHERE is_thin_route = true;
```

### rm_pricing_history

Tracks pricing decisions and their outcomes for back-testing and model evaluation.

```sql
CREATE TABLE rm_pricing_history (
  id             UUID PRIMARY KEY,
  airline_id     UUID NOT NULL,
  flight_id      UUID NOT NULL,
  flight_number  TEXT NOT NULL,
  departure_date DATE NOT NULL,
  origin         CHAR(3) NOT NULL,
  destination    CHAR(3) NOT NULL,
  cabin          TEXT NOT NULL,

  decision_type  TEXT NOT NULL,
  price_cents    BIGINT NOT NULL,
  wtp_estimate_cents BIGINT,
  displacement_cost_cents BIGINT,
  model_id       TEXT NOT NULL,
  model_version  TEXT,
  confidence     NUMERIC(5, 4),

  -- Context at decision time
  days_before_departure INTEGER,
  load_factor_at_decision NUMERIC(5, 2),
  forecast_mean_at_decision NUMERIC(8, 2),
  competitor_lowest_at_decision BIGINT,

  -- Explanation
  explanation    JSONB DEFAULT '{}',

  -- Outcome (filled after departure)
  outcome_revenue_cents BIGINT,
  outcome_booked_after BOOLEAN,
  outcome_spilled BOOLEAN,

  was_overridden BOOLEAN NOT NULL DEFAULT false,
  decided_at     TIMESTAMPTZ NOT NULL,

  updated_at     TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_rm_ph_airline ON rm_pricing_history(airline_id);
CREATE INDEX idx_rm_ph_flight ON rm_pricing_history(flight_id);
CREATE INDEX idx_rm_ph_date ON rm_pricing_history(departure_date);
CREATE INDEX idx_rm_ph_model ON rm_pricing_history(model_id);
CREATE INDEX idx_rm_ph_decided ON rm_pricing_history(decided_at);
```

### rm_forecast_accuracy

Tracks forecast vs. actual for model monitoring and drift detection.

```sql
CREATE TABLE rm_forecast_accuracy (
  flight_id      UUID NOT NULL,
  cabin          TEXT NOT NULL,
  departure_date DATE NOT NULL,
  airline_id     UUID NOT NULL,
  flight_number  TEXT NOT NULL,
  origin         CHAR(3) NOT NULL,
  destination    CHAR(3) NOT NULL,

  model_type     TEXT NOT NULL,
  model_version  TEXT NOT NULL,

  -- Forecast snapshots at key intervals
  forecast_at_90d NUMERIC(8, 2),
  forecast_at_60d NUMERIC(8, 2),
  forecast_at_30d NUMERIC(8, 2),
  forecast_at_14d NUMERIC(8, 2),
  forecast_at_7d  NUMERIC(8, 2),
  forecast_at_3d  NUMERIC(8, 2),
  forecast_at_1d  NUMERIC(8, 2),

  -- Actuals
  actual_demand  INTEGER,
  actual_no_shows INTEGER,
  actual_cancellations INTEGER,
  actual_go_shows INTEGER,

  -- Accuracy metrics
  mape           NUMERIC(8, 4),
  bias           NUMERIC(8, 4),
  rmse           NUMERIC(8, 4),
  was_recalibrated BOOLEAN NOT NULL DEFAULT false,
  recalibration_count INTEGER DEFAULT 0,

  updated_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
  PRIMARY KEY (flight_id, cabin)
);

CREATE INDEX idx_rm_fa_airline ON rm_forecast_accuracy(airline_id);
CREATE INDEX idx_rm_fa_date ON rm_forecast_accuracy(departure_date);
CREATE INDEX idx_rm_fa_model ON rm_forecast_accuracy(model_type);
CREATE INDEX idx_rm_fa_mape ON rm_forecast_accuracy(mape) WHERE mape IS NOT NULL;
```

### rm_analyst_workbench

Pre-computed exception list for the manage-by-exception analyst workflow.

```sql
CREATE TABLE rm_analyst_workbench (
  flight_id      UUID NOT NULL,
  airline_id     UUID NOT NULL,
  flight_number  TEXT NOT NULL,
  departure_date DATE NOT NULL,
  origin         CHAR(3) NOT NULL,
  destination    CHAR(3) NOT NULL,
  cabin          TEXT NOT NULL,

  -- Exception flags
  attention_score INTEGER NOT NULL DEFAULT 0,
  exceptions     JSONB DEFAULT '[]',
  -- [
  --   {"type": "spill_risk", "severity": "high", "detail": "Y cabin 95% full, 14 days out"},
  --   {"type": "forecast_bias", "severity": "medium", "detail": "Consistently under-forecasting by 12%"},
  --   {"type": "competitive_alert", "severity": "low", "detail": "UA dropped fare by 15%"}
  -- ]

  -- Quick-view metrics
  load_factor_pct NUMERIC(5, 2),
  revenue_cents  BIGINT DEFAULT 0,
  days_to_departure INTEGER,
  booking_pace_vs_avg NUMERIC(6, 2),    -- percentage above/below average pace
  competitor_position TEXT,

  -- Override tracking
  has_active_override BOOLEAN NOT NULL DEFAULT false,
  override_count INTEGER DEFAULT 0,

  -- AI suggestions pending
  pending_suggestions INTEGER DEFAULT 0,

  updated_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
  PRIMARY KEY (flight_id, cabin)
);

CREATE INDEX idx_rm_aw_airline ON rm_analyst_workbench(airline_id);
CREATE INDEX idx_rm_aw_date ON rm_analyst_workbench(departure_date);
CREATE INDEX idx_rm_aw_attention ON rm_analyst_workbench(attention_score DESC);
CREATE INDEX idx_rm_aw_exceptions ON rm_analyst_workbench USING GIN (exceptions);
```

---

## Event Replay Examples

### Back-test: replay a flight's lifecycle with different RM policy

```sql
SELECT event_type, event_data, ce_time, actor_type
FROM event_store
WHERE stream_type = 'flight'
  AND stream_id = $1
ORDER BY sequence_no ASC;

-- Combined with booking and pricing events for full replay:
SELECT event_type, event_data, ce_time, actor_type
FROM event_store
WHERE correlation_id = $1  -- flight correlation ID
  AND stream_type IN ('booking', 'pricing', 'forecast', 'competitive')
ORDER BY ce_time ASC;
```

Feed the event sequence to a simulation engine with an alternative RM policy to compare outcomes.

### Pricing decision provenance chain

```sql
-- Start from a pricing decision, trace back to its causes
WITH decision AS (
  SELECT id, event_data, causation_id, correlation_id
  FROM event_store
  WHERE id = $1  -- pricing decision event ID
),
causal_chain AS (
  SELECT id, event_type, event_data, ce_time, causation_id
  FROM event_store
  WHERE id = (SELECT causation_id FROM decision)
  UNION ALL
  SELECT e.id, e.event_type, e.event_data, e.ce_time, e.causation_id
  FROM event_store e
  JOIN causal_chain c ON e.id = c.causation_id
  WHERE c.causation_id IS NOT NULL
)
SELECT * FROM causal_chain ORDER BY ce_time ASC;
```

### Model drift detection: forecast accuracy over time

```sql
SELECT model_type, model_version,
       date_trunc('week', departure_date) AS week,
       AVG(mape) AS avg_mape,
       AVG(bias) AS avg_bias,
       COUNT(*) AS flights
FROM rm_forecast_accuracy
WHERE airline_id = $1
  AND departure_date BETWEEN $2 AND $3
GROUP BY model_type, model_version, date_trunc('week', departure_date)
ORDER BY week;
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Event Infrastructure | 3 | event_store (partitioned), stream_snapshots, projection_checkpoints |
| Read Models | 5 | rm_flight_control, rm_market_dashboard, rm_pricing_history, rm_forecast_accuracy, rm_analyst_workbench |
| **Total** | **8** | |

---

## Key Design Decisions

1. **Nine stream types covering the full RM domain** — Flight, booking, forecast, pricing, competitive, market, AI, airline, and config streams separate concerns while correlation_id links related events across streams (e.g., a booking event triggers a forecast recalibration which triggers a bid price update).

2. **Causation chain for pricing provenance** — Every pricing event references its `causation_id` (the event that triggered it), enabling recursive traversal from a pricing decision back through forecast → booking → competitive signal — the Glass Box explainability chain.

3. **Distribution-aware actor types** — `gds`, `ndc_channel`, `pss_connector`, `atpco_sync`, and `competitive_feed` as first-class actor types track the origin of every signal entering the system, critical for understanding which distribution channel drove a pricing decision.

4. **Booking events are aggregated** — Booking events carry pax count and revenue, not passenger PII. The PSS owns passenger identity; the RM system consumes anonymised demand signals only, avoiding GDPR data controller obligations.

5. **Forecast events include model provenance** — Every `forecast.computed` event records model type, version, and feature importances, enabling model performance comparison across versions without a separate ML ops system.

6. **Competitive events as first-class streams** — Competitor fare captures, alerts, capacity changes, and market entries/exits are events, not just reference data updates. This enables temporal queries: "how did competitor X's pricing evolve in the 30 days before departure?"

7. **rm_flight_control as the pricing API read model** — The real-time pricing API reads from this pre-computed projection, not the event store. Sub-millisecond reads are achieved because all flight state is pre-aggregated.

8. **rm_forecast_accuracy for model governance** — Forecast snapshots at standard intervals (90d, 60d, 30d, 14d, 7d, 3d, 1d before departure) compared with actuals enable systematic model drift detection and bias monitoring.

9. **rm_analyst_workbench for exception management** — Pre-computed attention scores and typed exceptions let analysts focus on flights that need intervention rather than reviewing thousands of flights daily.

10. **Back-testing is native** — Replaying a flight's event stream with an alternative RM policy is a first-class capability, not a bolted-on simulation. The same event store that powers production also powers policy evaluation.

11. **Thin-route handling as events** — `forecast.thin_route_fallback` events explicitly record when a flight has insufficient historical data and which fallback method was used (cluster pooling, priors, etc.), making thin-route handling transparent and auditable.

12. **Pricing outcome tracking** — rm_pricing_history records both the decision context (forecast, load factor, competitor fares at decision time) and the outcome (was the seat eventually sold? at what price?), enabling closed-loop model evaluation.
