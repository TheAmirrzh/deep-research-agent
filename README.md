# Deep Research Agent — Modular AI Assistant for Advanced Academic Research

## Overview

The **Deep Research Agent** is a modular, extensible AI-powered system designed to facilitate high-quality academic research. It leverages large language models (LLMs) alongside semantic search, document parsing, and fact verification to assist researchers in exploring complex scientific topics effectively. This tool combines local document ingestion, real-time academic paper retrieval, claim extraction, and anti-hallucination verification with experiment design suggestions to deliver a comprehensive research workflow.

---

## Key Features

- **Multimodal Data Ingestion**:  
  Supports local document ingestion including PDF and plain text files, allowing users to load curated corpora or personal datasets seamlessly.

- **Real-Time Academic Search**:  
  Integrates live searches of the latest research papers using the arXiv API and Semantic Scholar to incorporate up-to-date external knowledge.

- **Semantic Text Chunking & Embeddings**:  
  Uses text chunking and OpenAI's embedding models to convert textual data into vector representations for effective semantic similarity retrieval via FAISS.

- **Configurable Research Depth**:  
  Enables adjustable retrieval breadth and reasoning complexity with presets (`quick`, `standard`, `deep`) to tailor the speed and thoroughness of the research process.

- **Claim Extraction & Verification**:  
  Extracts precise factual claims from retrieved documents and verifies them through a dual-layer approach:
  1. **Literal snippet check** to ensure claims appear verbatim in sources.  
  2. **LLM-based strict verification** to confirm claim support or contradiction.

- **Research Synthesis**:  
  Generates structured, concise summaries of verified claims including identification of contradictions and highlights, facilitating academic understanding.

- **Experiment Design Assistance**:  
  Proposes reproducible experimental designs based on the verified claims, including hypotheses, datasets, and methodological steps to support research follow-up.

- **Persistent Research Memory**:  
  Stores intermediate results and structured notes for extended multi-step projects (expandable in future versions).

- **Interactive User Interface**:  
  Provides a lightweight Gradio-based UI allowing users to upload documents, specify research depth, toggle live search, and query the agent interactively with JSON-structured output.

---

## Architectural Overview

The system is composed of the following modular components:

| Component              | Responsibility                                                                                         |
|------------------------|----------------------------------------------------------------------------------------------------|
| **Data Ingestion**     | Loads and extracts text from PDFs and text files; supports user-supplied documents.                 |
| **Embedding Layer**    | Uses OpenAI embedding models to generate vector representations of text chunks.                      |
| **Vector Store (FAISS)**| In-memory semantic vector index enabling efficient similarity-based retrieval of relevant chunks.  |
| **Retriever**          | Retrieves top-k semantically similar document chunks for a given query.                             |
| **Claim Extractor**    | Uses LLM to extract concise, factual claims strictly supported by retrieved evidence.               |
| **Verifier**           | Validates claims using literal snippet matching and LLM-based strict verification to avoid hallucinations. |
| **Synthesizer**        | Synthesizes verified claims into concise summaries, detects contradictions, and compiles provenance.|
| **Experiment Designer**| Suggests experiment proposals based on synthesized claims to encourage actionable research next steps. |
| **Orchestrator**       | Coordinates the entire pipeline, from data ingestion through synthesis and experiment design.       |
| **Gradio Interface**   | User-friendly UI to interact with the agent, upload data, and specify parameters.                   |

---

## Installation & Setup

### Prerequisites

- Python 3.9 or later
- An OpenAI API key with access to GPT-4o-mini and embedding models.

### Steps

1. **Clone the repository** (or download project files).

2. **Create and activate a virtual environment**:
   ```bash
   python -m venv venv
   source venv/bin/activate  # Linux/macOS
   venv\Scripts\activate     # Windows

