---
name: gcp-cancers-ai-agent
description: >-
  Maintains, runs, tests, and deploys the GCP-Cancers-AI-Agent Flask RAG web
  application backed by BigQuery vector search, Vertex AI (Gemini), and Google
  Cloud Run. Use this skill when modifying the cancer knowledge base agent,
  updating BigQuery retrieval queries, customizing the chat UI or system prompt,
  testing the /chat endpoint, or deploying to Cloud Run via Cloud Build.
---

# GCP Cancers AI Agent

A lightweight Retrieval-Augmented Generation (RAG) chatbot for exploring types
of cancers and their diagnosis. It runs as a containerized Flask service on
Google Cloud Run, retrieves grounding context from BigQuery using vector search,
and generates responses with Gemini on Vertex AI.

Repository: `https://github.com/DylanDelano/GCP-Cancers-AI-Agent`

## Architecture & File Map

| File | Purpose |
| :--- | :--- |
| `main.py` | Flask server (`GET /`, `POST /chat`), Vertex AI Gemini client, BigQuery `VECTOR_SEARCH` retrieval, rate/budget guards, and inline HTML/CSS/JS chat UI. |
| `requirements.txt` | Pinned Python dependencies (`Flask==3.0.3`, `gunicorn==22.0.0`, `google-genai==2.28.0`, `requests==2.34.2`, `google-cloud-bigquery==3.46.1`, `pydantic==2.13.5`). |
| `Dockerfile` | `python:3.11-slim` container serving `main:app` with Gunicorn (`--workers 1 --threads 8 --timeout 0` on port `8080`). |
| `README.md` | High-level project overview. |

> **Note:** `__pycache__/main.cpython-312.pyc` is currently tracked in the repo.
> Do not rely on it; the container builds on Python 3.11 (`python:3.11-slim`).
> Consider adding a `.gitignore` and removing tracked bytecode when cleaning up.

## Configuration & Environment

### Environment Variables

- `DEVSHELL_PROJECT_ID` — GCP project ID passed to `genai.Client(vertexai=True, project=..., location="global")`. Required before importing `main.py`.
- `VERIFY_TOKEN` — Optional shared secret verified via `hmac.compare_digest` against the `X-Verify-Token` request header. When matched, the request bypasses budget checks and skips cost tracking.
- `PORT` — HTTP port used only when executing `python main.py` directly (default: `8080`). Gunicorn binds to `0.0.0.0:8080`.

### BigQuery Knowledge Base

- **Dataset:** `arcade_knowledge` (`DATASET_ID`)
- **Table:** `arcade_knowledge.cancer_embeddings`
  - Required columns: `cancer_name`, `content`, `url`, `ml_generate_embedding_result`
- **Embedding Model:** `arcade_knowledge.embedding_model`
- **Retrieval:** `retrieve_context()` runs `ML.GENERATE_EMBEDDING` inside `VECTOR_SEARCH` with a parameterized `@user_query` and `top_k => 4` (`TOP_K_MATCHES`).
- **Fallback behavior:** On BigQuery errors, the error is printed to logs and the function returns `("No relevant cancer information found.", [])` instead of crashing the request.

### Model & Safety Guards

- **Model:** `gemini-3.5-flash` via `google-genai` (`vertexai=True`, `location="global"`) with `ThinkingConfig(thinking_level="low")`.
- **Rate limit:** `20` requests per `60` seconds per client IP (reads the **last** entry in `X-Forwarded-For`, matching Cloud Run proxy behavior, falling back to `request.remote_addr`).
- **Input limit:** `MAX_INPUT_CHARS = 1500`.
- **Cost guard:** `MAX_LIFETIME_COST_ESTIMATE = 4.5` (USD) computed using `PRICE_PER_INPUT_TOKEN = 1.50 / 1_000_000` and `PRICE_PER_OUTPUT_TOKEN = 9.00 / 1_000_000` against `usage_metadata.prompt_token_count` and `total_token_count`.

## API Contract

### `GET /`

Serves the single-page chat UI (`HTML_PAGE`), substituting `__PAGE_TITLE__` (`"Researcher"`) and `__AGENT_TAGLINE__`.

### `POST /chat`

Request JSON:

```json
{
  "message": "What is melanoma and how is it diagnosed?",
  "session_id": "550e8400-e29b-41d4-a716-446655440000"
}
```

Responses:

- `200 OK`: `{"reply": "<markdown string>", "sources": [{"name": "<cancer_name>", "url": "<url>"}]}`
- `400 Bad Request`: missing/blank `message`, missing `session_id`, or `message` exceeds `1500` characters.
- `429 Too Many Requests`: per-IP rate limit exceeded, estimated lifetime budget exceeded, or Vertex AI `RESOURCE_EXHAUSTED` / `429`.
- `500 Internal Server Error`: unexpected exception during generation.

## Editing Guidelines

1. **Preserve core verification logic when deploying for Arcade GEAR:**
   Keep everything below `# ---- DO NOT EDIT BELOW THIS LINE: Core agent and verification logic ----` intact unless intentionally changing the agent contract, especially:
   - `is_verifier_request()` (`X-Verify-Token` / `VERIFY_TOKEN`)
   - `is_rate_limited()`, `is_over_budget()`, and `track_cost()`
   - `POST /chat` request/response JSON shape (`message`, `session_id`, `reply`, `sources`, `error`)
