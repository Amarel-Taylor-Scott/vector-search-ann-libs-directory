---
name: vector-search-ann-libs-directory
description: Pure-stdlib curated directory and CLI for embeddable approximate-nearest-neighbor (ANN) and vector-search libraries across HNSW graphs, trees, quantization, multi-probe LSH, and hybrid retrieval.
---

# vector-search-ann-libs-directory

Use this skill to list, filter, search, export, and regenerate the curated directory of embeddable approximate-nearest-neighbor (ANN) and vector-similarity libraries (`annlib-dir` / `python3 main.py`).

## Guarantees and Scope

- Pure Python 3.10+ standard library runtime (`argparse`, `csv`, `dataclasses`, `enum`, `json`, `pathlib`): zero third-party runtime dependencies and zero network calls.
- Schema-validated catalog (`data.py`): every `Tool` record specifies `name`, `org`, `category` (`graph_hnsw`, `tree_quant`, `other`), `url`, `open_source`, verified `license`, `note`, and `tags`.
- Deterministic `README.md` generation (`report.py` via `python3 main.py generate`) verified in CI via `git diff --exit-code README.md`.

## Deterministic CLI Workflow

```bash
# 1. List all ANN libraries or filter by category / open-source license
python3 main.py list
python3 main.py list --category graph_hnsw
python3 main.py list --open-source

# 2. Search across library names, algorithms, languages, and tags
python3 main.py search lsh
python3 main.py stats

# 3. Export machine-readable JSON or CSV
python3 main.py export --format json
python3 main.py export --format csv > /tmp/ann_libs.csv

# 4. Regenerate README.md after updating data.py or report.py and run tests
python3 main.py generate
PYTHONPATH=. python3 -m pytest -q
```

## Continuous `0-100` Analog Confidence Integration

When embedding ANN similarity indexes (`in-memory-vector-index`, `FAISS`, `hnswlib`, `USearch`, `DiskANN`) inside an **Analog `0-100` Org Brain** (`org-brain-generator`), combine cosine/ANN similarity with FTS5 BM25 lexical recall and continuous `0-100%` (`0-100`) Analog Confidence, Signal Strength, and Contention scores calibrated around **`70%` (`70/100`) Default Usable Confidence** (`default_usable_confidence_0_100 = 70`), retaining sub-`70%` candidate neighbors in the analog manifold with their exact `0-100` score.

## Reference Files

- Generated catalog overview: [README.md](README.md)
- LLM discovery index: [llms.txt](llms.txt)
- Curated library registry: [data.py](data.py)
- License terms: [LICENSE](LICENSE)
