# Module Grant Weight Matrix — Public Review Version

Last updated: 2026-06-07

This file presents each public evidence module to category, record count, status, optional flag and grant relevance weight. This public version is cleaned for Flare/Ripple review: no `AI-fix` labels, no source-code references, and no private automation details.

| # | Module | Category | Records | Status | Optional | Grant Weight |
|---:|---|---|---:|---|---|---:|
| 1 | Live Trading Bots | LIVE TRADING | 1,000 | PASSED | — | 95 |
| 2 | Live Orders | LIVE TRADING | 1,000 | PASSED | — | 90 |
| 3 | Live Positions | LIVE TRADING | 1,000 | PASSED | — | 80 |
| 4 | Bot Signals | LIVE TRADING | 2 | PASSED | — | 75 |
| 5 | Bot Configs | LIVE TRADING | 1,000 | PASSED | — | 70 |
| 6 | Flare DCA Bots | FLARE DCA | 1,000 | PASSED | — | 95 |
| 7 | DCA Orders | FLARE DCA | 38 | PASSED | — | 90 |
| 8 | DCA Bot Runs | FLARE DCA | 1,000 | PASSED | — | 85 |
| 9 | DCA Notifications | FLARE DCA | 2 | PASSED | — | 80 |
| 10 | Fee Collections | FEE AUDIT | 1,000 | PASSED | — | 98 |
| 11 | Fee Ledger Entries | FEE AUDIT | 1,000 | PASSED | — | 90 |
| 12 | Fee Wallets | FEE AUDIT | 1,000 | PASSED | — | 85 |
| 13 | Beta Test Logs | BETA MODES | 1,000 | PASSED | — | 80 |
| 14 | Beta Wallets | BETA MODES | 437 | PASSED | — | 75 |
| 15 | Beta Delegations | BETA MODES | 12 | PASSED | Yes | 75 |
| 16 | Admin Logs | DELEGATIONS | 1,000 | PASSED | — | 85 |
| 17 | Audit Logs | DELEGATIONS | 1,000 | PASSED | — | 90 |
| 18 | Transaction Evidence | EVIDENCE | 1,000 | PASSED | — | 95 |
| 19 | Oracle Health | ORACLE FTSO | 0 | PARTIAL_MAPPED | — | 85 |
| 20 | Vault Audit Logs | VAULT OPS | 16 | PASSED | Yes | 80 |
| 21 | Grant Proposals | EVIDENCE | 1 | PASSED | — | 90 |


## Category Summary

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


## Registry Summary

| Metric | Value |
|---|---:|
| Total modules | 21 |
| Passed modules | 20 |
| Partial/mapped modules | 1 |
| Optional modules | 2 |
| Total module records | 13,508 |
| Average grant weight | 85.14 |
| Highest grant weight | 98 |

## Interpretation

The registry shows a broad testnet evidence footprint across live trading, Flare DCA, fee audit, beta modes, delegation/audit, vault operations and evidence exports.

`Oracle Health` is marked `PARTIAL_MAPPED` in the public package because oracle/FDC/FTSO/FAssets documentation and proof maps are present, while deeper production oracle implementation and private automation remain outside the public no-source repository.
