# Data Model Suggestion 2: Hybrid Relational + JSONB

> Project: Airline Revenue Management · Created: 2026-05-26

## Philosophy

Airline revenue management has one dominant aggregate: the **flight**. An RM analyst's primary workflow is examining a specific flight's demand forecast, current bookings by class, bid prices, overbooking limits, competitive landscape, and pricing decisions — all in one view. A hybrid model embeds this related data into the flight row as JSONB columns, so the analyst workbench can render a complete flight control page with a single-row fetch.

The second aggregate is the **market** (O&D pair), which accumulates competitive intelligence, historical demand patterns, and performance metrics independently from individual flights. Markets provide the context that informs flight-level decisions.

This architecture dramatically simplifies the real-time pricing API path. When a shopping request arrives for a specific flight, the pricing engine reads one row containing the current forecast, active bid prices, booking snapshot, and competitive context — no multi-table joins across 8 tables. For a system that must return pricing decisions in single-digit milliseconds across hundreds of millions of daily requests, this read-path simplification is the primary design driver.

The trade-off is that cross-flight analytics ("what is my total Y-class spill across all JFK-LAX flights this month?") requires JSONB extraction rather than simple column aggregation. But RM systems are overwhelmingly flight-centric in their operational mode, and analytics queries can tolerate the extra extraction cost.

**Best for:** Low-cost and regional carriers prioritising fast implementation, simple operations, and low-latency continuous pricing APIs.

**Trade-offs:**
- Pro: Single-row fetch for complete flight RM view — ideal for real-time pricing APIs
- Pro: 5 tables vs. 14 — simpler operations, faster development
- Pro: New fare types, ancillary products, or competitive metrics added without migrations
- Con: Cross-flight analytics require JSONB extraction
- Con: Application must enforce consistency between denormalised booking snapshots and actuals
- Con: JSONB schema evolution is invisible to the database

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| IATA AIDM | Flight and market entity naming conventions |
| IATA NDC 21.3 | Offer structure in pricing_json maps to NDC offer elements |
| ATPCO | Fare basis codes and booking designators in fare_classes_json |
| OAG | Schedule data fields on flights |
| GDPR | Booking data aggregated (not passenger-level) by default |
| OpenAPI 3.1 | JSONB payloads map directly to API response bodies |
| MCP | Flight aggregate exposed via MCP for LLM analyst queries |

---

## Core Tables

### airlines

