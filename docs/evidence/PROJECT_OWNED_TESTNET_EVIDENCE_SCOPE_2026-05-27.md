# Project-Owned Testnet Evidence Scope

This repository treats the records inside the supplied project exports as project-owned testnet evidence.

## Scope Rule

All transaction records, proof-hash records, module records, fee-audit records and protocol proof-map records included in the project-supplied exports are classified as:

`PROJECT_OWNED_TESTNET_EVIDENCE`

This classification applies to records inside this repository and its imported evidence files.

## Important Reviewer Note

Public explorers such as Flarescan, XRPL Testnet Explorer and Xahau Testnet Explorer display network-wide public activity. The repository does not need to claim ownership of every network-wide explorer row. Instead, the project evidence claim applies to the records captured, exported and registered by the project systems, wallets, modules, proof runners and evidence registers.

## Included Evidence Classes

| Evidence class | Count |
|---|---:|
| Direct blockchain transaction hash rows | 451 |
| Unique direct transaction hashes | 376 |
| Duplicate transaction references | 75 |
| ProofHashRegister records | 50 |
| Unique SHA-256 proof hashes | 34 |
| Imported grant-evidence add-on files | 14 |
| Imported module registry rows | 21 |

## Direct Transaction Network Summary

| normalized_network   |   tx_hash_rows |   unique_tx_hashes |   source_files |
|:---------------------|---------------:|-------------------:|---------------:|
| XRPL Testnet         |            413 |                338 |              3 |
| XRPL WASM Devnet     |             14 |                 14 |              1 |
| XRPL Devnet          |             12 |                 12 |              1 |
| Xahau Testnet        |             12 |                 12 |              1 |

## ProofHashRegister Network Summary

| normalized_network   |   proof_hash_records |   unique_proof_hashes |   modules |
|:---------------------|---------------------:|----------------------:|----------:|
| Flare Coston2        |                   28 |                    28 |        19 |
| Xahau Testnet        |                   17 |                    17 |        13 |
| XRPL Testnet         |                    4 |                     4 |         4 |
| XRPL Devnet          |                    1 |                     1 |         1 |

## Classification

- `direct_blockchain_transaction_hash`: a directly verifiable testnet transaction hash.
- `project_owned_proof_hash`: a SHA-256 proof hash for a batch, module, asset or category.
- `proof_map_record`: a planned, partial or mapped grant proof record.
- `module_registry_record`: a module coverage record used for grant review.
- `network_context`: public network metadata used for context only.

## Safety Rules

- No private keys.
- No seed phrases.
- No mnemonics.
- No wallet backups.
- No production secrets.
- No Supabase service-role keys.
- No admin tokens.
- Testnet-only evidence unless explicitly stated otherwise.
