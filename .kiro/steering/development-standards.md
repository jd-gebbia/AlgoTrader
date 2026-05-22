# Development Standards

## 1. Code Style

**Formatter and linter**: Use `black` for formatting and `ruff` for linting. Both should be run before every commit.

**PEP 8**: All code must conform to PEP 8. `black` enforces this automatically. Line length is 88 characters (black default).

**Type hints**: All public functions and methods must have full type annotations on parameters and return values. Use `from __future__ import annotations` at the top of each file for forward-reference support.

```python
# Good
def calculate_position_size(equity: float, risk_pct: float, stop_distance: float) -> int:
    ...

# Bad
def calculate_position_size(equity, risk_pct, stop_distance):
    ...
```

**Docstrings**: Every module, class, and public function must have a docstring. Use Google-style docstrings.

```python
def calculate_position_size(equity: float, risk_pct: float, stop_distance: float) -> int:
    """Calculate the number of shares to buy based on fixed fractional risk.

    Args:
        equity: Total portfolio equity in dollars.
        risk_pct: Fraction of equity to risk on this trade (e.g., 0.01 for 1%).
        stop_distance: Distance in dollars from entry to stop-loss price.

    Returns:
        Number of whole shares to purchase.

    Raises:
        ValueError: If stop_distance is zero or negative.
    """
    ...
```

**Imports**: Standard library first, then third-party, then local — separated by blank lines. Use absolute imports within the `algotrader` package.

**No magic numbers**: All numeric constants must be named. Define them at the module level or in `config/`.

---

## 2. Testing Standards

**Framework**: `pytest` for all tests. Test files live in a top-level `tests/` directory mirroring the `algotrader/` package structure.

```
tests/
├── ingestion/
├── storage/
├── strategy/
├── backtest/
├── orders/
├── broker/
├── portfolio/
├── scheduler/
└── monitor/
```

**Property-based testing**: Use `hypothesis` for any function involving math, data transformation, or invariants that must hold across a range of inputs. Priority targets:

- `backtest/`: Backtester determinism — the same input data must always produce the same output metrics
- `portfolio/`: Risk manager math — position sizing, drawdown calculations, loss limit checks
- `orders/`: Order validation — any valid signal must produce a valid or explicitly rejected order, never an exception
- `storage/`: Round-trip serialization of bar data
- `strategy/`: Testing Mode signal generation — given the same synthetic OHLCV data and parameters, the Strategy_Engine must produce identical signals regardless of active trading mode

```python
from hypothesis import given, settings
from hypothesis import strategies as st

@given(
    equity=st.floats(min_value=1000.0, max_value=1_000_000.0),
    risk_pct=st.floats(min_value=0.001, max_value=0.05),
    stop_distance=st.floats(min_value=0.01, max_value=100.0),
)
def test_position_size_is_non_negative(equity, risk_pct, stop_distance):
    result = calculate_position_size(equity, risk_pct, stop_distance)
    assert result >= 0
```

**Coverage**: Aim for a minimum of **80% line coverage** across the codebase. Use `pytest-cov` to measure. Critical modules (`orders/`, `portfolio/`, `broker/`) should target 90%+.

**Test isolation**: Unit tests must not make real network calls or touch a real database. Use `pytest-mock` or `unittest.mock` to mock `alpaca-trade-api`, `yfinance`, `alpha_vantage`, and `psycopg2` connections.

**Integration tests**: Tag with `@pytest.mark.integration`. These may use a real local PostgreSQL test database. Run separately from unit tests in CI or manually.

**Naming**: Test functions must be descriptive. Prefer `test_<what>_<condition>_<expected>` format.

```python
# Good
def test_risk_manager_rejects_order_when_daily_loss_limit_exceeded():
    ...

# Bad
def test_risk_1():
    ...
```

---

## 3. Configuration Standards

**Config files**: All non-secret configuration lives in `config.yaml` (or `config.toml`). This file is committed to git. A `config.example.yaml` with placeholder values is the committed reference.

**Secrets**: All credentials and API keys are environment variables only. Never put a secret in a config file or source file.

| Variable | Purpose |
|---|---|
| `ALPACA_API_KEY` | Alpaca Markets API key |
| `ALPACA_SECRET_KEY` | Alpaca Markets secret key |
| `ALPHA_VANTAGE_API_KEY` | Alpha Vantage API key |
| `DATABASE_URL` | PostgreSQL connection string |
| `FLASK_SECRET_KEY` | Flask session signing key |
| `DASHBOARD_PASSWORD` | Dashboard login password |
| `SMTP_USER` | Email alert sender address |
| `SMTP_PASSWORD` | Email alert SMTP password |
| `SLACK_WEBHOOK_URL` | Slack alert webhook URL (optional) |

The `reporter.daily_report_recipients` and `reporter.trade_notification_recipients` fields (lists of email addresses) live in `config.yaml` — they are not secrets and do not belong in env vars.

The `testing` block (`starting_equity`, `initial_positions`, `data_file`) also lives in `config.yaml`. Testing Mode is activated by `trading_mode: testing` — no env var changes are needed to switch into it.

**`.env` file**: In development, `python-dotenv` loads a `.env` file from the project root. This file is never committed to git. Copy `.env.example` to `.env` and fill in real values.

**Config loading**: The `config/` module is the single point of truth for configuration. All other modules import from `config/` — they never read env vars or files directly.

**Validation**: Config is validated at startup using a schema (e.g., `pydantic` or manual checks). The application must fail fast with a clear error message if required config is missing or invalid.

---

## 4. Logging Standards

**Library**: Use `structlog` throughout. Never use `print()` for operational output.

**Logger factory**: Always obtain a logger via the project's factory function, passing the component name:

