🐯 Featured AI / RAG Project — Bengal RAWR

End-to-end academic syllabus intelligence system: multi-format ingestion (pdfplumber, python-docx, 200 DPI pytesseract OCR) → two-pass spaCy NER + scikit-learn Logistic Regression event extraction → 384-dim all-MiniLM-L6-v2 + pgvector semantic search → multi-course workload conflict detection & React/Vite dashboard.

<div align="center">
  <img src="assets/banner.svg" alt="Bengal RAWR Banner" width="100%" />

  <br />

  [![CI](https://github.com/riteshb01/Bengal-RAWR/actions/workflows/ci.yml/badge.svg)](https://github.com/riteshb01/Bengal-RAWR/actions/workflows/ci.yml)
  [![License: MIT](https://img.shields.io/badge/License-MIT-f97316.svg)](LICENSE)
  [![Python 3.12+](https://img.shields.io/badge/Python-3.12%2B-38bdf8.svg)](bengal_rawr/requirements.txt)
  [![Django DRF](https://img.shields.io/badge/Django_REST-4.2-34d399.svg)](bengal_rawr/backend)
  [![React + Vite](https://img.shields.io/badge/React_18-Vite_5-a78bfa.svg)](bengal-rawr-dashboard)
  [![pgvector RAG](https://img.shields.io/badge/Vector_Search-pgvector_384d-facc15.svg)](bengal_rawr/backend/core/embeddings/service.py)

  <p align="center">
    <b>Automated syllabus parser, semantic RAG search engine, and academic workload conflict detector.</b>
  </p>

  <img src="assets/demo.gif" alt="Bengal RAWR Live Pipeline Preview" width="92%" />
</div>

---

## Overview

**Bengal RAWR** ingests course syllabi (`.pdf`, `.docx`, `.txt`, and scanned documents via OCR), extracts graded deadlines using a two-pass **spaCy NER + Logistic Regression** pipeline, indexes **384-dimensional embeddings** (`all-MiniLM-L6-v2` + `pgvector`) for semantic retrieval, and flags multi-course exam collisions and overloaded weeks on a React dashboard.

---

## Architecture

```
[ React 18 + Vite Dashboard (bengal-rawr-dashboard) ]
                         │  REST / JSON
                         ▼
[ Django REST Framework API (bengal_rawr/backend) ]
   ├── DocumentParser        pdfplumber • python-docx • pytesseract (200 DPI OCR)
   ├── SyllabusNLPEngine     spaCy NER + regex date parser + LogisticRegression (0.65 gate)
   ├── EmbeddingService      sentence-transformers/all-MiniLM-L6-v2 (300w chunk / 50w overlap)
   └── ConflictDetector      ISO-week & daily load accumulator + exam collision detector
                         │
                         ▼
[ PostgreSQL (pgvector) / SQLite ]
```

---

## Scope

- **In-Scope:** Multi-format syllabus parsing + OCR fallback, hybrid rule/ML deadline extraction, grade-percentage weight scaling (`1–8` scale), `pgvector` cosine-similarity search, cross-course overload alerts (`≥7` warning / `≥12` critical), and interactive React analytics.
- **Out-of-Scope (Roadmap):** Direct LMS OAuth sync (Canvas/Blackboard), two-way Google Calendar export, and Celery/Redis distributed workers.

---

## Quick Start

### 1. Backend (`:8000`)

```bash
cd bengal_rawr
python3 -m venv venv && source venv/bin/activate
pip install -r requirements.txt
python -m spacy download en_core_web_sm

cd backend
cp .env.example .env
python manage.py migrate
python manage.py runserver 8000
```

### 2. Frontend (`:3000`)

```bash
cd bengal-rawr-dashboard
npm install
npm run dev
```

---

## Core API Endpoints

| Method | Endpoint | Purpose |
| :--- | :--- | :--- |
| `GET` | `/health/` | Service health check |
| `POST` | `/api/v1/upload-syllabus/` | Ingest syllabus (`PDF`/`DOCX`/`TXT`) & run full pipeline |
| `GET` | `/api/v1/courses/` | List courses with event & conflict counts |
| `GET` | `/api/v1/events/` | Query extracted deadlines (`course_id`, `event_type`, `week_key`) |
| `POST` | `/api/v1/events/<id>/verify/` | Human-verify event for active-learning retraining |
| `GET` | `/api/v1/conflicts/` | List overloaded weeks & exam collisions |
| `GET` | `/api/v1/dashboard/` | Aggregated stats, upcoming deadlines, and heatmap payload |
| `GET` | `/api/v1/search/?q=<query>` | Semantic vector search over syllabus chunks |

---

## Testing

```bash
cd bengal_rawr/backend
pytest apps/syllabus/tests/ -v
```

---

## Community & License

- [Contributing Guide](CONTRIBUTING.md) • [Code of Conduct](CODE_OF_CONDUCT.md) • [Security Policy](SECURITY.md)
- Released under the [MIT License](LICENSE).
