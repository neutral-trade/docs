---
description: >-
  HFT Market Making is a high-frequency market-making strategy on Binance ETH,
  BTC, DOGE and PEPE perpetual futures, curated by AdverseGuard Alpha. USDC
  deposits on Solana with weekly redemptions.
---

# HFT Market Making

## Overview

HFT Market Making is a high-frequency market-making strategy on four USDⓈ-M perpetual futures on Binance: ETH, BTC, DOGE and PEPE. It reads the order book in real time and updates its buy and sell quotes many times a second, instead of holding a view for minutes or hours.

Order-flow signals (who is buying, who is selling, and how the queue changes) let it quote closer to the live price, and step aside when the market is about to move against it. Speed is the edge: it can provide liquidity when slower participants cannot, capture small spreads many times over, and keep inventory small so that a single price swing does not become a large position.

{% hint style="success" %}
**December 2026: DOGE and PEPE added.** The strategy now also makes markets in DOGE and PEPE perpetual futures, next to ETH and BTC. Four order books give the strategy more room to put capital to work at the same quoting style, which raises its capacity.
{% endhint %}

{% hint style="info" %}
**November 2026: BTCUSDT added, vault cap raised to $1M.** The strategy now also makes markets in BTCUSDT perpetual futures, next to ETHUSDT. BTCUSDT is the most liquid perpetual contract on Binance, so a second order book gives the strategy room to put more capital to work at the same quoting style. That extra capacity is why the vault cap went from $500K to $1M.
{% endhint %}

<table data-view="cards"><thead><tr><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><strong>DEPOSIT</strong></td><td><a href="https://www.neutral.trade/strategies/hft-market-making">https://www.neutral.trade/strategies/hft-market-making</a></td></tr></tbody></table>

## Key Facts

| Item                | Detail                                                  |
| ------------------- | ------------------------------------------------------- |
| **Category**        | Market Neutral                                          |
| **Curator**         | AdverseGuard Alpha                                      |
| **Instruments**     | ETH, BTC, DOGE and PEPE USDⓈ-M perpetual futures        |
| **Venue**           | Binance, market maker program tier MM1                  |
| **Vault cap**       | $1M (raised from $500K in November 2026)                |
| **Deposit asset**   | USDC on Solana                                          |
| **Management fee**  | 1% per year                                             |
| **Performance fee** | 50% of profit above your high-water mark                |
| **Withdrawal fee**  | 0.3%                                                    |
| **Redemptions**     | Once weekly, on Friday                                  |

The vault's Details view in the app shows the current terms, including the minimum deposit. See Fees + Redemption Period.

## How It Works

**Order-book signals.** The system watches its four Binance order books (ETH, BTC, DOGE and PEPE) tick by tick. Short-horizon signals from order flow and queue changes estimate where the price is about to go in the next moments.

**Quoting.** The strategy places bids and asks around that short-term fair price, not around the current mid-price. It re-prices its quotes many times a second as the book changes.

**Stepping aside.** When the signals show that a fast move is starting against its quotes, the strategy pulls or widens them. This reduces adverse selection: being filled just before the price moves the wrong way.

**Inventory control.** Positions are kept small and turned over quickly, so the strategy earns from many small trades instead of from holding a market view.

**Four order books.** The strategy quotes ETH, BTC, DOGE and PEPE, each in its own order book. BTC was added in November 2026, and DOGE and PEPE in December 2026, to increase capacity.

#### Venues

**Centralized:** Binance. The strategy trades on Binance's market maker program at tier MM1, which pays a rebate on maker fills.

### Yield Sources

* Bid-ask spread capture
* Maker rebates (Binance MM1 tier)
* Short-term order-flow and queue signals

## Track Record

The figures below are firm-reported for the strategy's first 87 days of trading, 1 August to 26 October 2026, gross of fees. They come from AdverseGuard Alpha's own daily record. They are not vault results. They cover the ETHUSDT sub-strategy only, because BTC was added in November 2026 and DOGE and PEPE in December 2026. The vault opened on Neutral Trade on 23 October 2026; its own results are on the vault page.

