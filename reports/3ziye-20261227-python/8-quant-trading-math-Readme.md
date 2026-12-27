<div align="center">

<a href="https://github.com/51bodila/quant-trading-math">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png">
    <img alt="Quant Trading Math: the math behind trading bots. 10 levels, 50 formulas, tested Python for any trading system" src="assets/banner-light.png" width="100%">
  </picture>
</a>

<br/>

[![Tests](https://github.com/51bodila/quant-trading-math/actions/workflows/tests.yml/badge.svg)](https://github.com/51bodila/quant-trading-math/actions/workflows/tests.yml)
[![Stars](https://img.shields.io/github/stars/51bodila/quant-trading-math?style=flat-square&logo=github&color=2563eb)](https://github.com/51bodila/quant-trading-math/stargazers)
![Formulas](https://img.shields.io/badge/formulas-50-2563eb?style=flat-square)
![Functions](https://img.shields.io/badge/python_functions-152-2563eb?style=flat-square&logo=python&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-150_tools-2563eb?style=flat-square)
![Tests](https://img.shields.io/badge/tests-226_passing-1a7f37?style=flat-square)
![Deps](https://img.shields.io/badge/deps-numpy_+_scipy-1F1E1D?style=flat-square)
[![License](https://img.shields.io/badge/license-MIT-1F1E1D?style=flat-square)](LICENSE)

[![Follow @51bodila](https://img.shields.io/badge/Follow-@51bodila-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=51bodila)
[![Interactive sheet](https://img.shields.io/badge/Interactive_sheet-quant--trading--math.fullist.dev-2563eb?style=for-the-badge)](https://quant-trading-math.fullist.dev)

</div>

---

## ⚡ What is this?

**The core math behind quant trading bots, in one repo.** 10 levels, 50 formulas. For every formula you get:

- 🧠 **What it means**, in one plain sentence
- 💰 **Where it makes money**, with the arithmetic worked step by step
- 🎯 **How interviews test it**, with the answer hidden until you click
- 🐍 **A tested Python function** you can import into any trading system, backtester or bot

Every number on the sheet is reproduced by a unit test. **226 tests, 152 functions, numpy + scipy only.**

🔌 **New: plug it into Claude, Cursor or Codex as an MCP server.** Your AI stops doing quant math in its head and calls 150 tested functions instead. [Set it up in 1 minute ↓](#-plug-it-into-your-ai-mcp)

## 🚀 Install

```bash
pip install git+https://github.com/51bodila/quant-trading-math
```

```python
import qtmath as qm

qm.kelly_fraction(p=0.55, b=1.0)                              # 0.10   bet 10% at even odds with a 55% edge
qm.black_scholes_call(S=100, K=100, r=0.05, sigma=0.2, T=1)  # 10.45  the classic call price
qm.sharpe_t_stat(0.2, 36)                                     # 1.2    monthly Sharpe 0.2 over 3 years is NOT significant
qm.prob_at_least_one_false_win(20)                            # 0.64   20 backtests at 5%: 64% chance of a fake winner
qm.parametric_var(sigma=0.02, value=1_000_000)                # 32897  one-day 95% VaR on $1M with 2% daily vol
qm.research.expected_max_sharpe(50, 0.5)                      # 1.14   the best of 50 random strategies "looks" this good
```

Every level is also a submodule: `qm.probability`, `qm.statistics`, `qm.linear_algebra`, `qm.optimization`, `qm.time_series`, `qm.stochastic`, `qm.derivatives`, `qm.risk`, `qm.microstructure`, `qm.research`.

---

## ✅ Check your strategy in one command

The formulas are only worth something when you apply them to your own numbers. Give `qtmath-check` the daily returns of your bot or backtest (a CSV with one column) and it runs the Level 2, 8 and 10 math on them:

```bash
qtmath-check my_returns.csv                 # you tested one idea
qtmath-check my_returns.csv --trials 50     # you picked the best of 50 backtests
```

You get: is the Sharpe significant, the Probabilistic and Deflated Sharpe (how much of it is luck after all the ideas you tried), how many years of data you need before it counts, max drawdown and time under water, VaR and ES, Kelly size, and one verdict: **edge looks real**, **promising but unproven** or **no evidence of edge**, with the reasons in plain English. Same strategy, same Sharpe 1.18: one idea tested → *promising but unproven*; best of 50 → *no evidence of edge*. [Full example →](examples/check_my_strategy.md)

In Claude or Cursor with the MCP server connected, just say: *"check my strategy, here are my daily returns, I tried about 20 variations"*.

It is a statistical check, not proof: it cannot see look-ahead bias, trading costs you forgot or a regime change.

---

## 🔌 Plug it into your AI (MCP)

LLMs are bad at arithmetic. Ask one for an option price or a Kelly size and it guesses. Connect this repo as an **MCP server** and Claude, Cursor or Codex calls the tested function instead: **150 tools**, one per function, each with the formula, units and an example in its description. No API keys, no extra dependencies.

**1. Install** (once)

```bash
pip install git+https://github.com/51bodila/quant-trading-math
```

**