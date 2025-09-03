# Multilingual Campus Assistant (SIH25104)

A multilingual chatbot system for college FAQs with React frontend and FastAPI backend.

## Features

- **Multilingual Support**: English, Hindi, Gujarati, Marathi, Marwari, Punjabi
- **RAG-based Responses**: Answers from curated FAQ knowledge base only
- **Multi-turn Context**: Maintains conversation context
- **Source Citations**: Shows source for every answer
- **Admin Panel**: CSV upload, reindexing, logs management
- **Low Bandwidth**: Optimized for 3G networks

## Tech Stack

- **Frontend**: React + TypeScript + Vite
- **Backend**: FastAPI + Python 3.11
- **Database**: PostgreSQL (fallback to SQLite)
- **ML**: NumPy (cosine similarity), Pandas (data processing)
- **Language Detection**: FastText

## Quick Start

### Backend
```bash
cd backend
pip install -r requirements.txt
uvicorn app:app --reload --port 8000
```

### Frontend
```bash
cd frontend
npm install
npm run dev
```

### Docker
```bash
# Backend
cd backend && docker build -t campus-assistant-backend .

# Frontend
cd frontend && docker build -t campus-assistant-frontend .
```

## API Endpoints

- `GET /health` - Health check
- `POST /chat` - Chat with assistant
- `POST /admin/reindex` - Reload FAQ data
- `POST /admin/upload_csv` - Upload new FAQ CSV
- `GET /admin/logs` - View conversation logs
- `GET /admin/summary` - Analytics summary

## Environment Variables

Copy `.env.example` to `.env` and configure:
- `DATABASE_URL` - PostgreSQL connection (optional)
- `ADMIN_TOKEN` - Admin panel access token

## Data Format

FAQ CSV structure:
```csv
id,intent,question,answer_en,answer_hi,answer_gu,answer_mr,answer_mw,answer_pa,source,tags
```

## Success Criteria

- ✅ <10s latency on 3G
- ✅ ≥5 languages supported
- ✅ Citations always shown
- ✅ Fallback handling
- ✅ Live content updates via CSV
