<!--
DRAFT — for Nikolas's review before this goes anywhere.
This is a draft for the special `nikolas-joyce/nikolas-joyce` repo, whose README.md
GitHub renders directly on the profile page (github.com/nikolas-joyce).

Before publishing:
1. Confirm the repo list below is complete and current — this audit was partial
   (see wiki/synthesis/syn-github-public-footprint-audit.md, "Limitations" section).
   Repo count is now 37 total (confirmed 2026-07-23 via your own profile screenshot —
   one more than the 36 previously seen, since the-system-was-running just got created);
   still only 18-19 confirmed in detail here. 10-second check for you logged in
   (github.com/nikolas-joyce?tab=repositories).
2. swarm-alpha-discovery checked 2026-07-23: it's an empty stub (1 commit, no code) --
   listed below as "early" rather than as working content, don't oversell it.
3. VIX_Term_structure_Signals (7 undocumented notebooks) was NOT opened for content
   review -- its subject sits close to your VX1-VX3 slope research. Please open it
   yourself and confirm you're fine with what's already public in there before this
   profile README links to it. See t-vix-term-structure-repo-review in TASKS.md.
4. Decide whether you want swarminvestments.com linked from your personal GitHub
   profile (swarm-quant-workflows already does this in its own README, so there's
   precedent, but that's a repo-level choice someone has to actively re-make at the
   profile level).
5. Everything below only references what's already public. Nothing new is disclosed.
-->

# Nikolas Joyce

Quantitative researcher and investment professional. I build systematic research infrastructure — signal discovery pipelines, market-regime models, and the tooling to run a small research operation like an actual engineering shop, including using an AI agent as a working research partner rather than a chat window.

## Start here

**[regime-dashboard](https://github.com/nikolas-joyce/regime-dashboard)** — a Bayesian market regime classifier (HMM direction engine + curve-conditioned drift model + volatility layer), deployed as a live app, actively developed with a public validation history. This is the most complete, tested piece of work here — start with this one.

## What's in here

**Research infrastructure**
- [swarm-quant-workflows](https://github.com/nikolas-joyce/swarm-quant-workflows) — scheduled, serverless research workflows (GitHub Actions + free data sources + email delivery). No infrastructure to manage; each workflow runs on a cron and lands a report in an inbox.
- [swarm-alpha-notebooks](https://github.com/nikolas-joyce/swarm-alpha-notebooks) — Colab-first strategy research notebooks, built to plug into a larger automated research pipeline (ingestion → decomposition → backtesting → QC gate).
- [swarm-alpha-discovery](https://github.com/nikolas-joyce/swarm-alpha-discovery) — early-stage: weekly alpha-signal discovery and backtesting pipeline, scaffolded, not yet built out.

**Volatility / regime research**
- [VIX_Term_structure_Signals](https://github.com/nikolas-joyce/VIX_Term_structure_Signals) — experiments in VIX term structure and front-month acceleration. *(pending your review — see note at top of this file)*
- [VIX_Breakout](https://github.com/nikolas-joyce/VIX_Breakout) — VIX data work and Heston option pricing.
- [volatility-signals](https://github.com/nikolas-joyce/volatility-signals)

**Signal research**
- [macro-signal-strategies](https://github.com/nikolas-joyce/macro-signal-strategies) — macro signal strategies applied to ETFs, self-contained Colab notebooks against FRED/yfinance.
- [alpha-momentum-rank](https://github.com/nikolas-joyce/alpha-momentum-rank), [alpha-mean-reversion](https://github.com/nikolas-joyce/alpha-mean-reversion), [alpha-trend-ema](https://github.com/nikolas-joyce/alpha-trend-ema), [alpha-price-breakout](https://github.com/nikolas-joyce/alpha-price-breakout)
- A TD Sequential cluster: [td-swarm](https://github.com/nikolas-joyce/td-swarm), [alpha-td-setup](https://github.com/nikolas-joyce/alpha-td-setup), [alpha-td-countdown](https://github.com/nikolas-joyce/alpha-td-countdown), [alpha-td-combined](https://github.com/nikolas-joyce/alpha-td-combined), [alpha-td-exhaustion](https://github.com/nikolas-joyce/alpha-td-exhaustion), [alpha-tdst-breakout](https://github.com/nikolas-joyce/alpha-tdst-breakout)

## Currently writing

A longer-form account of what it actually looks like to run this kind of research operation day to day — the systems, and the specific ways they've broken and gotten fixed. First chapters live at [the-system-was-running](https://github.com/nikolas-joyce/the-system-was-running).

## Stack

Python, pandas/numpy, vectorbt, yfinance, FRED, GitHub Actions for scheduling, Streamlit for the dashboard, Claude as an agentic research collaborator across the pipeline.

---
*All research here uses public data only. No proprietary strategy code, live positions, P&L, or AUM figures.*
