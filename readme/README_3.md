# Agentic DSA Tutor & Interactive Code Evaluator

[![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-API-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![LangGraph](https://img.shields.io/badge/LangGraph-Agent_Orchestration-1C3C3C)](https://langchain-ai.github.io/langgraph/)
[![Docker](https://img.shields.io/badge/Docker-Isolated_Execution-2496ED?logo=docker&logoColor=white)](https://www.docker.com/)
[![Supabase](https://img.shields.io/badge/Supabase-Vector_Retrieval-3ECF8E?logo=supabase&logoColor=white)](https://supabase.com/)
[![License](https://img.shields.io/badge/License-[PLACEHOLDER]-lightgrey)]([PLACEHOLDER])


An AI-assisted Data Structures and Algorithms (DSA) learning platform that combines multi-agent orchestration, retrieval-augmented generation (RAG), automated coding challenge generation, Python code execution, and algorithmic complexity analysis. The system routes user requests through a LangGraph supervisor to specialized agents, retrieves relevant textbook context from a Supabase-backed knowledge base, generates structured coding exercises, and evaluates submitted Python programs inside resource-constrained Docker containers. FastAPI exposes the backend services to an interactive browser-based frontend.

---

## Table of Contents

- [System Architecture](#system-architecture)
- [Core Components](#core-components)
- [Key Engineering Decisions and Trade-offs](#key-engineering-decisions-and-trade-offs)
- [Repository Structure](#repository-structure)
- [Getting Started](#getting-started)
- [Configuration Reference](#configuration-reference)
- [API Reference](#api-reference)
- [Testing and Quality Assurance](#testing-and-quality-assurance)
- [CI/CD Strategy](#cicd-strategy)
- [Performance, Security, and Scalability](#performance-security-and-scalability)
- [Known Limitations](#known-limitations)
- [Development Workflow](#development-workflow)
- [Contributing](#contributing)
- [License](#license)

---

## System Architecture

### Architectural Overview

The application follows a modular backend architecture with a FastAPI presentation layer, a LangGraph orchestration layer, specialized agent modules, and external infrastructure services.

The supervisor determines the appropriate execution path based on the user's request:

1. **Theory queries:** Retrieve relevant textbook chunks and generate context-grounded explanations.
2. **Challenge requests:** Generate structured DSA coding exercises.
3. **Code evaluation requests:** Execute submitted Python code, evaluate available test cases, and generate complexity analysis.

### Architecture Diagram

```mermaid
flowchart TD
    USER["User / Browser"]
    UI["Frontend<br/>HTML / CSS / JavaScript"]
    API["FastAPI Application<br/>app.py"]

    subgraph API_LAYER["API Layer"]
        HOME["Frontend Routes"]
        TUTOR["POST /api/DSA_tutor"]
        EXEC["POST /api/execute"]
        HEALTH["GET /health"]
    end

    subgraph ORCHESTRATION["Agent Orchestration Layer"]
        SUP["LangGraph Supervisor<br/>supervisor.py"]
        ROUTER{"Request Router"}
    end

    subgraph AGENTS["Specialized Agents"]
        THEORY["Theory Expert<br/>RAG"]
        CHALLENGE["Challenge Generator"]
        EVALUATOR["Code Evaluator"]
        COMPLEXITY["Complexity Analyzer"]
    end

    subgraph EXECUTION["Execution Layer"]
        DOCKER["Docker Code Executor"]
        CONTAINER["Disposable Python Container"]
    end

    subgraph EXTERNAL["External Dependencies"]
        LLM["OpenAI-Compatible LLM API<br/>Groq"]
        EMB["Sentence Transformers<br/>all-MiniLM-L6-v2"]
        DB["Supabase<br/>Textbook Chunks"]
        PDF["DSA Textbook PDF"]
    end

    USER --> UI
    UI --> API
    API --> HOME
    API --> TUTOR
    API --> EXEC
    API --> HEALTH

    TUTOR --> SUP
    SUP --> ROUTER

    ROUTER -->|"Conceptual question"| THEORY
    ROUTER -->|"Challenge request"| CHALLENGE
    ROUTER -->|"Code submission"| EVALUATOR

    THEORY --> EMB
    THEORY --> DB
    THEORY --> LLM

    PDF -->|"Ingestion pipeline"| EMB
    EMB -->|"Generated embeddings"| DB

    CHALLENGE --> LLM
    EVALUATOR --> DOCKER
    EVALUATOR --> COMPLEXITY
    COMPLEXITY --> LLM

    EXEC --> DOCKER
    DOCKER --> CONTAINER

    CONTAINER -->|"Execution result"| DOCKER
    DOCKER -->|"Evaluation result"| EVALUATOR

    THEORY --> SUP
    CHALLENGE --> SUP
    EVALUATOR --> SUP

    SUP -->|"Structured response"| TUTOR
    TUTOR --> UI
    EXEC --> UI