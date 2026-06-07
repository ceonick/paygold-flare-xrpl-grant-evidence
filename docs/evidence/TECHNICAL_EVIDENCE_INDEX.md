# Technical Evidence Index

Last updated: 2026-06-07

This is the primary index for reviewers. It maps every public-safe proof layer to its evidence files, current status and reviewer route. This version is cleaned for the public no-source GitHub repository and does not reference private scripts, private config scopes or raw source uploads.

## 1. Master evidence summary

| Evidence area | Count |
|---|---:|
| Direct blockchain transaction rows | **451** |
| Unique direct blockchain transaction hashes | **376** |
| Supporting payload/fee/proof hash rows | **550** |
| All hash-bearing evidence rows | **1001** |
| Unique hash values across all evidence | **835** |
| ProofHashRegister records | **50** |
| Unique SHA-256 proof hashes | **34** |

## 2. Primary machine-readable indexes

| Evidence index | Path | Purpose |
|---|---|---|
| Direct TX master index | `evidence/indexes/all-project-owned-direct-transactions-master-index-2026-05-27.csv` | Direct blockchain TX-hash rows |
| Hash evidence master index | `evidence/indexes/all-project-owned-hash-evidence-master-index-2026-05-27.csv` | Supporting payload, fee and proof hashes |
| Master summary | `evidence/indexes/all-project-owned-evidence-master-summary-2026-05-27.json` | Machine-readable summary |
| Direct network summary | `evidence/indexes/all-project-owned-direct-transaction-network-summary-2026-05-27.csv` | Per-network TX counts |
| Hash type summary | `evidence/indexes/all-project-owned-hash-type-summary-2026-05-27.csv` | Per-hash-type counts |

## 3. Proof layer summary

| Proof layer | Records / hashes | Public status | Evidence location |
|---|---:|---|---|
| Day-1 XRPL Testnet evidence | 400 records / 325 unique hashes | Verified | `evidence/day1/2026-05-26/` |
| Day-1 fee evidence | 100 rows | Verified | `evidence/day1/2026-05-26/fee_evidence_register.csv` |
| Day-1 audit records | 772 records | Exported | `evidence/day1/2026-05-26/audit_full_report.csv` |
| Module grant weight matrix | 21 modules / 13,508 records | Public-cleaned | `evidence/day1/2026-05-26/MODULE_GRANT_WEIGHT_MATRIX_2026-05-26.csv` |
| Extended multi-network evidence | 100 records / 50 unique hashes | Verified | `evidence/csv/all-networks-transactions-2026-05-25.csv` |
| XRPL Testnet | 24 extended records + 400 Day-1 records | Verified | `docs/evidence/XRPL_TESTNET_PROOF.md` |
| XRPL Devnet | 24 records | Verified in extended CSV | `modules/xrpl-devnet-proof-engine/` |
| XRPL WASM Devnet | 28 records | Verified in extended CSV | `modules/xrpl-wasm-devnet-proof-engine/` |
| Xahau Testnet | 24 records + proof-hash coverage | Verified / proof-hash supported | `modules/xahau-testnet-proof-engine/` |
| Flare Coston2 | 28 ProofHashRegister records + proof/capture docs | Flare-side proof evidence included | `docs/evidence/COSTON2_PROJECT_OWNED_EVIDENCE_CLASSIFICATION_2026-05-27.md` |
| Flare Coston | Public proof/capture docs | Prepared / protocol-level mapping | `docs/evidence/COSTON_CAPTURE_LAYER.md` |
| FDC / FTSO | Proof-map and grant integration docs | Mapped / partial | `docs/evidence/FDC_PROOF_MAP.md`, `docs/evidence/FTSO_V2_PROOF_MAP.md` |
| FAssets / FXRP | Proof-map and public-safe register summaries | Mapped / partial | `docs/evidence/FASSETS_EXTENDED_PROOF_MAP.md` |

## 4. Extended multi-network transaction breakdown

| Network | Payment | AccountSet Memo | AccountInfo Proof | Connection Proof | Total |
|---|---:|---:|---:|---:|---:|
| XRPL Devnet | 6 | 6 | 6 | 6 | 24 |
| XRPL Testnet | 6 | 6 | 6 | 6 | 24 |
| XRPL WASM Devnet | 7 | 7 | 7 | 7 | 28 |
| Xahau Testnet | 6 | 6 | 6 | 6 | 24 |

Total extended evidence records: **100**. Records with transaction hash: **50**. Unique transaction hashes: **50**. Total fee in extended multi-network CSV: **0.000600**.

## 5. Day-1 XRPL Testnet evidence

| Metric | Value |
|---|---:|
| Total records | 400 |
| `tesSUCCESS` records | 400 |
| Verified final status | 400 |
| Explorer-linked records | 400 |
| Hash records | 400 |
| Unique transaction hashes | 325 |
| Duplicate hash rows | 75 |
| Total XRP amount in register | 1210.670220 XRP |
| Total fee | 0.004800 XRP |

## 6. Module grant matrix by category

| Category | Records |
|---|---:|
| BETA MODES | 1,449 |
| DELEGATIONS | 2,000 |
| EVIDENCE | 1,001 |
| FEE AUDIT | 3,000 |
| FLARE DCA | 2,040 |
| LIVE TRADING | 4,002 |
| ORACLE FTSO | 0 |
| VAULT OPS | 16 |

## 7. Public no-source boundary

This public repository intentionally excludes private scripts, private config scopes, raw source uploads, production source code and internal automation. The public evidence is provided through normalized CSV/JSON indexes, hash inventories, module summaries and reviewer documentation.

Private implementation, automation, wallet/config setup and production source code must remain in private repositories or a controlled due-diligence data room.
