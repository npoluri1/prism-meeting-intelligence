<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:4776E6,50:8E54E9,100:FF6A88&height=200&section=header&text=Prism&fontSize=70&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Universal%20Meeting%20Intelligence%20%E2%80%A2%20Every%20conversation.%20Instant%20clarity.&descAlignY=60&descSize=18" width="100%"/>

![React](https://img.shields.io/badge/React_18-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![OpenAI](https://img.shields.io/badge/GPT--4o--mini-412991?style=for-the-badge&logo=openai&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white)
![Celery](https://img.shields.io/badge/Celery_+_Redis-37814A?style=for-the-badge&logo=celery&logoColor=white)

**Paste a transcript or upload a recording. Get the summary, action items, decisions and risks in seconds.**

[🌐 Live demo](https://prism-meeting-intelligence.vercel.app) · [📖 API docs](https://prism-meeting-intelligence-production.up.railway.app/docs)

⭐ **If Prism saves you time, please give it a star!** ⭐

</div>

---

## ✨ What is Prism?

Prism turns any meeting transcript or recording into **structured, AI-powered insights**. It's tuned for **33 industries**, so a hospital board meeting, a sprint review and a sales call each get the right kind of summary.

## 🚀 Features

- 📝 **Executive summaries** of any meeting
- ✅ **Action items with owners**, tracked in their own table
- 🎯 **Key decisions, risks, topics, participants and sentiment**
- 🎙️ **Audio/video upload** with transcription (AssemblyAI) and background processing (Celery + Redis)
- 🏭 **33 industry domains** with tailored prompts: healthcare, finance, legal, IT, cybersecurity, sales, manufacturing, government and more
- 🏢 **Organisations, templates and analytics**
- 💬 **Chat with your meetings**
- 📅 **Calendar, Slack and webhook integrations**, plus email notifications
- 🧩 **Browser extension** for capturing meetings
- 🔐 **Magic-link sign-in** with Supabase Auth and row-level security
- 🧪 CI/CD with GitHub Actions; deploys to Vercel (frontend) and Railway (backend)

## 🧠 How it works

~~~
Transcript or recording
   │  POST /api/meetings           (status = pending)
   ▼
POST /api/meetings/{id}/process
   │  GPT-4o-mini + industry-specific prompt
   ▼
summary · action_items · decisions · risks · sentiment · topics · participants
   │  saved to Supabase Postgres  (status = done)
   ▼
React dashboard updates live
~~~

## ⚡ Quick Start

**Backend**

~~~bash
cd backend
cp .env.example .env          # OpenAI, Supabase and AssemblyAI keys
pip install -r requirements.txt
uvicorn main:app --reload --port 8000
~~~

**Frontend**

~~~bash
cd frontend
cp .env.local.example .env.local
npm install
npm run dev
~~~

**Or with Docker:** docker compose up --build (frontend at http://localhost, API at http://localhost:8000).

**Tests:** cd backend && pytest tests/ -v, and cd frontend && npm test -- --run.

## 🏗️ Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React 18, TypeScript, Vite, Tailwind CSS, React Router |
| Backend | FastAPI, Pydantic v2, Uvicorn, httpx |
| AI | OpenAI GPT-4o-mini, AssemblyAI transcription |
| Data & auth | Supabase Postgres, Supabase Auth and Storage |
| Async | Celery + Redis |
| DevOps | Docker, GitHub Actions, Vercel, Railway |

## 📁 Project Structure

~~~
prism-meeting-intelligence/
├── frontend/            # React + Vite SPA
├── backend/             # FastAPI: routers, services, worker
├── browser-extension/   # Meeting capture extension
├── docker/  docs/  scripts/
└── docker-compose.yml
~~~

## 🤝 Contributing

Issues and pull requests are welcome. A ⭐ helps others discover Prism.

<div align="center">

Made with ❤️ by [npoluri1](https://github.com/npoluri1)

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:FF6A88,50:8E54E9,100:4776E6&height=100&section=footer" width="100%"/>

</div>
