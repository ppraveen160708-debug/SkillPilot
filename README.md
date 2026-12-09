# SkillPilot

SkillPilot is an AI-powered career intelligence platform that connects a person's skills to job opportunities. It provides explainable job matching, evidence-based skill validation, skill-gap analysis, upskilling paths, and a what-if career simulator.

## Project structure

- `src/` contains the React and TypeScript frontend.
- `server.ts` contains the Vite development server and Gemini-backed API routes used by the frontend.
- `backend/` contains the FastAPI service, SQLAlchemy models, repositories, schemas, migrations, and seed data.
- `src/data/seedData.ts` contains the frontend demo data used for the product experience.

## Requirements

- Node.js 18 or newer
- npm
- Python 3.10 or newer
- A Gemini API key for AI-assisted features

## Frontend setup

```bash
npm install
cp .env.example .env
npm run dev
```

The Vite and Express development server runs at `http://localhost:3000`.

Run a type check with:

```bash
npm run lint
```

Create a production build with:

```bash
npm run build
npm start
```

## FastAPI backend setup

Create a virtual environment and install the backend dependencies:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r backend/requirements.txt
```

Start the API with:

```bash
uvicorn backend.app.main:app --reload --port 8000
```

The API documentation is available at `http://localhost:8000/docs` and the health endpoint is available at `http://localhost:8000/api/health`.

## Configuration

Copy `.env.example` to `.env` and set the values for the environment. Keep secrets in `.env`; it is ignored by Git. The example file contains the supported database, authentication, Gemini, storage, and CORS settings.

The default database configuration uses a local SQLite file. The database file is runtime data and is intentionally excluded from the repository.

## Database migrations

With the backend virtual environment active, run Alembic commands from the repository root:

```bash
alembic upgrade head
```

## License

No license has been specified for this project yet.