```python
from algotrader.logging_setup import get_logger

log = get_logger(__name__)
```

**Log levels**:

| Level | When to use |
|---|---|
| `DEBUG` | Detailed internal state, loop iterations, raw API responses |
| `INFO` | Normal operational events: job started, order submitted, data ingested |
| `WARNING` | Recoverable issues: rate limit hit, retrying, stale data |
| `ERROR` | Failures that affect a single operation but not the whole system |
| `CRITICAL` | Failures that require immediate attention or cause shutdown |

**Structured fields**: Always include relevant context as keyword arguments, not string interpolation:

```python
# Good
log.info("order_submitted", symbol="AAPL", qty=10, side="buy", order_id="abc123")

# Bad
log.info(f"Submitted order for AAPL: 10 shares buy, id=abc123")
```

**Never log credentials**: Do not log API keys, passwords, tokens, or any value loaded from a secret env var. Log the key name if needed, never the value.

**Log files**: Logs are written to `logs/algotrader.log` with `RotatingFileHandler` (max 10 MB per file, keep 5 backups). Log directory is created automatically at startup.

---

## 5. Error Handling

**External calls**: All calls to external services (Alpaca API, yfinance, Alpha Vantage, SMTP) must be wrapped in try/except with retry logic. Use `tenacity` or a simple manual retry loop with exponential backoff.

```python
import time

def fetch_with_retry(fetch_fn, max_attempts: int = 3, backoff: float = 2.0):
    for attempt in range(1, max_attempts + 1):
        try:
            return fetch_fn()
        except Exception as exc:
            log.warning("fetch_failed", attempt=attempt, error=str(exc))
            if attempt == max_attempts:
                raise
            time.sleep(backoff ** attempt)
```

**Unhandled exceptions**: Any exception that propagates to a top-level job or request handler must be logged at `ERROR` or `CRITICAL` level before re-raising or returning an error response. Never silently swallow exceptions.

**Broker errors**: Distinguish between transient errors (network timeout, rate limit) and permanent errors (invalid order, insufficient funds). Transient errors are retried; permanent errors are logged and the order is marked as rejected.

**Scheduler jobs**: Wrap each scheduled job body in a try/except. A failing job must log the error and trigger an alert, but must not crash the scheduler process.

**Type safety**: Do not use bare `except:` or `except Exception:` without re-raising or explicit justification in a comment. Catch the most specific exception type possible.

---

## 6. Database Standards

**ORM**: Use SQLAlchemy ORM for all database interactions. Raw SQL is only acceptable for complex analytical queries that cannot be expressed cleanly in ORM syntax, and must be documented.

**Migrations**: All schema changes are managed by `Alembic`. Never modify the database schema manually. Every schema change requires a new Alembic migration script committed to the repo.

```
alembic/
├── env.py
├── script.py.mako
└── versions/
    ├── 0001_initial_schema.py
    └── 0002_add_backtest_results.py
```

**Timestamps**: All timestamps stored in the database must be in **UTC**. Use `datetime.timezone.utc` when creating datetime objects. Never store naive datetimes.

```python
from datetime import datetime, timezone

timestamp = datetime.now(tz=timezone.utc)
```

**Transactions**: Any operation that writes to multiple tables must be wrapped in a single SQLAlchemy transaction. Use the session as a context manager:

```python
with session.begin():
    session.add(order)
    session.add(position_update)
    # Both committed together, or both rolled back on error
```

**Connection management**: Use a single `sessionmaker` factory configured at startup. Never create ad-hoc engine or session objects in business logic modules.

**Indexes**: Add database indexes for all columns used in WHERE clauses or JOIN conditions. At minimum: `bars.symbol`, `bars.timestamp`, `orders.status`, `orders.created_at`.

---

## 7. Git Standards

**`.gitignore` must include**:
```
.env
*.db
*.sqlite3
*.sqlite
__pycache__/
*.pyc
*.pyo
.pytest_cache/
.coverage
htmlcov/
logs/
*.egg-info/
dist/
build/
.venv/
venv/
```

**Commit messages**: Use the imperative mood, present tense. Keep the subject line under 72 characters. Reference issue numbers where applicable.

```
# Good
Add position sizing to Risk_Manager
Fix APScheduler job store connection leak
Add Alembic migration for backtest_results table

# Bad
fixed stuff
WIP
changes
```

**Branching**: Use feature branches for all non-trivial changes. Branch names should be descriptive: `feature/add-rsi-strategy`, `fix/scheduler-holiday-bug`, `chore/update-dependencies`.

**Never commit directly to `main`** for anything beyond initial scaffolding. Use pull requests or merge requests for review.

**No large binary files**: Do not commit data files, database dumps, or log files to git.

---

## 8. Dependency Management

**Pinning**: All dependencies in `requirements.txt` must be pinned to exact versions using `==`. This ensures reproducible installs.

```
# Good
pandas==2.2.1
numpy==1.26.4
SQLAlchemy==2.0.29

# Bad
pandas>=2.0
numpy
SQLAlchemy~=2.0
```

**Separate files**:
- `requirements.txt` — production runtime dependencies only
- `requirements-dev.txt` — test and development tools (`pytest`, `hypothesis`, `pytest-cov`, `pytest-mock`, `black`, `ruff`, `mypy`)

`requirements-dev.txt` should reference the production file:
```
-r requirements.txt
pytest==8.1.1
hypothesis==6.100.1
...
```

**Updating dependencies**: Update dependencies deliberately, not automatically. Test the full suite after any dependency update. Document the reason for updates in the commit message.

**Virtual environment**: Always develop inside a virtual environment. The `.venv/` directory is gitignored. Document the exact Python version used in `README.md` and a `.python-version` file if using `pyenv`.