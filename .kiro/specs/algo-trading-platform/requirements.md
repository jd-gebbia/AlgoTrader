# Requirements Document

## Introduction

This document defines the requirements for a self-hosted, at-home algorithmic trading platform running on a Dell Precision Tower 3420. The platform targets longer-timeframe strategies (swing trading, moving average crossovers, and similar daily/weekly signal-driven approaches) and does not require low-latency execution. All components use free and open-source software. The system ingests publicly available market data, backtests and executes strategies, manages orders through a free broker API, tracks portfolio risk, and provides a web-based dashboard for monitoring and control.

---

## Glossary

- **Platform**: The complete algo-trading system running on the home server.
- **Data_Ingester**: The component responsible for fetching and storing market data from external sources.
- **Strategy_Engine**: The component that evaluates trading strategies against market data and generates trade signals.
- **Backtester**: The sub-component of the Strategy_Engine that simulates strategy performance against historical data.
- **Signal**: A discrete buy, sell, or hold recommendation produced by the Strategy_Engine.
- **Order_Manager**: The component that translates Signals into broker orders and tracks their lifecycle.
- **Broker_Adapter**: The integration layer between the Order_Manager and a specific broker API (e.g., Alpaca, Interactive Brokers).
- **Portfolio_Manager**: The component that tracks current holdings, cash balance, and overall portfolio state.
- **Risk_Manager**: The component that enforces position sizing, exposure limits, and drawdown controls.
- **Scheduler**: The component that triggers timed jobs such as data ingestion, strategy evaluation, and reporting.
- **Monitor**: The component that collects system health metrics, trade activity, and performance statistics.
- **Alerter**: The sub-component of the Monitor that sends notifications when defined thresholds are breached.
- **Dashboard**: The web-based user interface for viewing portfolio state, strategy status, logs, and system health.
- **Data_Store**: The persistent storage layer for market data, trade history, portfolio snapshots, and logs.
- **OHLCV**: Open, High, Low, Close, Volume — the standard candlestick data format.
- **Drawdown**: The peak-to-trough decline in portfolio value expressed as a percentage.
- **Paper Trading**: Simulated live trading using real market data but no real money.
- **Testing_Mode**: An isolated execution mode in which strategies are evaluated against synthetic or user-defined hypothetical positions and price data, with no real market data requests, no broker connections, and no external notifications sent. Used to validate strategy logic and system behaviour without any external dependencies.
- **Hypothetical_Portfolio**: A synthetic portfolio state used exclusively in Testing_Mode, consisting of user-defined starting equity, cash balance, and optionally pre-seeded positions, stored separately from live and paper trading state.
- **Reporter**: The component responsible for composing and sending scheduled email reports and immediate trade notification emails.
- **Trade_Notification**: An immediate email sent to all configured recipients when a trade fill is confirmed.
- **Daily_Report**: A scheduled end-of-day email summarising all trades executed that day, daily P&L, overall portfolio performance, and current drawdown.

---

## Requirements

### Requirement 1: Market Data Ingestion

**User Story:** As a trader, I want the platform to automatically fetch and store daily market data from free public sources, so that my strategies always have up-to-date price history without manual intervention.

#### Acceptance Criteria

1. THE Data_Ingester SHALL support fetching OHLCV data from Yahoo Finance via the `yfinance` open-source library.
2. THE Data_Ingester SHALL support fetching OHLCV data from Alpha Vantage using a free-tier API key.
3. WHEN a data fetch request is made for a configured symbol, THE Data_Ingester SHALL retrieve daily OHLCV bars for that symbol, fetching incrementally from the last stored date up to the current date, or the last 365 calendar days if no prior data exists for that symbol.
4. WHEN a data source returns an HTTP error or rate-limit response, THE Data_Ingester SHALL retry the request up to 3 times with exponential backoff (initial delay: 1 second, doubling each retry, capped at 30 seconds) before marking the fetch as failed.
5. IF a data fetch fails after all retries, THEN THE Data_Ingester SHALL log the failure with the symbol name, source, timestamp, and HTTP status code, and continue processing remaining symbols.
6. THE Data_Ingester SHALL deduplicate incoming records using a composite key of (symbol, date, source) so that re-running a fetch for an already-stored date does not create duplicate rows in the Data_Store.
7. WHEN a scheduled ingestion run completes, THE Data_Ingester SHALL record a summary including the number of symbols fetched, number of failures, and total records inserted.
8. THE Data_Ingester SHALL support a configurable list of ticker symbols to track, loaded from a configuration file.
9. WHEN the configured symbol list is empty, THE Data_Ingester SHALL log a warning and exit without making any external requests.
10. WHEN the configuration file is missing or malformed at startup, THE Data_Ingester SHALL log an error identifying the file path and the specific parse failure, and exit with a non-zero status code.
11. WHEN Testing_Mode is active, THE Data_Ingester SHALL not make any external data requests and SHALL instead serve OHLCV data exclusively from a user-supplied static data file or from data already present in the Data_Store.

