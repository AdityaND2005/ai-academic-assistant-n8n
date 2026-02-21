# 🎓 AI Academic Email Agent

A fully containerized, privacy-preserving AI-powered workflow system
that automatically analyzes student-related emails and converts them
into structured actions (Google Calendar events or Notion tasks).

------------------------------------------------------------------------

## 🚀 Problem Statement

Students receive mixed emails including:

-   Course deadlines\
-   Placement drives\
-   Events\
-   Administrative circulars\
-   Club activities

Manually tracking actionable items is inefficient and error-prone.

This project builds an AI-driven micro-utility that:

1.  Classifies emails\
2.  Extracts deadlines\
3.  Assigns priority\
4.  Routes actions automatically

------------------------------------------------------------------------

## 🧠 System Architecture

Gmail Trigger\
↓\
Email Cleaning\
↓\
Prompt Generator\
↓\
Local LLM (Ollama)\
↓\
Structured JSON Parsing\
↓\
Routing Logic\
↓\
Google Calendar / Notion

### Design Principle

AI performs semantic extraction.\
Deterministic logic performs execution.

This separation ensures reliability and correctness.

------------------------------------------------------------------------

## 🐳 Deployment (Fully Free AI Layer)

### 1️⃣ Clone Repository

``` bash
git clone https://github.com/yourusername/ai-academic-email-agent.git
cd ai-academic-email-agent
```

### 2️⃣ Start Services

``` bash
docker compose up
```

This launches: - n8n → http://localhost:5678 - Ollama →
http://localhost:11434

### 3️⃣ Pull AI Model

``` bash
docker exec -it <ollama-container-name> bash
ollama pull phi3
```

### 4️⃣ Import Workflow

Open n8n → Import JSON file from:

    workflows/academic-email-workflow.json

------------------------------------------------------------------------

## 🧩 AI Output Schema

The model returns strictly structured JSON:

``` json
{
  "domain": "COURSE | PLACEMENT | EVENT | ADMIN | CLUB | OTHER",
  "task_title": "string",
  "deadline": "YYYY-MM-DD or null",
  "description": "string",
  "priority": "HIGH | MEDIUM | LOW",
  "location": "string or null",
  "confidence": 0.0
}
```

------------------------------------------------------------------------

## 🛡 Privacy & Ethical Design

-   AI runs locally (no external API calls)
-   No email data leaves the machine
-   No paid AI services required
-   Deterministic routing prevents AI from directly executing actions

Ensures: - Data privacy\
- Ethical AI usage\
- Transparency\
- Reproducibility

------------------------------------------------------------------------

## 🏆 Project Evaluation Alignment

  Criteria             Implementation
  -------------------- ---------------------------------------------
  Originality          Local LLM + workflow automation integration
  Correctness          Schema validation + deterministic routing
  Ethical Compliance   Fully local inference + no data leakage
  Reproducibility      Dockerized architecture

------------------------------------------------------------------------

## 🔧 Technologies Used

-   n8n\
-   Ollama\
-   phi3 / llama3\
-   Docker\
-   Google Calendar API\
-   Notion API

------------------------------------------------------------------------

## 📊 Future Improvements

-   Duplicate detection\
-   Deadline proximity auto-escalation\
-   Confidence-based human approval\
-   Multi-user support

------------------------------------------------------------------------

## 👤 Author

Aditya Narayan Dalapati\
B.Tech CSE
