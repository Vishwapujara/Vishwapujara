<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:6366F1,50:2E9EF7,100:00C9A7&height=200&section=header&text=Vishwa%20Pujara&fontSize=50&fontColor=FAFAFA&animation=fadeIn&fontAlignY=38&desc=Software%20Engineer%20%7C%20AI%2FML%20%7C%20MS%20CS%20%40%20Northeastern&descAlignY=58&descSize=18"/>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1000&color=2E9EF7&center=true&vCenter=true&width=650&lines=SWE+Co-op+%40+Pathways+to+Parenthood+(HIPAA+health-tech);LLM+pipelines+on+AWS+Bedrock+%2B+Terraform;Fine-tuning%2C+RAG%2C+evals+%26+MLOps;Building+AI+systems+that+can+be+trusted" alt="Typing SVG" />

[![LinkedIn](https://img.shields.io/badge/LinkedIn-vishwa--pujara-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/vishwa-pujara)
[![Email](https://img.shields.io/badge/Email-vishwapujara.08@gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:vishwapujara.08@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-Vishwapujara-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Vishwapujara)

</div>

---

### 🧭 About

I build **production backends and AI systems that hold up under real constraints**: HIPAA audit trails, idempotent LLM pipelines, leakage-free forecasting, and evals that block a merge before a bad prompt reaches a user.

I care about the boring parts that make AI trustworthy: validation, human review, monitoring, and honest measurement. I'm currently doing my **MS in Computer Science at Northeastern University** (graduating May 2027).

### 🎯 Focus Areas

`LLM Systems & Evals`  `Healthcare AI`  `Full-Stack Backend`  `MLOps`  `Cloud Infrastructure (AWS · Terraform)`  `Forecasting & Optimization`

---

### 🏢 What I've worked on

**🩺 Pathways to Parenthood** · *Software Engineer Co-op* · Apr – Aug 2026
<br>Built full-stack features on a HIPAA-regulated fertility-care platform that is now live in a clinical pilot.
- **AI treatment-plan pipeline:** SQS → Lambda → Claude on Bedrock. Clear-cut cases go to Haiku and ambiguous ones to Sonnet (~68% / 32%). Outputs are Zod-validated against clinical bounds, redeliveries are idempotent, and every plan waits for a provider to approve it.
- **Retrieval feedback loop:** approved plans are de-identified, embedded in pgvector and used as few-shot examples. Fields providers edit per plan dropped from **~6 to ~4**.
- **Patient chat red-team suite:** 120 conversations × 3 samples run in CI. Sycophancy failures went from **9 to 0**, and **25/25** crisis cases escalated.
- **Security and compliance:** RBAC and HIPAA audit middleware on ~170 mutating routes, a tamper-evident SHA-256 audit chain with 6-year S3 Object Lock retention, JWT + TOTP MFA, and Redis rate limiting.
- **Infrastructure:** brought ~125 AWS resources under **Terraform** with **0 destroys and zero downtime**. GitHub Actions deploys via OIDC, with no static keys.

**📄 CloudOffis** · *Software Engineering & AI/ML Intern* · Jan – Jul 2025
<br>Financial-document processing for Australian SMSF auditors.
- Worked with senior engineers to refactor **30+ Spring Boot endpoints** into a controller → service → repository structure. Added DTOs, request validation, a versioned v1 → v2 API migration, and Xero/Class partner integrations.
- Built an ML document pipeline: benchmarked 5+ OCR engines on 200+ documents, fine-tuned **BERT for 13-class categorization**, and added PSI/KS drift monitoring that triggers retraining across 500+ docs/day.
- Fine-tuned FLAN-T5, Gemma and Mistral for field extraction and shipped them as Dockerized APIs used by 3 internal teams.

**🍦 DynaTech Systems** · *Machine Learning Intern* · May – Jul 2024
<br>Owned a demand-forecasting and build-ahead planning workstream for an ice cream manufacturer running Dynamics 365.
- Built LightGBM quantile forecasts (P10/P50/P90) with point-in-time features, festival and weather signals, and SHAP explanations. Forecast error fell from **32% to 16% WAPE** overall and from **48% to 22%** in festival weeks.
- Built a **MILP build-ahead optimizer** (PuLP + HiGHS) that balances line capacity, freezer space and stock age. In a season replay it cut costs by **~10%** and raised festival fill rate from **84% to 95%**.
- MLOps on Azure ML and Fabric: weekly pipelines, a promotion gate, a CI leakage test, drift alerts and Power BI reports.

---

### 🚀 Featured Projects

- **[VizWiz Visual Assistant](https://github.com/Vishwapujara/vizwiz-assistant)**: a visual Q&A assistant for blind and low-vision users. Fine-tuned Qwen3-VL-4B with LoRA and served it with vLLM multi-LoRA behind a FastAPI gateway. End-to-end VizWiz accuracy rose from **47.1 to 77.7**, and unanswerable questions now get answered only **2.7%** of the time instead of 100%.
  <br>`PyTorch` `PEFT` `vLLM` `FastAPI` `W&B` `Prometheus` `Grafana`

- **[Incident Postmortem Intelligence](https://github.com/Vishwapujara/Incident-Pipeline)** | [Live demo](https://incident-pipeline.vercel.app): turns 13K+ real GitLab incidents into structured data, change-point detection and semantic clusters. Uses LLM extraction validated against ground truth and a typed Next.js + tRPC dashboard, with Terraform for AWS.
  <br>`Python` `HDBSCAN` `ruptures` `Next.js` `tRPC` `Postgres` `Terraform`

- **[Codebase Migration Engine](https://github.com/Vishwapujara/migration-engine)**: a 14-node LangGraph pipeline that translates codebases between languages. It ranks files by risk, pauses for human approval with durable checkpoints, and self-corrects against mypy/tsc. Includes 5 FastMCP servers with 27 tools.
  <br>`LangGraph` `FastMCP` `tree-sitter` `FastAPI` `Docker`

- **[FilingLens](https://github.com/Vishwapujara/Filling-Lens)**: RAG over SEC 10-K filings. Hybrid BM25 + dense retrieval with reranking reached **hit@5 0.825**, compared with 0.500 for dense-only. Answers are schema-validated with citations and scored by a custom faithfulness and relevancy eval.
  <br>`Qdrant` `Groq` `FastAPI` `Langfuse`

- **[Meridian](https://github.com/Itsme-aniketghosh/Meridian)** *(team project)*: tracks stalled internal-API migrations across code, git and Jira. I built the **fact gate**, which caught 2,000/2,000 injected errors with 0 false rejects. I also built the cached LLM writer agent and the drift monitoring on GCP Cloud Run.
  <br>`Python` `Gemini` `MLflow` `Cloud Run` `Terraform`

- **[Early Dementia Detection](https://github.com/Vishwapujara/early-dementia-detection)**: classifies MRI scans into 4 severity classes, with a patient-level split to prevent leakage. YOLOv8 reached **91.6%** accuracy against 75.7% for a custom CNN.
  <br>`TensorFlow` `PyTorch` `YOLOv8` `Streamlit`

- **[MLOps Labs](https://github.com/Vishwapujara?tab=repositories&q=mlops)**: Airflow, MLflow registry gating, multi-stage Docker builds, TF model optimization and GitHub Actions CI/CD.

---

### 🛠 Tech Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,ts,js,java,nodejs,express,react,nextjs,postgres,redis,pytorch,tensorflow,sklearn,fastapi,spring,aws,azure,gcp,terraform,docker,githubactions,linux"/>
</p>

**Languages**
<br>
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)

**AI / ML**
<br>
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![HuggingFace](https://img.shields.io/badge/HuggingFace-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langgraph&logoColor=white)
![vLLM](https://img.shields.io/badge/vLLM-30A2FF?style=flat-square)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikit-learn&logoColor=white)
![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=flat-square&logo=mlflow&logoColor=white)
![W&B](https://img.shields.io/badge/Weights_&_Biases-FFBE00?style=flat-square&logo=weightsandbiases&logoColor=black)

**Backend & Frontend**
<br>
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=spring-boot&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=next.js&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)

**Cloud & DevOps**
<br>
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazon-aws&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)
![GCP](https://img.shields.io/badge/GCP-4285F4?style=flat-square&logo=googlecloud&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

---

<div align="center">

**Open to Summer 2027 and full-time roles in Software Engineering and AI/ML Engineering**

📍 Boston, MA

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:6366F1,50:2E9EF7,100:00C9A7&height=120&section=footer"/>

</div>