---

### Requirement 2: Data Storage

**User Story:** As a trader, I want all market data, trade history, and portfolio snapshots stored reliably on my local server, so that I can query historical data and audit past decisions without relying on external services.

#### Acceptance Criteria

1. THE Data_Store SHALL persist OHLCV market data using a local relational database (SQLite or PostgreSQL).
2. THE Data_Store SHALL persist trade records including symbol, order type, quantity, price, timestamp, broker order ID, and status, where status is one of: pending, filled, partially_filled, cancelled, or rejected.
3. THE Data_Store SHALL persist daily portfolio snapshots including total equity, cash balance, and for each open position: symbol, quantity, average entry price, and unrealized P&L.
4. THE Data_Store SHALL persist strategy Signal records including strategy name, symbol, signal type (buy/sell/hold), signal timestamp, and the parameter values that produced the signal.
5. WHEN a write operation fails due to a disk or database error, THE Data_Store SHALL log the error including the operation type, table or entity name, input values, error message, and timestamp, and raise an exception to the calling component.
6. THE Data_Store SHALL support indexed queries on symbol and date range for OHLCV data, returning results within 2 seconds for datasets up to 10 years of daily bars across 100 symbols.
7. THE Data_Store SHALL store all timestamps in UTC.
8. WHEN an OHLCV record is written for a (symbol, date, timeframe) combination that already exists in the Data_Store, THE Data_Store SHALL upsert the record, updating the existing row rather than inserting a duplicate.

---

### Requirement 3: Strategy Engine — Signal Generation

**User Story:** As a trader, I want to define and run trading strategies that generate buy/sell signals from market data, so that the platform can act on systematic rules without manual chart analysis.

#### Acceptance Criteria

1. THE Strategy_Engine SHALL evaluate each configured strategy against the most recent OHLCV bars for each assigned symbol, loading at least as many bars as the strategy's required lookback period.
2. THE Strategy_Engine SHALL support a moving average crossover strategy that generates a buy Signal when the short-period SMA on the current bar is strictly greater than the long-period SMA on the current bar AND the short-period SMA on the prior bar was strictly less than or equal to the long-period SMA on the prior bar; and a sell Signal when the reverse transition occurs. Equal-value bars do not constitute a crossover.
3. WHEN the Strategy_Engine evaluates a strategy, THE Strategy_Engine SHALL produce exactly one Signal per symbol per evaluation run (buy, sell, or hold).
4. THE Strategy_Engine SHALL allow strategy parameters (e.g., short_window, long_window) to be configured per strategy instance in a configuration file without modifying source code. IF short_window is not less than long_window, or either value is less than 1, THEN THE Strategy_Engine SHALL log a descriptive configuration error and halt without evaluating any strategies.
5. WHEN insufficient historical data exists to compute a strategy's required indicators for a symbol, THE Strategy_Engine SHALL emit a hold Signal for that symbol and log a warning identifying the symbol and the number of bars available versus required.
6. THE Strategy_Engine SHALL be extensible so that new strategy types can be added by implementing a defined strategy interface without modifying any existing strategy source files.
7. WHEN the Strategy_Engine generates a Signal, THE Strategy_Engine SHALL write the Signal to the Data_Store before forwarding it to the Order_Manager. IF the Data_Store write fails, THE Strategy_Engine SHALL not forward the Signal to the Order_Manager and SHALL log the failure.
8. WHEN Testing_Mode is active, THE Strategy_Engine SHALL evaluate strategies against the hypothetical OHLCV data provided for the test run and SHALL produce Signals in exactly the same format as in live or paper trading mode, allowing strategy logic to be verified without any external data source.

---

### Requirement 4: Backtesting

**User Story:** As a trader, I want to backtest my strategies against historical data before running them live, so that I can evaluate performance and tune parameters with confidence.

#### Acceptance Criteria

