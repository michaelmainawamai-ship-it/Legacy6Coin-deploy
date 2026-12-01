# Documentation Consistency Report

Review date: 2026-12-01

## Files checked

- `README.md`, `DEPLOYMENT_HISTORY.md`, `MAINNET_DEPLOYMENT.md`,
  `WEBSITE_DEPLOYMENT.md`, `index.html`, and `styles.css`.
- Repository Markdown and HTML were surveyed for deployment and supply
  references, including `TOKENOMICS.md`, `MAINNET_LAUNCH_CHECKLIST.md`,
  `WALLET_ARCHITECTURE.md`, and the documents under `Legacy6Coin-Source/`.
  Historical V1 and V2 sections and deployment data were preserved.

## Values compared

The current mainnet records and landing page now use these supplied values:

| Field | Recorded value |
| --- | --- |
| Network | Ethereum Mainnet |
| Contract name | Legacy6CoinV2Optimized |
| Token | Legacy6Coin (L6C) |
| Contract address | `0x9C857fEeF228157F8Ee2dCD4DDdbad116F5a6088` |
| Deployment transaction | `0x5ec972e2f28d007d805f37c2cc819d4d2e947124284f8a7ec566b9f2429ddbba` |
| Owner | `0x21EC335039Bca45896f75741433FF869d8a1cB8c` |
| MAX_SUPPLY | 1,000,000 L6C |
| Current supply | 666,000 L6C |
| Owner balance at verification | 661,000 L6C |

Contract, token, and transaction explorer URLs use the corresponding Ethereum
Mainnet Etherscan paths. The Pages record and README use
https://michaelmainawamai-ship-it.github.io/Legacy6Coin-deploy/.
Supply and owner balance are recorded values, not live queries.

## Remaining conflicts

- The README's historical Sepolia entry lists a different creation transaction,
  creator, and date from the V1 entry in `DEPLOYMENT_HISTORY.md`. The V2 Release
  Candidate Report cites explorer evidence for the latter and identifies the
  earlier metadata as stale. Historical records were not changed.
- `MAINNET_LAUNCH_CHECKLIST.md` describes mainnet as a future readiness
  decision; the V2 ADR and Release Candidate Report also describe a separate
  pre-deployment decision. `TOKENOMICS.md` identifies its contract and network
  as Sepolia V2 and is an archive v1.0 document. These documents need clear
  historical scope to avoid being mistaken for the current mainnet status.
- The mainnet record describes 661,000 L6C in the owner wallet and five other
  witness wallets with 1,000 L6C each. The V2 design documents describe a
  660,000 L6C founder allocation and six witness allocations, with a possible
  founder/witness overlap. The numerical totals can agree, but the overlap for
  the recorded mainnet deployment is not independently established here.
- GitHub Pages reported a successful build for the site on 2026-12-01; public
  reachability could not be checked because DNS resolution failed in this
  environment. The supplied mainnet facts were compared with the documents,
  not independently verified against current on-chain state.

## Recommended fixes

- Independently verify the Sepolia creation details and reconcile the README
  and deployment metadata without rewriting the preserved historical sections.
- Label or update the launch checklist and V2 design records with their
  historical scope, and distinguish the archived Sepolia tokenomics from
  mainnet, after reviewing their intended use.
- Verify the mainnet allocation events and owner/witness overlap on-chain;
  clarify the allocation description if confirmed.
- Recheck the public Pages URL and on-chain supply and owner balance from a
  network with working DNS and explorer access.
