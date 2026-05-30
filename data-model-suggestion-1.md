# Data Model Suggestion 1: Entity-Centric Normalized Relational

> Project: Airline Revenue Management · Created: 2026-05-26

## Philosophy

Revenue management is fundamentally a network optimisation problem where every entity — flight leg, O&D market, fare class, booking — is interconnected. A normalized relational model makes these relationships explicit through foreign keys and junction tables, enabling the complex multi-table joins that power network-level optimisation queries: "what is the displacement cost of selling a cheap ticket on leg A if it blocks a high-yield connecting itinerary on legs A+B?"

Each concept gets its own table: flights, legs, fare classes, bookings, forecasts, bid prices, pricing decisions, competitive fares. This separation ensures that a forecast model can be retrained independently of fare filing, that a pricing decision can reference both the forecast and the competitive landscape, and that an analyst override has a clear audit trail linking back to the original system recommendation.

The model aligns field naming with IATA AIDM entity definitions where practical, stores fare basis codes and booking designators per ATPCO conventions, and structures O&D markets as first-class entities rather than derived aggregations — because in airline RM, the O&D market is the fundamental unit of demand analysis.

**Best for:** Full-service or hybrid carriers needing network O&D optimisation with rigorous data integrity for regulatory fare filing and revenue accounting.

**Trade-offs:**
- Pro: Full referential integrity across the flight/market/fare/booking network
- Pro: AIDM and ATPCO alignment for interoperability with PSS and fare filing systems
- Pro: Each domain concept queryable independently for analytics
- Con: Many tables with complex joins for dashboard views
- Con: High-frequency booking and pricing data requires careful indexing
- Con: Schema changes needed for new fare structures or ancillary products

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| IATA AIDM | Entity naming for flights, offers, orders, customers, fares |
| IATA NDC 21.3 | Offer and order structure alignment; NDC message type mapping |
| IATA ONE Order | Order entity structure for modern retailing compatibility |
| ATPCO | Fare basis code, booking designator, rule category fields on fare_classes |
| IATA RAM | Revenue accounting fields on bookings for interline settlement |
| OAG | Schedule data fields on flights and flight_legs |
| GDPR | Data minimisation on passenger-level booking data; anonymisation flags |
| ISO 27001 | Audit trail design for pricing decision provenance |
| OpenAPI 3.1 | API-first design for PSS connector architecture |
| MCP | Exposing RM data to LLM-powered analyst interfaces |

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
                  'full_service', 'low_cost', 'hybrid', 'regional', 'charter', 'cargo'
                )),
  hub_airports  TEXT[] DEFAULT '{}',    -- IATA airport codes
  alliance      TEXT CHECK (alliance IN ('star', 'oneworld', 'skyteam', 'none')),
  pss_provider  TEXT CHECK (pss_provider IN (
                  'amadeus_altea', 'sabresonic', 'navitaire', 'radixx',
                  'hitit', 'ita_software', 'other'
                )),
  pss_config_json JSONB DEFAULT '{}',  -- PSS-specific connection config
  atpco_carrier_code TEXT,
  currency_code CHAR(3) NOT NULL DEFAULT 'USD',
  timezone      TEXT NOT NULL DEFAULT 'UTC',
  settings_json JSONB DEFAULT '{}',    -- RM system settings, thresholds, policies
  is_active     BOOLEAN NOT NULL DEFAULT true,
  created_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

### markets

