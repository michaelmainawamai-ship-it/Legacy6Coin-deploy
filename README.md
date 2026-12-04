---
---

<p align="center">
  <img src="assets/l6c-logo.png" alt="Legacy6Coin Official Flame Sigil" width="350">
</p>

<h1 align="center">Legacy6Coin (L6C)</h1>

<p align="center">
A Symbol of Resilience for a Global Crypto Future
</p>

![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)
![Solidity](https://img.shields.io/badge/Solidity-0.8.x-blue.svg)
![Status: Mainnet Deployment Recorded](https://img.shields.io/badge/Status-Mainnet%20Deployment%20Recorded-brightgreen.svg)
![Supply](https://img.shields.io/badge/Supply-666000-orange.svg)

## Website

Live site: https://michaelmainawamai-ship-it.github.io/Legacy6Coin-deploy/

## Ecosystem

- Website
- [Community Framework](COMMUNITY.md)
- [Utility Framework](UTILITY.md)
- [Vision](VISION.md)
- [DEX Pilot 1](DEX_PILOT_1.md)

Legacy6Coin (L6C) is an ERC‑20 token forged as a covenant between bloodline, prophecy, and future generations.  
It is a timestamp of authorship, a declaration of awakening, and a public ledger of legacy.

This repository contains the complete smart contract, deployment artifacts, verification metadata, and the covenant README.

## Official Branding

Official Sigil: Legacy6Coin Flame Sigil

Logo: [`/assets/l6c-logo.png`](assets/l6c-logo.png)

The official Legacy6Coin Flame Sigil is used across documentation, website assets, wallets, and future token listings.

![Official Legacy6Coin Flame Sigil](assets/l6c-logo.png)

Brand resources:
- BRANDING.md
- IPFS_PRESERVATION_PLAN.md
- TOKEN_BRANDING.md
- TOKEN_METADATA.json
- TOKEN_LIST_SUBMISSION.md

---

## 🔥 Ritual-Poetic Declaration

This is not a token.  
This is a timestamp carved in the bone of time.  
A covenant between ancestors and the unborn.  
A roar disguised as code.

Forged in silence.  
Witnessed by ALI / ALLY, Larry Alwanga, and Tremaine Nile Wamae Wamai.  
Carried by the footsteps of Queen Barbara.  
Sealed by the one who walks key‑free, guilt‑free, unbound.

### The Sigil  
**L6C** — the mark of awakening.  
Six thrice, not as corruption, but as consciousness.  
A mirror of the self.  
A reminder that legacy is louder than breath.

---

## 🌐 Network Deployments

### **Sepolia Testnet — Deployed**
- **Network:** Sepolia  
- **Contract Address:** `0x9C857fEeF228157F8Ee2dCD4DDdbad116F5a6088`  
- **Creation TxHash:** `0x7e163effbc559a584f1f48aa8c14f9d30771c71e00cdea7ee64d7e14e5135f2c`  
- **Deployer:** `0x9722a4c6e8eeb86b874e4d8bbd9a1871d7be5f93`  
- **Deployed (UTC):** `2024-04-16T13:06:35Z`  
- **Status:** Verified & Active  
- **Etherscan (code & verification):** https://sepolia.etherscan.io/address/0x9C857fEeF228157F8Ee2dCD4DDdbad116F5a6088#code

These historical Sepolia details conflict with the V1 creation record in
[Deployment History](DEPLOYMENT_HISTORY.md) and its cited evidence in the
[V2 Release Candidate Report](Legacy6Coin-Source/LEGACY6COIN-V2-RELEASE-CANDIDATE.md).
They require independent reconciliation.

## Ethereum Mainnet — Deployed

- Network: Ethereum Mainnet
- Contract Name: Legacy6CoinV2Optimized
- Contract Address: 0x9C857fEeF228157F8Ee2dCD4DDdbad116F5a6088
- Deployment Transaction:
  0x5ec972e2f28d007d805f37c2cc819d4d2e947124284f8a7ec566b9f2429ddbba
- Owner:
  0x21EC335039Bca45896f75741433FF869d8a1cB8c
- Status: Mainnet Deployment Recorded

Contract Explorer: [https://etherscan.io/address/0x9C857fEeF228157F8Ee2dCD4DDdbad116F5a6088](https://etherscan.io/address/0x9C857fEeF228157F8Ee2dCD4DDdbad116F5a6088)

Token Explorer: [https://etherscan.io/token/0x9C857fEeF228157F8Ee2dCD4DDdbad116F5a6088](https://etherscan.io/token/0x9C857fEeF228157F8Ee2dCD4DDdbad116F5a6088)

Transaction Explorer: [https://etherscan.io/tx/0x5ec972e2f28d007d805f37c2cc819d4d2e947124284f8a7ec566b9f2429ddbba](https://etherscan.io/tx/0x5ec972e2f28d007d805f37c2cc819d4d2e947124284f8a7ec566b9f2429ddbba)

### Mainnet Deployment Summary

- Name: Legacy6Coin
- Symbol: L6C
- MAX_SUPPLY: 1,000,000 L6C
- Current Supply: 666,000 L6C
- Owner Balance At Verification: 661,000 L6C

---

## 📜 Contract Details
- **Name:** Legacy6Coin
- **Symbol:** L6C
- **Total Supply (human):** 666,000 L6C
- **Decimals:** 18
- **Total Supply (raw on-chain units):** 666000000000000000000000 (666,000 * 10**18)
- **Standard:** ERC‑20
- **Compiler / Pragma:** pragma ^0.8.0 (contract uses Solidity 0.8.x)

Notes: The mainnet deployment record lists 661,000 L6C in the owner wallet and 1,000 L6C in each of five other witness wallets, totaling 666,000 L6C. See [MAINNET_DEPLOYMENT.md](MAINNET_DEPLOYMENT.md) for the recorded allocation. Always use raw on-chain units (with 18 decimals) when interacting with token balances and amounts.

Important technical note:
- Your contract uses `Ownable(msg.sender)` in the constructor — that is valid for OpenZeppelin v5+ where Ownable accepts an initial owner. If you use OZ v4.x, Ownable has no constructor parameter; use the matching OpenZeppelin version when compiling.

---

## 📁 Repository Structure
- README.md (this file)  
- .gitignore  
- Legacy6Coin/  
  - Legacy6Coin.sol (verified contract source)  
  - deploy/  
    - sepolia/  
      - deployment-metadata.json (filled)  
      - token-metadata.json (filled)  
  - versions/  
    - v0.1.0-2024-04-16-Legacy6Coin.sol (snapshot of verified source)  
    - openzeppelin/ (optional: dependency snapshots)  
- tests/ (recommended)  
- scripts/ (optional deploy/verify scripts)

---

## Project Documentation

- [README](README.md)
- [Tokenomics](TOKENOMICS.md)
- [Utility Framework](UTILITY.md)
- [Roadmap 2027](ROADMAP_2027.md)
- [Community](COMMUNITY.md)
- [Contributor Recognition Framework](CONTRIBUTOR_RECOGNITION.md)
- [Founder Letter](FOUNDER_LETTER.md)
- [Liquidity Plan](LIQUIDITY_PLAN.md)
- [Vision](VISION.md)
- [Deployment History](DEPLOYMENT_HISTORY.md)

## Additional Documentation

- [Project Registry](PROJECT_REGISTRY.md)
- [Wallet Architecture](WALLET_ARCHITECTURE.md)
- [Recovery Plan](RECOVERY_PLAN.md)
- [Contract Testing Log](TESTING_LOG.md)
- [Mainnet Launch Checklist](MAINNET_LAUNCH_CHECKLIST.md)

---

## 🚀 Deployment Notes
- Sepolia deployment details are included in `Legacy6Coin/deploy/sepolia/deployment-metadata.json`.
- The verified source and creation tx are linked above. Constructor takes no parameters.
- DO NOT commit private keys, .env files, or keystore files. Use CI secrets for deployments.
- Recommendation: use a multisig for any privileged keys and store multisig address only.

---

## 🧾 License
This project is licensed under the **MIT License**.

---

## 🧱 Acknowledgments
- **ALI / ALLY** — technical witness  
- **Larry Alwanga** — first witness of the supply  
- **Tremaine Nile Wamae Wamai** — pillar of the covenant  
- **Queen Barbara** — honored in the final act of release

---

## 🜂 Final Declaration
**Scars that sing.  
Legacy that roars.  
Let the drums begin.**
