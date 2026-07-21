# Product Requirements Document (PRD)

# CodeMentor – AI System Design Interview Platform

**Version:** 1.0
**Project Type:** Final Year Engineering Project
**Owner:** Student Team
**Technology:** AI Powered Web Application

---

# 1. Executive Summary

## Project Name

**CodeMentor – AI System Design Interview Platform**

## Vision

Build an AI-powered mentoring platform that simulates real System Design interviews conducted by Senior Software Engineers. Instead of providing direct answers, the AI evaluates architectural decisions, asks challenging follow-up questions, explains trade-offs, and provides actionable feedback.

The platform should provide an interview-like experience similar to those used at Google, Amazon, Meta, Microsoft, and Uber.

---

# 2. Problem Statement

Students can practice Data Structures & Algorithms individually, but they often struggle with System Design because they lack experienced mentors to critique their architectural decisions.

Current AI tools tend to reveal complete solutions rather than encouraging reasoning.

CodeMentor addresses this gap by acting as an interactive Senior Engineer who guides students through questioning and feedback.

---

# 3. Objectives

* Help students practice System Design interviews.
* Encourage architectural thinking.
* Provide AI-driven evaluations.
* Offer constructive feedback.
* Track learning progress.
* Deliver a modern SaaS-like user experience.

---

# 4. Target Users

### Primary Users

* Engineering Students
* Final Year Students
* Placement Aspirants
* Software Engineers

### Secondary Users

* Professors
* Training Institutes
* Coding Clubs

### Admin Users

* Project Administrator
* Faculty

---

# 5. Success Metrics

* User Registration
* Interview Completion Rate
* AI Feedback Accuracy
* Average Session Duration
* Returning Users
* Average Improvement Score

---

# 6. Functional Requirements

## Authentication

* User Registration
* Login
* Logout
* JWT Authentication
* Password Reset
* Forgot Password
* Protected Routes
* User Profile

---

## Dashboard

Display:

* Total Interviews
* Average Score
* Recent Interviews
* Current Level
* Progress Analytics
* Activity Timeline
* Recommended Challenges

---

## Challenge Library

Challenges include:

* WhatsApp
* Instagram
* Uber
* Netflix
* Amazon
* YouTube
* Google Drive
* Twitter/X
* Food Delivery Platform
* Ride Sharing Platform

Each challenge contains:

* Description
* Requirements
* Functional Requirements
* Non-functional Requirements
* Expected Scale
* Constraints
* Difficulty
* Tags

---

## Interview Submission

Student selects:

### Database

* PostgreSQL
* MySQL
* MongoDB
* Cassandra
* DynamoDB

### Cache

* Redis
* Memcached
* None

### Authentication

* JWT
* OAuth
* Session

### Architecture

* Monolith
* Microservices
* Serverless

### Communication

* REST
* gRPC
* WebSocket

### Object Storage

* AWS S3
* Local Storage

### Queue

* Kafka
* RabbitMQ
* None

### Monitoring

* Prometheus
* Grafana
* ELK Stack

---

Student writes:

* Architecture Explanation
* API Design
* Scaling Strategy
* Database Design
* Failure Handling
* Security Design
* Cost Optimization

---

## AI Mentor

The AI should:

* Evaluate decisions
* Identify weaknesses
* Explain trade-offs
* Ask follow-up questions
* Simulate Senior Staff Engineer behavior
* Avoid revealing complete solutions immediately

Example Questions:

* Why MongoDB?
* How will cache recover?
* Why not PostgreSQL?
* What happens during regional outages?
* How do you ensure consistency?
* How do you prevent duplicate messages?

---

## AI Scoring

Categories:

* Architecture
* Database
* Scalability
* Availability
* Consistency
* Security
* API Design
* Cost Optimization
* Monitoring
* Overall Score

Output:

* Numerical Score
* Radar Chart
* AI Feedback
* Strengths
* Weaknesses
* Recommendations

---

## Interview History

* Previous Sessions
* AI Feedback
* Compare Scores
* Progress Graph
* Timeline
* Session Details

---

## Admin Panel

Dashboard

Manage:

* Users
* Challenges
* Interview Sessions
* Leaderboard
* AI Usage
* Analytics

CRUD Operations:

* Users
* Challenges
* Admin Accounts

---

# 7. Non-Functional Requirements

## Performance

* Fast page loads
* Lazy Loading
* API response under 500 ms
* Optimized queries

## Security

