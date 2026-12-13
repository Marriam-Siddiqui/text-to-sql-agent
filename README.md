# Text to SQL Analytics Agent

This is a small app for exploring New York City taxi trips by asking questions in plain English. It shows the SQL behind each answer, so you can see exactly how the data was queried.

The interface is built with React. A FastAPI service passes each question to a LangGraph agent, which uses Groq to write a DuckDB query. The agent checks that the query is a `SELECT` before running it against the trip data. Docker Compose can run the frontend and backend together.

## Run with Docker

You will need Docker Desktop with Docker Compose, a Groq API key, and the generated `lakehouse.duckdb` database. The database is not included in Git. If it does not exist yet, prepare it locally:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python build_lakehouse.py
```

Create a local `.env` file from the example:

```powershell
Copy-Item .env.example .env
```

Set `GROQ_API_KEY` in `.env`. Keep this file private; it is excluded from Git and the Docker build context. Start both containers from the project folder:

```powershell
docker compose up --build -d
```

Open the app at `http://localhost:5173`. The API is available at `http://localhost:8000`. To follow container logs:

```powershell
docker compose logs -f
```

Stop the containers and remove the Compose network with:

```powershell
docker compose down
```

The database stays in the project folder when the containers stop. After changing application code or Docker configuration, run `docker compose up --build -d` again to rebuild and start the services.

## Getting started

You will need Python, Node.js with npm, and a Groq API key.

Create and activate a Python environment, then install the backend packages:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

Create a local `.env` file from the example:

```powershell
Copy-Item .env.example .env
```

Set `GROQ_API_KEY` in `.env`; keep this file private.

Prepare the taxi data and start the backend:

```powershell
python build_lakehouse.py
uvicorn main:app
```

The data script downloads the January 2024 Yellow Taxi trip file the first time it runs and builds the DuckDB tables. Keep the backend running in this terminal.

Open another terminal to start the web app:

```powershell
cd frontend
npm install
npm run dev
```

Open the local address printed by Vite, usually `http://localhost:5173`. The API runs at `http://127.0.0.1:8000`.

## A little context

The agent uses the `gold_taxi_trips` table, which is prepared from the raw trip data. Ask a question such as “What is the average trip distance?” and the app will show the generated SQL alongside the result.

Your API key, downloaded trip data, generated database, and exported CSV stay out of the Git repository. The data and database can be recreated by running `build_lakehouse.py`.