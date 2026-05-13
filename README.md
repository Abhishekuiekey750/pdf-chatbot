# PDF Chatbot (AI + PDFs)

An AI chatbot that can ingest PDF files, store embeddings in a vector database (Supabase), and answer questions with citations using LangChain + LangGraph.  
Repo: [`Abhishekuiekey750/pdf-chatbot`](https://github.com/Abhishekuiekey750/pdf-chatbot)

## Features

- **PDF ingestion**: Upload PDFs → extract text → chunk → embed → store in Supabase.
- **RAG chat**: Ask questions → retrieve relevant chunks → generate answers.
- **Streaming UI**: Real-time streamed responses in the Next.js frontend.
- **Monorepo**: `frontend/` (Next.js) + `backend/` (LangGraph/TypeScript).

## Architecture

```ascii
┌─────────────────────┐   Upload PDFs   ┌───────────────────────────┐
│ Frontend (Next.js)  │ ───────────────> │ Backend (LangGraph)       │
│ - UI + upload       │                 │ - Ingestion graph          │
│ - Chat streaming    │ <───────────────┤ - Retrieval graph          │
└─────────────────────┘   Stream answer └───────────────────────────┘
                 Embeddings stored in Supabase Vector Store
```

## Prerequisites

- Node.js **18+** (recommended **20**)
- Yarn (repo is configured for Yarn)
- Supabase project with `pgvector` enabled (used as the vector store)
- OpenAI API key (or another provider supported by LangChain)

## Setup (local)

Install dependencies at repo root:

```bash
yarn install
```

### Environment variables

Frontend:

```bash
cp frontend/.env.example frontend/.env
```

Backend:

```bash
cp backend/.env.example backend/.env
```

Fill in the values in both `.env` files (see the `.env.example` files for the full list).

## Run locally

Backend (LangGraph dev server):

```bash
cd backend
yarn langgraph:dev
```

Frontend (Next.js):

```bash
cd frontend
yarn dev
```

Open the UI at `http://localhost:3000`.

## Deploy

### Backend

Deploy the LangGraph backend either:

- **LangGraph Cloud**, or
- **Self-host** (container / VM / platform of your choice)

After deploying, note your backend URL (this is what the frontend will call).

### Frontend (Vercel recommended)

Deploy `frontend/` to Vercel (or any Next.js host) and set:

- `NEXT_PUBLIC_LANGGRAPH_API_URL` = your deployed backend URL

## License

See `LICENSE`.

