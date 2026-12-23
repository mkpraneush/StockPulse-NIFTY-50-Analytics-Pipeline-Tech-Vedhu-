# StockPulse — Real-Time NIFTY 50 Analytics, 15-Minute Pipeline & 7-Day Predictive Power Dashboard

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8.0-4479A1?logo=mysql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-Portable%20Demo-003B57?logo=sqlite&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-Web%20App-FF4B4B?logo=streamlit&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-4--Page%20Report-F2C811?logo=powerbi&logoColor=black)

**StockPulse** is an end-to-end financial data engineering and predictive analytics platform for India's **50 NIFTY index companies**. Developed for **Tech Vedhu**, it automates 15-minute market data ingestion, computes 5 technical indicators, stores structured data in a MySQL 8.0 Star Schema, evaluates 7-day forward predictive accuracy, and visualizes insights across a **4-page Streamlit Web App** and **Power BI Dashboard**.

---

## Key Features & Technical Architecture

* **15-Minute Automated Ingestion:** Fetches 15-minute OHLCV candles for 50 NIFTY stocks via Angel One SmartAPI.
* **5 Technical Indicators:** Calculates **SMA(20)**, **EMA(12)**, **RSI(14)**, **MACD(12, 26, 9)**, and **Bollinger Bands(20, 2σ)**.
* **Star Schema Storage (`stockpulse_db`):**
  * `dim_companies` — **50 rows** (NIFTY 50 metadata)
  * `dim_date_time` — **530+ rows** (calendar & 15-minute candle slots)
  * `fact_stock_candles` — **26,550+ rows** (OHLCV, indicators, signals, and 7-day forward returns)
  * `signal_performance` — **26 rows** (aggregated indicator backtest metrics)
  * `data_quality_log` — automated audit log for validation checks
* **7-Day Predictive Power (Backtesting):** Evaluates indicator signals against actual price outcomes **175 candles (7 trading days)** ahead (e.g., *RSI Oversold* achieved a **73.38% win rate**).
* **Error Handling & Data Quality:** Built-in API retry/rate-limit handling, database auto-reconnect, `retry_missing.py` gap recovery, and automated `data_quality_log` checks (100% PASS on price, null, and duplicate validation).
* **Zero-Config Portable Fallback:** If MySQL or Angel One credentials are not configured, the application automatically falls back to the bundled `database/stockpulse_demo.db` (SQLite) and built-in 15-minute simulator so reviewers can evaluate the dashboard immediately.

---

## Prerequisites & Free API Setup (For Live Mode)

> **Security Note:** Never commit your `.env` file or personal API keys to GitHub. Only `.env.example` should be tracked in the repository.

### Step A: Get a Free Angel One SmartAPI Key
1. Create a free trading account on the Angel One app or website.
2. Log in to [smartapi.angelone.in](https://smartapi.angelone.in/) (free developer portal) and create a new app to generate your **API Key** (`ANGEL_API_KEY`).
3. Enable **TOTP (Google Authenticator)** in SmartAPI and copy your **TOTP Secret** (`ANGEL_TOTP_SECRET`), along with your **Client ID** (`ANGEL_CLIENT_ID`) and **4-digit MPIN** (`ANGEL_MPIN`).

### Step B: Configure Credentials in `.env`
1. In the project root folder (`StockPulse/`), copy `.env.example` and rename it to `.env`.
2. Open `.env` and fill in your Angel One SmartAPI and MySQL credentials:

```ini
# Angel One SmartAPI Credentials
ANGEL_API_KEY=your_free_smartapi_key
ANGEL_CLIENT_ID=your_angel_client_id
ANGEL_MPIN=your_4_digit_mpin
ANGEL_TOTP_SECRET=your_totp_secret

# MySQL Database Credentials
DB_HOST=localhost
DB_PORT=3306
DB_NAME=stockpulse_db
DB_USER=root
DB_PASSWORD=your_mysql_password
