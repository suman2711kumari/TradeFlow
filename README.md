# TradeFlow

**A paper-trading platform with a built-in analytics lab.** Practise buying and selling Indian stocks with virtual money, then use portfolio-risk reports, strategy backtests, three machine-learning models and an AI assistant to understand what is happening in your portfolio.

Built with React, Node.js, Express, MongoDB and a Python FastAPI analytics service.

> TradeFlow runs entirely on simulated money and never places real orders. It is an educational project and does not provide investment advice.

## Highlights

- **Server-priced paper trading** with atomic cash checks, holdings, orders and simulated profit and loss.
- **Portfolio risk engine**: volatility, beta against the NIFTY 50, maximum drawdown, Value at Risk, expected shortfall, correlations, risk contribution and stress tests.
- **Three prediction models** for next-session direction: Logistic Regression, Random Forest and a 1D Convolutional Neural Network.
- **Walk-forward validation** with naive baselines, so every model score comes with context.
- **Moving-average backtester** with transaction costs and a buy-and-hold benchmark.
- **Read-only AI assistant** powered by Gemini, replying in English or Hindi and showing which checks it ran.

## Features

### Paper trading
Users register, log in with a one-time password step and receive virtual funds. They can maintain a watchlist of 20 NSE-listed stocks with live prices, place buy and sell orders, and review holdings, positions, order history and funds. Every order is priced on the server from a live market quote, so a price sent from the browser is never used.

### Portfolio risk
The Python service replays today's holdings, weighted by current market value, over about a year of daily prices and reports:

- Annualised portfolio volatility from the covariance matrix and maximum drawdown
- Beta of each stock and of the portfolio against the NIFTY 50
- One-day 95% Value at Risk and expected shortfall
- Correlation matrix, most-correlated pairs and diversification ratio
- Each stock's contribution to total portfolio risk
- Concentration measures: largest holding, concentration index and effective number of stocks
- Stress tests: an equal fall across all holdings, a beta-adjusted market fall, and a replay of the portfolio's worst historical day and worst five days

### Stock outlook with three models
Choose a stock and one of three models to see its next-session UP score, its accuracy on unseen data and a simple baseline for comparison, next to a 120-session price chart and trend context. Scores near 50% are labelled "too close to call".

| Model | Input | Evaluation |
|---|---|---|
| Logistic Regression | 7 engineered features (1-day return, 5- and 10-day momentum, gap to 10- and 20-day averages, 10-day volatility, RSI-14) | 5-fold expanding-window walk-forward |
| Random Forest (300 trees) | Same 7 features | 5-fold expanding-window walk-forward |
| 1D CNN | Rolling 30-session windows of 6 features | Chronological 60/20/20 train / validation / test split |

### Backtesting
A long-only 20-day against 50-day simple moving-average crossover is replayed on up to five years of prices. Signals use the previous day's close, trading costs are applied on every entry and exit (0.1% per side by default, adjustable), and results are compared with buy-and-hold. Output includes total return, CAGR, volatility, Sharpe ratio, maximum drawdown, trade count, win rate, total costs, recent trades and an equity curve.

### Model evidence
For any stock the dashboard shows how the models were tested:

- Fold-by-fold accuracy with training and test date ranges
- Pooled accuracy, precision, recall, F1 and confusion matrices
- Naive baselines: majority class and always-predict-up
- A CNN comparison on its own chronological split, with the network architecture, parameter count, training curve and share of UP predictions

### AI assistant
A tool-calling assistant built on the Gemini API explains portfolio and stock analysis in plain language. It can call six read-only tools, always scoped to the signed-in user:

`get_portfolio_summary` · `get_portfolio_risk` · `run_stress_test` · `get_stock_analysis` · `run_backtest` · `get_market_quotes`

Every figure it quotes comes from a tool result, the chat shows the tool trace, and it has no ability to place, change or cancel orders.

## Architecture

```
React dashboard + landing page
           |
           v
    Node.js + Express ---> MongoDB (users, cash, holdings, orders)
           |
           +---> Yahoo Finance (quotes and daily history, cached)
           |
           +---> Python FastAPI ---> pandas, NumPy, scikit-learn, optional TensorFlow
           |
           +---> Gemini API (read-only assistant)
```

The Express server owns authentication, order execution and every call to external services. Numerical work is delegated to the FastAPI service, which keeps the Node layer small and lets the analytics use the Python data stack. Node sends candles to Python, and Python returns JSON.

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | React 18, React Router, Chart.js, Material UI, Bootstrap |
| Backend | Node.js, Express, Mongoose, JWT, bcrypt |
| Database | MongoDB (Atlas or local) |
| Analytics | Python, FastAPI, pandas, NumPy, scikit-learn, TensorFlow / Keras (optional) |
| Market data | Yahoo Finance via `yahoo-finance2` |
| Assistant | Google Gemini API |
| Testing | Node test runner, pytest, React Testing Library |

## Getting started

### Prerequisites
- Node.js and npm
- MongoDB (local install or an Atlas cluster)
- Python 3.10 to 3.13

