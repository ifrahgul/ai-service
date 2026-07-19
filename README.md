# 🧠 AI / RAG Core Intelligence Layer

<div align="center">

[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115+-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![Google Gemini](https://img.shields.io/badge/Google-Gemini-4285F4?style=for-the-badge&logo=google&logoColor=white)](https://ai.google.dev/)
[![Qdrant](https://img.shields.io/badge/Qdrant-Vector%20Database-DC244C?style=for-the-badge)](https://qdrant.tech/)
[![Sentence Transformers](https://img.shields.io/badge/Sentence--Transformers-FF6F61?style=for-the-badge)](https://www.sbert.net/)
[![Railway](https://img.shields.io/badge/Deployed-Railway-0B0D0E?style=for-the-badge&logo=railway&logoColor=white)](https://railway.app/)
[![Swagger UI](https://img.shields.io/badge/API-Swagger_UI-85EA2D?style=for-the-badge&logo=swagger&logoColor=black)](https://fastapi.tiangolo.com/features/#automatic-docs)
[![OpenAPI](https://img.shields.io/badge/OpenAPI-3.1-6BA539?style=for-the-badge&logo=openapiinitiative&logoColor=white)](https://www.openapis.org/)

<h3>AI-powered Socratic Tutoring Backend using FastAPI, Google Gemini & Retrieval-Augmented Generation (RAG)</h3>

</div>

---

## 📖 Overview

**AI / RAG Core Intelligence Layer** is a production-ready backend that transforms homework photos into interactive learning experiences.

It follows the complete AI pipeline:

**📸 Photo → 🔍 OCR → 🧠 Embeddings → 📚 Retrieval → 🤖 Socratic Tutor → 📈 Adaptive Scoring**

Instead of giving direct answers, the system guides students through step-by-step reasoning using the Socratic learning approach.

---

## 🚀 Live Demo

| Service | Link |
|----------|------|
| 🌐 API | https://ai-service-production-ae7a.up.railway.app |
| 📄 Swagger UI | https://ai-service-production-ae7a.up.railway.app/docs |
| 📘 OpenAPI | https://ai-service-production-ae7a.up.railway.app/openapi.json |

---

## ✨ Features

- 📸 OCR using Google Gemini Vision
- 🤖 AI-powered Socratic Tutor
- 🔍 Retrieval-Augmented Generation (RAG)
- 📚 Qdrant Vector Database Integration
- 🧠 Semantic Search with Sentence Transformers
- 📈 Adaptive Learning & Scoring
- ⚡ FastAPI REST API
- ☁️ Railway Cloud Deployment
- 📄 Interactive Swagger Documentation
- 🔐 Environment-based Configuration
- 🚀 Production-ready Backend

---

## 🏗 Architecture

```text
Homework Image
      │
      ▼
Google Gemini Vision
      │
      ▼
Question Extraction
      │
      ▼
Sentence Transformers
      │
      ▼
Qdrant Vector Search
      │
      ▼
Relevant Textbook Chunks
      │
      ▼
Gemini Socratic Tutor
      │
      ▼
Adaptive Scoring
      │
      ▼
Student Guidance
```

---

## ⚙️ Tech Stack

| Category | Technologies |
|-----------|--------------|
| Backend | FastAPI, Python |
| AI | Google Gemini API |
| Embeddings | Sentence Transformers |
| Vector Database | Qdrant |
| Deployment | Railway |
| Documentation | Swagger UI, OpenAPI |

---

## 📂 Project Structure

```text
ai-service/
│
├── adaptive_scoring/
│   └── scorer.py
│
├── embeddings/
│   └── embedder.py
│
├── ocr/
│   └── reader.py
│
├── retrieval/
│   └── searcher.py
│
├── socratic_engine/
│   └── tutor.py
│
├── config.py
├── main.py
├── requirements.txt
├── .env.example
└── README.md
```

---

## ⚙️ Installation

Clone the repository

```bash
git clone https://github.com/ifrahgul/ai-service.git
cd ai-service
```

Create Virtual Environment

```bash
python -m venv venv
```

Windows

```bash
venv\Scripts\activate
```

Linux/macOS

```bash
source venv/bin/activate
```

Install dependencies

```bash
pip install -r requirements.txt
```

---

## 🔑 Environment Variables

Create a `.env` file.

```env
GEMINI_API_KEY=YOUR_GEMINI_API_KEY

VECTOR_DB=qdrant

QDRANT_URL=https://YOUR_CLUSTER.cloud.qdrant.io

QDRANT_API_KEY=YOUR_QDRANT_API_KEY

QDRANT_COLLECTION=textbooks

OCR_MODEL=gemini-2.5-flash

EMBEDDING_MODEL=all-MiniLM-L6-v2

SOCRATIC_MODEL=gemini-2.5-flash

SERVICE_PORT=8000
```

---

## ▶️ Run Locally

```bash
uvicorn main:app --reload
```

Open:

```
http://localhost:8000/docs
```

---

## 📚 API Endpoints

| Method | Endpoint | Description |
|---------|----------|-------------|
| GET | `/health` | Health Check |
| POST | `/ocr` | Extract Question from Image |
| POST | `/retrieve` | Retrieve Relevant Context |
| POST | `/socratic-reply` | Generate Socratic Response |
| POST | `/score-update` | Update Student Score |

---

## 🧪 Quick Test

Health Check

```bash
curl https://ai-service-production-ae7a.up.railway.app/health
```

OCR

```bash
curl -X POST https://ai-service-production-ae7a.up.railway.app/ocr
```

Retrieve

```bash
curl -X POST https://ai-service-production-ae7a.up.railway.app/retrieve
```

Socratic Reply

```bash
curl -X POST https://ai-service-production-ae7a.up.railway.app/socratic-reply
```

Score Update

```bash
curl -X POST https://ai-service-production-ae7a.up.railway.app/score-update
```

---

## 📖 Documentation

| Resource | Link |
|----------|------|
| FastAPI | https://fastapi.tiangolo.com/ |
| Google Gemini | https://ai.google.dev/ |
| Gemini API Docs | https://ai.google.dev/docs |
| Google AI Studio | https://aistudio.google.com/ |
| Sentence Transformers | https://www.sbert.net/ |
| Qdrant | https://qdrant.tech/documentation/ |
| Railway | https://docs.railway.app/ |
| Swagger UI | https://ai-service-production-ae7a.up.railway.app/docs |
| OpenAPI Spec | https://ai-service-production-ae7a.up.railway.app/openapi.json |

---

## 🚀 Future Improvements

- 🔐 JWT Authentication
- 👤 User Accounts
- 💬 Conversation Memory
- 🌍 Multi-language Support
- 📊 Analytics Dashboard
- 🐳 Docker Support
- ⚙️ CI/CD Pipeline
- ☸️ Kubernetes Deployment

---

## 👩‍💻 Author

**Ifrah Gul**

- GitHub: https://github.com/ifrahgul

---

## ⭐ Support

If you found this project useful, consider giving it a ⭐ on GitHub.

It helps others discover the project and supports future development.

---

<div align="center">

**Built with  using FastAPI, Google Gemini, Qdrant, Sentence Transformers & Railway**

</div>
