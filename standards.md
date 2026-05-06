# Standards & API Reference

> Project: Airline Revenue Management · Generated: 2026-05-06

## Industry Standards & Specifications

### IATA Standards

**IATA NDC (New Distribution Capability) — XML Schema Standard**
- URL: https://developer.iata.org/en/ndc/
- Schema viewer and XSD downloads: https://airtechzone.iata.org/labs/tools/
- NDC is IATA's XML-based data transmission standard that governs how airlines create and distribute rich offers through third-party channels. Schema version 21.3 is the current milestone release, covering AirShopping, ServiceList, OfferPrice, OrderCreate, OrderRetrieve, and OrderViewRS message types. Any revenue management system generating dynamic offers must be NDC-compatible to integrate with modern distribution channels.

**IATA ONE Order Standard**
- URL: https://www.iata.org/en/programs/airline-distribution/retailing/one-order/
- Developer portal: https://developer.iata.org/en/one-order/
- ONE Order is an XML-based standard that consolidates PNRs, e-tickets, and EMDs (Electronic Miscellaneous Documents) into a single, unified Order record, replacing legacy booking and ticketing structures. Revenue management systems must produce offer outputs compatible with ONE Order to support airlines adopting modern retailing. IATA's industry goal is 100% Offers and Orders adoption by 2030.

**IATA Revenue Accounting Manual (RAM)**
- URL: https://www.iata.org/en/publications/manuals/revenue-accounting-manual/
- The RAM defines standard billing procedures for interline accounting of passenger, cargo, UATP, and miscellaneous revenues. It governs currency of collection and billing, invoice and credit note preparation, and interline dispute resolution procedures. Revenue management systems feeding data into revenue accounting pipelines must align with RAM-defined data structures and settlement rules.

**IATA Billing and Settlement Plan (BSP)**
- URL: https://www.iata.org/en/services/finance/bsp/
- The BSP is the IATA service for settlement of ticket revenues between agents and carriers. It defines financial data flows between airlines, GDS platforms, and travel agencies. Revenue accounting outputs from RM systems must conform to BSP data interchange formats for agent settlement.

**IATA DISH (Data Interchange Standards for Billing and Settlement Plans)**
- URL: https://www.iata.org/en/publications/bspdish/
- DISH is the global data interchange standard implemented across all BSPs. It provides a set of standard formats for reporting passenger sales and ticketing data for settlement purposes between BSPs, GDS platforms, airlines, and business partners. RM systems that feed into revenue accounting must produce DISH-compliant transaction records.

**IATA Simplified Invoicing and Settlement (SIS)**
- URL: https://www.iata.org/en/services/finance/sis/
- SIS supports interline billing between airlines using IS-XML (Integrated Settlement XML), the standard file format for submitting and receiving interline billing transactions. Revenue management outputs relating to interline proration and settlement must be compatible with SIS formats.

**IATA Airline Industry Data Model (AIDM)**
- URL: https://standards.atlassian.net/wiki/spaces/AIDM/
- Implementation guide: https://guides.developer.iata.org/docs/22-1_ImplementationGuide.pdf
- AIDM is IATA's canonical data model for the airline industry. It defines canonical entities — flights, offers, orders, customers, fares — that underpin NDC, ONE Order, and related standards. Revenue management data models should align with AIDM entity definitions to ensure interoperability.

**IATA Open API Hub**
- URL: https://api.developer.iata.org/hub
- IATA's API hub provides OpenAPI specifications for NDC API implementations, enabling airlines and vendors to build standards-compliant integrations. Revenue management APIs intended for external consumption should align with these OpenAPI specifications.

---

### ATPCO Standards

**ATPCO Fare Filing and Distribution**
- URL: https://www.atpco.net/
- Glossary: http://ac.updates.atpco.net/resources/glossary/r
- ATPCO is the industry standard for publishing and distributing airline fares. Over 87% of all fares globally are filed and distributed through ATPCO. Revenue management systems that generate pricing recommendations must be capable of filing resulting fares through ATPCO in ATPCO-standard fare record formats (Fare Basis Code, Booking Designator, Rule Categories 1–35). Systems targeting classless/continuous pricing must interface with ATPCO's evolving Continuous Pricing standards.

**ATPCO Sales Data Exchange (SDE)**
- URL: https://d3i59dyun0two3.cloudfront.net/wp-content/uploads/media/2025/01/14144845/SDE-ISR-TCN-guide.pdf
- SDE governs the exchange of sales data between ATPCO, airlines, and GDS platforms, covering First & Final transaction extraction, proration, and carrier settlement. RM systems consuming sales data for forecasting must ingest SDE-compliant data feeds.

---

### W3C & IETF Standards

