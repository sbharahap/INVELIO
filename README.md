# INVELIO (Edition 1): On-Device Indonesian Stock Analyzer

INVELIO is a multi-agent stock research platform for the Indonesia Stock Exchange (IDX), built with my team in two separate architectures:

1. **Edition 1 (this repository):** Local on-device LLM architecture running Qwen via Ollama, ChromaDB vector retrieval, PostgreSQL historical market tables, FastAPI, four LangGraph agents, and a native SwiftUI iOS client (`SahamAI` / `SahamIndo`).
2. **Edition 2 ([viraftryn/Sectors-Hackathon](https://github.com/viraftryn/Sectors-Hackathon)):** Cloud edition built with the same team for the Sectors AI Hackathon (Oct 2026) using Google Gemini API, Sectors Financial API v2, Sectors MCP Server, dual-layer caching (cutting repeated API calls from ~2,000 to 290), and 120 automated pytest backend checks.

Full visual case study and demos: [INVELIO on sbharahap.my.id](https://sbharahap.my.id/#project-invelio)

## System overview

Retail investors evaluating Indonesian stocks usually jump between price charts, financial ratios, macroeconomic indicators, and scattered news articles. This edition runs the entire analysis pipeline locally without paid cloud LLM APIs, combining structured IDX historical data in PostgreSQL with semantic news retrieval in ChromaDB.

```mermaid
flowchart LR
    IOS["SwiftUI iOS Client (SahamAI / SahamIndo)"] -->|REST API| API["FastAPI Backend (backend/main.py)"]
    API --> AG["LangGraph Multi-Agent Orchestrator"]
    AG --> SC["Scoring Agent (scoring_agent.py)"]
    AG --> CB["Chatbot Agent (chatbot_agent.py)"]
    AG --> AL["Alert Agent (alert_agent.py)"]
    AG --> RG["RAG Retriever (backend/rag/)"]
    SC --> PG["PostgreSQL (Prices & Fundamentals)"]
    AL --> PG
    RG --> CH["ChromaDB (News & Filings)"]
    AG --> OL["Local Qwen Model (Ollama)"]
```

<p align="center">
  <img src="docs/assets/invelio_arch.jpg" alt="INVELIO Edition 1 multi-agent architecture" width="49%">
  <img src="docs/assets/invelio_app.jpg" alt="INVELIO SwiftUI iOS client" width="49%">
</p>

## 5-year IDX rebalancing backtest (2021 to 2025)

We backtested the scoring recommendations on historical IDX data from 2021 to 2025 starting with IDR 1.0 billion initial capital. At each rebalancing window (weekly for swing trading, monthly for value investing), the portfolio rotates into the AI's top 5 recommended stocks by selling stocks that drop out of the top 5 and buying newly ranked ones.

| Strategy | Rebalance cadence | Final value (from IDR 1.0B) | 5-year return |
| :--- | :--- | :--- | :--- |
| Swing trading (Top 5) | Weekly | IDR 2.832B | +183.21% |
| Value investing (Top 5) | Monthly | IDR 2.652B | +165.16% |
| IHSG benchmark | Buy and hold | IDR 1.442B | +44.17% |

![INVELIO 5-year IDX backtest vs IHSG](docs/assets/invelio_backtest.jpg)

Historical simulations are for research and evaluation only; they do not guarantee live trading performance.

For comparison, the separate fee-adjusted 5-year simulation in [Edition 2 (Sectors-Hackathon)](https://github.com/viraftryn/Sectors-Hackathon) covering 2022 to 2026 (including 0.3% transaction fees) returned +24.8% with a -31.4% max drawdown vs -8.9% and a -41.5% max drawdown for IHSG.

## Repository layout

| Path | Contents |
| :--- | :--- |
| `backend/main.py` | FastAPI entrypoint and route registration |
| `backend/agents/` | `scoring_agent.py`, `chatbot_agent.py`, `alert_agent.py` |
| `backend/rag/` | `indexer.py`, `retriever.py`, `evaluator.py` for ChromaDB RAG |
| `backend/db/` | PostgreSQL (`postgres.py`), ChromaDB (`chroma.py`), schema init (`init_db.py`) |
| `backend/data/` | Market data collectors, preprocessors, and domain models |
| `backend/scheduler.py` | Periodic data refresh and alert checks |
| `SahamAI/` & `SahamIndo/` | Native SwiftUI iOS clients (Dashboard, Chatbot, Alerts, Models, Network) |
| `docker-compose.yml` | Local PostgreSQL (`5432`) and ChromaDB (`8000`) containers |
| `PANDUAN_SETUP.md` | Full step-by-step Indonesian setup guide |

## Running locally

Prerequisites: Docker Desktop, Python 3.10+, Ollama with a local Qwen model pulled, and Xcode 15+ for the iOS client.

1. Start PostgreSQL and ChromaDB containers:
   ```bash
   docker compose up -d
   ```
2. Install Python dependencies and configure environment variables:
   ```bash
   python3 -m venv venv
   source venv/bin/activate
   pip install -r requirements.txt
   cp .env.example .env
   ```
3. Initialize database tables and start the FastAPI server:
   ```bash
   python -m backend.db.init_db
   uvicorn backend.main:app --reload
   ```
4. Open `SahamAI.xcodeproj` (or `SahamIndo/SahamIndo.xcodeproj`) in Xcode and point `NetworkManager.swift` to your local backend URL.

See [PANDUAN_SETUP.md](PANDUAN_SETUP.md) and [arsitektur_saham_ai_lengkap.md](arsitektur_saham_ai_lengkap.md) for detailed Indonesian architecture notes.
