# 🤖 Telegram RAG Agent (n8n Workflow)

An intelligent Telegram bot built with **n8n** that uses **RAG (Retrieval-Augmented Generation)** to answer questions based on your own documents. The bot can receive files via Telegram, store them in a vector database, and answer queries using AI with memory of past conversations.

---

## ✨ Features

- 📨 **Telegram Integration** — Receives messages and files directly from Telegram
- 🧠 **AI-Powered Responses** — Uses OpenAI Chat Model (GPT) for intelligent replies
- 🗂️ **RAG Support** — Retrieves relevant context from your documents before answering
- 💾 **Conversation Memory** — Remembers chat history using PostgreSQL
- 📁 **Google Drive Integration** — Downloads documents shared via Google Drive
- 🔍 **Supabase Vector Store** — Stores and searches document embeddings
- ⚡ **Fully Automated** — End-to-end workflow, no manual intervention needed

---

## 🏗️ Workflow Architecture

```
[Telegram Trigger] ──► [AI Agent] ──► [Send a text message]
                           │
               ┌───────────┼───────────┐
               ▼           ▼           ▼
        [OpenAI Chat]  [Postgres   [Supabase
           Model]       Memory]    Vector Store]

[When chat message received]
         │
         ▼
  [Download file]  ──►  [Supabase Vector Store]
         │                      ▲
         ▼                      │
  [Default Data Loader] ──► [Embeddings OpenAI]
```

### Two Main Flows:

**Flow 1 — Chat & Answer**
`Telegram Trigger → AI Agent → Send a text message`

**Flow 2 — Document Ingestion**
`When chat message received → Download file → Default Data Loader → Embeddings OpenAI → Supabase Vector Store`

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| **n8n** | Workflow automation platform |
| **Telegram Bot API** | User interface |
| **OpenAI GPT** | Chat model for responses |
| **OpenAI Embeddings** | Convert documents to vectors |
| **Supabase** | Vector store for RAG |
| **PostgreSQL** | Conversation memory storage |
| **Google Drive** | Document source |

---

## ⚙️ Prerequisites

- [n8n](https://n8n.io/) account (self-hosted or cloud)
- Telegram Bot Token (from [@BotFather](https://t.me/botfather))
- OpenAI API Key
- Supabase project with `pgvector` extension enabled
- PostgreSQL database
- Google Drive API credentials

---

## 🚀 Setup & Installation

### 1. Import the Workflow

```bash
# Download the workflow JSON file
# In n8n: Settings → Import from File → select the .json file
```

### 2. Configure Credentials

Go to **n8n → Credentials** and add the following:

| Credential | Where to get |
|-----------|-------------|
| `Telegram API` | [@BotFather](https://t.me/botfather) → `/newbot` |
| `OpenAI API` | [platform.openai.com](https://platform.openai.com/api-keys) |
| `Supabase API` | Supabase Dashboard → Settings → API |
| `PostgreSQL` | Your database connection string |
| `Google Drive OAuth2` | Google Cloud Console |

### 3. Set Up Supabase Vector Store

Run this SQL in your Supabase SQL editor:

```sql
-- Enable pgvector
create extension if not exists vector;

-- Create documents table
create table documents (
  id bigserial primary key,
  content text,
  metadata jsonb,
  embedding vector(1536)
);

-- Create index for fast similarity search
create index on documents
using ivfflat (embedding vector_cosine_ops)
with (lists = 100);
```

### 4. Activate the Workflow

- Open the workflow in n8n
- Click **Activate** (top right toggle)
- Start chatting with your bot on Telegram!

---

## 📖 How to Use

### Send a Document
1. Open your Telegram bot
2. Send a **Google Drive file link**
3. The bot will automatically download, process, and store it

### Ask Questions
1. Simply **type your question** in the chat
2. The bot will search through stored documents and reply with relevant answers
3. It remembers your **conversation history** for follow-up questions

---

## 🔧 Workflow Nodes Explained

| Node | Function |
|------|---------|
| **Telegram Trigger** | Listens for incoming messages |
| **AI Agent** | Core reasoning engine with tools |
| **OpenAI Chat Model** | Generates responses (GPT-4 / GPT-3.5) |
| **Postgres Chat Memory** | Stores conversation history per session |
| **Supabase Vector Store1** | Tool for AI to search documents |
| **When chat message received** | Triggers document ingestion flow |
| **Download file** | Downloads file from Google Drive |
| **Default Data Loader** | Parses and chunks the document |
| **Embeddings OpenAI** | Converts chunks to vector embeddings |
| **Supabase Vector Store** | Saves embeddings to database |
| **Send a text message** | Sends AI response back to Telegram |

---

## 🌐 Environment Variables (for self-hosted n8n)

```env
# n8n config
N8N_HOST=your-n8n-domain.com
N8N_PORT=5678
N8N_PROTOCOL=https

# Database (for n8n itself)
DB_TYPE=postgresdb
DB_POSTGRESDB_HOST=localhost
DB_POSTGRESDB_DATABASE=n8n
DB_POSTGRESDB_USER=n8n
DB_POSTGRESDB_PASSWORD=your_password
```

> **Note:** API keys are stored securely inside n8n's credential manager, not in environment variables.

---

## 📄 License

MIT License — feel free to use and modify.

---

## 🙋 Author

Built with ❤️ using [n8n](https://n8n.io/)