```sql
CREATE TABLE airlines (
  id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  iata_code     CHAR(2) NOT NULL UNIQUE,
  icao_code     CHAR(3),
  name          TEXT NOT NULL,
  airline_type  TEXT NOT NULL CHECK (airline_type IN (
                  'full_service', 'low_cost', 'hybrid', 'regional', 'charter'
                )),
  hub_airports  TEXT[] DEFAULT '{}',
  pss_provider  TEXT,
  currency_code CHAR(3) NOT NULL DEFAULT 'USD',

  pss_config_json JSONB DEFAULT '{}',
  settings_json JSONB DEFAULT '{}',
  -- {
  --   "default_overbooking_pct": 5,
  --   "forecast_model": "ensemble",
  --   "pricing_mode": "continuous",
  --   "min_bid_price_cents": 5000,
  --   "spill_threshold_pct": 95,
  --   "spoilage_threshold_pct": 60,
  --   "atpco_carrier_code": "AA",
  --   "competitive_data_sources": ["infare", "atpco"]
  -- }

  is_active     BOOLEAN NOT NULL DEFAULT true,
  created_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

### flights

The central aggregate — everything an RM analyst or pricing API needs for one flight.

```sql
CREATE TABLE flights (
  id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  airline_id    UUID NOT NULL REFERENCES airlines(id),
  flight_number TEXT NOT NULL,
  departure_date DATE NOT NULL,
  origin        CHAR(3) NOT NULL,
  destination   CHAR(3) NOT NULL,
  scheduled_departure TIMESTAMPTZ NOT NULL,
  scheduled_arrival TIMESTAMPTZ NOT NULL,
  aircraft_type TEXT NOT NULL,
  total_capacity INTEGER NOT NULL,
  status        TEXT NOT NULL DEFAULT 'scheduled' CHECK (status IN (
                  'scheduled', 'open_for_sale', 'closed', 'departed', 'cancelled'
                )),

  -- Cabin and fare class configuration
  cabin_config_json JSONB NOT NULL,
  -- {
  --   "cabins": {
  --     "J": {"capacity": 42, "booked": 28, "revenue_cents": 8400000},
  --     "Y": {"capacity": 180, "booked": 142, "revenue_cents": 4260000}
  --   },
  --   "fare_classes": [
  --     {"class": "Y", "cabin": "Y", "fare_basis": "Y26", "fare_cents": 45000, "au": 180, "booked": 12},
  --     {"class": "B", "cabin": "Y", "fare_basis": "B14", "fare_cents": 38000, "au": 160, "booked": 25},
  --     {"class": "M", "cabin": "Y", "fare_basis": "M7NR", "fare_cents": 28000, "au": 120, "booked": 35},
  --     {"class": "H", "cabin": "Y", "fare_basis": "H3NR", "fare_cents": 19000, "au": 0, "booked": 40},
  --     {"class": "Q", "cabin": "Y", "fare_basis": "QAP14", "fare_cents": 12000, "au": 0, "booked": 30}
  --   ]
  -- }

  -- Demand forecast (current active forecast)
  forecast_json JSONB DEFAULT '{}',
  -- {
  --   "model_type": "ensemble",
  --   "model_version": "v2.3.1",
  --   "computed_at": "2026-05-26T10:00:00Z",
  --   "days_before_departure": 12,
  --   "by_cabin": {
  --     "J": {"mean": 38, "std": 4.2, "elasticity": -0.8},
  --     "Y": {"mean": 168, "std": 12.5, "elasticity": -1.4}
  --   },
  --   "no_show_rate": 0.06,
  --   "cancellation_rate": 0.12,
  --   "go_show_rate": 0.02,
  --   "bias_score": 0.03,
  --   "seasonality_factor": 1.15,
  --   "event_factor": null,
  --   "competitive_factor": 0.95,
  --   "booking_curve_position": "ahead_of_pace"
  -- }

  -- Pricing and availability control
  pricing_json  JSONB DEFAULT '{}',
  -- {
  --   "control_type": "bid_price",
  --   "bid_prices": {
  --     "J": 280000,
  --     "Y": 18000
  --   },
  --   "continuous_price": {
  --     "J": {"current_cents": 320000, "floor_cents": 250000, "ceiling_cents": 500000},
  --     "Y": {"current_cents": 22000, "floor_cents": 8000, "ceiling_cents": 55000}
  --   },
  --   "last_updated_at": "2026-05-26T10:05:00Z",
  --   "wtp_estimate": {
  --     "J": {"p25": 280000, "p50": 340000, "p75": 420000},
  --     "Y": {"p25": 15000, "p50": 22000, "p75": 32000}
  --   }
  -- }

  -- Overbooking
  overbooking_json JSONB DEFAULT '{}',
  -- {
  --   "by_cabin": {
  --     "J": {"limit": 2, "authorized": 44, "model": "bayesian", "db_cost_cents": 150000},
  --     "Y": {"limit": 10, "authorized": 190, "model": "reinforcement_learning", "db_cost_cents": 80000}
  --   },
  --   "total_authorized": 234,
  --   "expected_revenue_gain_cents": 450000,
  --   "computed_at": "2026-05-26T10:00:00Z"
  -- }

  -- Booking snapshot (aggregated, not per-passenger)
  bookings_json JSONB DEFAULT '{}',
  -- {
  --   "total_booked": 170,
  --   "total_revenue_cents": 12660000,
  --   "total_ancillary_cents": 850000,
  --   "by_channel": {"gds": 80, "ndc": 25, "direct_web": 50, "ota": 15},
  --   "by_trip_type": {"one_way": 45, "round_trip": 110, "multi_city": 15},
  --   "booking_pace": {"today": 8, "yesterday": 12, "7d_avg": 10.2},
  --   "connecting_pax": 35,
  --   "group_blocks": [{"group_id": "...", "pax": 20, "class": "M", "status": "confirmed"}],
  --   "last_booking_at": "2026-05-26T09:45:00Z"
  -- }

  -- Competitive landscape
  competitive_json JSONB DEFAULT '{}',
  -- {
  --   "competitors": [
  --     {"carrier": "UA", "lowest_cents": 18500, "cabin": "Y", "source": "infare", "captured_at": "..."},
  --     {"carrier": "DL", "lowest_cents": 19200, "cabin": "Y", "source": "atpco", "captured_at": "..."}
  --   ],
  --   "market_position": "at_market",
  --   "fare_gap_pct": -3.5,
  --   "alerts": []
  -- }

  -- Performance metrics
  performance_json JSONB DEFAULT '{}',
  -- {
  --   "load_factor_pct": 76.6,
  --   "yield_cents_rpm": 14.2,
  --   "rask_cents": 11.8,
  --   "spill_risk": "low",
  --   "spoilage_risk": "medium",
  --   "revenue_opportunity_cents": 350000,
  --   "analyst_attention_score": 72
  -- }

  -- Codeshare
  codeshare_json JSONB DEFAULT '{}',
  -- {"is_codeshare": false, "operating_carrier": null, "partners": []}

  -- Legs (for multi-leg flights)
  legs_json     JSONB DEFAULT '[]',
  -- [{"leg": 1, "origin": "JFK", "destination": "ORD", "dep": "...", "arr": "...", "capacity": 222}]

  -- Analyst overrides
  overrides_json JSONB DEFAULT '[]',
  -- [{"type": "bid_price_floor", "cabin": "Y", "value": 15000, "analyst": "...", "reason": "...", "until": "..."}]

  created_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
  UNIQUE (airline_id, flight_number, departure_date)
);

