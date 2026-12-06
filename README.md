# Walid Orkhis

**Applied AI Engineer · Paris**

I build LLM and agentic systems and put them in production. At SLB I took an agentic Text-to-SQL platform, an OCR pipeline and a forecasting app from first idea to tools that teams use every day.

**Open to a CDI** as an AI / GenAI Engineer, ML Engineer, Data Scientist or Forward Deployed Engineer. Based in Paris, open to anywhere in France and remote in Europe. Available now.

[Portfolio](https://orkhis.github.io) · [LinkedIn](https://www.linkedin.com/in/walid-orkhis-4b1523287) · [CV (PDF)](https://orkhis.github.io/cv/Walid_Orkhis_CV_EN.pdf) · [orkhiswalid@gmail.com](mailto:orkhiswalid@gmail.com)

---

## Experience

### Machine Learning & AI Engineer (apprentice) · SLB
*Paris · Sep 2025 – Sep 2026*

Shipped three AI applications to production on GCP and worked with several Product Owners to turn business needs into AI use cases.

- **AskRP, agentic data platform.** Finance, HR and operations teams ask questions about their data in plain language and get a verified answer, a chart and an export. A LangGraph agent routes the question, picks tables from metadata and a knowledge graph, has Gemini write the SQL, then runs it on BigQuery behind guardrails (read-only, allow-listed datasets, dry run). I led it alone from proof of concept to production, built the full stack (React/TypeScript, FastAPI) and connected it to SLB's central AI platform through A2A.
- **Field-report OCR pipeline.** Scanned job reports used to be typed in by hand. Now Mistral OCR on Vertex AI reads them, Gemini extracts the fields, OpenCV detects ticked boxes, and a human checks uncertain cases in Streamlit before the data lands in PostgreSQL and Power BI. I turned a one-month PoC into a scheduled, re-runnable pipeline on GCP.
- **Workforce Planner** (with the SLB AI Lab). Forecasts staffing needs by region, business line and job category. Ten time-series models compete in an expanding-window backtest and are ranked by sMAPE. I also built a crew-sizing model with uncertainty estimates, delivered in Streamlit and deployed with Docker on GCP.

`Gemini` `LangGraph` `BigQuery` `Vertex AI` `FastAPI` `React` `PostgreSQL` `Docker` `GCP`

### AI Intern · Akwa Group
*Casablanca · Summer 2025*

Built an enterprise RAG assistant over internal documentation (semantic chunking, embeddings, FAISS retrieval) and exposed it to other AI agents through A2A.

### Data Engineer Intern · TotalEnergies
*Casablanca · Summer 2023*

Automated pipelines that collect, clean and consolidate data from several sources, and built the Power BI dashboards teams used for operational monitoring.

---

## Projects

| Project | What it does | Stack |
|---|---|---|
| **AI attack detection** (with ReachFive, 2025) | Scores auth and app logs with ML and heuristic rules; an LLM explains suspicious events and drafts new detection rules | ML, LLMs, Python |
| **Agent Control** (in development) | One interface for AI agents, projects and the state of Git repositories, with a repo-import agent | Agents, Git |
| [**Server Monitoring Platform**](https://github.com/Orkhis/Monitoring-Agent) | A lightweight Python agent collects system metrics; a web UI shows server health in real time | Python, Docker, CI/CD |
| [**Melanoma Detection**](https://github.com/Orkhis/Detection-de-melanome-de-la-peau) | Skin-lesion image classification with CNNs | Deep learning |
| [**Comics App**](https://github.com/Orkhis/Comics_App) | Browse and explore comics | App |

---

## Skills

- **GenAI & agents:** LLMs, RAG, LangChain, LangGraph, MCP, A2A, Text-to-SQL, agentic workflows, guardrails
- **Machine learning:** scikit-learn, PyTorch, TensorFlow, XGBoost, time-series forecasting, computer vision (OpenCV, OCR)
- **Data & cloud:** Python, SQL, GCP, BigQuery, Vertex AI, PostgreSQL, MongoDB, vector search, ETL
- **Engineering & MLOps:** FastAPI, React / TypeScript, Docker, CI/CD, Git, PyTest, monitoring, SSO / IAM
- **AI coding:** Claude Code, GitHub Copilot, OpenAI Codex

In preparation: Google Cloud Certified, Professional Agentic Architect.

---

## Education

- **Télécom Saint-Étienne**: engineering degree, Data & Artificial Intelligence (2023 – 2026)
- **Lycée Jean Moulin**: Prépa MPSI / MP, mathematics and physics (2020 – 2023)

---

⚽ Outside work, football. I read a system the way I read a match: who has the ball, where the space is, and what the next pass should be.
