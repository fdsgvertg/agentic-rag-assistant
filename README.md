# 🧠 Agentic RAG Knowledge Assistant

Production-ready implementation of an **Agentic RAG** system that can search across:

- Internal documents (PDF, TXT, MD)
- Live web
- External APIs / tools

…then assemble the best context and return a **verified, source-backed answer**.

---

## Architecture (matches the original diagram)

```
User Query
    ↓
AI Agent Orchestrator  ←── multi-step reasoning loop
    ↓
┌──────────────┬──────────────┬──────────────┐
│ Document     │ Web Search   │ APIs & Tools │
│ Search       │ (Tavily)     │              │
└──────────────┴──────────────┴──────────────┘
    ↓
Context Assembly (combine + rank)
    ↓
Verified Answer (with citations)
```

---

## Tech Stack

| Component          | Choice                  |
|--------------------|-------------------------|
| Agent framework    | **LangGraph**           |
| LLM                | OpenAI (gpt-4o-mini)    |
| Vector store       | Chroma (local)          |
| Embeddings         | text-embedding-3-small  |
| Web search         | Tavily                  |
| UI                 | Streamlit               |
| Document loaders   | PyPDF + Text            |

---

## Quick Start

### 1. Clone & install

```bash
cd agentic-rag-assistant
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

### 2. Environment variables

```bash
cp .env.example .env
# Edit .env and add:
# OPENAI_API_KEY=sk-...
# TAVILY_API_KEY=tvly-...
```

### 3. Add documents

Put any PDFs, `.txt` or `.md` files into:

```
data/sample_docs/
```

Then ingest them:

```bash
python scripts/ingest_docs.py
```

### 4. Run the UI

```bash
streamlit run streamlit_app.py
```

Or use the CLI:

```bash
python -m app.main "What does the company policy say about remote work?"
```

---

## Project Structure

```
agentic-rag-assistant/
├── app/
│   ├── agent/
│   │   ├── state.py          # Shared state definition
│   │   ├── nodes.py          # Orchestrator, assembly, answer nodes
│   │   └── graph.py          # LangGraph wiring
│   ├── tools/
│   │   ├── document_search.py
│   │   ├── web_search.py
│   │   └── api_tools.py      # Extend with your own APIs
│   ├── rag/
│   │   ├── ingest.py
│   │   └── retriever.py
│   └── utils/
├── data/
│   └── sample_docs/          # ← put your documents here
├── scripts/
│   └── ingest_docs.py
├── streamlit_app.py
├── requirements.txt
└── .env.example
```

---

## Extending the system

### Add a new tool

1. Create a function decorated with `@tool` in `app/tools/`
2. Add it to the `TOOLS` list in `app/agent/nodes.py`
3. The orchestrator will automatically be able to call it.

### Change the LLM

Set `OPENAI_MODEL=gpt-4o` in `.env` or swap the `ChatOpenAI` instance for `ChatAnthropic`, `ChatGroq`, etc.

### Use Pinecone / Qdrant instead of Chroma

Replace the vector store creation in `app/rag/ingest.py` and `retriever.py` with the corresponding LangChain integration.

---

## Example questions that work well

- “Summarize the key points from the uploaded policy document.”
- “What are the latest developments regarding [topic]? Combine internal docs and web.”
- “According to our documents, what is the process for X?”

---

Built to match the exact architecture from the original project brief.
