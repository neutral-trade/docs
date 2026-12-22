---
description: >-
  A market-neutral strategy on real-world-asset perpetuals (US stocks, indices
  and commodities) curated by Atoma. Trades Lighter, Lighter on Robinhood Chain
  and trade[XYZ]. Listed on Neutral Marketplace.
---

# Atoma RWA

## Overview

Atoma RWA is a market-neutral strategy on real-world-asset (RWA) perpetual futures: US stocks, indices and commodities. It is curated by [Atoma](https://atoma.fi/). The strategy trades on Lighter, Lighter on Robinhood Chain and trade[XYZ].

The strategy holds the same market on two venues at once: long on one and short on the other, in equal size. Price moves of the underlying asset cancel out between the two legs, so the strategy has no directional exposure. Its returns come from differences between the venues, not from the direction of the market.

Atoma RWA is listed on [Neutral Marketplace](../). Marketplace strategies passed basic due diligence and have not yet been tested with Neutral Trade capital.

<table data-view="cards"><thead><tr><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><strong>DEPOSIT</strong></td><td><a href="https://www.neutral.trade/strategies/atoma-rwa">https://www.neutral.trade/strategies/atoma-rwa</a></td></tr></tbody></table>

_Live on Neutral Trade: Dec 2026_

_Past performance is not necessarily indicative of future results._

## Key Facts

| Item                | Detail                                                    |
| ------------------- | --------------------------------------------------------- |
| **Category**        | Market Neutral                                            |
| **Listing**         | Neutral Marketplace                                       |
| **Curator**         | Atoma                                                     |
| **Instruments**     | RWA perpetual futures: US stocks, indices and commodities |
| **Venues**          | Lighter, Lighter on Robinhood Chain, trade[XYZ]           |
| **Deposit asset**   | USDC on Solana                                            |
| **Minimum deposit** | 100 USDC                                                  |
| **Management fee**  | 1% per year                                               |
| **Performance fee** | 20% of profit above your high-water mark                  |
| **Withdrawal fee**  | 0.3%                                                      |
| **Redemptions**     | Weekly settlement (Friday)                                |

The vault's Terms view in the app shows the current terms. See [Fees + Redemption Period](../../../additional-info/fees-+-redemption-period.md).

## How it Works

**Pair the venues** — The strategy runs two venue pairs: Lighter × trade[XYZ], and Lighter on Robinhood Chain × trade[XYZ]. On each pair it holds the same RWA market long on one venue and short on the other.

**Size the legs equally** — The two legs are the same size, so a move in the price of the stock, index or commodity makes a gain on one leg and an equal loss on the other.

**Collect the difference** — The strategy takes the side of each pair that collects the funding-rate difference, and trades the price gap when one market's price moves apart between the two venues.

**Monitor and rebalance** — Margin on both legs is monitored around the clock. Capital is moved between venues to keep both legs funded.

### Yield Sources

* **Funding arbitrage.** The same stock or commodity perpetual pays a different funding rate on each venue. The strategy takes the side that collects the difference.
* **Cross-venue spread.** When the price of one market moves apart between two venues, the strategy enters at the gap and exits when the prices converge.
* **Venue points.** Open interest and volume on both legs earn Lighter and trade[XYZ] points for the vault, in addition to the realized yield. See [Points and Rewards](#points-and-rewards).

### Points and Rewards

The vault earns Lighter and trade[XYZ] points while it trades. The points belong to the depositors in the vault. When one of these protocols issues rewards for the points:

1. **Deposits are blocked.** New deposits stop during this period, so that new depositors do not dilute existing ones.
2. **A snapshot is taken.** It records the depositors in the vault and their shares.
3. **NAV increases.** The value of the rewards is added to the vault's NAV, so the share price goes up. Each depositor in the snapshot benefits in proportion to their share. There is nothing to claim.

Points have no fixed value, and rewards are not guaranteed.

### Venues

**Decentralized:** Lighter, Lighter on Robinhood Chain, and trade[XYZ] (RWA perpetual markets on Hyperliquid).

## Performance

The vault went live on Neutral Trade in December 2026. Its live results, and Atoma's own trading record from before launch, are shown on the [strategy page](https://www.neutral.trade/strategies/atoma-rwa). Atoma has traded the strategy with its own capital since July 2026. Neutral Trade has not audited that record.

## Risk Factors

**Venue risk** — Exposure to an exchange or smart-contract failure on Lighter, Lighter on Robinhood Chain or trade[XYZ] while it holds deployed capital.

**Mark-price dislocation** — RWA perpetuals keep trading when US stock markets are closed. Outside US trading hours, the mark price of the same market can move apart between venues for a time. This can reduce margin on one leg before the prices converge.

**Funding reversal** — The funding difference between venues can shrink, close or reverse. The strategy then earns less, or pays instead of receives.

**Leverage and liquidation risk** — Each leg is a perpetual futures position with its own margin. A sharp move can trigger liquidation of one leg before capital is moved to fund it.

**Points and airdrop risk** — Points have no fixed value. A venue can change its points program, and an airdrop may never happen. Any airdrop value is added to NAV only when it is received.

**Operational risk** — Execution depends on the trading system, venue APIs and bridges between chains being available.

**Short record** — Atoma started trading the strategy in July 2026, so its results are less certain.

### Risk Management

* **Equal-size legs** — Both legs of each pair are the same size, so the strategy holds no net directional position.
* **24/7 margin monitoring** — Margin on both legs is monitored around the clock.
* **Rebalancing** — Capital is moved between venues to keep both legs funded.
* **Capacity cap** — Vault deposits are capped at $1M.

## Custody & Security

The trading firm receives trading authority only. It cannot withdraw your deposit, and withdrawals go only to the wallet that deposited.

On-chain vault infrastructure, covering deposits, withdrawals and on-chain operations, operates under the Neutral Strategy Vaults standard multi-party approval framework. Full details: [Security](../../../neutral-strategy-vaults/security.md).

## Why Atoma?

Atoma runs market-neutral vaults on RWA perpetuals: stock, index and commodity perpetual markets. Its returns come from a proprietary quantitative, high-frequency trading engine that combines cross-venue spread trading with funding arbitrage. Every position is hedged. Website: [atoma.fi](https://atoma.fi/).

| Item          | Detail          |
| ------------- | --------------- |
| Founded       | 2026            |
| Track record  | Since July 2026 |
| Team          | 3               |
| Based in      | Global          |
| Estimated AUM | $0.5–1M         |

The team has three people, all with a computer science background. It includes a self-funded quant who built up and trades their own capital, and an engineer who previously worked at Capital.com.

_Products referenced are not intended for individuals in the United States, Mainland China, Hong Kong, sanctioned, or other restricted jurisdictions. This page is for informational purposes only and does not constitute an offer, solicitation, or recommendation to buy or sell any financial instrument. Digital-asset strategies involve significant risk, including possible loss of principal. See the_ [_Risk Warnings and Disclaimers Statement_](../../../legal/risk-warnings-and-disclaimers-statement.md)_._
