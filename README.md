# DocuMind

DocuMind is a document Q&A app. Upload a PDF, DOCX, TXT or Markdown file and ask questions about it — the answer is generated only from the content of your documents, with the matching chunks shown as sources.

## Features

- Email/password sign-in with **Supabase Auth**; every chat and document is scoped to its owner.
- Multiple **chat sessions** with saved message history and auto-generated titles.
- **Document upload** (PDF / DOCX / TXT / MD, up to 25 MB) processed in the background with live progress: `queued → extracting → indexing → done`, plus a watchdog that flags stalled jobs.
- **Vector search** over chunks — 384-dimensional embeddings from `BAAI/bge-small-en-v1.5`, stored in Postgres with pgvector and queried through the `match_document_chunks` RPC.
- **Grounded answers** from Groq (`openai/gpt-oss-20b` by default), streamed token-by-token over Server-Sent Events, with the retrieved sources attached.
- Falls back to a plain assistant chat when no document is selected.

## Tech stack

| Layer | Stack |
| --- | --- |
| Backend | FastAPI + Uvicorn, Supabase (Postgres, pgvector, Storage, Auth), FastEmbed, Groq, LangChain text splitters |
| Frontend | Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS v4, Supabase JS, react-markdown, lucide-react |

## Project structure

```
main.py              FastAPI app: auth, chats, messages, documents, RAG, chunking, LLM proxy
chunk.py             RecursiveCharacterTextSplitter wrapper (chunk.py: split_text_into_chunks)
embedding.py         FastEmbed singleton producing 384-d embeddings
requirements.txt     Python dependencies
Dockerfile           Placeholder for container deployment
frontend/            Next.js client (see frontend/README.md)
  app/               layout, page (dashboard) and global styles
  components/        Header, BackendStatus, Chunker, LLMQuery, Toast, Loading, ...
  lib/api.ts         The only place that calls the backend over HTTP
```

## How it works

1. `POST /documents/upload` stores the file in Supabase Storage, creates a `documents` row with `status="processing"` and returns **202** immediately.
2. A background task extracts the text, splits it into 1000-character chunks (150 overlap), embeds them in batches of 32 and writes `document_chunks` + `document_embeddings`, updating `stage` and `processed_chunks` as it goes.
3. The frontend polls `GET /documents` and renders real progress, so the state survives page reloads.
4. `POST /ask` embeds the question, retrieves the top-k similar chunks, builds a prompt restricted to that context and calls Groq. `POST /ask/stream` does the same but streams the answer as SSE.

## API

| Method | Endpoint | Purpose |
| --- | --- | --- |
| GET | `/` | Service info |
| GET | `/health` | Health check (polled by the frontend) |
| POST / GET / DELETE | `/chats`, `/chats/{chat_id}` | Create, list and delete chats |
| POST / GET | `/chats/{chat_id}/messages` | Save and load chat messages |
| POST | `/documents/upload` | Upload and index a document (202 Accepted) |
| GET | `/documents?chat_id=` | List documents with processing progress |
| DELETE | `/documents/{document_id}?chat_id=` | Delete a document and its chunks |
| POST | `/ask`, `/ask/stream` | RAG answer (JSON or SSE stream) |
| POST | `/search` | Similarity search only |
| POST | `/chunk` | Split raw text into chunks |
| POST | `/llm-query` | Raw single-turn LLM call |

Interactive docs are available at `/docs` once the server is running.

## Running locally

### Backend

```bash
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

Create a `.env` file in the project root:

```env
SUPABASE_URL=https://<project>.supabase.co
SUPABASE_SECRET_KEY=<service-role key>
GROQ_API_KEY=<groq api key>
GROQ_MODEL=openai/gpt-oss-20b          # optional
CORS_ORIGINS=https://your-frontend     # optional, comma separated
```

The Supabase project needs the tables `chats`, `chat_messages`, `documents`, `document_chunks` and `document_embeddings`, a storage bucket named `documents`, and the `match_document_chunks` RPC.

```bash
uvicorn main:app --reload --port 8000
```

### Frontend

```bash
cd frontend
npm install
cp .env.example .env.local
npm run dev
```

`.env.local`:

```env
NEXT_PUBLIC_API_URL=http://localhost:8000
NEXT_PUBLIC_SUPABASE_URL=https://<project>.supabase.co
NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY=<supabase anon/publishable key>
```

The app runs at http://localhost:3000 and expects the backend on port 8000 (CORS already allows `http://localhost:3000`).
