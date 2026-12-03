# Bilingual AI FAQ Chatbot (English / Arabic)

**A retrieval-based FAQ chatbot that answers questions in English and Arabic from a verified knowledge base, so it never invents answers. It comes with a one-line embeddable chat widget and an admin dashboard for non-technical staff.**

![Python](https://img.shields.io/badge/Python-3.10-blue) ![Flask](https://img.shields.io/badge/Flask-3-black) ![React](https://img.shields.io/badge/React-18-61DAFB) ![NLP](https://img.shields.io/badge/NLP-TF--IDF%20%2B%20SBERT-orange) ![Docker](https://img.shields.io/badge/Docker-Compose-2496ED) ![Coverage](https://img.shields.io/badge/coverage-96%25-brightgreen)

The demo is set up for colleges and universities in the Gulf, but the same engine works for any organisation with a FAQ: clinics, government services, e-commerce or customer support.

---

## Why retrieval, not generation?

Users ask questions in natural language, and the chatbot returns the best-matching **verified** answer from the organisation's FAQ knowledge base. Because it never generates free text, there are no hallucinated answers, which is critical for admissions, fees, policies and other high-stakes information. Staff update the FAQs from an admin dashboard without writing code.

## Highlights

- **Hybrid NLP engine:** TF-IDF first, then a multilingual sentence-BERT (`paraphrase-multilingual-MiniLM-L12-v2`) fallback with score fusion
- **Real Arabic support:** language detection, a custom Arabic text normaliser and NLTK preprocessing
- **Intent classification:** a Linear SVM routes questions to FAQ categories
- **Embeddable widget:** add the chatbot to any website with a single `<script>` tag
- **Admin dashboard:** manage FAQs, categories and settings without programming
- **Production-minded:** rate limiting, bcrypt password hashing, session authentication, health checks, Nginx + Gunicorn, Docker Compose

## Results

| Measure | Result |
|---|---|
| Hybrid FAQ-retrieval accuracy, held-out split (180 queries) | **85.6%** |
| Intent (category) accuracy, Linear SVM, held-out in-scope queries (164) | **88.4%** |
| Hybrid accuracy, all 361 test queries | **87.3%** |
| p95 response time, 50 concurrent users for 60 s | **535 ms** (529 ms with a live FAQ edit mid-run) |
| Automated tests | **151 passed, 96% coverage** |
| Black-box test cases | 39 / 43 passed |

## Tech stack

| | |
|---|---|
| Backend | Python 3.10, Flask 3, Flask-SQLAlchemy, Flask-Login, Flask-Limiter, bcrypt |
| NLP | scikit-learn (TF-IDF, Linear SVM), sentence-transformers (SBERT), langdetect, NLTK, custom Arabic normaliser |
| Frontend | React 18 (Vite) + Axios: chat widget (`widget.js`) and admin dashboard |
| Database | PostgreSQL 14 (Docker) / SQLite (local development and tests) |
| Deployment | Docker Compose: `db`, `api` (Gunicorn), `web` (Nginx) |

> **Sample data:** `data/faqs_seed.csv` contains 210 illustrative FAQs. Replace them with your organisation's verified FAQs before real use (see `data/README.md`).

---

## Quick start (Docker)

```bash
cp .env.example .env          # optional, defaults work for a local demo
docker compose up --build
```

| URL | What |
|---|---|
| http://localhost:8088 | Demo website with the embedded chatbot |
| http://localhost:8088/admin/ | Admin dashboard |
| http://localhost:8088/api/health | API health check |

**Default admin login:** `admin` / `Admin@12345`. Set `ADMIN_USERNAME` / `ADMIN_PASSWORD` in `.env` before the first start, or change the password in Settings. Always change it for real deployments.

The first build downloads PyTorch (CPU) and the SBERT model (~3 GB API image); later starts are quick. Change the web port with `WEB_PORT` (default 8088). Data is stored in the `pgdata` volume; `docker compose down -v` resets it to the seed data.

### Embed the chatbot on any website

```html
<script src="http://localhost:8088/widget.js" data-title="College Assistant" data-lang="en" defer></script>
```

## Local development (without Docker)

```bash
py -3.10 -m venv .venv
.venv/Scripts/python -m pip install -r backend/requirements-dev.txt     # Linux/macOS: .venv/bin/python
cd frontend/widget && npm install && npm run build && cd ../admin && npm install && npm run build && cd ../..
cd backend && ../.venv/Scripts/python wsgi.py
```

Flask then serves everything on http://localhost:5000 (`/`, `/widget.js`, `/admin/`, `/api/*`) with a SQLite database in `backend/instance/`. For frontend hot-reload, run `npm run dev` in `frontend/widget` (port 5173) or `frontend/admin` (port 5174); both proxy `/api` to port 5000.

## Evaluation and tests

From `backend/`, using the project virtualenv:

| Command | Output |
|---|---|
| `python -m nlp.evaluate` | Keyword vs TF-IDF vs SBERT vs Hybrid on `data/test_queries.csv` → `docs/results/` (tables, confusion matrix, threshold sweep) |
| `python -m pytest --cov=app --cov=nlp --cov=models --cov=routes` | Unit and integration tests with coverage |
| `python -m tests.blackbox.run_test_cases --base http://localhost:8088` | Black-box test cases against the running system |
| `python -m tests.perf.load_test --base http://localhost:8088` | 50-concurrent-user load test → `docs/results/performance.md` (start the API with `CHAT_RATE_LIMIT="100000 per minute"` first) |

Detailed results: `docs/results/results.md`, `docs/results/tuning_log.md`, `docs/results/performance.md`.

## Repository layout

```
backend/      Flask API (app/, routes/, models/), NLP (nlp/), tests (tests/), Dockerfile
frontend/     widget/ (embeddable chat), admin/ (dashboard), nginx.conf, Dockerfile
data/         faqs_seed.csv (210 FAQs), test_queries.csv (361 held-out queries)
docs/         requirements, results, test cases, user manual, demo site
diagrams/     architecture and flow diagrams (Mermaid sources + PNG)
screenshots/  screenshots of every feature + capture script
```

---

**Built by [Muhammad Umar](https://www.linkedin.com/in/muhammad-umar-ba197b227/).** Need a multilingual chatbot for your business? Get in touch on LinkedIn.
