# StandOut

StandOut is an AI-powered job application tracker. It keeps applications in one place and fills in the company name and job title when you paste a job posting.

[Live Demo](https://stand-out-app.vercel.app) · [Interactive API Docs](https://standoutapp.onrender.com/docs)

> The live demo uses a shared database. Please use sample data. The backend runs on Render’s free tier, so the first request after inactivity can take about 30 seconds. Demo data may reset when the server restarts.

## Features

- **Application tracking** — Add applications and manage their status from the dashboard.
- **Status updates** — Choose from Applied, Interviewing, Offered, Accepted, or Rejected.
- **Dashboard summaries** — See application counts update as you add applications or change their status.
- **AI auto-fill** — Paste a job posting and the OpenAI API extracts the company name and job title into the form.
- **REST API** — Create, read, update, and delete application records through the API.

## Tech Stack

| Layer | Technology |
| --- | --- |
| Frontend | React, Vite, Axios |
| Backend | Python, FastAPI, SQLAlchemy |
| Database | SQLite |
| AI | OpenAI API (`gpt-4o-mini`) |
| Hosting | Vercel for the frontend and Render for the backend |

## What I Learned

I built and deployed the first version of StandOut in one week. Along the way, I learned how to build a REST API with FastAPI, connect it to a React frontend, and use the OpenAI API to extract structured data from job postings.

Deploying the frontend and backend separately also gave me hands-on experience configuring CORS and managing API keys with environment variables.

## Project Structure

```text
StandOutApp/
  backend/
    main.py           # FastAPI app and endpoints
    models.py         # SQLAlchemy database model
    schemas.py        # Pydantic request and response schemas
    database.py       # Database connection setup
    requirements.txt
  frontend/
    src/App.jsx       # Main React component
```

## Running Locally

You’ll need Python 3.11+, Node.js, and an OpenAI API key for the auto-fill feature.

### 1. Clone the repository

```bash
git clone https://github.com/amamvura/StandOutApp.git
cd StandOutApp
```

### 2. Set up the backend

```bash
cd backend
python -m venv venv
```

Activate the virtual environment on Windows PowerShell:

```powershell
.\venv\Scripts\Activate.ps1
```

On macOS or Linux:

```bash
source venv/bin/activate
```

Install the dependencies:

```bash
pip install -r requirements.txt
```

Create a `.env` file inside `backend/` and add your API key:

```dotenv
OPENAI_API_KEY=your_key_here
```

Start the backend:

```bash
uvicorn main:app --reload
```

The backend runs at [http://127.0.0.1:8000](http://127.0.0.1:8000). You can try the endpoints at [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs).

### 3. Set up the frontend

Open a second terminal from the repository root. In `frontend/src/App.jsx`, set `API_URL` to `http://127.0.0.1:8000` so the frontend uses your local backend. Then run:

```bash
cd frontend
npm install
npm run dev
```

Open [http://localhost:5173](http://localhost:5173) to use the app.

## Future Improvements

- Add user accounts so each person can manage a private list of applications.
- Move to a persistent hosted database such as PostgreSQL.
- Extract additional fields, such as location and salary, from job postings.

## Author

Ashley Mamvura · [GitHub](https://github.com/amamvura)