2. **Safe customization points:**
   - `ROLE_DESCRIPTION`, `AGENT_TAGLINE`, and `PAGE_TITLE` in `main.py`
   - CSS custom properties under `:root` in `HTML_TEMPLATE`
   - `DATASET_ID` (if migrating to a new BigQuery dataset with matching schema)
3. **Keep prompt formatting aligned with the UI parser:**
   The client-side `formatMessage()` function escapes HTML and only renders `**bold**`, `- ` / `* ` bullet lists, and blank-line paragraph breaks. Do not instruct the model to emit Markdown tables, headings, links, or fenced code blocks unless you also extend `formatMessage()`.
4. **Known template artifact:**
   `chat_endpoint()` formats the prompt as `"Relevant badge info:\n{context}\n\nUser question: {user_message}"`. If modifying the prompt label (e.g., to `"Relevant cancer info:"`), verify retrieval grounding and output quality afterward.
5. **Preserve single-worker Gunicorn semantics:**
   `chat_sessions`, `_request_log`, and `_lifetime_cost_estimate` are in-memory process globals. Increasing `--workers` above `1` or scaling multiple Cloud Run instances splits session history, rate limiting, and cost tracking across processes. Move those to an external store (e.g., Firestore/Redis) before scaling out.
6. **Grounding & medical scope:**
   Keep `ROLE_DESCRIPTION` grounded strictly in the retrieved BigQuery `cancer_embeddings` context, and instruct the model to state clearly when information is not covered rather than inventing medical facts.
7. **BigQuery & credential handling:**
   Both `genai.Client(...)` and `bigquery.Client()` are initialized at module import time. Always keep SQL queries parameterized (`ScalarQueryParameter`) to prevent SQL injection. Never commit service account keys, `VERIFY_TOKEN` values, or `.env` files.

## Workflows

### 1. Run Locally

Ensure Application Default Credentials (ADC) are configured and required BigQuery/Vertex AI APIs are enabled:

```bash
export DEVSHELL_PROJECT_ID="<your-gcp-project-id>"
export VERIFY_TOKEN="<optional-local-test-token>"
pip install -r requirements.txt
python main.py
```

On PowerShell:

```powershell
$env:DEVSHELL_PROJECT_ID = "<your-gcp-project-id>"
$env:VERIFY_TOKEN = "<optional-local-test-token>"
pip install -r requirements.txt
python main.py
```

### 2. Verify Endpoints & Retrieval

Verify the UI loads:

```bash
curl -i http://localhost:8080/
```

Verify a valid `/chat` request returns `reply` and `sources`:

```bash
curl -sS -X POST http://localhost:8080/chat \
  -H "Content-Type: application/json" \
  -d '{"message":"Tell me about lung cancer diagnosis","session_id":"smoke-test-1"}'
```

Verify validation errors return HTTP `400`:

```bash
curl -i -X POST http://localhost:8080/chat \
  -H "Content-Type: application/json" \
  -d '{"message":"","session_id":"smoke-test-1"}'
```

Verify BigQuery knowledge base schema and rows directly (if `bq` CLI is available):

```bash
bq query --use_legacy_sql=false \
  "SELECT cancer_name, url FROM \`<your-gcp-project-id>.arcade_knowledge.cancer_embeddings\` LIMIT 5"
```

### 3. Build & Deploy to Cloud Run

Build with Cloud Build and deploy to Cloud Run (preserving `--max-instances 1` if you rely on in-memory session/budget state):

```bash
gcloud run deploy gcp-cancers-ai-agent \
  --source . \
  --region "<region>" \
  --set-env-vars "DEVSHELL_PROJECT_ID=<your-gcp-project-id>" \
  --set-env-vars "VERIFY_TOKEN=<your-verify-token>" \
  --max-instances 1 \
  --allow-unauthenticated
```

Check Cloud Run logs after deployment (especially for `Knowledge base search error:` messages):

```bash
gcloud run services logs read gcp-cancers-ai-agent --region "<region>" --limit 50
```

## Troubleshooting

| Symptom | Likely Cause | Fix |
| :--- | :--- | :--- |
| Import-time failure on startup | Missing `DEVSHELL_PROJECT_ID` or GCP credentials | Set `DEVSHELL_PROJECT_ID` and run `gcloud auth application-default login` (or attach a Cloud Run service account with BigQuery & Vertex AI roles). |
| Replies say no relevant cancer info found | `VECTOR_SEARCH` or `ML.GENERATE_EMBEDDING` query failed (exception is caught and logged) | Inspect logs for `Knowledge base search error:`. Confirm `arcade_knowledge.cancer_embeddings` and `arcade_knowledge.embedding_model` exist in the active project/location and the service account has BigQuery permissions. |
| HTTP `429` with usage limit message | In-memory `_lifetime_cost_estimate` exceeded `4.5` | Restart the service revision or use a valid `X-Verify-Token` header for automated verification checks. |
| HTTP `429` with AI overloaded message | Vertex AI quota / rate limit (`RESOURCE_EXHAUSTED`) | Wait and retry, or check Vertex AI quota for `gemini-3.5-flash` in `global`. |
| Conversation context resets randomly | Multiple Gunicorn workers or Cloud Run instances | Keep `--workers 1` in `Dockerfile` and `--max-instances 1` on Cloud Run, or externalize `chat_sessions`. |
| Formatting looks raw (e.g., `###`, links, tables) | `formatMessage()` only supports `**bold**` and `- ` / `* ` lists | Restrict `SYSTEM_INSTRUCTION` output to bold text and bullet lists, or update `formatMessage()`. |
