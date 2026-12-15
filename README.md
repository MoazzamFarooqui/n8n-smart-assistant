<div align="center">

# n8n Smart Assistant

### Learn n8n. Build with AI. Deploy in one prompt.

An AI-powered full-stack platform that teaches n8n from zero, and turns a plain-English sentence into a **generated, validated, security-audited, deployed and executed** n8n workflow in a single click.

</div>

---

## Table of Contents

* [Project Overview](#project-overview)
* [Features](#features)
* [How the AI Pipeline Works](#how-the-ai-pipeline-works)
* [Architecture](#architecture)
* [Prerequisites](#prerequisites)
* [Installation](#installation)
* [Environment Variables](#environment-variables)
* [Google OAuth Setup](#google-oauth-setup)
* [Running the Application](#running-the-application)
* [Running with Docker](#running-with-docker)
* [Usage Guide](#usage-guide)
* [Screenshots](#screenshots)
* [API Reference](#api-reference)
* [Testing and Verification](#testing-and-verification)
* [Project Structure](#project-structure)
* [Technologies Used](#technologies-used)
* [Troubleshooting](#troubleshooting)
* [Contributing](#contributing)
* [License](#license)
* [Support](#support)
* [Created By](#created-by)

---

# Project Overview

n8n is a powerful automation tool, but for beginners the learning curve is steep: dozens of nodes, JSON workflows, credentials, and cryptic error messages. Building even a simple automation takes time, trial and error.

**n8n Smart Assistant** removes that friction. It is a mobile-first learning companion **and** an AI automation builder, made of three parts:

* **A React frontend** (n8n Mini) with a library of nodes, integrations, workflow templates, lessons, and an AI mentor.
* **An Express + TypeScript backend** that talks to Google Gemini for AI features and to the n8n REST API for real workflow control.
* **A MySQL database** that stores users, workflows, execution history, chat sessions, and per-user credentials.

Describe what you want, for example *"When the webhook is triggered, send an email through Gmail with the subject Automation Alert"*, and the platform generates the workflow, checks it, audits it for risks, deploys it to your n8n instance, runs it, and shows you the result. If a run fails, the real n8n error is translated into plain English with suggested fixes.

---

# Features

### Learn n8n
* Library of **21 nodes** explained in simple language (Webhook, HTTP Request, Gmail, Google Sheets, Set, Merge, Switch, If, Code, Schedule Trigger, Slack, Discord, WhatsApp, AI Agent, Gemini and more)
* **6+ integration guides** with step-by-step connection instructions
* **14 real project workflow templates**
* **22 bite-sized lessons and articles**
* Roadmap, business ideas, career guide, and latest n8n features
* Built-in **AI Mentor** chatbot with saved chat history

### Build with AI
* **One prompt to a running workflow**: generate, validate, audit, deploy, and execute in one API call
* Stage-by-stage progress with timing for every step
* Advisory **validation** and **security audit** reports for every generated workflow
* Automatic **error analysis** in plain English when a run fails
* Workflow sanitizing so AI-generated JSON actually runs (normalized Set nodes, unique webhook paths, stable response mode)

### AI Tools (powered by Gemini)
* **Workflow Explainer**: paste workflow JSON, get a step-by-step explanation
* **Workflow Validator**: check JSON validity, required fields, and connections
* **Security Auditor**: find risks and get recommendations
* **Error Translator**: paste an n8n error, get plain English and fixes
* **Compatibility Checker**: can two nodes connect, and how?

### Workflow Management
* Paginated list with search and active/inactive filters
* Detail view with definition, live n8n JSON, stats, and recent executions
* Re-run, activate, deactivate, and delete (synced to both n8n and the database)
* Full execution history with n8n execution IDs and AI error analysis

### Credential Management
* Per-user credential vault for **WhatsApp, Discord, Slack, Email (SMTP), Gmail, Google Sheets, Google Calendar, Google Drive, and Google Docs**
* **One-click Google OAuth**: a single consent screen links Calendar, Drive, and Docs together
* Credentials are auto-detected from the generated workflow and injected at deploy time
* Connect, update, reconnect, and remove from the Account page

### Production Ready
* JWT authentication with bcrypt password hashing
* Zod validation on all write endpoints
* Global, auth, and AI rate limiting
* Helmet security headers and CORS
* Owner-scoped data (other users get `404`)
* Swagger / OpenAPI docs at `/api/docs`
* Docker Compose (MySQL + n8n + backend), GitHub Actions CI, and deploy scripts

---

# How the AI Pipeline Works

```text
 Plain-English prompt
         │
         ▼
 ┌──────────────┐   ┌──────────────┐   ┌──────────────┐
 │ 1. Generate  │ → │ 2. Credentials│ → │ 3. Validate  │
 │   (Gemini)   │   │  detect/inject│   │  (advisory)  │
 └──────────────┘   └──────────────┘   └──────────────┘
                                                │
         ┌──────────────────────────────────────┘
         ▼
 ┌──────────────┐   ┌──────────────┐   ┌──────────────┐
 │4. Security   │ → │ 5. Deploy to │ → │ 6. Execute   │
 │   Audit      │   │     n8n      │   │ via webhook  │
 └──────────────┘   └──────────────┘   └──────────────┘
                                                │
                              success ──────────┴────────── failure
                          returns output          AI Error Translator
                                                 returns `errorAnalysis`
```

Every stage reports its own status and duration, so you can see exactly where time is spent. The workflow and its executions are saved to MySQL.

---

# Architecture

```text
┌────────────────────┐        ┌─────────────────────────┐        ┌────────────────┐
│  React + Vite      │  HTTP  │  Express + TypeScript   │  REST  │  n8n instance  │
│  (n8n Mini UI)     │ ─────► │  JWT · Zod · Rate limit │ ─────► │  :5678         │
│  :5173             │        │  :3001                  │        └────────────────┘
└────────────────────┘        │                         │        ┌────────────────┐
                              │                         │ ─────► │ Google Gemini  │
                              │                         │        └────────────────┘
                              │                         │        ┌────────────────┐
                              │                         │ ─────► │ MySQL 8        │
                              └─────────────────────────┘        └────────────────┘
```

---

# Prerequisites

* **Node.js 20** or higher
* **MySQL 8** (or use the provided Docker Compose setup)
* **n8n** running locally (`npx n8n`) or via Docker, with an **API key** created in n8n settings
* A **Google Gemini API key** from [Google AI Studio](https://aistudio.google.com/apikey)
* **Docker Desktop** (optional, for the containerized setup)
* A Google Cloud OAuth client (optional, only for Gmail / Sheets / Calendar / Drive / Docs connections)

---

# Installation

### Clone the repository

```bash
git clone https://github.com/MoazzamFarooqui/n8n-smart-assistant.git
cd n8n-smart-assistant
```

### Install backend dependencies

```bash
npm install
```

### Install frontend dependencies

```bash
cd frontend
npm install
cd ..
```

### Configure environment files

```bash
cp .env.example .env
cp frontend/.env.example frontend/.env
```

Then edit `.env` with your own values (see below).

### Run database migrations

```bash
npm run db:migrate
```

This creates all 6 tables: `users`, `workflows`, `chat_sessions`, `chat_messages`, `workflow_executions`, and `user_credentials`. Migrations are idempotent, so running them again is safe.

---

# Environment Variables

### Backend (`.env`)

| Variable | Description | Default |
|----------|-------------|---------|
| `PORT` | Backend port | `3001` |
| `FRONTEND_URL` | Allowed CORS origin | `http://localhost:5173` |
| `DB_HOST` / `DB_PORT` | MySQL host and port | `localhost` / `3306` |
| `DB_USER` / `DB_PASSWORD` | MySQL credentials | n/a |
| `DB_NAME` | Database name | `n8n_smart_assist` |
| `JWT_SECRET` | **Required.** Long random secret for signing tokens | n/a |
| `JWT_EXPIRES_IN` | Token lifetime | `7d` |
| `GEMINI_API_KEY` | Google Gemini API key | n/a |
| `GEMINI_MODEL` | Primary model | `gemini-3.1-flash-lite` |
| `GEMINI_FALLBACK_MODELS` | Comma-separated fallback models | see `.env.example` |
| `N8N_API_URL` | n8n REST API URL | `http://localhost:5678/api/v1` |
| `N8N_PUBLIC_URL` | n8n public URL (used for "Open in n8n" links) | `http://localhost:5678` |
| `N8N_API_KEY` | n8n API key | n/a |
| `GOOGLE_CLIENT_ID` | Google OAuth client ID (optional) | n/a |
| `GOOGLE_CLIENT_SECRET` | Google OAuth client secret (optional) | n/a |

Generate a strong JWT secret with:

```bash
node -e "console.log(require('crypto').randomBytes(32).toString('base64'))"
```

### Frontend (`frontend/.env`)

```env
VITE_API_URL=http://localhost:3001/api
```

> Never commit `.env` files, API keys, or secrets. Only `.env.example` with placeholder values belongs in the repository.

---

# Google OAuth Setup

Only needed if you want to connect **Gmail, Google Sheets, Google Calendar, Google Drive, or Google Docs**.

1. Open the [Google Cloud Console](https://console.cloud.google.com/) and create an **OAuth 2.0 Client ID** (Web application).
2. Enable the Gmail, Sheets, Calendar, Drive, and Docs APIs for your project.
3. Add this **Authorized redirect URI**:

```text
http://localhost:3001/api/credentials/oauth/google/callback
```

4. Put the client ID and secret in `.env` as `GOOGLE_CLIENT_ID` and `GOOGLE_CLIENT_SECRET`, then restart the backend.
5. In the app, go to **Account → Manage credentials** and tap **Connect Google**. One consent screen links Calendar, Drive, and Docs together.

---

# Running the Application

Open three terminals.

**Terminal 1: n8n**

```bash
npx n8n
```

**Terminal 2: backend**

```bash
npm run dev
```

**Terminal 3: frontend**

```bash
cd frontend
npm run dev
```

Then open:

| Service | URL |
|---------|-----|
| Frontend | http://localhost:5173 |
| Backend health | http://localhost:3001/api/health |
| API docs (Swagger) | http://localhost:3001/api/docs |
| n8n | http://localhost:5678 |

Register an account on the landing page and you are ready to go.

---

# Running with Docker

Start Docker Desktop first, then from the project root:

```bash
docker compose up --build -d
```

This starts **MySQL 8**, **n8n**, and the **backend** (migrations run automatically on startup). The frontend has its own Dockerfile in `frontend/`.

```bash
docker ps                      # check containers
docker compose logs -f backend # follow backend logs
docker compose down            # stop everything
```

---

# Usage Guide

### Home
* Search across nodes, integrations, workflows, and lessons
* Jump to **Build with AI**, **My Workflows**, or **AI Tools**
* Explore nodes, integrations, workflow templates, and lessons

### Nodes
* Browse all 21 nodes with search
* Open any node for a beginner-friendly explanation

### Build with AI
* Describe your automation in plain English
* Watch each pipeline stage complete with its timing
* Expand **Security audit**, **Validation**, and **Execution output** details
* Jump to the workflow in n8n, open My Workflows, or build another

### My Workflows
* View every AI-generated workflow with status and run count
* Search, filter by active or inactive, re-run, and manage

### AI Tools
* Explain, validate, audit, debug, and check compatibility of workflows

### Account
* Check backend connection
* Connect and manage app credentials
* Log out

---

# Screenshots

## Home

<p align="center">
  <img src="screenshots/01-home-hero.jpg" width="48%" alt="Home screen with hero, search and quick actions" />
  <img src="screenshots/02-home-explore.jpg" width="48%" alt="Home screen with explore sections and bottom navigation" />
</p>

---

## Nodes Library

<p align="center">
  <img src="screenshots/03-nodes-library-1.jpg" width="48%" alt="Nodes library part 1" />
  <img src="screenshots/04-nodes-library-2.jpg" width="48%" alt="Nodes library part 2" />
</p>

---

## Build with AI: Slack Workflow

<p align="center">
  <img src="screenshots/05-build-slack-pipeline.jpg" width="48%" alt="AI pipeline building a Slack workflow" />
  <img src="screenshots/06-build-slack-details.jpg" width="48%" alt="Security audit, validation and execution output for the Slack workflow" />
</p>

---

## Build with AI: Gmail Workflow

<p align="center">
  <img src="screenshots/08-build-gmail-pipeline.jpg" width="48%" alt="AI pipeline building a Gmail workflow" />
  <img src="screenshots/09-build-gmail-details.jpg" width="48%" alt="Security audit, validation and execution output for the Gmail workflow" />
</p>

### Result: the email arrives in the inbox

<p align="center">
  <img src="screenshots/11-gmail-result.jpg" width="30%" alt="Automation Alert email received in Gmail" />
</p>

---

## Workflows Deployed in n8n

<img src="screenshots/07-n8n-overview.jpg" alt="n8n overview showing the deployed workflows" />

---

## My Workflows

<img src="screenshots/10-my-workflows.png" alt="My Workflows page with status and run count" />

---

## AI Tools

<img src="screenshots/12-ai-tools.jpg" alt="AI Tools hub" />

---

## Account and Credentials

<p align="center">
  <img src="screenshots/13-account.jpg" width="48%" alt="Account page" />
  <img src="screenshots/14-credentials-1.jpg" width="48%" alt="Connected apps part 1" />
</p>

<img src="screenshots/15-credentials-2.jpg" alt="Connected Google apps part 2" />

---

# API Reference

All endpoints (except health and register/login) require a JWT token: `Authorization: Bearer <token>`.
Full interactive documentation is available at **`/api/docs`**.

| Area | Endpoints |
|------|-----------|
| **Auth** | `POST /api/auth/register` · `POST /api/auth/login` · `GET /api/auth/me` |
| **Health** | `GET /api/health` |
| **AI** | `POST /api/ai/chat` · `explain-node` · `explain-workflow` · `generate-workflow` · `validate-workflow` · `translate-error` · `compatibility` · `security-audit` |
| **Pipeline** | `POST /api/workflows/generate-and-deploy` |
| **Workflows** | `GET /api/workflows` · `GET /api/workflows/:id` · `GET /api/workflows/:id/executions` · `POST /api/workflows/:id/execute` · `PATCH /api/workflows/:id/activate` · `PATCH /api/workflows/:id/deactivate` · `DELETE /api/workflows/:id` |
| **n8n proxy** | `GET /api/n8n/status` · workflows CRUD · activate / deactivate · execute · executions |
| **Credentials** | `GET /api/credentials/types` · `GET /api/credentials` · `POST /api/credentials` · `GET /api/credentials/oauth/:app/start` · `GET /api/credentials/oauth/:app/status` · `DELETE /api/credentials/:app` |
| **Chat** | `GET /api/chat` · `POST /api/chat` · `GET /api/chat/:id/messages` · `DELETE /api/chat/:id` |

### Example

```bash
curl -X POST http://localhost:3001/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"email":"test@team.com","password":"123456"}'
```

---

# Testing and Verification

| Command | What it checks |
|---------|----------------|
| `npm run test:smoke` | All endpoints respond |
| `npm run verify:phase2` | All 8 AI features, auth, and validation |
| `npm run verify:phase3` | Full n8n lifecycle (create, update, activate, execute, results, delete) |
| `npm run verify:phase4` | Full AI pipeline against live Gemini and n8n |
| `npm run verify:phase5` | Workflow management (list, detail, re-run, toggle, delete, ownership) |
| `npm run load:test` | Concurrent health and auth load probe |

Step-by-step manual guides: [Phase 3](docs/PHASE3-VERIFICATION.md) · [Phase 4](docs/PHASE4-VERIFICATION.md) · [Phase 5](docs/PHASE5-VERIFICATION.md) · [Full-stack guide](VERIFY.md)

> The verify scripts run against a live server, Gemini, and n8n, so start all of them first.

CI runs automatically on every push and pull request (`.github/workflows/ci.yml`): install, backend typecheck, and frontend build.

---

# Project Structure

```text
n8n-smart-assistant/
├── src/                      # Backend (Express + TypeScript)
│   ├── app.ts                # Server entry point
│   ├── config/               # Environment and database config
│   ├── middleware/           # Auth, rate limiting, error handling
│   ├── models/               # User, Workflow, Execution, Chat, Credential
│   ├── routes/               # auth, ai, n8n, workflows, credentials, chat, health
│   ├── services/             # gemini, n8n, pipeline, credentials, oauth
│   └── docs/                 # OpenAPI / Swagger spec
├── frontend/                 # React + Vite + Tailwind
│   └── src/
│       ├── pages/            # Dashboard, Nodes, Generator, MyWorkflows, AITools, Account...
│       ├── components/       # AIAssistant, UI kit, bottom sheet
│       ├── data/             # Nodes, integrations, workflows, lessons content
│       ├── context/          # App state and toasts
│       └── services/api.js   # Backend API client
├── migrations/               # SQL migrations (001, 002, 003)
├── scripts/                  # migrate, smoke test, verify, load test, deploy
├── docs/                     # Phase verification guides
├── screenshots/              # README images
├── docker-compose.yml        # MySQL + n8n + backend
└── Dockerfile
```

---

# Technologies Used

**Backend**
* Node.js 20, TypeScript, Express
* MySQL 8 with mysql2
* JWT (jsonwebtoken) and bcryptjs
* Zod, Helmet, CORS, express-rate-limit, Morgan
* Swagger UI (OpenAPI)
* Axios

**AI and Automation**
* Google Gemini (`@google/generative-ai`) with model fallback and retries
* n8n REST API and Webhook execution
* Google OAuth 2.0

**Frontend**
* React 18, Vite 5
* Tailwind CSS
* Lucide React icons

**DevOps**
* Docker and Docker Compose
* GitHub Actions CI

---

# Troubleshooting

| Issue | Fix |
|-------|-----|
| DB connection failed | Check MySQL is running and `.env` credentials are correct |
| Register returns 500 | Migrations not run, so run `npm run db:migrate` |
| `Unknown column 'n8n_workflow_id'` | New migrations not applied, so run `npm run db:migrate` |
| Port 3001 in use | Stop the other process or change `PORT` |
| n8n endpoints return 502/503 | Start n8n, check `N8N_API_KEY`, restart the backend |
| Execute returns 409 | The workflow is not active, so activate it first |
| Pipeline 429 at "generate" | Gemini free-tier rate limit. Wait and retry; fallback models are automatic |
| Pipeline `status: "failed"` with a credential error | Not a bug. Connect the app under **Account → Credentials** or read `errorAnalysis` |
| Re-execute returns 404 | The workflow was deleted from n8n manually, so generate it again |
| Google connect does nothing | Set `GOOGLE_CLIENT_ID` / `GOOGLE_CLIENT_SECRET` and add the redirect URI |

---

# Contributing

1. Fork the repository.
2. Create a feature branch.
3. Make your changes.
4. Test the application (`npm run build` and the verify scripts).
5. Submit a Pull Request.

---

# License

This project is licensed under the MIT License.

---

# Support

If you encounter any issues or have suggestions, feel free to open an issue in this repository.

---

