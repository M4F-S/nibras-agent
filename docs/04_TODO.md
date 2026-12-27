# 04 — NIBRAS Strict To-Do List (Colleague 2 · Re-Baselined S2)

**Rule:** Execute test-first via PRs per [`05_SPRINT_BRIEF.md`](05_SPRINT_BRIEF.md). Never mark `[x]` without recorded test proof.

- [ ] **`TODO-2.3a` (P0 · Gate G1, 3 Jan)** Encrypt 100% of PII columns across all 7 structured tables in `src/memory/vault.rs` (`family_identities`, `passports`, `emirates_ids`, `ejari_contracts`, `title_deeds`, `khda_profiles`, `dewa_premises`) with AES-256-GCM + HKDF per-column subkeys + keyed HMAC blind indexes (verify zero plaintext IDs in raw `.db` bytes).
- [ ] **`TODO-2.3b` (P0 · Gate G1, 3 Jan)** Replace circular filename-hashing `--verify-doc` stub in `src/main.rs:487-505` with real **Ed25519** (`ed25519-dalek`) file-content signing & verification; unify Rust (`fademem.rs`) and C99 (`nibras_arabic_fademem_adapter.c`) `FadeMem` decay & 3-factor CFI formulas to `1e-9` parity.
- [ ] **`TODO-2.4a` (Gate G2, 10 Jan)** Expose `nibras serve --host 127.0.0.1 --port 18093` (prod `8093`) + `--json` CLI implementing Contract `v1.1` and mandatory **Quote-Then-Compute** (`tests/qtc_conformance`).
- [ ] **`TODO-2.4b` (Gate G3, 18 Jan)** Implement **Bi-Temporal "Timeline" Memory** (`valid_from`, `valid_to`, `ingested_at`, `superseded_by`) wired to `Gomaa` (`~/.gomaa/gomaa.db` HippoRAG 2 + SQLite FTS5 hybrid recall) so changed facts archive into history without contradiction.
- [ ] **`TODO-2.4c` (Gate G3, 18 Jan)** Upgrade `src/civic/ejari.rs` + SQLite → C99/`.wasm` civic codegen with **bilingual Arabic/English Dubai Rental Dispute Center (RDC) legal objection pack generator** citing Law 26/2007 Art. 14 (90-day notice) & Decree 43/2013.
- [ ] **`TODO-2.4d` (Gate G4, 24 Jan)** Run 30-case Nibras evaluation suite (10 civic calculations, 10 temporal fact-update scenarios, 10 PDPL encryption/signature checks) on UM790 Pro with raw logs; pass `cargo test` & Linux `gcc:13 make test` for Lead review.
