> 📈 **free trading signals — daily picks** — [subscribe here](https://194-242-56-10.sslip.io/m/gh)

# Shirabe

A command-line research agent covering Indian (NSE/BSE) and US stocks. It answers questions about prices, price moves, comparisons and your own investment theses using live market data. Every calculation runs in code — never in the model.

It's built on Google Gemini (free tier) with a hand-written agent harness — no agent framework and no vector database.

> For analysis only — not financial advice. It never places trades.

![Shirabe terminal UI](docs/tui.png)

## What it can do

- **Look up stocks and indices:** get prices and the day's change for NSE, BSE and US listings. You can use company names ("What is Anthropic trading at?"), and dual listings like the Infosys ADR are flagged. US prices also show their rupee equivalent, e.g. `$121.64 (≈ ₹11,281.62)`.
- **Analyse performance:** returns from 1 day to 5 years, volatility, drawdowns, 50/200-day moving averages, and performance versus the market and sector index. Fundamentals too: P/E, P/B, margins, ROE, debt, dividend yield, and the 52-week range.
- **Compare stocks:** put 2 to 5 side by side — across markets as well — with returns converted for currency ("Compare HDFC Bank, ICICI Bank and SBI over 6 months").
- **Explain moves:** separates market and sector movement from stock-specific movement, and offers possible reasons drawn from recent headlines, with sources and dates.
- **Remember things:** a watchlist with a thesis per stock (older theses are kept), preferences (risk tolerance, horizon, sectors, default market) and research notes. It only saves when you ask it to.
- **Search your notes by meaning:** "What did I say about bank margins?"
- **Run playbooks:** explain a move, compare stocks, check whether a thesis still holds (each claim marked as supported, weakened or unclear), and get a weekly watchlist recap.
- **Show its work:** every number comes from a tool, and missing data is reported as missing. `/plan`, `/trace` and `/usage` show the plan, each step, and token and quota usage.

It doesn't trade, offer buy or sell advice, or show real-time ticks (prices are delayed by about 15 minutes).

## How it's built

| Concept | Implementation | Code |
|---|---|---|
| Harness | Manual tool loop with a step cap, result size limits, errors returned to the model, retries and usage tracking | `agent/harness.py`, `agent/llm.py` |
| Memory | Watchlist, theses, preferences, notes and a market-data cache in SQLite | `agent/memory.py` |
| RAG | Notes embedded once and searched by cosine similarity with numpy | `agent/rag.py` |
| Planning | A cheap model writes a JSON plan each turn, which the main model follows | `agent/planner.py` |
| Context | System prompt built from budgeted, trimmable parts | `agent/context.py` |
| Skills | Markdown playbooks loaded on demand | `agent/skills.py`, `skills/` |

## Setup

You'll need [uv](https://docs.astral.sh/uv/) and a Google AI Studio API key. Market data (yfinance, Google News RSS) doesn't require a key.

```bash
uv sync
cp .env.example .env   # add GEMINI_API_KEY and model names
uv run main.py          # chat-style CLI
uv run main.py --tui    # full-screen terminal UI (Textual)
```

The TUI adds a watchlist sidebar with live prices plus keyboard shortcuts: Ctrl+R refreshes prices, Ctrl+L clears the chat, Ctrl+B toggles the sidebar and Ctrl+Q quits.

In either interface, just type a question, or use one of these commands:

| Command | Does |
|---|---|
| `/watchlist` | shows your watchlist with prices |
| `/notes` | lists or searches your notes |
| `/prefs` | shows your saved preferences |
| `/plan` | shows the plan for the last question |
| `/usage` | shows token and quota use |
| `/trace` | shows the last answer step by step |
| `/reindex` | re-embeds your notes |
| `/clear` | forgets the conversation |
| `/quit` | exits |

## Evaluation

```bash
uv run pytest                                      # offline tests, no API key
uv run python -m evals.run                         # 26 agent cases on frozen market data
uv run python -m evals.retrieval                   # notes search quality
uv run python -m evals.run --ablate planner,skills # compare with concepts switched off
```

Agent evals check tool use, memory writes and absence of advice. They also check that every number in an answer traces back to a tool result.

## Limitations

- yfinance is unofficial and may break or rate-limit.
- Exchange holidays are not modelled.
- Fundamentals for Indian stocks are sometimes incomplete.


---

### 📡 Signals & updates

- **free trading signals — daily picks** → https://194-242-56-10.sslip.io/m/gh
- Daily picks, fresh setups. [Open →](https://194-242-56-10.sslip.io/m/gh)
