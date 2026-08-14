# Hi, I'm Ayush 👋

Final-year CS student at VIT Vellore with hands-on experience building AI-integrated applications — RAG pipelines, LangGraph agents, NLP systems, and full-stack apps backed by SQL databases. Oracle Java certified, targeting SDE roles with strong DSA fundamentals and practical backend development experience.

📫 [LinkedIn](https://linkedin.com/in/saraf-ayush) · 🌐 [Portfolio](https://github.com/wizardofvoid/Portfolio) · 🧩 [LeetCode](https://leetcode.com/wizardofvoid)

---

## 💼 Experience

**AI Intern — La Net Team Software Solution Pvt Ltd.** *(May–Jun 2026)*
Architected a RAG-based chatbot from scratch with LangChain and LangGraph — full retrieval pipeline (Gemini API embeddings → Pinecone vector search → Ollama local LLM inference) over 50+ internal company documents. Designed the end-to-end ingestion and query pipeline for accurate Q&A with no external data exposure.

**AI/ML Intern — SentiAid, Bengaluru** *(May–Jul 2025)*
Cleaned and pre-processed a 4,292-video Indian Sign Language dataset (AI4Bharat) using key point detection and pose-based animation; applied Pandas, Scikit-learn, and Regex to align ASR glosses and improve training data quality.

---

## 🚀 Featured Projects

### 🔍 LangChain RAG Document Q&A System
Full-stack Streamlit + Python app integrating 4 AI APIs (Gemini Vision, Gemini Embeddings, Groq LLM, FAISS) — upload PDFs and query them conversationally.
- Cut embedding generation time **~10x** with parallel `ThreadPoolExecutor` (8 workers)
- Incremental PDF-timestamp caching — unchanged files re-index in under 5 sec

### 🧠 Neuronote
LangGraph agent with a 7-node pipeline that processes 200+ Obsidian vault notes and auto-generates `[[wiki-links]]` and `#tags`, with Groq and Gemini as swappable LLM backends.
- Concurrent LLM calls via `asyncio.gather`
- MD5 hash-based change detection — zero redundant LLM calls on re-run

### 📄 Resume Feedback System
Explainable hiring-assist platform (Streamlit + SQLite) that parses resumes, matches skills against job descriptions, and generates AI feedback via the Gemini API with persistent evaluation history.
- Weighted ATS scoring: TF-IDF (1,000 features) + cosine similarity — ~70% skill match, ~30% section completeness
- 1–100% explainability scores with skill-gap visualizations

### 🎓 Student Performance Predictor
RandomForestClassifier on quiz/midterm/assignment data for pass/fail prediction.
- **94.5% accuracy**
- Meta's LLaMA converts model outputs into personalized, natural-language feedback reports

---

## 🛠️ Skills

**Languages:** Python, Java, C/C++, JavaScript, TypeScript, SQL
**Frameworks & Libraries:** LangChain, LangGraph, Scikit-learn, NumPy, Pandas, Matplotlib, Seaborn, Streamlit, NLTK, Pydantic
**Databases:** PostgreSQL, SQLite, FAISS, Pinecone
**Platforms & Tools:** Git, GitHub, VS Code, Cursor, Jupyter, REST APIs
**Core CS:** OOP, Operating Systems, DSA, System Design Fundamentals

---

## 📜 Certifications
- Oracle Certified Foundations Associate, Java (1Z0-811) — Oracle University
- AWS Certified Solutions Architect – Associate (SAA-C03) — *in progress*