1. THE Backtester SHALL simulate strategy execution over a user-specified historical date range using OHLCV data from the Data_Store.
2. THE Backtester SHALL model trade execution at the next available open price after a Signal is generated, to avoid look-ahead bias.
3. THE Backtester SHALL apply a configurable per-trade commission cost expressed as a percentage of trade value (valid range: 0.00–100.00%) when calculating backtest P&L.
4. THE Backtester SHALL calculate and report the following metrics for each completed backtest: total return (%), annualized return (%), maximum drawdown (%), Sharpe ratio (annualized using 252 trading days as the basis), number of trades, and win rate (% of trades where realized P&L > 0).
5. WHEN a backtest completes, THE Backtester SHALL write the results summary and per-trade log to the Data_Store.
6. IF the requested backtest date range contains fewer bars than the strategy's minimum required lookback period, THEN THE Backtester SHALL return an error that states both the number of available bars and the number required, rather than producing partial results.
7. THE Backtester SHALL support running the same strategy with multiple parameter sets in a single batch run, producing one result record per parameter set.
8. THE Backtester SHALL produce identical results when run twice on the same symbol, date range, and parameter set, provided the underlying OHLCV data in the Data_Store has not changed between runs.

---

### Requirement 5: Order Management

**User Story:** As a trader, I want the platform to automatically submit and track orders with my broker when a strategy generates a signal, so that I don't have to manually place trades.

#### Acceptance Criteria

1. WHEN the Order_Manager receives a buy or sell Signal, THE Order_Manager SHALL submit a corresponding market order to the configured Broker_Adapter.
2. IF paper trading mode is enabled, THEN THE Order_Manager SHALL simulate order execution locally without sending any requests to the Broker_Adapter.
3. WHEN paper trading mode is active, THE Order_Manager SHALL record simulated fills at the next available open price (the open price of the bar following the Signal bar) and update the Portfolio_Manager accordingly.
4. IF a buy Signal is received for a symbol that already has an open long position, THEN THE Order_Manager SHALL discard the Signal, log the duplicate with the symbol name and current position size, and take no further action.
5. WHEN an order is submitted to the broker, THE Order_Manager SHALL record the broker-assigned order ID, submission timestamp, and initial status in the Data_Store.
6. THE Order_Manager SHALL poll the Broker_Adapter for order status updates at a configurable interval (valid range: 10–300 seconds) until each open order reaches a terminal state (filled, cancelled, or rejected).
7. WHEN an order reaches a terminal state, THE Order_Manager SHALL update the order record in the Data_Store and notify the Portfolio_Manager.
8. IF the Broker_Adapter returns an error on order submission, THEN THE Order_Manager SHALL log the error including the symbol, order type, quantity, error code, error message, and timestamp; mark the order as failed in the Data_Store; and emit an alert via the Alerter.
9. IF the Order_Manager fails to receive a status update from the Broker_Adapter after a configurable number of consecutive polling attempts (default: 5), THEN THE Order_Manager SHALL log the polling failure with the order ID and elapsed time, and emit an alert via the Alerter.
10. WHEN Testing_Mode is active, THE Order_Manager SHALL simulate all order fills against the Hypothetical_Portfolio without contacting the Broker_Adapter, recording fills at the price specified in the test scenario or at the next available price in the hypothetical OHLCV data.

---

### Requirement 6: Broker Integration

**User Story:** As a trader, I want the platform to connect to a free broker API so that I can execute real trades without paying for data or API access.

#### Acceptance Criteria

1. THE Broker_Adapter SHALL integrate with the Alpaca Markets API using the free paper and live trading tiers.
2. THE Broker_Adapter SHALL authenticate using an API key and secret loaded from environment variables, not from source code or configuration files.
3. WHEN the Broker_Adapter submits an order, THE Broker_Adapter SHALL return a broker order ID and initial order status to the Order_Manager within 10 seconds.
4. WHEN the Order_Manager requests order status, THE Broker_Adapter SHALL return the current status and fill details to the Order_Manager.
5. IF the broker API returns an authentication error, THEN THE Broker_Adapter SHALL log the error and raise an exception that halts order submission until the service is restarted with valid credentials.
6. THE Broker_Adapter SHALL be implemented behind an interface so that an alternative broker (e.g., Interactive Brokers via `ib_insync`) can be substituted without modifying the Order_Manager.
7. WHEN the Alpaca API is unreachable, THE Broker_Adapter SHALL retry the request up to 3 times with exponential backoff (initial delay: 1 second, doubling each retry, capped at 8 seconds) before raising an exception.
8. IF the broker API returns a business-level order rejection (e.g., insufficient funds, position limit exceeded), THEN THE Broker_Adapter SHALL return the rejection reason to the Order_Manager without retrying, and the Order_Manager SHALL mark the order as rejected in the Data_Store.

