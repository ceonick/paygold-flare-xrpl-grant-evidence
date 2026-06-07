# Unmapped and Non-Documented Testnet Transaction Coverage — 2026-05-27

The project admin/tester requested that transactions not previously written into narrative documentation must still be included in GitHub evidence.

This package therefore preserves all submitted source evidence and indexes it separately from the human-readable docs.

## Where Non-Documented Records Are Preserved

- Raw source upload archive: `evidence/source-uploads/`
- Direct transaction master index: `evidence/indexes/all-project-owned-direct-transactions-master-index-2026-05-27.csv`
- All-hash evidence master index: `evidence/indexes/all-project-owned-hash-evidence-master-index-2026-05-27.csv`
- Source evidence file inventory: `evidence/indexes/all-source-evidence-file-inventory-2026-05-27.csv`
- Master summary JSON: `evidence/indexes/all-project-owned-evidence-master-summary-2026-05-27.json`

## Coverage

All submitted records from the following sources are included:

- `all-networks-transactions-2026-05-25.csv` → 100 records, stored at `evidence/source-uploads/all-networks-transactions-2026-05-25.csv`
- `paygold-day1-testnet-evidence-2026-05-26.zip::transaction_evidence_register.csv` → 400 records, stored at `evidence/day1/2026-05-26/transaction_evidence_register.csv`
- `paygold-day1-testnet-evidence-2026-05-26.zip::fee_evidence_register.csv` → 100 records, stored at `evidence/day1/2026-05-26/fee_evidence_register.csv`
- `grant-evidence-2026-05-27.zip::github-ready/fassets-fxrp-proof-register.csv` → 4 records, stored at `evidence/imports/grant-evidence-2026-05-27/fassets-fxrp-proof-register.csv`
- `proof_register_1779885151263.zip::proof_hash_register.csv` → 50 records, stored at `evidence/hashes/proof_hash_register_public_safe_2026-05-27.csv`

## Review Guidance

Narrative Markdown documents summarize the evidence, but the CSV/JSON indexes are the authoritative full machine-readable record layer. If a transaction or proof record is not described in prose, it is still preserved through the source uploads and master indexes.
