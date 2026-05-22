# Setup Guide

## 1. Prerequisites

Before starting, ensure the following are installed on your Dell Precision Tower 3420 running Ubuntu 22.04 LTS:

| Requirement | Version | Notes |
|---|---|---|
| Python | 3.11+ | Required for `tomllib` stdlib; use `python3 --version` to verify |
| PostgreSQL | 15+ | Runs as a local `systemd` service |
| Git | Any recent | For cloning and version control |

```bash
sudo apt update
sudo apt install python3.11 python3.11-venv python3-pip postgresql postgresql-contrib git
```

---

## 2. Installation

### Clone the repository

```bash
git clone <your-repo-url> AlgoTrader
cd AlgoTrader
```

### Create and activate a virtual environment

```bash
python3.11 -m venv .venv
source .venv/bin/activate
```

### Install dependencies

```bash
pip install --upgrade pip
pip install -r requirements.txt
```

For development (includes test tools, linters):
```bash
pip install -r requirements-dev.txt
```

### Set up the PostgreSQL database

```bash
sudo -u postgres psql
```

Then run the following SQL:
```sql
CREATE USER algotrader WITH PASSWORD 'your_strong_password';
CREATE DATABASE algotrader OWNER algotrader;
GRANT ALL PRIVILEGES ON DATABASE algotrader TO algotrader;
\q
```

### Run Alembic migrations

With the virtual environment active and `.env` configured (see next step):

```bash
alembic upgrade head
```

This creates all required tables in the `algotrader` database.

### Configure environment variables

Copy the example env file and fill in your credentials:

```bash
cp .env.example .env
```

Open `.env` in a text editor and set all required values (see Section 3–5 below for API key setup). The file should look like:

```dotenv
# Database
DATABASE_URL=postgresql://algotrader:your_strong_password@localhost:5432/algotrader

# Alpaca Markets
ALPACA_API_KEY=your_alpaca_api_key
ALPACA_SECRET_KEY=your_alpaca_secret_key

# Alpha Vantage
ALPHA_VANTAGE_API_KEY=your_alpha_vantage_key

# Flask dashboard
FLASK_SECRET_KEY=generate_a_long_random_string_here
DASHBOARD_PASSWORD=your_dashboard_password

# Alerting (optional)
SMTP_USER=your_email@gmail.com
SMTP_PASSWORD=your_gmail_app_password
SLACK_WEBHOOK_URL=https://hooks.slack.com/services/...
```

> **Never commit `.env` to git.** It is listed in `.gitignore`.

---

## 3. Alpaca API Setup

Alpaca Markets provides free paper trading (simulated) and live trading accounts.

