# hybrid-rrf-ranker

Reciprocal Rank Fusion (RRF) and cosine similarity combiner for hybrid BM25 + dense retrieval.

## Overview

`hybrid-rrf-ranker` is a small, zero-dependency Python 3.10+ module designed to drop cleanly into backend services, CLI pipelines, and LLM/API integrations without pulling heavy framework dependencies.

## Quickstart

Copy `rrf_ranker.py` into your project or install directly from source:

```bash
git clone https://github.com/udipopa-core21/hybrid-rrf-ranker.git
cd hybrid-rrf-ranker
python -m py_compile rrf_ranker.py
```

Import `rrf_ranker` in Python:

```python
import rrf_ranker
```

## Requirements

- Python 3.10 or newer (standard library only)

## License

Released under the [MIT License](./LICENSE).
