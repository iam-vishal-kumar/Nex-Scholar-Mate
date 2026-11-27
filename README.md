<div align="center">

<img src="https://img.shields.io/badge/📄-Nex-Schlor-Mate-4f46e5?style=for-the-badge&labelColor=1e1b4b" alt="Papyra AI" height="46"/>

# Papyra AI

### AI-Powered RAG Research Paper Assistant

**Upload research papers. Ask questions. Summarize, compare, and review literature — grounded in your own documents.**

<br/>

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-Backend-009688?style=flat-square&logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-Build-646CFF?style=flat-square&logo=vite&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-RAG-1C3C3C?style=flat-square)
![Gemini](https://img.shields.io/badge/Google_Gemini-LLM-4285F4?style=flat-square&logo=google&logoColor=white)
![FAISS](https://img.shields.io/badge/FAISS-Vector_Store-0467DF?style=flat-square)
![Status](https://img.shields.io/badge/Status-In_Development-f59e0b?style=flat-square)

<br/>

[✨ Features](#3-key-features) •
[🖼️ Screenshots](#4-screenshots) •
[🏗️ Architecture](#6-system-architecture) •
[🧠 How RAG Works](#8-how-rag-works) •
[🚀 Quick Start](#10-installation-and-setup) •
[📡 API](#12-backend-api-documentation)

</div>

---

> ### 🔎 How to read the status markers
> This README only documents what could be confirmed from the project files reviewed.
>
> | Marker | Meaning |
> |:---:|---|
> | ✅ | Verified in source code or config files |
> | 🖼️ | Visible in the UI screenshots, not yet checked in code |
> | 🔍 | Pending review (file not yet reviewed) — intentionally not guessed |
> | 🚧 | Planned / not implemented |

---

## 📑 Table of Contents

<details open>
<summary><b>Click to expand / collapse</b></summary>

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

</details>

---

## 1. Introduction

**Papyra AI** is an AI-powered **Retrieval-Augmented Generation (RAG)** research paper assistant. It helps students, researchers, and engineers **understand, summarize, compare, and review academic papers** faster by grounding a large language model (Google Gemini) in the content of the papers they upload.

Built with a **FastAPI** backend, a **React + Vite + Tailwind CSS** frontend, **LangChain**, **sentence-transformers** embeddings, and a **FAISS** vector index.

> **Keywords:** research paper assistant · RAG · retrieval-augmented generation · academic paper summarizer · literature review generator · paper comparison · LangChain · Google Gemini · FAISS · FastAPI · React

## 2. Project Overview

| | |
|---|---|
| **Problem** | Reading and cross-referencing academic papers is slow, and general-purpose chatbots answer from memory instead of from your papers. |
| **Solution** | Index uploaded PDFs into a vector store, retrieve the most relevant passages for each request, and let Gemini generate answers from that context. |
| **Backend** | FastAPI service with six registered route groups: `health`, `documents`, `summarizer`, `comparison`, `literature_review`, `settings` ✅ |
| **Frontend** | React 19 single-page app (Vite, Tailwind CSS 4, React Router, Axios) ✅ |
| **LLM** | Google Gemini via `langchain-google-genai` ✅ |
| **Retrieval** | `sentence-transformers` embeddings + FAISS (CPU) ✅ |

> ⚠️ **Naming note:** the backend's FastAPI metadata still says *"ResearchMate AI"* in `main.py` (API title and the `GET /` response). See [Future Improvements](#17-future-improvements).

## 3. Key Features

| | Feature | What it does | Backend module | Status |
|:---:|---|---|---|:---:|
| 📤 | **Document upload** | Drag-and-drop PDF upload; the UI states a 50MB limit | `documents` | ✅ router · 🖼️ UI |
| 💬 | **Research Chat** | Ask questions about papers, scope to one document or *All Documents*, view *Sources* | 🔍 not among the six routers | 🖼️ UI |
| 📝 | **AI Summarizer** | Summaries in **Short / Medium / Detailed** length, with *Copy* | `summarizer` | ✅ router · 🖼️ UI |
| ⚖️ | **Paper Comparison** | Compare **Paper 1 vs Paper 2** side by side | `comparison` | ✅ router · 🖼️ UI |
| 📚 | **Literature Review** | Generate a review from selected documents with an optional *Focus Area* | `literature_review` | ✅ router · 🖼️ UI |
| ⚙️ | **Settings** | Application settings page | `settings` | ✅ router · 🔍 behavior |
| ❤️ | **Health check** | Service health endpoint | `health` | ✅ router · 🔍 behavior |
| 🌗 | **Light/Dark toggle** | Theme switch in the header | Frontend | 🖼️ UI |
| 🧾 | **Markdown output** | AI responses rendered as Markdown (GFM) | `react-markdown`, `remark-gfm` | ✅ deps · 🔍 usage |
| 📖 | **Interactive API docs** | Swagger UI at `/docs` | FastAPI default | ✅ |

## 4. Screenshots

<div align="center">

### 🏠 Dashboard
<img src="docs/screenshots/dashboard.png" alt="Papyra AI Dashboard" width="92%"/>

<br/><br/>

### 💬 Research Chat
*Ask questions about your papers, optionally scoped to a single document, with a **Sources** dropdown under each answer.*

<img src="docs/screenshots/research-chat.png" alt="Research Chat" width="92%"/>

<br/><br/>

### 📤 Document Management
*Drag-and-drop PDF upload and a list of uploaded documents.*

<img src="docs/screenshots/documents.png" alt="Document Management" width="92%"/>

<br/><br/>

### 📝 AI Summarizer
*Pick a document and a summary length — **Short**, **Medium**, or **Detailed**.*

<img src="docs/screenshots/summarizer.png" alt="AI Summarizer" width="92%"/>

<br/><br/>

### ⚖️ Paper Comparison
*Select two papers and compare them side by side.*

<img src="docs/screenshots/comparison.png" alt="Paper Comparison" width="92%"/>

<br/><br/>

### 📚 Literature Review
*Select documents, add an optional focus area, and generate a literature review.*

<img src="docs/screenshots/literature-review.png" alt="Literature Review" width="92%"/>

</div>

> A **Settings** page exists in the sidebar; its screenshot has not been added yet.

## 5. Technology Stack

### 🐍 Backend — from `requirements.txt` ✅

| Layer | Technology |
|---|---|
| **Web framework** | FastAPI · Uvicorn (`uvicorn[standard]`) |
| **Config & validation** | `python-dotenv` · `pydantic` · `python-multipart` |
| **PDF processing** | PyMuPDF (`pymupdf`) · `pypdf` |
| **RAG orchestration** | LangChain · `langchain-community` |
| **LLM** | Google Gemini via `langchain-google-genai` |
| **Embeddings** | `sentence-transformers` via `langchain-huggingface` *(model name 🔍)* |
| **Vector store** | FAISS (`faiss-cpu`) |

### ⚛️ Frontend — from `package.json` ✅

| Layer | Technology |
|---|---|
| **UI library** | React 19 |
| **Build tool** | Vite + `@vitejs/plugin-react` |
| **Styling** | Tailwind CSS 4 (`@tailwindcss/vite`) |
| **Routing** | React Router (`react-router-dom`) |
| **HTTP client** | Axios |
| **Icons** | `lucide-react` |
| **Markdown** | `react-markdown` · `remark-gfm` |
| **Linting** | Oxlint (React + Oxc plugins) |

## 6. System Architecture

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Inter, Segoe UI, sans-serif", "primaryColor": "#ede9fe", "primaryBorderColor": "#4f46e5", "lineColor": "#6366f1"}}}%%
flowchart TB
    USER(["👤 User<br/>Researcher / Student"]):::user

    subgraph CLIENT["🖥️ Client — React 19 + Vite + Tailwind"]
        direction LR
        UI["Pages<br/>Dashboard · Chat · Documents<br/>Summarizer · Comparison<br/>Literature Review · Settings"]:::fe
        AX["Axios HTTP client<br/>localhost:5173"]:::fe
        UI --> AX
    end

    subgraph SERVER["⚙️ Backend — FastAPI (main.py)"]
        direction TB
        CORS["CORS middleware<br/>allows localhost:5173"]:::be
        subgraph ROUTES["Registered Routers"]
            direction LR
            R1["health"]:::route
            R2["documents"]:::route
            R3["summarizer"]:::route
            R4["comparison"]:::route
            R5["literature_review"]:::route
            R6["settings"]:::route
        end
        SVC["🧩 Service layer<br/>app/services — llm_service"]:::be
        CORS --> ROUTES --> SVC
    end

    subgraph AI["🧠 AI & Retrieval Layer"]
        direction LR
        PDF["PDF text extraction<br/>PyMuPDF · pypdf"]:::ai
        EMB["Embeddings<br/>sentence-transformers"]:::ai
        VEC[("FAISS<br/>vector index")]:::store
        PDF --> EMB --> VEC
    end

    GEM["✨ Google Gemini<br/>langchain-google-genai"]:::ext
    ENV[/".env<br/>GEMINI_API_KEY · GEMINI_MODEL"/]:::cfg

    USER --> UI
    AX -- "HTTP / JSON" --> CORS
    SVC <--> AI
    SVC <-- "prompt + context" --> GEM
    ENV -.-> SVC

    classDef user fill:#1e1b4b,stroke:#1e1b4b,color:#ffffff;
    classDef fe fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e;
    classDef be fill:#ede9fe,stroke:#4f46e5,color:#1e1b4b;
    classDef route fill:#c7d2fe,stroke:#4f46e5,color:#1e1b4b;
    classDef ai fill:#dcfce7,stroke:#16a34a,color:#14532d;
    classDef store fill:#fef9c3,stroke:#ca8a04,color:#713f12;
    classDef ext fill:#fee2e2,stroke:#dc2626,color:#7f1d1d;
    classDef cfg fill:#f3f4f6,stroke:#6b7280,color:#111827;
```

| Layer | Responsibility |
|---|---|
| **Client** | UI, routing, Markdown rendering, HTTP calls |
| **API** | Request routing, CORS (allows `http://localhost:5173` and `http://127.0.0.1:5173`) ✅ |
| **Service layer** | LLM access (`get_gemini_model` in `app/services/llm_service.py` ✅); other services 🔍 |
| **AI & retrieval** | PDF → text → embeddings → FAISS |
| **External** | Google Gemini API |

## 7. RAG Architecture Diagram

> Components below are confirmed by the dependency list and `test_gemini.py`. Parameters such as chunk size, overlap, top-k, and the embedding model name are 🔍 pending review.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Inter, Segoe UI, sans-serif", "lineColor": "#6366f1"}}}%%
flowchart LR
    subgraph IDX["📥 PHASE 1 — Document Indexing  (once per PDF)"]
        direction LR
        A["📄 PDF upload"]:::in --> B["🔤 Extract text<br/>PyMuPDF / pypdf"]:::step
        B --> C["✂️ Split into chunks<br/>LangChain"]:::step
        C --> D["🧬 Embed chunks<br/>sentence-transformers"]:::step
        D --> E[("🗄️ FAISS index")]:::store
    end

    subgraph QRY["🔎 PHASE 2 — Query Processing  (every request)"]
        direction LR
        Q["❓ User request<br/>chat / summary / compare / review"]:::in --> QE["🧬 Embed query"]:::step
        QE --> S["🎯 Similarity search"]:::step
        S --> CTX["📑 Top-matching chunks"]:::step
        CTX --> P["🧾 Build prompt<br/>request + context"]:::step
        P --> G["✨ Google Gemini"]:::llm
        G --> R["✅ Grounded answer"]:::out
    end

    E -. "vectors" .-> S

    classDef in fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e;
    classDef step fill:#ede9fe,stroke:#4f46e5,color:#1e1b4b;
    classDef store fill:#fef9c3,stroke:#ca8a04,color:#713f12;
    classDef llm fill:#fee2e2,stroke:#dc2626,color:#7f1d1d;
    classDef out fill:#dcfce7,stroke:#16a34a,color:#14532d;
```

## 8. How RAG Works

**Retrieval-Augmented Generation** grounds a language model in *your* documents, so answers come from the retrieved text rather than only from what the model memorized in training.

### 📥 Phase 1 — Document Indexing

| Step | What happens | Tool |
|:---:|---|---|
| 1 | A PDF is uploaded | FastAPI (`python-multipart`) |
| 2 | Text is extracted from the PDF | PyMuPDF / pypdf |
| 3 | Text is split into chunks | LangChain |
| 4 | Each chunk becomes a vector | sentence-transformers |
| 5 | Vectors are stored for fast search | FAISS |

### 🔎 Phase 2 — Query Processing

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Inter, Segoe UI, sans-serif"}}}%%
sequenceDiagram
    autonumber
    actor U as 👤 User
    participant FE as 🖥️ React UI
    participant API as ⚙️ FastAPI
    participant EMB as 🧬 Embeddings
    participant VS as 🗄️ FAISS
    participant LLM as ✨ Gemini

    U->>FE: Ask question / pick an action
    FE->>API: HTTP request via Axios
    API->>EMB: Embed the request
    EMB-->>API: Query vector
    API->>VS: Similarity search
    VS-->>API: Most relevant chunks
    API->>LLM: Prompt = request + retrieved context
    LLM-->>API: Generated answer
    API-->>FE: JSON response
    FE-->>U: Markdown-rendered result
```

> 🔍 **Pending review of `app/services/`:** chunking strategy, embedding model, number of retrieved chunks, prompt templates, and whether the FAISS index is persisted to disk.

## 9. Project Folder Structure

Only the files below were available for review. The top-level folder names `backend/` and `frontend/` are **assumed** — adjust them to match your repository.

```text
papyra-ai/
├── 📁 docs/
│   └── 📁 screenshots/                  # ✅ UI screenshots used in this README
│       ├── dashboard.png
│       ├── research-chat.png
│       ├── documents.png
│       ├── summarizer.png
│       ├── comparison.png
│       └── literature-review.png
│
├── 📁 backend/
│   ├── main.py                          # ✅ FastAPI app · CORS · router registration
│   ├── requirements.txt                 # ✅ Python dependencies
│   ├── test_gemini.py                   # ✅ Gemini connectivity test
│   ├── .env                             # ✅ local secrets — never commit
│   ├── .env.example                     # ✅ template (section 11)
│   └── 📁 app/
│       ├── 📁 api/routes/
│       │   ├── health.py                # 🔍 imported in main.py
│       │   ├── documents.py             # 🔍 imported in main.py
│       │   ├── summarizer.py            # 🔍 imported in main.py
│       │   ├── comparison.py            # 🔍 imported in main.py
│       │   ├── literature_review.py     # 🔍 imported in main.py
│       │   └── settings.py              # 🔍 imported in main.py
│       └── 📁 services/
│           └── llm_service.py           # 🔍 imported in test_gemini.py
│
└── 📁 frontend/
    ├── index.html                       # ✅ Vite entry → /src/main.jsx
    ├── package.json                     # ✅ scripts & dependencies
    ├── package-lock.json                # ✅
    ├── vite.config.js                   # ✅ React + Tailwind plugins
    ├── .oxlintrc.json                   # ✅ lint config
    ├── .gitignore                       # ✅
    └── 📁 src/                          # 🔍 not reviewed
```

## 10. Installation and Setup

### 📋 Prerequisites (Windows)

| Tool | Notes |
|---|---|
| **Python 3** | Backend runtime (exact version is not pinned in the project) |
| **Node.js + npm** | A current LTS release is recommended for Vite |
| **Git** | To clone the repository |
| **Gemini API key** | Create one in [Google AI Studio](https://aistudio.google.com/) |

### 🚀 Step 1 — Clone

```powershell
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>
```

### 🐍 Step 2 — Backend

```powershell
cd backend
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
copy .env.example .env
```

Edit `.env` and add your key (see [Environment Variables](#11-environment-variables)), then start the server **from the folder that contains `main.py`**:

```powershell
uvicorn main:app --reload
```

| URL | Purpose |
|---|---|
| `http://127.0.0.1:8000` | API root |
| `http://127.0.0.1:8000/docs` | Swagger UI |

### 🧪 Step 3 — Test the Gemini connection *(optional)*

```powershell
python test_gemini.py
```

### ⚛️ Step 4 — Frontend *(new terminal)*

```powershell
cd frontend
npm install
npm run dev
```

Open **http://localhost:5173** — this matches the origin allowed by the backend CORS configuration.

## 11. Environment Variables

Create `backend/.env` from this template (variable names come from the project's `.env`).

### `.env.example`

```env
# ── Google Gemini ──────────────────────────────
GEMINI_API_KEY=your_gemini_api_key_here
GEMINI_MODEL=your_gemini_model_name_here
```

| Variable | Required | Description |
|---|:---:|---|
| `GEMINI_API_KEY` | ✅ | API key used to authenticate with Google Gemini |
| `GEMINI_MODEL` | ✅ | Gemini model identifier used by the LLM service |

> 🔐 **Never commit `.env`.** See [Error Handling and Security](#16-error-handling-and-security).

## 12. Backend API Documentation

**Base URL (local):** `http://127.0.0.1:8000` · **Docs:** `/docs` (Swagger UI) · `/redoc`

### ✅ Verified endpoint

| Method | Path | Description |
|:---:|---|---|
| `GET` | `/` | Welcome / status message |

```json
{
  "success": true,
  "message": "Welcome to ResearchMate AI API",
  "application": "ResearchMate AI",
  "status": "Running"
}
```

### 🔌 Registered routers (`main.py`)

| Router | Module | Purpose |
|---|---|---|
| `health_router` | `app.api.routes.health` | Health check |
| `documents_router` | `app.api.routes.documents` | Document management |
| `summarizer_router` | `app.api.routes.summarizer` | Summarization |
| `comparison_router` | `app.api.routes.comparison` | Paper comparison |
| `literature_review_router` | `app.api.routes.literature_review` | Literature review |
| `settings_router` | `app.api.routes.settings` | Settings |

> 🔍 Individual paths, methods, and request/response schemas live in the route files and are not yet documented here. While the server is running, **`/docs` is the authoritative reference.**

## 13. Frontend Setup

| Command | Script | Purpose |
|---|---|---|
| `npm install` | — | Install dependencies |
| `npm run dev` | `vite` | Start the dev server (`http://localhost:5173`) |
| `npm run build` | `vite build` | Production build → `dist/` |
| `npm run preview` | `vite preview` | Preview the production build |
| `npm run lint` | `oxlint` | Lint the code |

Vite is configured with the React plugin and the Tailwind CSS v4 Vite plugin (`vite.config.js`). The HTML entry loads `/src/main.jsx`.

> 🔍 The frontend `src/` folder was not reviewed, so the Axios base URL and component structure are not documented. `index.html` still has the default `<title>frontend</title>`.

## 14. Database and Vector Store

| Item | Details |
|---|---|
| **Relational / NoSQL database** | None found in `requirements.txt` (no SQL or ORM dependency) |
| **Vector store** | **FAISS** (`faiss-cpu`) ✅ |
| **Embeddings** | `sentence-transformers` via `langchain-huggingface` ✅ |
| **Embedding model name** | 🔍 pending review |
| **Index persistence** | 🔍 pending review (in-memory vs. saved to disk) |

## 15. Application Workflow

### 🧭 User journey

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Inter, Segoe UI, sans-serif", "lineColor": "#6366f1"}}}%%
flowchart TD
    START(["🚀 Open Papyra AI"]):::start --> DASH["🏠 Dashboard"]:::page
    DASH --> UP["📤 Documents → Upload PDF"]:::page
    UP --> IDX["⚙️ Backend extracts text,<br/>embeds chunks, stores in FAISS"]:::proc
    IDX --> CHOOSE{"What do you want to do?"}:::decision

    CHOOSE -->|"Ask a question"| CHAT["💬 Research Chat"]:::page
    CHOOSE -->|"Get a summary"| SUM["📝 Summarizer<br/>Short · Medium · Detailed"]:::page
    CHOOSE -->|"Compare two papers"| CMP["⚖️ Paper Comparison"]:::page
    CHOOSE -->|"Survey the field"| LIT["📚 Literature Review<br/>optional focus area"]:::page

    CHAT --> RAG
    SUM --> RAG
    CMP --> RAG
    LIT --> RAG

    RAG["🔎 Retrieve relevant chunks<br/>→ Gemini generates answer"]:::proc --> OUT["🧾 Markdown result<br/>shown in UI"]:::out
    OUT --> COPY["📋 Copy result"]:::out
    OUT --> CHOOSE

    classDef start fill:#1e1b4b,stroke:#1e1b4b,color:#ffffff;
    classDef page fill:#ede9fe,stroke:#4f46e5,color:#1e1b4b;
    classDef proc fill:#dcfce7,stroke:#16a34a,color:#14532d;
    classDef decision fill:#fef9c3,stroke:#ca8a04,color:#713f12;
    classDef out fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e;
```

### 🔁 Request lifecycle

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Inter, Segoe UI, sans-serif"}}}%%
sequenceDiagram
    autonumber
    actor User as 👤 User
    participant FE as 🖥️ React Frontend
    participant API as ⚙️ FastAPI Backend
    participant VS as 🗄️ FAISS
    participant LLM as ✨ Gemini

    rect rgb(237, 233, 254)
    Note over User,VS: Upload & index
    User->>FE: Upload PDF
    FE->>API: multipart/form-data
    API->>API: Extract text and chunk
    API->>VS: Store embeddings
    API-->>FE: Upload confirmed
    end

    rect rgb(220, 252, 231)
    Note over User,LLM: Ask / summarize / compare / review
    User->>FE: Choose an action
    FE->>API: Request with selected document(s)
    API->>VS: Retrieve relevant chunks
    VS-->>API: Context
    API->>LLM: Prompt with context
    LLM-->>API: Generated text
    API-->>FE: JSON response
    FE-->>User: Rendered Markdown
    end
```

> 🔍 These flows are the intended design implied by the dependencies, router names, and UI. Exact per-feature request/response behavior should be confirmed against the route handlers.

## 16. Error Handling and Security

### ✅ Verified in source

| Area | Detail |
|---|---|
| **CORS** | Restricted to `http://localhost:5173` and `http://127.0.0.1:5173`; credentials allowed |
| **Secrets** | Gemini key and model come from `.env` via `python-dotenv`; not hard-coded in the reviewed files |
| **Response shape** | Root endpoint returns a `success` flag and a message |

### 🔐 Security checklist

- [ ] Add a root/backend **`.gitignore`** excluding `.env`, `venv/`, `__pycache__/`, and any saved vector index (the backend `.gitignore` provided was empty and the frontend one does not list `.env`).
- [ ] **Rotate the Gemini API key** if `.env` was ever committed, pushed, or shared.
- [ ] Make `allow_origins` configurable before any production deployment.

> 🔍 Validation, file-type checks, upload-size enforcement, and LLM-failure handling inside the routes and services were not reviewed and are not documented here.

## 17. Future Improvements

> These are **proposals, not implemented features.**

| Priority | Improvement |
|:---:|---|
| 🔴 | Rename remaining *"ResearchMate AI"* strings in `main.py` to *"Papyra AI"* |
| 🔴 | Add a proper `.gitignore` and a filled-in `.env.example` file |
| 🟠 | Add automated tests (currently only the manual `test_gemini.py` script) |
| 🟠 | Make CORS origins configurable via environment variables |
| 🟡 | Dockerize backend and frontend; add deployment guide |
| 🟡 | Replace default page title/favicon in `index.html`; add a Settings screenshot |
| 🟢 | Add a LICENSE file and CI (lint + build) |

## 18. Author

<div align="center">

**<Your Name>** · AI/ML Engineer

[![GitHub](https://img.shields.io/badge/GitHub-your--username-181717?style=flat-square&logo=github)](https://github.com/your-username)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-your--profile-0A66C2?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/your-profile)
[![Email](https://img.shields.io/badge/Email-your.email@example.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:your.email@example.com)

</div>

## 19. License

License not yet specified. Add a `LICENSE` file (for example, MIT) and update this section:

```text
This project is licensed under the MIT License. See the LICENSE file for details.
```

---

<div align="center">

**⭐ If Papyra AI helps your research, consider starring the repository.**

<sub>Built with FastAPI · React · LangChain · FAISS · Google Gemini</sub>

</div>
