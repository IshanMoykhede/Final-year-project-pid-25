# Legalyze — Structure-Aware AI Legal Contract Analysis

Legalyze is an AI-powered legal contract analysis platform that helps users understand complex legal agreements through document intelligence, clause-level analysis, and Retrieval-Augmented Generation (RAG).

Unlike conventional RAG systems that retrieve text chunks based only on semantic similarity, Legalyze uses **deterministic cross-reference resolution** to retrieve related contractual clauses. This helps preserve the relationships between obligations, conditions, exceptions, and referenced provisions when answering questions about legal documents.

> **Project Status:** Core development and RAG evaluation completed. Application deployment is pending.

---

## Key Features

- **Intelligent PDF Processing:** Extracts text, document layout, headings, and page-level information from digital and scanned legal PDFs.
- **Structure-Preserving Clause Segmentation:** Splits contracts into coherent clause-level units using document headings rather than arbitrary text lengths.
- **Dynamic Clause Classification:** Discovers contract-specific categories and identifies section aliases.
- **Cross-Reference Resolution:** Identifies explicit references such as `Section 4.1` or `Article 2` and maps them to their corresponding clauses.
- **Structure-Aware RAG Chatbot:** Answers natural-language questions using semantic retrieval, cross-encoder reranking, and 1-hop cross-reference expansion.
- **AI-Powered Clause Explanation:** Generates simplified explanations of complex legal clauses.
- **Document Summaries:** Provides an overview of important contract information.
- **PDF Evidence Highlighting:** Connects retrieved information to relevant locations in the original PDF.
- **Persistent Conversations:** Maintains document-specific chat history.

## System Architecture

Legalyze follows a three-tier architecture:

| Layer | Technology | Responsibility |
|---|---|---|
| Presentation | React, TypeScript, Vite | Document workspace and user interface |
| Application | Python, FastAPI | APIs, document processing, retrieval and AI workflows |
| Data | Supabase, PostgreSQL, pgvector | Document records, clause data, references and embeddings |

### Document Processing Pipeline

Uploaded contracts pass through a five-stage asynchronous pipeline:

1. **OCR and Layout Parsing:** Extracts document text, page elements, and bounding-box information using LlamaCloud.
2. **Structural Clause Chunking:** Segments the document into coherent clauses using heading boundaries.
3. **Dynamic Classification:** Discovers contract-specific categories and extracts section aliases.
4. **Cross-Reference Resolution:** Resolves explicit internal citations and creates relationships between clauses.
5. **Vector Embedding:** Generates 384-dimensional embeddings using `all-MiniLM-L6-v2` and stores them in Supabase pgvector.

The backend uses Server-Sent Events (SSE) to communicate document-processing progress to the frontend.

---

## Core Engineering: 1-Hop Cross-Reference-Aware RAG

### The Problem with Standard RAG

Legal contracts frequently contain interconnected clauses. A provision may refer to another section containing important conditions, exceptions, or obligations.

A conventional vector retriever can retrieve the primary clause while missing the referenced provision because the two clauses may have limited semantic similarity to the user's original question.

This can result in incomplete answers.

### Our Approach

Legalyze extends conventional dense retrieval with deterministic 1-hop cross-reference expansion.

**Retrieval workflow:**

1. Convert the user's question into an embedding.
2. Retrieve the top 20 candidate clauses using vector similarity.
3. Rerank candidates using a cross-encoder.
4. Select the top 5 primary clauses.
5. Look up their explicitly referenced clauses in the cross-reference mapping stored in PostgreSQL.
6. Add the retrieved referenced clauses to the final context.
7. Generate a context-grounded answer using the language model.

This approach combines semantic relevance with the explicit structural relationships present in legal contracts, without requiring a separate graph database.

### RAG Benchmark Results

We evaluated Standard Dense RAG against 1-Hop Cross-Reference RAG using:

- 23 contract instances
- 467 clause chunks
- 100 benchmark questions
- 55 cross-reference-dependent queries

