<div align="center">

<!-- Animated Header -->
<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:1D9E75,100:185FA5&height=180&section=header&text=Ayesha%20Amreen&fontSize=42&fontColor=ffffff&fontAlignY=38&desc=Full%20Stack%20Developer%20%7C%20ML%20Engineer%20%7C%20Data%20Analyst&descAlignY=58&descColor=D3D1C7" />

</div>

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Anchala%20Amreen-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/anchala-amreen/)
[![Email](https://img.shields.io/badge/Email-Contact%20Me-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:ayesha@email.com)
[![GitHub followers](https://img.shields.io/github/followers/AyeshaAmreen?label=Follow&style=for-the-badge&color=1D9E75)](https://github.com/)

</div>

---

## 👩‍💻 About Me

> *"Building intelligent systems at the intersection of Full Stack Development, Machine Learning, and Data Analytics."*

I'm a **Full Stack Developer & ML Engineer** from **Vijayawada, Andhra Pradesh**, passionate about crafting end-to-end intelligent solutions — from clean, responsive frontends to robust ML-powered backends. I hold an **MCA from JNTU Anantapur** (CGPA: 8.0) and a strong foundation in Mathematics, Statistics, and Computer Science.

- 🔭 Currently building: **AI-powered enterprise IT tools** using RAG, LangChain & Groq LLM
- 🌱 Exploring: **Agentic AI workflows**, **LLM fine-tuning**, and **real-time ML pipelines**
- 🎯 Focus areas: Full Stack (MERN), Machine Learning, Predictive Analytics
- 🏅 Certified in Web Development — **SkillVertex** & **Coding Shuttle**

---

## 🛠️ Tech Stack

### 💻 Frontend
![React](https://img.shields.io/badge/React.js-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)

### ⚙️ Backend
![Django](https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white)
![DRF](https://img.shields.io/badge/Django_REST-ff1709?style=flat-square&logo=django&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=node.js&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)

### 🤖 AI / ML
![Scikit-learn](https://img.shields.io/badge/Scikit--Learn-F7931E?style=flat-square&logo=scikit-learn&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![HuggingFace](https://img.shields.io/badge/HuggingFace-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![FAISS](https://img.shields.io/badge/FAISS-4B8BBE?style=flat-square&logo=meta&logoColor=white)

### 🗄️ Databases & Tools
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![ServiceNow](https://img.shields.io/badge/ServiceNow-009BDE?style=flat-square&logo=servicenow&logoColor=white)

---

## 🚀 Featured Projects

### 🔌 AI-Based Network Monitoring & Incident Management System
> **Django · DRF · Python · Machine Learning · React.js · ServiceNow API · Prometheus**

An AI-driven system that monitors SD-WAN routers and analyzes real-time telemetry data to detect and resolve network incidents autonomously.

**Key Highlights:**
- 📡 Ingests and processes real-time telemetry (logs & metrics) via Django REST APIs
- 🧠 ML-powered **root cause detection** using rule-based logic and anomaly detection models
- 🎫 Auto-generates **ServiceNow incident tickets** on anomaly detection
- 🔍 Intelligent agent workflows analyzing **24h / 7-day** network data windows
- ⚡ Scalable architecture handling **continuous data streams** and real-time alerts

```
Real-time Metrics (Prometheus)
       ↓
Django REST API (Ingestion Layer)
       ↓
ML Anomaly Detection Engine
       ↓
Root Cause Analysis Module
       ↓
ServiceNow ITSM (Auto Ticket Generation)  ←→  React.js Dashboard
```

---

### 🤖 RAG ChatBot — IT Infrastructure Assistant
> **LangChain · HuggingFace Embeddings · FAISS · Groq LLM (LLaMA 3.1 8B) · Streamlit**

A **Retrieval-Augmented Generation** chatbot purpose-built for enterprise IT environments — hallucination-resistant, document-grounded, and fully private.

> *"Think of it like giving an AI your company's internal manuals — it only answers from those, nothing else."*

**Key Highlights:**
- 📄 Processes IT infrastructure PDFs (runbooks, server guides, network docs)
- 🧩 Smart chunking via `RecursiveCharacterTextSplitter` (300 chars / 50 overlap)
- 🔢 `all-MiniLM-L6-v2` HuggingFace embeddings stored in **FAISS vector DB** (incremental, only new files processed)
- 🎯 Score-filtered retrieval: top 10 chunks filtered by cosine score ≤ 1.2
- ❌ Honest "I don't know" responses when answer is outside the documents — **zero hallucinations**

```
Your PDFs
    ↓ PyPDFLoader
Text Chunker (RecursiveCharacterTextSplitter)
    ↓
HuggingFace Embeddings (all-MiniLM-L6-v2)
    ↓
FAISS Vector Store (local, incremental)
    ↓
User Question → Similarity Search (top 10, score ≤ 1.2)
    ↓
Context + Question → Groq LLM (LLaMA 3.1 8B Instant)
    ↓
Streamlit UI Answer
```

---

## 📊 GitHub Stats

<div align="center">

![Ayesha's GitHub stats](https://github-readme-stats.vercel.app/api?username=AyeshaAmreen&show_icons=true&theme=algolia&hide_border=true&count_private=true)

![Top Langs](https://github-readme-stats.vercel.app/api/top-langs/?username=AyeshaAmreen&layout=compact&theme=algolia&hide_border=true)

![GitHub Streak](https://streak-stats.demolab.com?user=AyeshaAmreen&theme=algolia&hide_border=true)

</div>

---

## 🎓 Education

| Degree | Institution | Year | Grade |
|--------|------------|------|-------|
| **MCA** – Computer & Information Sciences | JNTU Anantapur | 2022 – 2024 | 8.0 CGPA |
| **B.Sc.** – Maths, Statistics & CS | Yogi Vemana University, Kadapa | 2019 – 2022 | 8.0 CGPA |

---

## 🏆 Certifications & Training

| Certificate | Organization | Duration |
|------------|-------------|----------|
| 🌐 Web Development | SkillVertex (Apprenticeship) | Dec 2022 – Jan 2023 |
| 🖥️ Full-Stack Web Dev (MERN Stack) | Coding Shuttle | Oct 2022 – Jan 2023 |

---

## 💡 Core Competencies

```
Full Stack Development     ████████████████░░   85%
Machine Learning           ███████████████░░░   78%
Data Analytics             ██████████████░░░░   74%
RAG / LLM Engineering      █████████████░░░░░   70%
System Design              █████████████░░░░░   68%
```

---

## 📫 Let's Connect!

<div align="center">

I'm open to **collaborations**, **freelance projects**, and **full-time opportunities** in Full Stack Development, ML Engineering, or AI/LLM solutions.

[![LinkedIn](https://img.shields.io/badge/-Let's%20Connect%20on%20LinkedIn-0A66C2?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/anchala-amreen/)

</div>

---

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:185FA5,100:1D9E75&height=100&section=footer" />
</div>
