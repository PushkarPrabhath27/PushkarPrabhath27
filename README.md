<div align="center">

<img src="./assets/hero-banner.svg" alt="Pushkar Prabhath Rayana — AI Systems Engineer" width="100%" />

<br/>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=19&duration=3000&pause=1000&color=818CF8&center=true&vCenter=true&width=720&lines=Research-grade+ML+%E2%86%92+Production-grade+systems;LLM+Infrastructure+%7C+Autonomous+Agents+%7C+Multi-Tenant+SaaS;29+Original+Repositories+%E2%80%A2+3+Published+Hugging+Face+Checkpoints" alt="Typing SVG" />

<br/>

[![Profile Views](https://komarev.com/ghpvc/?username=PushkarPrabhath27&color=6366F1&style=for-the-badge&label=Profile+Views)](https://github.com/PushkarPrabhath27)
[![GitHub Followers](https://img.shields.io/github/followers/PushkarPrabhath27?label=Followers&style=for-the-badge&color=0EA5E9&logo=github)](https://github.com/PushkarPrabhath27)
[![Hugging Face](https://img.shields.io/badge/%F0%9F%A4%97%20Hugging%20Face-Pushkar27-FACC15?style=for-the-badge)](https://huggingface.co/Pushkar27)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/pushkar-prabhath/)
[![Email](https://img.shields.io/badge/Email-Contact-EF4444?style=for-the-badge&logo=gmail&logoColor=white)](mailto:pushkarprabhathrayana@gmail.com)

</div>

---

## 🦅 Bird's-Eye View

<div align="center">
  <img src="./assets/engineering-pillars.svg" alt="Core Engineering Pillars" width="100%" />
</div>

<br/>

I'm **Pushkar Prabhath Rayana** — an AI Systems & Full-Stack Engineer who bridges **applied ML research** and **production-grade software engineering**. I don't ship throwaway notebooks: my flagship repositories carry enforced monorepo boundaries, multi-tenant database isolation, Kubernetes manifests, CI pipelines, and published model weights.

```ts
const pushkar = {
  focus: ["LLM Infrastructure", "Autonomous Agents", "Applied NLP & Healthcare AI", "Multi-Tenant SaaS"],
  currentlyBuilding: "SmartRoute — local-first adaptive LLM router with EMA reputation scoring",
  publishedModels: "GriceBench (DeBERTa-v3 + T5 + DPO) — 95.0% cooperative response rate on Hugging Face",
  engineeringBar: "Ship it production-shaped (CI, Docker/K8s, architecture docs, strict types), or don't ship it.",
} as const;
```

---

## 🗺️ System & Research Architecture

```mermaid
flowchart LR
    A["🧬 Research & Fine-Tuning<br/>DeBERTa-v3 • T5 • DPO • Prophet • PyTorch"] --> B["⚡ Agentic & LLM Infra<br/>SmartRoute • 12-Pkg Browser Agent • Multi-Agent RAG"]
    B --> C["🏗️ Production Delivery<br/>Go + Chi • Next.js • PostgreSQL • Redis • Kubernetes"]
    C --> D["📊 Real-World Domains<br/>Healthcare SaaS • Thalassemia Care • Clinical Genomics • ETL"]

    style A fill:#1e1b4b,stroke:#6366f1,color:#f8fafc
    style B fill:#0c2d48,stroke:#38bdf8,color:#f8fafc
    style C fill:#2e1065,stroke:#a855f7,color:#f8fafc
    style D fill:#0f172a,stroke:#334155,color:#e2e8f0
```

---

## 🚀 Flagship Systems

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🧭 <a href="https://github.com/PushkarPrabhath27/SmartLLMRouter">SmartRoute</a> <code>Python</code></h3>
      <p><strong>Adaptive LLM Routing, Local-First.</strong> An embeddable Python library (not a proxy) using a <strong>9-feature heuristic classifier</strong> (zero embeddings/network overhead) to route prompts across OpenAI, Anthropic &amp; Groq.</p>
      <ul>
        <li>Per-project <strong>EMA reputation learning</strong> in local SQLite</li>
        <li>Human-readable routing explanations + CI pipeline</li>
      </ul>
      <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" />
      <img src="https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white" />
      <img src="https://img.shields.io/badge/License-MIT-22C55E?style=flat-square" />
    </td>
    <td width="50%" valign="top">
      <h3>🌐 <a href="https://github.com/PushkarPrabhath27/Ai-Browser-Agent">Ai-Browser-Agent</a> <code>TypeScript</code></h3>
      <p><strong>Autonomous Web Agent Monorepo.</strong> Engineered as a <strong>12-package npm workspace</strong> with enforced architectural boundaries via <code>dependency-cruiser</code>, strict TypeScript, ESLint, and Husky.</p>
      <ul>
        <li>Plans &amp; executes multi-step browser workflows</li>
        <li>Reliable action grounding, recovery &amp; full audit traces</li>
      </ul>
      <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" />
      <img src="https://img.shields.io/badge/Monorepo-12_Packages-6366F1?style=flat-square" />
      <img src="https://img.shields.io/badge/License-MIT-22C55E?style=flat-square" />
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🧬 <a href="https://github.com/PushkarPrabhath27/Research-Model">GriceBench</a> <code>NLP Research</code></h3>
      <p><strong>Detect → Repair → Generate Dialogue Pipeline.</strong> Operationalizes Grice's Maxims using fine-tuned <strong>DeBERTa-v3</strong> (0.955 macro F1), <strong>T5</strong> repair, and <strong>DPO</strong> generation.</p>
      <ul>
        <li><strong>95.0% cooperative rate</strong> (beats Mistral-7B at 89.1%)</li>
        <li><a href="https://huggingface.co/Pushkar27">3 checkpoints published on Hugging Face</a></li>
      </ul>
      <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" />
      <img src="https://img.shields.io/badge/DPO_%2F_LoRA-FACC15?style=flat-square&logo=huggingface&logoColor=black" />
      <img src="https://img.shields.io/badge/F1-0.955-38BDF8?style=flat-square" />
    </td>
    <td width="50%" valign="top">
      <h3>🩸 <a href="https://github.com/PushkarPrabhath27/AiForGood">RaktaSetu NOOR</a> <code>Healthcare AI</code></h3>
      <p><strong>AI for Thalassemia Care (AI-for-Good).</strong> Uses <strong>Prophet</strong> to forecast patient hemoglobin decay weeks ahead and <strong>CUSUM</strong> to flag early alloimmunization.</p>
      <ul>
        <li><strong>Google OR-Tools</strong> expiry-aware blood bank grid</li>
        <li>Deployed via AWS Amplify + ECR with CI</li>
      </ul>
      <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" />
      <img src="https://img.shields.io/badge/Next.js_14-000000?style=flat-square&logo=next.js&logoColor=white" />
      <img src="https://img.shields.io/badge/AWS-Amplify_%2B_ECR-FF9900?style=flat-square&logo=amazonaws&logoColor=white" />
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🏥 <a href="https://github.com/PushkarPrabhath27/MediGaurd">MediGuard</a> <code>Go + K8s SaaS</code></h3>
      <p><strong>Predictive Medical Equipment Maintenance.</strong> Multi-tenant healthcare SaaS predicting equipment failures before downtime occurs.</p>
      <ul>
        <li>Go + Chi backend, Next.js 16 + React 19 frontend</li>
        <li>PostgreSQL, Redis, Docker Compose &amp; <strong>Kubernetes manifests</strong></li>
      </ul>
      <img src="https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white" />
      <img src="https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white" />
      <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" />
    </td>
    <td width="50%" valign="top">
      <h3>🏨 <a href="https://github.com/PushkarPrabhath27/MediFlow">MediFlow</a> <code>Real-Time SaaS</code></h3>
      <p><strong>Hospital Asset Sharing Platform.</strong> Eliminates equipment hoarding with live availability boards and structured inter-department workflows.</p>
      <ul>
        <li><strong>Redis-backed WebSockets</strong> for real-time sync</li>
        <li>JWT auth + strict <code>tenant_id</code> multi-hospital isolation</li>
      </ul>
      <img src="https://img.shields.io/badge/Go_1.23-00ADD8?style=flat-square&logo=go&logoColor=white" />
      <img src="https://img.shields.io/badge/Redis_7-DC382D?style=flat-square&logo=redis&logoColor=white" />
      <img src="https://img.shields.io/badge/Next.js_15-000000?style=flat-square&logo=next.js&logoColor=white" />
    </td>
  </tr>
</table>

<details>
<summary><strong>🔬 More Notable Systems (4 Additional Flagship Builds) →</strong></summary>

<br/>

| System | Architecture & Highlights | Stack |
|---|---|---|
| [**Research Cross-Pollination Engine**](https://github.com/PushkarPrabhath27/ResearchCrossPollinationEngine) | 4-agent LangChain swarm over ChromaDB connecting techniques across unrelated scientific fields using a Novelty–Feasibility–Impact scoring formula | `Python` · `LangChain` · `ChromaDB` · `Apache 2.0` |
| [**MechVUS-Agentic-ACMG**](https://github.com/PushkarPrabhath27/MechVUS-Agentic-ACMG) | Autonomous clinical genomics pipeline resolving Variants of Uncertain Significance (VUS) via Monte Carlo simulation + LLM ACMG classification | `Python` · `Monte Carlo` · `LLM` |
| [**NFT_TrustScore**](https://github.com/PushkarPrabhath27/NFT_TrustScore) | Smart contract trust scoring, risk analytics & automated fraud detection dashboard powered by Ethers.js and OpenSea/Alchemy APIs | `React` · `Node/Express` · `Ethers.js` |
| [**LaymanSQL**](https://github.com/PushkarPrabhath27/LaymanSQL) | No-code natural-language-to-SQL engine with multi-language support (English, Hindi, Bengali) using NLTK | `Python` · `Flask` · `NLTK` |

</details>

<details>
<summary><strong>🗂️ Full Engineering Build Log (15 Additional Repositories) →</strong></summary>

<br/>

| Category | Project | What It Does | Stack |
|---|---|---|---|
| **AI / ML & RL** | [**ai-engineering-from-scratch**](https://github.com/PushkarPrabhath27/ai-engineering-from-scratch) | Rebuilding core AI/ML architectures and mechanics from first principles | `Python` |
| **AI / ML & RL** | [**earthquake-rescue-env**](https://github.com/PushkarPrabhath27/earthquake-rescue-env) | Multi-agent RL simulation coordinating drone + ground rover post-earthquake rescue | `Python` |
| **AI / ML & RL** | [**EduSynth**](https://github.com/PushkarPrabhath27/EduSynth) | Autonomous media synthesis platform for educational content generation | `Python` |
| **AI / ML & RL** | [**ImageAnalysis (FrameAnalysis)**](https://github.com/PushkarPrabhath27/ImageAnalysis) | Custom PyTorch CNN + annotation interface for binary image segmentation | `Python` · `PyTorch` |
| **AI / ML & RL** | [**AmazonProduct-Categorization**](https://github.com/PushkarPrabhath27/AmazonProduct-Categorization-Using-NLP-and-Transformer-Models) | Transformer-based text classification for e-commerce product categorization | `Python` · `NLP` |
| **AI / ML & RL** | [**WEB-for-ALL**](https://github.com/PushkarPrabhath27/WEB-for-ALL) | Real-time accessibility engine converting text/speech/video via CV + NLP | `JavaScript` |
| **Data & ETL** | [**BI-Pipeline-with-Anomaly-Detection**](https://github.com/PushkarPrabhath27/BI-Pipeline-with-Anomaly-Detection) | End-to-end ETL pipeline with Z-score & Isolation Forest outlier detection | `Python` |
| **Data & ETL** | [**OOID_OpsIntelligence**](https://github.com/PushkarPrabhath27/OOID_OpsIntelligence) | Oilfield production star-schema ETL with Power BI / Streamlit KPI dashboards | `Python` · `PostgreSQL` |
| **Data & ETL** | [**AnovaAnalysis**](https://github.com/PushkarPrabhath27/AnovaAnalysis) | Flask statistical analysis app with automated ANOVA variable detection | `Python` · `Flask` |
| **Full-Stack & Web** | [**Secure-Chatroom**](https://github.com/PushkarPrabhath27/Secure-Chatroom) | Encrypted real-time chatroom application | `Python` |
| **Full-Stack & Web** | [**NFT-TrueMarketPriceAL**](https://github.com/PushkarPrabhath27/NFT-TrueMarketPriceAL) | Seller trust evaluation and dynamic price prediction system | `TypeScript` |
| **Full-Stack & Web** | [**Pushkar_Portfolio**](https://github.com/PushkarPrabhath27/Pushkar_Portfolio) / [**Portfolio**](https://github.com/PushkarPrabhath27/Portfolio) | Personal portfolio web applications | `TypeScript` |
| **Full-Stack & Web** | [**AV.SC.U4CSE23135**](https://github.com/PushkarPrabhath27/AV.SC.U4CSE23135) | Full-stack staged engineering implementation | `TypeScript` |
| **Hackathon / Roots** | [**Metamorphack**](https://github.com/PushkarPrabhath27/Metamorphack) | Hackathon build | `Full-Stack` |
| **Hackathon / Roots** | [**sqlhelper**](https://github.com/PushkarPrabhath27/sqlhelper) / [**sql_interpreter**](https://github.com/PushkarPrabhath27/sql_interpreter) / [**bugsss**](https://github.com/PushkarPrabhath27/bugsss) | Early NL→SQL prototypes that evolved into LaymanSQL | `Python` |

</details>

---

## 🛠️ Tech Stack

<div align="center">

<img src="https://skillicons.dev/icons?i=py,ts,js,go,pytorch,react,nextjs,fastapi,flask,postgres,redis,docker,kubernetes,aws,git,linux&perline=8" alt="Tech Stack Icons" />

<br/><br/>

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![HuggingFace](https://img.shields.io/badge/%F0%9F%A4%97_Hugging_Face-FACC15?style=flat-square&logoColor=black)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=next.js&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)

</div>

---

## 📊 Engineering Footprint & GitHub Activity

<div align="center">

<img src="./assets/language-and-impact.svg" alt="Engineering Footprint & Language Mix" width="100%" />

<br/><br/>

<img src="https://streak-stats.demolab.com/?user=PushkarPrabhath27&theme=tokyonight&hide_border=true&background=0F172A&ring=6366F1&fire=38BDF8&currStreakLabel=93C5FD" alt="GitHub Streak" />

</div>

---

## 🏆 Highlights & Let's Connect

<div align="center">

<img src="https://github.githubassets.com/assets/pull-shark-default-498c279a747d.png" width="72" alt="Pull Shark" title="Pull Shark" />

<br/><br/>

[![Email](https://img.shields.io/badge/Email-pushkarprabhathrayana%40gmail.com-EF4444?style=for-the-badge&logo=gmail&logoColor=white)](mailto:pushkarprabhathrayana@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Pushkar_Prabhath-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/pushkar-prabhath/)
[![Hugging Face](https://img.shields.io/badge/%F0%9F%A4%97%20Hugging%20Face-Pushkar27-FACC15?style=for-the-badge)](https://huggingface.co/Pushkar27)
[![GitHub](https://img.shields.io/badge/GitHub-PushkarPrabhath27-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/PushkarPrabhath27)

<br/>

*"Ship it production-shaped, or don't ship it."*

</div>
