# agentic-rag-reranker
Agentic Rag Reranker

# Agentic RAG + Reranker

I'm building this project to learn how a production RAG system works beyond simply sending documents to an LLM.

The main focus is retrieval: how documents are processed, embedded, searched and reranked before they are given to the language model.

## What I'm building

The basic pipeline will look like this:

Document
→ Chunking
→ Embeddings
→ Vector Search
→ Reranking
→ LLM
→ Answer

I plan to gradually extend this with hybrid search (BM25 + vector search), retrieval evaluation and eventually agentic retrieval.

## Tech Stack

- Python
- FastAPI
- Sentence Transformers
- Qdrant
- PostgreSQL
- Redis
- Docker
- Pytest

## How it works

Documents are split into smaller chunks and converted into embeddings using a Sentence Transformer model.

The embeddings are stored in Qdrant. When a user asks a question, the question is also converted into an embedding and Qdrant searches for the most semantically similar chunks.

The first retrieval step will return several candidate chunks. A reranker will then score those candidates more accurately and select the best ones to send to the LLM.

Later I want to combine vector search with BM25 so I can compare semantic retrieval, keyword retrieval and hybrid retrieval.

## Current Progress

- [ ] FastAPI setup
- [ ] Qdrant
- [ ] PostgreSQL
- [ ] Redis
- [ ] Generate embeddings
- [ ] Basic vector search
- [ ] Document ingestion
- [ ] Chunking
- [ ] Reranker
- [ ] BM25
- [ ] Hybrid search
- [ ] Retrieval evaluation
- [ ] LLM integration
- [ ] Agentic retrieval
- [ ] Tests
- [ ] Deployment

## Why I'm building it

I want to understand each part of a RAG system instead of relying entirely on frameworks that hide the retrieval process.

I'm especially interested in measuring whether things like reranking and hybrid search actually improve retrieval quality, using metrics such as Recall@K, MRR and NDCG.

## Status

Currently under development. The first goal is to get a simple pipeline working:

Document → Embedding → Qdrant → Vector Search