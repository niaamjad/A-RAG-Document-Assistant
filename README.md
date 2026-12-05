# 🤖 A-RAG: Hierarchical Agentic Retrieval-Augmented Generation

A web-based intelligent PDF document question-answering system built on the **A-RAG** architecture, featuring client-side hierarchical indexing, serverless API proxying, and a live **Agent Trace** viewer to visualize the agent's reasoning steps.

🔗 **Live Demo:** [Try the App on Hugging Face Spaces](https://huggingface.co/spaces/Niaamjad1/arag-pdf-assistant)

---

## ✨ Overview & Architecture

Unlike traditional (Naive) RAG systems that retrieve a fixed number of text chunks in a single static step, **A-RAG** empowers the Large Language Model (LLM) to act as an autonomous research agent. The agent iteratively explores the document across two granularity levels (sentence-level and chunk-level) using three specialized tools:

1. **`keyword_search`**: Performs exact keyword matching and returns chunk IDs, relevance scores, and concise snippets rather than full blocks of text.
2. **`semantic_search`**: Conducts conceptual similarity search at the sentence level to locate relevant passages even when exact terminology differs.
3. **`chunk_read`**: Retrieves the full text of selected chunks and logs visited IDs in a context tracker (`read_chunks`) to prevent redundant reads and optimize token usage.

---

## 📁 Repository Structure

* **`index.html`**: Frontend user interface, client-side PDF parsing and hierarchical chunking engine (`PDF.js`), Markdown renderer (`marked.js`), and the ReAct agent execution loop.
* **`worker.js`**: Serverless proxy deployed on **Cloudflare Workers** to securely inject the `GEMINI_API_KEY` from environment secrets and handle CORS requests.
* **`ARAG_Implementation.ipynb`**: Reference Python implementation in Google Colab utilizing `SentenceTransformers` (`all-MiniLM-L6-v2`) for dense vector embeddings and benchmark evaluation.
* 
---

## 🚀 Quick Setup

1. **Cloudflare Worker (Backend Proxy):**
   * Deploy `worker.js` to Cloudflare Workers.
   * Add `GEMINI_API_KEY` under **Settings $\rightarrow$ Variables and Secrets** as a Secret.
2. **Frontend Hosting (Hugging Face Static Space):**
   * Update `WORKER_URL` in `index.html` with your Cloudflare Worker endpoint.
   * Upload `index.html` to a public Hugging Face Static Space.

---

## 🎓 Academic Information

* **Author / Presenter:** Niayesh Amjadian
* **Supervisor:** Dr. Zaghari