| Evaluation Metric | Standard RAG | 1-Hop RAG |
|---|---:|---:|
| Recall@5 | 0.87 | 0.87 |
| Recall@10 | 0.93 | 0.93 |
| Mean Reciprocal Rank | 0.71 | 0.71 |
| Cross-Reference Recall | 54.5% | 85.5% |
| Complete Chain Recall | 47.3% | 80.0% |
| Answer Accuracy | 0.98 | 0.98 |
| Faithfulness | 1.00 | 0.97 |
| Mean Response Latency | 2.15 s | 2.73 s |

**Key findings:**

- Improved Complete Chain Recall by **69.1%** relative to the standard baseline.
- Improved Cross-Reference Recall by **56.9%**.
- Maintained identical Recall@5, Recall@10, and MRR.
- Maintained an answer accuracy score of 0.98.
- Introduced an average latency overhead of 0.58 seconds.

The evaluation demonstrates that explicit cross-reference expansion can substantially improve evidence completeness while preserving primary semantic retrieval performance.

---

## AI Agent Workflows

Legalyze incorporates LangGraph-based workflows for structured AI processing.

The agent architecture uses:

- Multi-node decision graphs.
- Stateful workflow execution.
- Tool-calling interfaces through LangChain.
- Pydantic schemas for structured output validation.
- Controlled agent execution and structured response generation.

These workflows help organize AI tasks into modular, maintainable processing stages.

---

## Technology Stack

**Backend**
- Python
- FastAPI
- Uvicorn
- Pydantic
- Tenacity

**AI / LLM Engineering**
- LangChain
- LangGraph
- Groq API
- Ollama
- Sentence Transformers
- `all-MiniLM-L6-v2`
- Cross-Encoder Reranking
- LlamaCloud

**Database and Storage**
- Supabase
- PostgreSQL
- pgvector
- Supabase Storage
- PostgreSQL vector search functions

**Frontend**
- React
- TypeScript
- Vite
- Tailwind CSS
- React Router
- PDF.js

---

## My Contribution

I contributed to the backend and AI engineering aspects of Legalyze.

My primary responsibilities included:

- Designing and implementing LangGraph-based AI agent workflows.
- Developing multi-node decision graphs for structured AI task execution.
- Implementing Pydantic schemas for validating and structuring agent outputs.
- Configuring Supabase as the application's database and persistence layer.
- Working with the database architecture supporting document data and vector-based retrieval.

The project was developed collaboratively by a four-member team, with separate responsibilities across backend engineering, cross-reference resolution, frontend development, and AI agent workflows.

---

## Project Scope and Limitations

- Current document-processing scope focuses on English-language PDF contracts.
- Cross-reference resolution is limited to explicit references within the uploaded document.
- Retrieval expansion currently supports direct 1-hop references rather than recursive multi-hop traversal.
- The platform is designed as a decision-support tool and does not replace professional legal advice.
- Application deployment is pending.

---

## Future Improvements

- Multi-hop citation traversal.
- Implicit reference resolution.
- Cross-document linking between related agreements.
- On-premise deployment for privacy-sensitive environments.

---

## Repository Structure

The `main` branch currently contains the backend implementation. The integrated frontend and backend application is maintained in another branch of this repository.

---
## 📸 Application Screenshots

### Dashboard
![Dashboard](docs/images/dashboard.png)

### Document Analysis
![Document Analysis](docs/images/document-analysis.png)

### RAG Chatbot
![RAG Chatbot](docs/images/rag-chatbot.png)

### Clause Analysis
![Clause Analysis](docs/images/clause-analysis.png)

## 🏗️ System Architecture

Legalyze follows a three-layer architecture consisting of
a document processing engine, an AI analysis agent, and
a structure-aware question-answering assistant.

![Legalyze System Architecture](docs/images/legalyze-architecture.jpeg)

## Academic Project

**Project:** Legalyze — AI-Powered Legal Contract Analysis  
**Department:** Computer Engineering  
**Institution:** K.K. Wagh Institute of Engineering Education & Research  
**Academic Year:** 2026–2027

