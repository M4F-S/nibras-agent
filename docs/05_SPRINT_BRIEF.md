# 05 — NIBRAS Sprint Brief (S2: 27 Dec 2026 → 29 Jan 2027)

**Owner:** Colleague 2 · **Reviewer:** Mohamed Fathy · **Track:** Best Personal AI Agent
**Read first:** `docs/01..04`, plus `Dubai/docs/team/00_START_HERE.md` and `Dubai/docs/02_ARCHITECTURE_AND_CONTRACT.md` (Contract v1.1, §5 Quote-Then-Compute).

## Where Nibras Stands
**Strong:** six Dubai civic calculators (Ejari with the Art. 14 90-day notice check, DEWA, RTA/Salik, KHDA, Golden Visa), a fast C99 Arabic normalizer, and the distinctive FadeMem memory-decay idea.
**Blocking:** plaintext personal IDs on disk (a PDPL problem), a fake UAE Pass check, memory that contradicts itself when facts change, and no daemon yet. No code commits since 8 Nov, so this sprint is about momentum.

## Sprint A — P0 Privacy & Integrity (Gate G1, Sat 3 Jan) — write each test FIRST
1. **Plaintext PII in structured vault tables** — `src/memory/vault.rs` (≈ lines 805-1100): `family_identities`, `passports`, `emirates_ids`, `ejari_contracts`, `title_deeds`, `khda_profiles`, `dewa_premises` store raw IDs and names with unkeyed SHA-256.
   - Fix: encrypt every PII column with AES-256-GCM (the `aes-gcm` crate is already a dependency) under a key derived via HKDF from the vault master key, with a unique nonce per value. For lookups, store a **keyed** HMAC "blind index" instead of plain SHA-256.
   - Tests: open the SQLite file raw → no Emirates ID/passport pattern found (`784-\d{4}-\d{7}-\d`); round-trip decrypt works; wrong key → error.
2. **Circular UAE Pass stub** — `src/main.rs:487-505` hashes the *filename*, signs it with a hardcoded string, and verifies its own signature.
   - Fix: read the file bytes, sign with **Ed25519** (`ed25519-dalek`) using a locally generated keypair, verify against the public key, and label it honestly as a "local document signature". Real UAE Pass needs official onboarding, so say so in the README.
   - Tests: a modified file → verification fails; a different key → fails.
3. **One FadeMem formula** — Rust `fademem.rs` uses `e^(-t/S)` while C99 `nibras_arabic_fademem_adapter.c` uses `2^(-t/τ)` with a different CFI. Pick one, document it, and add shared test vectors that both implementations must match to 1e-9.

## Sprint B — Daemon + QTC (Gate G2, Sat 10 Jan)
- Add `axum`. `nibras serve --host 127.0.0.1 --port 8093` (dev `18093`) with `/v1/health`, `/v1/capabilities` (`requires_evidence` fields), `/v1/execute`.
- QTC per Contract §5 using the Lead's kit (ready 31 Dec). Evidence-required fields at minimum: rent amounts, dates, Emirates ID, contract numbers, DEWA readings, fees.
- Pass: `tests/qtc_conformance` + `Dubai/scripts/contract_conformance.sh 18093`.

## Sprint C — Signature Features (Gate G3, Sun 18 Jan)
1. **Bi-temporal "timeline" memory:** every fact gets `valid_from`, `valid_to`, `ingested_at`, `superseded_by`. A new value for the same subject+attribute (rent 100k → 110k) closes the old fact instead of contradicting it. Queries answer both "now" and "as of <date>". Hook retrieval into `Gomaa` (`~/.gomaa/gomaa.db`, HippoRAG 2 graph) with hybrid keyword (SQLite FTS5) + graph recall. Reuse Gomaa; do not rebuild it (Global Rule 3).
   - Test: renew rent → "current rent" = 110k, "rent on 1 Mar 2026" = 100k, no contradiction.
2. **Bilingual RDC filing pack:** when the Ejari check finds a rent increase without valid 90-day notice (Law 26/2007 Art. 14) or above the Smart Rental Index cap, generate an Arabic + English Rental Dispute Center objection memo (Markdown/PDF) citing the articles and the calculation.

## Sprint D — Evidence (Gate G4, Sat 24 Jan)
- 30-case Nibras eval set (10 civic calculations, 10 fact-change/memory scenarios, 10 privacy/vault checks) with raw logs. Report numbers only from these runs.

## Rules
PR per task, test-first, no hardcoded demo fallbacks, cite every statute. Post a daily standup on the pinned issue. Blocked for more than 4 hours? Ping the Lead.
