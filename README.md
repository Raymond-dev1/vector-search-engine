# vector-search-engine

A hands-on learning project for AI engineering: building vector similarity
search from scratch in Python — understanding how text becomes vectors, how
embeddings capture meaning, and how cosine-similarity search powers retrieval
in LLMs and RAG.

> Status: early WIP. This README tracks what exists today and where the project
> is heading.

## What this is for

The goal is to understand the *mechanics* behind vector databases and semantic
search by implementing them step by step instead of reaching for a library:

- how words/text are turned into vectors (embeddings)
- why cosine similarity measures closeness between vectors
- how exact (brute-force) nearest-neighbour search works
- how that becomes the retrieval layer behind LLMs / RAG

## What works today

- `VectorStore` — in-memory store of vectors + string ids (`store.py`)
- `cosine_similarity` — normalised dot product between a query and many vectors (`search.py`)
- `exact_search` — returns the top-k most similar ids with scores (`search.py`)
- `playground.py` — walkthrough of norms, dot products, and cosine similarity
- `main.py` — demo using random vectors
- Tooling: `uv` + `numpy`, lint/format via `ruff`, `pytest` available

## Quickstart

Requires Python >= 3.14 and `uv`.

```bash
uv sync          # create .venv and install deps
uv run main      # run the demo
uv run playground
uv run pytest
uv run ruff check .
```

## Direction / roadmap

- [ ] Text → vectors: tokenize, build vocabulary, bag-of-words / TF-IDF
- [ ] Real embeddings in `embeddings.py`
- [ ] Robustness: validate inputs, handle zero vectors, pre-normalise stored vectors
- [ ] Persistence + metadata for stored vectors
- [ ] Approximate nearest-neighbour indexes (HNSW / IVF) vs. exact search
- [ ] Tests for store + search
