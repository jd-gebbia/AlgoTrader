# Architecture Steering Document

## 1. System Overview

AlgoTrader is a self-hosted algorithmic trading platform built as a **Python monorepo**. It runs entirely on a local machine (Dell Precision Tower 3420) and is designed for paper and live trading via the Alpaca Markets API. The platform ingests market data, evaluates trading strategies, manages orders, tracks portfolio state, and exposes a local web dashboard — all as a single deployable Python application with clearly separated modules.

The system is designed to be:
- **Self-contained**: all services (database, scheduler, web UI) run on the same machine
- **Modular**: each concern is isolated in its own package with a defined interface
- **Observable**: structured logging and a web dashboard provide full visibility into system state
- **Recoverable**: persistent job store and database-backed state survive restarts
- **Safely testable**: a dedicated Testing_Mode allows end-to-end strategy validation against hypothetical portfolios and synthetic data with zero external dependencies

---

## 2. Technology Stack

| Concern | Technology | Notes |
|---|---|---|
| Language | Python 3.11+ | Required for `tomllib` stdlib support |
| Data ingestion | `yfinance`, `alpha_vantage` | Yahoo Finance (free, no key); Alpha Vantage (free tier, key required) |
| Data storage | PostgreSQL 15+ via `psycopg2` + `SQLAlchemy` ORM | Preferred for concurrent access; SQLite acceptable for single-user dev only |
| Strategy / indicators | `pandas`, `numpy` | Core indicator math |
| Backtesting | `backtrader` or `vectorbt` | Choose one per project; `vectorbt` preferred for speed |
| Order management | Custom Python module | See `orders/` package |
| Broker integration | `alpaca-trade-api` | Alpaca Markets paper and live trading |
| Scheduling | `APScheduler` with SQLAlchemy job store | Persistent across restarts; holiday-aware via `pandas_market_calendars` |
| Holiday calendar | `pandas_market_calendars` | NYSE calendar for market-hours awareness |
| Web dashboard | `Flask` + `Flask-Login` + `Chart.js` | Served locally on port 5000; LAN access only |
| Alerting | `smtplib` (Gmail SMTP or free SMTP) + `requests` (Slack webhook) | Optional; configured via env vars |
| Email reporting | `smtplib` + `email.mime` (stdlib) | End-of-day reports and immediate trade notifications; shares SMTP credentials with Alerter |
| Configuration | `PyYAML` or `tomllib` (stdlib) + `python-dotenv` | YAML for config files; `.env` for secrets |
| Logging | `structlog` + `logging.handlers.RotatingFileHandler` | Structured JSON logs with rotation |
| Testing | `pytest` + `hypothesis` | Unit, integration, and property-based tests |
| Dependency management | `pip` + `requirements.txt` (or `poetry`) | Pin all versions; separate dev requirements |
| Process management | `systemd` | Service unit for auto-start on boot; managed with `systemctl` |

---

## 3. Operating Modes

The platform supports three mutually exclusive operating modes, set via `trading_mode` in `config.yaml`:

| Mode | Value | Description |
|---|---|---|
| **Live** | `live` | Real orders submitted to Alpaca live trading account |
| **Paper** | `paper` | Real market data, simulated orders, no real money (default) |
| **Testing** | `testing` | Synthetic/stored OHLCV data, hypothetical portfolio, zero external connections |

**Testing Mode** is the safest mode for validating strategy logic. It requires no API keys, no live data, and sends no emails or alerts. The `Hypothetical_Portfolio` is initialised from `config.yaml` with a configurable starting equity and optional pre-seeded positions. OHLCV data is sourced from a user-supplied CSV file or from data already in the Data_Store.

---

## 4. Component Architecture

```
algotrader/
├── ingestion/        # Data_Ingester — fetches OHLCV data from yfinance / Alpha Vantage
├── storage/          # Data_Store — SQLAlchemy models, DB session management, query helpers
├── strategy/         # Strategy_Engine + individual strategy implementations
├── backtest/         # Backtester — runs strategies against historical data
├── orders/           # Order_Manager — constructs, validates, and tracks orders
├── broker/           # Broker_Adapter — Alpaca API wrapper + abstract broker interface
├── portfolio/        # Portfolio_Manager + Risk_Manager
├── scheduler/        # APScheduler setup, job definitions, market calendar integration
├── monitor/          # Monitor (system health checks) + Alerter (email/Slack)
├── reporter/         # Reporter — end-of-day Daily_Report emails + immediate Trade_Notification emails
├── dashboard/        # Flask app, Jinja2 templates, Chart.js integration
├── config/           # Config loader, validator, schema definitions
└── logging_setup/    # structlog configuration and handler setup
```

### Module Responsibilities

**`ingestion/`** — `Data_Ingester`
- Pulls OHLCV bars from `yfinance` and `alpha_vantage`
- Normalizes data to a common schema before writing to the database
- Handles rate limiting and API errors with retry logic

**`storage/`** — `Data_Store`
- Defines all SQLAlchemy ORM models (bars, orders, positions, portfolio snapshots)
- Manages database sessions and connection pooling
- Provides typed query helpers used by other modules

**`strategy/`** — `Strategy_Engine`
- Defines a base `Strategy` abstract class with a standard `generate_signals()` interface
- Each strategy implementation lives in its own file under `strategy/strategies/`
- The engine loads configured strategies and runs them against current data

