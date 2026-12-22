# DEFECTIQ

### AI-Powered Software Defect Intelligence Platform

**An intelligent multi-agent platform for automated software defect analysis, historical bug retrieval, root-cause investigation, and remediation guidance.**

DefectIQ combines Retrieval-Augmented Generation (RAG), semantic search, and multi-agent orchestration to assist developers in investigating software defects. By leveraging historical defect records and specialized AI agents, the platform provides structured, evidence-based insights throughout the debugging process.

The system uses the historical **Eclipse JDT defect dataset** as its knowledge base, enabling semantic retrieval of similar issues and supporting more informed defect investigation.

---

## Overview

Traditional software debugging often involves manually examining error logs, searching historical bug reports, identifying potential root causes, and determining appropriate fixes.

DefectIQ addresses these challenges through an integrated defect intelligence platform that automates key stages of the investigation process.

The platform coordinates five specialized agents using LangGraph, combining submitted defect information, technical logs, and historical defect knowledge to generate comprehensive investigation reports.

## Key Features

- **Intelligent Defect Triage** – Evaluates submitted defects and estimates severity, priority, and affected components.
- **Automated Log Analysis** – Extracts exception types, failure points, and relevant information from stack traces and error logs.
- **Semantic Defect Retrieval** – Retrieves historically similar defects using vector embeddings and semantic similarity.
- **Root Cause Analysis** – Generates potential root-cause hypotheses using defect information, log analysis, and historical evidence.
- **Duplicate Detection** – Identifies potentially duplicate or related defects using semantic similarity.
- **Remediation Guidance** – Generates suggested corrective actions based on investigation findings.
- **Defect Analytics Dashboard** – Visualizes defect distribution, recurring patterns, affected components, and trends.
- **Knowledge Base Growth** – Supports the addition of verified defect resolutions through an explicit human approval process.
- **Investigation History** – Maintains previous defect submissions and their analysis results.
- **Multi-format File Support** – Supports TXT, LOG, CSV, PDF, and DOCX files.

---

## Multi-Agent Workflow

DefectIQ implements a five-stage defect investigation workflow orchestrated using **LangGraph**.

| Agent | Responsibility |
| :--- | :--- |
| **Triage Agent** | Evaluates defect reports and estimates severity, priority, and affected components. |
| **Log Analysis Agent** | Examines stack traces and error messages to identify exceptions and failure points. |
| **Historical Retrieval Agent** | Retrieves semantically similar defects from the Eclipse JDT knowledge base. |
| **Root Cause Analysis Agent** | Combines investigation results and historical evidence to generate potential root-cause hypotheses. |
| **Remediation Agent** | Provides evidence-based recommendations and possible corrective actions. |

### Workflow Execution

```text
              Defect Submission
                     |
                     v
              +--------------+
              | Triage Agent |
              +--------------+
                     |
                     v
            +-------------------+
            | Log Analysis Agent|
            +-------------------+
                     |
                     v
         +-------------------------+
         | Historical Retrieval    |
         | Agent                   |
         +-------------------------+
                     |
                     v
         +-------------------------+
         | Root Cause Analysis     |
         | Agent                   |
         +-------------------------+
                     |
                     v
            +-------------------+
            | Remediation Agent |
            +-------------------+
                     |
                     v
             Investigation Report
```

Each stage contributes structured findings to the investigation, enabling downstream agents to use the available context.

---

## Technology Stack

| Category | Technologies |
| :--- | :--- |
| Frontend | React.js, Vite, JavaScript, HTML5, CSS3 |
| Backend | Python 3.11, FastAPI, SQLAlchemy, Pydantic |
| Agent Orchestration | LangGraph |
| Generative AI | Google Gemini API |
| Embedding Model | Sentence Transformers, all-MiniLM-L6-v2 |
| Vector Database | Qdrant |
| Application Database | PostgreSQL / SQLite |
| API Documentation | Swagger UI, OpenAPI |
| Testing | Pytest |
| Version Control | Git, GitHub |

