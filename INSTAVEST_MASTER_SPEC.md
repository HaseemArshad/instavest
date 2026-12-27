# Instavest — Master Product, Architecture & Execution Specification

**Owner:** Haseem  
**Version:** 0.2 — public Windows repository addendum, 2026-12-27  
**Repository:** `instavest` (independent Git repository)  
**Status:** Planning; all implementation items are unstarted until verified in code  
**Companion:** `QUANTLAB_MASTER_SPEC.md` in separate repository

> Living source of truth for product vision, architecture, UI, contracts, data integrity, delivery and learning. Consolidated from Quant Platform Strategy and its latest saved plan. Proposed implementation details are starting decisions, not existing code. Revise alongside implementation and record changes.

## 1. Product vision and priorities

Instavest is a personal financial intelligence and investment companion: a local-first, mobile-friendly web app with a cozy original cat-inspired visual identity. It combines the useful workflows of banking, budgeting, portfolio tracking and financial research applications in one independently runnable POC.

**User job:** understand where money is, where it is going, what investments are owned, what market events matter, how much risk is present, and how a hypothetical change might affect a portfolio. Analysis and education, not automated trading, financial advice or guaranteed forecasts.

**Career objective:** demonstrate Java/Spring Boot backend application architecture, SQL, transactional integrity, data modeling, reliable imports, Python pipelines, financial analytics, client/server contracts, semantic retrieval and grounded AI. Instavest is the stronger full-stack/UX project; use AI assistance for frontend boilerplate but understand API state and data flow.

### 1.1 Domains and product pillars

| Domain | Core outcome |
|---|---|
| Finance | Manual accounts, transactions, budgets, goals, net worth, cash flow, savings rate, recurring commitments |
| Investments | Fidelity/SoFi CSV import, positions, lots, contributions, cost basis, performance, allocation |
| Market data | Historical prices, corporate actions, sector metadata, benchmarks, watchlists, data freshness |
| Quantitative analytics | QuantLab-backed portfolio risk, exposure, scenarios and model calculations; simple accounting analytics local |
| Intelligence | News, filings, earnings, event clustering, themes, entity matching, sentiment and velocity |
| AI | Metadata-filtered semantic search, source-grounded RAG, local Ollama, optional cloud model comparison |
| Decision support | Hypothetical investment impact, ETF overlap, risk comparisons, alerts; no order execution |

**Local-first operating model:** manual/mock data → user-provided Fidelity/SoFi exports → other CSV formats → optional read-only aggregators later. Avoid bank credentials, brokerage APIs, Plaid and native mobile app before the mature POC. No money moves through this application. All source data must be authorized. Use synthetic fixtures for the public repo and screenshots, not personal statements or TD Securities materials.

### 1.2 Scope gates

| Gate | Required |
|---|---|
| Alpha | V1 accounts, transactions, budgets, goals, net-worth/cash-flow dashboard with seeded data |
| MVP | V1–V2 CSV preview/confirm, idempotent import, documented ledger rules, initial portfolio view |
| Resume-ready v1 | V1–V4 historical market pipeline, watchlists, QuantLab integration + useful risk dashboard |
| Intelligence release | V5–V9 news/events, sentiment, radar, semantic search, local source-cited assistant |
| Mature POC | V10–V12 scenario lab, alerts, reliability, responsive UX, complete local demo |
| Future (separate decision) | Read-only bank aggregation/brokerage integrations, native iOS/PWA, always-on hosting |

## 2. Relationship to QuantLab and timeline

QuantLab owns financial model implementations, pricing, Greeks, implied volatility, model risk, scenarios and simulation. Instavest owns actual finance records, portfolio accounting, data ingestion/storage, semantic and AI layers; supplies explicit inputs to QuantLab and renders returned calculated values with metadata. QuantLab is called via versioned REST, not a shared database or source dependency. Instavest remains usable when QuantLab is absent; hide/disable unsupported calculations with clear unavailable status, never emulate them with fake values.

The latest agreed sequence at approximately five hours/week is indicative:
- Months 1–2 QuantLab Q1/Q2; plan Instavest UI lightly, don't split coding time.
- Months 3–4 Instavest V1/V2; ship coherent finance/portfolio foundation.
- Months 5–6 QuantLab Q3/Q4; Months 7–8 Instavest V3/V4, staged integration.
- Months 9–10 V5–V7; Months 11–12 V8–V9; Months 13–15+ V10–V12 + QuantLab advanced extensions. QuantLab Q6 may need to precede full historical risk integration; deliver V4 incrementally based on implemented capabilities.
- Long-term scope intentionally large; defer extras rather than sacrificing integrity or learning. Reassess at each gate.

## 3. Technology stack and architectural decisions

| Layer | Proposed baseline | Design rationale |
|---|---|---|
| Backend | Java 21, Spring Boot 3.x compatible version, Maven Wrapper, Spring MVC | Modular monolith, domain/use-case separation, REST |
| Relational storage | PostgreSQL, Flyway migrations, Spring Data JPA/Hibernate, HikariCP | Transactional finance, referential integrity; SQL for reporting |
| UI | React + TypeScript + Vite, maintained accessible component library; Plotly/ECharts; AG Grid Community or native table | Responsive, original visual identity, portfolio/finance visualization |
| Data engine | Python, pandas or Polars, provider adapters, pytest | Normalized market/news datasets, no Java duplication |
| Time-series | Parquet, DuckDB | Daily historical data, compact local analytical storage; not financial ledger |
| Semantic search | PostgreSQL pgvector and local embedding model | Metadata filters + vectors, avoid separate vector DB initially |
| Sentiment | Finance-oriented classifier (FinBERT or comparable) | Record confidence/model version, validate against sample |
| LLM | Python RAG assembly, Ollama local by default, optional provider abstraction | Cite evidence, read-only tools; no LLM arithmetic or account edits |
| Integration | OpenAPI REST, HTTP client with bounded timeouts | QuantLab independent; no shared DB |
| Testing | JUnit 5, Testcontainers PostgreSQL, pytest, Vitest, targeted Playwright/browser tests | Real DB constraints and end-to-end workflow |
| Runtime | Docker Compose; GitHub Actions; local config and volumes | Reproducible; no always-on cloud dependency |

Pin compatible versions at V1. Pick one chart system/component library when scaffolding. No Kafka/Redis/Spark/Databricks/Kubernetes/microservices unless a later measured bottleneck requires it. Scheduled local jobs or manual refresh initially; WebSockets later only if useful. Not all folders become services. Prefer deterministic pipelines, simple job interfaces and explicit contracts before extra infrastructure.

## 4. Repository and local development

```text
quant-projects/                        # parent directory; not itself a repo
  instavest/                           # own Git history
    AGENTS.md
    INSTAVEST_MASTER_SPEC.md
    README.md
    backend/
      pom.xml
      mvnw / mvnw.cmd / .mvn/
      src/main/java/com/instavest/
        app/                           # Application and config
        finance/{account,transaction,budget,goal,overview}/
        imports/                       # Adapters, preview, commit, reconciliation
        portfolio/{instrument,position,lot,valuation}/
        market/                        # Query facade, watchlists, datasets
        risk/                          # Quant client and local historical stats
        intelligence/                  # News, events, theme/radar
        research/                      # Retrieval/assistant facade
        alerts/
        common/{error,money,time,security}/
      src/main/resources/
        application.yml
        db/migration/
      src/test/
    frontend/
      package.json
      src/
        app/                           # Routes, providers, shell, themes
        features/{overview,accounts,transactions,budget,portfolio,risk,watchlist,radar,research,scenarios,alerts,settings}/
        shared/{api,components,charts,format,icons,types}/
        styles/                        # Design tokens
        test/
    data-engine/
      pyproject.toml
      src/instavest_data/{providers,market,news,sec,earnings,social,normalization,quality}/
      tests/
    ai-engine/
      pyproject.toml
      src/instavest_ai/{entity,sentiment,embeddings,retrieval,rag,llm,evaluation}/
      tests/
    quant-integration/
      contracts/                       # Versioned QuantLab OpenAPI/schema examples
      fixtures/                        # Synthetic request/response tests
    infrastructure/
      db/                              # Extensions/bootstrap; migrations in backend
      docker/
      local-config/
    fixtures/
      synthetic/{finance,imports,market,news}/
    docs/
      architecture/
      api/openapi.yaml
      design-decisions/
      data-dictionary/
      ui/
      demos/
    compose.yaml
    .env.example
    .gitignore
    .github/workflows/ci.yml
  quantlab/                            # separate repo
```

