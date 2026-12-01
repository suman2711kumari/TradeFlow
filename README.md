# TradeFlow

TradeFlow is a paper-trading platform built on the MERN stack. A Python analytics service handles portfolio risk, strategy backtesting and machine-learning evaluation, and a read-only AI assistant explains the results in plain language.

The platform runs on simulated money and externally sourced market prices. It is an educational project. It is not a brokerage and it does not provide investment advice.

## Features

**Paper trading.** Users register, log in, maintain a watchlist and receive virtual funds to place buy and sell orders. Holdings, order history and simulated profit and loss are tracked per user. Orders are priced on the server, and a price submitted by the browser is never used.

**Portfolio risk.** A FastAPI service built on pandas and NumPy calculates historical volatility, beta against the NIFTY 50 and maximum drawdown for the stocks a user currently holds.

**Backtesting.** A single, easy-to-follow rule (20-day simple moving average against the 50-day) is replayed on historical prices and compared with a buy-and-hold baseline. A flat 0.1% cost per side approximates trading friction. Real taxes and brokerage charges are not modelled.

**Model evaluation.** Logistic Regression and Random Forest classifiers are evaluated with expanding-window walk-forward validation and measured against naive baselines. An optional TensorFlow 1D CNN is evaluated separately on a chronological train/validation/test split.

**AI assistant.** A Gemini-powered assistant explains analysis results through server-side, read-only tools. It has no ability to place trades.

The dashboard's Insights page presents the analytics in four sections: portfolio risk, stock outlook, backtesting and model evidence.

## Architecture

```
React dashboard + landing page
           |
           v
    Node.js + Express ---> MongoDB (users, cash, holdings, orders)
           |
           +---> Yahoo Finance price/history data (may be delayed)
           |
           +---> Python FastAPI ---> pandas, NumPy, scikit-learn, optional TensorFlow
           |
           +---> Gemini API (read-only assistant)
```

The Express server owns authentication, order execution and all calls to external services. Heavy numerical work is delegated to the FastAPI service, which keeps the Node layer small and lets the analytics run on the Python data stack.

## Tech Stack

| Layer | Technology |
| --- | --- |
| Frontend | React (dashboard and landing page) |
| Backend | Node.js, Express |
| Database | MongoDB |
| Analytics | Python, FastAPI, pandas, NumPy, scikit-learn, TensorFlow (optional) |
| Market data | Yahoo Finance |
| Assistant | Gemini API |

## Getting Started

### Prerequisites

- Node.js
- MongoDB
- Python 3.10 to 3.13

### Configuration

Copy `backend/.env.example` to `backend/.env` and set `MONGO_URL` and `JWT_SECRET`. Add `GEMINI_API_KEY` only if you want to use the assistant.

### Running the services

Run each service in its own terminal from the project root. The commands below are for Windows PowerShell.

```powershell
# Backend
cd backend
npm install
npm start
```

```powershell
# Analytics service
cd ml-service
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
uvicorn app.main:app --port 8000
```

```powershell
# Dashboard
cd dashboard
npm install
npm start
```

```powershell
# Landing page
cd frontend
npm install
$env:PORT=3001; npm start
```

On macOS or Linux, activate the virtual environment with `source .venv/bin/activate` and start the landing page with `PORT=3001 npm start`.

Open `http://localhost:3001` for the landing page. The dashboard is served at `http://localhost:3000` after login.

In development, the login OTP is printed in the backend terminal. SMS delivery is not implemented.

### Optional: CNN experiment

Inside the Python environment, run `pip install -r requirements-cnn.txt` and restart the FastAPI service.

## Design Notes

### Order handling

The server fetches the market price at the time of the order. A conditional MongoDB update on the cash balance rejects a BUY when available cash is insufficient.

When MongoDB runs as a replica set, multi-document transactions are available. On a standalone local instance, the service falls back to best-effort compensating steps, which give weaker consistency guarantees than true transactions.

### Risk analytics

Risk metrics are computed by replaying today's holdings over past prices. They describe the current portfolio as if it had been held historically. They do not reconstruct how the user's account actually evolved.

### Stock outlook and model evaluation

On the Stock Outlook page, the user chooses Logistic Regression or Random Forest. The page then shows that model's next-session probability of an UP move, its accuracy across five walk-forward folds and the best naive baseline for comparison. Probabilities are uncalibrated, and a clear warning is shown when a model's score is weak. No price forecast is produced. The price chart always shows past prices.

The CNN is kept as a historical comparison on its own chronological split. It is not offered as a live prediction option.

## Limitations

- Orders are filled instantly at the fetched price. There is no exchange connectivity, order matching, partial fills, market-hours check or real brokerage fee.
- Yahoo Finance data comes from an external source and may be delayed.
- Without a MongoDB replica set, consistency across multiple documents in an order is not guaranteed.
- The ML signal simulation is simplified. Its results are not evidence of a deployable trading strategy, and no model is claimed to outperform another in general.
- Nothing in the application guarantees profit, forecasts prices or constitutes personalised investment advice.

## Project Structure

| Path | Purpose |
| --- | --- |
| `dashboard/src/components/ResearchLab.js` | Insights page with its four analysis sections |
| `dashboard/src/components/research/` | Portfolio, stock outlook, backtesting and model evidence views |
| `backend/services/orderService.js` | Server-priced orders and the conditional cash check |
| `backend/services/marketData.js` | Yahoo Finance fetching and caching |
| `backend/services/portfolioService.js` | Links user holdings to the Python risk calculation |
| `backend/services/agent.js` | Gemini assistant, restricted to read-only operations |
| `ml-service/app/portfolio.py` | Volatility, beta and drawdown calculations |
| `ml-service/app/backtest.py` | Moving-average backtest |
| `ml-service/app/analysis.py` | Classical ML models, evaluation and simplified signal test |
| `ml-service/app/cnn.py` | Optional 1D CNN comparison |