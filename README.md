# Ananda (Charlie) Banerjee

**Quantitative researcher** · market microstructure · systematic trading · derivatives

Senior Researcher at BeInNews Group · Founder of [Charlie Quant Lab](https://charliequantlab.com)

I build research tools and try to break them before I trust them: pass bars set before the test runs, explicit trading costs, frozen inputs, and a public record that keeps the losses in. Seven quant research repos here come from my own live research code, with **164 numerical tests** between them. Every example runs offline on seeded data.

---

### Quant research and trading

| Repo | What it does |
|---|---|
| [real-or-lucky](https://github.com/charlie-analytics/real-or-lucky) | Tests whether a trading signal beats chance: 1,000 timing shuffles with prices and time in market held fixed, all 63 input mixes checked for overfitting, resampled edges, and call records corrected for same-day clustering |
| [strategy-forensics](https://github.com/charlie-analytics/strategy-forensics) | Separates skill from luck in a trade log: profit factor, expectancy, Sharpe, Sortino, drawdown, plus permutation, bootstrap and sign-flip tests. Its what-if tool refuses hindsight filters |
| [crypto-probability-engine](https://github.com/charlie-analytics/crypto-probability-engine) | Probability that a price level is touched before a deadline: closed-form first-passage maths with drift, checked against Monte Carlo, with each added layer's contribution shown |
| [quant-research-labs](https://github.com/charlie-analytics/quant-research-labs) | Four reproducible labs (backtest validation, order-book execution, options and volatility, portfolio risk) with 80 unit tests |

### Econometrics, credit and risk

| Repo | What it does |
|---|---|
| [synthetic-control-crypto](https://github.com/charlie-analytics/synthetic-control-crypto) | Measures what one event cost one coin: a long-only synthetic twin (FISTA with simplex projection) and placebo p-values. Caught a planted −20% event in 8 of 8 validation runs |
| [digital-credit-model](https://github.com/charlie-analytics/digital-credit-model) | Structural credit for bitcoin-backed perpetual preferreds (Strategy, Strive): discount to par, effective yield, spread over Treasuries, coverage by seniority, and the bitcoin price where each layer stops being covered |
| [exchange-risk-index](https://github.com/charlie-analytics/exchange-risk-index) | Fixed-weight, version-stamped risk scores for trading venues. Missing data is left out rather than scored as zero, and a cutoff-date mode tests what the index could have known before an event |

### AI and research automation

[practical-agents](https://github.com/charlie-analytics/practical-agents) · [changelog-agent](https://github.com/charlie-analytics/changelog-agent) · [nansen-agent](https://github.com/charlie-analytics/nansen-agent)

### Track record, kept public

| Study | Result |
|---|---|
| Regime model, out of sample | **+5.8%** vs −13.1% for buy-and-hold on the same asset, after costs; max drawdown −11.4% vs −39.6% |
| Market calls logged before the outcome | **70%** of 210 calls went the expected way |
| Research products | Behind **~$400K** in 2026 sales |

### Toolkit

Python (pandas, NumPy, SciPy) · SQL (Dune, BigQuery, SQLite) · C++ · Pine Script · Linux · Claude Code and MCP · n8n

### Background

2016–2024: trading systems and systematic research for private clients (under NDA). C++ futures market making and execution, systematic equity research with live TWAP/VWAP execution, and a funding carry taken from research to live capital. The private repo behind [charliequantlab.com](https://charliequantlab.com) runs the Live Index, the research desks and the equity and cross-asset editions.

### Find me

[charliequantlab.com](https://charliequantlab.com) · [LinkedIn](https://www.linkedin.com/in/ananda-banerjee/) · [X @a_b_boying](https://x.com/a_b_boying)
