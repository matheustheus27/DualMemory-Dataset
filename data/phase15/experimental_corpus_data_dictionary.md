# Phase 15 Experimental Corpus Data Dictionary (`phase15_corpus.jsonl`)

- **Format:** UTF-8 JSON Lines (18,000 records, canonical schedule order across E2A/E2B/E2C/E2D).
- **Missingness semantics:** `null` denotes inapplicable or unrecorded metrics (`recall_at_k` on `C00`/`C01`/`C02`/`C03`; `persisted_memories` on `C00`..`C03`; `admission_decision_counts` on `C00`..`C05`; `llm_transport_wall_ms` on `timing_v1_legacy` E2A records).
- **Provenance:** Every record carries `source_artifact_path`, `source_artifact_sha256`, and `model_identity_provenance`.
