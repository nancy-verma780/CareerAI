# CareerAI

Upload a resume and get your skills, a suggested role, a resume score, project ideas and a learning roadmap.

## Features
- Reads PDF and DOCX resumes
- Skill extraction, role recommendation, resume score, roadmap and project ideas
- Career chat powered by Google Gemini
- GitHub profile analysis
- Analysis history stored in Supabase

## Tech stack
- **Frontend:** Next.js, React, TypeScript, Tailwind CSS, Supabase Auth
- **Backend:** FastAPI, Supabase, Google Gemini, pypdf, python-docx

## API
| Method | Route | What it does |
| --- | --- | --- |
| POST | `/upload-resume` | Analyses a resume |
| GET | `/history/{email}` | Returns saved analyses |
| POST | `/career-chat` | Answers a career question |
| GET | `/github-analysis/{username}` | Analyses a GitHub profile |

## Run locally

Backend:

```bash
cd backend
pip install -r requirements.txt
uvicorn main:app --reload
```

Set `GEMINI_API_KEY`, `SUPABASE_URL` and `SUPABASE_KEY` in `backend/.env`.

Frontend:

```bash
cd frontend
npm install
npm run dev
```

Set `NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_KEY` in `frontend/.env.local`, then open http://localhost:3000.

## Current limitations
- The skill gap is always compared against the "machine learning engineer" role.
- Saved analyses use a placeholder email instead of the signed-in user.
- `backend/app/resume.py` (text extraction) is not in the repository yet, so the backend will not start from a fresh clone.