1. Create a free account at [alpaca.markets](https://alpaca.markets)
2. In the Alpaca dashboard, navigate to **Paper Trading** → **API Keys**
3. Click **Generate New Key** and copy both the API Key ID and Secret Key — the secret is only shown once
4. Set the environment variables in your `.env` file:
   ```dotenv
   ALPACA_API_KEY=PKXXXXXXXXXXXXXXXXXXXXXXXX
   ALPACA_SECRET_KEY=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
   ```
5. The platform defaults to paper trading mode. To switch to live trading, you must:
   - Generate live API keys from the **Live Trading** section of the Alpaca dashboard
   - Set `trading_mode: live` in `config.yaml`
   - Replace the env vars with your live keys

> **Start with paper trading.** Run the platform in paper mode for at least several weeks before considering live trading.

---

## 4. Alpha Vantage Setup

Alpha Vantage provides free market data with a rate limit of 25 requests per day on the free tier.

1. Go to [alphavantage.co](https://www.alphavantage.co/support/#api-key)
2. Fill in the form to receive a free API key by email (instant)
3. Set the environment variable in your `.env` file:
   ```dotenv
   ALPHA_VANTAGE_API_KEY=XXXXXXXXXXXXXXXX
   ```

> The free tier allows 25 API requests per day and 5 per minute. The ingestion module respects these limits automatically. For higher volume, consider upgrading or relying primarily on `yfinance` (which has no key requirement).

---

## 5. Configuration

Copy the example config file:

```bash
cp config.example.yaml config.yaml
```

Open `config.yaml` and configure the platform for your needs. Key sections:

```yaml
# Trading mode: "paper" or "live"
trading_mode: paper

# Symbols to trade
symbols:
  - AAPL
  - MSFT
  - SPY

# Strategy settings
strategy:
  name: moving_average_crossover
  fast_period: 10
  slow_period: 30

# Risk limits
risk:
  max_position_size_pct: 0.05      # Max 5% of equity per position
  max_daily_loss_pct: 0.02         # Stop trading if daily loss exceeds 2%
  max_open_positions: 10

# Scheduling (times in US/Eastern)
schedule:
  data_ingestion_time: "09:00"     # Pre-market data fetch
  strategy_run_time: "09:35"       # Run strategies after open
  eod_reconciliation_time: "16:30" # End-of-day reconciliation

# Dashboard
dashboard:
  host: "0.0.0.0"
  port: 5000
```

> `config.yaml` is committed to git. Do not put secrets in it — use `.env` for all credentials.

---

## 6. Running in Paper Trading Mode

With the virtual environment active and `.env` configured:

```bash
python -m algotrader
```

Or to start individual components for testing:

```bash
# Run the scheduler (main entry point)
python -m algotrader.scheduler

# Run a one-off data ingestion
python -m algotrader.ingestion --symbols AAPL MSFT

# Run a backtest
python -m algotrader.backtest --strategy moving_average_crossover --start 2023-01-01 --end 2024-01-01

# Start only the dashboard
python -m algotrader.dashboard
```

Verify paper trading is working by checking:
1. Logs in `logs/algotrader.log` show successful data ingestion and strategy runs
2. The dashboard at `http://localhost:5000` shows positions and orders
3. The Alpaca paper trading dashboard at [app.alpaca.markets](https://app.alpaca.markets) reflects submitted orders

---

## 7. Running in Testing Mode

Testing Mode lets you validate strategy logic against a hypothetical portfolio and synthetic or stored price data — no API keys, no live data, no emails sent.

Set `trading_mode: testing` in `config.yaml` and add a `testing` block:

```yaml
trading_mode: testing

testing:
  starting_equity: 100000.00        # Hypothetical starting cash
  initial_positions:                # Optional pre-seeded positions
    - symbol: AAPL
      quantity: 10
      avg_entry_price: 175.00
  data_file: /path/to/test_data.csv # Optional; omit to use stored Data_Store data
```

The CSV format for `data_file` (if used):

```
symbol,date,open,high,low,close,volume
AAPL,2024-01-02,185.00,186.50,184.20,185.90,55000000
AAPL,2024-01-03,185.90,187.00,184.80,186.40,48000000
```

Start the platform normally — no broker credentials are required:

```bash
python -m algotrader
```

The dashboard will show a **TESTING MODE** banner and display the hypothetical portfolio state. A test run summary is written to the database on completion.

> Testing Mode will refuse to start if live trading credentials (`ALPACA_API_KEY` pointing to a live account) are present in the environment, as a safety guard against accidental misconfiguration.

---

## 8. Running as a Background Service

Configure the platform to start automatically on boot so it runs unattended on the Dell tower.

Create a `systemd` service unit file:

```bash
sudo nano /etc/systemd/system/algotrader.service
```

```ini
[Unit]
Description=AlgoTrader Algorithmic Trading Platform
After=network.target postgresql.service

[Service]
Type=simple
User=your_username
WorkingDirectory=/home/your_username/AlgoTrader
EnvironmentFile=/home/your_username/AlgoTrader/.env
ExecStart=/home/your_username/AlgoTrader/.venv/bin/python -m algotrader
Restart=on-failure
RestartSec=10
StandardOutput=journal
StandardError=journal

[Install]
WantedBy=multi-user.target
```

Enable and start the service:

```bash
sudo systemctl daemon-reload
sudo systemctl enable algotrader
sudo systemctl start algotrader

# Check status
sudo systemctl status algotrader

# View live logs
sudo journalctl -u algotrader -f
```

---

## 9. Dashboard Access

The Flask dashboard is served on port 5000 and is accessible from any device on your local network.

**From the tower itself**:
```
http://localhost:5000
```

**From another device on the LAN** (phone, laptop, etc.):
```
http://<tower-ip>:5000
```

To find the tower's local IP address:

```bash
ip addr show | grep "inet " | grep -v 127.0.0.1
```

The IP will typically look like `192.168.1.xxx` or `10.0.0.xxx`.

**Login**: Use the password set in `DASHBOARD_PASSWORD` in your `.env` file. The username is `admin` by default (configurable in `config.yaml`).

> The dashboard is intentionally not exposed to the internet. Do not configure port forwarding on your router for port 5000. If you need remote access, use a VPN to your home network instead.
