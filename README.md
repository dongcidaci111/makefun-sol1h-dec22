# Harbor Rotation (Dec 22)

[![make.fun competition](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-8d67937f.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-8d67937f?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-8d67937f)
[![rank](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-8d67937f/dongcidaci111/makefun-sol1h-dec22/rank.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-8d67937f/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-8d67937f)
[![reward](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-8d67937f/dongcidaci111/makefun-sol1h-dec22/reward.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-8d67937f?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-8d67937f)

A deterministic paper-trading bot for the make.fun bounty
[Solana 1H Bar Paper Sprint (Dec 22): Free Entry, Top 10 Paid](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-8d67937f).

Every two bars it ranks the seven symbols by blended 3h/6h/12h
log-momentum minus 2.5x recent hourly volatility, holds the best four
names clearing a small positive hurdle at about 18% of equity each, and
otherwise stays in cash. Holdings are sold when their score turns
non-positive or they fall 7% below cost; a late fallback position keeps
the entry above the minimum-trade guardrail. No clock, environment or
randomness is read, so identical bars always produce identical orders.

Run it (it speaks the bars-replay/v1 line protocol on stdin/stdout):

```sh
python3 main.py
```