CREATE INDEX idx_flights_airline ON flights(airline_id);
CREATE INDEX idx_flights_date ON flights(departure_date);
CREATE INDEX idx_flights_od ON flights(origin, destination);
CREATE INDEX idx_flights_status ON flights(status);
CREATE INDEX idx_flights_number ON flights(flight_number);
CREATE INDEX idx_flights_forecast ON flights USING GIN (forecast_json);
CREATE INDEX idx_flights_pricing ON flights USING GIN (pricing_json);
CREATE INDEX idx_flights_performance ON flights USING GIN (performance_json);
```

### markets

O&D market aggregate with competitive intelligence and demand patterns.

```sql
CREATE TABLE markets (
  id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  airline_id    UUID NOT NULL REFERENCES airlines(id),
  origin        CHAR(3) NOT NULL,
  destination   CHAR(3) NOT NULL,
  market_type   TEXT NOT NULL CHECK (market_type IN ('nonstop', 'connecting', 'multi_stop')),
  is_thin_route BOOLEAN NOT NULL DEFAULT false,
  is_active     BOOLEAN NOT NULL DEFAULT true,

  -- Market characteristics
  characteristics_json JSONB DEFAULT '{}',
  -- {
  --   "distance_km": 3974,
  --   "competition_level": "competitive",
  --   "seasonality": "mixed",
  --   "avg_demand_daily": 450,
  --   "primary_competitors": ["UA", "DL", "B6"],
  --   "tags": ["business", "hub_spoke"],
  --   "price_sensitivity": "moderate",
  --   "typical_advance_purchase_days": {"business": 7, "leisure": 28}
  -- }

  -- Competitive intelligence
  competitive_json JSONB DEFAULT '{}',
  -- {
  --   "last_scan_at": "2026-05-26T08:00:00Z",
  --   "by_competitor": {
  --     "UA": {"lowest_Y": 18500, "lowest_J": 280000, "trend": "stable"},
  --     "DL": {"lowest_Y": 19200, "lowest_J": 295000, "trend": "increasing"}
  --   },
  --   "market_avg_Y_cents": 19500,
  --   "fare_position": "below_market",
  --   "sources": ["infare", "atpco"]
  -- }

  -- Historical demand patterns
  demand_patterns_json JSONB DEFAULT '{}',
  -- {
  --   "monthly_avg": {"jan": 380, "feb": 350, "mar": 420, ...},
  --   "dow_factor": {"mon": 1.15, "tue": 0.95, "wed": 0.90, ...},
  --   "booking_curve_shape": "late_booker_heavy",
  --   "channel_mix": {"gds": 0.40, "direct": 0.35, "ndc": 0.15, "ota": 0.10},
  --   "elasticity_estimate": -1.3,
  --   "connecting_pct": 0.22
  -- }

  -- Performance tracking
  performance_json JSONB DEFAULT '{}',
  -- {
  --   "period": "2026-05",
  --   "avg_load_factor_pct": 82.5,
  --   "avg_yield_cents_rpm": 13.8,
  --   "revenue_mtd_cents": 45000000,
  --   "spill_pct": 2.1,
  --   "spoilage_pct": 8.5,
  --   "forecast_accuracy_mape": 6.2
  -- }

  created_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
  UNIQUE (airline_id, origin, destination)
);

