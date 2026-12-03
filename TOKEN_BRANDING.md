# Legacy6Coin Branding

Official Symbol:
L6C

Official Sigil:
Legacy6Coin Flame Sigil

Contract:
0x9C857fEeF228157F8Ee2dCD4DDdbad116F5a6088

## Purpose

Prepare L6C for wallet, explorer, token list, and DEX branding.

## Logo location

The wallet-ready PNG is `assets/l6c-logo.png`. It is a byte-for-byte copy of
the official `assets/L6C-Sigil.png` asset, preserving the approved artwork.
Token metadata is in `TOKEN_METADATA.json`.

## PNG requirements

The published logo is a 768 × 768 RGB PNG. Keep the token-list image square,
clearly legible at small sizes, and use PNG or another format accepted by the
target wallet or listing. Do not alter the official sigil's artwork, colors, or
proportions. Confirm any platform-specific file-size and dimension limits
before submitting.

## Recommended future SVG version

`assets/L6C-Logo.svg` is the repository's existing vector identity asset.
For future wallet or listing submissions, verify that it faithfully represents
the official flame sigil and meets the destination's SVG requirements. A
standalone, sanitized SVG can provide crisp rendering at any size; keep the
approved source unchanged and document any separately prepared derivative.

## GitHub Pages hosting path

The repository asset path is `assets/l6c-logo.png`. On the project's GitHub
Pages site it is hosted at:

`https://michaelmainawamai-ship-it.github.io/Legacy6Coin-deploy/assets/l6c-logo.png`

`TOKEN_METADATA.json` uses the requested repository-root-relative URI
`/assets/l6c-logo.png`. When submitting metadata to an external service,
provide a publicly reachable URL appropriate to that service; the Pages URL
above includes the repository path.

## IPFS publication plan

Publish the approved PNG, existing SVG, and a versioned archive of the branding
source and documentation to IPFS. Retrieve each published item and verify it
against its locally recorded SHA-256 digest before recording its CID. Pin the
verified files with more than one provider where practical. Until upload and
retrieval verification are complete, no IPFS CID is claimed; track future
verified CIDs in `IPFS_PRESERVATION_PLAN.md`.