---

### Requirement 7: Portfolio and Risk Management

**User Story:** As a trader, I want the platform to track my portfolio and enforce risk limits automatically, so that no single trade or drawdown can cause catastrophic losses.

#### Acceptance Criteria

1. THE Portfolio_Manager SHALL maintain a view of cash balance, open positions (symbol, quantity, average cost), and total equity that is updated within 500 milliseconds of any fill notification.
2. WHEN a trade is filled, THE Portfolio_Manager SHALL update the affected position and cash balance within 500 milliseconds of receiving the fill notification.
3. THE Risk_Manager SHALL calculate the maximum allowable position size for each trade as a configurable percentage of total portfolio equity (default: 5%; valid range: 0.1%–100%).
4. WHEN the Order_Manager requests approval for an order, THE Risk_Manager SHALL approve or reject the order based on the position size limit before the order is submitted to the Broker_Adapter, and SHALL return the rejection reason to the Order_Manager if rejected.
5. THE Risk_Manager SHALL track the current portfolio Drawdown, defined as (peak_equity − current_equity) / peak_equity × 100%, where peak_equity is the highest total equity recorded since the platform started or since the last drawdown halt was cleared.
6. WHEN the portfolio Drawdown exceeds the configured maximum drawdown threshold (default: 20%; valid range: 1%–100%), THE Risk_Manager SHALL halt all new order submissions and emit an alert via the Alerter.
7. WHILE the maximum drawdown halt is active, THE Order_Manager SHALL reject all new buy orders and log each rejection with the current drawdown value.
8. THE Risk_Manager SHALL enforce a configurable maximum number of open positions across the entire portfolio (default: 10; valid range: 1–1000).
9. IF approving a new buy order would cause the number of open positions to exceed the configured maximum, THEN THE Risk_Manager SHALL reject the order and log the rejection with the current position count and the configured limit.
10. THE Portfolio_Manager SHALL save a daily snapshot of portfolio state to the Data_Store at the configured market session end time.
11. WHEN the drawdown halt is active and the portfolio Drawdown falls below the configured maximum drawdown threshold, THE Risk_Manager SHALL clear the halt, log the recovery with the current drawdown value, and resume accepting new order submissions.
12. WHEN Testing_Mode is active, THE Portfolio_Manager SHALL operate exclusively against the Hypothetical_Portfolio state and SHALL not read from or write to the live or paper trading portfolio records in the Data_Store.

---

### Requirement 8: Scheduling and Automation

**User Story:** As a trader, I want all platform jobs to run automatically on a schedule, so that the system operates without daily manual intervention.

#### Acceptance Criteria

1. THE Scheduler SHALL trigger the Data_Ingester to fetch end-of-day market data each weekday after market close (default: 4:30 PM US Eastern Time).
2. THE Scheduler SHALL trigger the Strategy_Engine to evaluate all configured strategies each weekday after the data ingestion job completes successfully.
3. THE Scheduler SHALL trigger the Order_Manager to submit any pending orders each weekday after strategy evaluation completes.
4. THE Scheduler SHALL trigger a daily portfolio snapshot save each weekday at 4:00 PM US Eastern Time.
5. THE Scheduler SHALL trigger the Reporter to send the Daily_Report each weekday after the end-of-day portfolio snapshot completes (default: 5:00 PM US Eastern Time), on trading days only.
6. WHEN a scheduled job fails, THE Scheduler SHALL log the failure with job name, scheduled time, and error details, and emit an alert via the Alerter containing those same fields.
7. WHEN a scheduled job completes successfully, THE Scheduler SHALL log the job name, start time, end time, and duration.
8. THE Scheduler SHALL use a persistent job store so that missed jobs (e.g., due to server restart) are detected on next startup and logged with the job name, scheduled time, and reason (server was offline), rather than silently skipped.
9. THE Scheduler SHALL not trigger strategy evaluation or order submission on weekends or on dates listed in the NYSE market holiday calendar.
10. IF any job in the daily pipeline (ingestion → strategy evaluation → order submission) does not complete within 4 hours of its scheduled start time, THE Scheduler SHALL treat the job as failed and execute the failure path defined in criterion 6.

