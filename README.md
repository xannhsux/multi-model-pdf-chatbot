# Multi-Model PDF Chatbot

![Build status placeholder](https://img.shields.io/badge/build-not_configured-lightgrey)
![License placeholder](https://img.shields.io/badge/license-not_specified-lightgrey)
![Version placeholder](https://img.shields.io/badge/version-unreleased-blue)

Ask questions about PDFs using FAISS retrieval, conversation history, and a configurable OpenAI, Gemini, or local Ollama language model.

## Overview

Multi-Model PDF Chatbot helps users find and discuss information across uploaded documents. It extracts PDF text, stores searchable chunks, retrieves relevant passages, and supplies those passages to a language model to generate answers.

Suggested GitHub repository name: `multi-model-pdf-chatbot`.

## Features

- Upload and analyze multiple PDFs through a browser interface.
- Retrieve the four most relevant document chunks with FAISS.
- Choose OpenAI, Gemini, or Ollama for answer generation.
- Configure embeddings independently of the language model.
- Use local Sentence Transformers embeddings without an embedding API key.
- Persist document chunks in SQLite and the FAISS index on disk.
- Include conversation history in answer-generation prompts.
- Return source filenames and passage snippets through the API.

## How It Works

1. **Extract:** Read text from each PDF page using PyPDF2.
2. **Chunk:** Split text with a target size of 500 characters and 50-character overlap, retaining filename, page, and chunk metadata.
3. **Persist:** Store chunks in SQLite. Uploading a filename again replaces that file's stored chunks.
4. **Index:** Embed all stored chunks and rebuild the FAISS index with L2-normalized vectors for cosine-equivalent ranking.
5. **Retrieve:** Search for the four closest chunks to the current question.
6. **Generate:** Send retrieved context, conversation history, and the question to the configured language model.

Ingestion runs within the upload request. This project does not use the distributed worker pipeline from the separate `rag-chatbot-faiss` project.

## Tech Stack

| Component | Technology |
| --- | --- |
| Backend | Python, FastAPI, Uvicorn |
| Frontend | HTML, CSS, JavaScript |
| PDF extraction | PyPDF2 |
| Retrieval and model integrations | LangChain |
| Vector search | FAISS |
| Local embeddings | Sentence Transformers, `all-MiniLM-L6-v2` by default |
| Persistent text storage | SQLite |
| Generation providers | OpenAI, Google Gemini, Ollama |
| Container environment | Docker Compose, Nginx |

## Prerequisites

For the container workflow:

- Docker with Docker Compose.
- Internet access to download images, dependencies, and models.
- Sufficient memory and disk space for the chosen Ollama model.

For local development:

- Python 3.11 or later with `pip` and `venv`.
- An Ollama server for local generation, or an API key for the selected cloud provider.

Local embeddings require an initial model download. After downloading the necessary models, the Ollama workflow can run without cloud API calls.

## Installation

### Clone the Repository

Replace `<repository-url>` with the repository's clone URL:

```bash
git clone <repository-url> multi-model-pdf-chatbot
cd multi-model-pdf-chatbot
```

### Run with Docker Compose

The supplied Compose configuration defaults to Ollama generation and local Hugging Face embeddings.

Start Ollama and download the default model:

```bash
docker compose up -d ollama
docker compose exec ollama ollama pull llama3
```

Build and start the complete application:

```bash
docker compose up --build -d
```

| Service | Address |
| --- | --- |
| Browser interface | [http://localhost:3000](http://localhost:3000) |
| API documentation | [http://localhost:8000/docs](http://localhost:8000/docs) |
| Ollama | [http://localhost:11434](http://localhost:11434) |

Uploaded PDFs, SQLite data, and the FAISS index are stored under the host's `data/` directory. Ollama stores its runtime data under `ollama/`.

### Run Locally

Create an environment and install dependencies:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

On Windows PowerShell, activate the environment with:

```powershell
.\.venv\Scripts\Activate.ps1
```

Create a `.env` file in the repository root. For a local Ollama installation:

```dotenv
PROVIDER=oss
EMBED_PROVIDER=oss
HF_EMBED_MODEL=sentence-transformers/all-MiniLM-L6-v2
OLLAMA_MODEL=llama3
OLLAMA_HOST=http://localhost:11434
PERSIST_DIR=data/vectorstore/faiss
UPLOAD_DIR=data/uploads
SQLITE_DB_PATH=data/ads_texts.db
CHUNK_SIZE=500
CHUNK_OVERLAP=50
TEMP=0.0
CORS_ORIGINS=["http://localhost:3000","http://127.0.0.1:3000"]
```

With Ollama installed, start its server if needed and pull the model:

```bash
ollama serve
```

In another terminal:

```bash
ollama pull llama3
```

Start the backend from the repository root:

```bash
uvicorn beckend.app:app --host 127.0.0.1 --port 8000
```

The source directory is named `beckend`; retain that spelling in the command.

In another terminal, serve the frontend:

```bash
cd frontend
python3 -m http.server 3000
```

Open [http://localhost:3000](http://localhost:3000).

For Docker, keep `OLLAMA_HOST` unset or use `http://ollama:11434`. A host-local `http://localhost:11434` value in `.env` points to the backend container itself when forwarded by Compose.

## Model Configuration

For local execution, update `.env` to select a generation provider:

| Provider | `PROVIDER` | Model setting | API key |
| --- | --- | --- | --- |
| Ollama | `oss` | `OLLAMA_MODEL`, default `llama3` | Not required |
| OpenAI | `openai` | `OPENAI_CHAT_MODEL`, default `gpt-4o-mini` | `OPENAI_API_KEY` |
| Gemini | `gemini` | `GEMINI_MODEL`, default `gemini-2.5-pro` | `GOOGLE_API_KEY` or `GEMINI_API_KEY` |

These names are code defaults, not a guarantee of current provider availability. You can select another compatible model using the corresponding setting.

For example, use Gemini for generation while keeping embeddings local:

```dotenv
PROVIDER=gemini
GOOGLE_API_KEY=your_api_key
GEMINI_MODEL=gemini-2.5-pro
EMBED_PROVIDER=oss
HF_EMBED_MODEL=sentence-transformers/all-MiniLM-L6-v2
```

Keep API keys in `.env` and out of version control. Cloud providers receive the prompt context sent for generation; cloud embedding providers receive document text for embedding.

`EMBED_PROVIDER` supports `openai`, `gemini`, or `oss` and defaults to the selected generation provider when unset. Rebuild the index after changing embedding models.

The supplied Compose file forwards only selected environment variables. To use Gemini or custom embedding/chunking settings in containers, add the required settings to the backend service's `environment` section; defining them in `.env` alone does not automatically pass them into the container.

## Usage

1. Open the web interface and confirm the **Backend URL** is `http://localhost:8000`.
2. Select one or more text-based PDFs under **Upload PDFs**.
3. Select **Analyze PDFs** and wait for processing to complete.
4. Enter a question and press **Send** or Enter.
5. Ask follow-up questions to include previous turns in the generation prompt.

Example questions:

> What are the main findings in these documents?

> Which assumptions does the proposed approach rely on?

> Compare the methods described in the uploaded PDFs.

The interface currently displays answers without a source panel. Source filenames and snippets remain available in the API response.

## API Examples

### Ingest PDFs

```bash
curl -X POST http://localhost:8000/ingest \
  -F 'files=@/path/to/document.pdf'
```

Repeat the `files` field to upload multiple PDFs. The response reports the total indexed chunk count in `documents` and the newly processed chunk count in `ingested`.

### Ask a Question

```bash
curl -X POST http://localhost:8000/ask \
  -H 'Content-Type: application/json' \
  -d '{"question":"What are the main findings?"}'
```

The response contains `answer` and a `sources` list with source filenames and short snippets.

## Project Structure

| Path | Purpose |
| --- | --- |
| `beckend/app.py` | FastAPI routes, upload handling, SQLite persistence, and shared conversation state |
| `beckend/vectorstore.py` | PDF extraction, chunking, embedding selection, and FAISS persistence |
| `beckend/chatbot.py` | Provider selection, retrieval, prompt formatting, and conversation history |
| `frontend/index.html` | Browser upload and chat interface |
| `htmlTemplates.py` | Templates retained from the earlier Streamlit interface |
| `requirements.txt` | Python dependencies |
| `Dockerfile` | Backend image definition |
| `docker-compose.yml` | Backend, Ollama, and Nginx frontend services |
| `data/` | Runtime uploads, index files, and SQLite database |
| `ollama/` | Local Ollama runtime data |

## Development Commands

View service logs:

```bash
docker compose logs -f backend
```

Rebuild the backend after code changes:

```bash
docker compose up --build -d backend
```

Stop the application:

```bash
docker compose down
```

The bind-mounted `data/` and `ollama/` directories remain on disk after shutdown.

## Limitations

- Scanned PDFs require OCR, which is not implemented.
- The default character splitter uses newline boundaries, so some chunks may exceed the target size.
- Conversation history and the active chain are shared across requests in one backend process, rather than isolated per user. Restarting or re-ingesting clears that in-memory history.
- Retrieval uses the current question directly; it does not rewrite follow-up questions using conversation history.
- Ingestion rebuilds the full index and performs blocking work inside the request. Background ingestion, concurrent updates, and high-load operation have not been validated.
- No reproducible performance or concurrency benchmark suite is included in this project.
- Index loading enables pickle deserialization. Load only indexes produced by your own trusted application.
- Authentication and per-user document access are not implemented. Keep runtime uploads, index data, `.env`, and Ollama private keys out of public repositories.

## License

No license file is included. Add a `LICENSE` file and update the license badge once a license has been selected.