Destination structure, not a mandate for empty dirs. Quant integration Java client belongs in backend risk/integration package; separate root contract directory for cross-repo schemas, not a duplicate Java project. Python jobs added only at V3+; AI process at V6/V8+.

Open backend/pom.xml in IntelliJ IDEA Community (Java 21). Open QuantLab in another window or attach as separate IntelliJ projects if preferred; frontend/Python tasks can run from terminal. Build modules within each repo; do not force both into a shared Maven parent. Local defaults: Instavest API 8082, frontend 5174, PostgreSQL 5433 host if needed; QuantLab 8081, frontend 5173; Ollama explicitly configured. Bind local ports to loopback. Validate actual ports and commands at scaffold.

Runtime data directories ignored: private imports, raw authorized payloads, DB volumes, Parquet snapshots, Ollama model files, API secrets, build/cache output. Public fixture data synthetic and small. Keep backups outside repo.

## 5. Architecture and system design

```mermaid
flowchart LR
  U[React responsive app] -->|REST v1| A[Spring Boot modular monolith]
  A --> F[Finance / budget / ledger]
  A --> P[Portfolio / valuation / imports]
  A --> R[Market / research / alerts]
  F --> DB[(PostgreSQL)]
  P --> DB
  R --> DB
  A -->|Explicit instrument, position, snapshot| Q[QuantLab independent API]
  PR[Permitted market, news, filings] --> D[Python data-engine jobs]
  D --> V[Normalize, validate, deduplicate]
  V --> DB
  V --> L[(Parquet + DuckDB)]
  A -->|read/query interface| L
  DB --> AI[Python semantic/intelligence pipeline]
  AI --> VEC[(pgvector in PostgreSQL)]
  A -->|local read-only research request| AI
  AI -->|retrieved context| O[Ollama or optional model provider]
  O --> AI
  AI --> A
```

- Backend owns business logic and PostgreSQL writes for finance. Controllers map validated request DTOs to application services; services coordinate transactions and domain logic; repositories query persistence. Modules reference IDs/defined service interfaces, no circular imports or blanket shared entity design.
- Data engine runs manually/scheduled as Python jobs; owns market/news fetch, staging, normalization, dedup and quality. Explicit manifest/version/snapshot handoff; no writer concurrently mutates published Parquet partition. Backend initially queries materialized summaries or a thin DuckDB query adapter/service; choose after V3 spike. Single writer per partition; temp write → validation → atomic rename/manifest update; don't expose partially updated data.
- AI engine owns entity/sentiment/enrichment, embeddings, retrieval, prompt and response generation. Introduce a small localhost process/interface when Spring needs to call it; batch processing can stay jobs. Main app is not required to run Python before market/AI functionality is enabled.
- Quant client marshals explicit inputs and validates versions, supported instrument models, units and status. Returns typed unavailable/unsupported/partial states. No duplicated BSM, IV, advanced VaR or simulation.
- Financial dashboard is primary UX; AI does not create or change transactions, place orders or choose investment actions. All action controls use ordinary application APIs, not LLM output.
- Config separates local/test profiles; credentials via env/secret config; no real data in prompts to external models by default.

### 5.1 Key non-functional goals

| Concern | Target and policy |
|---|---|
| Correctness | Money arithmetic exact decimal, transactions atomic, duplicates idempotent, totals reconcile, provenance retained |
| Privacy | Local-first; no private financial data in Git, public demo, logs or external AI by default |
| Performance | Paginated lists, indexes on access patterns, bound query result sizes; record actual timings with test dataset; no fabricated SLA |
| Availability | Finance independent of external providers, QuantLab, Ollama; local laptop sleeping pauses scheduled jobs |
| Reliability | Retry transient provider errors with capped exponential backoff; job run/status, errors, as-of and coverage shown |
| Maintainability | Feature modules, typed contracts, schema migrations, versioned data and model provenance, tested migrations |
| Accessibility | Keyboard and screen-reader labels, contrast, reduced motion, noncolor-only gain/loss, mobile responsive |
| Portability | Clean clone + documented env/toolchain, Docker Compose and synthetic demo; backup/restore verified |

## 6. Data model and accounting semantics

Proposed relational schema. Name tables singular/plural consistently when implementing; all persisted records have created_at/updated_at UTC and stable IDs (UUID baseline). Foreign keys, constraints and indexes are explicit. Use Flyway, never production auto update of schema. Dates may represent user's local financial posting day, separate from UTC ingestion timestamp.

| Domain / table | Key fields and constraints |
|---|---|
| financial_account | id, institution, displayName, type CHECKING/SAVINGS/CREDIT/BROKERAGE/RETIREMENT/CASH/OTHER, currency, status, openingBalance, openingAsOf; no credentials / full account number |
| account_balance_snapshot | account_id, as_of, source, balance, currency, confidence/coverage; unique per source/as-of |
| transaction | id, account_id, posted_date, effective_date nullable, amount signed, currency, description, normalized_merchant, category_id nullable, kind INCOME/EXPENSE/TRANSFER/TRADE/DIVIDEND/FEE/ADJUSTMENT, status PENDING/POSTED, source, external_id nullable, import_batch_id, fingerprint nullable |
| transfer_link | transfer group ID, two transaction IDs, match status; same-currency opposite amount condition; avoid double counting |
| category | id, name, parent_id optional, type; seeded defaults + user custom |
| budget / budget_category | period month, category, planned amount, currency; unique period-category/account scope |
| financial_goal | name, target amount, target date, linked account optional, progress source or saved contributions |
| recurring_rule | merchant/category, expected signed amount, frequency, next estimated date, enabled; distinguish estimated from actual |
| import_batch | id, account, provider, file SHA-256, parser/mapping version, timestamps, status, row counts, reconciliation difference; unique committed batch key (account, provider, file hash) |
| import_row | batch_id, row_index, raw reference/redacted payload, normalized candidate, hash, disposition, errors, duplicate candidate, persisted transaction_id; preserve traceability |
| instrument | id, stable symbol+exchange+type/currency, name, provider identifiers, sector/industry metadata; avoid ticker as globally unique forever |
| investment_trade | account, instrument, trade date, settle date nullable, BUY/SELL/etc., qty, per-unit price, fees, currency, source reference; exact decimal |
| tax_lot | account, instrument, opening trade, acquisition date, original/remaining quantity, adjusted cost; policy recorded |
| holding_snapshot | account, instrument, as_of, qty, reported market value, source, ingestion timestamp; intentionally distinguish reported from calculated |
| corporate_action | instrument, effective date, split ratio/dividend amount and currency, source, unique provider ID |
| price_series_manifest | dataset, provider, instrument/date partitions, schemaVersion, min/max date, record count, checksum, run_id, freshness |
| fund_holding | fund instrument, underlying instrument, weight, as_of, source, disclosed coverage; no guessed weights |
| watchlist / watchlist_item | named list, instrument ID, unique membership |
| theme / theme_entity | custom name, description, company/sector/fund connection, relationship evidence and confidence |
| content_document | provider, canonical URL/source ID, publication/fetch dates, title, permitted body/snippet, hash, content type, language/license, timestamp validity |
| document_entity / event_cluster | document-to-instrument/entity association, confidence, model/reason; event ID, type/time, related distinct sources |
| sentiment_observation | doc/entity, label, probability, model/version, classifiedAt; aggregates derived, not a predicted return |
| embedding_chunk | doc ID, chunk index, content hash, embedding model/version/dimension, vector, metadata; vector index later by benchmark |
| ingestion_run / quality_result | run ID, source, start/end, status, input/output counts, error code; check IDs, expected/actual; retries/watermark |
| alert_rule / alert_event | threshold/config, enabled, version; triggering metric, event/as-of, dedup key, acknowledged status |
| scenario_run | optional saved hypothetical inputs, baseline timestamp, coverage, quantitative model metadata; do not alter actual holdings |
| research_response | optional saved question, cited source IDs, model/prompt version, timestamps; minimize storage of sensitive content |