```sql
CREATE TABLE markets (
  id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  airline_id    UUID NOT NULL REFERENCES airlines(id),
  origin        CHAR(3) NOT NULL,       -- IATA airport code
  destination   CHAR(3) NOT NULL,       -- IATA airport code
  market_type   TEXT NOT NULL CHECK (market_type IN (
                  'nonstop', 'connecting', 'multi_stop'
                )),
  direction     TEXT NOT NULL CHECK (direction IN ('outbound', 'inbound', 'both')),
  distance_km   INTEGER,
  competition_level TEXT CHECK (competition_level IN ('monopoly', 'duopoly', 'competitive', 'hyper_competitive')),
  seasonality_pattern TEXT CHECK (seasonality_pattern IN (
                  'business_dominant', 'leisure_dominant', 'mixed', 'flat', 'event_driven'
                )),
  avg_demand_daily NUMERIC(8, 1),
  is_thin_route BOOLEAN NOT NULL DEFAULT false,
  primary_competitors TEXT[] DEFAULT '{}', -- competitor IATA codes
  market_tags   TEXT[] DEFAULT '{}',      -- ['vfr', 'corporate', 'resort', 'hub_spoke']
  is_active     BOOLEAN NOT NULL DEFAULT true,
  created_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
  UNIQUE (airline_id, origin, destination, direction)
);

CREATE INDEX idx_markets_airline ON markets(airline_id);
CREATE INDEX idx_markets_od ON markets(origin, destination);
CREATE INDEX idx_markets_tags ON markets USING GIN (market_tags);
CREATE INDEX idx_markets_thin ON markets(is_thin_route) WHERE is_thin_route = true;
```

### flights

```sql
CREATE TABLE flights (
  id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  airline_id    UUID NOT NULL REFERENCES airlines(id),
  flight_number TEXT NOT NULL,           -- e.g., 'AA1234'
  departure_date DATE NOT NULL,
  scheduled_departure TIMESTAMPTZ NOT NULL,
  scheduled_arrival TIMESTAMPTZ NOT NULL,
  origin        CHAR(3) NOT NULL,
  destination   CHAR(3) NOT NULL,
  aircraft_type TEXT NOT NULL,           -- IATA aircraft type code
  total_capacity INTEGER NOT NULL,
  cabin_config  JSONB NOT NULL,          -- {"F": 12, "J": 42, "W": 28, "Y": 180}
  status        TEXT NOT NULL DEFAULT 'scheduled' CHECK (status IN (
                  'scheduled', 'open_for_sale', 'closed', 'departed', 'cancelled'
                )),
  is_codeshare  BOOLEAN NOT NULL DEFAULT false,
  operating_carrier TEXT,
  codeshare_partners JSONB DEFAULT '[]', -- [{carrier, flight_number, inventory_type}]
  equipment_change BOOLEAN NOT NULL DEFAULT false,
  oag_schedule_id TEXT,
  created_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
  UNIQUE (airline_id, flight_number, departure_date)
);

CREATE INDEX idx_flights_airline ON flights(airline_id);
CREATE INDEX idx_flights_date ON flights(departure_date);
CREATE INDEX idx_flights_od ON flights(origin, destination);
CREATE INDEX idx_flights_number ON flights(flight_number);
CREATE INDEX idx_flights_status ON flights(status);
```

### flight_legs

```sql
CREATE TABLE flight_legs (
  id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  flight_id     UUID NOT NULL REFERENCES flights(id),
  leg_sequence  INTEGER NOT NULL,
  origin        CHAR(3) NOT NULL,
  destination   CHAR(3) NOT NULL,
  departure_time TIMESTAMPTZ NOT NULL,
  arrival_time  TIMESTAMPTZ NOT NULL,
  capacity      INTEGER NOT NULL,
  cabin_config  JSONB NOT NULL,
  block_time_minutes INTEGER,
  market_id     UUID REFERENCES markets(id),
  created_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
  UNIQUE (flight_id, leg_sequence)
);

CREATE INDEX idx_legs_flight ON flight_legs(flight_id);
CREATE INDEX idx_legs_market ON flight_legs(market_id);
CREATE INDEX idx_legs_od ON flight_legs(origin, destination);
```

### fare_classes

