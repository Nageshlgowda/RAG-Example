# Bhagavad Gita — Conversational RAG Chatbot

A local Retrieval-Augmented Generation (RAG) chatbot that answers questions about the Bhagavad Gita using LangChain, ChromaDB, and Ollama (runs fully offline — no API key needed).

---

## What it does

- Loads the Bhagavad Gita PDF and splits it into chunks
- Embeds the chunks using a local Ollama model and stores them in ChromaDB
- Answers questions using only content from the book (no hallucination)
- Supports multi-turn conversation — follow-up questions are automatically rephrased using chat history
- Compares answers with and without RAG so you can see the difference

---

## Prerequisites

### 1. Python 3.9+
Make sure Python is installed: `python --version`

### 2. Ollama (local LLM runner)
Install from [https://ollama.com](https://ollama.com), then pull the model:

```bash
ollama pull llama3.2
```

Ollama must be running in the background before you open the notebook.

### 3. Jupyter Notebook or JupyterLab
```bash
pip install notebook
```

---

## Setup

```bash
# 1. Clone or download this repository
git clone <your-repo-url>
cd <repo-folder>

# 2. Install dependencies
pip install -r requirements.txt

# 3. Start Jupyter
jupyter notebook
```

Then open `RAG_Homework.ipynb` and run the cells top to bottom.

---

## Files

| File | Description |
|------|-------------|
| `RAG_Homework.ipynb` | Main notebook — full RAG pipeline |
| `Gita.pdf` | Source document (447 pages) |
| `requirements.txt` | Python dependencies |
| `chroma_db/` | Auto-generated vector store (created on first run) |

---

## How it works

```
Gita.pdf
   ↓  PyPDFLoader
Pages (447)
   ↓  RecursiveCharacterTextSplitter (chunk_size=1000, overlap=200)
Chunks (1171)
   ↓  OllamaEmbeddings (llama3.2)
ChromaDB Vector Store
   ↓  MMR Retriever (k=8, fetch_k=30)
Relevant Chunks
   ↓  ChatOllama (llama3.2) + Prompt
Answer
```

For follow-up questions, the chat history is used to rephrase the question into a standalone query before retrieval.

---

## Example questions

```
What does Krishna say about action without attachment?
What is the nature of the soul according to the Gita?
What does the Gita say about a person of steady wisdom?
What are the three modes of nature?
```

---

## Notes

- First run takes a few minutes to embed all 1171 chunks into ChromaDB
- The `chroma_db/` folder is deleted and recreated each run to stay fresh
- All processing is local — no internet connection or API key required