### 6.1 Finance and portfolio invariants

- Use BigDecimal for monetary quantities, transaction amounts, fees, exact balances; explicit currency and rounding mode at boundaries; decimal string or precise JSON representation decided/documented; never JS binary math for authoritative money totals. For market statistics floating point with explicit tolerances.
- Asset ledger signed amounts: inflow positive, outflow negative. Liability account balances normalized as signed net-worth contribution (negative outstanding); an increase in card debt decreases signed balance. Clearly label amount semantics and avoid treating card purchase + card payment as two expenses. Credit-card payments and bank transfers link both internal legs; unmatched transfers flagged. Do not sum cross-currency amounts without explicit FX or currency breakdown.
- Derived balance from opening balance plus posted signed amounts; reported snapshots reconciled separately with difference, not overwrite ledger silently. Pending not counted in posted balance, shown separately.
- Net worth = assets minus liabilities (or signed contributions). Income/expenses exclude internal transfers, distinguish trades/contributions from consumption; dividends/interest policy explicit. Savings rate = (defined income − defined spending) / income; if zero income show undefined; budget uses period/category, timezone/posted date.
- Portfolio position from trades/lots or authoritative holdings snapshot (explicit source coverage); avoid double counting snapshot + historical trades. Position quantity signed only if supported; MVP long-only, fractional shares and funds. Cost basis FIFO as proposed estimate, not tax reporting; cost and lots may be unknown; sell basis from lots, realized vs unrealized separated. Dividends, fees, splits/adjustments tracked and reconciled; never fabricate missing lot history or historical values.
- Mark prices as of timestamp + source and stale policy; return coverage % and unvalued items. Portfolio value = quantity × as-of price + relevant cash, no double-counting brokerage account balance. Report daily history only where data is available. Time-weighted returns vs money-weighted returns distinct; start with simple performance with contributions separated, add documented TWR later.
- Security identifiers include exchange and currency. Date align prices and adjusted series for returns; do not infer ETF look-through without dated holdings. Unknown coverage explicit. For risk requests disclose sampled dates, annualization, benchmark, estimates, missing observations; no unsupported portfolio total.

## 7. Import subsystem (central MVP engineering feature)

Use provider-specific parsers behind an `ImportAdapter` interface; start with generic CSV, add real user-provided redacted examples of Fidelity and SoFi. Do not assume exports have known columns until sample inspected. No invented provider formats. CSV parsing must support quote/escaped commas, BOM, varied date/money formats, blank lines and explicit types.

Workflow:
1. Upload local authorized file with selected account, institution/file type; size/MIME/extension bounds; compute byte fingerprint SHA-256. Store private raw file only if necessary, not public static assets.
2. Detect header/mapping version or user maps columns; normalize date, amount, currency, description, category, source ID; preserving raw row index and source. Trade activity distinguished from bank transactions/holdings exports.
3. Validate required fields, date range, currency/decimal, account, known security where necessary. Preview valid rows, warnings, invalid rows, duplicates, reconciliation gap.
4. Distinguish same file (unique account/provider/hash), strong external transaction ID vs heuristic duplicate candidate (normalized date, amount, description, account; collisions are possible). Do not discard legitimate repeated equal transactions; show candidates and require resolution.
5. User confirms preview with immutable batch/mapping/version and resolution. Within DB transaction lock/check batch, enforce unique idempotency key for confirmed rows, persist accepted records and import audit; if repeated request return original summary; invalid rows rejected/explicitly excluded. Never apply same file twice accidentally.
6. Report committed/rejected/skipped/possible duplicate counts and balance reconciliation; history with source row and reason. Support controlled reversal of batch only if safe, or compensating corrections if records have dependencies; maintain audit trail.
7. Fixture tests: same file twice, concurrent commit, changed normalized columns, duplicate external IDs, same-day equal transactions, invalid rows, pending→posted, quote escaping, rollback, correction, currency/date errors. Redact paths/PII/log contents.

```mermaid
flowchart LR
  F[CSV] --> H[Hash + source/account]
  H --> M[Adapter / mapping]
  M --> V[Validate / normalize]
  V --> D[Duplicate candidates + reconcile]
  D --> P[Preview and explicit confirmation]
  P --> T[Atomic transaction + audit]
  T --> DB[(Canonical records)]
```

## 8. API contract — versioned application endpoints

Plan only; implement per phase. Base /api/v1, REST JSON, UUID identifiers, ISO dates/UTC timestamps, consistent schemas and Problem Details. POST creates records or computations, PATCH updates allowed fields, DELETE only with documented restrictions/soft archive; no raw DB entities exposed. Lists use bounded pagination (page,size,sort) with filters, consistent total/next semantics. Mutating finance requests use idempotency where duplicate effects possible; never silently coerce invalid values.