```sql
CREATE TABLE fare_classes (
  id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  airline_id    UUID NOT NULL REFERENCES airlines(id),
  fare_basis_code TEXT NOT NULL,         -- ATPCO fare basis code (e.g., 'Y26NR')
  booking_class CHAR(1) NOT NULL,        -- ATPCO booking designator (Y, B, M, H, Q, etc.)
  cabin         TEXT NOT NULL CHECK (cabin IN ('first', 'business', 'premium_economy', 'economy')),
  fare_type     TEXT NOT NULL CHECK (fare_type IN (
                  'published', 'private', 'negotiated', 'web', 'loyalty',
                  'group', 'corporate', 'consolidator'
                )),
  fare_amount_cents BIGINT NOT NULL,
  currency_code CHAR(3) NOT NULL,
  rules_json    JSONB DEFAULT '{}',      -- ATPCO rule categories: {advance_purchase_days, min_stay, max_stay, ...}
  -- {
  --   "advance_purchase_days": 14,
  --   "min_stay_days": 3,
  --   "max_stay_days": 30,
  --   "change_fee_cents": 20000,
  --   "refundable": false,
  --   "combinability": "end_on_end",
  --   "blackout_dates": ["2026-12-20", "2026-12-27"]
  -- }
  season_type   TEXT CHECK (season_type IN ('high', 'shoulder', 'low', 'peak', 'all')),
  effective_date DATE NOT NULL,
  discontinue_date DATE,
  atpco_tariff_number TEXT,
  atpco_rule_number TEXT,
  is_active     BOOLEAN NOT NULL DEFAULT true,
  created_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_fares_airline ON fare_classes(airline_id);
CREATE INDEX idx_fares_basis ON fare_classes(fare_basis_code);
CREATE INDEX idx_fares_class ON fare_classes(booking_class);
CREATE INDEX idx_fares_cabin ON fare_classes(cabin);
CREATE INDEX idx_fares_effective ON fare_classes(effective_date, discontinue_date);
```

### bookings

```sql
CREATE TABLE bookings (
  id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  flight_id     UUID NOT NULL REFERENCES flights(id),
  fare_class_id UUID NOT NULL REFERENCES fare_classes(id),
  market_id     UUID REFERENCES markets(id),
  booking_class CHAR(1) NOT NULL,
  cabin         TEXT NOT NULL,
  pax_count     INTEGER NOT NULL DEFAULT 1,
  revenue_cents BIGINT NOT NULL,
  currency_code CHAR(3) NOT NULL,
  ancillary_revenue_cents BIGINT DEFAULT 0,
  booking_channel TEXT NOT NULL CHECK (booking_channel IN (
                  'gds_amadeus', 'gds_sabre', 'gds_travelport',
                  'ndc', 'direct_web', 'direct_app', 'call_centre',
                  'ota', 'corporate', 'group'
                )),
  trip_type     TEXT CHECK (trip_type IN ('one_way', 'round_trip', 'multi_city', 'open_jaw')),
  advance_purchase_days INTEGER,
  length_of_stay_days INTEGER,
  is_connecting BOOLEAN NOT NULL DEFAULT false,
  connection_legs UUID[] DEFAULT '{}',
  pnr_locator   TEXT,
  booking_status TEXT NOT NULL DEFAULT 'confirmed' CHECK (booking_status IN (
                  'confirmed', 'cancelled', 'no_show', 'checked_in',
                  'boarded', 'flown', 'refunded'
                )),
  booked_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
  cancelled_at  TIMESTAMPTZ,
  is_group      BOOLEAN NOT NULL DEFAULT false,
  group_id      UUID,
  is_anonymised BOOLEAN NOT NULL DEFAULT false,
  created_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_bookings_flight ON bookings(flight_id);
CREATE INDEX idx_bookings_fare ON bookings(fare_class_id);
CREATE INDEX idx_bookings_market ON bookings(market_id);
CREATE INDEX idx_bookings_channel ON bookings(booking_channel);
CREATE INDEX idx_bookings_status ON bookings(booking_status);
CREATE INDEX idx_bookings_booked ON bookings(booked_at);
CREATE INDEX idx_bookings_class ON bookings(booking_class);
```

### demand_forecasts

