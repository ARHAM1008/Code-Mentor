# CodeMentor – AI System Design Interview Platform

A full-stack AI-powered mentoring platform that simulates real System Design interviews conducted by Senior Software Engineers. Built with **Next.js 15** (frontend) and **FastAPI** (backend).

![CodeMentor](https://img.shields.io/badge/CodeMentor-AI%20Platform-blue?style=for-the-badge)
![Next.js](https://img.shields.io/badge/Next.js-15-black?style=flat-square&logo=next.js)
![FastAPI](https://img.shields.io/badge/FastAPI-0.115-009688?style=flat-square&logo=fastapi)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=flat-square&logo=typescript)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?style=flat-square&logo=postgresql)

---

## 🚀 Features

- **AI-Powered Evaluation** – Get scored across 9 categories by an AI that simulates Senior Staff Engineers
- **10+ System Design Challenges** – Practice with real FAANG-style problems (WhatsApp, Uber, Netflix, etc.)
- **Interactive Follow-ups** – AI asks challenging follow-up questions that deepen your understanding
- **Progress Analytics** – Track improvement with radar charts, score trends, and skill breakdowns
- **Global Leaderboard** – Compete with peers worldwide
- **Admin Dashboard** – Manage users, challenges, and view platform analytics
- **Premium Dark UI** – Glassmorphism design with smooth Framer Motion animations

---

## 🛠 Tech Stack

### Frontend
| Technology | Purpose |
|---|---|
| Next.js 15 | React Framework (App Router) |
| TypeScript | Type Safety |
| Tailwind CSS | Styling |
| Framer Motion | Animations |
| Recharts | Analytics Charts |
| Axios | API Requests |
| Lucide React | Icons |

### Backend
| Technology | Purpose |
|---|---|
| FastAPI | REST API Framework |
| Python 3.12+ | Backend Language |
| SQLAlchemy | ORM |
| PostgreSQL / SQLite | Database |
| python-jose | JWT Authentication |
| passlib + bcrypt | Password Hashing |
| OpenAI API | AI Evaluation |

### Deployment
| Component | Platform |
|---|---|
| Frontend | Vercel |
| Backend | Render |
| Database | Supabase PostgreSQL |

---

## 📦 Local Development Setup

### Prerequisites
- **Node.js** 18+ and npm
- **Python** 3.10+
- **Git**

### 1. Clone the Repository
```bash
git clone <your-repo-url>
cd "Code mentor"
```

### 2. Backend Setup
```bash
cd backend

# Create virtual environment
python -m venv venv

# Activate it
# Windows:
venv\Scripts\activate
# macOS/Linux:
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Copy env file
copy .env.example .env
# Edit .env with your settings (SQLite works out of the box)

# Start the server
uvicorn app.main:app --reload --port 8000
```

The API will be available at `http://localhost:8000`
- API docs: `http://localhost:8000/docs`
- Default admin: `admin@codementor.com` / `admin123`

### 3. Frontend Setup
```bash
cd frontend

# Install dependencies
npm install

# Start dev server
npm run dev
```

The frontend will be available at `http://localhost:3000`

---

## 🌐 Deployment

### Frontend → Vercel

1. Push your code to GitHub
2. Go to [vercel.com](https://vercel.com) and import the repository
3. Set the **Root Directory** to `frontend`
4. Add environment variable:
   - `NEXT_PUBLIC_API_URL` = `https://your-backend.onrender.com/api`
5. Deploy!

### Backend → Render

1. Go to [render.com](https://render.com) and create a new **Web Service**
2. Connect your GitHub repository
3. Set the **Root Directory** to `backend`
4. Set:
   - **Build Command**: `pip install -r requirements.txt`
   - **Start Command**: `uvicorn app.main:app --host 0.0.0.0 --port $PORT`
5. Add environment variables:
   - `DATABASE_URL` = your Supabase PostgreSQL connection string
   - `JWT_SECRET_KEY` = a strong random secret
   - `OPENAI_API_KEY` = your OpenAI API key
   - `FRONTEND_URL` = your Vercel deployment URL
   - `CORS_ORIGINS` = your Vercel deployment URL
   - `ENVIRONMENT` = `production`
6. Deploy!

### Database → Supabase

1. Create a project at [supabase.com](https://supabase.com)
2. Go to **Settings > Database** and copy the connection string
3. Use it as `DATABASE_URL` in your Render environment variables

---

## 📁 Project Structure

```
Code mentor/
├── backend/
│   ├── app/
│   │   ├── core/          # Config, security, dependencies
│   │   ├── database/      # Connection, seed data
│   │   ├── models/        # SQLAlchemy models
│   │   ├── schemas/       # Pydantic schemas
│   │   ├── routers/       # API endpoints
│   │   ├── services/      # Business logic (AI, analytics)
│   │   └── main.py        # FastAPI entry point
│   ├── requirements.txt
│   ├── render.yaml
│   └── .env.example
│
├── frontend/
│   ├── src/
│   │   ├── app/           # Next.js App Router pages
│   │   ├── services/      # API service layer
│   │   ├── types/         # TypeScript interfaces
│   │   └── lib/           # Utility functions
│   ├── package.json
│   └── next.config.ts
│
├── prd.md                 # Product Requirements
├── stackprd.md            # Technical Stack PRD
└── # Design PRD .md       # Design Requirements
```

---

## 🔑 API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/auth/register` | Register new user |
| POST | `/api/auth/login` | Login |
| GET | `/api/auth/profile` | Get current user |
| GET | `/api/challenges` | List challenges |
| GET | `/api/challenges/:id` | Get challenge details |
| POST | `/api/interviews` | Submit interview |
| GET | `/api/interviews/history` | Get interview history |
| POST | `/api/ai/follow-up` | Ask AI follow-up |
| GET | `/api/analytics/dashboard` | Dashboard stats |
| GET | `/api/analytics/leaderboard` | Global leaderboard |
| GET | `/api/admin/users` | Admin: list users |
| GET | `/api/admin/analytics` | Admin: platform stats |

---

## 🎨 Design System

- **Theme**: Dark mode with glassmorphism
- **Colors**: Deep Navy (#0F172A), Electric Blue (#3B82F6), Purple (#8B5CF6)
- **Typography**: Inter font family
- **Animations**: Framer Motion page transitions, hover effects
- **Components**: Glass cards, gradient buttons, skeleton loaders

---

## 📝 Default Credentials

| Role | Email | Password |
|------|-------|----------|
| Admin | admin@codementor.com | admin123 |

---

## 📄 License

This project is built as a Final Year Engineering Project.