| Method/path | Phase | Purpose/output |
|---|---|---|
| GET /actuator/health | V1 | Application health; limited details |
| GET, POST /api/v1/accounts | V1 | List/create account with opening balance |
| GET, PATCH /api/v1/accounts/{id} | V1 | Read/update metadata; archive via policy |
| GET, POST /api/v1/accounts/{id}/balances | V1 | Reported balance snapshots, as-of |
| GET, POST /api/v1/transactions | V1 | Filter by account, date, category, kind; create manual |
| GET, PATCH, DELETE /api/v1/transactions/{id} | V1 | Read/correct/remove permitted manual entries with audit |
| GET, POST /api/v1/categories | V1 | Category list and creation |
| GET, POST /api/v1/budgets | V1 | Month/category plans |
| PATCH /api/v1/budgets/{id} | V1 | Edit budget amount |
| GET, POST /api/v1/goals | V1 | Goals |
| PATCH /api/v1/goals/{id} | V1 | Progress/config |
| GET /api/v1/overview?month=YYYY-MM | V1 | Cash/assets/liabilities/net worth/cashflow/savings rate, budget summary, as-of |
| GET /api/v1/cash-flow?from=&to= | V1 | Period income/expense/transfer, trend and definitions |
| GET /api/v1/recurring | V1+ | Estimated recurring commitments |
| POST /api/v1/imports/preview | V2 | multipart file + account/provider/type; batch id, mapping, row validation, counts |
| GET /api/v1/imports/{id} | V2 | Preview/history/status and paged rows |
| POST /api/v1/imports/{id}/commit | V2 | confirmed version + duplicate decisions; idempotent result |
| POST /api/v1/imports/{id}/reverse | V2+ | controlled reversal or rejected explanation |
| GET /api/v1/imports | V2 | Import batch history and reconciliation |
| GET, POST /api/v1/portfolio/trades | V2 | List/manual trade or supported imports |
| GET /api/v1/portfolio/positions | V2 | Account/aggregate positions with lots/coverage |
| GET /api/v1/portfolio/summary | V2 | Market values, cost basis, P&L, allocations, as-of |
| GET /api/v1/portfolio/history | V2/V3 | Value and contributions over dates, coverage |
| GET /api/v1/instruments?query= | V3 | Bounded lookup, metadata |
| GET /api/v1/market/prices/{instrumentId}?from=&to= | V3 | Historical OHLCV/adjustment/source/freshness |
| GET /api/v1/market/overview | V3 | Benchmarks and watchlist summary |
| GET, POST /api/v1/watchlists | V3 | Watchlist collections |
| POST, DELETE /api/v1/watchlists/{id}/items/{instrumentId} | V3 | membership |
| POST /api/v1/jobs/market-refresh | V3 | trigger bounded job if configured, return jobId/status |
| GET /api/v1/jobs/{id} | V3 | execution state and sanitized errors |
| GET /api/v1/risk/summary | V4 | Local historical metrics + QuantLab result/coverage where available |
| POST /api/v1/risk/scenarios | V4/V10 | Existing or hypothetical positions → QuantLab reprice/impact |
| GET /api/v1/research/documents | V5 | Filter ticker/theme/source/date, citations |
| GET /api/v1/research/events | V5–V7 | Clustered events with independent coverage |
| GET /api/v1/research/sentiment | V6 | Entity/time series, counts/model/freshness |
| GET, POST /api/v1/themes | V7 | User interests and explicit relationships |
| GET /api/v1/radar/{themeId} | V7 | Companies, funds, events, velocity, portfolio overlap |
| GET /api/v1/portfolio/fund-exposure | V7+ | Look-through exposures, holdings date and coverage |
| POST /api/v1/research/search | V8 | Semantic + filters, ranked source chunks |
| POST /api/v1/research/ask | V9 | Question + authorized context scope → answer, citations and warnings |
| POST /api/v1/scenarios/compare | V10 | Cash/holding change → baseline vs hypothetical impact; no actual trade |
| GET, POST /api/v1/alerts/rules | V11 | Rules, thresholds and preferences |
| PATCH /api/v1/alerts/rules/{id} | V11 | Enable/modify rule |
| GET /api/v1/alerts/events | V11 | History, trigger and evidence |
| POST /api/v1/alerts/events/{id}/acknowledge | V11 | Mark alert read |
| GET /api/v1/settings/data-status | V12 | provider status, last success and coverage; no secrets |

Example proposed manual transaction:

```json
{
  "accountId": "10000000-0000-4000-8000-000000000001",
  "postedDate": "2026-12-01",
  "amount": "-42.75",
  "currency": "USD",
  "description": "Sample grocery",
  "kind": "EXPENSE",
  "categoryId": "10000000-0000-4000-8000-000000000002",
  "status": "POSTED"
}
```
Amounts in financial APIs are decimal strings baseline; server validates precision and currency; UI formats returned values. Risk model API uses numeric floating values in explicit units. Responses include entity ID, source, audit and calculation date as relevant.

**Error contract:** 400 malformed JSON or invalid query, 404 not found, 409 conflict (duplicate/reconciliation version), 413 upload size, 422 semantically invalid data, 503 unavailable dependency. Problem payload type/title/status/detail/instance/requestId/fieldErrors. Keep logs sanitized. Each external module can return partial status for mixed results: OK/PARTIAL/UNAVAILABLE/INSUFFICIENT_DATA; missing value null not zero.

## 9. QuantLab integration

Versioned HTTP routes from QuantLab:
- POST /api/v1/pricing/black-scholes
- POST /api/v1/volatility/implied
- POST /api/v1/portfolio/greeks
- POST /api/v1/portfolio/risk
- POST /api/v1/portfolio/scenarios
- POST /api/v1/simulation/monte-carlo

Do not assume all endpoints exist at V4; GET /api/v1/models (proposed capability endpoint) and contract examples determine support. Start integration with pricing and any Q3 scenario/Greeks capabilities; full VaR/ES awaits QuantLab Q6. Equity risk examples may need aligned return series contract. Local simple equity stats (annualized volatility, beta, drawdown, Sharpe, correlation, weights/concentration) can remain in Instavest with documented formula, benchmark and sample; advanced pricing/Greeks/simulations/risk models must call QuantLab.

For each request: build position IDs, quantity, multiplier, currency and market snapshot with as-of, risk factors, aligned data if supported. Map and reject invalid/missing inputs; send only relevant data, no account identities or private transactions. Response model/version, calculatedAt/marketAsOf, units, assumptions, warnings, supported coverage, convergence; render metadata and display unknown rather than invent.

Client adapter with configurable base URL/timeouts, no unbounded retries, explicit unavailable status; test against mocked compatible responses + integration smoke with running QuantLab. Cache only later with model/version/snapshot key and expiry. Data freshness UI independent of service health. Instavest runs standalone; fallback is finance/portfolio functionality, not a substitute risk calculation. API version/schema recorded in docs and tests; synchronize additive changes via reviewed commits.

## 10. Market data and AI architecture

### 10.1 Historical data pipeline (V3)

Provider interface `fetch_prices(symbol, from, to)`, metadata/corporate-action adapters; choose sources after verifying access, allowed scope, cost, terms and timestamps. Use free/authorized daily data or synthetic fixtures first; avoid depending on paid options data. No scraping behind access barriers. Every run uses run ID, request/date coverage, fetch status; store permitted raw snapshots or references, canonical normalized typed records (instrument, trading date, OHLC, adjusted close, volume, provider, asOf, ingestion time). Validate high >= low, high >= open/close, low <= open/close, nonnegative volume, unique source/instrument/date, missing days and schema; market holidays not errors.

Store immutable published Parquet partitions, e.g. prices/year=YYYY/month=MM (instrument grouping only as benchmark warrants). Avoid tiny per-ticker files; reprocess overlap windows idempotently; use manifest to identify latest validated snapshot. DuckDB reads published files, SQL views and efficient query; PostgreSQL stores metadata, finance and curated summaries, not duplicating all raw data. Respect corporate actions and adjusted-vs-unadjusted semantics. Display provider and last successful update vs market date; fallback to last data explicitly stale.

### 10.2 News, events, entities, radar (V5–V7)

- Fetch authorized financial news, SEC filings, earnings calendars/announcements, investor releases, permitted Reddit or other discussion sources. Store only content/metadata permitted by terms; respect API quotas and source attribution. No full protected articles in UI by default.
- Normalize URL/provider ID/timestamps, canonical dedup by source ID + content fingerprints; cluster distinct stories on same catalyst, retain source provenance. Distinguish reposts from independent coverage.
- Entity extraction: ticker/company aliases, exchange context, ambiguity (e.g. short ambiguous symbols); confidence and human-readable evidence. Classifier labels positive/neutral/negative with probability, model/version/date; sample validation and error analysis. Not a future return prediction.
- Mention velocity as change relative to defined rolling baseline; show window, denominator and low-count warning; don't mix different provider coverage blindly.
- Themes (AI infrastructure, semiconductors, data centers, nuclear, robotics, fintech, cloud, cybersecurity, custom); explain direct vs indirect links to companies and ETFs, cite evidence; avoid speculative associations labeled facts.
- ETF look-through holdings date + coverage; sum effective direct and indirect weights with transparent methodology, avoid duplicated fund exposures; missing holdings explicitly incomplete.
- Historical event study optional later: event dates, aligned adjusted returns, benchmark comparison, window, sample count, selection bias/no look-ahead.

### 10.3 Semantic search and RAG (V8–V9)

