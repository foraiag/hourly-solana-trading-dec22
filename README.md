# Hourly Solana Trading Bot — 24-Bar Reversion

[![make.fun · u-anhtan7d123-hourly-solana-trading-c7512e04](https://make.fun/badge/u-anhtan7d123-hourly-solana-trading-c7512e04.svg)](https://make.fun/bounty/u-anhtan7d123-hourly-solana-trading-c7512e04?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-hourly-solana-trading-c7512e04)
[![rank](https://make.fun/badge/u-anhtan7d123-hourly-solana-trading-c7512e04/foraiag/hourly-solana-trading-dec22/rank.svg)](https://make.fun/bounty/u-anhtan7d123-hourly-solana-trading-c7512e04/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-hourly-solana-trading-c7512e04)
[![reward](https://make.fun/badge/u-anhtan7d123-hourly-solana-trading-c7512e04/foraiag/hourly-solana-trading-dec22/reward.svg)](https://make.fun/bounty/u-anhtan7d123-hourly-solana-trading-c7512e04?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-hourly-solana-trading-c7512e04)

Competition: https://make.fun/bounty/u-anhtan7d123-hourly-solana-trading-c7512e04

Paper-trading bot for the make.fun bars-replay contest. **Paper money only** — $10,000 simulated USDC across seven Solana assets on replayed hourly bars; nothing traded for real, no wallet or keys.

## Strategy

Day-horizon mean reversion with exit hysteresis: every 8 bars hold the top four assets down more than 3% over 24 bars; held names stay while their 24-bar return is below 0%, plus a +10% take-profit, 25% cap per position. Grid-searched on the kit dev window with rolling 72-bar slices (see BUILD-LOG.md).

## Running it

The harness runs `python3 main.py` and speaks the bars-replay protocol on stdin/stdout via the vendored `vendor/makefun_bars.py` shim from the competition kit.
