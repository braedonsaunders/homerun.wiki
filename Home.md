# Homerun Architecture Wiki

This wiki is the architecture reference for [Homerun](https://github.com/braedonsaunders/homerun) — a full-stack platform for building, backtesting, and executing prediction-market trading systems against Polymarket and Kalshi.

Each page zooms into one slice of the system. Start with the [System Overview](System-Overview) for the bird's-eye view, then jump into the area you're touching.

## Where to start

| If you're touching… | Read |
|---|---|
| Anything for the first time | [System Overview](System-Overview) |
| API routes, FastAPI lifespan, worker startup | [Backend Architecture](Backend-Architecture) |
| React UI, atoms, WebSocket client, state | [Frontend Architecture](Frontend-Architecture) |
| `AppSettings`, encrypted secrets, runtime hot-reload | [Settings and Secrets](Settings-and-Secrets) |
| Schema, Alembic migrations, `AsyncSessionLocal` patterns | [Database and Migrations](Database-and-Migrations) |
| Backend test conventions and fixtures | [Testing](Testing) |

## Data flow

| Layer | Page |
|---|---|
| Live feeds, UI `/ws`, Redis pub/sub, in-process event bus | [WebSocket and Events](WebSocket-and-Events) |
| Tag-based ingest filter (Settings → Scanner) | [Market Filter](Market-Filter) |
| Pre-scanner gates: regime, quality, prioritiser, depth | [Market Quality and Prioritization](Market-Quality-and-Prioritization) |
| Parallel BTC/ETH/SOL/XRP fast-binary pipeline | [Crypto Fast-Binary Lane](Crypto-Fast-Binary-Lane) |

## Workers

| Plane | Page |
|---|---|
| Trading hot path (scanner, orchestrator, fast trader, reconciliation) | [Worker Trading](Worker-Trading) |
| News intelligence, weather, Cox-PH trainer | [Worker News](Worker-News) |
| Wallet discovery, backtests, reverse-engineer queue | [Worker Discovery](Worker-Discovery) |

## Trading & execution

| Topic | Page |
|---|---|
| Generic signal-to-order flow | [Trader Pipeline](Trader-Pipeline) |
| Cox-PH fill simulator, live execution, reconciliation, redeemer | [Execution and Fills](Execution-and-Fills) |
| 9-module submission-side defence layer | [Execution Defense](Execution-Defense) |
| Copy-trade end-to-end (`source='traders'`) | [Copy-Trade Pipeline](Copy-Trade-Pipeline) |

## AI & intelligence

| Topic | Page |
|---|---|
| End-to-end map: which decisions are LLM vs classical ML | [AI and LLM](AI-and-LLM) |
| Adding or changing an LLM provider | [LLM Provider Layer](LLM-Provider-Layer) |
| LLM-driven wallet-mimicry pipeline | [Strategy Reverse-Engineer](Strategy-Reverse-Engineer) |
| Wallet scoring, insider/anomaly detection | [Wallet Intelligence](Wallet-Intelligence) |
