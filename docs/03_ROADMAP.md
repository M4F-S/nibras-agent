# 03 — NIBRAS Re-Baselined Roadmap (29 Dec 2026 – 29 Jan 2027)

**Governing Brief:** [`05_SPRINT_BRIEF.md`](05_SPRINT_BRIEF.md) · **Master Roadmap:** `Dubai/docs/03_ROADMAP.md`

- **Sprint A (29 Dec – Sat 3 Jan · Gate `G1`):** P0 privacy & integrity fixes with failing-first tests — encrypt 100% of PII columns across all 7 structured `FamilyVault` tables (`src/memory/vault.rs`) using AES-256-GCM + keyed HMAC blind indexes, replace circular filename-hashing UAE Pass stub (`src/main.rs`) with real Ed25519 file byte signing, and unify Rust/C99 `FadeMem` decay & CFI math to `1e-9`.
- **Sprint B (4 – Sat 10 Jan · Gate `G2`):** Expose `nibras serve --host 127.0.0.1 --port 8093` (dev `18093`) implementing Contract `v1.1` (`/v1/health`, `/v1/capabilities`, `/v1/execute`) + mandatory **Quote-Then-Compute** (`tests/qtc_conformance` + `contract_conformance.sh 18093`).
- **Sprint C (11 – Sun 18 Jan · Gate `G3` Feature Freeze):** Bi-temporal "Timeline" Memory (`valid_from`, `valid_to`, `ingested_at`, `superseded_by`) connected to `Gomaa` (`~/.gomaa/gomaa.db` HippoRAG 2 + SQLite FTS5 hybrid recall) + **bilingual Arabic/English Dubai Rental Dispute Center (RDC) legal objection pack generator** (Law 26/2007 Art. 14 90-day notice + Decree 43/2013) + SQLite → C99/`.wasm` civic codegen.
- **Sprint D (19 – Sat 24 Jan · Gate `G4` Code Freeze):** Wire into `Dubai` thin bridge & Next.js Static Export PWA (`nibras.<domain>`); run 30-case Nibras evaluation (civic math, temporal fact changes, PDPL vault encryption) with raw logs in `bench/raw/`.
- **Sprint E (25 – Thu 29 Jan · Submission):** Air-gapped UM790 Pro cable-pull certification, Personal pitch deck, 2.5-min live demo video, and DCDE portal submission ahead of **31 Jan 2027**.