---

### Requirement 9: Monitoring and Alerting

**User Story:** As a trader, I want to receive alerts when something goes wrong or when important trading events occur, so that I can respond quickly without watching the dashboard continuously.

#### Acceptance Criteria

1. THE Monitor SHALL collect and expose the following metrics: last successful data ingestion timestamp, number of open orders, current portfolio equity, current drawdown percentage, and scheduler job status.
2. IF a configured alert condition is triggered, THEN THE Alerter SHALL send a notification via email to the configured recipient address.
3. IF a configured alert condition is triggered AND a Slack webhook URL is configured, THEN THE Alerter SHALL also send a notification to the configured Slack channel.
4. IF any of the following conditions occur, THEN THE Alerter SHALL send an alert: a data ingestion job fails, an order submission fails, the drawdown threshold (default: 20%; valid range: 1%–100%) is breached, a scheduled job fails, or the system has not completed a successful ingestion run within 26 hours on a trading day (defined as a weekday not listed in the NYSE market holiday calendar).
5. WHEN an alert is triggered, THE Alerter SHALL include the alert type, timestamp, affected component, and a human-readable description of the condition in the notification.
6. THE Alerter SHALL deduplicate repeated alerts where both the alert type and the affected component are identical, suppressing re-notification within a configurable suppression window (default: 1 hour; valid range: 1–1440 minutes).
7. THE Monitor SHALL retain system event logs for a configurable retention period (default: 90 days) before purging old entries.
8. IF the Alerter fails to deliver an email notification, THEN THE Alerter SHALL log the delivery failure including the recipient address, alert type, and error message, and SHALL not retry the failed delivery within the current suppression window.

---

### Requirement 10: Web Dashboard

**User Story:** As a trader, I want a web-based dashboard accessible on my local network, so that I can monitor portfolio performance, strategy status, and system health from any device at home.

#### Acceptance Criteria

1. THE Dashboard SHALL be accessible via a web browser on the local network without requiring an internet connection.
2. THE Dashboard SHALL display current portfolio equity, cash balance, open positions, and current trading day P&L on a summary page.
3. THE Dashboard SHALL display a list of up to 50 recent trades (or all trades within the last 30 calendar days, whichever is fewer) with symbol, direction, quantity, fill price, and timestamp.
4. THE Dashboard SHALL display the current status of each configured strategy, including the last signal generated per symbol and the last evaluation timestamp.
5. THE Dashboard SHALL display a portfolio equity curve chart covering at least the last 90 days of daily snapshots.
6. THE Dashboard SHALL display the current status of each scheduled job, including last run time, last run result (success/failure), and next scheduled run time.
7. THE Dashboard SHALL display active system alerts and a log of resolved alerts from the last 7 calendar days, up to a maximum of 100 entries.
8. WHEN a user navigates to the Dashboard, THE Dashboard SHALL load the summary page within 3 seconds on the local network.
9. THE Dashboard SHALL refresh displayed data automatically at a configurable interval between 10 and 3600 seconds (default: 60 seconds) without requiring a full page reload.
10. THE Dashboard SHALL require a username and password for access. WHEN invalid credentials are submitted, THE Dashboard SHALL display a generic authentication failure message without disclosing which field was incorrect.
11. WHEN Testing_Mode is active, THE Dashboard SHALL display a clearly visible "TESTING MODE" banner on all pages and SHALL show the Hypothetical_Portfolio state rather than live or paper trading portfolio state.

---

### Requirement 11: Configuration Management

**User Story:** As a trader, I want all platform settings managed through configuration files, so that I can adjust symbols, strategy parameters, and risk limits without modifying source code.

#### Acceptance Criteria

1. THE Platform SHALL load all configuration from a single YAML or TOML configuration file at startup.
2. THE Platform SHALL validate the configuration file at startup and log a descriptive error for each invalid or missing required field, including the field name and the reason for rejection, before exiting with a non-zero status code.
3. THE Platform SHALL load sensitive credentials (broker API keys, email passwords) exclusively from environment variables, not from the configuration file.
4. IF a required environment variable for a sensitive credential is not set at startup, THEN THE Platform SHALL log an error identifying the missing variable name and exit with a non-zero status code.
5. WHEN the configuration file is missing at startup, THE Platform SHALL log an error identifying the expected file path and exit with a non-zero status code.
6. THE Platform SHALL support a dry-run mode, activated via a command-line flag, in which configuration is validated and all components are initialized but no orders are submitted, no broker connections are established, no market data requests are made, and no external notifications are sent.
7. THE Platform SHALL support Testing_Mode, activated by setting `trading_mode: testing` in the configuration file, which enables strategy evaluation against hypothetical data with no external dependencies. WHEN Testing_Mode is active, THE Platform SHALL log a prominent warning at startup identifying the active mode and the hypothetical starting equity in use.

