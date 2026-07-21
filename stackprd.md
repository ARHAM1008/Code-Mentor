# Stack PRD (Technical Product Requirements Document)

# CodeMentor – AI System Design Interview Platform

**Version:** 1.0
**Project Type:** AI-Powered Full Stack Web Application
**Architecture:** Modern Three-Tier Architecture
**Deployment:** Cloud Ready (No Docker)

---

# 1. Technology Stack

## Frontend

| Technology        | Purpose               |
| ----------------- | --------------------- |
| Next.js 15        | React Framework       |
| TypeScript        | Type Safety           |
| Tailwind CSS      | Styling               |
| Shadcn UI         | UI Components         |
| Framer Motion     | Animations            |
| React Three Fiber | 3D Graphics           |
| Three.js          | 3D Rendering          |
| React Flow        | Architecture Diagrams |
| Recharts          | Analytics Charts      |
| React Hook Form   | Forms                 |
| Zod               | Validation            |
| Axios             | API Requests          |
| Lucide React      | Icons                 |

---

## Backend

| Technology       | Purpose             |
| ---------------- | ------------------- |
| FastAPI          | REST API Framework  |
| Python 3.12+     | Backend Language    |
| SQLAlchemy       | ORM                 |
| Alembic          | Database Migrations |
| Pydantic v2      | Validation          |
| python-jose      | JWT Authentication  |
| bcrypt / passlib | Password Hashing    |
| Uvicorn          | ASGI Server         |
| Loguru / Logging | Logging             |
| SlowAPI          | Rate Limiting       |

---

## Database

| Technology          | Purpose              |
| ------------------- | -------------------- |
| PostgreSQL          | Primary Database     |
| Supabase PostgreSQL | Production Database  |
| Local PostgreSQL    | Development Database |

---

## AI Layer

| Technology         | Purpose                  |
| ------------------ | ------------------------ |
| OpenAI GPT API     | AI Mentor                |
| Prompt Engineering | System Design Evaluation |
| JSON Response Mode | Structured AI Output     |

---

## Deployment

| Component | Platform      |
| --------- | ------------- |
| Frontend  | Vercel        |
| Backend   | Render        |
| Database  | Supabase      |
| Storage   | Local Uploads |

---

# 2. System Architecture

```text
Browser (Next.js)
        │
        ▼
REST API
        │
        ▼
FastAPI Backend
        │
 ┌──────┼─────────┐
 │      │         │
 ▼      ▼         ▼
Auth  AI Layer  Services
 │      │         │
 └──────┼─────────┘
        ▼
SQLAlchemy ORM
        ▼
PostgreSQL
```

---

# 3. Frontend Folder Structure

```text
frontend/
│
├── src/
│   ├── app/
│   ├── components/
│   │     ├── ui/
│   │     ├── dashboard/
│   │     ├── interview/
│   │     ├── landing/
│   │     └── charts/
│   ├── hooks/
│   ├── services/
│   ├── lib/
│   ├── types/
│   ├── utils/
│   ├── styles/
│   └── assets/
│
├── public/
├── package.json
└── tsconfig.json
```

---

# 4. Backend Folder Structure

```text
backend/
│
├── app/
│
├── auth/
│
├── core/
│
├── database/
│
├── middleware/
│
├── models/
│
├── routers/
│
├── schemas/
│
├── services/
│
├── utils/
│
├── uploads/
│
├── alembic/
│
├── tests/
│
├── main.py
│
└── requirements.txt
```

---

# 5. Database Schema

## Tables

* Users
* Challenges
* InterviewSessions
* InterviewAnswers
* Scores
* AIFeedback
* AdminUsers

### Relationships

* One User → Many Interview Sessions
* One Challenge → Many Sessions
* One Session → One Score
* One Session → One AI Feedback
* One Session → Many Follow-up Questions

---

# 6. Authentication Stack

* JWT Authentication
* Refresh Tokens
* bcrypt Password Hashing
* Role-Based Access Control (RBAC)
* Protected API Routes
* Protected Frontend Pages

---

# 7. API Modules

## Authentication