```sql
CREATE TABLE demand_forecasts (
  id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  flight_id     UUID NOT NULL REFERENCES flights(id),
  market_id     UUID REFERENCES markets(id),
  cabin         TEXT NOT NULL,
  forecast_type TEXT NOT NULL CHECK (forecast_type IN (
                  'unconstraining', 'booking_curve', 'final_demand',
                  'willingness_to_pay', 'no_show', 'cancellation', 'go_show'
                )),
  model_type    TEXT NOT NULL CHECK (model_type IN (
                  'emsr_b', 'lp_network', 'arima', 'exponential_smoothing',
                  'deep_learning', 'bayesian', 'ensemble'
                )),
  model_version TEXT NOT NULL,
  days_before_departure INTEGER NOT NULL,
  forecast_mean NUMERIC(10, 2) NOT NULL,
  forecast_std  NUMERIC(10, 2),
  confidence_interval JSONB,            -- {"lower_95": 45, "upper_95": 72}
  by_fare_class JSONB DEFAULT '{}',     -- {"Y": 15.2, "B": 12.1, "M": 8.5, ...}
  price_elasticity NUMERIC(6, 4),
  seasonality_factor NUMERIC(6, 4),
  event_factor  NUMERIC(6, 4),          -- special event uplift/dampening
  competitive_factor NUMERIC(6, 4),
  bias_score    NUMERIC(6, 4),          -- forecast bias metric
  is_recalibrated BOOLEAN NOT NULL DEFAULT false,
  input_features JSONB DEFAULT '{}',    -- feature importance for explainability
  computed_at   TIMESTAMPTZ NOT NULL DEFAULT now(),
  created_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_fc_flight ON demand_forecasts(flight_id);
CREATE INDEX idx_fc_market ON demand_forecasts(market_id);
CREATE INDEX idx_fc_type ON demand_forecasts(forecast_type);
CREATE INDEX idx_fc_model ON demand_forecasts(model_type);
CREATE INDEX idx_fc_dbd ON demand_forecasts(days_before_departure);
CREATE INDEX idx_fc_computed ON demand_forecasts(computed_at);
```

### availability_controls

```sql
CREATE TABLE availability_controls (
  id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  flight_id     UUID NOT NULL REFERENCES flights(id),
  leg_id        UUID REFERENCES flight_legs(id),
  cabin         TEXT NOT NULL,
  control_type  TEXT NOT NULL CHECK (control_type IN (
                  'booking_class_au', 'bid_price', 'continuous_price'
                )),
  booking_class CHAR(1),                -- for class-based AU control
  auth_level    INTEGER,                -- authorisation level (seats available)
  bid_price_cents BIGINT,               -- for bid-price control
  continuous_price_cents BIGINT,         -- for classless pricing
  effective_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
  expires_at    TIMESTAMPTZ,
  forecast_id   UUID REFERENCES demand_forecasts(id),
  override_id   UUID,                   -- references analyst_overrides if manually set
  is_system     BOOLEAN NOT NULL DEFAULT true,
  created_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_avail_flight ON availability_controls(flight_id);
CREATE INDEX idx_avail_leg ON availability_controls(leg_id);
CREATE INDEX idx_avail_class ON availability_controls(booking_class);
CREATE INDEX idx_avail_effective ON availability_controls(effective_at);
CREATE INDEX idx_avail_type ON availability_controls(control_type);
```

### pricing_decisions

