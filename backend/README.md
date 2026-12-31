Adventure-AI Backend

The backend is a FastAPI service for the Choose Your Own Adventure game. It generates interactive stories with OpenAI/LangChain, stores stories and jobs in a SQL database, and exposes REST endpoints to the frontend.

Features

Create generated adventure stories from a theme
Track asynchronous story-generation jobs
Retrieve complete stories and their branching nodes
Use session cookies to associate requests with generated stories
Serve interactive API documentation with Swagger UI and ReDoc

Technology

Python 3.13+
FastAPI and Uvicorn
SQLAlchemy
PostgreSQL or SQLite for local development
OpenAI through LangChain

Environment Variables

Create a .env file in the backend directory:

OPENAI_API_KEY=your-openai-api-key
ALLOWED_ORIGINS=http://localhost:5173
API_PREFIX=/api
DEBUG=true

# Required when DEBUG=false
DB_USER=postgres
DB_PASSWORD=postgres
DB_HOST=localhost
DB_PORT=5432
DB_NAME=adventure_ai

Set DEBUG=true to use DATABASE_URL directly. Set DEBUG=false to build the PostgreSQL connection URL from the DB_* variables.

Run Locally

From the backend directory:

pip install -r requirements.txt
python main.py

The API will be available at http://localhost:8000. Interactive documentation is available at:

Swagger UI: http://localhost:8000/docs
ReDoc: http://localhost:8000/redoc

API Routes

All application routes use the configured API_PREFIX (default /api):

POST /api/stories/create - starts story generation for a theme
GET /api/jobs/{job_id} - returns the status of a story-generation job
GET /api/stories/{story_id}/complete - returns a complete story and its branching nodes

