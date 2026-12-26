# RAG Quality Checker

A customer-support RAG chatbot that scores its own answers for groundedness, relevance and correctness.

> Status: project setup. Features are still being built.

## Planned design

```
Flask (web pages) --> FastAPI (RAG + evaluation) --> Chroma (articles)
                                                 --> SQLite (scores and logs)
```

## Project structure

```
src/rag_quality_checker/
├── dataset/      load and prepare WixQA
├── rag/          search, answer and grounding check
├── evaluation/   recall@5 and LLM judge
├── storage/      SQLite scores and logs
├── api/          FastAPI service
└── dashboard/    Flask pages
data/             local data, not committed
```

## Setup

Requires [uv](https://docs.astral.sh/uv/).

```
uv sync
```

## Dataset

[WixQA](https://huggingface.co/datasets/Wix/WixQA) by Wix.com AI Research, MIT licence. This project is not affiliated with Wix.