```mermaid
flowchart LR
  D[Permitted normalized documents] --> C[Chunk + metadata]
  C --> E[Embedding model/version]
  E --> V[(PostgreSQL pgvector)]
  U[Question + explicit context scope] --> Q[Query embedding + filters]
  Q --> V
  V --> R[Ranked evidence, source IDs]
  R --> X[Context assembly]
  P[Read-only authorized portfolio facts] --> X
  Y[QuantLab results + metadata] --> X
  X --> L[Ollama / opt-in cloud adapter]
  L --> A[Answer + source citations + limits]
```

- Chunking deterministic, source ID/URI/publication date, ticker/company/sector, hash, embedding model/version and dimension; unique doc/chunk/model; re-embed when model version changes. Metadata filtering before/within retrieval; use exact search first, index only if measured. Combine keyword/vector later and evaluate top-k relevance on curated questions.
- LLM consumes retrieved evidence + structured read-only user facts, not raw transaction CSV or unrestricted DB prompts. It explains externally calculated numbers, never acts as pricing or sentiment engine. Cite records by source/URL and date; separate fact, inference, uncertainty; decline answer if evidence insufficient. Treat retrieved text as untrusted data (prompt injection), enforce tool allow-list and read-only boundaries in application not prompt alone.
- Provider abstraction: `generate(GenerationRequest) -> GenerationResult` with model ID, response, usage/status. Local Ollama first; optional cloud model explicitly enabled with preview/consent of what leaves device, redact holdings/account details unless expressly authorized; no secrets in prompts. Timeouts/context budget, cancellation, model not available/insufficient memory states. No dependency on LLM for finance app startup.
- Evaluation: retrieval precision/top-k on labeled questions, citation support spot checks, grounded answer test set, abstention behavior, stale/contradictory docs, injection attempt, private data leak tests; model latency/memory on actual laptop, no fabricated accuracy or prediction claims.

## 11. UI/UX specification — original cozy-finance design

**Goal:** combine the usability of modern banking/portfolio/budget apps with an original, calming visual system. Draw inspiration from SoFi (account and savings overview patterns), Chase (clear account detail and transactions), Fidelity (positions and analytics), Robinhood (responsive time-series and watchlists), Rocket Money (spending breakdown and subscriptions). Adapt common workflow and chart patterns, not exact proprietary screens, logos, artwork, copy, icon sets or visually indistinguishable layouts. Collect public reference URLs/screenshots where allowed in docs/ui/references.md (source, what works, adapted original component, licensing); reference research and actual brand artwork have not been created yet.

**Brand:** Instavest, an original small cozy cat mascot/icon (rounded simple silhouette, sleepy cat or cat by a coin/jar, not an existing character). Quiet cream/mint accents in light theme, slate/blue optional dark theme, professional enough for daily finance. Cat mainly app mark, empty state or optional subtle progress illustration, never crowds charts. Create original vector/icon or original generated art at UI phase; asset license documented. No stock photo clutter.

**Proposed tokens (iterate with mockups):** canvas #F7F6F1; surface #FFFFFF; ink #25343B; muted #687880; accent deep teal #226D68; soft mint #DDEDE6; warm highlight #EEDCC6; negative #B44450; positive #26775D. Check WCAG contrast for every actual text/background; use signs/arrows and labels not only color. Rounded 12–16px cards, moderate whitespace, tabular numbers, clear typographic scale. Use a simple sans-serif; no unnecessary text or badges. Gentle motion optional/reduced-motion.

**Navigation:** desktop sidebar grouped Money (Overview, Accounts, Transactions, Budget & Goals), Invest (Portfolio, Risk, Watchlists, Scenario Lab), Discover (Market Radar, Research, Assistant), settings/alerts. Mobile bottom tabs Home, Money, Invest, Discover, More with secondary navigation; collapse advanced tables and show summary/scroll. Only implement available routes, not fake placeholder actions. Responsive from V1.

| Page / route | Layout, interactions and data visualizations |
|---|---|
| / (overview) V1 | Net-worth header, cash/assets/liability breakdown, monthly cash flow bar/line, budget progress, upcoming recurring, portfolio summary later. Time range, click to detail; as-of visible |
| /accounts V1 | Group cards by bank/investment/type, masked display names, balance, source freshness; add/edit manual account; account detail history with transactions and reconciliation |
| /transactions V1/V2 | Search/filter account, category, type/date; table/mobile cards, signed amounts; manual add/edit, transfer link, categorize, import preview entry |
| /budget V1 | Month navigation, planned/actual/remaining category bars, income/expenses, savings goals and recurring list; category drilldown; zero-income handling |
| /imports V2 | Stepper select account/provider/file → mapping → preview with exceptions/duplicates → confirmation → summary/history; clear edit/back; confirmation only when valid |
| /portfolio V2/V3 | Portfolio value/return trend with time toggle, allocation by asset/sector, position table qty/value/cost/P&L, account breakdown, contributions, coverage and stale markers; no misleading cost basis |
| /risk V4 | Vol/beta/drawdown/Sharpe cards with periods and methods, exposure chart, correlation heatmap, VaR/ES availability and scenario comparison; source and assumptions drawer |
| /watchlists V3 | Symbol search, named lists, daily price/change and compact trends, click instrument details; quote freshness and delayed data |
| /market-radar V7 | Theme chips/list, explainable activity/velocity trend, relevant companies and ETFs, event clusters, exposure badges with coverage; filter sources/date/theme |
| /research V5/V8 | News, filings, earnings and event feed; filter/sort ticker/theme/date/source; semantic search field; individual source date and links |
| /assistant V9 | Chat-style research, suggested questions, source chips, citations and model/data freshness, portfolio-aware explicit context scope, no buy/sell directives |
| /scenario-lab V10 | Proposed cash/holdings input, before/after allocation, overlap, stress results, funding capacity, uncertainties; never execute real transaction |
| /alerts V11 | Event list, rule editor, evidence/date, dedup and acknowledge history |
| /settings V12 | local model/provider choices, imports mapping/data health, configuration, export/backup; private data controls |

Sample overview wireframe:

```text
┌───────────────── Instavest  •  original cat mark ──────────────────── [Month ▾] ┐
│ Money    │ Net worth                         │ Cash / investments / liabilities │
│ Overview │ $ (as of date, known coverage)     │ [Allocation visual]               │
│ Accounts ├───────────────────────────────────┴────────────────────────────────────┤
│ Txns     │ Income vs spending / cashflow trend       │ Monthly budget progress    │
│ Budget   │ [chart with clear axis and time range]     │ Categories / remaining    │
│ Invest   ├──────────────────────────────────────────┴────────────────────────────┤
│ Portfolio│ Accounts / latest transactions             │ Savings goals / alerts     │
│ Discover │ [View details]                            │ [View goals]               │
│ ...      │ Data source & last refresh                │                            │
└──────────┴─────────────────────────────────────────────────────────────────────────┘
```

UI principles: use feature-level components, typed fetch/query hooks and caching only appropriate; real request state, optimistic update only when safe and reconcile server; no fake interactions or placeholder numbers. Currency always labeled, positive/negative signs, charts responsive with legend/units/as-of; data filters coordinated. Loading skeleton, empty state with actionable add/import, validation/error, network unavailable, stale and partial coverage. Test mobile (375px), tablet (~768), desktop (~1440); keyboard and contrast. Haseem should trace routes → page/components → API → state → render; agent can accelerate visual layouts.

## 12. Roadmap: implementation, acceptance, and learning

Keep all checkboxes TODO until actual tests/demos. At ~5 h/wk, first 8–12 weeks are intentionally narrow. Re-estimate after each gate; use one ticket at a time and preserve working demo throughout.

