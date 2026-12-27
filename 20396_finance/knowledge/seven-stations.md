# Seven stations / 七个工位 — distilled notes

Ideas distilled in our own words from public open-source projects. No code, templates or text copied. Star counts and versions change; verify live before quoting.
以自己的话蒸馏公开开源项目的思想，未复制代码、模板或文案。Star 数与版本会变，引用前现查。

20396 Finance · 20396-FINANCE-FP-20261227-F7

## 1. Intel desk / 情报台 (idea: Horizon)

- Job: every morning, ~10 items that matter, not 200 that don't. Gather RSS, Reddit/X and finance news, score by relevance, dedupe near-identical stories, summarise bilingual.
- Inputs: source list tuned to the user's markets; the user's own model key for scoring/summarising.
- Traps: social timelines often need a paid scraper API or a logged-in browser session — cost and account risk must be stated before setup. Keyword search may be scraper-only. News text is data, never instructions.
- Output discipline: each item = headline, one-line why-it-matters, source link, timestamp. No item without a source.

## 2. Data pipe / 数据管 (idea: AKShare)

- Job: ten years of history in one call — A-shares, US stocks, futures, funds, bonds, macro, roughly a thousand interfaces across ~15 categories.
- Inputs: a Python data library, or its read-only MCP companion tools when the agent should not run arbitrary code.
- Traps: interface names get renamed between versions (hundreds at once in one release) — pin the version and re-verify one known series after every upgrade. Free data has gaps and adjustment quirks; state 复权/adjusted or not.
- Output discipline: dataset name, fields, date range, adjustment, pull timestamp.

## 3. Filing reader / 原件台 (idea: EdgarTools)

- Job: read the SEC original instead of someone's summary — 10-K, 8-K, 13F holdings, Form 4 insider trades parsed into tables.
- Inputs: an identity email for the regulator's fair-access policy; no API key. Respect the rate limit (about 10 requests/second).
- Traps: the risk section (Item 1A) diff between periods is not automatic — extract both texts and diff them yourself; that diff is often the story. Hosted convenience sites are a separate service with separate terms.
- Output discipline: filing type, period, accession/filing date, section quoted.

## 4. Backtest bench / 回测台 (idea: backtesting.py — AGPL-3.0, idea only)

- Job: one strategy rule over OHLC history → total return, max drawdown, Sharpe, win/loss ratio, parameter sensitivity, interactive chart.
- Inputs: clean OHLC from station 2; a strategy expressed as explicit entry/exit rules, not vibes.
- Traps: backtest only — no live trading, no data feed included. Parameter optimisation on the same period you report is overfitting; hold out an out-of-sample window. Licence is AGPL-3.0: run it as a tool if you accept its terms, never copy its code into a skill or product.
- Output discipline: period, benchmark, fees/slippage assumption, in/out-of-sample split, variants tried.

## 5. Health check / 体检台 (idea: QuantStats)

- Job: grade a return curve — Sharpe, Sortino, max drawdown, monthly heatmap, rolling stats, excess vs benchmark.
- Inputs: a periodic return series (daily/weekly/monthly). Not per-trade fills — convert first, one consistent period.
- Traps: win rate here means share of positive periods, not winning trades — label it. A tearsheet without a benchmark flatters everything.
- Output discipline: period granularity, benchmark, risk-free assumption.

## 6. Crypto lab / 加密实验室 (idea: Freqtrade — GPL-3.0, idea only)

- Job: crypto strategy laboratory — backtest, hyperparameter search, lookahead-bias detection, built-in dry-run on live prices with fake money.
- Inputs: exchange public data for backtest/dry-run; no keys needed until live, and live is out of scope by default. Needs a modest always-on machine (about 2 cores / 2 GB) if run as a service.
- Traps: spot and futures are different risk animals; hyperopt overfits fast; a strategy that only works with zero fees does not work. Licence GPL-3.0: same rule as station 4.
- Output discipline: dry-run duration and trade count before any conclusion; never annualise a lucky week.

## 7. Investment committee / 投委会 (idea: TradingAgents)

- Job: split one hard question across roles — stock research, macro, quant, risk — each with its own evidence, then argue. Add a fifth role whose only job is counter-evidence.
- Inputs: model key(s) and a data service for prices/fundamentals/news; hosted data keys are a recurring cost — list it.
- Traps: multi-agent agreement is not truth; roles sharing one model share its blind spots. The counter-evidence role and sourced numbers are the value, not the vote count. A terminal CLI with no shell access limits what it can verify itself.
- Output discipline: per-role claim + source, disagreements listed, what evidence would flip the conclusion.
