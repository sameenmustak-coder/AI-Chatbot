# My AI Chatbot

A full-stack, responsive AI chatbot web application powered by **Google Gemini**, **Pinecone** (RAG knowledge retrieval), and **MongoDB** (persistent chat history).

## Features

- **Clean, Responsive Chat Interface**: Collapsible sidebar on desktop, slide-over drawer on mobile/tablet, welcome screen, auto-resizing message composer, loading indicator, and one-click copy on messages.
- **Gemini AI Backend**: Uses the official `@google/genai` SDK (`ai.interactions.create`, defaulting to `gemini-3.5-flash-lite`) with stateless multi-turn context handling and graceful error/rate-limit handling.
- **Pinecone Knowledge Base (RAG)**:
  - Upload `.txt`, `.md`, `.csv`, or `.json` files—or paste text directly—from the **Upload Document** dialog in the UI.
  - Supports both Pinecone **Document schema indexes** (integrated embeddings) and classic **Vector indexes** (using `gemini-embedding-2`).
  - Automatically retrieves relevant document chunks during chat and displays matched source titles beneath assistant replies.
  - Lists stored document chunks directly inside the upload modal.
- **MongoDB Chat Persistence**:
  - Stores conversations and messages across two indexed collections (`conversations` and `messages`).
  - Automatically loads chat history on startup and persists each turn while keeping separate conversations isolated.
  - Gracefully falls back to session-only mode when MongoDB is not configured.
- **Security-First Design**: All API keys and database URIs (`GEMINI_API_KEY`, `PINECONE_API_KEY`, `MONGODB_URI`) stay strictly on the Express server and are never exposed to frontend bundles.

## Tech Stack

- **Frontend**: React 19, TypeScript, Vite, Tailwind CSS v4, Lucide Icons
- **Backend**: Node.js, Express (`tsx server.ts` in dev, `node server.ts` in production)
- **AI & Embeddings**: `@google/genai` (`gemini-3.5-flash-lite`, `gemini-embedding-2`)
- **Vector Database**: `@pinecone-database/pinecone`
- **Database**: `mongodb` (MongoDB Atlas)

## Project Structure

```text
├── server.ts                        # Express entry point & Vite middleware
├── server/
│   ├── types.ts                     # Shared backend types
│   ├── routes/
│   │   ├── chat.ts                  # POST /api/chat (RAG + Gemini + MongoDB save)
│   │   ├── conversations.ts         # GET/DELETE /api/conversations/*
│   │   └── knowledge.ts             # GET/POST /api/knowledge/*
│   └── services/
│       ├── gemini.ts                # Gemini Interactions API service
│       ├── embeddings.ts            # Gemini embedding service
│       ├── pinecone.ts              # Pinecone indexing & retrieval service
│       └── mongodb.ts               # MongoDB conversations & messages persistence
├── src/
│   ├── App.tsx                      # Main chat layout & state management
│   ├── types/chat.ts                # Frontend chat types
│   └── components/
│       ├── BrandMark.tsx            # Geometric app emblem
│       ├── Sidebar.tsx              # Navigation, New Chat, Chat History list
│       ├── ChatMessageItem.tsx      # User/assistant message bubbles & source citations
│       ├── MessageComposer.tsx      # Bottom message input & Send button
│       └── KnowledgeUploadModal.tsx # File/text upload & Pinecone stored chunks viewer
├── .env.example                     # Environment variable template
├── package.json
└── vite.config.ts
```

## Environment Variables

Copy `.env.example` to `.env` (or configure secrets in your hosting environment). Never commit `.env` files or real credentials.

| Variable | Required | Default | Description |
| --- | --- | --- | --- |
| `GEMINI_API_KEY` | Yes | — | Google Gemini API key for chat and embeddings |
| `GEMINI_MODEL` | No | `gemini-3.5-flash-lite` | Gemini model used for chat replies |
| `GEMINI_EMBEDDING_MODEL` | No | `gemini-embedding-2` | Gemini model used for vector embeddings |
| `PINECONE_API_KEY` | Optional (for RAG) | — | Pinecone API key |
| `PINECONE_INDEX` | Optional (for RAG) | — | Exact Pinecone index name |
| `PINECONE_NAMESPACE` | No | `default` | Target Pinecone namespace |
| `PINECONE_DIMENSION` | No | `768` | Embedding dimension for classic vector indexes |
| `MONGODB_URI` | Optional (for persistence) | — | MongoDB Atlas connection string (`MONGODB_URL` also supported) |
| `MONGODB_DB_NAME` | No | `my_ai_chatbot` | MongoDB database name |
| `PORT` | No | `3000` | Server port |

## Getting Started

1. **Install dependencies:**
   ```bash
   npm install
   ```

2. **Configure environment variables:**
   ```bash
   cp .env.example .env
   ```
   Fill in `GEMINI_API_KEY` (and optionally `PINECONE_*` and `MONGODB_URI`).

3. **Run in development:**
   ```bash
   npm run dev
   ```
   The app and API server run together at `http://localhost:3000`.

4. **Type-check & build for production:**
   ```bash
   npm run lint
   npm run build
   npm start
   ```

## API Endpoints

- `POST /api/chat` — Accepts `{ conversationId?, message, history }`, retrieves matching Pinecone context if configured, generates a Gemini reply, and persists the turn to MongoDB if configured.
- `GET /api/conversations/status` — Checks MongoDB configuration and connection status.
- `GET /api/conversations` — Lists saved conversations.
- `GET /api/conversations/:id` — Loads messages for a specific conversation.
- `DELETE /api/conversations/:id` — Deletes a conversation and its messages.
- `GET /api/knowledge/status` — Returns Pinecone configuration, detected index mode (`document` or `vector`), and fields.
- `GET /api/knowledge/documents` — Lists stored document chunks in Pinecone.
- `POST /api/knowledge` — Indexes a document `{ title, text, source? }` into Pinecone.
- `POST /api/knowledge/search` — Runs semantic search `{ query, topK? }` against Pinecone.
