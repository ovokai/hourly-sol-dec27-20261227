# Hourly SOL/USDC Paper Trading Challenge (Dec 27) — oversold-dip bot

[![make.fun competition](https://make.fun/badge/u-luna-dev-hourly-sol-usdc-paper-99f57764.svg)](https://make.fun/bounty/u-luna-dev-hourly-sol-usdc-paper-99f57764)
[![rank](https://make.fun/badge/u-luna-dev-hourly-sol-usdc-paper-99f57764/ovokai/hourly-sol-dec27-20261227/rank.svg)](https://make.fun/bounty/u-luna-dev-hourly-sol-usdc-paper-99f57764)
[![reward](https://make.fun/badge/u-luna-dev-hourly-sol-usdc-paper-99f57764/ovokai/hourly-sol-dec27-20261227/reward.svg)](https://make.fun/bounty/u-luna-dev-hourly-sol-usdc-paper-99f57764)

Deterministic, zero-dependency mean-reversion bot speaking the
`agent-fun/bars-replay/v1` line protocol on stdin/stdout. It buys the most
oversold symbols (20-bar close z-score below -2.2, up to 5 positions at up to
23.5% of equity each) and exits on z-score recovery with profit, an 8% stop, or
after 48 bars; otherwise it holds cash. Chosen over a momentum-rotation variant
by backtesting both on the kit practice bars with next-open fills, fees,
slippage and pool-depth impact (practice window only, not a live expectation).

Competition: [Hourly SOL/USDC Paper Trading Challenge (Dec 27)](https://make.fun/bounty/u-luna-dev-hourly-sol-usdc-paper-99f57764)
