# 🚀 AWSLearn — Backend API

<div align="center">

![Node.js](https://img.shields.io/badge/Node.js-20.x-339933?style=for-the-badge&logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express.js-4.x-000000?style=for-the-badge&logo=express&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Containerized-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-EC2%20%7C%20RDS%20%7C%20ECR-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-CI%2FCD-D24939?style=for-the-badge&logo=jenkins&logoColor=white)

**REST API for the AWSLearn Platform — A student learning hub for AWS services**

[Frontend Repo](https://github.com/Sudipto-Acharya/3rd-Tier-Web-Application-Frontend) · [Portfolio](https://sudipto-acharya.vercel.app)

</div>

---

## 📌 Table of Contents

- [About the Project](#about-the-project)
- [Architecture](#architecture)
- [Tech Stack](#tech-stack)
- [API Endpoints](#api-endpoints)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [Docker](#docker)
- [CI/CD Pipeline](#cicd-pipeline)
- [Database Schema](#database-schema)
- [Author](#author)

---

## 📖 About the Project

AWSLearn is a full-stack web application where students can learn about AWS services like **EC2, S3, VPC, IAM, CloudWatch, CloudFront, and Route 53**. This repository contains the **Node.js backend API** that handles:

- 🔐 User authentication with JWT
- 📚 AWS service content and topics
- 📊 Learning progress tracking per user
- 💬 Community Q&A with likes system

---

## 🏗️ Architecture

This backend is part of a **3-Tier Architecture** deployed on AWS:

```
Internet
    ↓
CloudFront (HTTPS CDN)
    ↓
S3 (React Frontend)
    ↓ API Calls (HTTPS)
Nginx Reverse Proxy (Port 443)
    ↓
Node.js Backend (Port 5000) ← THIS REPO
    ↓
AWS RDS PostgreSQL
```

### CI/CD Flow

```
GitHub Push → Jenkins → Docker Build → Push to ECR → Deploy to EC2
```

---

## 🛠️ Tech Stack

| Category | Technology |
|---|---|
| Runtime | Node.js 20 |
| Framework | Express.js 4 |
| Database | PostgreSQL 16 (AWS RDS) |
| Authentication | JWT (jsonwebtoken) |
| Password Hashing | bcryptjs |
| ORM/Query | pg (node-postgres) |
| Containerization | Docker |
| Container Registry | AWS ECR (Public) |
| Reverse Proxy | Nginx (SSL) |
| CI/CD | Jenkins Freestyle |
| Hosting | AWS EC2 (Amazon Linux 2) |

---

## 📡 API Endpoints

### Auth Routes — `/api/auth`

| Method | Endpoint | Description | Auth |
|---|---|---|---|
| POST | `/api/auth/register` | Register new user | ❌ |
| POST | `/api/auth/login` | Login and get JWT token | ❌ |
| GET | `/api/auth/profile` | Get current user profile | ✅ |

### Services Routes — `/api/services`

| Method | Endpoint | Description | Auth |
|---|---|---|---|
| GET | `/api/services` | Get all AWS services | ❌ |
| GET | `/api/services/:slug` | Get service with topics | Optional |

### Progress Routes — `/api/progress`

| Method | Endpoint | Description | Auth |
|---|---|---|---|
| GET | `/api/progress` | Get user's overall progress | ✅ |
| PUT | `/api/progress/:topicId` | Mark topic complete/incomplete | ✅ |

### Questions Routes — `/api/questions`

| Method | Endpoint | Description | Auth |
|---|---|---|---|
| GET | `/api/questions/:serviceSlug` | Get questions for a service | Optional |
| POST | `/api/questions/:serviceSlug` | Post a new question | ✅ |
| POST | `/api/questions/like/:questionId` | Like or unlike a question | ✅ |

### Health Check

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/health` | Server health status |

---

## 🚀 Getting Started

### Prerequisites

- Node.js v18 or higher
- PostgreSQL 16
- npm v9 or higher

### 1. Clone the Repository

```bash
git clone https://github.com/Sudipto-Acharya/3rd-Tier-Architecture-Backend.git
cd 3rd-Tier-Architecture-Backend
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Set Up PostgreSQL

```bash
# Connect to PostgreSQL
psql -U postgres

# Create database
CREATE DATABASE awslearn;
\q
```

### 4. Run the Schema

```bash
psql -U postgres -d awslearn -f config/schema.sql
```

> ⚠️ **Windows users:** If you see encoding errors, use `schema_windows.sql` instead — it has no emoji characters.

### 5. Create .env File

```bash
# Linux/macOS
cp .env.example .env

# Windows PowerShell (avoids BOM encoding issues)
$content = "PORT=5000`nDATABASE_URL=postgresql://postgres:<password>@localhost:5432/awslearn`nJWT_SECRET=<your-secret>`nNODE_ENV=development"
[System.IO.File]::WriteAllText("$PWD\.env", $content, [System.Text.UTF8Encoding]::new($false))
```

### 6. Start the Server

```bash
# Development (auto-restart on changes)
npm run dev

# Production
npm start
```

Server starts at: **http://localhost:5000**

Test it: **http://localhost:5000/api/health**

---

## 🔐 Environment Variables

Create a `.env` file in the root directory:

```env
PORT=5000
DATABASE_URL=postgresql://postgres:<password>@localhost:5432/awslearn
JWT_SECRET=<your-strong-secret-key>
NODE_ENV=development
```

| Variable | Description | Required |
|---|---|---|
| `PORT` | Server port (default: 5000) | ✅ |
| `DATABASE_URL` | PostgreSQL connection string | ✅ |
| `JWT_SECRET` | Secret key for JWT signing | ✅ |
| `NODE_ENV` | Environment (development/production) | ✅ |

> ⚠️ **Never commit your `.env` file to GitHub.** It is listed in `.gitignore`.

---

## 🐳 Docker

### Build Image Locally

```bash
docker build -t awslearn-backend .
```

### Run Container Locally

```bash
docker run -d \
  --name awslearn_backend \
  -p 5000:5000 \
  -e PORT=5000 \
  -e NODE_ENV=production \
  -e DATABASE_URL=postgresql://postgres:<password>@<host>:5432/awslearn \
  -e JWT_SECRET=<your-secret> \
  awslearn-backend
```

### Using Docker Compose (local development)

```bash
# Start backend + local PostgreSQL
docker-compose up -d

# View logs
docker-compose logs -f backend

# Stop
docker-compose down
```

---

## ⚙️ CI/CD Pipeline

This project uses **Jenkins Freestyle** for automated CI/CD:

```
1. Developer pushes code to GitHub (main branch)
         ↓
2. GitHub Webhook triggers Jenkins
         ↓
3. Jenkins pulls latest code
         ↓
4. Docker image built from Dockerfile
         ↓
5. Image pushed to AWS ECR (Public)
         ↓
6. Jenkins SSHs into Backend EC2
         ↓
7. EC2 pulls latest image from ECR
         ↓
8. Old container stopped, new one started
         ↓
9. Container connects to AWS RDS PostgreSQL
         ↓
10. API is live! ✅
```

### Jenkins Environment Variables Required

| Variable | Description |
|---|---|
| `BACKEND_EC2_IP` | Private IP of Backend EC2 |
| `RDS_ENDPOINT` | AWS RDS PostgreSQL endpoint |
| `DB_PASSWORD` | RDS master password (Jenkins Secret) |
| `JWT_SECRET` | JWT key (Jenkins Secret) |

---

## 🗄️ Database Schema

The application uses 6 PostgreSQL tables:

```
users           — registered students
services        — AWS services (EC2, S3, etc.)
topics          — learning content per service
user_progress   — tracks completed topics per user
questions       — community Q&A per service
question_likes  — tracks which users liked which questions
```

### Entity Relationships

```
users ──────── user_progress ──── topics ──── services
  │                                               │
  └──────────── questions ────────────────────────┘
                    │
              question_likes
```

---

## 📁 Project Structure

```
backend/
├── config/
│   ├── db.js              # PostgreSQL connection pool
│   ├── schema.sql         # Database schema + seed data
│   └── schema_windows.sql # Windows-compatible schema (no emoji)
├── controllers/
│   ├── authController.js      # Register, login, profile
│   ├── serviceController.js   # AWS services and topics
│   ├── progressController.js  # Learning progress
│   └── questionController.js  # Q&A and likes
├── middleware/
│   └── auth.js            # JWT authentication middleware
├── routes/
│   ├── auth.js
│   ├── services.js
│   ├── progress.js
│   └── questions.js
├── .env.example           # Environment variable template
├── .gitignore
├── Dockerfile
├── docker-compose.yml
├── package.json
└── server.js              # Express app entry point
```

## 📄 Related Repositories

| Repo | Description |
|---|---|
| [Frontend](https://github.com/Sudipto-Acharya/3rd-Tier-Web-Application-Frontend) | React.js + S3 + CloudFront |
| [Backend](https://github.com/Sudipto-Acharya/3rd-Tier-Architecture-Backend) | Node.js + Express + Docker + PostgreSQL|

---

## 👨‍💻 Author

**Sudipto Acharya** — DevOps Engineer

[![GitHub](https://img.shields.io/badge/GitHub-Sudipto--Acharya-24292E?style=flat&logo=github)](https://github.com/Sudipto-Acharya)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Sudipto%20Acharya-0A66C2?style=flat&logo=linkedin)](https://www.linkedin.com/in/sudipto-acharya-8a3027258/)
[![Medium](https://img.shields.io/badge/Medium-Sudipto%20Acharya-12100E?style=flat&logo=medium&logoColor=white)](https://medium.com/@sudiptoacharya)
[![Portfolio](https://img.shields.io/badge/Portfolio-sudipto--acharya.vercel.app-FF6B35?style=flat&logo=vercel)](https://sudipto-acharya.vercel.app/)

---

<div align="center">
⭐ Star this repo if you found it helpful!
</div>