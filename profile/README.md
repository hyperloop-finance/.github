# Hyperloop Finance

**The Universal Option Layer for loans, spots and perps.**

[Try Awakening](https://app.hyperloop-fi.xyz/markets) · [Contracts](https://github.com/hyperloop-finance/awakening-contracts) · [Whitepaper](https://github.com/hyperloop-finance/awakening-whitepaper/blob/main/Whitepaper.pdf) · [Website](https://www.hyperloop-fi.xyz/) · [X](https://x.com/hyperloop_fi_)

Hyperloop is building infrastructure that lets borrowers, asset holders and traders add option protection directly to their positions. We’re starting with Bitcoin-backed loans.

## What options make possible

| Market | Use case |
| --- | --- |
| **Loans** | Borrow against BTC without a price drop forcing a sale before maturity. |
| **Spot** | Set a floor on the value of a holding at expiry while retaining upside. |
| **Perps** | Buy a put to hedge a long position or a call to hedge a short position. |

## Product roadmap

### 01 · Awakening — Non-liquidative lending

**On testnet.** Our first product pairs each fixed-rate loan with a put that expires when the loan comes due. The put is designed to cover a collateral shortfall at maturity, so borrowers can ride out price swings and keep the upside.

[Arbitrum Sepolia ↗](https://app.hyperloop-fi.xyz/markets) · [Robinhood Chain Testnet ↗](https://app.hyperloop-fi.xyz/robinhood/markets)

> Both testnets use test assets and simulated puts. No exchange options are purchased. Awakening has not been independently audited or deployed to mainnet.

### 02 · On-chain collar loans

**Planned.** Borrowers could sell a call against their BTC to help pay for the protective put. The call strike sets the trade-off. A lower strike generally earns a larger premium but caps the borrower’s gains sooner.

[Collar mechanics and examples](https://github.com/hyperloop-finance/awakening-whitepaper#extensions-zero-coupon-and-collared-products)

### 03 · Hyperloop Option Market

**Research.** Every Awakening loan needs a put. A collar also needs a buyer for the call. We plan to build our own market to match these orders, then open it to spot holders and perps traders.

Our first design lets **Uniswap v3 LPs** commit capital to write puts and earn premiums. We are also exploring how **Aave suppliers** and **Hyperliquid liquidity providers** could participate.

[Option Market research](https://github.com/hyperloop-finance/option-market)

### 04 · Hyperloop X Chain

**Proposed.** A dedicated Ethereum L2 built with Arbitrum technology would let loans, options, spot trades and perpetuals settle on the same chain. The design includes research into **post-quantum signatures** for accounts and signed orders.

[X Chain design and post-quantum roadmap](https://github.com/hyperloop-finance/x-chain#post-quantum-security)

---

Hong Kong · [deal@hyperloop-fi.xyz](mailto:deal@hyperloop-fi.xyz) · [Brand assets](https://github.com/hyperloop-finance/brand-assets)
