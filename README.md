# Personal Finance Tracker API

Full-stack personal finance management application featuring a **14-endpoint FastAPI backend** with **Firebase Auth JWT verification**, Pydantic v2 request/response validation, and **Firebase Firestore** persistence, paired with a web dashboard for tracking income, expenses, and savings goals.

## API Endpoints

| Router | Prefix | Endpoints |
| :--- | :--- | :--- |
| **Authentication** | `/api/auth` | `POST /register`, `GET /profile`, `PUT /profile`, `GET /verify` |
| **Transactions** | `/api/transactions` | `GET`, `POST`, `GET /{id}`, `PUT /{id}`, `DELETE /{id}` |
| **Savings Goals** | `/api/savings` | `GET`, `POST`, `GET /{id}`, `PUT /{id}`, `DELETE /{id}` |
| **Health** | `/` | `GET /`, `GET /health` |

## Setup & Running Locally
1. Create a Firebase project with **Authentication** and **Cloud Firestore** enabled.
2. Download your Firebase Admin SDK service account JSON and save it as `serviceAccountKey.json` in the project root *(excluded from Git)*.
3. Copy `backend/.env.example` to `backend/.env` and update `FIREBASE_PROJECT_ID`.
4. Update the placeholder values in `scripts/firebase-config.js` with your Firebase Web App config.
5. Install dependencies and start the API:
   ```bash
   cd backend
   pip install -r requirements.txt
   uvicorn main:app --reload
   ```
6. Open interactive Swagger docs at `http://localhost:8000/docs`.

## Tech Stack
Python, FastAPI, Uvicorn, Pydantic v2, Firebase Admin SDK (Auth + Firestore), HTML/CSS/JavaScript.

## Repository Structure
- `backend/` — FastAPI application, JWT auth middleware, Pydantic models, and REST routers.
- `scripts/`, `styles/`, `*.html` — Frontend dashboard, login/register, and savings goal views.
- `docs/` — UML Class & Activity diagrams (`.drawio`) and Software Engineering requirements documentation.
