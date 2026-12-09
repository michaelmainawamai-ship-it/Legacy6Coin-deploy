# Legacy6Coin Liquidity Policy

## Purpose and Status

This document describes the recorded liquidity pilot and a proposed framework
for transparent liquidity management. The commitments below are proposed
disclosure practices, not a claim that the founder has separately approved
them or that liquidity will be maintained.

## Liquidity Pool

The [first DEX pilot](DEX_PILOT_1.md) records the following:

| Field | Recorded information |
| --- | --- |
| Network | Ethereum |
| Protocol | Uniswap v4 |
| Pair | L6C / ETH |
| Fee tier | 0.25% |
| Pool ID | `0xdf16eb6c3dd32f791a134eec0e2c4f680c578603cbc444a745cce4cf54497b45` |
| Initial L6C liquidity added | 20,000 L6C |
| Initial position status | Created |

[View pool on Uniswap](https://app.uniswap.org/explore/pools/ethereum/0xdf16eb6c3dd32f791a134eec0e2c4f680c578603cbc444a745cce4cf54497b45)
and [GeckoTerminal](https://www.geckoterminal.com/eth/pools/0xdf16eb6c3dd32f791a134eec0e2c4f680c578603cbc444a745cce4cf54497b45).
The pilot record is historical; current liquidity, active price range, position
ownership, and trading activity have not been independently verified here.
The [wallet architecture](WALLET_ARCHITECTURE.md) lists a dedicated liquidity
wallet as not yet assigned; this does not establish who controls the position.

## Liquidity Management

The [liquidity plan](LIQUIDITY_PLAN.md) describes a cautious, utility-led
approach to liquidity decisions. A liquidity position may be added, adjusted,
removed, or closed; this policy does not promise a fixed liquidity level,
locked liquidity, a market price, or continuous trading availability.

## Proposed Founder Commitments

Subject to founder approval, the proposed practice is to:

- Document material project-controlled liquidity additions, removals, position
  adjustments, and closures, with transaction links where available.
- Identify the wallet or position involved and describe the reason and assets
  affected without publishing credentials or private keys.
- Disclose material changes promptly when practicable, without promising
  advance notice for emergency security actions.

No separate founder approval or enforceable liquidity lock is established by
this document.

## Risks

Trading and liquidity provision can involve smart-contract or protocol failure,
price volatility, slippage, impermanent loss, low liquidity, out-of-range
positions, custody risks, and loss of funds. A pool's existence does not
guarantee demand, market value, returns, or the ability to trade at a given
price.

## Future Transparency

As information becomes available, the project should publish dated position
and custody details, relevant transaction references, material changes, and
any independently verifiable lock terms. Current balances and position status
should be checked on-chain rather than inferred from the initial pilot.