```sql
CREATE TABLE pricing_decisions (
  id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  flight_id     UUID NOT NULL REFERENCES flights(id),
  market_id     UUID REFERENCES markets(id),
  cabin         TEXT NOT NULL,
  decision_type TEXT NOT NULL CHECK (decision_type IN (
                  'class_open_close', 'bid_price_update', 'continuous_price',
                  'fare_change', 'ancillary_price', 'group_quote'
                )),
  request_context JSONB DEFAULT '{}',   -- shopping request context for continuous pricing
  recommended_price_cents BIGINT,
  actual_price_cents BIGINT,
  fare_class_id UUID REFERENCES fare_classes(id),
  wtp_estimate_cents BIGINT,            -- willingness-to-pay estimate
  displacement_cost_cents BIGINT,        -- O&D displacement cost
  forecast_id   UUID REFERENCES demand_forecasts(id),
  competitive_fare_id UUID,
  model_id      TEXT NOT NULL,
  model_version TEXT NOT NULL,
  confidence    NUMERIC(5, 4),
  explanation   JSONB DEFAULT '{}',     -- Glass Box explainability output
  -- {
  --   "primary_driver": "high_demand_business_segment",
  --   "factors": [
  --     {"factor": "demand_forecast", "weight": 0.45, "signal": "above_average"},
  --     {"factor": "competitor_price", "weight": 0.25, "signal": "competitor_raised_fare"},
  --     {"factor": "days_to_departure", "weight": 0.20, "signal": "inside_7_days"},
  --     {"factor": "load_factor", "weight": 0.10, "signal": "85_pct"}
  --   ],
  --   "narrative": "Price increased due to above-average business demand 5 days before departure..."
  -- }
  latency_ms    INTEGER,                -- API response time
  channel       TEXT,                   -- which distribution channel triggered this
  was_overridden BOOLEAN NOT NULL DEFAULT false,
  override_id   UUID,
  decided_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
  created_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_pricing_flight ON pricing_decisions(flight_id);
CREATE INDEX idx_pricing_market ON pricing_decisions(market_id);
CREATE INDEX idx_pricing_type ON pricing_decisions(decision_type);
CREATE INDEX idx_pricing_decided ON pricing_decisions(decided_at);
CREATE INDEX idx_pricing_model ON pricing_decisions(model_id);
```

### overbooking_profiles

```sql
CREATE TABLE overbooking_profiles (
  id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  flight_id     UUID NOT NULL REFERENCES flights(id),
  cabin         TEXT NOT NULL,
  no_show_rate  NUMERIC(6, 4) NOT NULL,
  cancellation_rate NUMERIC(6, 4) NOT NULL,
  go_show_rate  NUMERIC(6, 4) DEFAULT 0,
  overbooking_limit INTEGER NOT NULL,
  authorized_capacity INTEGER NOT NULL,  -- physical capacity + overbooking limit
  denied_boarding_cost_cents BIGINT NOT NULL,
  expected_revenue_gain_cents BIGINT,
  model_type    TEXT NOT NULL CHECK (model_type IN (
                  'static_historical', 'bayesian', 'reinforcement_learning'
                )),
  model_version TEXT,
  confidence    NUMERIC(5, 4),
  was_overridden BOOLEAN NOT NULL DEFAULT false,
  computed_at   TIMESTAMPTZ NOT NULL DEFAULT now(),
  created_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_ob_flight ON overbooking_profiles(flight_id);
CREATE INDEX idx_ob_cabin ON overbooking_profiles(cabin);
```

### competitive_fares

```sql
CREATE TABLE competitive_fares (
  id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  market_id     UUID NOT NULL REFERENCES markets(id),
  competitor    CHAR(2) NOT NULL,        -- competitor IATA code
  fare_amount_cents BIGINT NOT NULL,
  currency_code CHAR(3) NOT NULL,
  cabin         TEXT NOT NULL,
  fare_type     TEXT CHECK (fare_type IN ('lowest', 'median', 'business', 'premium')),
  source        TEXT NOT NULL CHECK (source IN (
                  'atpco', 'infare', 'oag', 'screen_scrape', 'gds_query', 'manual'
                )),
  departure_date DATE,
  advance_purchase_days INTEGER,
  captured_at   TIMESTAMPTZ NOT NULL DEFAULT now(),
  created_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_comp_market ON competitive_fares(market_id);
CREATE INDEX idx_comp_competitor ON competitive_fares(competitor);
CREATE INDEX idx_comp_captured ON competitive_fares(captured_at);
CREATE INDEX idx_comp_departure ON competitive_fares(departure_date);
```

### analyst_overrides

