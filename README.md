# RAG Retrieval Workflows

## Overview

This repository contains a series of hands-on Python projects exploring the core components of Retrieval-Augmented Generation (RAG).

The projects build progressively from text preparation and embedding generation to semantic search, lexical retrieval, and hybrid multi-index search.

Together, they demonstrate how information can be transformed, indexed, retrieved, and supplied as relevant context for AI-generated responses.

---

## Projects Included

### 1. Text Chunking

**File:** [`Claude_RAG_Text_Chunking_v1.ipynb`](Claude_RAG_Text_Chunking_v1.ipynb)

Explores how larger documents can be divided into smaller, usable text segments before retrieval.

Key concepts:

- Text preprocessing
- Document segmentation
- Chunk creation
- Preparing content for retrieval
- RAG pipeline foundations

Chunking is an important first step in a RAG system because retrieval quality depends heavily on how source material is divided and represented.

---

### 2. Text Embeddings

**File:** [`Claude_RAG_Text_Embeddings_v1.ipynb`](Claude_RAG_Text_Embeddings_v1.ipynb)

Demonstrates how text chunks can be converted into numerical vector representations using an embedding model.

Key concepts:

- Text embeddings
- Vector representations
- Embedding APIs
- Semantic representation
- Preparing documents for similarity search

This project introduces the connection between natural-language content and the numerical representations used in semantic retrieval systems.

---

### 3. Vector Search

**File:** [`Claude_RAG_Vector_Search_v1.ipynb`](Claude_RAG_Vector_Search_v1.ipynb)

Builds a semantic retrieval workflow using vector similarity.

The workflow:

- Converts documents into embeddings
- Stores document vectors
- Embeds a user query
- Compares the query against stored content
- Retrieves the most semantically relevant information
- Supplies retrieved context to Claude for response generation

Key concepts:

- Semantic search
- Vector similarity
- Query embeddings
- Retrieval ranking
- Context-grounded generation

This project demonstrates how a RAG system can locate information based on meaning rather than exact keyword matches.

---

### 4. BM25 Lexical Search

**File:** [`Claude_RAG_BM25_Lexical_Search_v1.ipynb`](Claude_RAG_BM25_Lexical_Search_v1.ipynb)

Explores keyword-oriented information retrieval using BM25.

Key concepts:

- Lexical search
- Keyword matching
- BM25 ranking
- Term frequency
- Document relevance scoring

Unlike vector search, which focuses on semantic similarity, BM25 emphasizes the presence and importance of specific words and phrases.

This makes lexical retrieval useful when exact terminology, identifiers, or domain-specific wording matters.

---

### 5. Multi-Index Hybrid Search

**File:** [`Claude_RAG_Multi_Index_Hybrid_Search_v1.ipynb`](Claude_RAG_Multi_Index_Hybrid_Search_v1.ipynb)

Combines multiple retrieval strategies into a hybrid search workflow.

The project demonstrates how semantic and lexical retrieval methods can complement one another when searching across indexed information.

Key concepts:

- Hybrid retrieval
- Multiple search indexes
- Vector search
- Lexical search
- Result combination using Reciprocal Rank Fusion (RRF)
- Retrieval ranking
- Context selection

Hybrid search can improve retrieval quality by balancing semantic meaning with exact keyword relevance.

---

## RAG Workflow

The projects in this repository represent a progressive retrieval pipeline:

```text
Source Text
    ↓
Text Chunking
    ↓
Embeddings
    ↓
Vector Index
    ↓
Semantic Search
```

The repository then expands the retrieval strategy:

```text
                 ┌── Vector Search ──┐
User Query ──────┤                   ├── Reciprocal Rank Fusion
                 └── BM25 Search ────┘             │
                                                    ↓
                                             Relevant Context
                                                    ↓
                                       LLM Response (optional)
```

This progression demonstrates that RAG is not a single technique, but a collection of components that work together to retrieve useful evidence before an AI system generates a response.

---

## Technologies and Concepts

Projects in this repository use or explore:

- Python
- Jupyter Notebook
- Anthropic Claude API
- Voyage AI embeddings
- Vector embeddings
- Semantic similarity
- BM25 lexical retrieval
- Hybrid search
- Retrieval-Augmented Generation
- Environment-variable credential management

---

## API Key Handling

API credentials are loaded from environment variables rather than stored directly in the notebooks.

Example:

```python
from dotenv import load_dotenv
import os

load_dotenv()

api_key = os.getenv("VOYAGE_API_KEY")
```

Local `.env` files containing credentials should never be committed to source control.

---

## Why Compare Retrieval Methods?

Different retrieval approaches solve different problems.

### Semantic Search

Vector retrieval is useful when the wording of a query differs from the wording of the source material but the underlying meaning is similar.

For example:

```text
Query:
"What type of work does this person do?"

Source:
"Software Engineering"
```

Semantic similarity can connect those concepts even without exact keyword overlap.

### Lexical Search

BM25 is useful when exact terms carry important meaning.

Examples include:

- Technical terminology
- Product names and identifiers
- Acronyms and abbreviations
- Domain-specific vocabulary

For example, a query containing "cybersecurity" can retrieve passages containing that term from the sample research document.

### Hybrid Search

Hybrid retrieval combines the results of semantic and lexical search. The multi-index notebook uses Reciprocal Rank Fusion (RRF) to combine ranked results without requiring the two indexes to use the same scoring scale.

This approach can help retrieve relevant passages when the query relies on a mixture of conceptual meaning and exact terminology.

| Retrieval method | Strength | Example use |
| --- | --- | --- |
| Vector search | Finds conceptually similar information | Natural-language questions |
| BM25 lexical search | Matches important query terms | Technical terms and exact identifiers |
| Hybrid search | Combines semantic and lexical rankings | Questions requiring both meaning and specific terminology |

The appropriate retrieval method depends on the data, the query, and the intended application. These notebooks demonstrate the approaches rather than provide a formal benchmark comparing their performance.

---

## Getting Started

1. Clone the repository:

   ```bash
   git clone https://github.com/glahnnia/rag-retrieval-workflows.git
   cd rag-retrieval-workflows
   ```

2. Install the notebook environment and the Python packages used across the projects:

   ```bash
   python -m pip install jupyterlab python-dotenv voyageai anthropic
   ```

3. For the notebooks that use external APIs, create a local `.env` file with your own credentials:

   ```dotenv
   VOYAGE_API_KEY=your_voyage_api_key
   ANTHROPIC_API_KEY=your_anthropic_api_key
   ```

   The chunking and BM25 notebooks do not require an external API. Embedding-based retrieval requires Voyage AI, and the vector search notebook's response-generation step also requires Anthropic access. API use may incur charges. Add `.env` to your local Git ignore rules to keep credentials out of version control.

4. Launch JupyterLab:

   ```bash
   jupyter lab
   ```

5. Open the notebooks in the order listed in **Projects Included**. For the text embeddings notebook, initialize the Voyage AI client after loading your environment variables and before generating embeddings:

   ```python
   import voyageai

   client = voyageai.Client()
   ```

   Run the notebook cells sequentially.

---

## Practical Applications

These retrieval techniques provide a foundation for building knowledge-based AI systems, including:

- Document and knowledge-base search
- Research literature discovery
- Public health policy and guidance retrieval
- Search across organizational training materials and procedures
- Context-grounded AI assistants

For example, a public health knowledge assistant could retrieve relevant sections from policy documents or training resources before generating a response. Retrieval alone does not guarantee accuracy; source quality, retrieval evaluation, and human review remain important.

---

## Project Scope

This repository is a practical exploration of the retrieval components of RAG. It illustrates the progression from document preparation to semantic, lexical, and hybrid retrieval, with an example of supplying retrieved context to Claude.

It is intended as a learning and experimentation resource, not a production-ready RAG system.

---

**Project Type:** Applied AI & Retrieval-Augmented Generation (RAG) Portfolio Project  
**Technologies:** Python, Jupyter Notebook, Voyage AI Embeddings API, Voyage AI Python SDK, Anthropic Claude API, Anthropic Python SDK, python-dotenv  
**Core Methods:** Text Chunking, Vector Embeddings, Semantic Similarity Search, BM25 Lexical Retrieval, Multi-Index Hybrid Search, Reciprocal Rank Fusion (RRF), Context-Grounded Generation  
**Data Classification:** Illustrative Sample Text / Demonstration Inputs  
**Project Status:** Documented RAG Retrieval Workflow Notebook Collection  
**Repository Scope:** Five Jupyter Notebooks and Retrieval Workflow Documentation

**Developed by Glahnnia "Renee" Rates, MSHS, CCHW II**  
Public Health Informatics | Applied AI | Workforce Development | Data Analytics
