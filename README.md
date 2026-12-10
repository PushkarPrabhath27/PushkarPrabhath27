<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/header-light.svg" />
    <img alt="Pushkar Prabhath Rayana — AI Systems & Infrastructure" src="./assets/header-dark.svg" width="100%" />
  </picture>
</div>

<p align="center">
  <a href="https://github.com/PushkarPrabhath27">GitHub</a> &nbsp;·&nbsp;
  <a href="https://huggingface.co/Pushkar27">Hugging Face</a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/pushkar-prabhath/">LinkedIn</a> &nbsp;·&nbsp;
  <a href="mailto:pushkarprabhathrayana@gmail.com">pushkarprabhathrayana@gmail.com</a>
</p>

<br/>

## Overview

I design and ship end-to-end AI systems—bridging **model fine-tuning and evaluation** with **multi-tenant backend architecture, strict monorepo boundaries, and containerized deployment**. Across 29 original repositories, every flagship project is built to be read, tested, and operated by an engineering team: CI pipelines, Docker/Kubernetes configs, architecture docs, and reproducible benchmarks.

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/architecture-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/architecture-light.svg" />
    <img alt="Engineering Pillars — LLM Infrastructure, Applied ML, Multi-Tenant SaaS" src="./assets/architecture-dark.svg" width="100%" />
  </picture>
</div>

<br/>

## Selected Systems

<table>
  <tr>
    <td width="50%" valign="top">
      <p><strong><a href="https://github.com/PushkarPrabhath27/SmartLLMRouter">SmartRoute</a></strong> &nbsp;·&nbsp; <code>Python</code> <code>SQLite</code> <code>MIT</code></p>
      <p>In-process, local-first adaptive LLM router distributed as a standard Python package rather than a network proxy. Classifies prompts via a <strong>9-feature heuristic</strong> with zero embedding or API overhead and routes across OpenAI, Anthropic, and Groq.</p>
      <p><sub>Learns from implicit feedback using per-project EMA reputation scoring across <code>(task_type, complexity, model_tier)</code>; every decision emits a structured explanation.</sub></p>
    </td>
    <td width="50%" valign="top">
      <p><strong><a href="https://github.com/PushkarPrabhath27/Ai-Browser-Agent">Ai-Browser-Agent</a></strong> &nbsp;·&nbsp; <code>TypeScript</code> <code>Monorepo</code> <code>MIT</code></p>
      <p>Embeddable autonomous web agent architected as a <strong>12-package npm workspace</strong> with enforced module boundaries (<code>dependency-cruiser</code>), strict TypeScript, ESLint, and Husky pre-push gates.</p>
      <p><sub>Plans and executes multi-step browser workflows with deterministic action grounding, verification, automatic failure recovery, and full execution traces.</sub></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <p><strong><a href="https://github.com/PushkarPrabhath27/Research-Model">GriceBench</a></strong> &nbsp;·&nbsp; <code>PyTorch</code> <code>DeBERTa-v3</code> <code>T5</code> <code>DPO</code></p>
      <p>A <strong>detect → repair → generate</strong> pipeline operationalizing Grice's Maxims of Cooperative Conversation. Fine-tunes DeBERTa-v3 for violation detection (<strong>0.955 macro F1</strong>), T5 for repair, and DPO/LoRA for generation.</p>
      <p><sub>Achieves a <strong>95.0% cooperative response rate</strong> (vs. 89.1% Mistral-7B-Instruct). Three model checkpoints are published on <a href="https://huggingface.co/Pushkar27">Hugging Face</a>.</sub></p>
    </td>
    <td width="50%" valign="top">
      <p><strong><a href="https://github.com/PushkarPrabhath27/AiForGood">RaktaSetu NOOR</a></strong> &nbsp;·&nbsp; <code>FastAPI</code> <code>Next.js 14</code> <code>Prophet</code> <code>OR-Tools</code></p>
      <p>Clinical forecasting and blood-bank logistics platform for Thalassemia care. Uses <strong>Prophet</strong> to model patient hemoglobin decay curves weeks in advance and <strong>CUSUM</strong> anomaly detection for early alloimmunization alerts.</p>
      <p><sub>Pairs clinical forecasting with a <strong>Google OR-Tools</strong> expiry-aware inventory matching grid; deployed on AWS Amplify + ECR with CI.</sub></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <p><strong><a href="https://github.com/PushkarPrabhath27/MediGaurd">MediGuard</a></strong> &nbsp;·&nbsp; <code>Go</code> <code>Next.js 16</code> <code>PostgreSQL</code> <code>Kubernetes</code></p>
      <p>Multi-tenant predictive maintenance SaaS that forecasts medical equipment failures before operational downtime. Built with a Go + Chi backend, Next.js 16 + React 19 frontend, PostgreSQL, and Redis.</p>
      <p><sub>Ships with Docker Compose, <strong>Kubernetes manifests</strong>, and a seeded demo tenant for immediate local or cluster evaluation.</sub></p>
    </td>
    <td width="50%" valign="top">
      <p><strong><a href="https://github.com/PushkarPrabhath27/MediFlow">MediFlow</a></strong> &nbsp;·&nbsp; <code>Go 1.23</code> <code>Next.js 15</code> <code>PostgreSQL 16</code> <code>Redis 7</code></p>
      <p>Real-time hospital asset sharing system built to eliminate inter-department equipment hoarding through live availability boards and structured handoff workflows.</p>
      <p><sub>Uses <strong>Redis-backed WebSockets</strong> for sub-second state sync alongside JWT auth and strict <code>tenant_id</code> isolation.</sub></p>
    </td>
  </tr>