| Metric                | Strategy |
| --------------------- | -------- |
| Cumulative return     | 63.77%   |
| Sharpe ratio          | 6.47     |
| Sortino ratio         | 14.27    |
| Max drawdown          | -7.24%   |
| Annualized volatility | 32.90%   |
| Positive days         | 53 of 87 |
| Best day              | 6.55%    |
| Worst day             | -3.35%   |

| Month                  | Return |
| ---------------------- | ------ |
| August 2026            | 27.73% |
| September 2026         | 18.06% |
| October 2026 (1 to 26) | 8.61%  |

Cumulative return, monthly returns and max drawdown compound the daily returns. The largest drawdown ran from 19 to 24 October 2026. Sharpe and Sortino ratios use daily returns, annualized over 365 days with a zero risk-free rate.

## Risk Management

**Trading system controls.** Risk limits run inside the trading application. They monitor position size and exposure in real time and cut quoting or reduce positions when limits are reached.

**Adverse-selection detection.** The same signals that set quotes also detect fast directional moves. When they trigger, quoting is scaled back or paused until conditions normalise.

**Small inventory.** The strategy aims to hold small positions for short periods, which limits how much a single price swing can cost.

## Custody & Security

Depositor capital never leaves institutional custody. Funds are mirrored into a dedicated execution-only sub-account that the curator trades, but cannot withdraw to any external address.

| Layer            | Detail                                                                      |
| ---------------- | --------------------------------------------------------------------------- |
| Custody          | Ceffu (MirrorX) — Binance                                                   |
| Execution venue  | Binance                                                                     |
| Vault accounting | Fully on-chain: NAV, share mint/burn, high-water marks, fee accrual         |
| Blockchain       | Solana                                                                      |
| Vault program    | NT Bundle V1, audited by Halborn, Quantstamp, Offside Labs, and Adevar Labs |

Full details: Security.

## Risk Factors

* **Inventory risk.** The strategy aims to stay close to flat, but it holds short-lived ETH, BTC, DOGE and PEPE positions between fills. A sharp, fast move in any of them can cause a loss before the position is closed.
* **Speed and infrastructure risk.** The edge depends on low latency and system uptime. Outages, exchange incidents, or faster competitors can reduce or reverse returns.
* **Fee-tier dependency.** Returns include maker rebates from the Binance MM1 tier. A change to the tier or to Binance's fee schedule changes the return.
* **Single venue, correlated instruments.** All trading is on one venue (Binance), in four contracts (ETH, BTC, DOGE and PEPE). They usually move together, and DOGE and PEPE swing more than ETH and BTC, so the added contracts add capacity but do not remove exposure to a broad crypto move.
* **No guarantee of returns.** Past drawdown levels do not limit future losses.

The [Risk Overview](../../risk-overview/) covers these risks in more detail.

## Why AdverseGuard Alpha?

AdverseGuard Alpha operates at the intersection of traditional finance and digital assets, deploying a multi-strategy quantitative framework across global markets. It also curates Mid-frequency Market Making and CTA - Momentum LongShort on Neutral Trade.

The team has deep roots in high-frequency trading, asset management, and exchange infrastructure, with decades of combined institutional experience from firms including Tower Research, Citadel, Susquehanna (SIG), Kronos Research, Point72, State Street, RBC, and J.P. Morgan.

{% hint style="info" %}
AdverseGuard Alpha is an alias. We've excluded the curator's full name to mitigate alpha leaking. Neutral Trade has completed thorough due diligence on the team and its strategy.
{% endhint %}

_Products referenced are not intended for individuals in the United States, Mainland China, Hong Kong, sanctioned, or other restricted jurisdictions. This page is for informational purposes only and does not constitute an offer, solicitation, or recommendation to buy or sell any financial instrument. Digital-asset strategies involve significant risk, including possible loss of principal. See the_ _Risk Warnings and Disclaimers Statement._
