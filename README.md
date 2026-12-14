# OMIDB: Open Musical Instrument Database

A multi-agent chatbot integrated with the Google Earth virtual tour of the Musical Instrument Museum (MIM) in Phoenix. Move through the galleries by chatting, and ask about the instruments on display.

This repository describes the project. The source code is private.

## What it does

- Navigates the virtual tour from chat requests
- Answers questions about the instruments on display
- Draws on a knowledge graph of 1,300+ instruments from 187 countries, classified with the Hornbostel–Sachs system

## How it works

```mermaid
flowchart LR
  U[Visitor] --> UI[Next.js front end]
  UI --> API[FastAPI back end]
  API --> R{Intent classifier}
  R --> G[Tour guide agent]
  R --> C[Curator agent]
  R --> M[Maker agent]
  G --> H[Hybrid retrieval]
  C --> H
  M --> H
  H --> N[(Neo4j graph)]
  H --> V[(pgvector)]
  H --> B[BM25 and reranker]
```

- **Ontology first.** The graph structure comes from organology's own conceptual model, not from entities extracted from documents. I call this approach Disciplinary Graph Engineering (DGE).
- **Hybrid retrieval.** Graph traversal, vector search and BM25, with reranking and text2cypher.
- **Agent memory.** neo4j-agent-memory records decision traces.

## Research and verification

- Claude Code skills gather organology data into markdown with provenance recorded
- Human approval queues check research before it is accepted
- A YouTube search skill has its own approval path and tagging admin section

## Author

Rick Torzynski: AI engineer and luthier.
[Articles](https://medium.com/@ricktorzynski) · [LinkedIn](https://linkedin.com/in/rick-torzynski)
