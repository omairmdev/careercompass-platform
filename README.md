# CareerCompass

**A job platform where AI does the career legwork.** Candidates get job recommendations matched to their skills, an ATS score for their resume, recorded mock interviews with feedback, and a chat assistant that can search, save and apply to jobs for them. Recruiters post jobs, review applicants and shortlist candidates.

This is a team project with [@TalhaaIqbal](https://github.com/TalhaaIqbal). See [Who built what](#who-built-what).

<!-- Screenshot: add a picture of the candidate dashboard or the agent chat here, for example
![CareerCompass dashboard](docs/screenshots/dashboard.png) -->

## What it does

- **Agentic career assistant:** a chat agent built with LangChain.js and OpenAI that acts on the user's account through 12 tools. It can read and update the profile, search jobs, read job details, save jobs, apply, list applications, and add skills, experience, education and certifications. Each user's conversation is stored in MongoDB, and every tool is scoped to the user ID from their JWT.
- **Job recommendations:** candidate profiles and job posts are embedded with Sentence Transformers (`all-MiniLM-L6-v2`) and ranked by cosine similarity.
- **Resume ATS score:** upload a PDF or DOCX resume and get a match score against a job, using spaCy keyword extraction and semantic similarity.
- **AI mock interviews:** the candidate records answers on video. The Python service transcribes speech with Whisper, scores answer correctness with Gemini, reads facial emotion frame by frame with DeepFace, and returns written feedback. Questions can also be generated for a custom role.
- **Recruiter tools:** job posting, applicant tracking with statuses, shortlists, candidate search and posting stats.
- **Social layer:** timeline posts, blogs, follows, direct chat, and notifications with browser push for premium users.
- **Payments and admin:** a Stripe subscription for premium features, and an admin dashboard for users, skills and interviews.

## Architecture

```mermaid
flowchart LR
    U[Candidate or recruiter] --> FE[Next.js frontend<br/>React, TypeScript, Zustand]
    FE -->|REST + JWT| EX[Express API<br/>TypeScript]
    EX --> DB[(MongoDB)]
    EX --> RD[(Redis cache)]
    EX --> AG[LangChain.js agent<br/>12 tools]
    AG --> OAI[OpenAI]
    AG --> DB
    EX --> ST[Stripe]
    EX -->|video, resume| PY[FastAPI AI service]
    PY --> W[Whisper<br/>speech to text]
    PY --> DF[DeepFace<br/>emotion]
    PY --> GM[Gemini<br/>answer scoring]
    PY --> SBERT[Sentence Transformers<br/>matching and ATS]
    PY --> DB
```

The Express API owns users, jobs and the agent. Heavy ML work (video, speech, embeddings) runs in a separate Python service, so the Node API stays responsive. Redis caches posts, users and analytics, and the app keeps working if Redis is down.

## Tech stack

| Layer | Tools |
|---|---|
| Frontend | Next.js, React, TypeScript, Tailwind CSS, Zustand, TipTap, Recharts |
| API | Express, TypeScript, Mongoose, Redis (ioredis), JWT, Zod, Helmet, rate limiting |
| AI agent | LangChain.js, OpenAI |
| AI service | FastAPI, Whisper, DeepFace, OpenCV, Sentence Transformers, spaCy, Gemini |
| Data and infra | MongoDB, Redis, Stripe, Web Push, Docker |

## Run it locally

You need Node.js, Python 3, MongoDB and (optionally) Redis. Start each service in its own terminal:

```bash
# Express API on port 3001
cd backend
npm install
npm run seed      # optional sample data
npm run dev

# FastAPI AI service on port 8000
cd fastapi-backend
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload

# Frontend on port 3000
cd frontend
npm install
npm run dev
```

Then open http://localhost:3000. A `docker-compose.yml` with all five services (MongoDB, Redis, Express, FastAPI, Next.js) is included as a starting point for containers.

### Environment variables

`backend/.env`

```dotenv
PORT=3001
MONGO_URI=mongodb://localhost:27017/careercompass
JWT_SECRET=change-me
OPENAI_API_KEY=your-openai-key          # agent chat
FASTAPI_BASE_URL=http://localhost:8000
FRONTEND_URL=http://localhost:3000
STRIPE_SECRET_KEY=your-stripe-key       # premium plan
STRIPE_PREMIUM_PRICE_ID=price_123
REDIS_HOST=localhost                    # optional, caching
REDIS_PORT=6379
VAPID_PUBLIC_KEY=                       # optional, push notifications
VAPID_PRIVATE_KEY=                      # generate with: npx web-push generate-vapid-keys
VAPID_SUBJECT=mailto:you@example.com
```

`fastapi-backend/.env`

```dotenv
MONGO_URI=mongodb://localhost:27017
DB_NAME=careercompass
GEMINI_API_KEY=your-gemini-key          # interview answer scoring
OPENAI_API_KEY=your-openai-key
```

`frontend/.env.local`

```dotenv
NEXT_PUBLIC_API_URL=http://localhost:3001/api
```

## Project structure

```
frontend/                    Next.js app: candidate, recruiter and admin dashboards
backend/                     Express API: models, routes, agent controller
  src/services/agentTools.ts the agent's 12 tools
  src/ai/                    research notebooks (resume parser, job matching, answer scoring)
fastapi-backend/             Python AI service: interview video, ATS score, job recommendations
docker-compose.yml
```

## Who built what

- **[@omairmdev](https://github.com/omairmdev):** the agentic career assistant, including the LangChain.js agent, its tool layer, chat memory and the chat UI.
- **[@TalhaaIqbal](https://github.com/TalhaaIqbal):** the AI mock interview pipeline, including the question algorithm, parallel video processing and custom interview questions.

A deeper write-up of the agent, with a demo script, is in [agentic_ai_overview.md](agentic_ai_overview.md).
