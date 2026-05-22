# AlgoTrader

A self-hosted algorithmic trading platform designed to run on a home server (Dell Precision Tower 3420). Built entirely with free, open-source tools — no paid data feeds or cloud services required.

## What it does

- Fetches daily market data from Yahoo Finance and Alpha Vantage
- Evaluates trading strategies (moving average crossover and others) on a daily schedule
- Submits and tracks orders via the Alpaca Markets free API (paper and live trading)
- Enforces risk limits: position sizing, max open positions, and drawdown halt
- Sends end-of-day email reports and immediate trade fill notifications
- Exposes a local web dashboard for portfolio monitoring, strategy status, and system health
- Supports three operating modes: **live** (real orders), **paper** (real data, no real money), and **testing** (synthetic data, hypothetical portfolio, zero external connections)

## Tech stack

Python 3.11 · PostgreSQL · SQLAlchemy · APScheduler · Flask · pandas · vectorbt · alpaca-trade-api · structlog

## Quick start

```bash
python3.11 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env                              # fill in API keys and credentials
cp config.example.yaml config.yaml               # configure symbols and strategy params
alembic upgrade head
python -m algotrader
```

Dashboard available at `http://localhost:5000` after startup.

See [`.kiro/steering/setup-guide.md`](.kiro/steering/setup-guide.md) for full setup instructions.

## ⚠️ Disclaimer

This software is for personal educational use only. It is not financial advice. Always start with paper trading and understand the risks before using real money.