</table>

<br/>

## Stack & Repository Footprint

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/metrics-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/metrics-light.svg" />
    <img alt="Repository Language Distribution and Technical Stack" src="./assets/metrics-dark.svg" width="100%" />
  </picture>
</div>

<br/>

## Additional Systems & Archive

<details>
<summary><strong>Additional Flagship & Research Projects (4)</strong></summary>

<br/>

| System | Summary | Stack |
|---|---|---|
| [**Research Cross-Pollination Engine**](https://github.com/PushkarPrabhath27/ResearchCrossPollinationEngine) | 4-agent LangChain swarm over ChromaDB connecting methodologies across unrelated scientific domains using a Novelty–Feasibility–Impact scoring formula | `Python` · `LangChain` · `ChromaDB` · `Apache 2.0` |
| [**MechVUS-Agentic-ACMG**](https://github.com/PushkarPrabhath27/MechVUS-Agentic-ACMG) | Autonomous clinical genomics pipeline resolving Variants of Uncertain Significance (VUS) via Monte Carlo uncertainty simulation and LLM ACMG classification | `Python` · `Monte Carlo` · `LLM` |
| [**NFT_TrustScore**](https://github.com/PushkarPrabhath27/NFT_TrustScore) | Smart contract trust scoring, risk analytics, and automated fraud detection dashboard backed by Ethers.js and OpenSea/Alchemy APIs | `React` · `Node/Express` · `Ethers.js` |
| [**LaymanSQL**](https://github.com/PushkarPrabhath27/LaymanSQL) | No-code natural-language-to-SQL interface supporting English, Hindi, and Bengali queries via NLTK | `Python` · `Flask` · `NLTK` |

</details>

<details>
<summary><strong>Complete Repository Index (15 Additional Builds)</strong></summary>

<br/>

| Domain | Repository | Description | Stack |
|---|---|---|---|
| **AI / ML & RL** | [**ai-engineering-from-scratch**](https://github.com/PushkarPrabhath27/ai-engineering-from-scratch) | First-principles implementations of core AI/ML architectures and training loops | `Python` |
| **AI / ML & RL** | [**earthquake-rescue-env**](https://github.com/PushkarPrabhath27/earthquake-rescue-env) | Multi-agent RL simulation coordinating drone and ground rover post-earthquake rescue | `Python` |
| **AI / ML & RL** | [**EduSynth**](https://github.com/PushkarPrabhath27/EduSynth) | Autonomous media synthesis platform for educational content generation | `Python` |
| **AI / ML & RL** | [**ImageAnalysis (FrameAnalysis)**](https://github.com/PushkarPrabhath27/ImageAnalysis) | Custom PyTorch CNN with an annotation interface for binary image segmentation | `Python` · `PyTorch` |
| **AI / ML & RL** | [**AmazonProduct-Categorization**](https://github.com/PushkarPrabhath27/AmazonProduct-Categorization-Using-NLP-and-Transformer-Models) | Transformer-based text classification pipeline for e-commerce product categorization | `Python` · `NLP` |
| **AI / ML & RL** | [**WEB-for-ALL**](https://github.com/PushkarPrabhath27/WEB-for-ALL) | Real-time accessibility engine transforming text, speech, image, and video via CV + NLP | `JavaScript` |
| **Data & ETL** | [**BI-Pipeline-with-Anomaly-Detection**](https://github.com/PushkarPrabhath27/BI-Pipeline-with-Anomaly-Detection) | End-to-end ETL pipeline with Z-score and Isolation Forest outlier detection | `Python` |
| **Data & ETL** | [**OOID_OpsIntelligence**](https://github.com/PushkarPrabhath27/OOID_OpsIntelligence) | Oilfield production star-schema ETL with Power BI and Streamlit KPI dashboards | `Python` · `PostgreSQL` |
| **Data & ETL** | [**AnovaAnalysis**](https://github.com/PushkarPrabhath27/AnovaAnalysis) | Flask statistical analysis web app with automated ANOVA variable detection | `Python` · `Flask` |
| **Full-Stack** | [**Secure-Chatroom**](https://github.com/PushkarPrabhath27/Secure-Chatroom) | Encrypted real-time chatroom application | `Python` |
| **Full-Stack** | [**NFT-TrueMarketPriceAL**](https://github.com/PushkarPrabhath27/NFT-TrueMarketPriceAL) | Seller trust evaluation and dynamic price prediction system | `TypeScript` |
| **Full-Stack** | [**Pushkar_Portfolio**](https://github.com/PushkarPrabhath27/Pushkar_Portfolio) / [**Portfolio**](https://github.com/PushkarPrabhath27/Portfolio) | Personal portfolio web applications | `TypeScript` |
| **Full-Stack** | [**AV.SC.U4CSE23135**](https://github.com/PushkarPrabhath27/AV.SC.U4CSE23135) | Staged full-stack coursework implementation | `TypeScript` |
| **Archive** | [**Metamorphack**](https://github.com/PushkarPrabhath27/Metamorphack) | Hackathon project | `Full-Stack` |
| **Archive** | [**sqlhelper**](https://github.com/PushkarPrabhath27/sqlhelper) / [**sql_interpreter**](https://github.com/PushkarPrabhath27/sql_interpreter) / [**bugsss**](https://github.com/PushkarPrabhath27/bugsss) | Early NL-to-SQL prototypes that evolved into LaymanSQL | `Python` |

</details>