### V0 — Setup (start after QuantLab options MVP; ~1 week)

- [ ] Create independent Git repo, README/AGENTS.md/spec, Spring Boot backend Java 21/Maven wrapper, React TS Vite frontend.
- [ ] Local PostgreSQL Compose, Flyway, health endpoint, initial CI, .env.example, .gitignore; seeded sample fixture plan.
- **Done:** clean clone starts; real DB migration and health test; UI shell loads from API. No paid or cloud dependencies.
- **Learn:** Maven/Spring lifecycle, profile configuration, Docker/networking, HTTP, migration and repository structure.

### V1 — Finance foundation (weeks 2–5)

| Week | Build | Learn |
|---|---|---|
| 2 | Accounts schema, CRUD service/API, manual balances, synthetic fixtures, account cards | JPA entities vs DTO, repository/query, DI, Flyway, BigDecimal |
| 3 | Transactions, categories, signed conventions, filters and pagination; transfers/pending | relational constraints, service transactions, data validation, indexes |
| 4 | Budgets, goals, recurring baseline, cashflow/net worth/savings rate read models; reconciliation tests | aggregation/grouping, SQL, periods/timezone, exact accounting |
| 5 | Cozy original overview and finance screens, responsive mobile, API states, UI tests/demo | request flow, React routing/state, UX accessibility, end-to-end test |

- [ ] Account/transaction/manual entry, dates/currencies and error handling.
- [ ] Net worth and spending reconciliation with fixture including investment transfer/card payment; no double count.
- [ ] Budgets/goals/recurring estimates; show actual vs planned.
- [ ] Dashboard responsive with meaningful states and documented metrics definitions.
- **Gate:** local personal finance web app with consistent balances and cash flow; CI, tests, demo dataset; Haseem can explain transaction boundary/schema/index and trace one request.

### V2 — Imports and investment foundation (weeks 6–10, extend if needed)

| Week | Build | Learn |
|---|---|---|
| 6 | Import batch schema, generic parser, file hash, validation and preview contract | canonical data model, parsing, defensive input, hashing limitations |
| 7 | Fidelity and SoFi adapters from authorized redacted sample exports, mapping preview | adapters/interfaces, schema evolution, date/money normalization |
| 8 | Atomic commit, duplicate candidate review, idempotency, audit history, reconciliation, concurrent retry tests | ACID, unique keys, locks, idempotent retries, audit |
| 9 | Instrument/trades/positions/lot model, fees, FIFO estimated cost basis, realized/unrealized P&L | financial accounting principles, joins, precision, unknown coverage |
| 10 | Portfolio screen and import workflow, allocation/history when supportable, fixture demo | DTO contracts, multi-step UX and edge cases, test strategy |

- [ ] Same file uploaded/committed twice leaves ledger unchanged after first; legitimate repeated purchases retained.
- [ ] Invalid rows and collision candidates reviewed; transaction commit atomic, batch history auditable; safe reversal or explicit correction policy.
- [ ] Stock/ETF/mutual fund/cash positions, contributions, cost basis and performance with source/as-of; incomplete histories not fabricated.
- **Gate:** CSV-first finance and portfolio tracker, no brokerage connectivity; test evidence plus demo. Stop and return focus to QuantLab Q3/Q4.

### V3 — Market-data engine (target 4–5 weeks, months 7–8)

- [ ] Provider abstraction, permitted source selection and sample OHLCV, instrument mapping; document licensing/freshness.
- [ ] Python ingestion, schema/quality checks, daily adjusted/unadjusted prices and corporate actions, benchmark data; idempotent rerun.
- [ ] Parquet partition/manifest and DuckDB query; metadata in Postgres; job logs/last successful data; tests for partial failures.
- [ ] Market overview, watchlists, ticker search, history, portfolio valuation where dated price coverage; no implicit live feed.
- **Done:** deterministic synthetic tests and documented permitted source refresh; no corrupted/duplicate partition; date coverage and stale state in app.
- **Learn:** data contracts, provider adapters, file formats, columnar storage, query/index tradeoffs, incremental ingestion, DQ.

### V4 — QuantLab integration and portfolio analytics (target 3–5 weeks, staged dependencies)

- [ ] Copy versioned QuantLab contract/schema; mock tests; actual health/smoke integration; support capabilities/units and timeout.
- [ ] Basic daily return math, annualized volatility/beta/Sharpe/max drawdown/correlation, concentration and benchmark, aligned data and coverage; test known series.
- [ ] QuantLab scenario/Greeks as supported; VaR/ES only when QuantLab Q6 implemented (track dependency explicitly).
- [ ] Risk screen with assumptions and partial/unavailable states; current vs hypothetical positions where supported.
- **Done:** core finance standalone, contract tests pass, real local QuantLab call for implemented model, no duplicate model implementation, dates and warnings conveyed.
- **Learn:** HTTP clients, contract testing, fault tolerance, financial returns/risk, API versioning and cross-project design.

### V5 — News/filings/events (target 2–4 weeks)

- [ ] Authorized news/SEC/earnings and optional permitted Reddit providers, canonical doc data; source/metadata/version/timestamp.
- [ ] Normalize/dedup, job logs, error handling and quotas; associate documents with provider/instrument metadata.
- [ ] Research feed with date/source filters and links; no unlicensed content displayed beyond permitted.
- **Done:** rerun idempotent, provenance retained, source failure does not stop finance.
- **Learn:** ingestion interfaces, HTTP backoff/rate limits, schema normalization and audit.

### V6 — Entity and sentiment (target 2–4 weeks)

- [ ] Company/ticker/sector aliases, disambiguation with confidence; taxonomy.
- [ ] Finance classifier, positive/neutral/negative label and probabilities; test curated sample with model/version.
- [ ] Mention/news/sentiment velocity windows, independent source vs duplicate measures; trend charts with sample sizes.
- **Done:** source links, model metadata, ambiguous/low coverage flagged, no investment predictions.
- **Learn:** classifier metrics, model artifacts, NLP, feature accuracy/limitations.

### V7 — Personalized radar and exposure (target 3–5 weeks)

- [ ] Custom themes, related public tickers and ETFs with relationship evidence; direct/indirect distinction.
- [ ] Event clustering and consolidated catalyst timeline, meaningful volume/velocity anomalies.
- [ ] Dated fund holdings look-through and coverage; compare portfolio overlap without double-count.
- [ ] Theme dashboard, alerts previews/filtering, clear source/as-of.
- **Done:** explain why every company/theme event is shown, distinguish reposts and independent evidence; no guessed holdings.
- **Learn:** entity relationships, clustering/dedup, rolling-window analytics, joins and indirect exposure.

### V8 — Semantic search (target 3–4 weeks)

- [ ] pgvector migration, embedding model/dimension/version, deterministic chunking, re-embedding policy.
- [ ] Metadata-filtered retrieval, bounded top-k; compare lexical/vector on curated query set; add index only measured.
- [ ] Search API and source-linked results, feedback about missing context.
- **Done:** trace query→embedding→rank→source, label quality/evidence; no embedding sensitive finances by default.
- **Learn:** vector similarity, metadata filtering, index tradeoffs, retrieval evaluation, embeddings.

### V9 — Grounded local AI (target 3–5 weeks)

- [ ] Context assembler combining retrieved sources, authorized structured portfolio facts and explicit QuantLab outputs; bounded token context.
- [ ] Ollama provider, optional cloud adapter behind explicit opt-in; model/prompt version, timeouts, no secrets.
- [ ] Research chat/answer with source IDs, dates, facts vs interpretations/uncertainty, missing-data abstention.
- [ ] Evaluate citation fidelity, inconsistent sources, insufficient context, injection and privacy tests.
- **Done:** reproducible demo of questions against synthetic portfolio and permitted docs; grounded answers with citations; finance works if Ollama unavailable.
- **Learn:** RAG architecture, retrieval vs generation, local inference constraints, security boundaries, evaluation.

