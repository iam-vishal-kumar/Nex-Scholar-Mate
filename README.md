<div align="center">

# 📄 Papyra AI

### AI-Powered RAG Research Paper Assistant

Understand, summarize, compare, and review academic research papers using Retrieval-Augmented Generation (RAG) and Google Gemini.

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-Backend-009688?logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-Frontend-646CFF?logo=vite&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-RAG-1C3C3C)
![Gemini](https://img.shields.io/badge/Google-Gemini-4285F4?logo=google&logoColor=white)
![FAISS](https://img.shields.io/badge/Vector_Store-FAISS-0467DF)

</div>

---

> **📌 Documentation status**
> This README documents only what is verifiable from the project source files reviewed so far:
> `main.py`, `requirements.txt`, `test_gemini.py`, `package.json`, `vite.config.js`, `index.html`, `.env`/`.env.example` key names, and the frontend `.gitignore`.
> Sections that depend on files not yet reviewed (route handlers, services, frontend `src/`) are marked **🔍 To be confirmed** rather than guessed.
> Legend: ✅ verified in source · 🔍 to be confirmed · 🚧 not implemented / planned.

---

## 📑 Table of Contents

1. [Introduction](#1-introduction)
2. [Project Overview](#2-project-overview)
3. [Key Features](#3-key-features)
4. [Screenshots](#4-screenshots)
5. [Technology Stack](#5-technology-stack)
6. [System Architecture](#6-system-architecture)
7. [RAG Architecture Diagram](#7-rag-architecture-diagram)
8. [How RAG Works](#8-how-rag-works)
9. [Project Folder Structure](#9-project-folder-structure)
10. [Installation and Setup](#10-installation-and-setup)
11. [Environment Variables](#11-environment-variables)
12. [Backend API Documentation](#12-backend-api-documentation)
13. [Frontend Setup](#13-frontend-setup)
14. [Database and Vector Store](#14-database-and-vector-store)
15. [Application Workflow](#15-application-workflow)
16. [Error Handling and Security](#16-error-handling-and-security)
17. [Future Improvements](#17-future-improvements)
18. [Author](#18-author)
19. [License](#19-license)

---

## 1. Introduction

**Papyra AI** is an AI-powered, RAG-based research paper assistant that helps students, researchers, and engineers read academic papers faster. It combines a **FastAPI** backend, a **React + Vite** frontend, **LangChain**, a **FAISS** vector index, and **Google Gemini** to support paper understanding, summarization, comparison, and literature review generation.

**Keywords:** research paper assistant, RAG, retrieval-augmented generation, academic paper summarizer, literature review generator, LangChain, Google Gemini, FAISS, FastAPI, React.

## 2. Project Overview

Reading and cross-referencing academic papers is time-consuming. Papyra AI addresses this by letting a user work with PDF research papers through an AI layer grounded in the paper content (RAG), rather than relying on the language model's general knowledge alone.

The backend is a FastAPI service exposing six route groups: health, documents, summarizer, comparison, literature review, and settings. The frontend is a React single-page application built with Vite and styled with Tailwind CSS.

> ⚠️ **Naming note:** the backend's FastAPI metadata currently reads *"ResearchMate AI API"* (see `main.py`). The project is named Papyra AI; the title strings should be updated for consistency. See [Future Improvements](#17-future-improvements).

## 3. Key Features

| Feature | Backend route module | Status |
|---|---|---|
| Service health check | `health` | ✅ Router registered in `main.py` · 🔍 behavior to be confirmed |
| Document handling (PDF) | `documents` | ✅ Router registered · 🔍 upload/index behavior to be confirmed |
| Paper summarization | `summarizer` | ✅ Router registered · 🔍 behavior to be confirmed |
| Paper comparison | `comparison` | ✅ Router registered · 🔍 behavior to be confirmed |
| Literature review generation | `literature_review` | ✅ Router registered · 🔍 behavior to be confirmed |
| Application settings | `settings` | ✅ Router registered · 🔍 behavior to be confirmed |
| Gemini LLM integration | `app/services/llm_service.py` (`get_gemini_model`) | ✅ Referenced by `test_gemini.py` |
| Root welcome endpoint `GET /` | `main.py` | ✅ Verified |
| Interactive API docs (Swagger UI) | FastAPI default | ✅ Enabled by default (not disabled in `main.py`) |
| Markdown rendering of AI output in UI | `react-markdown` + `remark-gfm` | ✅ Dependencies present · 🔍 usage to be confirmed |

## 4. Screenshots

> Replace the placeholders below with real screenshots (e.g., store them in `docs/screenshots/`).

| Dashboard | Document Upload |
|:---:|:---:|
| ![Dashboard](docs/screenshots/dashboard.png) | ![Upload](docs/screenshots/upload.png) |

| Summarizer | Paper Comparison |
|:---:|:---:|
| ![Summarizer](docs/screenshots/summarizer.png) | ![Comparison](docs/screenshots/comparison.png) |

| Literature Review | Settings |
|:---:|:---:|
| ![Literature Review](docs/screenshots/literature-review.png) | ![Settings](docs/screenshots/settings.png) |

## 5. Technology Stack

### Backend (from `requirements.txt`)

| Layer | Technology |
|---|---|
| Web framework | FastAPI, Uvicorn (`uvicorn[standard]`) |
| Config / validation | `python-dotenv`, `pydantic`, `python-multipart` |
| PDF processing | PyMuPDF (`pymupdf`), `pypdf` |
| RAG orchestration | LangChain, `langchain-community` |
| LLM | Google Gemini via `langchain-google-genai` |
| Embeddings | `sentence-transformers` via `langchain-huggingface` *(specific model name 🔍 to be confirmed)* |
| Vector store | FAISS (`faiss-cpu`) |

### Frontend (from `package.json`)

| Layer | Technology |
|---|---|
| UI library | React 19 (`react`, `react-dom`) |
| Build tool | Vite (`vite`, `@vitejs/plugin-react`) |
| Styling | Tailwind CSS 4 (`tailwindcss`, `@tailwindcss/vite`) |
| Routing | React Router (`react-router-dom`) |
| HTTP client | Axios |
| Icons | `lucide-react` |
| Markdown rendering | `react-markdown`, `remark-gfm` |
| Linting | Oxlint (`.oxlintrc.json`: React + Oxc plugins) |

## 6. System Architecture

```mermaid
flowchart LR
    U([User]) --> FE["React + Vite SPA<br/>(localhost:5173)"]
    FE -- "Axios / HTTP" --> API["FastAPI Backend<br/>(main.py)"]

    subgraph Routers["Registered API Routers"]
        direction TB
        R1[health]
        R2[documents]
        R3[summarizer]
        R4[comparison]
        R5[literature_review]
        R6[settings]
    end

    API --> Routers
    Routers --> SVC["Service layer<br/>(app/services — e.g. llm_service)"]
    SVC --> LLM["Google Gemini<br/>(langchain-google-genai)"]
    SVC --> VS[("FAISS vector index")]
    ENV[".env<br/>GEMINI_API_KEY, GEMINI_MODEL"] -.-> SVC
```

**CORS:** the backend only allows requests from `http://localhost:5173` and `http://127.0.0.1:5173` (verified in `main.py`).

## 7. RAG Architecture Diagram

> The components below are those confirmed by the dependency list and `test_gemini.py`. Internal parameters (chunk size, overlap, `k`, embedding model) are 🔍 to be confirmed.

```mermaid
flowchart TB
    subgraph Indexing["Document Indexing"]
        A[PDF upload] --> B["Text extraction<br/>(PyMuPDF / pypdf)"]
        B --> C["Chunking<br/>(LangChain)"]
        C --> D["Embeddings<br/>(sentence-transformers via langchain-huggingface)"]
        D --> E[("FAISS index")]
    end

    subgraph Query["Query Processing"]
        Q[User request] --> QE[Query embedding]
        QE --> S[Similarity search]
        E --> S
        S --> CTX[Retrieved context chunks]
        CTX --> P[Prompt construction]
        Q --> P
        P --> G["Google Gemini<br/>(GEMINI_MODEL)"]
        G --> R[Generated response]
    end
```

## 8. How RAG Works

**Retrieval-Augmented Generation** grounds a language model's answer in your own documents instead of relying only on what the model memorized during training.

### Document indexing
1. A PDF is uploaded and its text is extracted (PyMuPDF / pypdf are the installed PDF libraries).
2. The text is split into chunks.
3. Each chunk is converted into a vector using a sentence-transformers embedding model.
4. Vectors are stored in a FAISS index for fast similarity search.

### Query processing
1. The user's request is embedded with the same embedding model.
2. FAISS returns the most similar chunks.
3. Retrieved chunks and the request are combined into a prompt.
4. Google Gemini generates a response from that context.

> 🔍 **To be confirmed against `app/services/`:** exact chunking strategy, embedding model, number of retrieved chunks, prompt templates, and whether the index is persisted to disk.

## 9. Project Folder Structure

Only the files below were available for review. Top-level folder names (`backend/`, `frontend/`) are **assumed** — adjust them to match your repository.

```text
papyra-ai/
├── backend/
│   ├── main.py                    # ✅ FastAPI app, CORS, router registration
│   ├── requirements.txt           # ✅ Python dependencies
│   ├── test_gemini.py             # ✅ Gemini connectivity test script
│   ├── .env                       # ✅ Local secrets (must NOT be committed)
│   ├── .env.example               # ✅ Template (see section 11)
│   └── app/
│       ├── api/
│       │   └── routes/
│       │       ├── health.py              # 🔍 referenced in main.py
│       │       ├── documents.py           # 🔍 referenced in main.py
│       │       ├── summarizer.py          # 🔍 referenced in main.py
│       │       ├── comparison.py          # 🔍 referenced in main.py
│       │       ├── literature_review.py   # 🔍 referenced in main.py
│       │       └── settings.py            # 🔍 referenced in main.py
│       └── services/
│           └── llm_service.py             # 🔍 referenced in test_gemini.py
└── frontend/
    ├── index.html                 # ✅ Vite entry (loads /src/main.jsx)
    ├── package.json               # ✅ Scripts and dependencies
    ├── package-lock.json          # ✅
    ├── vite.config.js             # ✅ React + Tailwind plugins
    ├── .oxlintrc.json             # ✅ Lint configuration
    ├── .gitignore                 # ✅
    └── src/                       # 🔍 not reviewed
```

## 10. Installation and Setup

### Prerequisites (Windows)

| Tool | Notes |
|---|---|
| Python 3 | Required for the backend (exact version not pinned in the project) |
| Node.js + npm | A current LTS release is recommended for Vite |
| Git | For cloning the repository |
| Google Gemini API key | From [Google AI Studio](https://aistudio.google.com/) |

### 1. Clone the repository

```powershell
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>
```

### 2. Backend setup

```powershell
cd backend
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
copy .env.example .env
```

Open `.env` and set your real values (see [Environment Variables](#11-environment-variables)).

Start the API (run from the folder that contains `main.py`):

```powershell
uvicorn main:app --reload
```

The API will be available at `http://127.0.0.1:8000`, with Swagger UI at `http://127.0.0.1:8000/docs`.

### 3. Verify the Gemini connection (optional)

```powershell
python test_gemini.py
```

This invokes the model with a short RAG question and prints the response.

### 4. Frontend setup

Open a second terminal:

```powershell
cd frontend
npm install
npm run dev
```

The app runs at `http://localhost:5173`, which matches the origin allowed by the backend CORS configuration.

## 11. Environment Variables

Create `backend/.env` from the template below. The variable names come from the project's `.env` file.

### `.env.example`

```env
# Google Gemini
GEMINI_API_KEY=your_gemini_api_key_here
GEMINI_MODEL=your_gemini_model_name_here
```

| Variable | Required | Description |
|---|---|---|
| `GEMINI_API_KEY` | Yes | API key used to authenticate with Google Gemini |
| `GEMINI_MODEL` | Yes | Gemini model identifier used by the LLM service |

> 🔐 Never commit `.env`. See [Error Handling and Security](#16-error-handling-and-security).

## 12. Backend API Documentation

Base URL (local): `http://127.0.0.1:8000`
Interactive docs: `/docs` (Swagger UI) and `/redoc` (FastAPI defaults).

### Verified endpoint

| Method | Path | Description | Response |
|---|---|---|---|
| `GET` | `/` | Welcome / status message | `{"success": true, "message": "Welcome to ResearchMate AI API", "application": "ResearchMate AI", "status": "Running"}` |

### Registered routers

The following routers are included in `main.py`. Their individual paths, methods, and request/response schemas are defined in the route files and are **🔍 to be confirmed**. Until then, the authoritative reference is the generated Swagger UI at `/docs` while the server is running.

| Router | Module | Purpose (from module name) |
|---|---|---|
| `health_router` | `app.api.routes.health` | Health check |
| `documents_router` | `app.api.routes.documents` | Document management |
| `summarizer_router` | `app.api.routes.summarizer` | Summarization |
| `comparison_router` | `app.api.routes.comparison` | Paper comparison |
| `literature_review_router` | `app.api.routes.literature_review` | Literature review |
| `settings_router` | `app.api.routes.settings` | Settings |

## 13. Frontend Setup

| Command | Script (from `package.json`) | Purpose |
|---|---|---|
| `npm install` | — | Install dependencies |
| `npm run dev` | `vite` | Start the development server |
| `npm run build` | `vite build` | Create a production build in `dist/` |
| `npm run preview` | `vite preview` | Preview the production build locally |
| `npm run lint` | `oxlint` | Lint the code |

Vite is configured with the React plugin and the Tailwind CSS v4 Vite plugin (`vite.config.js`). The HTML entry loads `/src/main.jsx`.

> 🔍 The frontend `src/` folder (pages, components, API service, routes) was not reviewed, so the page list and the backend base URL used by Axios are not documented here. Also, `index.html` still uses the default `<title>frontend</title>` and `/favicon.svg`.

## 14. Database and Vector Store

| Item | Details |
|---|---|
| Relational / NoSQL database | None found in `requirements.txt` (no SQL or ORM dependency) |
| Vector store | **FAISS** (`faiss-cpu`) |
| Embeddings | `sentence-transformers` through `langchain-huggingface` |
| Index persistence | 🔍 To be confirmed (in-memory vs. saved to disk) |
| Embedding model name | 🔍 To be confirmed |

## 15. Application Workflow

```mermaid
sequenceDiagram
    actor User
    participant FE as React Frontend
    participant API as FastAPI Backend
    participant VS as FAISS
    participant LLM as Gemini

    User->>FE: Upload paper / choose action
    FE->>API: HTTP request (Axios)
    API->>VS: Index or retrieve relevant chunks
    VS-->>API: Context
    API->>LLM: Prompt with context
    LLM-->>API: Generated text
    API-->>FE: JSON response
    FE-->>User: Rendered Markdown output
```

> 🔍 This is the intended flow implied by the dependencies and router names. Exact request flow per feature should be confirmed against the route handlers.

## 16. Error Handling and Security

### Verified in source

| Area | Detail |
|---|---|
| CORS | Restricted to `http://localhost:5173` and `http://127.0.0.1:5173`; credentials allowed |
| Secrets | Gemini key and model are read from `.env` (via `python-dotenv`), not hard-coded in the files reviewed |
| Response shape | Root endpoint returns a `success` flag with a message |

### Security checklist

- [ ] **Add a root/backend `.gitignore`** that excludes `.env`, `venv/`, `__pycache__/`, and any saved vector index. The `.gitignore` provided for the backend was empty, and the frontend `.gitignore` does not list `.env`.
- [ ] **Rotate the Gemini API key** if `.env` was ever committed, pushed, or shared.
- [ ] Update `allow_origins` before any production deployment.

> 🔍 Error handling inside the route handlers and services (validation, file-type checks, upload size limits, API failure handling) was not reviewed and is not documented here.

## 17. Future Improvements

These are **proposals, not implemented features**.

| Area | Suggestion |
|---|---|
| Branding | Rename the "ResearchMate AI" strings in `main.py` to "Papyra AI" |
| Config | Make allowed CORS origins configurable through environment variables |
| Quality | Add automated tests (the repo currently has only a manual `test_gemini.py` script) |
| Deployment | Add Docker support and deployment instructions |
| Docs | Add real screenshots and a LICENSE file |
| Frontend | Replace the default page title and favicon in `index.html` |

## 18. Author

**<Your Name>**
AI/ML Engineer

- GitHub: [@your-username](https://github.com/your-username)
- LinkedIn: [your-profile](https://www.linkedin.com/in/your-profile)
- Email: your.email@example.com

## 19. License

License not yet specified. Add a `LICENSE` file (for example, MIT) and update this section, for instance:

```text
This project is licensed under the MIT License. See the LICENSE file for details.
```

---

<div align="center">

⭐ If you find Papyra AI useful, consider giving the repository a star.

</div>
