# 🚀 Peter Okwukogu - AI Systems, Cloud & Data Science Portfolio

[![Python](https://img.shields.io/badge/Python-3.12%2B-blue.svg?logo=python&logoColor=white)](https://www.python.org/)
[![Google ADK](https://img.shields.io/badge/Google%20ADK-Agent%20Framework-4285F4.svg?logo=google&logoColor=white)](https://github.com/google)
[![Gemini](https://img.shields.io/badge/Model-Gemini%202.5%20%2F%203.5-8E75B5.svg?logo=google-gemini&logoColor=white)](https://deepmind.google/technologies/gemini/)
[![GCP](https://img.shields.io/badge/GCP-Cloud%20Architect-4285F4.svg?logo=googlecloud&logoColor=white)](https://cloud.google.com/)
[![Terraform](https://img.shields.io/badge/Terraform-IaC-7B42BC.svg?logo=terraform&logoColor=white)](https://www.terraform.io/)
[![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-Machine%20Learning-F7931E.svg?logo=scikit-learn&logoColor=white)](https://scikit-learn.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-REST%20APIs-009688.svg?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![uv](https://img.shields.io/badge/Package%20Manager-uv-DE5D43.svg)](https://github.com/astral-sh/uv)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

Welcome to my official **AI Systems, Multi-Agent Frameworks, Cloud Infrastructure, and Data Science Portfolio**. This repository showcases my technical capabilities in building decentralized multi-agent frameworks (Google ADK / A2A Protocol), autonomous AI data analyst agents (Gemini & Gemma), serverless event-driven architectures on Google Cloud Platform (GCP), automated market intelligence pipelines, and business-focused machine learning frameworks.

---

## 👤 Executive Profile

**Peter Okwukogu**  
*Data Scientist | Cloud & AI Systems Engineer*  
📧 **Email:** [peter.okwukogu@gmail.com](mailto:peter.okwukogu@gmail.com) | 🌐 **GitHub:** [@iPablo26](https://github.com/iPablo26) | 📄 **Resume:** [View Markdown Resume](file:///Users/peterokwukogu/Documents/data_sci-ai-cloud-project/Resume/my-resume/Peter_Okwukogu_Resume.md)

I specialize in bridging **Autonomous AI Agents**, **Decentralized Multi-Agent Orchestration**, and **Cloud Infrastructure**. My engineering focus spans agentic workflows (Agent-to-Agent protocol, tool calling, web grounding), hybrid cloud LLMs (Gemini + self-hosted Gemma on Cloud Run GPU), serverless GCP data pipelines, and cost-sensitive machine learning evaluation.

---

## 🛠️ Technical Capabilities & Stack

| Engineering Discipline | Primary Tools & Frameworks | Applied Architecture & Business Impact |
| :--- | :--- | :--- |
| **Multi-Agent Systems & AI Agents** | Google ADK, A2A Protocol, Gemini 2.5 / 3.5, Self-Hosted Gemma (Ollama on Cloud Run GPU), Tool Calling | Microservice agent loops, decentralized planning vs. fast execution, real-time web grounding, autonomous SQL execution. |
| **Cloud Infrastructure & MLOps** | GCP (Cloud Run GPU/CPU, Pub/Sub, BigQuery, GCS), Terraform IaC, Docker, uv | Event-driven microservices, infrastructure as code, automated container deployments, streaming BigQuery analytics. |
| **Autonomous Data Pipelines** | HDX CKAN API, WFP Datasets, Chunked Streaming, Python, Pandas, NumPy | Automated agricultural price scraping, unit scaling (USD/KG), hyperinflation outlier filtering, automated trend reporting. |
| **Machine Learning & Risk Analysis** | Scikit-Learn, Isolation Forest, Random Forest, GridSearchCV, Cross-Validation | Unsupervised field anomaly detection, high-recall maternal healthcare triage, replacing accuracy with cost-sensitive metrics. |

---

## 🏗️ Multi-Agent & Cloud Systems Architecture Overview

Below is a system architecture overview illustrating my multi-agent collaboration frameworks and serverless cloud data pipelines:

```mermaid
graph TD
    User([User Request / Web Client]) -->|Request| Orchestrator[Orchestrator Service <br> Cloud Run Microservice]
    
    subgraph Multi-Agent Collaboration Loop (A2A Protocol)
        Orchestrator <-->|A2A Protocol| ResearchAgent[Researcher Agent <br> Gemini 3 Flash + Google Search]
        Orchestrator <-->|A2A Protocol| JudgeAgent[Evaluator / Judge Agent <br> Gemini 3.5 Reasoning]
        Orchestrator <-->|A2A Protocol| SynthesisAgent[Synthesis Worker Agent <br> Gemma 2 9B via Ollama GPU]
    end

    subgraph Autonomous Data & Processing Loop
        User -->|Upload Document / Data| GCS[Cloud Storage Ingestion Bucket]
        GCS -->|Pub/Sub Event| FastAPIService[Cloud Run: FastAPI Container]
        FastAPIService -->|OCR & Metadata Parsing| BQ[(Google BigQuery Dataset)]
        BQ -->|Analytical Queries| AnalystAgent[Autonomous Data Analyst Agent <br> Gemini 2.5 Flash + Tool Calling]
    end
```

---

## 📂 Featured GitHub Repositories Showcase

Below is a comprehensive breakdown of my 8 open-source repositories covering **Multi-Agent AI Systems**, **Autonomous Data Agents**, **Cloud Infrastructure**, and **Production Machine Learning**:

### 1. 🤖 Decentralized Multi-Agent System & AI Course Creator
* **Repository Link:** [`https://github.com/iPablo26/multi_agent_system`](https://github.com/iPablo26/multi_agent_system)
* **Tech Stack:** Google Agent Development Kit (ADK), Agent-to-Agent (A2A) Protocol, Gemini 3 Flash, Gemma (Ollama on GCP Cloud Run GPU), Docker, Python, uv.
* **Key Achievements:**
  - Architected a decentralized multi-agent microservice framework coordinating specialized AI agents (Researcher, Judge, Synthesis) using the **Agent-to-Agent (A2A)** protocol.
  - Paired **Gemini's** massive context logic for planning with **self-hosted Gemma models** running on GCP Cloud Run GPU for fast content generation.
  - Implemented secure service-to-service authentication and asynchronous task execution loops.

---

### 2. 📊 Autonomous AI Data Analyst & Research Agent
* **Repository Link:** [`https://github.com/iPablo26/building-a-data-analyst-agent`](https://github.com/iPablo26/building-a-data-analyst-agent)
* **Tech Stack:** Python 3.12, Google ADK, Gemini 2.5 Flash, uv Package Manager, Tool Calling, SQL Execution, Pandas.
* **Key Achievements:**
  - Engineered an enterprise-grade autonomous data analyst agent powered by **Gemini 2.5 Flash** to perform hands-free dataset auditing, automated SQL queries, and data cleaning.
  - Integrated real-time web grounding via tool calling to fetch external contextual data, check dataset freshness, and auto-generate trend reports.
  - Managed dependencies using `uv` for lightning-fast environment setups.

---

### 3. 🌾 Autonomous Agricultural Price Data Pipeline
* **Repository Link:** [`https://github.com/iPablo26/autonomous-agri-price-pipeline`](https://github.com/iPablo26/autonomous-agri-price-pipeline)
* **Tech Stack:** Python, Gemini 3.5 Reasoning Engine, HDX CKAN API, World Food Programme (WFP) Data, Pandas, Matplotlib.
* **Key Achievements:**
  - Built an autonomous end-to-end data pipeline tracking agricultural commodity prices (Maize & Rice) across Sub-Saharan Africa (SSA).
  - Queried WFP data via the HDX CKAN API, implemented chunked stream processing, normalized prices to standard USD/KG, and applied hyperinflation outlier filtering.
  - Generated automated visualization reports highlighting regional food price volatility trends.

---

### 4. ☁️ Serverless Event-Driven Document Processing Pipeline on GCP
* **Repository Link:** [`https://github.com/iPablo26/data-sci-ai-cloud-project`](https://github.com/iPablo26/data-sci-ai-cloud-project)
* **Tech Stack:** GCP (Cloud Run, Pub/Sub, GCS, BigQuery), Terraform IaC, Docker, FastAPI, PyTest, Python.
* **Key Achievements:**
  - Automated cloud infrastructure provisioning using **Terraform (version ~> 5.0)** with strict IAM role bindings and automated API enablements.
  - Built a lightweight **FastAPI container service** on **Cloud Run** triggered by file upload events from **Pub/Sub** and **Cloud Storage**.
  - Engineered OCR text extraction, keyword tagging, and word count analysis, streaming structured records into **Google BigQuery**.

---

### 5. 🏥 Healthcare Anomaly Detection & Maternal Risk Classifier
* **Repository Link:** [`https://github.com/iPablo26/anomaly-detection-and-model-evaluation`](https://github.com/iPablo26/anomaly-detection-and-model-evaluation)
* **Tech Stack:** Python, Scikit-Learn, Isolation Forest, Random Forest, Pandas, Seaborn.
* **Key Achievements:**
  - Developed an unsupervised **Isolation Forest** model to detect data entry anomalies and extreme geographic isolation among nursing mothers in Nigeria.
  - Built a supervised **Random Forest** classification model optimized for high recall to identify mothers at risk of unassisted delivery.

---

### 6. 🎯 Business Risk-Centric Model Evaluation Framework ("Accuracy is a Trap")
* **Repository Link:** [`https://github.com/iPablo26/modelEvaluation-Python-DataScience`](https://github.com/iPablo26/modelEvaluation-Python-DataScience)
* **Tech Stack:** Python, Scikit-Learn, Cross-Validation, GridSearchCV, ROC-AUC, Pandas.
* **Key Achievements:**
  - Built a cost-sensitive evaluation model replacing default accuracy with **Precision ("The Frugal Score")**, **5-Fold Cross-Validation**, and **ROC-AUC curves** to optimize public grant distribution.

---

### 7. 📈 End-to-End Machine Learning Pipeline & Financial Forecasting
* **Repository Link:** [`https://github.com/iPablo26/data-science-review-Python`](https://github.com/iPablo26/data-science-review-Python)
* **Tech Stack:** Scikit-Learn, Pipelines, ColumnTransformer, Supervised Regression, Random Forest.
* **Key Achievements:**
  - Designed leak-free modular ML pipelines uniting `ColumnTransformer`, `OneHotEncoder`, and `StandardScaler` for household income forecasting and poverty classification (84.8% accuracy).

---

### 8. 📑 Socio-Economic Data Wrangling & Analytical Masterclass
* **Repository Link:** [`https://github.com/iPablo26/data-sceince-instruction`](https://github.com/iPablo26/data-sceince-instruction)
* **Tech Stack:** Python, Pandas, NumPy, Data Cleaning, Missing Data Imputation.
* **Key Achievements:**
  - Authored a 4-part modular data wrangling curriculum covering data auditing, missingness detection, demographic filtering, and multi-dimensional aggregations (`groupby`).

---

## 📊 Summary of Repositories & Quick Links

| Repository | Focus Area | Key Technologies | Link |
| :--- | :--- | :--- | :--- |
| **`multi_agent_system`** | Decentralized Multi-Agent AI | Google ADK, A2A Protocol, Gemini, Gemma GPU | [GitHub Repo](https://github.com/iPablo26/multi_agent_system) |
| **`building-a-data-analyst-agent`** | Autonomous AI Data Analyst | Gemini 2.5, Google ADK, Tool Calling, SQL | [GitHub Repo](https://github.com/iPablo26/building-a-data-analyst-agent) |
| **`autonomous-agri-price-pipeline`** | Autonomous Market Intelligence | Gemini 3.5, WFP/HDX API, Outlier Filtering | [GitHub Repo](https://github.com/iPablo26/autonomous-agri-price-pipeline) |
| **`data-sci-ai-cloud-project`** | GCP Cloud Infrastructure | GCP, Terraform, Cloud Run, BigQuery | [GitHub Repo](https://github.com/iPablo26/data-sci-ai-cloud-project) |
| **`anomaly-detection-and-model-evaluation`** | Anomaly Detection & Risk ML | Isolation Forest, Random Forest, Healthcare | [GitHub Repo](https://github.com/iPablo26/anomaly-detection-and-model-evaluation) |
| **`modelEvaluation-Python-DataScience`** | Risk-Aware Model Evaluation | Precision/Recall, 5-Fold CV, ROC-AUC | [GitHub Repo](https://github.com/iPablo26/modelEvaluation-Python-DataScience) |
| **`data-science-review-Python`** | Production ML Pipelines | Scikit-Learn Pipelines, Income Regression | [GitHub Repo](https://github.com/iPablo26/data-science-review-Python) |
| **`data-sceince-instruction`** | Data Wrangling Masterclass | Pandas, NumPy, Missing Imputation | [GitHub Repo](https://github.com/iPablo26/data-sceince-instruction) |

---

## 📬 Contact & Professional Links

* 📧 **Email:** [peter.okwukogu@gmail.com](mailto:peter.okwukogu@gmail.com)
* 🌐 **GitHub Profile:** [github.com/iPablo26](https://github.com/iPablo26)
* 📄 **Complete Resume:** [Peter_Okwukogu_Resume.md](file:///Users/peterokwukogu/Documents/data_sci-ai-cloud-project/Resume/my-resume/Peter_Okwukogu_Resume.md)

---
*Architected with precision for senior roles in AI Systems Engineering, Multi-Agent Orchestration, Data Science, and Cloud Architecture.*
