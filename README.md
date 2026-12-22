<div align="center">

<img src="docs/assets/prepmind-ai-logo.png" alt="PrepMind AI logo" width="160">

# PrepMind AI

**An AI study platform for IIT-JEE aspirants: a textbook-grounded tutor, adaptive mock tests and daily targeted practice.**

![Python](https://img.shields.io/badge/Python-3.14-4F46E5?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-REST%20%2B%20SSE-4F46E5?style=for-the-badge&logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-19-4F46E5?style=for-the-badge&logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-strict-4F46E5?style=for-the-badge&logo=typescript&logoColor=white)
<br>
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-18%20%2B%20pgvector-6D28D9?style=for-the-badge&logo=postgresql&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-agent%20workflows-6D28D9?style=for-the-badge&logo=langchain&logoColor=white)
![Groq](https://img.shields.io/badge/Groq-GPT--OSS-6D28D9?style=for-the-badge)
![Gemini](https://img.shields.io/badge/Gemini-embeddings-6D28D9?style=for-the-badge&logo=googlegemini&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-compose-6D28D9?style=for-the-badge&logo=docker&logoColor=white)

[Features](#key-features) · [Screenshots](#ui-showcase) · [Architecture](#system-architecture) · [AI workflow](#ai-workflow) · [Database](#database-design) · [Setup](#setup)

</div>

---

## Overview

JEE aspirants spend hours on doubts and practice. Generic AI chatbots answer confidently but can't show where an explanation comes from. Ready-made question sets also ignore what a particular student keeps getting wrong.

PrepMind AI addresses both problems:

- **Answers you can check.** The AI tutor searches the NCERT Class 11–12 Physics, Chemistry and Mathematics books, formula sheets and JEE Main previous-year papers. When an answer draws on them, it cites the chapter and page, so the student can open the book and check.
- **Practice that adapts.** Every answered question updates a per-chapter accuracy record. The Daily 20 set targets weak chapters first. Mock tests move between three difficulty levels based on results.
- **Questions from the syllabus.** Mock-test questions are written from NCERT chapter passages by one language model, then solved independently by a second model. A question is kept only if both reach the same answer.

## Key Features

| | Feature | What it does |
|---|---|---|
| 🧠 | **AI Tutor** | Streams step-by-step answers with LaTeX maths and chemical equations, cites textbook pages, understands follow-up questions, and steers off-topic questions back to JEE. |
| 🎯 | **Daily 20** | 20 new questions a day, up to 14 from the student's weak chapters and the rest as mixed revision, with a LeetCode-style streak and calendar. |
| 📝 | **Exam Simulator** | Full JEE Main pattern (75 questions, 180 minutes, +4 / −1) with an NTA-style question palette, autosave, server-side timer, adaptive difficulty and a full solution review. |
| 📈 | **Progress report** | Accuracy per subject and chapter, weak and strong topics, a next-step recommendation and recent activity. |
| 🔐 | **Accounts** | Email sign-up with verification, password reset, Google sign-in, and rate-limited login. |

## UI Showcase

### Application overview

The tutor answering a physics doubt: tables and equations rendered with KaTeX, numbered citations, and the textbook pages they came from.

![PrepMind AI overview](docs/screenshots/01-overview/01-prepmind-ai-overview.png)

### Authentication

Email and password login with Google sign-in, password visibility toggle and a forgot-password flow.

![Login page](docs/screenshots/02-authentication/01-login-page.png)

### AI Tutor

Each fact taken from the textbook carries a numbered citation. The sources panel shows the chapter, page and the exact passage, so a student can check the answer against the book.

![Answer with textbook citations](docs/screenshots/03-ai-chat/01-streamed-answer-with-citations.png)

#### Checking a citation against the textbook

The two sources in the answer above, opened in the original NCERT Chemistry PDF (Chapter 6, *Equilibrium*). Source [1] is PDF page 18, where Le Chatelier's principle is introduced. Source [2] is PDF page 40, the chapter summary. The quoted passages in the sources panel come from these pages.

<p>
  <img src="docs/screenshots/03-ai-chat/01-citations-verification.png" alt="NCERT Chemistry Chapter 6, PDF page 18: Le Chatelier's principle" width="54%">
  <img src="docs/screenshots/03-ai-chat/02-citations-verification.png" alt="NCERT Chemistry Chapter 6, PDF page 40: chapter summary" width="44%">
</p>

<sub>Textbook pages © NCERT, shown only to illustrate how a citation can be checked.</sub>

The tutor stays within the JEE syllabus and redirects unrelated questions.

![AI tutor keeping the conversation on JEE topics](docs/screenshots/03-ai-chat/01-ai-chat-interface.png)

### Exam Simulator

A JEE Main paper with single-correct (Section A) and numerical (Section B) questions, a per-subject question palette, autosave status and a countdown timer.

<p>
  <img src="docs/screenshots/04-exam-simulator/03-Exam-Simulator-interface.png" alt="Single-correct question with the question palette" width="49%">
  <img src="docs/screenshots/04-exam-simulator/02-Exam-Simulator-interface.png" alt="Numerical question with the question palette" width="49%">
</p>

After submission: score, accuracy, results by difficulty, the level for the next paper, subject scores, and the chapters that now get priority in Daily 20.

![Exam result summary](docs/screenshots/04-exam-simulator/01-Exam-Simulator-interface.png)

Every question comes with a worked solution and the NCERT chapter and page it was written from.

![Solution review with source reference](docs/screenshots/04-exam-simulator/04-Exam-Solution-with-citation-interface.png)

### Daily 20

Today's set, with chapter and difficulty labels, the streak calendar and per-subject progress.

![Daily 20 practice](docs/screenshots/05-daily-practice/01-daily-20-practice.png)

### Progress report

Built from every Daily 20 set and mock test: overall accuracy, subject performance, topics to work on, strongest topics and recent activity.

![Progress report](docs/screenshots/06-performance-analytics/01-performances-analytics-interface.png)

## AI Capabilities

- **Retrieval-augmented answers (RAG).** The student's question is embedded with Gemini (`gemini-embedding-001`, 768 dimensions) and matched against about 6,000 textbook passages in PostgreSQL with pgvector (cosine similarity). The most relevant passages, at most 5, go to the language model as numbered excerpts.
- **Grounded or general, never invented.** If no passage is relevant enough, the tutor says so and answers from general JEE knowledge without citations. Citations to excerpts that were never provided are removed before the answer is saved.
- **Follow-up understanding.** In an ongoing chat, a question like "why is it 2/5?" is first rewritten into a standalone search query using the recent conversation.
- **Streaming.** Answers arrive token by token over Server-Sent Events, with status updates ("Found 3 relevant textbook passages…").
- **Maths and chemistry rendering.** LaTeX and `\ce{}` chemical equations render with KaTeX and mhchem. A repair step fixes LaTeX that models commonly get wrong, on both the backend and the frontend.
- **Answer-key cross-checking.** Every generated question passes these checks before entering the question bank:
  - **Structure**: four distinct options, a numeric answer for numerical questions, self-contained wording.
  - **Independent solution**: GPT-OSS 20B must solve it without the answer key and reach the same answer as the GPT-OSS 120B writer.
- **Symbolic checking.** A sandboxed SymPy service compares expressions for equivalence. It verifies the built-in seed question bank.
- **Graceful degradation.** If the language model or embedding service is unavailable or out of quota, the tutor falls back to showing the closest textbook passage or a clear message, instead of failing.

## Adaptive Learning

**Mock-test difficulty.** Each student's level is replayed from their submitted mock tests.

| Level | Easy | Medium | Hard | Move up at | Move down below |
|---|---|---|---|---|---|
| Foundation | 50% | 30% | 20% | 50% accuracy | — |
| JEE Main | 30% | 50% | 20% | 70% accuracy | 35% |
| Advanced | 20% | 40% | 40% | — | 55% |

- Moving up also requires attempting at least half the paper.
- The gap between the two thresholds stops a student switching levels on every paper.

**Weak-topic tracking.** Every answered question updates the student's accuracy for that NCERT chapter.

| Severity | Rule |
|---|---|
| High | at least 2 attempts and below 50% |
| Medium | at least 2 attempts and below 70% |
| Low | below 75% |

**Daily 20 composition.**
- Up to 14 questions come from weak chapters: highest severity first, at most 4 per chapter, easier questions first to rebuild the basics.
- The rest is revision spread evenly across Physics, Chemistry and Mathematics, harder questions first.
- Questions a student has already seen are skipped.
- After each test, the question bank is topped up in the background for the student's weakest chapters, so tomorrow's set can target them.

## Tech Stack

| Layer | Technologies |
|---|---|
| Frontend | React 19, TypeScript (strict), Vite, Tailwind CSS 4, shadcn/ui, TanStack Query, React Router, react-markdown + KaTeX + mhchem |
| Backend | Python, FastAPI (REST + Server-Sent Events), SQLAlchemy 2, Pydantic, PyJWT, bcrypt, google-auth |
| AI | LangGraph, LangChain (Groq and Google Gemini clients), Groq GPT-OSS 120B / 20B, Gemini embeddings, SymPy, pypdf |
| Data | PostgreSQL 18 with pgvector (HNSW index, cosine distance) |
| Infrastructure | Docker Compose (PostgreSQL, FastAPI, nginx serving the built frontend), SMTP email |
| Quality | pytest (17 backend tests), TypeScript type checking, oxlint |

## System Architecture

```mermaid
flowchart TB
  student(["Student"])

  subgraph FE["Frontend · React 19 + TypeScript"]
    direction LR
    chatUI["AI Tutor<br/>Home.tsx"]
    dailyUI["Daily 20<br/>Daily20.tsx"]
    examUI["Exam Simulator<br/>ExamRunner.tsx"]
    progUI["Progress<br/>Progress.tsx"]
    apiClient["API client + SSE reader<br/>lib/api.ts"]
  end

  subgraph API["FastAPI · REST + Server-Sent Events"]
    direction LR
    authR["Auth routes<br/>JWT · bcrypt · rate limits"]
    chatR["Chat routes<br/>SSE streaming"]
    dailyR["Daily 20 routes"]
    examR["Exam routes<br/>marking · row locks"]
    progR["Progress routes"]
  end

  subgraph ENGINE["AI and learning engine"]
    direction LR
    rag["RAG tutor graph<br/>LangGraph"]
    examG["Exam paper graph<br/>LangGraph"]
    qgen["Question generator<br/>+ independent checker"]
    daily["Daily 20 selector"]
    adapt["Difficulty levels<br/>+ weak-topic tracker"]
  end

  subgraph DATA["PostgreSQL 18 + pgvector"]
    direction LR
    vec[("document_chunks<br/>vector 768 · HNSW")]
    qb[("questions<br/>shared bank")]
    rec[("users · chats · attempts<br/>topic progress")]
  end

  subgraph EXT["External services"]
    direction LR
    groq["Groq<br/>GPT-OSS 120B / 20B"]
    gem["Google Gemini<br/>embeddings"]
    oauth["Google Sign-In"]
    smtp["SMTP email"]
  end

  subgraph OFF["Offline pipeline · CLI"]
    direction LR
    pdfs[/"NCERT books · formula sheets<br/>JEE Main past papers"/]
    ingest["PDF ingestion<br/>extract · chunk · embed"]
  end

  student --> FE
  chatUI & dailyUI & examUI & progUI --> apiClient
  apiClient -->|"HTTPS · Bearer JWT"| API

  chatR --> rag
  examR --> examG
  examG --> qgen
  dailyR --> daily
  examR & dailyR --> adapt
  progR --> rec
  authR --> rec
  authR --> oauth
  authR --> smtp

  rag -->|"embed question"| gem
  rag -->|"top-k cosine search"| vec
  rag -->|"stream answer"| groq
  qgen -->|"write, then solve independently"| groq
  qgen --> qb
  examG --> qb
  daily --> qb
  adapt --> rec

  pdfs --> ingest
  ingest -->|"embed passages"| gem
  ingest --> vec
  pdfs -.->|"chapter passages"| qgen

  classDef default fill:#1e1b4b,stroke:#818cf8,color:#e0e7ff
  classDef store fill:#312e81,stroke:#a78bfa,color:#ede9fe
  classDef ext fill:#2e1065,stroke:#c084fc,color:#f3e8ff
  class vec,qb,rec store
  class groq,gem,oauth,smtp ext
```

**Design decisions**

- **Answer keys never leave the server before submission.** Each mock test stores an immutable snapshot of its questions, so later edits to the bank never change a past paper.
- **Paper preparation runs in the background** and reports progress. The 180-minute timer starts only when the paper is ready, and preparation resumes after a server restart.
- **Each submission is marked exactly once.** Submitting locks the attempt row, so a manual submit and the timer's auto-submit can't both score the paper.
- **Re-ingestion is safe.** Ingestion only re-embeds PDFs whose content or embedding model changed, and it embeds before touching the database, so an API failure leaves the previous version intact.
- **Retrieval stays consistent across model changes.** Each document records the embedding model it was embedded with, and search only compares vectors from the active model.
- **Login is protected.** Wrong passwords are rate-limited per account and per address. Password-reset links are single-use. Account-lookup endpoints answer the same way whether or not an account exists.

<details>
<summary><b>File-level component map</b> (generated with gitdiagram)</summary>

![PrepMind file-level component map](docs/screenshots/yash-041-prepmind-diagram.png)

</details>

## AI Workflow

### Tutor: LangGraph RAG graph (`backend/services/rag_graph.py`)

```mermaid
flowchart LR
  q(["Question<br/>+ last 6 messages"]) --> c["condense_question<br/>rewrite a follow-up as a<br/>standalone search query"]
  c --> r["retrieve_context<br/>embed · pgvector top 10<br/>subject boost · similarity ≥ 0.55"]
  r --> a{"assess_context<br/>relevant passage found?"}
  a -->|grounded| g["generate_grounded_answer<br/>numbered excerpts,<br/>must cite sources"]
  a -->|general| n["generate_general_answer<br/>states no textbook match,<br/>no citations"]
  g --> v["validate_answer<br/>keep cited sources,<br/>remove invalid citations"]
  n --> v
  v --> o(["Answer + sources<br/>saved and streamed"])

  classDef default fill:#1e1b4b,stroke:#818cf8,color:#e0e7ff
```

### Knowledge-base ingestion (`backend/services/pdf_ingestion.py`)

1. **Extract** text page by page with pypdf.
2. **Clean**: collapse whitespace, and drop passages from PDFs with broken font maps (a heuristic detects garbled words such as `eleFtroYalenFe`).
3. **Chunk** into 1,200-character passages with a 200-character overlap, cut at sentence boundaries where possible.
4. **Name the chapter.** A language model reads each chapter's opening pages and names the chapter, so citations read "Moving Charges and Magnetism" rather than a file name.
5. **Embed** in batches with Gemini. Rate limits are retried with the delay the API suggests, and a daily quota stops the run cleanly so it can resume the next day.
6. **Store** the passages with subject, chapter and page metadata in pgvector.

### Mock-test preparation: LangGraph paper graph (`backend/services/exam_graph.py`)

```mermaid
flowchart LR
  s["select_from_bank<br/>unseen questions per subject,<br/>split by the student's level"] --> m["generate_missing<br/>write what the bank lacks,<br/>at the exact difficulty"]
  m --> p["assemble_paper<br/>snapshot questions,<br/>start the 180-minute timer"]

  classDef default fill:#1e1b4b,stroke:#818cf8,color:#e0e7ff
```

### Question generation (`backend/services/question_bank.py`)

```mermaid
flowchart LR
  passage["Random ~3,000-character<br/>NCERT chapter passage"] --> writer["GPT-OSS 120B<br/>writes MCQ / numerical<br/>questions as JSON"]
  writer --> checks["Structure and LaTeX checks<br/>4 distinct options · numeric answer ·<br/>self-contained wording"]
  checks --> solver["GPT-OSS 20B<br/>solves without the key"]
  solver -->|"answers match"| bank[("Question bank<br/>de-duplicated by content hash")]
  solver -->|"mismatch"| drop["Discarded"]

  classDef default fill:#1e1b4b,stroke:#818cf8,color:#e0e7ff
```

## Database Design

```mermaid
erDiagram
  USERS ||--o{ CONVERSATIONS : owns
  CONVERSATIONS ||--o{ MESSAGES : contains
  USERS ||--o{ EXAM_ATTEMPTS : takes
  EXAM_TEMPLATES ||--o{ EXAM_ATTEMPTS : defines
  EXAM_ATTEMPTS ||--o{ EXAM_ATTEMPT_QUESTIONS : snapshots
  EXAM_ATTEMPTS ||--o{ EXAM_ANSWERS : records
  EXAM_ATTEMPT_QUESTIONS ||--o{ EXAM_ANSWERS : answered_by
  USERS ||--o{ DAILY_PRACTICE_SETS : receives
  DAILY_PRACTICE_SETS ||--o{ DAILY_PRACTICE_QUESTIONS : lists
  QUESTIONS ||--o{ DAILY_PRACTICE_QUESTIONS : used_in
  DAILY_PRACTICE_SETS ||--o| DAILY_PRACTICE_ATTEMPTS : submitted_as
  DAILY_PRACTICE_ATTEMPTS ||--o{ DAILY_PRACTICE_ANSWERS : records
  USERS ||--o{ USER_TOPIC_PROGRESS : tracks
  DOCUMENTS ||--o{ DOCUMENT_CHUNKS : split_into

  USERS {
    string id PK
    string email UK
    string password_hash
    string target_exam
    string auth_provider
    bool is_verified
  }
  CONVERSATIONS {
    string id PK
    string user_id FK
    string title
    string subject
  }
  MESSAGES {
    string id PK
    string conversation_id FK
    string role
    text content
    json sources
    string model
  }
  DOCUMENTS {
    string id PK
    string file_path UK
    string file_hash
    string doc_type
    string embedding_model
  }
  DOCUMENT_CHUNKS {
    string id PK
    string document_id FK
    text content
    string chapter
    int page_number
    vector embedding
  }
  QUESTIONS {
    string id PK
    string subject
    string topic
    string difficulty
    string question_type
    string correct_answer
    string source_ref
    string content_hash UK
  }
  EXAM_TEMPLATES {
    string id PK
    string code UK
    json subject_distribution
    int duration_minutes
  }
  EXAM_ATTEMPTS {
    string id PK
    string user_id FK
    string template_id FK
    string status
    string difficulty_level
    float total_score
  }
  EXAM_ATTEMPT_QUESTIONS {
    string id PK
    string attempt_id FK
    string source_question_id
    text question_text
    string correct_answer
  }
  EXAM_ANSWERS {
    string id PK
    string attempt_id FK
    string attempt_question_id FK
    string selected_option
    bool marked_for_review
  }
  DAILY_PRACTICE_SETS {
    string id PK
    string user_id FK
    date set_date
    bool is_submitted
  }
  DAILY_PRACTICE_QUESTIONS {
    string id PK
    string set_id FK
    string question_id FK
    int order_index
  }
  DAILY_PRACTICE_ATTEMPTS {
    string id PK
    string set_id FK
    float accuracy
  }
  DAILY_PRACTICE_ANSWERS {
    string id PK
    string attempt_id FK
    string question_id FK
    bool is_correct
  }
  USER_TOPIC_PROGRESS {
    string id PK
    string user_id FK
    string topic
    float accuracy
    string weak_severity
  }
```

- **One bank, per-student history.** The question bank is shared by all students; each student's exam and Daily 20 history decides which questions they haven't seen yet.
- **Unique constraints keep the data consistent:**
  - one Daily 20 set per student, per day and per target exam;
  - one progress row per student and chapter;
  - one stored copy of each question (by content hash).
- **Vector index.** Passage embeddings use an HNSW index with cosine distance.

## Project Structure

```text
PrepMind/
├── backend/
│   ├── server.py              FastAPI app: routers, CORS, startup (schema + seed data)
│   ├── lib/                   config, database session, security (JWT, bcrypt), rate limiting
│   ├── models/                SQLAlchemy tables: users, chats, knowledge base, practice, exams, progress
│   ├── schemas/               Pydantic request models
│   ├── routers/               auth · chats · daily_practice · exams · progress
│   ├── services/
│   │   ├── rag_graph.py       LangGraph RAG tutor
│   │   ├── exam_graph.py      LangGraph mock-paper preparation
│   │   ├── question_bank.py   question generation, cross-checking and selection
│   │   ├── pdf_ingestion.py   PDF → chunks → embeddings (CLI)
│   │   ├── embeddings.py      Gemini embeddings
│   │   ├── llm.py             chat model registry (Groq, Gemini)
│   │   ├── difficulty.py      adaptive levels
│   │   ├── daily_graph.py     Daily 20 selection
│   │   ├── progress_tracker.py  weak-topic severity
│   │   ├── streaks.py         Daily 20 streaks
│   │   └── math_verifier.py   sandboxed SymPy equivalence
│   └── tests/                 pytest suite
├── frontend/
│   └── src/
│       ├── pages/             one file per screen
│       ├── components/        chat, exam, Daily 20 and shared UI components
│       └── lib/               API client, types, session, Markdown/LaTeX helpers
├── docs/screenshots/          application screenshots used in this README
├── docker-compose.yml         PostgreSQL + pgvector, backend, frontend (nginx)
└── SETUP.md                   full installation guide
```

## Future Improvements

- **JEE Advanced question formats**: multiple-correct, matrix-match and paragraph questions with partial marking, and a JEE Advanced paper pattern.
- **Hybrid retrieval and reranking**: combine keyword and vector search, then rerank the best passages, to ground more answers in the textbook.
- **Retrieval evaluation**: a benchmark set of JEE questions with expected chapters and pages, to measure retrieval and citation accuracy over time.
- **Practice from past papers**: turn the JEE Main previous-year papers into a tagged question bank.
- **Richer input**: photo-of-a-question upload and voice input in the tutor, and answer feedback (helpful / not helpful).
- **Progress over time**: trend charts and time spent per question in Daily 20.
- **Background job queue**: move paper preparation and question top-ups to a persistent job queue for multi-instance deployment.

## Setup

PrepMind runs with Docker Compose. The textbook PDFs and the database aren't in this repository (the PDFs are copyrighted, and the database holds user data), so follow **[SETUP.md](SETUP.md)** for the complete guide, including how to get the data.

Quick start, once the data is in place:

```bash
# 1. Create the environment files from their examples and fill in the keys (see SETUP.md)
cp .env.example .env
cp backend/.env.example backend/.env
cp frontend/.env.example frontend/.env

# 2. Build and start PostgreSQL, the backend and the frontend
docker compose up -d --build
```

Open **http://localhost:5173**. API documentation: **http://localhost:8000/docs**.

## Author

Built by **[Yash-041](https://github.com/Yash-041)**.