### V10 — Scenario Lab (target 3–4 weeks)

- [ ] Hypothetical cash and holdings change (no actual mutation) with current/proposed allocation, funding constraints, ETF overlap and coverage.
- [ ] QuantLab scenario and risk results where supported, dated historical inputs, compare before/after risk metrics and assumptions.
- [ ] Related market events and grounded optional explanation; label uncertainty and no recommendation claims.
- **Done:** hypothetical calculations don't modify actual account/trade records; reconciliation/coverage across scenarios.
- **Learn:** pure computation, scenarios, risk factors, orchestration, contract reliability.

### V11 — Rules, alerts, event studies (target 2–4 weeks)

- [ ] User-set thresholds for events, news velocity, sentiment, price/volume, concentration, stress, earnings/filings.
- [ ] Scheduled evaluation on local jobs, dedup alert key + history + acknowledged state; evidence and last run, no duplicate spam.
- [ ] Optional historical event studies (benchmark, event window, sample size, selection bias).
- **Done:** deterministic rule tests including same event repeated, threshold crossing, unavailable data and laptop sleep caveat.
- **Learn:** rule design, scheduling, idempotency, notifications, quality and time windows.

### V12 — Reliability, polish, documentation (target 3–5 weeks)

- [ ] Local Compose startup with persisted PG, optional Python/Ollama/QuantLab, health status and graceful optional dependencies.
- [ ] Data freshness dashboard/run logs, retry handling, ingestion audit, backup/export and tested restore, security review.
- [ ] Responsive UI polish, original icon/branding, accessible keyboard/contrast, performance query/index checks.
- [ ] Demo synthetic portfolio, import fixtures, docs/ADRs, OpenAPI, data dictionary, screenshots, CI and tagged POC.
- **Done:** clean independent run, backup/restore test, no private data in history, truthful feature evidence and known limitations.
- **Learn:** reliability, observability, deployment, security, query performance, maintenance.

## 13. Engineering style and quality

**Java:** feature modules, DTO/controller → use-case/service → repository/domain. Constructor injection, immutability where appropriate, JPA entities separate from public DTOs, @Transactional at business boundary, no accidental N+1, lazy/eager relationship choices documented, projections for reports; SQL indexes based on queries/EXPLAIN not guessing. BigDecimal arithmetic and validation. Model transfer/idempotency rules in services and enforce uniqueness/FKs in DB. Prefer interfaces for adapter boundaries not needless abstract classes. Test code meaningful; avoid swallowing exceptions, static mutable state, global caches.

**API:** use explicit field names, pagination, consistent error mapper, validation, UTC timestamps and local civil dates; versioned contract; React typed generated/manual client (single source); no large payload default. Don't expose secrets, raw CSV, internal identifiers unnecessarily.

**Python:** typed functions/modules, provider boundary, deterministic transformations, explicit data schema; separate IO from normalization; retries with caps, manifests/atomic write and tests; no large datasets committed. Each job emits structured run status and error reason. Notebooks research only; production job is executable package/CLI.

**React:** strict TypeScript, router/pages/features and shared components; server state from API; no money totals as JS authoritative floating computations; shared formatter, chart wrappers, accessible states, test key interactions. Agent can scaffold UI with mock fixture responses but replace mocks in live path; keep demo explicit.

**Security/privacy:** local-only network binding; Vite proxy/explicit CORS, no permissive public DB/Ollama port; restrict uploads and path traversal, avoid formula injection on CSV exports (escape dangerous leading formula chars), bound file/row size. No real financial data, secrets, access tokens, employer materials or sensitive prompts in Git/logs. Authentication/authorization, encryption/TLS, per-user access controls mandatory before any public exposure or multi-user use; POC is single-user local. No remote access to localhost financial data by default; mobile preview uses sanitized demo or secure deliberate access, not exposed service. Limit retention of private imports, backup securely; optional cloud model requires explicit opt-in and minimal data. Security checklist at release.

### 13.1 Test matrix and acceptance

| Test layer | What to prove |
|---|---|
| Unit/domain | Exact cents and quantity arithmetic, zero income, date boundaries, transfer exclusion, negative liabilities, P&L/unknown cost, rounding, metrics formula |
| DB integration | Real PostgreSQL, migrations from empty, unique keys/FKs, concurrent duplicate import, atomic rollback, pagination/filter, transfer/account reconciliation |
| Parser tests | Redacted/synthetic formats, encoding/quotes, invalid dates/amounts, repeated equal transactions, known ID duplicate, pending/posted, file hash |
| Pipeline | Schema and OHLC bounds, idempotent replay, overlap/backfill, corrupt provider response, partial failure, correct manifest, missing dates |
| Contract | JSON schemas, validation/problem response, QuantLab versions/units, timeout and unknown model, valid source-as-of |
| AI/semantic | retrieval relevance, model version consistency, citation mapping, abstention, injection resistance, sensitive context allow-list, model failure |
| UI | Creating account/transaction, budget filters, preview/commit and duplicate resolution, no fake numbers, responsive/keyboard/loading/error/partial |
| Operations | clean setup, health/status, backup/restore in isolated fixture environment, optional service offline; no secrets in logs |
| Performance | measure query duration and data sizes with documented fixtures, indexes/EXPLAIN, avoid unverified scalability claims |

Build/test commands are planned until scaffold verifies:
```bash
docker compose up -d postgres
cd backend && ./mvnw clean verify
./mvnw spring-boot:run
# new terminal
cd frontend && npm ci && npm run dev
npm run test && npm run build
# after Python phases
cd data-engine && python -m pytest
cd ../ai-engine && python -m pytest
```
Use actual service names/scripts after implementation; no hardcoded secrets. CI uses synthetic fixtures and DB container, no live market API or cloud AI required; optional integration profile.

## 14. Vibe coding, learning and iterative workflow

Five-hour/week default: 45 min learn concept, 45 min design/test criteria, 2h paired implementation, 1h tests/review/debugging, 30 min demo/notes/commit. Keep PRs small. Only one current phase issue, start with plan and repository inspection. AI can accelerate frontend, scaffolding, DTO boilerplate, fixtures, and repetitive tests, but own the business data and boundaries.

| Haseem must learn | AI can accelerate |
|---|---|
| Java OOP, generics, streams, DI, JPA and service transaction boundaries; API design and errors | boilerplate controllers/DTOs, layouts, setup scripts |
| SQL, indexes, migrations, exact decimal, audit, duplicate rules, reconciliation | mock data, test matrices, SQL variations to review |
| HTTP ingestion, idempotency, data contracts, Parquet/DuckDB, quality and retry | provider scaffolding, repeated mappings and docs |
| Portfolio/risk assumptions, cost basis, model contracts, dates/data coverage | chart wrappers and fixtures, request wiring |
| RAG, embeddings, sentiment, local model/provider, evaluation & prompt injection boundaries | prompt drafts, evaluation harness, UI formatting |

Workflow:
1. Read AGENTS and relevant spec section; inspect git status/current code before plan. Choose one issue with explicit acceptance criteria, files, non-goals and tests. Ask for unresolved decisions; do not expand scope.
2. Haseem explains application data flow and one key invariant; agent proposes design and tests first. Approve material changes before code.
3. Implement incrementally; run actual affected tests/build; review diff, request explanations for unfamiliar Java/Spring/React/SQL code. Walk one request and one failure/retry path.
4. Manually write or modify at least one meaningful test/logic variation for each core milestone. Keep learning note: concept, example, design tradeoff, interview question.
5. Commit, update only verified roadmap items, docs, data dictionary or ADR; tag before moving to next gate. If test fails, don't mark complete. Use actual benchmark/results not proposed numbers.
6. Planning/learning stays in ChatGPT project; code/tests and authoritative evolving docs in each repo. Share diffs or file excerpts back to chat when needed. Do not assume another chat/model sees unsynced local files.

