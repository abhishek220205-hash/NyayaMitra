# ⚖️ NyayaMitra — AI Legal Aid Agent for Every Indian Citizen

> **"Nyaya" = Justice | "Mitra" = Friend**  
> Democratizing access to Indian law through Retrieval-Augmented Generation.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Built with LangChain](https://img.shields.io/badge/Built%20with-LangChain-blue)](https://langchain.com)
[![Powered by Gemma 4](https://img.shields.io/badge/LLM-Gemma%204%2031B-orange)](https://ai.google.dev)
[![AMD Developer Hackathon ACT II](https://img.shields.io/badge/Hackathon-AMD%20Dev%20Hackathon%20ACT%20II-red)](https://lablab.ai)
[![Unicorn Track](https://img.shields.io/badge/Track-Unicorn%20%7C%20Gemma%204%20Bonus-purple)](https://lablab.ai)

---

## 🌍 The Problem

**500 million Indians cannot afford a lawyer.**

When a landlord violates a rental agreement, when a consumer product causes harm, when a worker is denied fair wages — most citizens have no idea what their legal rights even are. Legal aid is expensive, inaccessible, and delivered in English that most people don't understand.

NyayaMitra changes that.

---

## 💡 What NyayaMitra Does

NyayaMitra is an AI-powered legal aid agent that lets any Indian citizen:

| Feature | What It Does |
|---|---|
| 📄 **Document Analyzer** | Upload a contract or legal document → get plain-language clause analysis, risk flags, and section-by-section explanation |
| ❓ **Ask Your Rights** | Ask any legal question in plain English → get grounded answers citing actual Indian law |
| ✉️ **Draft a Letter** | Describe your dispute → receive a formal legal notice ready to send |

All answers are **grounded in real Indian statutes** — not hallucinated — via a RAG pipeline over three foundational Indian legal texts.

---

## 🏗️ Architecture

```
User Query / Document
        │
        ▼
┌─────────────────────┐
│   Gradio Frontend   │  ← 3-tab UI (Analyzer / Ask / Draft)
└─────────┬───────────┘
          │
          ▼
┌─────────────────────┐
│   LangChain RAG     │  ← Query → Retrieve → Augment → Generate
│   Pipeline          │
└──────┬──────────────┘
       │              │
       ▼              ▼
┌──────────────┐  ┌────────────────────────┐
│  ChromaDB    │  │  Gemma 4 31B           │
│  Vector DB   │  │  (Google AI Studio)    │
│  566 chunks  │  │                        │
│  3 legal PDFs│  └────────────────────────┘
└──────────────┘
```

**Knowledge Base (RAG Sources):**
- 📘 Transfer of Property Act, 1882
- 📗 Consumer Protection Act, 2019
- 📙 Code on Wages, 2019

**Embeddings:** `BAAI/bge-small-en-v1.5` via HuggingFace  
**Vector Store:** ChromaDB (persisted to Google Drive)  
**LLM:** Gemma 4 31B via Google AI Studio API  
**Framework:** LangChain (RetrievalQA chain)  
**Frontend:** Gradio (3-tab interface)  
**Runtime:** Google Colab (zero local install needed)

---

## 🚀 Quick Start

### Option 1: Run in Google Colab (Recommended)

1. Open the notebook: [`NyayaMitra.ipynb`](NyayaMitra.ipynb)
2. Click **"Open in Colab"**
3. Add your Google AI Studio API key to Colab Secrets as `GEMINI_API_KEY`
4. Run all cells — the Gradio public URL will appear at the bottom
5. Open the URL and start asking legal questions

### Option 2: Clone and Run Locally

```bash
git clone https://github.com/abhishek220205-hash/NyayaMitra.git
cd NyayaMitra
pip install -r requirements.txt
# Add your API key to .env: GEMINI_API_KEY=your_key_here
jupyter notebook NyayaMitra.ipynb
```

---

## 📋 Requirements

```
langchain
langchain-community
langchain-google-genai
chromadb
sentence-transformers
gradio
pypdf
python-dotenv
pillow==10.4.0
```

---

## 🧪 Example Queries

**Ask Your Rights:**
> *"My employer hasn't paid me for 2 months. What does Indian law say?"*  
> → NyayaMitra cites Code on Wages 2019, Section 17 — explains payment deadlines and remedies

**Document Analyzer:**
> *[Upload a rental agreement]*  
> → Flags one-sided clauses, explains tenant rights under Transfer of Property Act 1882

**Draft a Letter:**
> *"I bought a defective phone. The company is ignoring my complaint."*  
> → Generates a formal legal notice citing Consumer Protection Act 2019, Section 35

---

## 🎯 Hackathon Details

- **Event:** AMD Developer Hackathon ACT II — powered by lablab.ai
- **Track:** Unicorn Track ($10,000 prize pool) + Gemma 4 Bonus Challenge
- **Team:** NyayaMitra (solo — Abhishek)
- **Deadline:** July 11, 2026

### Why This Qualifies for the Gemma 4 Bonus Challenge
NyayaMitra is built **entirely on Gemma 4 31B** (via Google AI Studio API) as its core reasoning engine. The model handles document analysis, legal Q&A, and letter generation — three distinct, multi-step legal reasoning tasks requiring the long-context and instruction-following capabilities that Gemma 4 uniquely provides.

---

## 📁 Repository Structure

```
NyayaMitra/
├── NyayaMitra.ipynb          # Main Colab notebook (full pipeline)
├── requirements.txt          # Python dependencies
├── README.md                 # This file
├── LICENSE                   # MIT License
└── legal_docs/               # Source legal PDFs (3 Indian statutes)
    ├── transfer_of_property_act_1882.pdf
    ├── consumer_protection_act_2019.pdf
    └── code_on_wages_2019.pdf
```

---

## 🔑 Environment Variables

| Variable | Description |
|---|---|
| `GEMINI_API_KEY` | Google AI Studio API key (for Gemma 4 31B access) |

In Colab: add via **Secrets** (🔑 icon in left sidebar).  
Locally: create a `.env` file in the project root.

---

## 🛣️ Roadmap

- [ ] Add Hindi language support (translate queries + answers)
- [ ] Expand knowledge base: IPC, RTI Act, Labour Codes
- [ ] WhatsApp / SMS interface for feature-phone users
- [ ] Deploy as a persistent web app (Hugging Face Spaces or Render)
- [ ] Add voice input for illiterate users

---

## 👤 About

Built by **Abhishek** — engineering student, Delhi, India.  
Submitted solo for AMD Developer Hackathon ACT II (lablab.ai), July 2026.

*This project is built for the 500 million Indians who need legal help but can't access it.*

---

## ⚠️ Disclaimer

NyayaMitra is an AI assistant for informational purposes only. It is **not a substitute for professional legal advice**. Always consult a qualified lawyer for your specific situation.

---

## 📄 License

MIT License — see [LICENSE](LICENSE) for details.
