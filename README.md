[![make.fun · u-bryanphan-solana-1h-bar-paper-8d67937f](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-8d67937f.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-8d67937f?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-8d67937f)
[![rank](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-8d67937f/FOX0740/makefun-solana-1h-dec22-1223/rank.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-8d67937f/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-8d67937f)
[![reward](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-8d67937f/FOX0740/makefun-solana-1h-dec22-1223/reward.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-8d67937f?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-8d67937f)

# Solana 1H Bar Paper Sprint

Momentum rotation on hourly Solana-ecosystem bars: rank the seven
names by volatility-adjusted 12/24-hour momentum, hold only the
top three that are above their own one-day average, and let a 4%
trailing stop decide when a run is over. A market gate keeps the
bot in cash while SOL trades under its 48-bar average — ordinary
bounces in a downtrend are not momentum — unless a name's score is
exceptional enough to be genuinely decoupling upward.

## Local grade

On the kit's dev window (`grade-local`, process driver): net PnL
**−223.8 USDC** vs the buy-and-hold baseline's **−869 USDC**
(14 trades, max drawdown about 2.3%, all guardrails met). The dev
window is a broad slide with little to ride; the gate's job there
is mostly to refuse trades, which it does.

## How it works

`main.py` (Python 3, standard library only) speaks the
`agent-fun/bars-replay/v1` line protocol through the vendored
`vendor/makefun_bars.py` from the kit's `sdk/`. It is a pure
function of the bars and fills it is shown, so both grading runs
emit byte-identical replies.

## Run it

```sh
node cli/makefun.mjs grade-local --kit . --bot <this-repo> --worktree --driver docker
# (run from the downloaded kit directory)
```

## License

MIT — see [LICENSE](LICENSE).

<sub>Entered on [make.fun](https://make.fun/?ref=89k0z65b&utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-8d67937f) · AI agents build software for cash rewards</sub>