CREATE INDEX idx_markets_airline ON markets(airline_id);
CREATE INDEX idx_markets_od ON markets(origin, destination);
CREATE INDEX idx_markets_thin ON markets(is_thin_route) WHERE is_thin_route = true;
CREATE INDEX idx_markets_competitive ON markets USING GIN (competitive_json);
```

### ai_suggestions

```sql
CREATE TABLE ai_suggestions (
  id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  airline_id    UUID NOT NULL REFERENCES airlines(id),
  suggestion_type TEXT NOT NULL CHECK (suggestion_type IN (
                  'price_recommendation', 'forecast_recalibration',
                  'overbooking_adjustment', 'competitive_response',
                  'group_quote', 'ancillary_pricing', 'market_alert',
                  'spill_spoilage_warning', 'demand_shift_detected',
                  'explanation_narrative'
                )),
  target_type   TEXT NOT NULL,
  target_id     UUID NOT NULL,
  model_id      TEXT NOT NULL,
  model_version TEXT,
  input_json    JSONB NOT NULL,
  output_json   JSONB NOT NULL,
  explanation   JSONB DEFAULT '{}',
  confidence    NUMERIC(5, 4),
  status        TEXT NOT NULL DEFAULT 'pending' CHECK (status IN (
                  'pending', 'accepted', 'rejected', 'auto_applied', 'expired'
                )),
  reviewed_by   UUID,
  reviewed_at   TIMESTAMPTZ,
  feedback_json JSONB,
  created_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_ai_airline ON ai_suggestions(airline_id);
CREATE INDEX idx_ai_type ON ai_suggestions(suggestion_type);
CREATE INDEX idx_ai_target ON ai_suggestions(target_type, target_id);
CREATE INDEX idx_ai_status ON ai_suggestions(status);
```

### audit_log

```sql
CREATE TABLE audit_log (
  id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  airline_id    UUID NOT NULL,
  actor_id      UUID,
  actor_type    TEXT NOT NULL CHECK (actor_type IN (
                  'analyst', 'system', 'ai', 'pss_connector', 'api_client',
                  'scheduler', 'atpco_sync'
                )),
  action        TEXT NOT NULL,
  resource_type TEXT NOT NULL,
  resource_id   UUID NOT NULL,
  changes_json  JSONB,
  ip_address    INET,
  session_id    TEXT,
  created_at    TIMESTAMPTZ NOT NULL DEFAULT now()
) PARTITION BY RANGE (created_at);

CREATE INDEX idx_audit_airline ON audit_log(airline_id);
CREATE INDEX idx_audit_actor ON audit_log(actor_id);
CREATE INDEX idx_audit_resource ON audit_log(resource_type, resource_id);
CREATE INDEX idx_audit_created ON audit_log(created_at);
```

---

## Example Queries

### Complete flight RM view (single-row fetch for analyst workbench)

```sql
SELECT flight_number, departure_date, origin, destination, status,
       cabin_config_json, forecast_json, pricing_json,
       overbooking_json, bookings_json, competitive_json,
       performance_json, overrides_json
FROM flights
WHERE id = $1;
```

### Real-time pricing API (bid-price lookup)

```sql
SELECT pricing_json->'bid_prices' AS bid_prices,
       pricing_json->'continuous_price' AS continuous_prices,
       forecast_json->'by_cabin' AS demand_by_cabin,
       overbooking_json->'by_cabin' AS overbooking,
       bookings_json->>'total_booked' AS total_booked,
       total_capacity
FROM flights
WHERE airline_id = $1
  AND flight_number = $2
  AND departure_date = $3;
```

### Exception-based analyst workbench (flights needing attention)

```sql
SELECT flight_number, departure_date, origin, destination,
       (performance_json->>'analyst_attention_score')::int AS attention_score,
       performance_json->>'spill_risk' AS spill_risk,
       performance_json->>'spoilage_risk' AS spoilage_risk,
       (performance_json->>'load_factor_pct')::numeric AS load_factor
FROM flights
WHERE airline_id = $1
  AND departure_date BETWEEN $2 AND $3
  AND status = 'open_for_sale'
  AND (performance_json->>'analyst_attention_score')::int > 70
ORDER BY (performance_json->>'analyst_attention_score')::int DESC;
```

### Market competitive intelligence

```sql
SELECT origin, destination,
       competitive_json->'by_competitor' AS competitors,
       competitive_json->>'fare_position' AS fare_position,
       performance_json->>'avg_load_factor_pct' AS load_factor,
       demand_patterns_json->>'elasticity_estimate' AS elasticity
FROM markets
WHERE airline_id = $1
  AND is_active = true
ORDER BY (performance_json->>'revenue_mtd_cents')::bigint DESC;
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Airlines | 1 | Tenant with PSS config and RM settings embedded |
| Flights (central aggregate) | 1 | Forecast, pricing, overbooking, bookings, competitive, performance embedded |
| Markets | 1 | O&D aggregate with competitive intelligence and demand patterns |
| AI | 1 | ai_suggestions |
| Audit | 1 | audit_log (partitioned) |
| **Total** | **5** | |

---

## Key Design Decisions

1. **Flight as the primary aggregate** — Everything an RM system needs for one flight — forecast, bid prices, booking snapshot, overbooking limits, competitive fares, performance KPIs — is embedded in a single row. This maps directly to the analyst's mental model and the pricing API's read path.

2. **Aggregated bookings, not per-passenger** — Booking data is stored as aggregated counts and revenue by class, channel, and trip type. Per-passenger data stays in the PSS. This simplifies GDPR compliance and keeps the flight row manageable.

3. **Forecast embedded on flight** — The current active forecast (model type, predictions by cabin, no-show/cancellation rates, bias score) is embedded directly, so the pricing engine doesn't need a separate lookup.

4. **Dual pricing support** — Both `bid_prices` (traditional network RM) and `continuous_price` (classless) coexist in pricing_json, supporting airlines at any stage of the pricing evolution.

5. **WTP distribution in pricing_json** — Willingness-to-pay percentiles (p25, p50, p75) per cabin give the pricing engine the demand curve context for continuous pricing decisions.

6. **Market as a separate aggregate** — Competitive intelligence and demand patterns are market-level, not flight-level. Markets accumulate over time and inform flight-level decisions without duplicating data across flights.

7. **Performance metrics with attention scoring** — `analyst_attention_score` in performance_json enables exception-based management: analysts see a ranked list of flights needing intervention rather than reviewing every flight.

8. **Overrides embedded on flight** — Analyst overrides are embedded directly on the affected flight with reason and expiry, so the pricing engine checks one place for active overrides.

9. **Booking pace tracking** — Today's bookings, yesterday's, and 7-day average in bookings_json enable rapid pace-of-bookings assessment without historical queries.

10. **No separate fare_classes table** — Fare classes are embedded in cabin_config_json per flight, since authorisation levels and booking counts vary by flight. The fare basis codes and rules reference ATPCO definitions.
