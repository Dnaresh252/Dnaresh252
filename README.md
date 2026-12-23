<h1 align="center">Hi, I'm Naresh 👋</h1>
<h3 align="center">Applied AI Engineer · I build LLM, RAG and computer-vision systems and ship them to real users</h3>

<p align="center">
  📍 Hyderabad, India &nbsp;·&nbsp; 🌍 Remote, overlapping US/EU hours &nbsp;·&nbsp; 🚀 Built <a href="https://picokay.com">PicOkay</a>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/naresh-ai-ml/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:dantinanaresh7432@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
  <a href="https://picokay.com"><img src="https://img.shields.io/badge/PicOkay-Live%20Product-111827?style=for-the-badge&logo=googlechrome&logoColor=white" alt="PicOkay"/></a>
</p>

---

## ⚡ At a glance

| | |
|---|---|
| 🔎 **Production RAG** | AI assistant over **200,000+** bank-auction property listings · Qdrant + OpenAI with metadata-filtered retrieval |
| 🎯 **ML in production** | Premium-property classifier at **87%** accuracy · multi-class BHK-type model at **81%** |
| ⚡ **27x faster pipeline** | Image classifier trained on **13,000** newspaper pages (**97%** accuracy) cut processing from **20 min to 45 s** per PDF |
| 🔧 **Open source** | Merged fixes in **TensorPass AI Connect** (LLM SDK), **Dreamshift** (AI agents platform) and **StaysUp AgentBus** (Go gateway for coding agents) |
| 📸 **Solo-built SaaS** | **PicOkay**: **215** official photo rules researched from **354** government and exam sources |
| 🌎 **Remote delivery** | **4.9/5** freelance engineer for startup clients in the US and the Bahamas, with repeat business |

---

## 🛠️ What I work on

- 🏢 **AI/ML Engineer Intern (GenAI) @ [Hecta PropTech](https://hecta.co)**: RAG assistant, property classifiers, and the pipeline that turns daily newspaper auction notices into structured listings, all shipped to production through REST APIs.
- 📸 **[PicOkay](https://picokay.com)** (project): a computer-vision SaaS that turns any phone photo into an accepted passport, visa, ID or exam photo.
- 🏌️ **Freelance (May–Sep 2026)**: backend and AI pipelines for an AI golf-coaching platform for a US client.

---

## 🔧 Open source

I find, report and fix real bugs in open-source AI projects. Every fix ships with a test that fails before the change and passes after it.

- **[TensorPass AI Connect](https://github.com/tensorpass/aiconnect)** (TypeScript LLM SDK): [PR #35](https://github.com/tensorpass/aiconnect/pull/35), merged. Tool-call arguments that were valid JSON but not an object (`null`, arrays, numbers) now return a 400 instead of reaching the tool loop.
- **[Dreamshift](https://github.com/dreamshiftdev/dreamshift)** (background AI agents platform): [PR #6256](https://github.com/dreamshiftdev/dreamshift/pull/6256), merged by the co-founder. Fixed ids that dropped the Azerbaijani schwa (*Aliyev* became *liyev*).
- **[StaysUp AgentBus](https://github.com/StaysUp/agentbus)** (Go gateway for coding agents): [PR #630](https://github.com/StaysUp/agentbus/pull/630), merged. Found and fixed three API routes whose 500 reply was missing from the OpenAPI document; passed the full gate on Linux and macOS.

## 🌟 Featured work

### 📸 [PicOkay](https://picokay.com) · Built solo
Computer-vision SaaS for passport, visa, ID and exam photos. Built alone, from rules research to payments.
- Rules engine covering **215 official rules**: 154 passports, 20 visas, 8 ID documents, 24 exams, 9 marketplaces
- Image pipeline: auto-crop, face alignment, background replacement only where the official rule allows edits, export at exact pixel and KB targets
- Live on-phone photo coach, signed **QR-verifiable proof reports**, country-based pricing and checkout
- `Next.js` · `TypeScript` · `Computer Vision` · `Image Processing`

### 🔎 RAG Assistant @ Hecta PropTech *(company work, private)*
- Semantic search and Q&A over **200K+ property listings**
- Embeddings in **Qdrant**, retrieval with metadata filters (location, budget, property type), grounded answers with **OpenAI GPT**
- Shipped alongside two production classifiers (**87%** and **81%** accuracy)
- `Python` · `Qdrant` · `OpenAI` · `scikit-learn` · `FastAPI`

### 🏌️ [Golf Swing AI Platform · Backend](https://github.com/Dnaresh252/golf-swing-backend)
Production REST API for an AI golf-instruction platform: users upload swing videos, get pose analysis and coach feedback in real time.
- Async **FastAPI** + **SQLAlchemy 2.0** on **PostgreSQL**, Alembic migrations
- **Celery + Redis** task pipelines for video processing, **MediaPipe** pose extraction
- **WebSockets** for live status, JWT auth, Backblaze B2 storage, SendGrid emails, YouTube and TikTok publishing
- `Python` · `FastAPI` · `Celery` · `Redis` · `PostgreSQL` · `MediaPipe` · `Docker`

### 🧹 [DataClean AI](https://github.com/Dnaresh252/dataclean-ai)
AI-powered Excel data-cleaning SaaS platform.
- `Python` · `Pandas` · `Machine Learning`

---

## 🧠 Tech stack

**AI / ML**
<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white"/>
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white"/>
  <img src="https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black"/>
  <img src="https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white"/>
  <img src="https://img.shields.io/badge/Claude-D97757?style=flat-square&logo=anthropic&logoColor=white"/>
  <img src="https://img.shields.io/badge/Qdrant-DC244C?style=flat-square&logoColor=white"/>
  <img src="https://img.shields.io/badge/MediaPipe-0097A7?style=flat-square&logo=google&logoColor=white"/>
</p>

**Backend & Data**
<p>
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white"/>
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white"/>
  <img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white"/>
  <img src="https://img.shields.io/badge/Celery-37814A?style=flat-square&logo=celery&logoColor=white"/>
  <img src="https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white"/>
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white"/>
  <img src="https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white"/>
</p>

**Product**
<p>
  <img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white"/>
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white"/>
  <img src="https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black"/>
</p>

---

## 🧩 How I work

- **Ship, then measure.** Every model or LLM feature gets an evaluation before and after it goes live.
- **Own it end to end.** Data → model → API → product → users. No hand-offs needed.
- **Fundamentals first.** Transformers (self-attention, positional encodings, encoder vs decoder), embeddings, LoRA fine-tuning, retrieval design.
- **Remote-native.** Async, written communication, and overlap with US/EU hours.

---

## 🏆 Recognition

- 🥇 **Top 8 National Finalist**, Startup Mahakumbh 2025 (100+ teams)
- 🏅 **1st Place**, College Project Expo 2024 (120+ projects)
- 💻 200+ LeetCode problems · 5★ HackerRank

---

<p align="center">
  <b>Want to talk AI, RAG or ML systems?</b> Reach me at <a href="mailto:dantinanaresh7432@gmail.com">dantinanaresh7432@gmail.com</a>
</p>
