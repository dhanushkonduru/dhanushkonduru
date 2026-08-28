<div align="center">

# Hey there 👋, I'm Dhanush Konduru

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=22&pause=1200&color=22C1C3&center=true&vCenter=true&width=900&lines=AI%2FML+and+Software+Engineer;RAG+pipelines+you+can+trace+to+a+source;Multi-agent+systems+that+recover+from+failure;Machine+unlearning+verification+%7C+2+patent+filings" />
</p>

**Quick Navigation:** [About](#-about-me) • [Work](#-featured-work) • [Research](#-research--patents) • [Tech Stack](#-tech-stack--arsenal) • [Stats](#-github-analytics) • [Connect](#-lets-connect--collaborate)

</div>

---

## 🧠 About Me

🎓 **Integrated M.Tech in Software Engineering @ VIT Vellore** *(Expected 2027)*
💼 **AI/ML + Software Engineer** — three internships across LLM evaluation, RAG, and multi-tenant Django backends
🔬 **Research:** two first-named invention disclosures on machine-unlearning verification, both cleared as patentable after formal prior-art search
🔭 **Currently:** verification-gated unlearning for digital twins, and agentic pipelines with typed state graphs
⚡ **Hackathons:** 🥇 1st Place HackX 3.0 (GraVITas'25, VIT) · Jury Mention ICADT'25 · 🥉 3rd Place Generative AI Hackathon, NNRG

I work across three layers: **Django backends running in production**, **RAG and multi-agent systems** built on top of them, and **applied research** on whether any of it can be trusted. What connects them is that I would rather measure a claim than assert it — a RAG answer carries the chunk IDs that produced it, an agent run carries a trace, and an unlearned model has to survive an attack before it ships.

**Internships:** CEEC Global Ventures *(Software Engineer)* · Centific Global Technologies *(AI/ML)* · Aapoon *(Python)*

---

## 🚀 Featured Work

| Project | What it does | Result |
|---|---|---|
| **[Beyond the Loss Curve](https://github.com/dhanushkonduru/beyond-the-loss-curve)** | Behavioural + adversarial verification of machine unlearning in LLMs | A relearning attack recovered **95.2%** of "forgotten" knowledge vs **28.1%** for a retrained oracle |
| **[Financial Document Intelligence RAG](https://github.com/dhanushkonduru/financial-rag)** | Cited Q&A over SEC 10-K filings, hybrid BM25 + dense retrieval | Faithfulness **0.71 → 0.89** on a 50-question RAGAS set, **~40%** token cost cut |
| **[Multi-Agent Investment Research](https://github.com/dhanushkonduru/investment-research)** | Five specialist agents on one typed Pydantic state graph | Checkpointed, so a run that fails halfway **resumes** instead of restarting |
| **[Portfolio Construction + MLOps](https://github.com/dhanushkonduru/portfolio-ml)** | XGBoost cross-sectional returns on S&P 500 names | Expanding-window walk-forward validation, because random k-fold leaks the future |

---

## 🔬 Research & Patents

**Trustworthy Machine Unlearning Through Multi-Prompt Behavioural Assessment for LLMs**
`VIT IPR ID IPR0005034P` · patentability cleared on novelty, inventive step and the Section 3(k) exclusion
> Fine-tuning an unlearned model on a few deleted records brought back **56–97%** of the knowledge that was meant to be gone, against **22%** for a from-scratch retrain.

**AeroForge: Rapid-Unlearning Digital Twin System for Continuous Fleet Governance**
`VIT IPR ID IPR0005230P` · assessed patentable on both novelty and inventive step
> Strips a departing operator's telemetry from a remaining-life model in roughly **a tenth** of the retraining time, while the model stays in service.

---

## 🛠 Tech Stack & Arsenal

### 💻 Programming Languages

[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Java](https://img.shields.io/badge/Java-007396?style=for-the-badge&logo=java&logoColor=white)](https://www.java.com/)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://www.javascript.com/)
[![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=c%2B%2B&logoColor=white)](https://isocpp.org/)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)

### 🤖 LLM & Agentic Frameworks

[![LangChain](https://img.shields.io/badge/LangChain-3B82F6?style=for-the-badge&logoColor=white)](https://www.langchain.com/)
[![LangGraph](https://img.shields.io/badge/LangGraph-1A73E8?style=for-the-badge&logoColor=white)](https://langchain-ai.github.io/langgraph/)
[![LangSmith](https://img.shields.io/badge/LangSmith-7C3AED?style=for-the-badge&logoColor=white)](https://smith.langchain.com/)
[![OpenAI API](https://img.shields.io/badge/OpenAI_API-412991?style=for-the-badge&logo=openai&logoColor=white)](https://platform.openai.com/)
[![Groq](https://img.shields.io/badge/Groq_API-F55036?style=for-the-badge&logoColor=white)](https://groq.com/)
[![RAG](https://img.shields.io/badge/RAG_Systems-0EA5E9?style=for-the-badge&logoColor=white)](https://python.langchain.com/docs/tutorials/rag/)
[![RAGAS](https://img.shields.io/badge/RAGAS_Eval-16A34A?style=for-the-badge&logoColor=white)](https://docs.ragas.io/)

### 🧠 AI/ML & Deep Learning

[![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)](https://pytorch.org/)
[![HuggingFace](https://img.shields.io/badge/HuggingFace-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)](https://huggingface.co/)
[![Scikit Learn](https://img.shields.io/badge/Scikit_Learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)](https://scikit-learn.org/)
[![XGBoost](https://img.shields.io/badge/XGBoost-337AB7?style=for-the-badge&logoColor=white)](https://xgboost.readthedocs.io/)
[![LoRA](https://img.shields.io/badge/LoRA_Fine--Tuning-FF6D00?style=for-the-badge&logoColor=white)](https://huggingface.co/docs/peft/conceptual_guides/lora)
[![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)](https://numpy.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)](https://jupyter.org/)

### 🧩 Backend & Frameworks

[![Django](https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white)](https://www.djangoproject.com/)
[![DRF](https://img.shields.io/badge/Django_REST-A30000?style=for-the-badge&logo=django&logoColor=white)](https://www.django-rest-framework.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)](https://flask.palletsprojects.com/)
[![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=next.js&logoColor=white)](https://nextjs.org/)
[![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)](https://streamlit.io/)
[![RBAC](https://img.shields.io/badge/Multi--Tenant_%26_RBAC-475569?style=for-the-badge&logoColor=white)](https://en.wikipedia.org/wiki/Role-based_access_control)

### 🗄️ Databases & Vector Stores

[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)](https://www.sqlite.org/)
[![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)](https://supabase.com/)
[![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)](https://redis.io/)
[![ChromaDB](https://img.shields.io/badge/ChromaDB-FF6B35?style=for-the-badge&logoColor=white)](https://www.trychroma.com/)
[![FAISS](https://img.shields.io/badge/FAISS-0467DF?style=for-the-badge&logoColor=white)](https://faiss.ai/)
[![Qdrant](https://img.shields.io/badge/Qdrant-2563EB?style=for-the-badge&logoColor=white)](https://qdrant.tech/)
[![Pinecone](https://img.shields.io/badge/Pinecone-000000?style=for-the-badge&logoColor=white)](https://www.pinecone.io/)

### 📊 MLOps & Cloud

[![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=for-the-badge&logo=mlflow&logoColor=white)](https://mlflow.org/)
[![DVC](https://img.shields.io/badge/DVC-945DD6?style=for-the-badge&logo=dvc&logoColor=white)](https://dvc.org/)
[![Evidently AI](https://img.shields.io/badge/Evidently_AI-FF6B6B?style=for-the-badge&logoColor=white)](https://www.evidentlyai.com/)
[![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)
[![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=github-actions&logoColor=white)](https://github.com/features/actions)
[![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazon-aws&logoColor=white)](https://aws.amazon.com/)
[![GCP](https://img.shields.io/badge/GCP_Cloud_Run-4285F4?style=for-the-badge&logo=google-cloud&logoColor=white)](https://cloud.google.com/run)
[![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)](https://git-scm.com/)

---

## 📊 GitHub Analytics

<div align="center">

<p align="center">
  <img src="https://github-readme-streak-stats-eight.vercel.app/?user=dhanushkonduru&theme=radical&hide_border=true" alt="GitHub Streak"/>
</p>

<img src="https://github-readme-activity-graph.vercel.app/graph?username=dhanushkonduru&theme=react-dark&hide_border=true&area=true" width="100%"/>

<img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=dhanushkonduru&theme=radical" width="100%"/>

</div>

---

## 📢 Let's Connect & Collaborate!

### 💬 I'm Always Open To:

🚀 AI Platform & Applied Research Roles | 🧠 ML Reliability & Evaluation Discussions | 🌐 Open Source Contributions | 💡 Tech Talks & Mentorship

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Dhanush%20Konduru-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/dhanushkonduru/)
[![GitHub](https://img.shields.io/badge/GitHub-Follow%20Me-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/dhanushkonduru)
[![Email](https://img.shields.io/badge/Email-Contact%20Me-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:dhanushkonduru@gmail.com)
[![LeetCode](https://img.shields.io/badge/LeetCode-DhanushKonduru-FFA116?style=for-the-badge&logo=leetcode&logoColor=black)](https://leetcode.com/u/DhanushKonduru)
[![Portfolio](https://img.shields.io/badge/Portfolio-View%20Source-FF6B6B?style=for-the-badge&logo=google-chrome&logoColor=white)](https://github.com/dhanushkonduru/portfolio)

<p align="center">
  <strong>⭐ From <a href="https://github.com/dhanushkonduru">dhanushkonduru</a> | Built with 💙</strong>
</p>