---

## System Architecture

DefectIQ consists of three primary layers:

**1. Presentation Layer**

The React frontend provides the user interface for defect submission, investigation monitoring, knowledge-base management, analytics, and investigation history.

**2. Application and Intelligence Layer**

The FastAPI backend manages API requests, document extraction, database operations, semantic retrieval, and multi-agent execution through LangGraph.

**3. Data and Knowledge Layer**

PostgreSQL stores application records and investigation results, while Qdrant stores vector embeddings of historical defect information for semantic retrieval.

---

## Project Structure

```text
DefectIQ/
│
├── backend/
│   ├── app/
│   │   ├── agents/
│   │   └── ...
│   ├── storage/
│   ├── requirements.txt
│   ├── run.py
│   └── .env.example
│
├── frontend/
│   ├── src/
│   ├── public/
│   └── package.json
│
├── README.md
└── .gitignore
```

*The directory structure above provides a simplified overview. Refer to the repository for the complete implementation.*

---

## Installation and Setup

### Prerequisites

Ensure the following are installed:

- Python 3.11
- Node.js LTS and npm
- Git
- PostgreSQL (optional when using SQLite)
- Internet connection for the initial embedding model download

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/DefectIQ.git
cd DefectIQ
```

### 2. Backend Setup

Navigate to the backend directory:

```powershell
cd backend
```

Create a virtual environment:

```powershell
py -3.11 -m venv .venv
```

Activate the environment:

```powershell
.\.venv\Scripts\Activate.ps1
```

Install the required dependencies:

```powershell
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 3. Environment Configuration

Create the environment configuration file:

```powershell
Copy-Item .env.example .env
```

Update `backend/.env` with the appropriate configuration:

```env
DATABASE_URL=sqlite:///./defectiq.db

DATASET_PATH=C:/path/to/JDT_dataset_issues.csv

GEMINI_API_KEY=your_google_gemini_api_key

GEMINI_MODEL=gemini-3.5-flash-lite
```

**Configuration details:**

- `DATABASE_URL` – Database connection string. SQLite can be used for lightweight local development.
- `DATASET_PATH` – Absolute path to the locally downloaded Eclipse JDT CSV dataset.
- `GEMINI_API_KEY` – Your Google AI Studio API key.
- `GEMINI_MODEL` – Gemini model available to your API account.

> **Security:** Keep your `.env` file private. Never commit API keys or database credentials.

### 4. Start the Backend

From the `backend` directory:

```powershell
python run.py
```

**Backend URL:** http://127.0.0.1:8000

**API documentation:** http://127.0.0.1:8000/docs

### 5. Frontend Setup

Open a second terminal from the project root:

```powershell
cd frontend
```

Install dependencies:

```powershell
npm install
```

Start the development server:

```powershell
npm run dev
```

**Frontend URL:** http://127.0.0.1:5173

The frontend and backend should now be running locally.

---

## Historical Knowledge Base Setup

DefectIQ uses the Eclipse JDT historical issue dataset to build its semantic defect knowledge base.

The original CSV dataset is not included in this repository due to its large file size. Download and extract the dataset separately, then configure its location using `DATASET_PATH` in `backend/.env`.

### Dataset Ingestion

Once the backend is running, historical defect records can be ingested through the Swagger interface.

1. Navigate to http://127.0.0.1:8000/docs.
2. Locate `POST /api/knowledge/ingest`.
3. Perform a limited ingestion of 100 records to validate the configuration.
4. Verify the ingestion counters and semantic retrieval functionality.
5. Start the full ingestion after the initial test succeeds.

### Command-Line Ingestion

Alternatively, ingestion can be performed directly through the terminal.

Navigate to the backend directory:

```powershell
cd backend
```

Run a test ingestion:

