# 🚀 ProjectPilot AI

> **The AI Project Manager That Never Forgets**

ProjectPilot AI is an AI-powered Scrum Master and Project Management Assistant that helps teams plan, organize, and manage software projects using persistent memory. Unlike traditional AI assistants, ProjectPilot remembers conversations, project decisions, meeting notes, tasks, sprint history, and documentation across sessions using CockroachDB as its always-on memory layer.

Built for the **CockroachDB × AWS Agentic AI Hackathon**, the application demonstrates how AI agents can leverage persistent, distributed memory to manage real-world software projects.

---

# 📌 Problem Statement

Modern AI assistants lose context between conversations and struggle to manage long-running projects. Software teams require an AI assistant that can remember previous discussions, retrieve historical decisions, understand project documentation, and assist throughout the software development lifecycle.

ProjectPilot AI solves this problem by combining AI reasoning with persistent memory powered by CockroachDB and AWS.

---

# ✨ Features

* 🤖 AI-powered Scrum Master
* 🧠 Persistent long-term memory
* 📋 Project & Task Management
* 📅 Sprint Planning
* 📝 Meeting Summarization
* 📄 Document Upload & Analysis
* 🔍 Semantic Search using Vector Embeddings
* 💬 Natural Language Project Queries
* 📊 Team Dashboard
* ⚠️ Risk Detection for Delayed Tasks
* 📈 Sprint Progress Tracking

---

# 🧠 Example Questions

The AI can answer questions like:

* What tasks are overdue?
* Summarize yesterday's progress.
* Who is currently overloaded?
* Create a sprint plan for next week.
* What did we decide about authentication?
* Show discussions related to database optimization.
* Generate today's stand-up summary.
* Why was Feature X postponed?

---

# 🏗️ Architecture

```text
                 User
                   │
                   ▼
          Next.js Frontend
                   │
                   ▼
            FastAPI Backend
                   │
        ┌──────────┴──────────┐
        ▼                     ▼
 Amazon Bedrock         CockroachDB
 (Nova Lite)       Persistent Memory
        │               + Vector Index
        │
        ▼
    Amazon S3
(Project Documents)
```

---

# 🛠️ Tech Stack

## Frontend

* Next.js
* React
* TypeScript
* Tailwind CSS
* shadcn/ui

## Backend

* FastAPI
* Python
* SQLAlchemy
* Pydantic
* boto3
* LangChain

## Database

* CockroachDB Cloud

## AI

* Amazon Bedrock
* Amazon Nova Lite

## Cloud Services

* Amazon S3
* AWS App Runner
* AWS Amplify

---

# 🗄️ CockroachDB Features Used

## ✅ Managed MCP Server

Used to allow the AI agent to securely access project data and persistent memory directly from CockroachDB.

The agent can:

* Retrieve project information
* Query tasks
* Access meeting history
* Read project memory
* Search previous conversations

---

## ✅ Distributed Vector Indexing

Used for semantic search across:

* Meeting Notes
* Project Documentation
* Chat History
* Design Decisions
* Sprint Retrospectives

This enables the AI to retrieve relevant historical context before generating responses.

---

# ☁️ AWS Services Used

## Amazon Bedrock

Provides the Large Language Model powering the AI agent.

Responsibilities:

* Planning
* Task Assignment
* Meeting Summaries
* Sprint Generation
* Intelligent Responses

---

## Amazon S3

Stores:

* Project Documents
* Meeting Files
* Uploaded PDFs
* Images

---

## AWS App Runner

Hosts the FastAPI backend.

---

## AWS Amplify

Hosts the Next.js frontend.

---

# 📂 Project Structure

```text
projectpilot-ai/

├── frontend/
│   ├── app/
│   ├── components/
│   ├── lib/
│   └── public/
│
├── backend/
│   ├── app/
│   ├── routers/
│   ├── services/
│   ├── database/
│   ├── models/
│   └── main.py
│
├── docs/
│   ├── architecture.png
│   └── screenshots/
│
├── docker/
│
├── README.md
├── LICENSE
└── .gitignore
```

---

# ⚙️ Installation

## Clone Repository

```bash
git clone https://github.com/yourusername/projectpilot-ai.git

cd projectpilot-ai
```

---

## Backend

```bash
cd backend

python -m venv .venv

source .venv/bin/activate

pip install -r requirements.txt
```

Run:

```bash
uvicorn app.main:app --reload
```

---

## Frontend

```bash
cd frontend

npm install

npm run dev
```

---

# 🔐 Environment Variables

Create a `.env` file.

```env
DATABASE_URL=

AWS_ACCESS_KEY_ID=

AWS_SECRET_ACCESS_KEY=

AWS_REGION=

BEDROCK_MODEL_ID=

S3_BUCKET=
```

---

# 📊 Database Schema

Tables include:

* Users
* Projects
* Tasks
* Meetings
* Chat History
* Documents
* Memories
* Embeddings

---

# 🔄 Workflow

1. User creates a project.
2. AI stores project context in CockroachDB.
3. Users upload project documents to Amazon S3.
4. Embeddings are generated and stored in CockroachDB.
5. During conversations, the AI retrieves relevant memories.
6. Amazon Bedrock generates intelligent responses using historical context.
7. Every interaction updates the persistent memory.

---

# 🚀 Future Enhancements

* GitHub Integration
* Jira Integration
* Slack Notifications
* Microsoft Teams Integration
* Multi-Agent Collaboration
* Voice Assistant
* Calendar Integration
* Automatic Sprint Reports
* Predictive Risk Analysis

---

# 📸 Demo

Screenshots and demo video will be added after deployment.

---

# 📄 License

This project is licensed under the MIT License.