```sql
CREATE TABLE analyst_overrides (
  id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  airline_id    UUID NOT NULL REFERENCES airlines(id),
  analyst_id    UUID NOT NULL,
  override_type TEXT NOT NULL CHECK (override_type IN (
                  'availability', 'bid_price', 'overbooking_limit',
                  'fare_change', 'forecast_adjustment', 'class_open_close',
                  'market_strategy', 'group_block'
                )),
  target_type   TEXT NOT NULL,           -- 'flight', 'market', 'fare_class'
  target_id     UUID NOT NULL,
  original_value JSONB NOT NULL,
  override_value JSONB NOT NULL,
  reason        TEXT NOT NULL,
  valid_from    TIMESTAMPTZ NOT NULL DEFAULT now(),
  valid_until   TIMESTAMPTZ,
  status        TEXT NOT NULL DEFAULT 'active' CHECK (status IN (
                  'active', 'expired', 'reverted', 'superseded'
                )),
  approved_by   UUID,
  created_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_override_airline ON analyst_overrides(airline_id);
CREATE INDEX idx_override_analyst ON analyst_overrides(analyst_id);
CREATE INDEX idx_override_type ON analyst_overrides(override_type);
CREATE INDEX idx_override_target ON analyst_overrides(target_type, target_id);
CREATE INDEX idx_override_status ON analyst_overrides(status);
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
CREATE INDEX idx_audit_action ON audit_log(action);
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Airline & Market | 2 | airlines (tenants), markets (O&D pairs) |
| Flight Network | 2 | flights, flight_legs |
| Fares & Booking | 2 | fare_classes (ATPCO-aligned), bookings |
| Forecasting | 1 | demand_forecasts (multi-model) |
| Inventory & Pricing | 3 | availability_controls, pricing_decisions (with explainability), overbooking_profiles |
| Competitive Intelligence | 1 | competitive_fares |
| Analyst Tools | 1 | analyst_overrides |
| AI | 1 | ai_suggestions |
| Audit | 1 | audit_log (partitioned) |
| **Total** | **14** | |

---

## Key Design Decisions

1. **Markets as first-class entities** — O&D city pairs are the fundamental unit of airline revenue analysis. Markets own competitive intelligence, seasonality patterns, and demand characteristics independently from individual flights.

2. **ATPCO-aligned fare structure** — Fare basis codes, booking designators, and rule categories (advance purchase, min/max stay, change fees) follow ATPCO conventions, enabling direct fare filing integration.

3. **Multi-model forecast support** — The `model_type` column supports EMSR-b, LP, ARIMA, deep learning, Bayesian, and ensemble models, allowing gradual migration from classical to AI-native forecasting.

4. **Three control types in availability** — `booking_class_au` (traditional authorisation levels), `bid_price` (network optimisation), and `continuous_price` (classless) coexist, supporting airlines transitioning from fare-class to classless pricing.

5. **Glass Box explainability on pricing decisions** — The `explanation` JSONB captures primary drivers, factor weights, and a narrative justification for every pricing decision, addressing regulatory and analyst-oversight requirements.

6. **Displacement cost tracking** — `displacement_cost_cents` on pricing decisions captures the O&D network cost of selling a seat, critical for network-level revenue optimisation.

7. **Overbooking model types** — Static historical, Bayesian, and reinforcement learning overbooking models coexist per flight, enabling progressive sophistication.

8. **Competitive fare provenance** — Source tracking (ATPCO, INFARE, OAG, GDS query) on competitive fares ensures analysts know the freshness and reliability of competitive intelligence.

9. **Analyst override workflow** — Overrides capture original value, override value, and reason with approval workflow, creating full audit trail for regulatory review.

10. **Booking anonymisation flag** — `is_anonymised` on bookings supports GDPR compliance for WTP modelling that uses passenger-level booking histories.

11. **Codeshare handling** — `codeshare_partners` JSONB on flights captures partner carrier agreements and inventory sharing arrangements for codeshare revenue allocation.

12. **Latency tracking on pricing decisions** — `latency_ms` captures API response time for continuous pricing requests, critical for monitoring SLA compliance with GDS and NDC channels.
