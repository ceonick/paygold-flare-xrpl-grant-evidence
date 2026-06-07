# Flare Grant and Ripple/XRPL Business Evidence Pack — Public No-Source Version

## Purpose

This package converts the submitted project testnet exports into a reviewable public GitHub evidence dossier for Flare grant review and Ripple/XRPL business conversations.

## Evidence positioning

The repository includes a public-safe master evidence index with:

- 451 direct blockchain transaction rows
- 376 unique direct blockchain transaction hashes
- 550 supporting payload/fee/proof hash rows
- 1001 total hash-bearing evidence rows
- Flare Coston2 ProofHashRegister coverage
- XRPL Testnet transaction execution evidence
- XRPL Devnet / XRPL WASM Devnet / Xahau Testnet coverage
- Fee audit evidence
- Bot/module evidence summaries
- FAssets/FXRP proof mapping
- Manifest and hash inventory records

## Public repository boundary

This public repository is evidence-only. It intentionally excludes production source code, private automation, private config scopes, raw source uploads, nested archives, wallet secrets and deployment logic.

## Recommended GitHub release title

`Public-Safe Project-Owned Testnet Evidence Pack — Flare, XRPL, Xahau and ProofHashRegister`

## Recommended commit message

`Fix public GitHub evidence indexes and no-source reviewer documentation`

## Recommended release tag

`v1.0.8-public-online-evidence-fix-2026-06-07`

## Reviewer route

1. Start with `README.md`.
2. Open `ONLINE_PUBLIC_README.md`.
3. Review `PROPRIETARY_IP_NOTICE.md` and `NO_SOURCE_CODE_INCLUDED.md`.
4. Open `docs/evidence/TECHNICAL_EVIDENCE_INDEX.md`.
5. Review `docs/evidence/ALL_PROJECT_OWNED_TESTNET_EVIDENCE_MASTER_INDEX_2026-05-27.md`.
6. Verify direct transaction rows in `evidence/indexes/all-project-owned-direct-transactions-master-index-2026-05-27.csv`.
7. Review supporting hashes in `evidence/indexes/all-project-owned-hash-evidence-master-index-2026-05-27.csv`.
8. Review extracted public-safe evidence under `evidence/day1/`, `evidence/csv/`, `evidence/hashes/`, `evidence/indexes/` and `evidence/imports/`.

No reviewer should expect `/scripts/`, `/config/` or `/evidence/source-uploads/` in this public no-source version.
