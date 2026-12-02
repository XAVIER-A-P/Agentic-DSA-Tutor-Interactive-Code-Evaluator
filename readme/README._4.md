# Agentic-DSA-Tutor-Interactive-Code-Evaluator

## How to run?

1. Create the Virtual Environment

```bash
conda create -n DSA_tutor python=3.11 -y
```

2. Activate the Enviroment

```bash
conda activate DSA_tutor
```

3. Install the requirements

```bash
pip install -r requirements.txt
```




# System Architecture & Engineering Design

## Core Components

### 1. API Layer — FastAPI
**Location:** `app.py`

**Responsibilities:**
* Exposes HTTP endpoints for frontend integration.
* Validates incoming payloads using Pydantic.
* Dispatches synchronous backend operations using `asyncio.to_thread()`.
* Normalizes supervisor output into a frontend-compatible JSON structure.
* Handles HTTP exceptions and unexpected backend failures.
* Serves frontend templates and static assets.

> FastAPI separates HTTP concerns from orchestration and execution logic.

---

### 2. Agent Orchestration — LangGraph
**Location:** `agents/supervisor.py`

The supervisor coordinates specialized agents through a graph-based execution workflow.

**Responsibilities:**
* Receives user requests.
* Determines the appropriate processing path.
* Routes requests to theory, challenge generation, or code evaluation.
* Aggregates agent outputs.
* Returns a consistent response structure to the API layer.

> The supervisor acts as the orchestration boundary rather than embedding all application logic in a single request handler.

---

### 3. LLM Client
**Location:** `agents/llm_client.py`

Provides a centralized interface to an OpenAI-compatible language model API.

**Responsibilities:**
* Loads provider configuration from environment variables.
* Initializes and caches the API client.
* Standardizes model invocation.
* Extracts text from model responses.
* Reduces duplicated API configuration across agents.

> The implementation uses the OpenAI Python SDK with a configurable base URL, allowing compatible providers such as Groq to be used.

---

### 4. Theory Expert — Retrieval-Augmented Generation
**Location:** `agents/theory_expert.py`

The theory module implements a textbook-oriented RAG pipeline.

**Processing Stages:**
1. Extract text from PDF documents using PyMuPDF.
2. Split extracted content into configurable chunks.
3. Generate semantic embeddings using `all-MiniLM-L6-v2`.
4. Store and retrieve document chunks through Supabase.
5. Construct a context-aware prompt.
6. Generate an explanation using the configured LLM.

> The retrieval layer is intended to ground answers in the supplied DSA textbook rather than relying exclusively on model pretraining.

---

### 5. Challenge Generator
**Location:** `agents/challenge_generator.py`

Generates structured coding challenges based on a requested topic and difficulty.

**Expected Challenge Sections:**
* Problem Description
* Input Format
* Output Format
* Constraints
* Examples
* Starter Code
* Concepts Tested
* Hints

> Challenge generation is handled independently from code execution so that the generation logic can evolve without changing the execution service.

---

### 6. Code Evaluator
**Location:** `agents/code_evaluator.py`

Coordinates submitted-code evaluation.

**Responsibilities:**
* Accept Python source code.
* Invoke the Docker execution service.
* Process standard output and standard error.
* Compare output against supplied expected results.
* Evaluate multiple supplied test cases.
* Return a structured evaluation result.

> **Important:** A successful process exit does not establish algorithmic correctness. Correctness requires expected outputs or test cases.

---

### 7. Complexity Analyzer
**Location:** `agents/complexity_analyzer.py`

Combines Python AST inspection with LLM-assisted reasoning.

**Static Inspection Identifies:**
* Explicit loops.
* Nested loop depth.
* Recursive function definitions.

The LLM provides an estimated time and space complexity explanation.

> **Note:** AST analysis is heuristic. It does not establish formal asymptotic complexity for arbitrary Python programs.

---

### 8. Docker Code Execution Service
**Location:** `services/code_executor.py`

Executes user-submitted Python programs in disposable Docker containers.

**Security & Resource Controls:**

| Control | Configuration |
| :--- | :--- |
| **Container image** | `python:3.11-slim` |
| **Network access** | Disabled |
| **Root filesystem** | Read-only |
| **Memory limit** | 128 MB |
| **CPU limit** | 0.50 CPU |
| **Process limit** | 64 |
| **Linux capabilities** | Dropped |
| **Privilege escalation** | Disabled |
| **Execution timeout** | 5 seconds by default |
| **Temporary filesystem** | Limited `/tmp` mount |
| **Source mount** | Read-only |
| **Container lifecycle** | Disposable |