**`backtest/`** — `Backtester`
- Wraps `backtrader` or `vectorbt` to run strategies against historical data from `Data_Store`
- Produces performance metrics: Sharpe ratio, max drawdown, CAGR, win rate
- Results are stored in the database and viewable in the dashboard

**`orders/`** — `Order_Manager`
- Constructs order objects from strategy signals
- Validates orders against risk limits (position size, daily loss limit)
- Tracks order lifecycle: pending → submitted → filled / rejected / cancelled

**`broker/`** — `Broker_Adapter`
- Abstract `BrokerInterface` defines `submit_order()`, `cancel_order()`, `get_positions()`, `get_account()`
- `AlpacaAdapter` implements the interface using `alpaca-trade-api`
- Paper trading and live trading modes are toggled via configuration

**`portfolio/`** — `Portfolio_Manager` + `Risk_Manager`
- `Portfolio_Manager` tracks current positions, cash, and equity
- `Risk_Manager` enforces per-trade and portfolio-level risk rules before order submission

**`scheduler/`** — Scheduler
- Configures `APScheduler` with a SQLAlchemy job store for persistence
- Defines jobs: pre-market data ingestion, market-open strategy run, end-of-day reconciliation
- Uses `pandas_market_calendars` to skip weekends and NYSE holidays

**`monitor/`** — `Monitor` + `Alerter`
- `Monitor` checks system health: DB connectivity, broker connection, scheduler status
- `Alerter` sends email via `smtplib` or Slack messages via webhook on alerts and trade events

**`reporter/`** — `Reporter`
- Composes and sends the end-of-day `Daily_Report` email after the portfolio snapshot completes
- Sends immediate `Trade_Notification` emails within 60 seconds of each fill event
- Both report types share the SMTP credentials configured for the `Alerter`
- Recipient lists for daily reports and trade notifications are configured independently in `config.yaml`
- Retries failed sends with exponential backoff; emits an alert via `Alerter` on final failure

**`dashboard/`** — Flask App
- Serves a local web UI on port 5000
- `Flask-Login` protects all routes with username/password authentication
- Displays equity curve (Chart.js), open positions, recent orders, and system logs
- No external internet exposure; LAN access only

**`config/`** — Config Loader
- Loads `config.yaml` (or `config.toml`) at startup
- Validates required fields and types
- Merges with environment variables loaded by `python-dotenv`
- Enforces mode safety: prevents `trading_mode: testing` from running when live credentials are present

**`logging_setup/`** — Logging Configuration
- Configures `structlog` with JSON rendering
- Sets up `RotatingFileHandler` for persistent log files
- Provides a `get_logger(component_name)` factory used by all modules

---

## 4. Data Flow

The daily trading pipeline follows this sequence:

```
Scheduler
  └─► Data_Ingester        (fetch OHLCV bars for configured symbols)
        └─► Data_Store     (persist bars to PostgreSQL)
              └─► Strategy_Engine   (load bars, compute indicators, generate signals)
                    └─► Risk_Manager        (validate signals against risk limits)
                          └─► Order_Manager (construct and validate order objects)
                                └─► Broker_Adapter    (submit orders to Alpaca)
                                      └─► Portfolio_Manager  (update positions on fill)
                                            └─► Monitor / Alerter  (notify on events)
```

End-of-day reconciliation:
- `Portfolio_Manager` reconciles local state against broker account state
- Daily P&L snapshot is written to `Data_Store`
- `Reporter` sends the `Daily_Report` email to all configured recipients
- Dashboard reflects updated equity curve

Trade execution notifications:
- On each fill event, `Order_Manager` notifies `Portfolio_Manager` and `Reporter`
- `Reporter` sends a `Trade_Notification` email within 60 seconds of the fill

---

## 5. Hardware Context

**Machine**: Dell Precision Tower 3420
**OS**: Ubuntu 22.04 LTS

| Resource | Notes |
|---|---|
| CPU | Single-threaded strategy execution is fine; `vectorbt` can use multiple cores for backtesting |
| RAM | 8 GB minimum; 16 GB recommended for large backtests |
| Storage | PostgreSQL data directory on local SSD; log rotation keeps disk usage bounded |
| GPU | Not required |
| Network | Wired LAN connection recommended for reliability |
| PostgreSQL | Runs as a local `systemd` service on the default port 5432; installed via `apt` |
| Flask dashboard | Served on `0.0.0.0:5000`; accessible from any device on the LAN at `http://<tower-ip>:5000` |
| Auto-start | Managed as a `systemd` service unit; enabled with `systemctl enable algotrader` |

---

## 6. Security Principles

- **Credentials in env vars only**: API keys, database passwords, and SMTP credentials are loaded from environment variables via `python-dotenv`. Never hardcoded.
- **No secrets in git**: `.env`, `*.db`, and any file containing credentials must be listed in `.gitignore`.
- **Dashboard behind login**: All Flask routes require authentication via `Flask-Login`. Use a strong, unique password.
- **LAN only**: The Flask server binds to the local network interface. Do not expose port 5000 to the internet. No reverse proxy to the public internet.
- **Alpaca paper mode by default**: The platform defaults to paper trading. Live trading requires an explicit configuration flag (`trading_mode: live`) and the corresponding live API keys.
- **Principle of least privilege**: The PostgreSQL user used by the application should have access only to the `algotrader` database, not superuser privileges.
