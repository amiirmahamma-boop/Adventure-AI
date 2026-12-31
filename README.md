# Adventure-AI

An AI-powered choose-your-own-adventure game with a React frontend and a FastAPI backend.

## Features

- Generate branching adventure stories from a theme
- Explore interactive story paths with generated choices
- Load and continue stories through shareable URLs
- Generate optional story images

## Tech Stack

**Frontend**

- React 19
- Vite
- React Router
- Axios

**Backend**

- FastAPI
- SQLAlchemy
- LangChain
- OpenAI
- SQLite for local development

## Project Structure

```text
frontend/   React and Vite client
backend/    FastAPI application and API routes
```

## Prerequisites

- Node.js 18 or newer
- Python 3.13
- An OpenAI API key

## Local Setup

### 1. Configure the backend

Create `backend/.env` if it does not exist:

```env
API_PREFIX=/api
DEBUG=True
ALLOWED_ORIGINS=http://localhost:5173
OPENAI_API_KEY=your-openai-api-key
DATABASE_URL=sqlite:///./databse.db
```

Install dependencies and start FastAPI:

```bash
cd backend
python -m pip install -r requirements.txt
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

The API documentation will be available at `http://localhost:8000/docs`.

### 2. Start the frontend

In a separate terminal:

```bash
cd frontend
npm install
npm run dev
```

Open `http://localhost:5173`.

## Scripts

### Frontend

```bash
npm run dev
npm run build
npm run lint
npm run preview
```

### Backend

```bash
uvicorn main:app --reload
```
