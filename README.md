# Crypto Trading Bot Development: Reference Architecture and Go-Live Checklist

Crypto trading bot development is the work of turning a trading strategy into software that runs on its own: it reads market data, decides, places orders and, most important, stops itself when something goes wrong. A single-strategy bot built properly takes about 6 to 10 weeks. This repo is a reference for founders, funds and engineers who want to plan one without guessing.

The timelines and starting prices below are the published figures of [Pixel Web Solutions' crypto trading bot development team](https://www.pixelwebsolutions.com/crypto-trading-bot-development-company/?utm_source=github&utm_medium=parasite&utm_campaign=pixel-dec26&utm_content=day02-h). Everything else is general engineering practice you can use with any team, or on your own.

> Status: reviewed December 2026. Nothing here is trading or investment advice, and no figure here says anything about profit.

## Table of contents

- [1. The short answer](#1-the-short-answer)
- [2. Reference architecture](#2-reference-architecture)
- [3. Risk limits as config, not code](#3-risk-limits-as-config-not-code)
- [4. Worked example: when a 0.30% spread pays nothing](#4-worked-example-when-a-030-spread-pays-nothing)
- [5. API key rules](#5-api-key-rules)
- [6. Go-live checklist](#6-go-live-checklist)
- [7. Build, buy or rent](#7-build-buy-or-rent)
- [8. Questions to ask a development team](#8-questions-to-ask-a-development-team)
- [9. What not to build](#9-what-not-to-build)
- [10. License](#10-license)

## 1. The short answer

| Build type | Typical timeline | Published starting price | Good fit |
|---|---|---|---|
| Single-strategy bot | 6 to 10 weeks | From $6,000, with a proper risk layer | One proven strategy, one or a few venues |
| Multi-strategy system | 12 to 20 weeks | Quoted on scope | Funds and desks running several books |
| Trading bot SaaS platform | 16 to 24 weeks | Quoted on scope | Founders selling bots to other traders |

Two things decide the budget more than the strategy itself: how many venues you connect to, and how strict your risk and monitoring layer must be.

## 2. Reference architecture

Keep four parts apart: data, signal, risk and execution. The strategy should never be able to switch off the risk layer. If it can, one bug can disable the thing that protects your capital.

```mermaid
flowchart LR
  A[Market data feeds] --> B[Signal engine]
  B --> C{Risk gate}
  C -- approved --> D[Order execution]
  C -- blocked --> E[Alert to a human]
  D --> F[(Exchange or DEX)]
  F --> G[Reconciliation job]
  G --> C
  H[Kill switch] --> C
  H --> D
```

| Component | Job | Common tools |
|---|---|---|
| Market data | Prices, order books, funding rates | Exchange WebSocket feeds, historical candles in Parquet or TimescaleDB |
| Signal engine | Turns data into buy or sell intent | Python with pandas for research; Go, Rust or C++ when speed matters |
| Risk gate | Approves or blocks every order | A separate process with its own config |
| Execution | Places, amends and cancels orders | Exchange REST and WebSocket APIs, FIX where offered |
| Reconciliation | Checks your records against the venue | A scheduled job that compares positions and balances |
| Kill switch | Flattens or freezes everything | A command any operator can run, outside the strategy |

For connectivity, the open-source CCXT library (MIT licence) gives one interface to more than 100 exchanges. It is a good start for research and lower-frequency bots. Latency-sensitive strategies usually need direct connections.

## 3. Risk limits as config, not code

Put limits in a file the strategy reads but cannot change. Review it like a contract. This is a starting template:

```yaml
# risk.yaml: read-only for the strategy process
account:
  max_gross_exposure_usd: 50000
  max_daily_loss_usd: 1500        # stop trading for the day past this
  max_drawdown_pct: 8             # freeze and page a human past this
per_order:
  max_notional_usd: 5000
  max_slippage_bps: 15            # reject if expected fill is worse
  price_band_pct: 2               # reject orders far from mark price
rate_limits:
  max_orders_per_minute: 60
venues:
  stale_feed_seconds: 5           # no new orders on a stale feed
kill_switch:
  on_reconciliation_mismatch: true
  on_api_error_burst: 10          # errors within 60 seconds
```

The numbers are examples. Size them to your capital and your strategy.

## 4. Worked example: when a 0.30% spread pays nothing

A bot sees a coin at $100.00 on venue A and $100.30 on venue B. That looks like a 0.30% gain. Here is the same trade at $10,000 with honest costs:

| Line | Rate | Amount |
|---|---|---|
| Gross spread | 0.30% | +$30.00 |
| Taker fee, buy side | 0.10% | $10.00 |
| Taker fee, sell side | 0.10% | $10.00 |
| Slippage, both sides | 0.05% each | $10.00 |
| Net before transfers | 0.00% | $0.00 |

The trade breaks even before you pay to move funds back between venues. Add a withdrawal fee and it loses money. A backtest that ignores fees and slippage would have shown this as a winner. The fee rates here are illustrative: use your real fee tier and measured slippage.

Decision rule: only automate a spread that stays positive after fees, slippage and rebalancing, at the size you plan to trade.

## 5. API key rules

| Rule | Why |
|---|---|
| Trading keys never have withdrawal rights | A leaked key then cannot drain the account |
| Lock keys to your server IPs | A stolen key fails from anywhere else |
| Store keys in a managed key service, not in code | Repos and logs leak |
| One key per strategy and venue | You can revoke one without stopping all |
| Rotate on a schedule and after staff changes | Old keys are a quiet risk |

## 6. Go-live checklist

- [ ] Backtest uses your real fee tier, measured slippage and point-in-time data
- [ ] Strategy tested on data it was not tuned on (out of sample)
- [ ] Paper trading against live prices, with results close to the backtest
- [ ] Kill switch drill done, and timed
- [ ] Reconciliation job runs and alerts on any mismatch
- [ ] Alerts reach a person on a phone, not only a dashboard
- [ ] Capital goes live in small steps, with a written rule for each step up
- [ ] Runbook covers exchange outages, API changes and stuck orders

## 7. Build, buy or rent

| Option | Pick it when | Watch out for |
|---|---|---|
| Rent a hosted bot platform | You want a standard grid or DCA bot fast | You hand over API keys and cannot change the logic |
| Use an open-source framework | You have engineers and time | You own every bug and every outage |
| Commission a custom build | The strategy is your edge, or you plan a SaaS | Make sure you get the source code and no profit share |

## 8. Questions to ask a development team

1. How do you model fees, slippage and latency in backtests?
2. Is the risk layer a separate process the strategy cannot override?
3. Who holds the API keys during the build, and how?
4. What happens to open positions if the server goes down?
5. Do we own the source code, strategy logic and deploy scripts at handover?
6. Is there any performance fee or profit share? There should not be.
7. What does monthly support cover when an exchange changes its API?

## 9. What not to build

Do not build wash trading bots, fake volume tools or bots that front-run other users' pending transactions. These are market manipulation in most places. A serious team will turn this work down.

## Maintained by

Maintained by Pixel Web Solutions, an AI and custom software development company, UAE and India based, building software since 2012. For a build plan for your own strategy, see [crypto trading bot development by Pixel Web Solutions](https://www.pixelwebsolutions.com/crypto-trading-bot-development-company/?utm_source=github&utm_medium=parasite&utm_campaign=pixel-dec26&utm_content=day02-h).

## 10. License

Text in this repo is licensed under CC BY 4.0. Code samples are free to reuse. Pull requests that fix errors or add sources are welcome.
