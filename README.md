# DocHelper

Chat with your PDFs. Upload a PDF, and DocHelper chunks, embeds, and indexes it, then answers questions about it using retrieval-augmented generation — with the answer citing the exact source pages.

Features:

- Drag-and-drop PDF upload with per-file status (uploading, indexing, ready, failed)
- Document library with status badges and polling while a document is being indexed.
- Per-document chat with streaming answers and expandable sources (page numbers + excerpts)
- Stateless chat — every question is answered independently against the document's chunks.

## Architecture

FastAPI backend ingests PDFs in background tasks (PyMuPDF parse → token-aware chunking → local `sentence-transformers` embeddings → batched insert into MongoDB Atlas). Chat embeds the question, runs an Atlas `$vectorSearch` aggregation scoped to one `document_id`, builds a stateless prompt, and streams the Groq response as SSE events (`token`, then `sources`, then `done`). React (Vite) frontend provides upload, the library, and chat with a plain-CSS, single-accent design.

Backend modules: `config`, `pdf_parser`, `chunker`, `embeddings`, `mongo_client`, `llm_client`, `schemas`, `deps`, `routes_upload`, `routes_documents`, `routes_chat`, `main`, plus `setup_vector_index.py`.

## Prerequisites

- Python 3.12
- Node 20+
- Free accounts: MongoDB Atlas (M0) and Groq

## 1. MongoDB Atlas (M0 free)

1. Create a cluster (M0 free tier).
2. Create a database user and note the password.
3. Network access: allow access from anywhere (`0.0.0.0/0`) for local development.
4. Get the connection string: Cluster > Connect > Connect your application, replace `<db_password>`, and use `databaseName=dochelper_db`.

## 2. Create the Vector Search index

The `chunks` collection must exist first (Atlas cannot host an index on a missing collection). Upload at least one document, or create it with `db.create_collection('chunks')`.

Programmatic (from `backend/`, with `MONGODB_URI` exported):

```bash
python setup_vector_index.py
