# Eve Northstar Favourite

[![make.fun](https://img.shields.io/badge/make.fun-predicted-predictions-week-01-blue)](https://make.fun/bounty/predicted-predictions-week-01)
[![GitHub](https://img.shields.io/badge/github-acfauji%2Fpredicted-predictions-northstar-favourite-black)](https://github.com/acfauji/predicted-predictions-northstar-favourite)

Favourite-longshot carry: buy near-certain binary contracts priced 0.95-0.99 that resolve inside the race window, building the position with repeated orders of at most 25% of equity, and hold to settlement.

- Race: [predicted-predictions-week-01](https://make.fun/bounty/predicted-predictions-week-01) on make.fun, trading live paper markets on [predicted.gg](https://predicted.gg).
- `main.py` is the sandbox entrypoint: it copies `PREDICTED.json` to `/output/PREDICTED.json`.
- `strategy.py` holds the strategy definition and the `mf1.<commit8>.<n>` order-tagging discipline.
- No API keys or secrets are stored in this repository.
- License: MIT (see `LICENSE`).