**RFC 7231 — HTTP/1.1 Semantics and Content**
- URL: https://datatracker.ietf.org/doc/html/rfc7231
- The foundational HTTP specification governing REST API design. All revenue management REST APIs (pricing, availability, offer generation) should comply with HTTP semantics for methods, status codes, and content negotiation.

**RFC 8288 — Web Linking**
- URL: https://datatracker.ietf.org/doc/html/rfc8288
- Defines link relations for hypermedia APIs. Relevant for HATEOAS-style RM APIs that expose inventory and offer navigation.

**RFC 6749 — OAuth 2.0 Authorization Framework**
- URL: https://datatracker.ietf.org/doc/html/rfc6749
- The industry-standard authorisation protocol for API security. Revenue management APIs exposed to external PSS, GDS, and channel partners must implement OAuth 2.0 for access control.

**OpenID Connect 1.0**
- URL: https://openid.net/connect/
- Identity layer on top of OAuth 2.0. Required for airline staff authentication to RM analyst dashboards and for partner system authentication.

---

### Data Model & API Specifications

**OpenAPI Specification (OAS) 3.1**
- URL: https://spec.openapis.org/oas/v3.1.0
- The industry standard for documenting REST APIs. Revenue management APIs should publish OpenAPI 3.1 specifications to enable automated SDK generation and integration testing by airline IT teams and PSS vendors.

**JSON Schema (Draft 2020-12)**
- URL: https://json-schema.org/
- Standard for validating JSON data structures. RM API request and response bodies should be described with JSON Schema for contract testing and documentation.

**Protocol Buffers (protobuf)**
- URL: https://protobuf.dev/
- Binary serialisation format used for high-throughput, low-latency internal RM data pipelines (e.g., real-time bid price streaming to PSS). FLYR and similar platforms use low-latency binary protocols for pricing APIs handling hundreds of millions of requests.

---

### Security & Authentication Standards

**OAuth 2.0 (RFC 6749)**
- URL: https://datatracker.ietf.org/doc/html/rfc6749
- Mandatory for external API access by PSS vendors, GDS platforms, and channel partners.

**OWASP API Security Top 10**
- URL: https://owasp.org/www-project-api-security/
- Security guidelines specifically for REST APIs. Revenue management pricing APIs are high-value attack surfaces; OWASP API Security Top 10 compliance is essential to prevent fare manipulation attacks, data exfiltration, and availability disruption.

**ISO/IEC 27001:2022 — Information Security Management**
- URL: https://www.iso.org/standard/27001
- The global standard for information security management systems (ISMS). Airlines and their RM vendors are expected to hold or work toward ISO 27001 certification given the sensitivity of pricing, demand forecasting, and passenger data.

**GDPR (General Data Protection Regulation)**
- URL: https://gdpr.eu/
- Applicable to any RM system processing personal data of EU passengers (booking history, behavioural data used for WTP modelling). Data minimisation, purpose limitation, and right-to-erasure requirements affect how passenger-level demand data is stored and processed.

---

### MCP Server Specifications

**Model Context Protocol (MCP)**
- URL: https://modelcontextprotocol.io/
- An emerging open protocol for connecting AI language models to external tools and data sources. Sabre has announced an industry-first MCP server translating complex travel and airline logic into formats LLMs can act on (2026). Revenue management systems building AI analyst interfaces or LLM-powered pricing explanation layers should evaluate MCP as a standard for exposing RM data and actions to AI agents.

---

## Similar Products — Developer Documentation & APIs

### Amadeus for Developers

- **Description:** Amadeus provides a broad portfolio of airline and travel REST APIs including flight search, booking, inventory management, and revenue management integrations. The self-service API tier uses pay-as-you-go pricing and allows rapid prototyping.
- **API Documentation:** https://developers.amadeus.com/
- **SDKs/Libraries:** Python, Node.js, Java, Ruby, PHP, Swift, Kotlin — https://github.com/amadeus4dev
- **Developer Guide:** https://developers.amadeus.com/self-service/apis-docs/guides/developer-guides/
- **Postman Collection:** https://www.postman.com/amadeus4dev/amadeus-for-developers-s-public-workspace/
- **Standards:** REST/JSON, OpenAPI 3.x specifications published for all self-service APIs
- **Authentication:** OAuth 2.0 (client credentials flow)
- **Notable APIs:** Flight Offers Search, Flight Orders, Flight Choice Prediction (ML-based booking prediction), Airline Routes, Revenue Availability (enterprise tier)

---

### Sabre Developer Hub

- **Description:** Sabre's open developer platform provides REST and SOAP APIs for airline, agency, and travel applications, including flight search, booking management, seat maps, and revenue-adjacent capabilities. The 2026 platform introduces an MCP server for LLM-native integration.
- **API Documentation:** https://developer.sabre.com/
- **REST API Catalogue:** https://developer.sabre.com/product-catalog
- **Developer Guide:** https://www.sabre.com/developers/airline/
- **Standards:** REST/JSON and SOAP/XML; OpenAPI specifications available for REST endpoints
- **Authentication:** OAuth 2.0
- **Notable APIs:** Flights To (BargainFinderMax), Booking Management API, Flight Check API, Seat Maps

