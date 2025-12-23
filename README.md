# Short URL

A simple TinyURL-style application that lets users create short links and redirect to long URLs.

The project is split into two parts:
- A Python Flask backend managed with Poetry
- A React frontend (Vite) managed with npm

---

## Project Structure

short-url/
├── backend/        # Flask API (Poetry-managed)
│   ├── app.py
│   ├── pyproject.toml
│   ├── poetry.lock
│   └── .venv/
├── frontend/       # React app (Vite)
└── README.md

---

## Backend (Flask + Poetry)

### Requirements
- Python 3.11+
- Poetry

### Install Poetry
```bash
curl -sSL https://install.python-poetry.org | python3 -


Verify:

poetry --version

Setup Backend

cd backend
poetry install


This will:
	•	Create a virtual environment
	•	Install all backend dependencies

Run Backend

poetry run python app.py

The API will be available at:

http://localhost:5000


Frontend (React + Vite)

Requirements
	•	Node.js 18+

Setup Frontend


Frontend (React + Vite)

Requirements
	•	Node.js 18+

Setup Frontend

cd frontend
npm install

npm run dev

The frontend will be available at:

http://localhost:5173