```powershell
python -m app.ingest_cli --test-limit 100 --batch-size 500
```

Run full ingestion:

```powershell
python -m app.ingest_cli --full --batch-size 500
```

### Ingestion Pipeline

The ingestion process:

- Reads historical defect records in batches.
- Extracts text from Summary, Description, Comments, and History/Activity Log.
- Generates semantic text chunks.
- Converts text into 384-dimensional embeddings using all-MiniLM-L6-v2.
- Stores embeddings and associated metadata in Qdrant.
- Preserves original defect identifiers and source-field information.
- Supports resumable ingestion and deterministic vector IDs for idempotent processing.

---

## Defect Analytics and Knowledge Base Growth

### Defect Analytics

The analytics module provides insights into analyzed defect submissions, including:

- Severity and priority distribution.
- Component-wise defect analysis.
- Exception type distribution.
- Recurring component and error patterns.
- Monthly defect trends.
- Filtering by component, severity, priority, exception type, and date range.

### Human-Verified Knowledge Base Growth

DefectIQ supports controlled expansion of its historical knowledge base.

Maintainers can submit resolved defect information, including confirmed root causes and verified resolutions. These records are added to the knowledge base only after explicit human approval.

This prevents AI-generated recommendations from being automatically treated as confirmed fixes.

---

## API Endpoints

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| GET | `/api/health` | Backend health check |
| POST | `/api/gemini/verify` | Verify Gemini configuration |
| GET | `/api/overview` | Dashboard overview |
| POST | `/api/knowledge/ingest` | Historical dataset ingestion |
| POST | `/api/knowledge/search` | Semantic defect retrieval |
| POST | `/api/bugs` | Submit a defect report |
| POST | `/api/uploads` | Upload defect and log files |
| POST | `/api/analyses/{id}/run` | Execute defect analysis |
| GET | `/api/analyses` | Retrieve investigation records |
| GET | `/api/analyses/{id}` | Retrieve a specific investigation |
| GET | `/api/analytics/defect-patterns` | Retrieve defect analytics |
| POST | `/api/knowledge/growth/approve/{submission_id}` | Approve a verified resolution |
| GET | `/api/knowledge/growth` | Retrieve approved resolution records |

Complete request and response specifications are available through the Swagger documentation.

---

## Testing

### Backend Tests

From the backend directory, activate the virtual environment and execute:

```powershell
python -m pytest -v
```

The test suite uses isolated database and Qdrant storage paths to avoid modifying the primary development data.

### Frontend Production Build

From the frontend directory:

```powershell
npm run build
```

---

## Important Notes

- The initial severity estimation uses a deterministic keyword-based baseline and is not a validated machine-learning classifier.
- Root-cause analysis produces potential hypotheses rather than confirmed causes.
- Semantic similarity scores indicate relevance, not proof of identical underlying defects.
- Gemini-assisted functionality requires valid API credentials and an available model. Deterministic fallback logic is available for supported operations.
- Dashboard analytics represent application investigation data, not a complete statistical analysis of the original historical dataset.
- The original Eclipse JDT dataset, generated Qdrant storage, local database files, and environment credentials are not included in the repository.

---

## Security and Deployment

DefectIQ is currently designed as a local-first development prototype.

Before production deployment, additional measures are required, including:

- Authentication and role-based authorization.
- API rate limiting and request validation.
- Secure secrets management.
- File upload validation and malware scanning.
- Background processing for large ingestion and analysis jobs.
- Database migrations and backups.
- Audit logging and application monitoring.
- Tenant isolation and production infrastructure configuration.

---

## Project Objective

DefectIQ aims to make software defect investigation more structured, efficient, and evidence-driven.

By combining historical defect knowledge, semantic retrieval, and specialized AI agents, the platform helps developers investigate errors, identify potential root causes, recognize related defects, and explore appropriate remediation strategies.

**DEFECTIQ — Turning Historical Defect Knowledge into Actionable