### Configuration
Create `backend/.env`:

```env
MONGO_URL=mongodb://127.0.0.1:27017/tradeflow
JWT_SECRET=replace-with-a-long-random-secret
ML_SERVICE_URL=http://127.0.0.1:8000

# Optional: enables the AI assistant
GEMINI_API_KEY=
# GEMINI_MODEL=
```

### Run the services
Open one terminal per service, starting from the project root. The commands below are for Windows PowerShell.

```powershell
# 1. Backend (http://localhost:3002)
cd backend
npm install
npm start
```

```powershell
# 2. Analytics service (http://localhost:8000)
cd ml-service
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
uvicorn app.main:app --port 8000
```

```powershell
# 3. Dashboard (http://localhost:3000)
cd dashboard
npm install
npm start
```

```powershell
# 4. Landing page (http://localhost:3001)
cd frontend
npm install
$env:PORT=3001; npm start
```

On macOS or Linux, activate the virtual environment with `source .venv/bin/activate` and start the landing page with `PORT=3001 npm start`.

Open **http://localhost:3001**, create an account and log in. The dashboard opens at **http://localhost:3000**. In development the login OTP is printed in the backend terminal.

### Enable the CNN model
Inside the Python virtual environment run:

```bash
pip install -r requirements-cnn.txt
```

Restart the FastAPI service, and the 1D CNN becomes available in the Stock Outlook model selector. `GET /health` reports `cnnAvailable: true` when TensorFlow is detected.

### Enable the AI assistant
Add `GEMINI_API_KEY` to `backend/.env` and restart the backend. Set `GEMINI_MODEL` to use a specific Gemini model.

## How it works

### Order execution
1. The dashboard sends a symbol, quantity and BUY or SELL mode.
2. Express validates the input and fetches a live quote itself.
3. MongoDB debits cash only if enough is available, and shares are removed only if enough are held, using atomic conditional updates.
4. Holdings, average cost and the order record are updated together. On a replica set such as Atlas the whole order runs inside a multi-document transaction. On a standalone MongoDB each completed step registers an undo action that runs automatically if a later step fails.

### Prediction pipeline
Every feature at day *t* uses only information available at the close of day *t*, and the label is whether the next close is higher. Models are validated with expanding-window walk-forward splits that always train on the past and test on later, unseen data, with a one-session gap between them. Feature scaling is fitted on training rows only. After validation, each model is refit on all labelled history to score the latest session. The CNN follows the same principle with a chronological split, training-only scaling and early stopping on a separate validation block.

### Risk methodology
Daily returns of the stocks you hold are combined using today's market-value weights. Volatility and risk contributions come from the annualised covariance matrix (252 trading days), beta is covariance with the NIFTY 50 divided by benchmark variance, and Value at Risk and expected shortfall use historical simulation on the weighted daily return series.

## API overview

**Node backend (port 3002)**

| Route | Purpose |
|---|---|
| `/api/market` | Live quotes and market data |
| `/api/allHoldings`, `/api/allOrders`, `/api/funds` | Holdings, order history and funds |
| `/api/research` | Portfolio risk, stock analysis, backtests and CNN comparison |
| `/api/agent` | AI assistant conversations |

**Python analytics service (port 8000)**

| Endpoint | Purpose |
|---|---|
| `GET /health` | Service status and CNN availability |
| `POST /analyze` | Walk-forward evaluation and live estimates for all three models |
| `POST /portfolio-risk` | Portfolio risk report and stress tests |
| `POST /backtest` | Moving-average crossover backtest |
| `POST /cnn-compare` | CNN versus classical models on one chronological split |

Interactive API docs are available at `http://localhost:8000/docs` while the service is running.

## Testing

```bash
# Backend: order execution, rollback, concurrent orders and the assistant's tool loop
cd backend && npm test

# Analytics service
cd ml-service
pip install -r requirements-dev.txt
pytest

# Dashboard
cd dashboard && npm test
```

## Project structure

| Path | Purpose |
|---|---|
| `dashboard/src/components/ResearchLab.js` | Insights page with its four analysis sections |
| `dashboard/src/components/research/` | Portfolio, stock outlook, backtesting and model evidence views |
| `frontend/` | Landing page with sign-up and login |
| `backend/index.js` | Express server, routes and database connection |
| `backend/services/orderService.js` | Server-priced orders and conditional cash checks |
| `backend/services/marketData.js` | Yahoo Finance fetching and caching |
| `backend/services/portfolioService.js` | Links user holdings to the Python risk calculation |
| `backend/services/agent.js`, `agentTools.js` | Gemini assistant and its read-only tools |
| `ml-service/app/analysis.py` | Logistic Regression and Random Forest, walk-forward evaluation, live estimates |
| `ml-service/app/cnn.py` | 1D CNN comparison and live prediction |
| `ml-service/app/portfolio.py` | Portfolio risk and stress tests |
| `ml-service/app/backtest.py` | Moving-average backtester |
| `ml-service/app/common.py` | Feature engineering and shared metrics |
| `backend/test/`, `ml-service/tests/` | Automated tests |
