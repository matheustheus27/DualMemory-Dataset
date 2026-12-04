# DualMemory Dataset

This repository contains experimental datasets associated with **DualMemory**, a
research project exploring persistent memory for conversational language models.
It is the data companion to the DualMemory research codebase; it does not contain
the system implementation.

## About DualMemory

Long conversations can make it difficult for a language model to find relevant
facts, distinguish current information from superseded information, and keep
the full conversation in its working context. DualMemory investigates whether
an external, persistent memory can help address these challenges, particularly
when models run on local hardware.

The architecture described in the project article combines complementary
functions:

- **Episodic memory** preserves conversational events and their order.
- **Semantic memory** represents extracted facts with temporal validity and
  provenance, so updated information can be distinguished from older claims.
- **Selective admission** decides which candidate facts are worth retaining,
  rather than storing every extracted statement.
- **Hybrid retrieval** brings together semantic and lexical relevance with
  temporal and structural relationships between facts.
- **Memory lifecycle and persistence** support updating and retrieving
  information across interactions.
- **Safety governance and grounded responses** apply deterministic controls
  and use retrieved evidence to guide responses, including abstention when the
  available evidence is insufficient.

These are research directions and prototype capabilities, not a claim that
every component has been validated for production use. The project article
discusses both positive findings and observed limitations.

## Datasets

### Phase 15 experimental corpus

The primary release is the consolidated **Phase 15 experimental corpus**:

- [Download the corpus](./data/phase15_corpus.jsonl)
- [Corpus manifest](./data/phase15/experimental_corpus_manifest.json)
- [Data dictionary](./data/phase15/experimental_corpus_data_dictionary.md)

The corpus is a UTF-8 JSON Lines file. Each record describes an experimental
run, including its conversation and condition context, model and provenance
information, response and evaluation data, and operational measurements. The
corpus combines historical benchmark conversations with a reserved set of
synthetic conversations. The scenarios examine conversational memory tasks
such as recalling facts, handling changed information, and answering from
retrieved evidence.

The consolidated corpus is accompanied by its constituent campaign outputs.
These are source records for the consolidated release, not separate
independently validated dataset editions:

- [E2A source results](./data/phase15/source_runs/e2a/per_job_results.json) |
  [manifest](./data/phase15/source_runs/e2a/manifest.json)
- [E2B source results](./data/phase15/source_runs/e2b/per_job_results.json) |
  [manifest](./data/phase15/source_runs/e2b/manifest.json)
- [E2C source results](./data/phase15/source_runs/e2c/per_job_results.json) |
  [manifest](./data/phase15/source_runs/e2c/manifest.json)
- [E2D source results](./data/phase15/source_runs/e2d/per_job_results.json) |
  [manifest](./data/phase15/source_runs/e2d/manifest.json)

The corpus manifest records the source artifacts and integrity hashes. The
data dictionary explains the record format, provenance fields, and the meaning
of inapplicable or unavailable measurements.

### Independent synthetic evidence-chain dataset

This repository also includes an independent synthetic dataset for
evidence-chain and context-composition experiments:

- [Dataset](./data/independent_synthetic_evidence_chain/independent_dataset.jsonl)
- [Manifest](./data/independent_synthetic_evidence_chain/manifest.json)
- [Construction and evaluation protocol](./data/independent_synthetic_evidence_chain/protocol.md)

This is a separate supplementary dataset, not another version of the Phase 15
conversation corpus. Its records are locally generated synthetic fixtures for
testing retrieval, evidence paths, and evidence sufficiency. Its protocol
describes the construction, evaluation boundaries, and limitations.

## Scope and limitations

The main corpus documents controlled experiments with local language models
and benchmark conversations. The synthetic portion supports repeatable
comparisons, but synthetic and benchmark results alone do not establish
effectiveness on real user conversations or generalization to other datasets.
The supplementary evidence-chain dataset is also synthetic and its protocol
explicitly limits the claims that can be made from its results.

The project article's reported main campaign uses the DualMemory experimental
corpus. SWE-chat data is not included in this repository; access to a dataset
does not imply that its conversational payloads were acquired or used.

## Using the files

The main corpus and supplementary dataset use JSON Lines, with one JSON record
per line. Consult the corresponding manifest and data dictionary or protocol
before interpreting records. In particular, a missing or inapplicable
measurement should not be treated as a measured zero.

## Citation

If you refer to the project, cite the associated article:

> Ferreira, Matheus Thiago de Souza. “DualMemory: A
> Hybrid Long-Term Memory Architecture for Language Models with Learned
> Admission and Grounded Deliberation.”

## License and reuse

The DualMemory project describes its terms as an Academic & Research
Development License; consult those project terms before reuse. No separate
dataset license is included here, and the files' presence in this repository
does not itself grant permission to reuse, redistribute, or use them
commercially. Contact the project authors if the applicable terms are unclear.
