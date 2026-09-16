<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=32&duration=3000&pause=1000&color=6C63FF&center=true&vCenter=true&width=650&lines=Hi+there%2C+I'm+Pushkar+%F0%9F%91%8B;I+build+AI+systems+that+ship;Agents+%7C+LLM+Infra+%7C+Full-Stack+SaaS;Research-grade+ML+%E2%86%92+Production-grade+code" alt="Typing SVG" />

<br/>

![Profile Views](https://komarev.com/ghpvc/?username=PushkarPrabhath27&color=6c63ff&style=flat-square&label=Profile+Views)
[![GitHub followers](https://img.shields.io/github/followers/PushkarPrabhath27?label=Follow&style=flat-square&color=6c63ff)](https://github.com/PushkarPrabhath27)
![GitHub Pro](https://img.shields.io/badge/GitHub-Pro-6c63ff?style=flat-square&logo=github)

</div>

<br/>

## 👨‍💻 About Me

I'm **Pushkar Prabhath Rayana** — an engineer who works across the full stack of modern AI: from **fine-tuning and benchmarking language models** at the research level, to shipping **production SaaS platforms** with real architecture (multi-tenancy, Redis pub/sub, Kubernetes manifests), to building **autonomous agents** that plan, act, and recover from failure on their own.

I don't just prototype ideas — I ship them with the documentation, testing, licensing, and CI/CD that real engineering teams expect. Every flagship repo below carries `CONTRIBUTING.md`, `SECURITY.md`, `CODE_OF_CONDUCT.md`, Docker/K8s configs, and architecture diagrams, because a project isn't finished when it works — it's finished when someone else can understand, run, and extend it.

```txt
const pushkar = {
  focus: ["LLM Infrastructure", "Agentic Systems", "Healthcare AI", "Applied NLP Research"],
  currentlyBuilding: "SmartRoute — a local-first, adaptive LLM router",
  currentlyExploring: "Multi-agent orchestration & retrieval-augmented reasoning",
  philosophy: "Ship it production-shaped, or don't ship it",
};
```

<br/>

## 🚀 Flagship Projects

> A curated walkthrough of the most substantial, deeply-documented work in my repositories — not just a list, but the story of what each one does and why it exists.

### 🧭 [SmartRoute](https://github.com/PushkarPrabhath27/SmartLLMRouter) — Adaptive LLM Routing, Local-First
A Python library — not a gateway, not a proxy — that you `pip install` and `import`. It classifies incoming prompts with a **9-feature heuristic classifier** (no embeddings, no network calls), routes them across OpenAI / Anthropic / Groq, and **learns from implicit feedback** using per-project EMA reputation scoring across `(task_type, complexity, model_tier)`. Every decision ships with a human-readable explanation. All learning happens in a local SQLite file — zero telemetry, zero cloud dependency.
`Python` · `MIT` · Active development (Phase-based roadmap, CI configured)

### 🌐 [Ai-Browser-Agent](https://github.com/PushkarPrabhath27/Ai-Browser-Agent) — Autonomous Web Agent
An embeddable AI agent engineered as a **12-package npm workspace monorepo** with enforced architectural boundaries (`dependency-cruiser`), strict TypeScript, ESLint, and Husky pre-push hooks. Built to understand, plan, and execute multi-step browser tasks with **reliable action grounding, verification, and automatic recovery** — with full execution traces for auditability.
`TypeScript` · `MIT` · Monorepo architecture

### 🩸 [RaktaSetu NOOR](https://github.com/PushkarPrabhath27/AiForGood) — AI for Thalassemia Care
Built for the AI-for-Good Hackathon, this is a genuinely clever piece of applied ML: **Facebook Prophet** forecasts each patient's hemoglobin decay curve to predict transfusion dates *weeks in advance*, while **CUSUM anomaly detection** flags early signs of alloimmunization. On the logistics side, **Google OR-Tools** powers a city-wide blood bank inventory grid with expiry-aware matching. Deployed via AWS Amplify + ECR with a working CI pipeline.
`Python` · `Next.js 14` · `FastAPI` · Prophet · OR-Tools · Deployed

### 🏥 [MediGuard](https://github.com/PushkarPrabhath27/MediGaurd) — Predictive Maintenance SaaS
A multi-tenant healthcare platform that predicts **medical equipment failure before it happens**. Full production shape: Go + Chi backend, Next.js 16 + React 19 frontend, PostgreSQL, Redis, Docker Compose *and* Kubernetes manifests, plus a demo video and seeded demo tenant for instant evaluation.
`Go` · `Next.js` · `PostgreSQL` · `Redis` · `Kubernetes`

### 🏨 [MediFlow](https://github.com/PushkarPrabhath27/MediFlow) — Real-Time Hospital Asset Sharing
Solves equipment hoarding in hospitals with **live availability boards** and a structured inter-department sharing workflow. Redis-backed WebSockets keep every department in sync in real time; JWT auth and `tenant_id`-scoped isolation make it safe for multi-hospital deployments.
`Go 1.23` · `Next.js 15` · `PostgreSQL 16` · `Redis 7`

### 🧬 [Research Model — GriceBench](https://github.com/PushkarPrabhath27/Research-Model) — Published NLP Research
My most research-heavy project: a **detect → repair → generate** pipeline that operationalizes Paul Grice's Maxims of Cooperative Conversation for dialogue systems. Fine-tuned **DeBERTa-v3** for violation detection (0.955 macro F1), **T5** for repair, and **DPO** for generation — achieving a **95.0% cooperative response rate**, beating Mistral-7B-Instruct (89.1%) and GPT-2 baseline (83.8%). Three model checkpoints are published on Hugging Face with full model cards, environmental-impact reporting, and quick-start code.
`Python` · DeBERTa-v3 · T5 · DPO/LoRA · [🤗 Models on Hugging Face](https://huggingface.co/Pushkar27)

### 🔬 [Research Cross-Pollination Engine](https://github.com/PushkarPrabhath27/ResearchCrossPollinationEngine) — Multi-Agent Discovery
An agentic RAG platform designed to find breakthrough ideas by connecting techniques across *unrelated* scientific fields. A **4-agent LangChain swarm** (Domain Specialist, Cross-Domain Explorer, Methodology Translator, Scientific Critic) works over a Chroma vector store of scientific abstracts, scoring hypotheses on a custom **Novelty–Feasibility–Impact** formula.
`Python` · `LangChain` · `ChromaDB` · `Apache 2.0`

### 🧫 [MechVUS-Agentic-ACMG](https://github.com/PushkarPrabhath27/MechVUS-Agentic-ACMG) — Agentic Genomics
An autonomous pipeline for resolving genetic **Variants of Uncertain Significance (VUS)** — combining mechanistic modeling, **Monte Carlo uncertainty simulation**, and LLM-driven ACMG classification for clinical genetics workflows.
`Python` · Monte Carlo simulation · LLM classification

### 💎 [NFT_TrustScore](https://github.com/PushkarPrabhath27/NFT_TrustScore) — Web3 Trust & Fraud Analytics
An AI-powered dashboard for NFT smart contract analysis: trust scoring, risk analysis, live price/market data, and automated fraud detection, wrapped in a polished React + MUI interface backed by Ethers.js and OpenSea/Alchemy APIs.
`JavaScript` · `React` · `Node.js/Express` · `Ethers.js`

### 🗣️ [LaymanSQL](https://github.com/PushkarPrabhath27/LaymanSQL) — Natural Language → SQL
A no-code Flask tool that converts plain-English queries into database operations using NLTK — with multi-language support (English, Hindi, Bengali) so non-technical users can query data without ever touching SQL.
`Python` · `Flask` · `NLTK`

<br/>

## 🗂️ More Projects Worth a Look

<details>
<summary><strong>Click to expand the full build log →</strong></summary>

<br/>

| Project | What it does | Stack |
|---|---|---|
| [**ai-engineering-from-scratch**](https://github.com/PushkarPrabhath27/ai-engineering-from-scratch) | Personal deep-dive rebuilding AI/ML fundamentals from first principles | Python |
| [**Secure-Chatroom**](https://github.com/PushkarPrabhath27/Secure-Chatroom) | Encrypted real-time chat application | Python |
| [**BI-Pipeline-with-Anomaly-Detection**](https://github.com/PushkarPrabhath27/BI-Pipeline-with-Anomaly-Detection) | End-to-end ETL pipeline: ingestion → validation → outlier detection (Z-score/Isolation Forest) → warehouse schema | Python |
| [**OOID_OpsIntelligence**](https://github.com/PushkarPrabhath27/OOID_OpsIntelligence) | ETL pipeline modeling oilfield production data (star schema) with Power BI/Streamlit KPI dashboards | Python, PostgreSQL |
| [**earthquake-rescue-env**](https://github.com/PushkarPrabhath27/earthquake-rescue-env) | Reinforcement-learning simulation: drone + ground rover coordinating post-earthquake victim rescue | Python |
| [**EduSynth**](https://github.com/PushkarPrabhath27/EduSynth) | Enterprise-grade autonomous media synthesis platform for educational content generation | Python |
| [**AmazonProduct-Categorization-NLP**](https://github.com/PushkarPrabhath27/AmazonProduct-Categorization-Using-NLP-and-Transformer-Models) | Transformer-based text classification system for automatic e-commerce product categorization | Python/NLP |
| [**ImageAnalysis (FrameAnalysis)**](https://github.com/PushkarPrabhath27/ImageAnalysis) | Custom CNN (PyTorch) + annotation interface for high-accuracy binary image segmentation | Python, PyTorch |
| [**AnovaAnalysis**](https://github.com/PushkarPrabhath27/AnovaAnalysis) | Flask app for ANOVA and statistical analysis with automated variable detection & visualization | Python, Flask |
| [**NFT-TrueMarketPriceAL**](https://github.com/PushkarPrabhath27/NFT-TrueMarketPriceAL) | Seller trust evaluation + dynamic price prediction system | TypeScript |
| [**WEB-for-ALL**](https://github.com/PushkarPrabhath27/WEB-for-ALL) | Real-time accessibility engine: converts text/speech/image/video into accessible formats using CV + NLP + audio processing | JavaScript |
| [**AV.SC.U4CSE23135**](https://github.com/PushkarPrabhath27/AV.SC.U4CSE23135) | Full-stack implementation across all project stages (coursework) | TypeScript |
| [**Pushkar_Portfolio / Portfolio**](https://github.com/PushkarPrabhath27/Pushkar_Portfolio) | Personal portfolio website(s) | TypeScript |
| [**Metamorphack**](https://github.com/PushkarPrabhath27/Metamorphack) | Hackathon project | — |
| [**sql_interpreter / sqlhelper / bugsss**](https://github.com/PushkarPrabhath27/sqlhelper) | Early scratch projects from my NL→SQL learning journey — the seeds that grew into LaymanSQL | Python |

</details>

<br/>

## 🛠️ Tech Stack

<div align="center">

**Languages**
<br/>
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Go](https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white)

**AI / ML**
<br/>
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![HuggingFace](https://img.shields.io/badge/🤗%20Hugging%20Face-FFD21E?style=for-the-badge)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI%20API-412991?style=for-the-badge&logo=openai&logoColor=white)

**Frameworks & Frontend**
<br/>
![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=next.js&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-005571?style=for-the-badge&logo=fastapi)

**Data & Infra**
<br/>
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)

</div>

<br/>

## 📊 GitHub Stats

<div align="center">

<img height="165" src="https://github-readme-stats.vercel.app/api?username=PushkarPrabhath27&show_icons=true&theme=tokyonight&hide_border=true&count_private=true&cache_seconds=1800" alt="GitHub Stats" />
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=PushkarPrabhath27&layout=compact&theme=tokyonight&hide_border=true&cache_seconds=1800" alt="Top Languages" />

<br/>

<img src="https://streak-stats.demolab.com/?user=PushkarPrabhath27&theme=tokyonight&hide_border=true" alt="GitHub Streak" />

<br/>

<img src="https://github-readme-activity-graph.vercel.app/graph?username=PushkarPrabhath27&theme=tokyo-night&hide_border=true" width="100%" alt="Contribution Graph" />

</div>

> 💡 These cards are served by free community tools (`github-readme-stats`, `streak-stats.demolab.com`). They occasionally rate-limit and show a broken-image icon for a few minutes — refreshing the page almost always fixes it. If a card stays broken for you specifically, it's usually because it hasn't cached your username yet on first load; give it one refresh.

<br/>

## 🏆 Achievements

<div align="center">

<img src="https://github.githubassets.com/assets/pull-shark-default-498c279a747d.png" width="80" alt="Pull Shark" title="Pull Shark"/>

</div>

<br/>

## 📫 Let's Connect

<div align="center">

[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:pushkarprabhatharayana@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/pushkar-prabhath/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/PushkarPrabhath27)
[![Hugging Face](https://img.shields.io/badge/🤗%20Hugging%20Face-Pushkar27-FFD21E?style=for-the-badge)](https://huggingface.co/Pushkar27)

</div>

<br/>

<div align="center">

*"Ship it production-shaped, or don't ship it."* 
</div>
