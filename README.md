# 20396 Finance Muse · 金融投研版

A private research-desk judgement layer for Muse: market intel, historical data, primary filings, backtests, performance health-checks and a multi-role investment committee — distilled as ideas, installed one group at a time, never wired to a live trading account by default.

给 Muse 用的私人投研台判断层：财经情报、历史行情、原始财报、策略回测、收益体检、多角色投委会。只蒸馏思想，按组安装，默认不接实盘账户。

## Install / 一句话安装

> Please install 20396 Finance (github.com/Q20396/20396-finance), back up first, then tell me which one group fits my use case before installing anything else.
> 请安装 20396 Finance（github.com/Q20396/20396-finance），先备份，先告诉我哪一组适合我，再装别的。

## The seven stations / 七个工位

| # | Station / 工位 | Job / 干什么 | Idea distilled from / 思想来源 |
|---|---|---|---|
| 1 | Intel desk / 情报台 | Score, dedupe and brief the day's market news into ~10 items | Horizon |
| 2 | Data pipe / 数据管 | Years of prices, futures, funds, bonds and macro series on demand | AKShare |
| 3 | Filing reader / 原件台 | Read SEC filings (10-K, 8-K, 13F, Form 4) as tables, diff risk sections | EdgarTools |
| 4 | Backtest bench / 回测台 | Turn a strategy rule into return, drawdown, Sharpe, win/loss over history | backtesting.py |
| 5 | Health check / 体检台 | Grade a return series: Sharpe, max drawdown, monthly heatmap vs benchmark | QuantStats |
| 6 | Crypto lab / 加密实验室 | Crypto strategy backtest, parameter search, lookahead check, dry-run first | Freqtrade |
| 7 | Investment committee / 投委会 | Split research across stock, macro, quant and risk roles; every number sourced | TradingAgents |

Full notes: `20396_finance/knowledge/seven-stations.md`.

Plus an opt-in wealth-mindset check (`20396_finance/knowledge/wealth-mindset.md`), distilled in our own words from a Diamond Sutra wealth essay: fixation deforms decisions, income follows value created not hours suffered, three traps (life-after-rich, effort-deserves-return, start-when-ready), five written questions before sizing up. Mindset is not alpha and promises no returns.
另有自愿启用的财富心法自查（`20396_finance/knowledge/wealth-mindset.md`），按《金刚经》财富观长文蒸馏、全自写：执着使决策变形、收入来自价值而非辛苦、三个陷阱、加仓前五问。心法不是超额收益，不承诺回报。

## Pick one group / 按用途装一组

- Watch the market a few minutes a day → 1 + 2. / 每天看几分钟市场 → 1+2。
- Is my strategy skill or luck → 4 + 5. / 策略是真本事还是运气 → 4+5。
- US stocks, read the primary filings → 3 + 7. / 美股读原件 → 3+7。
- Crypto only → 6, dry-run first. / 只做加密 → 6，先 dry-run。

Install one group, use it a week, then add. Never install all seven at once.
先装一组用一周，再按需要补。不要一次全装。

## 30-second demo / 30 秒演示

A Three.js 3D demo in seven acts: "will it go up tomorrow?" is the wrong question → intel desk briefs 10 items → data pipe pulls ten years → filing reader opens the SEC original → backtest bench + health check grade the strategy → crypto lab dry-runs, investment committee argues both sides → watermark stamp and one-sentence install (copyable). Chinese/English one-tap switch, natural human-like narration with subtitles, about 30 seconds, chapter progress, play/pause/replay. Demo page not yet published with a public link.

Three.js 3D 七幕演示：别问明天涨不涨 → 情报台出 10 条简报 → 数据管拉十年行情 → 原件台读 SEC 原件 → 回测加体检给策略打分 → 加密实验室先模拟、投委会正反两面吵 → 水印印章与一句话安装（可复制）。中英文一键切换，自然真人感旁白带字幕，全程约 30 秒，带章节进度与播放/暂停/重播。演示页暂未发布公开链接。

## Boundaries / 边界

Research only. No price predictions, no personalised investment advice, no live-account connection by default, no order placement. Backtests describe the past under stated assumptions; they do not promise the future.

只做研究。不预测涨跌，不给个人化投资建议，默认不接实盘账户，不下单。回测只描述既定假设下的过去，不承诺未来。

## Copyright notice / 版权声明

This repository distils workflow ideas from public open-source projects (Horizon, AKShare, EdgarTools, backtesting.py, QuantStats, Freqtrade, TradingAgents) and a user-supplied Diamond Sutra wealth essay, in our own words. No third-party code, templates or text are copied — in particular nothing from the AGPL-3.0 (backtesting.py) or GPL-3.0 (Freqtrade) codebases. If you install those tools themselves, their own licences apply. If a rights holder believes anything here infringes, contact us and it will be removed on notice.

本仓库以自己的话蒸馏公开开源项目（Horizon、AKShare、EdgarTools、backtesting.py、QuantStats、Freqtrade、TradingAgents）的工作流思想与一篇用户提供的《金刚经》财富观长文，未复制任何第三方代码、模板或文案，尤其未取 AGPL-3.0（backtesting.py）与 GPL-3.0（Freqtrade）的代码。你若安装那些工具本身，适用其各自许可证。如权利人认为侵权，联系后收到通知即删除。

## Family / 家族

- 20396 Everyday: github.com/Q20396/20396-everyday-muse
- 20396 Code: github.com/Q20396/20396-code-muse
- 20396 Coffee: github.com/Q20396/20396-coffee
- 20396 Shield: github.com/Q20396/20396-shield
- 20396 I Ching: github.com/Q20396/20396-iching

Watermark / 水印指纹：20396-FINANCE-FP-20261227-F7

If this helps you, a Star is appreciated. / 有用请点个 Star。