> These restrictions reduce the impact of untrusted code execution. They do not constitute a complete security boundary for hostile multi-tenant workloads.

---

## Key Engineering Decisions and Trade-offs

### Modular Agent Architecture
* **Decision:** Separate theory retrieval, challenge generation, code evaluation, and complexity analysis into independent modules.
* **Rationale:**
  * Reduces coupling between application responsibilities.
  * Allows individual modules to be tested independently.
  * Makes it easier to replace a model provider or execution strategy.
  * Keeps orchestration logic separate from business logic.
* **Trade-off:** Introduces additional module boundaries and integration complexity. Shared contracts must remain consistent.

### LangGraph for Orchestration
* **Decision:** Use LangGraph to coordinate specialized agents.
* **Rationale:**
  * Provides explicit workflow structure.
  * Supports conditional routing.
  * Makes agent responsibilities easier to inspect.
  * Creates a foundation for future multi-step workflows.
* **Trade-off:** A graph-based orchestration layer introduces more complexity than direct function dispatch. The current implementation does not automatically provide persistent conversational state.

### Retrieval-Augmented Generation
* **Decision:** Retrieve textbook context from Supabase before generating theory explanations.
* **Rationale:**
  * Grounds answers in a controlled knowledge source.
  * Supports semantic retrieval rather than exact keyword matching.
  * Allows document content to be updated independently of the LLM.
  * Reduces dependence on model memorization.
* **Trade-off:**
  * Retrieval quality depends on chunking and embedding quality.
  * Embedding generation and database retrieval add latency.
  * Incorrect or incomplete retrieved context can still produce incorrect explanations.

### Sentence Transformers
* **Decision:** Use `sentence-transformers/all-MiniLM-L6-v2` for semantic embeddings.
* **Rationale:**
  * Provides a compact embedding model.
  * Can run locally without a separate hosted embedding API.
  * Supports semantic similarity retrieval.
* **Trade-off:** Embedding quality may be lower than larger domain-specific models. Model initialization also adds startup overhead.

### Supabase for Document Storage and Retrieval
* **Decision:** Use Supabase as the managed database layer for textbook chunks and associated metadata.
* **Rationale:**
  * Provides a managed PostgreSQL environment.
  * Supports persistent document storage.
  * Can support vector similarity search through PostgreSQL extensions and appropriate indexing.
* **Trade-off:** Retrieval performance depends on the actual database schema, vector indexing strategy, query implementation, and connection configuration.
* **Implementation Note:** Confirm that the Supabase table has the required vector column and that the retrieval query uses an appropriate vector index. Do not assume indexing is configured merely because Supabase is used.

### Asynchronous API with Worker Threads
* **Decision:** Use `asyncio.to_thread()` when calling synchronous supervisor and Docker execution functions from asynchronous FastAPI endpoints.
* **Rationale:**
  * Prevents blocking synchronous operations from directly blocking the event loop.
  * Allows the API to serve other requests while a worker thread handles execution.
  * Avoids requiring an immediate rewrite of synchronous agent modules.
* **Trade-off:**
  * Thread pools have finite capacity.
  * Long-running LLM or Docker calls can consume worker threads.
  * Thread offloading does not replace a dedicated background-job architecture.

### Docker-Based Execution Isolation
* **Decision:** Execute submitted Python programs in disposable containers with resource restrictions.
* **Rationale:**
  * Separates user code from the API process.
  * Limits resource consumption.
  * Disables network access.
  * Removes unnecessary Linux capabilities.
  * Uses temporary container lifecycles.
* **Trade-off:**
  * Docker startup introduces execution overhead.
  * Container isolation is not equivalent to a hardened hostile-code sandbox.
  * Production deployments may require gVisor, Firecracker, or another stronger isolation mechanism.

### AST-Assisted Complexity Analysis
* **Decision:** Combine static syntax inspection with LLM-generated explanations.
* **Rationale:**
  * AST inspection provides deterministic structural signals.
  * The LLM can explain algorithmic behavior in natural language.
  * Combining both approaches provides more context than a prompt-only estimate.
* **Trade-off:** Static syntax analysis cannot reliably infer complexity for every program. LLM-generated complexity classifications require validation.

### Centralized LLM Configuration
* **Decision:** Keep provider configuration and client initialization in `llm_client.py`.
* **Rationale:**
  * Prevents credentials and model settings from being duplicated.
  * Simplifies provider changes.
  * Makes environment-specific configuration explicit.
* **Trade-off:** All agents depend on a shared client interface. Changes to its contract must be coordinated.
