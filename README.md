# 🏥 Hospital Assistant RAG v3

**Production-oriented conversational hospital assistant** built with Retrieval-Augmented Generation (RAG), hybrid retrieval, cross-encoder reranking, and a fully API-driven, containerized architecture, **deployed on Google Cloud Run**.

Version 3 evolves the project from a single-file Streamlit prototype into a **modular, configurable, evaluated, Dockerized and cloud-deployed GenAI application**, powered by Qdrant, FastAPI, and Streamlit.

[![Python](https://img.shields.io/badge/Python-3.11-blue)]()
[![FastAPI](https://img.shields.io/badge/FastAPI-Backend-009688)]()
[![Streamlit](https://img.shields.io/badge/Streamlit-Frontend-FF4B4B)]()
[![Qdrant](https://img.shields.io/badge/Qdrant-Vector%20DB-DC244C)]()
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED)]()
[![GCP](https://img.shields.io/badge/GCP-Cloud%20Run-4285F4)]()
[![RAGAS](https://img.shields.io/badge/Evaluation-RAGAS-orange)]()

---

## 🌐 Live Demo

| | Link |
|---|---|
| **App (Streamlit)** | https://hospital-streamlit-376392493648.asia-south1.run.app/ |
| **API docs (Swagger)** | https://hospital-fastapi-376392493648.asia-south1.run.app/docs |

> ⏳ The demo runs on a free cloud trial with scale-to-zero. The first request after idle can take **30 to 60 seconds** while the embedding and reranker models load, and the link may go offline when the trial ends.

**Headline result:** moving from plain semantic search to **hybrid retrieval + reranking** raised **context precision from 0.555 to about 0.86** on a 22-question RAGAS set, with a trade-off in faithfulness and latency (see [Evaluation](#-rag-evaluation)).

---

## 🎥 Demo Video

Conversational Q&A, retrieval-mode switching, reranking, source transparency, and Docker deployment in action:

https://github.com/user-attachments/assets/f8bbf594-13f5-4835-bd0d-acb2c29ba24b

**▶️ [Open the demo video in a new tab](https://github.com/user-attachments/assets/f8bbf594-13f5-4835-bd0d-acb2c29ba24b)**

---

## 📸 Screenshots

### 💬 Conversational Chat Interface

![Hospital Assistant Chat](https://github.com/Namitha-C-Anto/hospital-assistant-v3/raw/main/assets/hospital-assistant-chat.png)

A welcome screen with guided example questions, live retrieval-mode/LLM configuration in the sidebar, and grounded, hospital-policy-aware answers.

### 🗂️ Multi-Chat Management

![Multi-chat management](https://github.com/Namitha-C-Anto/hospital-assistant-v3/raw/main/assets/multi-chat-management.png)

Multiple persistent conversations with full chat history, so users can keep separate threads for different topics.

### 🗑️ Chat Deletion Confirmation

![Delete chat confirmation](https://github.com/Namitha-C-Anto/hospital-assistant-v3/raw/main/assets/delete-chat-confirmation.png)

Guarded chat-deletion flow to prevent accidental loss of conversation history.

### ⚙️ Retrieval Mode & Reranker Settings

![Retrieval mode and reranker settings](https://github.com/Namitha-C-Anto/hospital-assistant-v3/raw/main/assets/retrieval-mode-reranker-settings.png)

Users can switch between **Semantic**, **Semantic + Reranker**, **Hybrid**, and **Hybrid + Reranker** retrieval modes directly from the UI.

### 🤖 LLM Provider & Model Selection

![LLM provider and model selection](https://github.com/Namitha-C-Anto/hospital-assistant-v3/raw/main/assets/llm-provider-model-selection.png)

Swap between LLM providers and models at runtime without touching the underlying RAG pipeline.

### 📋 Retrieved Sources Panel

![Retrieved sources](https://github.com/Namitha-C-Anto/hospital-assistant-v3/raw/main/assets/retrieved-sources.png)

Every answer is paired with the retrieved source documents, chunk rank, and page number for full traceability.

### ⚡ FastAPI Swagger UI

![FastAPI UI](https://github.com/Namitha-C-Anto/hospital-assistant-v3/raw/main/assets/fastapi-api-ui.png)
![FastAPI Schemas](https://github.com/Namitha-C-Anto/hospital-assistant-v3/raw/main/assets/fastapi-api-schemas.png)

Auto-generated OpenAPI documentation for the `/health` and `/chat` endpoints, including request/response schemas.

### 🐳 Docker Deployment

![Docker images](https://github.com/Namitha-C-Anto/hospital-assistant-v3/raw/main/assets/docker_images.png)
![Docker containers](https://github.com/Namitha-C-Anto/hospital-assistant-v3/raw/main/assets/docker-containers.png)
![Docker logs](https://github.com/Namitha-C-Anto/hospital-assistant-v3/raw/main/assets/docker-logs.png)

Streamlit, FastAPI, and Qdrant running as independent, orchestrated Docker Compose services with live container logs (captured during local development, before the vector database moved to Qdrant Cloud).

---

## ✨ Key Features

- 🧠 **End-to-end RAG** for hospital policy and patient-service questions
- 🗄️ **Qdrant vector database** for persistent, production-grade vector storage (Qdrant Cloud in production)
- 🔎 **Semantic retrieval** using Qdrant
- 🔀 **Hybrid retrieval** using Qdrant + BM25
- 🏆 **Reciprocal Rank Fusion (RRF)** for merging hybrid results
- 🎯 **Optional cross-encoder reranking** for semantic or hybrid retrieval
- 📋 **Retrieval/source metadata** displayed in the UI (document, page, chunk rank)
- 🤖 **Multiple LLM providers and models** selectable at runtime through the UI
- ⚡ **FastAPI REST API** with dependency injection and lifespan management
- 💬 **Streamlit conversational interface** with multi-chat management
- 📝 **Structured terminal logging**
- 🧪 **Automated tests** for API and Qdrant functionality
- 📊 **RAGAS evaluation** with experiment tracking (7 recorded runs)
- 🐳 **Docker and Docker Compose** for one-command local deployment
- ☁️ **Cloud deployment** on Google Cloud Run with Cloud Build, Artifact Registry and Secret Manager
- 🔐 **Environment-based API key configuration**

---

## 🏗️ Architecture

```
                        User
                          │
                          ▼
                 ┌─────────────────┐
                 │    Streamlit    │
                 │    Frontend     │
                 └────────┬────────┘
                          │
                      HTTP / REST
                          │
                          ▼
                 ┌─────────────────┐
                 │     FastAPI     │
                 │     Backend     │
                 └────────┬────────┘
                          │
                          ▼
                 ┌─────────────────┐
                 │   RAGService    │
                 └────────┬────────┘
                          │
              ┌───────────┴───────────┐
              │                       │
              ▼                       ▼
       Retrieval Strategy       LLM Provider
              │                  + Model
    ┌─────────┴─────────┐
    │                   │
    ▼                   ▼
Semantic             Hybrid
    │                   │
 Qdrant          ┌──────┴──────┐
    │             │             │
    │          Qdrant          BM25
    │             │             │
    │             └──────┬──────┘
    │                    │
    │                   RRF
    │                    │
    └──────────┬─────────┘
               │
               ▼
        Optional Reranker
               │
               ▼
        Top-K Documents
               │
               ▼
       Retrieved Context
               │
               ▼
          Selected LLM
               │
               ▼
       Answer + Metadata
```

### 📄 Document Ingestion

Run once (and whenever the documents change) with `python build_db.py`:

```
Hospital Documents → Loading → Text Extraction → Splitting → Embeddings
                                                            ↓
                                             ┌──────────────┴──────────────┐
                                             ▼                             ▼
                                        Qdrant Vector Store              BM25
```

### 🔍 Retrieval Pipeline

**Semantic:** `Query → Embedding → Qdrant Similarity Search → Optional Reranker → Top-K Context`

**Hybrid:** `Query → [Qdrant Search ‖ BM25 Search] → RRF → Deduplication → Optional Reranker → Top-K Context`

Retrieval mode is configurable (`qdrant` or `hybrid`), and reranking is **independent** of retrieval mode: it can be toggled on for either.

---

## ☁️ Cloud Deployment (GCP)

The application runs as two independent Cloud Run services, with the vector database hosted separately so the app containers stay stateless.

| Component | Where it runs |
|---|---|
| Streamlit UI | Cloud Run service |
| FastAPI + RAG service | Cloud Run service (4 GiB memory for the embedding and reranker models) |
| Vector database | Qdrant Cloud (free cluster) |
| Container images | Built with Cloud Build, stored in Artifact Registry |
| API keys | Secret Manager (never baked into images or committed to Git) |

**Design notes**

- The ingestion script (`build_db.py`) runs from a laptop or a job against the same cloud collection the API reads from.
- Instances are capped (`--max-instances 1`) and scale to zero, which keeps cost near zero on a free trial.
- Streamlit finds the API through the `FASTAPI_URL` environment variable.

**Deployment outline**

```bash
# Build the images in the cloud
gcloud builds submit --tag <region>-docker.pkg.dev/<project>/<repo>/fastapi .
gcloud builds submit --config cloudbuild-streamlit.yaml .   # uses Dockerfile.streamlit

# Deploy FastAPI (env vars and secrets passed at deploy time)
gcloud run deploy hospital-fastapi \
  --image <fastapi-image> --port 8000 --memory 4Gi --cpu 2 \
  --max-instances 1 --set-env-vars "QDRANT_URL=...,RETRIEVAL_MODE=hybrid,..." \
  --set-secrets "QDRANT_API_KEY=QDRANT_API_KEY:latest,OPENROUTER_API_KEY=OPENROUTER_API_KEY:latest,..."

# Deploy Streamlit, pointing at the FastAPI service URL
gcloud run deploy hospital-streamlit \
  --image <streamlit-image> --port 8501 --memory 1Gi \
  --set-env-vars "FASTAPI_URL=<fastapi-service-url>"
```

---

## 🎯 Reranking

Retrieved documents can optionally be reranked with a cross-encoder:

```
Default model: BAAI/bge-reranker-base
```

Controlled via `USE_RERANKER`, `RERANKER_MODEL`, `RERANKER_TOP_N`.

---

## 🤖 Multiple LLM Providers & Models

Supported providers: **Groq**, **OpenAI**, **OpenRouter**, selectable through the UI/API without changing pipeline code. The selected LLM receives the user question, conversation history, and retrieved context, and returns a grounded answer with source metadata.

---

## ⚡ FastAPI Backend

A dedicated `RAGService` separates API handling from RAG logic, wired up via **FastAPI lifespan** initialization and **dependency injection**.

| Endpoint | Purpose |
|---|---|
| `GET /health` | Health check |
| `POST /chat` | Chat with the assistant (question, provider, model, retrieval mode, reranker toggle, history) |
| `/docs` | Swagger / OpenAPI documentation |

---

## 🗄️ Qdrant Vector Database

Version 3 **migrated the vector store from FAISS to Qdrant**. During local development Qdrant ran as an independent Docker service with persistent storage that survives container recreation. In production the app uses a managed **Qdrant Cloud** cluster, so the application containers stay stateless and the same collection serves both the ingestion script and the deployed API.

---

## 🐳 Docker Architecture

| Service | Purpose | Port |
| --------- | ----------------------- | ---- |
| Streamlit | User interface | 8501 |
| FastAPI | REST API + RAG service | 8000 |
| Qdrant (local dev only) | Vector database | 6333 |

Services communicate using Docker Compose service names rather than `localhost`. For cloud runs, `docker-compose.yml` passes `QDRANT_URL` and `QDRANT_API_KEY` to the FastAPI container instead of starting a local Qdrant.

---

## 📊 RAG Evaluation

Evaluation is powered by **RAGAS** across **22 test questions** covering hospital policy and patient-service scenarios (`dataset_v2`), using `sentence-transformers/all-mpnet-base-v2` embeddings. The same dataset is reused across pipeline versions to track quality regressions and improvements over time.

### Metrics

| Metric | Purpose |
|---|---|
| Faithfulness | Whether the answer is supported by retrieved context |
| Answer Relevancy | How well the answer addresses the question |
| Context Precision | Relevance of retrieved documents |
| Context Recall | Whether the required information was retrieved |

### Experiment Results

*(source: [`evaluate/evaluation_results/experiment_summary.csv`](evaluate/evaluation_results/experiment_summary.csv))*

| Experiment | Retrieval | Reranker | Generation LLM | Faithfulness | Answer Relevancy | Context Precision | Context Recall | Avg. Pipeline Latency (s) |
|---|---|---|---|---|---|---|---|---|
| `faiss_...no_reranker` | FAISS (semantic) | ❌ | gpt-4o-mini | 0.961 | 0.914 | 0.555 | 0.955 | 1.91 |
| `hybrid_20260712_..._reranker` | Hybrid (Qdrant + BM25) | ✅ BAAI/bge-reranker-base | gpt-4o-mini | 0.879 | 0.906 | 0.853 | 0.909 | 10.13 |
| `hybrid_20260713_..._reranker` | Hybrid | ✅ | gpt-4o-mini | 0.841 | 0.910 | 0.863 | 0.864 | 5.24 |
| `hybrid_20260714_..._reranker` | Hybrid | ✅ | gpt-4o-mini | 0.878 | 0.890 | 0.857 | 0.864 | 5.91 |
| `hybrid_20260822_004553_reranker` | Hybrid | ✅ | qwen/qwen3-235b-a22b | 0.817 | 0.932 | 0.861 | 0.864 | 16.09 |
| `hybrid_20260822_012606_reranker` | Hybrid | ✅ | openai/gpt-oss-120b | 0.853 | **0.944** | 0.853 | 0.877 | 15.24 |
| `hybrid_20260822_015905_reranker` (top_k=20) | Hybrid | ✅ | openai/gpt-oss-120b | 0.827 | 0.873 | 0.855 | 0.864 | 14.47 |

**Takeaways**

- Pure semantic (FAISS) retrieval gives the highest **context recall** (0.955) but the weakest **context precision** (0.555): it pulls in a lot of irrelevant context.
- Adding **hybrid retrieval + reranking** roughly **doubles context precision** (0.85 to 0.86 vs. 0.555), so the LLM sees much cleaner context.
- **The trade-off:** faithfulness dropped from 0.961 to roughly 0.82 to 0.88, and latency rose from about 2s to 5 to 16s. The cross-encoder pass is the main latency cost, and larger LLMs add more.
- Swapping the generation LLM (`gpt-4o-mini` → `qwen3-235b` / `gpt-oss-120b`) shifts the faithfulness/relevancy balance and significantly raises latency and token usage, which is useful for comparing cost and quality across providers before choosing a production model.
- Each run captures retrieval, generation, prompt, and reranker latency, plus full token accounting, enabling data-driven configuration decisions rather than guesswork.

**Caveats:** the first row uses FAISS rather than Qdrant semantic search, so that comparison changes the vector store as well as the retrieval strategy, and 22 questions is a small set. Treat the numbers as directional.

### Evaluation Pipeline Outputs

- Per-question RAGAS metrics
- Overall experiment summaries (CSV)
- JSON experiment metadata
- Retrieval / generation / reranker latency breakdowns
- Token usage statistics

---

## 🧪 Testing

Automated tests cover API and Qdrant functionality:

- Chat endpoint
- Health endpoint
- Qdrant connectivity, collection, search, retrieval, retriever

```bash
pytest
```

---

## 🛠️ Tech Stack

| Category | Technology |
|---|---|
| Language | Python |
| RAG Framework | LangChain |
| Vector Database | Qdrant (Qdrant Cloud in production) |
| Embeddings | Hugging Face / Sentence Transformers |
| Keyword Retrieval | BM25 |
| Hybrid Retrieval | Qdrant + BM25 + RRF |
| Reranker | `BAAI/bge-reranker-base` |
| LLM Providers | Groq, OpenAI, OpenRouter |
| Backend | FastAPI |
| Frontend | Streamlit |
| Evaluation | RAGAS |
| PDF Processing | PyMuPDF |
| Testing | Pytest |
| Containerization | Docker |
| Orchestration | Docker Compose |
| Cloud | Google Cloud Run, Cloud Build, Artifact Registry, Secret Manager |
| Version Control | Git & GitHub |

---

## 📂 Project Structure

```
hospital-assistant-v3/
│
├── app/
│   ├── api/routes.py
│   ├── schemas/chat.py
│   ├── services/rag_service.py
│   ├── dependencies.py
│   └── main.py
│
├── assets/              # Screenshots + demo video
├── docs/                # Source hospital documents
├── evaluate/            # RAGAS evaluation pipeline + results
├── llm/                 # LLM provider integrations
├── memory/              # Conversation memory
├── prompts/             # Prompt templates
│
├── rag/
│   ├── builder.py
│   ├── embeddings.py
│   ├── generation.py
│   ├── initializer.py
│   ├── loader.py
│   ├── models.py
│   ├── pipeline.py
│   ├── qdrant_retriever.py
│   ├── qdrant_store.py
│   ├── reranker.py
│   ├── retrieval.py
│   ├── retriever.py
│   ├── rrf.py
│   ├── splitter.py
│   └── storage.py
│
├── tests/                # Pytest suite (API + Qdrant)
├── ui/                   # Streamlit UI
├── utils/
│
├── app.py
├── build_db.py           # One-time ingestion into Qdrant
├── config.py
├── Dockerfile
├── Dockerfile.streamlit
├── docker-compose.yml
├── pyproject.toml
├── requirements.txt
└── README.md
```

---

## ⚙️ Configuration

Configuration is environment-variable driven.

```bash
# Qdrant Cloud
QDRANT_URL
QDRANT_API_KEY

# RAG
DATASET
EMBEDDING_MODEL
CHUNK_SIZE
CHUNK_OVERLAP
TOP_K

# Retrieval: supported values: qdrant | hybrid
RETRIEVAL_MODE

# Reranking
RERANKER_MODEL
RERANKER_TOP_N
USE_RERANKER

# LLM
LLM_PROVIDER
LLM_MODEL
TEMPERATURE

# Frontend
FASTAPI_URL

# API Keys
GROQ_API_KEY
OPENAI_API_KEY
OPENROUTER_API_KEY
```

API keys are loaded through environment variables (Secret Manager in the cloud) and are never hardcoded or logged. Never commit your `.env` file.

---

## 🚀 Running the Project

**Prerequisites:** Docker, a Qdrant Cloud cluster (the free tier is enough), and at least one LLM provider key.

### 1. Clone

```bash
git clone https://github.com/Namitha-C-Anto/hospital-assistant-v3.git
cd hospital-assistant-v3
```

### 2. Configure Environment

Create a `.env` file with the variables listed in [Configuration](#️-configuration): your `QDRANT_URL`, `QDRANT_API_KEY`, at least one LLM key, and the RAG settings.

### 3. Build the Index (once)

Loads the documents in `docs/`, embeds them, and writes them to your Qdrant collection:

```bash
python build_db.py
```

### 4. Run with Docker Compose

```bash
docker compose up --build
```

| Service | URL |
|---|---|
| Streamlit | http://localhost:8501 |
| FastAPI | http://localhost:8000 |
| Swagger | http://localhost:8000/docs |

---

## 🆕 What Changed From v1 → v2 → v3

This project has evolved through three iterations, each adding a distinct layer of production maturity.

### 🔹 v1: [hospital-assistant-rag](https://github.com/Namitha-C-Anto/hospital-assistant-rag) (Foundation)
The original prototype focused on core RAG mechanics:
- PDF ingestion and recursive text chunking
- HuggingFace embeddings + **FAISS** vector store
- Basic semantic retrieval
- Session-based conversational memory
- Single-file Streamlit chat interface
- No evaluation, no reranking, no hybrid search

### 🔹 v2: [hospital-assistant-rag-v2](https://github.com/Namitha-C-Anto/hospital-assistant-rag-v2) (Retrieval Quality)
Building on v1, v2 focused on improving **retrieval and answer quality**:
- **Hybrid retrieval**: FAISS + BM25 combined via **Reciprocal Rank Fusion (RRF)**
- **Cross-encoder reranking** (`BAAI/bge-reranker-base`)
- **Source attribution**: page + document shown alongside answers
- **RAGAS evaluation framework** introduced (faithfulness, relevancy, precision, recall)
- Multi-chat Streamlit UI (create/switch/rename/delete conversations)
- Modular `rag/`, `llm/`, `memory/`, `prompts/`, `evaluate/` package structure
- Deployed to Streamlit Community Cloud

### 🔹 v3: hospital-assistant-v3 (this repo), Production Architecture
v3 turns the v2 prototype into a **modular, API-driven, configurable, containerized and cloud-deployed application**:
- **Migrated vector store: FAISS → Qdrant**, with persistent Docker-native storage locally and **Qdrant Cloud** in production
- **New FastAPI backend** with `RAGService`, dependency injection, lifespan events, `/health` and `/chat` endpoints, and Swagger/OpenAPI docs. The UI now talks to a real REST API instead of calling the pipeline in-process
- **Decoupled frontend**: Streamlit now consumes the FastAPI backend over HTTP instead of running the pipeline directly
- **Multiple LLM providers & models selectable at runtime** (Groq, OpenAI, OpenRouter); v2 was OpenAI-only
- **Configurable retrieval modes** (`qdrant` semantic vs. `hybrid`) toggled live from the UI, with reranking as an **independent, composable** option for either mode
- **Full Docker Compose orchestration**: Streamlit and FastAPI (plus local Qdrant for development) run as separate, networked services; v2 had no containerization
- **Cloud deployment on Google Cloud Run** using Cloud Build, Artifact Registry and Secret Manager
- **Structured terminal logging** and centralized error handling at the API/service boundary
- **Expanded automated test suite** covering both API endpoints and Qdrant connectivity/search/retrieval
- **Deeper evaluation tooling**: experiment-tracked RAGAS runs (7 recorded experiments) capturing latency breakdowns (pipeline, retrieval, generation, reranker), token usage, and per-configuration comparisons, beyond v2's single-run metrics table
- **Environment-based configuration** across RAG, retrieval, reranking, LLM, and API-key settings, replacing v2's simpler `.env`

**In short:** v1 proved the concept, v2 made retrieval and evaluation rigorous, and v3 makes the system deployable, observable, and configurable: the shape of a real production service.

---

## ⚠️ Known Limitations

- No user authentication; the public demo can be used by anyone with the link.
- Conversation memory is in-process, so it is lost on restart and does not scale across instances.
- Cold starts are slow because the embedding and reranker models load on the first request.
- The evaluation set is small (22 questions), and documents are PDF only.

---

## 🚀 Future Improvements

The current architecture provides a foundation for further production enhancements.

- 📄 **Multi-Format Document Ingestion**: extend beyond PDF to support CSV, TXT, and other document types, with format-aware parsing and routing at ingestion time.
- 🗃️ **Structured Data Retrieval (NL-to-SQL)**: enable natural language querying of structured data (e.g., patient records, appointment schedules) by generating and validating SQL against a relational database, using schema embeddings to ground query generation.
- 🔎 **Metadata Filtering**: filter retrieved documents using metadata such as department, document type, category, or other attributes.
- ✍️ **Query Rewriting**: rewrite conversational or ambiguous queries before retrieval to improve retrieval quality.
- 🧠 **Agentic RAG**: introduce an orchestration agent that routes between document retrieval and structured data sources (e.g., SQL databases), enabling tool selection, multi-step reasoning, and hybrid structured/unstructured question answering.
- 🔐 **User Authentication**: add login and session management to support multiple distinct users securely.
- 💾 **Persistent & Scalable Memory**: replace in-process session state with a Redis-backed conversation store (fast, TTL-based active session memory) paired with a relational database such as SQL Server/PostgreSQL for permanent, per-user chat history, enabling multi-user support, horizontal scaling across multiple backend instances, and session recovery after restarts.
- 📱 **React Native Frontend**: replace/supplement the current Streamlit UI with a mobile-first React Native client.
- ☁️ **Multi-Cloud & Managed LLM Platforms**: the app already runs on GCP Cloud Run; next steps are a second deployment on AWS or Azure and integrating a cloud-native LLM platform such as Amazon Bedrock, Google Vertex AI, or Azure AI Foundry.
- 🔄 **CI/CD Pipeline**: automate testing, image builds and deployment using GitHub Actions on push/PR.
- 📝 **File-Based Logging**: persist application logs to rotating log files for production troubleshooting and auditing.
- 📈 **Observability**: add metrics, tracing, latency monitoring, and production dashboards.
- 📊 **Advanced Evaluation**: expand the evaluation dataset and systematically compare retrieval, reranking, and LLM configurations.

---

## 🎯 Project Objective

The goal of this project is to demonstrate how a document-based RAG prototype can be transformed into a **modular, configurable, evaluated, API-driven, containerized and cloud-deployed GenAI application**, focusing on practical RAG engineering (retrieval strategy selection, hybrid search, RRF, reranking, evaluation, API architecture, testing, logging, and deployment) rather than LLM integration alone.

---

## 👩‍💻 Author

**Namitha C Anto**
GenAI / AI Engineering Portfolio Project

- **GitHub:** [Namitha-C-Anto/hospital-assistant-v3](https://github.com/Namitha-C-Anto/hospital-assistant-v3)
- **v2:** [hospital-assistant-rag-v2](https://github.com/Namitha-C-Anto/hospital-assistant-rag-v2)
- **v1:** [hospital-assistant-rag](https://github.com/Namitha-C-Anto/hospital-assistant-rag)
