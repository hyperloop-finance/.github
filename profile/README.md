# Hyperloop Finance

**Fixed-rate credit for Bitcoin holders, without interim liquidation.**

[Launch app](https://app.hyperloop-fi.xyz/markets) · [Smart contracts](https://github.com/hyperloop-finance/awakening-contracts) · [Whitepaper](https://github.com/hyperloop-finance/awakening-whitepaper/blob/main/Whitepaper.pdf) · [Website](https://www.hyperloop-fi.xyz/) · [X](https://x.com/hyperloop_fi_)

A treasury that borrows for 90 days needs to know what it owes on day 90. In a typical margin loan, a price drop on day 30 can force a sale even if Bitcoin recovers before the loan comes due.

**Awakening** pairs each loan with a put option that expires at the loan’s maturity. The borrower can keep the position open through price swings. The put is designed to cover a shortfall if the collateral is worth less than the protected amount at maturity.

## Try Awakening

| Network | Chain ID | Testnet app |
| --- | ---: | --- |
| Arbitrum Sepolia | 421614 | [Open markets](https://app.hyperloop-fi.xyz/markets) |
| Robinhood Chain Testnet | 46630 | [Open markets](https://app.hyperloop-fi.xyz/robinhood/markets) |

Start with the faucet, sign a borrow or lend offer, then follow a fill from escrow through option attribution to your position. A signed offer alone does not move funds.

> **Testnet only.** The app uses test assets and simulated put protection. Deribit quotes may inform a simulation. No exchange option is purchased and no real funds are protected. The protocol has not been independently audited or deployed to mainnet.

## How a loan works

1. **Agree on terms.** Borrowers and lenders sign offers for a fixed maturity. The fill determines the proceeds and the amount due.
2. **Match protection.** The contracts hold the funds and collateral while a keeper submits the option terms. A Put Attribution Token (PAT) links those terms to the loan.
3. **Settle at maturity.** The borrower can repay to recover collateral. If debt remains unpaid, the settlement process accounts for collateral and any funded option proceeds.

Awakening builds on [Morpho Midnight](https://github.com/morpho-org/midnight) and adds per-loan collateral and option attribution.

## Explore the work

| Project | What to look at | Stage |
| --- | --- | --- |
| [Awakening Contracts](https://github.com/hyperloop-finance/awakening-contracts) | Solidity implementation, tests and deployment addresses | Dual testnet |
| [Awakening Whitepaper](https://github.com/hyperloop-finance/awakening-whitepaper) | Payoff model, worked examples and settlement assumptions | Technical paper |
| [Option Market](https://github.com/hyperloop-finance/option-market) | How Uniswap v3 liquidity providers could underwrite term puts | Research |
| [X Chain](https://github.com/hyperloop-finance/x-chain) | Proposed Ethereum L2 for lending and derivatives settlement | Design proposal |

Hong Kong · [deal@hyperloop-fi.xyz](mailto:deal@hyperloop-fi.xyz) · [Brand assets](https://github.com/hyperloop-finance/brand-assets)
