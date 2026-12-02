# Agentic DSA Tutor & Interactive Code Evaluator

[![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-API-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![LangGraph](https://img.shields.io/badge/LangGraph-Agent_Orchestration-1C3C3C)](https://langchain-ai.github.io/langgraph/)
[![Docker](https://img.shields.io/badge/Docker-Isolated_Execution-2496ED?logo=docker&logoColor=white)](https://www.docker.com/)
[![Supabase](https://img.shields.io/badge/Supabase-Vector_Retrieval-3ECF8E?logo=supabase&logoColor=white)](https://supabase.com/)

An AI-assisted Data Structures and Algorithms (DSA) learning platform that combines multi-agent orchestration, retrieval-augmented generation (RAG), automated coding challenge generation, Python code execution, and algorithmic complexity analysis. The system routes user requests through a LangGraph supervisor to specialized agents, retrieves relevant textbook context from a Supabase-backed knowledge base, generates structured coding exercises, and evaluates submitted Python programs inside resource-constrained Docker containers. FastAPI exposes the backend services to an interactive browser-based frontend.

---

### Why this project?
Trying to learn DSA was one of my bottlenecks in learning computer science. If I have a more practical way of learning algorithms and time/space complexity, I can learn faster and understand core concepts. This project brings that flow into one experience by combining:

- a theory_expert agent,
- a challenge_generator agent,
- a code_evaluator agent and
- a supervisor agent

all coordinated through a LangGraph workflow.

## System Architecture

### Architectural Overview

The application follows a modular backend architecture with a FastAPI presentation layer, a LangGraph orchestration layer, specialized agent modules, and external infrastructure services.

The supervisor determines the appropriate execution path based on the user's request:

1. **Theory queries:** Retrieve relevant textbook chunks and generate context-grounded explanations.
2. **Challenge requests:** Generate structured DSA coding exercises.
3. **Code evaluation requests:** Execute submitted Python code, evaluate available test cases, and generate complexity analysis.


## Features

- 🧠 Multi-agent orchestration with LangGraph
- 📝 Structured DSA theory and coding challenge generation
- 🐳 Docker Code Execution Sandbox & Reviewer
- 🌐 FastAPI backend with a simple web interface
- 💾 Conversation state persistence using PostgreSQL
- ⚡ LLM-powered responses with Groq

## Tech Stack

- **Backend:** Python 3.11, FastAPI
- **AI & Orchestration:** LangGraph, LangChain, Groq LLMs
- **Database & Vector Store:** PostgreSQL (chat persistence), Supabase (`pgvector` RAG knowledge base)
- **Code Execution Sandbox:** Docker
- **Frontend:** HTML, CSS, JavaScript


## Project Structure

```text
.
├── app.py              # FastAPI app entry point
├── agents/             # LangGraph workflow and different agents
├── requirements.txt    # Python dependencies
├── static/             # Static frontend assets
├── templates/          # HTML templates
└── services/           # Docker-Based Execution Isolation
```

## Prerequisites

Before running the project locally, make sure you have:
- **Python 3.11+** installed
- **Docker Desktop** (or Docker Engine) installed and running for isolated code execution
- **PostgreSQL** running locally or accessible via connection URL
- A **Supabase** project with `pgvector` enabled for textbook embeddings
- API keys for **Groq** and **Supabase**


## Environment Variables

Create a `.env` file in the project root with the following variables:

```env
DATABASE_URL=postgresql://user:password@localhost:5432/dastutor_db
GROQ_API_KEY=your_groq_api_key
SUPABASE_URL=https://your-project-id.supabase.co
SUPABASE_KEY=your_supabase_anon_or_service_role_key
```

## Installation & Setup

1. **Clone and install Python dependencies:**
   ```bash
   python -m venv .venv
   source .venv/bin/activate  # On Windows: .venv\Scripts\activate
   pip install -r requirements.txt
   ```

2. **Prepare the Docker Sandbox Image:**
   Make sure the Docker daemon is running, then pull (or build) the Python runner image used by `services/`:
   ```bash
   docker pull python:3.11-slim
   ```

3. **Initialize Supabase Knowledge Base:**
   Ensure your Supabase table/RPC function for vector similarity search is created, and run your ingestion script (if applicable) to upload DSA textbook embeddings.

## Running the App

### Start the FastAPI server:

```bash
python app.py
```

### Then open your browser at:

```text
http://127.0.0.1:8000
```

## API Endpoints

- GET /health - Health check
- POST /api/DSA_tutor - Submit a DSA topic request 

### Example request:

```bash
curl -X POST http://127.0.0.1:8000/api/DSA_tutor \
  -H "Content-Type: application/json" \
  -d '{"message":"Explain binary search trees and give me a medium level challenge"}'
```