---

### Requirement 12: Logging

**User Story:** As a trader, I want structured, searchable logs from all platform components, so that I can diagnose issues and audit system behavior after the fact.

#### Acceptance Criteria

1. THE Platform SHALL write structured logs in JSON format to both a log file and standard output.
2. THE Platform SHALL include the following fields in every log entry: timestamp in ISO 8601 format with UTC offset (e.g., 2024-01-15T16:30:00+00:00), log level, component name, and message.
3. THE Platform SHALL support configurable log levels (DEBUG, INFO, WARNING, ERROR) set per component in the configuration file, where setting a level causes all entries at that level and above in the severity hierarchy (DEBUG < INFO < WARNING < ERROR) to be emitted.
4. THE Platform SHALL rotate log files when they reach a configurable maximum size (default: 50 MB) and retain a configurable number of rotated files (default: 10).
5. WHEN an unhandled exception occurs in any component, THE Platform SHALL log the complete exception chain including all caused-by exceptions and their stack frames at ERROR level before the process exits or the job is marked as failed.
6. IF a log file write fails, THE Platform SHALL emit the log entry to standard output with an additional field indicating the log file write failure, and SHALL continue operating without interruption.

---

### Requirement 13: End-of-Day Email Report

**User Story:** As a trader, I want to receive a daily email summary after market close, so that I can review the day's trading activity, P&L, and portfolio health without logging into the dashboard.

#### Acceptance Criteria

1. THE Reporter SHALL send a Daily_Report email each trading day after the end-of-day portfolio snapshot completes, triggered by the Scheduler.
2. THE Daily_Report SHALL include the following sections: trades executed today (symbol, direction, quantity, fill price rounded to 2 decimal places, realized P&L per trade rounded to 2 decimal places), daily P&L (total realized P&L for the day rounded to 2 decimal places and daily return as a percentage of opening equity rounded to 2 decimal places), overall portfolio performance (total equity, cash balance, open positions with unrealized P&L, and cumulative return since inception — all currency values rounded to 2 decimal places and all percentages rounded to 2 decimal places), and current drawdown (current drawdown percentage rounded to 2 decimal places and the peak equity value rounded to 2 decimal places used in the calculation).
3. THE Reporter SHALL send the Daily_Report to a configurable list of between 1 and 10 recipient email addresses defined in the configuration file.
4. IF no trades were executed on a given trading day, THE Daily_Report SHALL still be sent and SHALL include a "No trades executed today" notice in the trades section, along with all portfolio performance and drawdown sections.
5. THE Reporter SHALL send the Daily_Report using the same SMTP credentials configured for the Alerter (loaded from environment variables).
6. WHEN the Daily_Report is sent successfully, THE Reporter SHALL log the recipient list, send timestamp, and number of trades included in the report.
7. IF the Daily_Report email fails to send, THE Reporter SHALL retry delivery up to 3 times with exponential backoff (initial delay: 1 second, doubling each retry) before logging the final failure including the recipient list, error message, and timestamp, and emitting an alert via the Alerter.
8. THE Daily_Report email SHALL have a subject line in the format: "AlgoTrader Daily Report — {date} — P&L: {daily_pnl_formatted}", where {daily_pnl_formatted} is sign-prefixed, dollar-denominated, 2 decimal places, with comma thousands separators (e.g. "+$1,234.56" or "-$234.00").
9. THE Reporter SHALL send the Daily_Report within 5 minutes of the end-of-day portfolio snapshot completing. IF the report has not been sent within 5 minutes of the snapshot completion, THE Reporter SHALL log a timing violation and emit an alert via the Alerter.

---

### Requirement 14: Immediate Trade Execution Notifications

**User Story:** As a trader, I want to receive an email immediately when a trade is filled, so that I am aware of every position change as it happens without needing to monitor the dashboard.

#### Acceptance Criteria