* POST /auth/register
* POST /auth/login
* POST /auth/forgot-password
* POST /auth/reset-password
* GET /auth/profile

## Challenges

* GET /challenges
* GET /challenges/{id}
* POST /challenges (Admin)
* PUT /challenges/{id}
* DELETE /challenges/{id}

## Interviews

* POST /interviews
* GET /interviews/history
* GET /interviews/{id}

## AI

* POST /ai/evaluate
* POST /ai/follow-up

## Analytics

* GET /analytics/dashboard
* GET /analytics/progress
* GET /analytics/leaderboard

## Admin

* GET /admin/users
* GET /admin/challenges
* GET /admin/analytics

---

# 8. AI Service Architecture

## Input

* Challenge Details
* Student Architecture Choices
* Free-Text Explanation

## Processing

* Prompt Builder
* OpenAI GPT API
* Response Validation
* JSON Parsing

## Output

* Architecture Score
* Database Score
* Security Score
* Scalability Score
* Cost Score
* Overall Score
* Strengths
* Weaknesses
* Recommendations
* Follow-up Questions

---

# 9. Frontend Features

* Landing Page
* Authentication
* Dashboard
* Challenge Library
* Interview Form
* AI Feedback Page
* Analytics
* User Profile
* Admin Dashboard

---

# 10. UI Design System

Theme:

* Dark Mode
* Blue/Purple Gradient
* Glassmorphism

Components:

* Gradient Cards
* Animated Buttons
* Glass Navigation
* Floating Sidebar
* Interactive Charts
* Skeleton Loaders
* Toast Notifications

Animations:

* Framer Motion
* Page Transitions
* Scroll Animations
* Hover Effects
* React Three Fiber Hero Scene

---

# 11. Security Standards

* JWT Authentication
* bcrypt Password Hashing
* CORS Protection
* Environment Variables
* Input Validation
* SQL Injection Protection (ORM)
* XSS Prevention
* Rate Limiting
* Secure HTTP Headers

---

# 12. Environment Variables

## Frontend (.env.local)

* NEXT_PUBLIC_API_URL
* NEXT_PUBLIC_APP_NAME

## Backend (.env)

* DATABASE_URL
* JWT_SECRET_KEY
* JWT_ALGORITHM
* ACCESS_TOKEN_EXPIRE_MINUTES
* OPENAI_API_KEY
* FRONTEND_URL
* CORS_ORIGINS
* ENVIRONMENT

---

# 13. Performance Strategy

Frontend:

* Code Splitting
* Lazy Loading
* Image Optimization
* Route Prefetching

Backend:

* Async FastAPI Endpoints
* Optimized SQL Queries
* Connection Pooling
* Pagination
* Structured Logging

Database:

* Indexed Foreign Keys
* Query Optimization
* Alembic Migrations

---

# 14. Deployment Strategy

Frontend:

* Build with Next.js
* Deploy to Vercel

Backend:

* Uvicorn + FastAPI
* Deploy to Render

Database:

* Supabase PostgreSQL

CI/CD:

* GitHub Repository
* Automatic Deployments on Push

---

# 15. Development Milestones

### Phase 1

* Repository Setup
* Folder Structure
* Database Configuration

### Phase 2

* Authentication Module
* User Management

### Phase 3

* Challenge Library
* Interview Form

### Phase 4

* AI Mentor Integration
* Scoring Engine

### Phase 5

* Dashboard
* Analytics
* History

### Phase 6

* Admin Panel

### Phase 7

* Testing
* Documentation
* Deployment

---

# 16. Quality Standards

* TypeScript Strict Mode
* Reusable Components
* Clean Architecture
* SOLID Principles
* Modular Services
* Error Boundaries
* Loading & Empty States
* Responsive Design
* API Validation
* Unit & Integration Tests

---

# 17. Deliverables

* Complete Frontend (Next.js)
* Complete Backend (FastAPI)
* PostgreSQL Database Schema
* Alembic Migrations
* AI Prompt Templates
* REST API Documentation
* README.md
* Installation Guide
* Deployment Guide
* Architecture Diagram
* Database ER Diagram
* Final Project Report
* PPT Outline

