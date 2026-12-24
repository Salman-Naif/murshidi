# مُرشدي (Murshidi) — AI-Powered Academic Advisory Chatbot

A Telegram chatbot for **Jouf University** students that works with **any RAG system**. The student asks a question. Murshidi retrieves the answer's context and its **sources** from the connected RAG backend, and an LLM drafts the answer. **Every answer is then reviewed by the student's academic supervisor** (approve / edit / regenerate) before it reaches the student.

<div dir="rtl">

بوت تيليجرام للإرشاد الأكاديمي يرتبط بأي نظام RAG. المعلومات والمصادر تأتي من نظام الـ RAG المتصل، ولا تصل أي إجابة للطالب إلا بعد اعتماد المشرف الأكاديمي أو تعديله لها.

</div>

> Graduation project — BSc Software Engineering, Department of Software Engineering, College of Computer and Information Sciences, Jouf University (2025).

---

## Table of Contents
1. [Core Idea](#core-idea)
2. [Results](#results)
3. [Architecture](#architecture)
4. [Repository Structure](#repository-structure)
5. [Connecting a RAG System](#connecting-a-rag-system)
6. [Prerequisites](#prerequisites)
7. [Part A — Run on n8n](#part-a--run-on-n8n)
8. [Part B — Host on Render](#part-b--host-on-render)
9. [Usage](#usage)
10. [Troubleshooting](#troubleshooting)
11. [Security](#security)
12. [Project Team](#project-team)

---

## Core Idea

Murshidi is **RAG-agnostic**. It does not own the knowledge base. You plug in any retrieval system that answers one HTTP request, for example:

- your own ChromaDB, Qdrant, pgvector, Pinecone or Weaviate service
- a LlamaIndex or LangChain API
- a university search service

Murshidi handles everything around that system: student verification, the AI-drafted answer, the human-in-the-loop review by the supervisor, and logging. **The sources shown with each answer come from the RAG system.**

## Results

| Metric | Result |
|---|---|
| Student queries handled | **20+ per day** |
| Academic advisors' workload | **Reduced by 40%** |

Every answer a student received was reviewed and approved by their academic supervisor.

## Architecture

```
Student ──▶ Student Bot ──▶ n8n ──▶ Google Sheets (verify / register)
                              │
                              ├─▶ ANY RAG system  POST {RAG_SEARCH_URL}  → context + sources
                              ├─▶ OpenRouter LLM                         → draft answer (+ sources)
                              └─▶ Supervisor Bot  [✅ Approve | ✏️ Edit | 🔄 Regenerate]
                                         │
Student ◀── Student Bot ◀────────────────┘  final approved answer + 📚 sources
```

| Component | Role |
|---|---|
| **n8n** | Orchestrates every flow |
| **Telegram** | Student bot + Supervisor bot |
| **Google Sheets** | Operational database: users, approvals, logs |
| **Your RAG system** | Knowledge base, retrieval and sources |
| **OpenRouter** | LLM that writes the answer from the retrieved context |

The core workflow has 2 entry points:

| Trigger | Flow |
|---|---|
| `Message` (Student bot) | Registration & verification → message classification → RAG → approval request |
| `Telegram Trigger` (Supervisor bot) | Approve · Edit (`/edit APR_xxx text`) · Regenerate |

## Repository Structure

```
murshidi/
├── workflows/
│   ├── murshidi-workflow.json                # Core bot workflow (RAG-agnostic)
│   └── optional/drive-ingestion-workflow.json# Optional: Google Drive → embeddings → RAG upsert
├── database/
│   ├── murshidi-database-template.xlsx       # Google Sheets template (all tabs)
│   ├── google-sheets/*.csv                   # Same tabs as CSV
│   └── README.md                             # Sheet schema
├── LICENSE                                   # MIT
├── render.yaml                               # Optional Render Blueprint (n8n)
├── .env.example
└── .gitignore
```

---

## Connecting a RAG System

Set `RAG_SEARCH_URL` to your endpoint and create the `RAG API` credential (see [A4](#a4-create-the-credentials-in-n8n)).

### Request (sent by Murshidi)
```http
POST {RAG_SEARCH_URL}
Authorization: Bearer <token>
Content-Type: application/json
```
```json
{
  "query": "كم الحد الأعلى للساعات في الفصل؟",
  "topK": 8,
  "user": { "user_id": "20230001", "department": "Software Engineering", "role": "student" }
}
```
`user` is optional context. Your system can use it to filter results, for example by department.

### Response (any of these shapes is accepted)

**A. Simple list (recommended)**
```json
{
  "results": [
    { "text": "يجوز للطالب التسجيل في ...", "source": "اللائحة الأكاديمية.pdf", "score": 0.91 },
    { "text": "...",                         "source": "الخطة الدراسية.pdf",    "score": 0.84 }
  ]
}
```

**B. ChromaDB style**
```json
{
  "success": true,
  "results": {
    "documents": ["..."],
    "metadatas": [{ "source": "اللائحة الأكاديمية.pdf", "chunk_index": 3 }],
    "distances": [0.18]
  }
}
```

**C.** Same as A, but under `documents`, `chunks`, `matches` or `data`.

Field aliases that are accepted:

| Meaning | Accepted keys |
|---|---|
| Text | `text`, `content`, `document`, `page_content` |
| Source | `source`, `title`, `metadata.source`, `metadata.title`, `metadata.file_name` |
| Relevance | `score` / `similarity` (0–1 or 0–100, higher is better) or `distance` (lower is better) |

An empty list, or `success: false`, means "no results". The student then gets a polite "no information found" message, and the event is logged in `ErrorLog`.

### What the student receives
```
✅ إجابة معتمدة من المشرف الأكاديمي:

<answer written from the retrieved context>

📚 المصادر:
• اللائحة الأكاديمية.pdf
• الخطة الدراسية.pdf
```
The supervisor sees the same sources in the approval request and can keep or edit them.

### Optional: Drive ingestion
If your RAG system accepts vector upserts, you can also import `workflows/optional/drive-ingestion-workflow.json`. It watches a Google Drive folder, extracts the text of PDF, TXT and Google Docs files, chunks it, creates embeddings (OpenRouter), and sends them to `POST {RAG_INGEST_URL}` as `{ "vectors": [{ "id", "values", "document", "metadata" }] }`.

The endpoint must answer with `{ "success": true }`. Any other answer is reported to the admin as a failed upload.

Skip it if your RAG system manages its own documents.

---

## Prerequisites

- **Two Telegram bots** created with [@BotFather](https://t.me/BotFather): Student and Supervisor. Add a third (Admin) bot only if you use the optional ingestion workflow.
- An **OpenRouter** API key: https://openrouter.ai/keys
- A **Google Cloud** Service Account with the Google Sheets API enabled.
- A **RAG system** reachable over HTTPS (see [Connecting a RAG System](#connecting-a-rag-system)).
- **n8n** v1.x: self-hosted (Docker or Render) or n8n Cloud.

---

## Part A — Run on n8n

### A1. Start n8n
```bash
docker volume create n8n_data
docker run -it --rm -p 5678:5678 \
  --env-file .env \
  -v n8n_data:/home/node/.n8n \
  docker.n8n.io/n8nio/n8n:1.123.112
```
Then open http://localhost:5678.

> Telegram triggers need a **public HTTPS URL**. Locally, use `--tunnel` for testing only, or deploy on Render ([Part B](#part-b--host-on-render)).

### A2. Set the environment variables
Copy `.env.example` to `.env` and fill it in:

| Variable | Description |
|---|---|
| `N8N_BLOCK_ENV_ACCESS_IN_NODE` | **Must be `false`**. The workflow reads `$env.*` |
| `GOOGLE_SHEET_ID` | ID from the sheet URL: `docs.google.com/spreadsheets/d/<ID>/edit` |
| `RAG_SEARCH_URL` | Full URL of your RAG search endpoint |
| `RAG_TOP_K` | Number of chunks to retrieve. Default `8` |
| `LLM_MODEL` | OpenRouter model ID. Default `qwen/qwen-turbo` |
| `RAG_INGEST_URL`, `EMBEDDING_MODEL`, `ADMIN_TELEGRAM_CHAT_ID` | Only for the optional ingestion workflow |

Restart n8n after changing env variables.

### A3. Prepare the Google Sheet
1. Upload `database/murshidi-database-template.xlsx` to Google Drive → **Open with Google Sheets** → **File → Save as Google Sheets**.
2. Copy the sheet ID into `GOOGLE_SHEET_ID`.
3. **Share** the sheet with the Service Account email (`...@...iam.gserviceaccount.com`) as **Editor**.
4. Replace the demo rows with your supervisors (`Users` + `UniversityData`, `role = supervisor`) and students (`UniversityData`).

Full schema: [`database/README.md`](database/README.md).

### A4. Create the credentials in n8n
**Settings → Credentials → Add credential.** Use exactly these names:

| Credential name | Type | Value |
|---|---|---|
| `Telegram - Student Bot` | Telegram API | Student bot token |
| `Telegram - Supervisor Bot` | Telegram API | Supervisor bot token |
| `OpenRouter API` | Header Auth | Name: `Authorization` · Value: `Bearer <OPENROUTER_API_KEY>` |
| `RAG API` | Header Auth | The header your RAG system expects, e.g. `Authorization: Bearer <token>` or `x-api-key: <key>` |
| `Google Service Account` | Google API → Service Account | Email + private key from the JSON key |

Only for the optional ingestion workflow: `Telegram - Admin Bot` and `Google Drive OAuth2`.

### A5. Import the workflow
1. **Workflows → Add workflow → ⋯ → Import from File** → `workflows/murshidi-workflow.json`.
2. Open any node that shows a ⚠️ credential warning and select its credential.
3. **Save**, then toggle **Active**.
4. Optional: import `workflows/optional/drive-ingestion-workflow.json`, set `YOUR_GOOGLE_DRIVE_FOLDER_ID` in both Drive trigger nodes, then activate it.

### A6. Test
| Test | Expected result |
|---|---|
| Message the Student bot from an unregistered account | Registration instructions |
| Send the registration message (see [Usage](#usage)) | ✅ Registration successful |
| Ask an academic question | Student gets "⏳ under review". Supervisor gets the draft + 📚 sources + 3 buttons |
| Supervisor presses ✅ | Student receives the approved answer with its sources |
| RAG returns no results | Student gets the "no information found" message |
| RAG or OpenRouter is down | Student gets a "temporary problem" message, and the event is logged in `ErrorLog` |

Check **Executions** in n8n for the details of each run.

---

## Part B — Host on Render

Render can run n8n as a web service. n8n needs a **PostgreSQL** database for its own data (workflows, credentials, executions), because Render web services lose their local files on every redeploy.

> ⚠️ **Free tier limits:** a Free Render Postgres database **expires 30 days after creation** (then a 14-day grace period before deletion), is limited to 1 GB, and has **no backups**. Free web services sleep when idle. Use paid plans for real use.

### Option 1: Blueprint
1. Push this repo to GitHub.
2. Render → **New → Blueprint** → select the repo. `render.yaml` creates `murshidi-db` (PostgreSQL) and `murshidi-n8n` (web service).
3. When prompted, fill in `WEBHOOK_URL` (`https://<service>.onrender.com/`), `GOOGLE_SHEET_ID` and `RAG_SEARCH_URL`.
4. Once the database is **Available**, create the n8n schema:
   ```bash
   psql "<External Database URL>" -c "CREATE SCHEMA IF NOT EXISTS n8n;"
   ```
   Then **Manual Deploy → Deploy latest** on the n8n service if its first deploy failed.

### Option 2: Manual
1. **New → Postgres**: Name `murshidi-db`, Region **Frankfurt** (closest to Saudi Arabia), PostgreSQL 16. Create it, then run the `CREATE SCHEMA` command above.
2. **New → Web Service → Existing Image** → `docker.io/n8nio/n8n:1.123.112`, same region, Starter instance or higher.
3. Add these environment variables:

| Key | Value |
|---|---|
| `DB_TYPE` | `postgresdb` |
| `DB_POSTGRESDB_HOST` / `_PORT` / `_DATABASE` / `_USER` / `_PASSWORD` | From the database's **Internal** connection info |
| `DB_POSTGRESDB_SCHEMA` | `n8n` |
| `N8N_ENCRYPTION_KEY` | A long random string. **Never change it** after the first start |
| `N8N_PORT` / `PORT` | `5678` |
| `N8N_PROTOCOL` | `https` |
| `WEBHOOK_URL` | `https://<your-service>.onrender.com/` |
| `GENERIC_TIMEZONE` | `Asia/Riyadh` |
| `N8N_BLOCK_ENV_ACCESS_IN_NODE` | `false` |
| `GOOGLE_SHEET_ID`, `RAG_SEARCH_URL` | As in A2 |

4. Deploy, open `https://<your-service>.onrender.com`, create the owner account, then continue from [A4](#a4-create-the-credentials-in-n8n).

**Backup:**
```bash
pg_dump "<External Database URL>" -Fc -f n8n-backup.dump
```

---

## Usage

### Student
Start the Student bot and send:
```
الرقم الجامعي: 20230001
رقم الهوية: 1234567890
رقم الجوال: 0551234567
```
- The data must match a row in `UniversityData`.
- Arabic-Indic digits are accepted. `05…` and `9665…` count as the same phone number.
- Each university ID can be linked to one Telegram account only. To move a student to a new account, clear their `telegram_id` in `Users`.
- After registration, send any academic question.

### Supervisor
| Button | Action |
|---|---|
| ✅ موافق | Sends the proposed answer (with its sources) to the student |
| ✏️ تعديل الإجابة | Reply with `/edit APR_xxx <corrected answer>` |
| 🔄 إعادة توليد | Retrieves again and generates a new draft for the same request |

A supervisor can act only on requests assigned to them. If an answer cannot be delivered to the student, the request returns to `pending` and the supervisor is notified.

## Troubleshooting

| Problem | Fix |
|---|---|
| `access to env vars denied` | Set `N8N_BLOCK_ENV_ACCESS_IN_NODE=false` and restart n8n |
| Telegram trigger doesn't fire | n8n must be reachable over HTTPS. Check `WEBHOOK_URL`, then deactivate and reactivate the workflow |
| Every question returns "no information" | Open the **Search RAG** node's output. Check that the response matches one of the [accepted shapes](#response-any-of-these-shapes-is-accepted) and that the `RAG API` credential is correct |
| Sources show "مصدر غير معروف" | Return a `source` (or `title` / `metadata.source`) field for each result |
| "Supervisor not found" | The student's `supervisor_id` must equal the supervisor's `user_id` in `Users`, and that row must have a `telegram_id` |
| Supervisor gets no messages | The supervisor must press **Start** on the Supervisor bot first |
| Google Sheets 403 | Share the sheet with the Service Account email |

## Security

- The workflows contain **no API keys, tokens, sheet IDs or chat IDs**. Secrets live in n8n Credentials, and configuration lives in environment variables.
- Never commit `.env`, service-account JSON files or database URLs (`.gitignore` covers them).
- All data in `database/` is fictional. Never commit real student data.
- If a key is ever exposed, **rotate it immediately** in its provider dashboard.

---

## Project Team

**Project Supervisor**
- **Dr. Mohammed Ezz**, Associate Professor, College of Computer and Information Sciences, Jouf University

**Students**
| Name |
|---|
| Salman Naif Almuhaysin |
| Waleed Khalid Alsirhani |
| Hamoud Anwar Aldaghmi |
| Yazan Khalid Alderaan |

Department of Software Engineering · College of Computer and Information Sciences · Jouf University · 2025

## License
Released under the [MIT License](LICENSE).