1. WHEN an order receives a fill event (whether a full fill or a partial fill), THE Reporter SHALL send a Trade_Notification email to all configured recipients within 60 seconds of the fill event being received by the Order_Manager.
2. THE Trade_Notification SHALL include: symbol, trade direction (buy/sell), quantity filled in this fill event, fill price, total trade value for this fill event, realized P&L (included only for fill events that reduce or eliminate an existing position; omitted with a note if P&L is not yet available at send time), updated position size after the fill, updated portfolio equity after the fill, and the timestamp of the fill event.
3. THE Reporter SHALL send Trade_Notifications to a configurable list of between 1 and 10 recipient email addresses, which may be the same as or different from the Daily_Report recipient list, defined in the configuration file.
4. IF paper trading mode is active, THE Reporter SHALL send Trade_Notifications for simulated fills using the same format as live fills, with the literal string "PAPER TRADE" appearing in both the subject line prefix and the first line of the email body.
5. THE Trade_Notification email subject line SHALL follow the format: "AlgoTrader Trade: {direction} {quantity} {symbol} @ {fill_price}" (with "PAPER TRADE — " prepended when paper trading mode is active).
6. IF a Trade_Notification email fails to send, THE Reporter SHALL log the failure including the recipient list, order ID, error message, and timestamp, and SHALL retry delivery once after a 30-second delay before logging a final failure and emitting an alert via the Alerter.
7. THE Reporter SHALL not send a Trade_Notification for orders that reach a cancelled or rejected terminal state; those events are handled by the Alerter under Requirement 9.
8. WHEN a Trade_Notification is sent successfully, THE Reporter SHALL log the recipient list, order ID, fill price, and send timestamp.

---

### Requirement 15: Testing Mode

**User Story:** As a trader, I want to run the platform in a testing mode using hypothetical positions and synthetic price data, so that I can validate strategy logic and system behaviour end-to-end without connecting to any external services or risking real or paper capital.

#### Acceptance Criteria

1. THE Platform SHALL support a Testing_Mode activated by setting `trading_mode: testing` in the configuration file, in which all components operate against a Hypothetical_Portfolio and synthetic OHLCV data with no external connections of any kind.
2. WHEN Testing_Mode is active, THE Platform SHALL not establish any broker connections, make any market data API requests, send any emails, or send any Slack notifications.
3. THE Platform SHALL accept a configurable hypothetical starting equity value (default: $100,000.00; valid range: $1.00–$100,000,000.00) defined in the configuration file under `testing.starting_equity`, used to initialise the Hypothetical_Portfolio at the start of each test run.
4. THE Platform SHALL accept a configurable set of hypothetical pre-seeded positions defined in the configuration file under `testing.initial_positions`, each specifying symbol, quantity, and average entry price, which are loaded into the Hypothetical_Portfolio at the start of each test run.
5. THE Platform SHALL accept synthetic OHLCV data for Testing_Mode from a user-supplied CSV file whose path is specified in the configuration file under `testing.data_file`. The CSV SHALL contain columns: symbol, date, open, high, low, close, volume.
6. IF `testing.data_file` is not specified, THE Platform SHALL use any OHLCV data already present in the Data_Store for the configured symbols as the data source for Testing_Mode.
7. WHEN Testing_Mode is active, THE Strategy_Engine SHALL evaluate all configured strategies against the synthetic or stored OHLCV data and produce Signals in the same format as live and paper trading modes.
8. WHEN Testing_Mode is active, THE Order_Manager SHALL simulate fills against the Hypothetical_Portfolio at the next available open price in the synthetic data, applying the configured commission rate.
9. WHEN Testing_Mode is active, THE Risk_Manager SHALL apply all configured risk limits (position sizing, max positions, drawdown halt) to the Hypothetical_Portfolio in the same way as live and paper trading modes.
10. WHEN a Testing_Mode run completes, THE Platform SHALL write a test run summary to the Data_Store including: run timestamp, starting equity, ending equity, total return (%), number of signals generated, number of simulated fills, and the final Hypothetical_Portfolio state.
11. WHEN Testing_Mode is active, THE Dashboard SHALL display a persistent "TESTING MODE" banner on all pages and SHALL display the Hypothetical_Portfolio state and test run summary rather than live or paper trading data.
12. THE Platform SHALL prevent Testing_Mode from being activated if `trading_mode: live` credentials are present in the environment, logging an error and exiting with a non-zero status code, to prevent accidental misconfiguration.
