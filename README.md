# GovBridge — Government Digital Interoperability and Unified Service Delivery

**Team:** ByteForce  
**Track:** Machine Learning & Artificial Intelligence

GovBridge is a prototype platform designed to reduce fragmentation across government service portals. It demonstrates a unified service-intake layer that can route citizen requests, normalize data, track requests, and connect to department-specific adapters.

## What it demonstrates

- Unified citizen request and grievance intake.
- Rule-based service routing using service and jurisdiction signals.
- Canonical data models for normalizing requests.
- A connector registry and department adapter pattern.
- Request tracking and status synchronization workflows.
- Consent records and audit logging.
- An optional AI service for intent/department classification, confidence scoring, and human-review fallback.

## Architecture and technology

| Layer | Technology |
|---|---|
| Frontend | React 19, Vite, React Router |
| Backend | Java 21, Spring Boot, Spring Web, Spring Data JPA |
| Prototype database | H2 |
| AI service | Python, FastAPI, scikit-learn, TF-IDF, Logistic Regression |
| Tests / automation | JUnit, pytest, GitHub Actions |

## Project modules

The downloadable source archive contains the following project structure:

- `frontend/` — React/Vite user interface.
- `backend/` — Spring Boot REST API and service modules for routing, applications, grievances, interoperability, consent, and audit.
- `ai-service/` — FastAPI classification service and tests.
- `docs/` — problem statement, architecture, API, testing, performance, SDG alignment, and evaluation notes.
- `tools/` — routing benchmark utility.
- `.github/workflows/` — CI workflow configuration.

## Source code

The complete source package is currently preserved as:

[`GovBridge_90Plus_Optimized_Submission.zip`](./GovBridge_90Plus_Optimized_Submission.zip)

Download and extract the archive to access the frontend, backend, AI service, and documentation folders. The ZIP is intentionally retained as the original submitted package.

## Run locally

### 1. Backend

Requires Java 21.

```bash
cd backend
./mvnw test
```

On Windows:

```bat
cd backend
mvnw.cmd test
```

### 2. AI service

Requires Python.

```bash
cd ai-service
python -m venv .venv
```

Activate the environment, then run:

```bash
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000
```

Run tests with:

```bash
pytest -q
```

### 3. Frontend

Requires Node.js and npm.

```bash
cd frontend
npm ci
npm run lint
npm run build
npm run dev
```

## Important prototype scope

- Department adapters and external-system connectors are demonstration integrations where live government APIs are not available.
- The bundled AI training examples are small and deterministic for prototype testing; they are not a production-trained government-services model.
- Low-confidence AI predictions are intended to be reviewed by a human.
- The project does not claim production government deployment, live departmental connectivity, or production-grade identity and access management.

A real deployment would require authorized live integrations, security and privacy review, representative multilingual training data, model evaluation, monitoring, and production infrastructure.

## Documentation

Detailed design and evaluation material is included in the source archive under `docs/`.

## SDG alignment

The project is aligned with **UN Sustainable Development Goal 9 — Industry, Innovation and Infrastructure**, through its demonstration of reusable digital infrastructure and modular interoperability patterns.