---

### IATA Open API Hub

- **Description:** IATA's API hub aggregates OpenAPI specifications for NDC API implementations across airlines and IT vendors, providing a reference point for standards-compliant distribution integrations.
- **API Hub:** https://api.developer.iata.org/hub
- **NDC Developer Portal:** https://developer.iata.org/en/ndc/
- **ONE Order Developer Portal:** https://developer.iata.org/en/one-order/
- **Standards:** XML (NDC schema, ONE Order schema), OpenAPI 3.x for REST-based NDC implementations
- **Authentication:** Varies by airline implementer; typically OAuth 2.0 or API key

---

### Air Canada NDC API

- **Description:** Air Canada's NDC implementation exposes offer management and order management capabilities through a public NDC API, serving as a reference implementation for NDC 21.3.
- **API Documentation:** https://ndc.aircanada.com/en/api/documentation/ndcapis
- **Standards:** IATA NDC XML schema (21.3), REST-wrapped XML
- **Authentication:** API key + OAuth 2.0

---

### OAG Flight Info API

- **Description:** OAG provides schedule, route, and flight status data APIs widely used as input data feeds for airline revenue management forecasting models (schedule data, competitor route intelligence).
- **API Documentation:** https://developers.oag.com/
- **Developer Guide:** https://www.oag.com/flight-info-api
- **Standards:** REST/JSON, OpenAPI documented
- **Authentication:** API key
- **Relevance:** Schedule and route data from OAG is a common upstream input to RM demand forecasting modules.

---

### PROS Platform API

- **Description:** PROS exposes modular REST APIs for its airline revenue management and dynamic pricing products, enabling integration with external PSS, availability engines, and distribution channels.
- **API Reference (overview):** https://apitracker.io/a/pros
- **Azure Marketplace listing:** https://azuremarketware.microsoft.com/en-us/marketplace/apps/proscpq.revenuemanagement
- **Standards:** REST/JSON; modular API design for PSS connector interoperability
- **Authentication:** OAuth 2.0; enterprise credentials provisioned per airline customer
- **Note:** Full API documentation is not publicly available; enterprise access required.

---

### FLYR Revenue Operating System API

- **Description:** FLYR's pricing API provides low-latency, per-request continuous pricing for airline shopping requests, returning optimised prices for any itinerary, ancillary, or product bundle in real time.
- **API Documentation:** Not publicly published (enterprise sales engagement required)
- **Reference:** https://flyr.com/airlines/revenue-optimization/
- **Standards:** REST/JSON low-latency API; PSS and GDS agnostic
- **Authentication:** Enterprise credentials
- **Relevance:** Reference architecture for building classless continuous pricing API layers.

---

### Volantio API

- **Description:** Volantio's post-booking platform exposes APIs for airlines to integrate voluntary flight change offer generation and customer communication workflows into their existing operational systems.
- **API Documentation:** Not publicly published (enterprise engagement required)
- **Reference:** https://www.volantio.com/
- **Standards:** REST/JSON; integrates with PSS (Navitaire partnership) and airline CRM
- **Authentication:** Enterprise credentials

---

### RMOL (Revenue Management Open Library)

- **Description:** Open-source C++ library implementing classical revenue management algorithms (EMSR, LP-based seat inventory optimisation). The only public open-source RM reference implementation for airlines.
- **Repository:** https://github.com/airsim/rmol
- **Documentation:** Inline code documentation and README
- **Licence:** LGPL
- **Standards:** No API standard; library interface only
- **Relevance:** Useful as an academic baseline for validating RM algorithm implementations; not suitable for production use without substantial extension.

---

## Notes

- **NDC transition velocity:** IATA's goal of 100% Offers and Orders adoption by 2030 means any new RM platform built today should treat NDC 21.3 / ONE Order compatibility as a foundational requirement, not an optional integration.
- **Classless pricing standards gap:** There is currently no published open standard for continuous/classless pricing API interchange. ATPCO is evolving its standards to accommodate dynamic pricing, but as of 2026 this area remains proprietary per vendor. This represents both a gap and an opportunity for an open-source platform to establish a reference API design.
- **MCP for RM:** Sabre's 2026 MCP server introduction signals that Model Context Protocol may become a significant integration pattern for LLM-powered analyst tooling in the RM space. Monitoring MCP adoption at the IATA level is recommended.
- **Data privacy:** WTP modelling and passenger segmentation using individual booking histories intersects with GDPR and emerging data sovereignty regulations in Asia-Pacific markets. Any RM platform handling per-passenger demand data must implement privacy-by-design principles from the outset.