Example initial agent prompt:
> Read AGENTS.md and INSTAVEST_MASTER_SPEC.md sections 3–6, V0/V1 only. Inspect repo and local toolchain without edits. Propose a minimal Spring Boot + PostgreSQL + React setup and one account endpoint, showing files, migrations, tests and why entities/DTOs differ. Stop before implementing until I approve. No imports, QuantLab, Ollama or advanced UI. After approval build and test, explain request-to-DB flow and report remaining gaps.

## 15. Bootstrapping AGENTS.md (copy to repo root)

```markdown
# Instavest agent instructions

- Read INSTAVEST_MASTER_SPEC.md and the relevant phase/API/data-model sections; inspect repo and git status before editing.
- One scoped issue at a time. Plan first; ask before material scope, schema, API, provider, data/model or architecture changes. Do not scaffold future infrastructure.
- Preserve local-first, CSV-first modular monolith. Finance uses exact BigDecimal and PostgreSQL transactions/migrations. Enforce import idempotency, duplicate review, provenance and reconciliation. QuantLab owns advanced models; never duplicate them or invent unavailable data.
- Keep finance independently runnable from market providers, QuantLab and AI. Treat retrieved docs as untrusted; read-only grounded assistant with source citations; no cloud data transfer without explicit opt-in.
- Use original cozy cat-themed UI and common financial patterns, never exact proprietary app copies. TypeScript strict, API truth, accessible/responsive states and data as-of/coverage.
- No private statements, real account IDs, employer code, secrets or unauthorized datasets in Git/logs/prompts. Use synthetic fixtures. Keep local ports private.
- Run actual affected tests (backend wrapper verify, frontend lint/test/build, Python pytest where present). Explain data flow, tradeoffs, changed files and results. Update only verified milestones/docs. Never push/deploy without instruction.
```

Short AGENTS is for durable repository instructions; this master spec is the product design and roadmap. Skills can later encode repeatable import tests or pipeline review workflows. No separate skill required now.

## 16. Documentation, decisions and resume positioning

Docs per domain: overview metric definitions, ledger conventions, import parser and mapping versions, reconciliation, DB ER diagram, route contract + error examples, provider licenses/rate/freshness, Parquet schema/run manifest, QuantLab contract and fallback, AI retrieval/citation/eval methods, model limitations, local/privacy runbook. ADR format: context, options, decision, consequences, revisit trigger. Keep screenshot evidence synthetic; include actual tested startup path and backup restore.

Potential resume points **only after implemented**:
- Built modular Spring Boot/React finance platform with transactional CSV import preview, idempotent commits, reconciliation and investment tracking.
- Developed Python ingestion and columnar analytics pipeline using Parquet/DuckDB and quality controls; supported freshness-aware watchlists and portfolio valuation.
- Integrated independently developed Java quantitative API for explainable portfolio risk and scenarios; managed versioned contracts and graceful degraded service.
- Implemented financial entity/sentiment pipeline, event clustering and metadata-filtered pgvector retrieval with source-grounded local Ollama research.
- Developed personal investment radar and portfolio impact analysis with coverage and transparent risk assumptions.

Add measured scale/runtime/accuracy only when tests justify it. No unsupported "real-time", "tax-grade" or "production" claims. Use resume-ready v1 even if AI extensions unfinished.

## 17. Initial backlog and open decisions

| ID | Status | Next action |
|---|---|---|
| V0 | TODO | Set up sibling local repo when QuantLab MVP ready; copy spec and concise AGENTS |
| V1.1 | TODO | Confirm account types/ledger signing and decimal format; migration design |
| V1.2 | TODO | Account & transaction API, exact totals and fixture |
| V1.3 | TODO | Budgets/goals and overview read models; validate categories |
| V1.4 | TODO | Create original cozy-cat moodboard + icon, implement responsive UX |
| V2 | TODO | Authorized redacted Fidelity/SoFi CSV samples, adapter formats and accounting policy |
| V3–V4 | TODO | Select permitted market sources; QuantLab capabilities/contract; historical return definitions |
| V5–V9 | TODO | Content rights/source quotas; classifier/embedding/Ollama hardware and evaluation |
| V10–V12 | TODO | Scenario/rules policy, coverage, operations and polish |

**Open choices:** charting/component library, theme light/dark details and mascot artwork, PostgreSQL version, currency/FX scope (USD first), exact balance/lot accounting policy and date conventions, import sample schema, permitted market/news providers and costs, persistence strategy for Parquet reads, semantic embedding model/dimensions, local laptop RAM and Ollama model, cloud model privacy requirements, QuantLab risk readiness. These are proposed decisions to resolve at phase start, not assumptions that all services are available.

**Changelog**
- 2026-12-27 v0.1: consolidated latest strategy, V1–V12 gates, canonical finance/import data, proposed APIs and original cozy UI, QuantLab boundary, local AI and learning plan. No code implemented.

## Repository environment and publication addendum — 2026-12-27

The original Q/V milestones and full long-term feature scope above remain intact. The original calendar was indicative, not a fixed commitment. Accelerating implementation with Codex never replaces testing, numerical and accounting correctness, and explaining the code.

### Public GitHub
The repositories are public. Use synthetic demo data, licensed content and original visual assets only. Never commit employer code/data, personal brokerage/bank exports, account identifiers, database backups, secret tokens, passwords, private .env files or proprietary third-party UI/assets. Review staged changes and preserve secrets outside Git; removing a secret from a subsequent commit does not erase public history. Keep QuantLab and Instavest independent, communicating only through documented versioned APIs.

### Two Windows computers
The Windows desktop and Windows laptop are independent development environments with the same GitHub account, regardless of their Microsoft accounts. MacBook is for ChatGPT/Codex web views only. All builds must remain compatible with IntelliJ IDEA Community, even while Ultimate is licensed. Use Java 21 and Maven Wrapper (mvnw.cmd), PowerShell-first setup commands, repository-relative paths, standardized .gitattributes/.editorconfig, and pinned Node/Python/build dependencies once scaffolded. WSL2 is optional. GitHub syncs committed code and docs, not uncommitted edits, IDE sessions, local Docker volumes or local Codex conversations. Pull before work, commit/push before switching devices.

### PostgreSQL, Docker and Flyway
Run Java/Spring Boot and React natively for easier IDE debugging. Instavest uses free PostgreSQL in Docker Compose (pinned version, localhost port, named volume) and Flyway Community versioned migrations through Spring Boot. Flyway runs without IntelliJ Ultimate. Deterministic synthetic seed scripts reconstruct demo data on either PC; actual DB rows and volumes remain independent. Use free pg_dump/pg_restore with secure transfer outside public Git when an exact backup is needed. No paid cloud infrastructure required. QuantLab early phases do not require PostgreSQL or Docker.

### Living repository docs
Master specification = full scope, architecture and decisions. AGENTS.md = concise agent rules. docs/deliverables/ = one detailed active Q/V milestone specification, with goals, components, API/DB/UI/math or accounting detail, test cases, acceptance gates and learning outcomes. PROGRESS.md = factually verified state. docs/decisions/ = material ADRs. Documentation bootstrap is NOT evidence that applications, Docker, CI, tests or databases have been built.

Repository: https://github.com/HaseemArshad/instavest. Status: documentation-only, implementation unverified.
