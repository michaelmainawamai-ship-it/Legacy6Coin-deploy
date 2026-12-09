# Legacy6Coin Circulating Supply

## Purpose

This document distinguishes the recorded token supply from an independently
verified circulating supply. Amounts below are deployment-record snapshots,
not live balances.

## Supply Definitions

| Measure | Recorded amount | Meaning |
| --- | --- | --- |
| Maximum supply | 1,000,000 L6C | Recorded `MAX_SUPPLY` limit. |
| Minted supply | 666,000 L6C | `totalSupply` recorded at deployment verification. |
| Circulating supply | Not independently established | A circulating figure requires a documented methodology and current balances. |

See [Mainnet Deployment](MAINNET_DEPLOYMENT.md) for the recorded values and
[Tokenomics](TOKENOMICS.md) for the supply model. The recorded `totalSupply`
is not automatically the circulating supply and may change through issuance
or burns.

## Team-Controlled and Treasury Wallets

The deployment record reports **661,000 L6C** in the founder/owner wallet at
verification, not a current balance. The treasury wallet's L6C balance and
other potentially project-controlled holdings have not been established here.
See [Team Wallet Disclosure](TEAM_WALLET_DISCLOSURE.md) for addresses and
roles.

## Locked Wallets

No locked wallet or lock arrangement is established by the records reviewed
for this document. This is not a confirmation that none exist. Any lock should
be documented with its address, balance, terms, unlock conditions, and
independently verifiable evidence.

## Circulating Supply Methodology

Before publishing a circulating amount, establish which holdings are excluded
(for example, verified locked or project-controlled holdings), identify the
relevant addresses and lock terms, and obtain balances at a stated block and
time. Avoid double-counting overlapping categories, disclose the calculation,
and refresh it as balances or classifications change. No circulating figure
is asserted until this work is completed.

## Unissued Capacity

At deployment verification, the recorded 1,000,000 L6C maximum and 666,000
L6C minted supply imply **334,000 L6C** of unissued capacity. The deployment
record states that no burn operations were performed immediately after
deployment. This difference is unissued capacity at that recorded point, not
burned supply.

Burns reduce outstanding `totalSupply`; the project's documented lifetime
issuance policy says burns do not restore minting capacity. If burns or
additional minting occur, use the applicable cumulative issuance data rather
than assuming maximum supply minus current `totalSupply` is unissued capacity.
