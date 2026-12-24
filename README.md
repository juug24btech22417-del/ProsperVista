<h1 align="center">ProsperVista</h1>
<p align="center"><strong>See the market. Understand the numbers. Make your own decisions.</strong></p>
<p align="center">An open-source quantitative research terminal for investors, traders and curious minds.</p>

<p align="center">
  <a href="LICENSE"><img alt="MIT License" src="https://img.shields.io/badge/License-MIT-yellow.svg"></a>
  <img alt="Python" src="https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white">
  <img alt="Streamlit" src="https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=white">
  <a href="https://github.com/juug24btech22417-del/ProsperVista/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/juug24btech22417-del/ProsperVista/actions/workflows/ci.yml/badge.svg"></a>
</p>

<p align="center"><a href="#the-idea">The idea</a> · <a href="#what-you-can-do">Capabilities</a> · <a href="#quick-start">Quick start</a> · <a href="#architecture">Architecture</a> · <a href="#license">License</a></p>

---

## The idea

Market information is everywhere. Understanding it is the hard part.

A chart in one tab. Financial news in another. A spreadsheet for risk. A separate tool for testing a strategy.

ProsperVista brings these pieces into one research workspace.

Explore a company, examine its price history, compare model forecasts, test a trading idea and understand its potential downside — without constantly switching tools.

**Not another stock tip generator. A workspace for asking better questions.**

## What you can do

| Capability | What it gives you |
| --- | --- |
| Market overview | Indices, sector trends, market movers and sentiment indicators. |
| Technical analysis | Interactive charts, RSI, moving averages, Bollinger Bands and pattern analysis. |
| Machine learning forecasts | Compare statistical and machine learning models, including tree-based ensembles, with forecast and evaluation tools. |
| Intraday research | Examine shorter-interval price movements and volume patterns. |
| Backtesting | Evaluate trading strategies against historical data before considering real capital. |
| Portfolio simulation | Track simulated trades and examine portfolio performance. |
| Options and risk | Explore Black-Scholes pricing, Greeks, payoff scenarios, Value at Risk and Conditional Value at Risk. |
| IPO intelligence | Explore Indian IPO listings, subscription information and prospectus summaries where available. |
| Document research | Upload PDFs, retrieve relevant passages and ask questions using retrieval-augmented generation (RAG). |
| AI copilot and news | Ask market-related questions and explore news sentiment using supported AI providers. |
| Research reports | Maintain a watchlist and generate PDF research briefings. |

### From a question to a research workflow

Suppose you want to understand Tata Power.

Enter `TATAPOWER.NS`. Examine its historical price and technical indicators. Compare forecasts rather than treating one prediction as a certainty. Test a strategy on historical data, inspect the risk metrics and generate a briefing for further review.

The point is not to tell you what to buy. It is to give you more ways to investigate an idea.

## Quick start

Python 3.11 is the recommended starting environment. An internet connection is needed for external market data and AI services. More memory may be required for model training.

```bash
git clone https://github.com/juug24btech22417-del/ProsperVista.git
cd ProsperVista
python -m venv .venv
```

Activate the environment:

```powershell
# Windows PowerShell
.\.venv\Scripts\Activate.ps1
```

```bash
# macOS / Linux
source .venv/bin/activate
```

Install and launch:

```bash
python -m pip install -r requirements.txt
streamlit run app.py
```

Open [localhost:8501](http://localhost:8501) in your browser.

### Configure AI features

Create a local `.env` file in the project root with your own credentials:

```env
GEMINI_API_KEY=your_gemini_key
GROQ_API_KEY=your_groq_key
```

System environment variables and Streamlit secrets are also supported by relevant integrations. Never commit API keys. Some AI features require credentials; local document retrieval and other non-AI functionality can operate without them. Availability, quotas and charges depend on the providers.

### Supported ticker formats

| Market | Examples |
| --- | --- |
| US equities | `AAPL`, `NVDA` |
| Indian NSE | `RELIANCE.NS`, `TATAPOWER.NS` |
| Indian BSE | `500325.BO` |
| Cryptocurrency | `BTC-USD`, `ETH-USD` |
| Indices | `^NSEI`, `^BSESN`, `^GSPC` |

Market data is obtained through external sources including Yahoo Finance. It may be delayed, incomplete or unavailable; this is not an exchange-grade real-time feed.

## Architecture

```text
ProsperVista/
├── app.py                   Application entry point
├── dashboard_views.py       Research views
├── ui_elements.py           Interface components
├── stock_prediction.py      Forecasting and model evaluation
├── backtesting_engine.py    Strategy evaluation
├── portfolio_simulator.py   Portfolio simulation
├── options_engine.py        Options analytics
├── risk_engine.py           Risk metrics
├── correlation_engine.py    Correlation analysis
├── pattern_engine.py        Chart pattern analysis
├── screener_engine.py       Screening
├── sentiment_engine.py      Market sentiment
├── report_generator.py      PDF reports
├── watchlist_manager.py     Watchlist management
├── modules/
│   ├── copilot/             AI assistant
│   ├── ipo/                 IPO research
│   ├── news/                News intelligence
│   ├── private_intel/        Private-market research module
│   └── rag/                 Document research
└── requirements.txt         Python dependencies
```

| Layer | Technologies |
| --- | --- |
| Interface | Streamlit, Plotly, Matplotlib |
| Data | yfinance, pandas, NumPy |
| Machine learning | scikit-learn, XGBoost, LightGBM, CatBoost |
| Quantitative analysis | SciPy, ta |
| Language and documents | VADER, Gemini, Groq, pypdf, fpdf2 |

## Development and community

ProsperVista is open source. Contributions that improve reproducibility, accuracy, usability and data transparency are welcome.

Read the [contribution guide](CONTRIBUTING.md), [roadmap](ROADMAP.md), [changelog](CHANGELOG.md) and [code of conduct](CODE_OF_CONDUCT.md). Report bugs through [GitHub Issues](https://github.com/juug24btech22417-del/ProsperVista/issues) and vulnerabilities according to the [security policy](SECURITY.md).

## Financial disclaimer

ProsperVista is a research and educational tool, not personalized investment advice or a guarantee of returns. Forecasts can be wrong. Backtests may not reflect future market conditions, transaction costs or execution constraints. Simulated performance is not actual trading performance. Independently verify information before making financial decisions.

## License

Original ProsperVista contributions are licensed under the [MIT License](LICENSE). Copyright (c) 2026 Dhruv Bijapur.

Third-party libraries, financial data, news content and AI services retain their own terms. See [third-party notices](THIRD_PARTY_NOTICES.md).

---

<p align="center"><strong>More perspective. Less noise.</strong><br>Built by Dhruv Bijapur.</p>