* JWT Authentication
* bcrypt Password Hashing
* Input Validation
* SQL Injection Protection
* CORS
* Environment Variables
* Rate Limiting

## Scalability

Support:

* Thousands of users
* Modular architecture
* Reusable components
* Clean service layers

## Reliability

* Error handling
* Logging
* Retry mechanisms
* Validation

---

# 8. UI/UX Requirements

Design Style:

* Premium SaaS
* Dark Theme
* Blue & Purple Gradient
* Glassmorphism
* Rounded Cards
* Soft Shadows
* Animated Background
* Responsive Layout

Animations:

* Framer Motion
* Smooth Scrolling
* Hover Effects
* Animated Cards
* Page Transitions
* Floating Elements

3D Elements:

* React Three Fiber
* Floating Cubes
* 3D Laptop
* Particle Effects

Typography:

* Modern
* Spacious
* Minimal

---

# 9. Pages

## Public

* Landing Page
* Login
* Register
* Forgot Password
* Reset Password
* About
* FAQ

## Authenticated

* Dashboard
* Profile
* Challenge Library
* Interview Form
* AI Feedback
* History
* Analytics

## Admin

* Dashboard
* Users
* Challenges
* Analytics
* Leaderboard
* Settings

---

# 10. Database Design

Tables

## Users

* id
* name
* email
* password_hash
* role
* created_at

## Challenges

* id
* title
* difficulty
* description
* requirements

## InterviewSessions

* id
* user_id
* challenge_id
* started_at
* completed_at

## InterviewAnswers

* id
* interview_id
* architecture
* database
* cache
* explanation

## Scores

* id
* interview_id
* architecture_score
* scalability_score
* database_score
* security_score
* total_score

## AIFeedback

* id
* interview_id
* strengths
* weaknesses
* recommendations
* follow_up_questions

## Admin

* id
* email
* password_hash

---

# 11. Technology Stack

Frontend

* Next.js 15
* TypeScript
* Tailwind CSS
* Shadcn UI
* React Three Fiber
* Three.js
* React Flow
* Framer Motion
* Recharts
* React Hook Form
* Zod

Backend

* FastAPI
* SQLAlchemy
* PostgreSQL
* Alembic
* JWT
* bcrypt
* OpenAI API

Deployment

Frontend

* Vercel

Backend

* Render

Database

* Supabase PostgreSQL

---

# 12. API Modules

Authentication

* Register
* Login
* Forgot Password
* Reset Password

Users

* Profile
* Update Profile

Challenges

* Get All
* Get One
* Create
* Update
* Delete

Interviews

* Submit
* History
* Details

AI

* Evaluate
* Feedback
* Follow-up Questions

Analytics

* Dashboard
* Progress
* Leaderboard

Admin

* Users
* Challenges
* Analytics

---

# 13. Folder Structure

Frontend

```
src/
 ├── app/
 ├── components/
 ├── hooks/
 ├── services/
 ├── types/
 ├── lib/
 ├── styles/
 └── utils/
```

Backend

```
app/
 ├── routers/
 ├── services/
 ├── schemas/
 ├── models/
 ├── auth/
 ├── middleware/
 ├── database/
 ├── core/
 ├── utils/
 └── main.py
```

---

# 14. Milestones

Phase 1

* Project Setup
* Database
* Authentication

Phase 2

* Dashboard
* Challenges
* Interview Form

Phase 3

* AI Integration
* Feedback Engine

Phase 4

* Analytics
* Admin Panel

Phase 5

* Deployment
* Documentation
* Testing

---

# 15. Deliverables

* Source Code
* Backend API
* Frontend Application
* Database Schema
* README
* Installation Guide
* Deployment Guide
* API Documentation
* Architecture Diagram
* Project Report
* PPT Outline

---

# 16. Future Enhancements

* Voice-based Interview Mode
* AI Whiteboard
* Live Architecture Diagram Generator
* Multi-language Support
* Resume-Based Personalized Interviews
* Team Interview Sessions
* AI Interview Recording
* Leaderboards
* Certificate Generation
* Mock Interview Scheduling

---

# 17. Acceptance Criteria

The project will be considered complete when:

* User authentication is functional.
* Users can select and complete interview challenges.
* AI evaluates responses and asks follow-up questions.
* Dashboard displays analytics and history.
* Admin panel manages users and challenges.
* Application is responsive and deployable.
* Code follows clean architecture.
* Documentation is complete.
