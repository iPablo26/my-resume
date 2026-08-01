# 🚀 Peter Okwukogu - Engineering & Data Science Portfolio

[![Python](https://img.shields.io/badge/Python-3.9%2B-blue.svg?logo=python&logoColor=white)](https://www.python.org/)
[![GCP](https://img.shields.io/badge/GCP-Cloud%20Architect-4285F4.svg?logo=googlecloud&logoColor=white)](https://cloud.google.com/)
[![Terraform](https://img.shields.io/badge/Terraform-IaC-7B42BC.svg?logo=terraform&logoColor=white)](https://www.terraform.io/)
[![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-Machine%20Learning-F7931E.svg?logo=scikit-learn&logoColor=white)](https://scikit-learn.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-REST%20APIs-009688.svg?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![Docker](https://img.shields.io/badge/Docker-Containers-2496ED.svg?logo=docker&logoColor=white)](https://www.docker.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

Welcome to my official **Data Science, Cloud Computing, and AI Engineering Portfolio**. This repository showcases my technical capabilities in building end-to-end Machine Learning pipelines, serverless event-driven cloud architectures on Google Cloud Platform (GCP), automated data ingestion systems, and business-focused model risk evaluation frameworks.

---

## 👤 Executive Profile

**Peter Okwukogu**  
*Data Scientist | Cloud & AI Engineer*  
📧 **Email:** [peter.okwukogu@gmail.com](mailto:peter.okwukogu@gmail.com) | 🌐 **GitHub:** [@iPablo26](https://github.com/iPablo26) | 📄 **Resume:** [View Markdown Resume](file:///Users/peterokwukogu/Documents/data_sci-ai-cloud-project/Resume/my-resume/Peter_Okwukogu_Resume.md)

I specialize in bridging the gap between **Cloud Infrastructure** and **Applied Machine Learning**. My work centers on building scalable, reliable systems that process complex socio-economic and healthcare data, convert raw signals into actionable predictions, and enforce infrastructure stability using modern DevOps/MLOps principles.

---

## 🛠️ Technical Capabilities & Stack

| Area | Technologies & Frameworks | Core Engineering Applications |
| :--- | :--- | :--- |
| **Cloud & MLOps Infrastructure** | Google Cloud Platform (GCP), Terraform, Cloud Run, Pub/Sub, BigQuery, GCS, EventArc, Docker | Serverless microservices, automated event triggers, streaming analytics, IaC infrastructure provisioning. |
| **Machine Learning & AI** | Scikit-Learn, Isolation Forest, Random Forest, Decision Trees, Logistic Regression | Unsupervised anomaly detection, high-recall risk classification, leak-free pipeline design, hyperparameter tuning. |
| **Model Evaluation & Risk** | 5-Fold Cross-Validation, Precision-Recall Tradeoffs, ROC-AUC, Cost-Sensitive Optimization | Financial risk optimization, healthcare delivery triage, replacing default accuracy with business impact metrics. |
| **Data Engineering & APIs** | Pandas, NumPy, FastAPI, PyTest, PyPDF, Regex, SQL | Content-aware text parsing, mock unit testing, automated missing data imputation, complex demographic filtering. |

---

## 🏗️ End-to-End Architecture Overview

Below is an overview of the serverless event-driven ingestion & processing architecture implemented in my cloud computing projects:

```mermaid
graph TD
    User([User / Data Source]) -->|1. Upload File / Document| GCS[Cloud Storage Ingestion Bucket]
    GCS -->|2. Event Notification| PubSubTopic[Google Pub/Sub Topic]
    PubSubTopic -->|3. Push Payload + OIDC Auth| CloudRun[Cloud Run: FastAPI Microservice]
    CloudRun -->|4. Download & Parse Content| CloudRun
    CloudRun -->|5. Content-Aware OCR & Metadata Extraction| CloudRun
    CloudRun -->|6. Stream Structured Records| BQ[(Google BigQuery Dataset)]
    
    subgraph Machine Learning & Analytics Layer
        BQ -->|Analytical Queries| Jupyter[Jupyter Notebooks / ML Pipelines]
        Jupyter -->|Scikit-Learn| Models[Random Forest & Isolation Forest Models]
        Models -->|Business Triage| RiskReports[Healthcare Risk & Economic Policy Dashboards]
    end
end
```

---

## 📂 Featured GitHub Repositories Showcase

Below is a detailed breakdown of my recent GitHub repositories covering **Cloud Computing**, **Machine Learning**, **Data Science**, and **AI Workflows**:

### 1. ☁️ Serverless Event-Driven Document Processing Pipeline on GCP
* **Repository Link:** [`https://github.com/iPablo26/data-sci-ai-cloud-project`](https://github.com/iPablo26/data-sci-ai-cloud-project)
* **Tech Stack:** GCP (Cloud Run, Pub/Sub, GCS, BigQuery), Terraform IaC, Docker, FastAPI, PyTest, Python.
* **Key Achievements:**
  - Automated cloud infrastructure provisioning using **Terraform (version ~> 5.0)** with strict IAM role bindings and automated API enablements.
  - Built a lightweight **FastAPI container service** on **Cloud Run** that processes file uploads automatically pushed by **Pub/Sub**.
  - Implemented OCR metadata extraction, keyword tagging, and word count analysis, streaming structured results directly into **Google BigQuery**.
  - Integrated PyTest unit testing with GCP service mocks to ensure 100% test coverage before cloud deployment.

---

### 2. 🏥 Healthcare Anomaly Detection & Maternal Risk Classifier
* **Repository Link:** [`https://github.com/iPablo26/anomaly-detection-and-model-evaluation`](https://github.com/iPablo26/anomaly-detection-and-model-evaluation)
* **Tech Stack:** Python, Scikit-Learn, Isolation Forest, Random Forest, Pandas, Seaborn, Matplotlib.
* **Key Achievements:**
  - Developed an unsupervised **Isolation Forest** model to detect data entry anomalies and extreme geographic isolation among nursing mothers in Nigeria.
  - Built a supervised **Random Forest** classification model optimized for high recall to identify mothers at risk of unassisted delivery.
  - Formulated a targeted deployment plan for mobile health clinics, prioritizing high-risk rural zones while operating under strict budget constraints.

---

### 3. 🎯 Business Risk-Centric Model Evaluation Framework ("Accuracy is a Trap")
* **Repository Link:** [`https://github.com/iPablo26/modelEvaluation-Python-DataScience`](https://github.com/iPablo26/modelEvaluation-Python-DataScience)
* **Tech Stack:** Python, Scikit-Learn, Cross-Validation, GridSearchCV, ROC-AUC, Pandas.
* **Key Achievements:**
  - Demonstrated why accuracy fails in asymmetric risk scenarios (e.g., misallocating government social security grants vs. missing vulnerable citizens).
  - Formulated a business-first evaluation methodology using **Precision ("The Frugal Score")**, **5-Fold Cross-Validation**, and **ROC-AUC curves**.
  - Applied hyperparameter optimization via **GridSearchCV** to socio-economic demographic data, achieving optimal trade-offs between grant leakage and social support reach.

---

### 4. 📈 End-to-End Machine Learning Pipeline & Financial Forecasting
* **Repository Link:** [`https://github.com/iPablo26/data-science-review-Python`](https://github.com/iPablo26/data-science-review-Python)
* **Tech Stack:** Scikit-Learn, Pipelines, ColumnTransformer, Supervised Regression, Random Forest Ensembles.
* **Key Achievements:**
  - Designed leak-free modular ML pipelines uniting `ColumnTransformer`, `OneHotEncoder`, `StandardScaler`, and Scikit-Learn `Pipeline`.
  - Built a supervised regression model predicting citizen monthly income in NGN (evaluated using MAE) and a poverty classification ensemble achieving **84.8% baseline accuracy**.
  - Extracted feature importance metrics to identify key socio-economic drivers of financial mobility across Nigerian households.

---

### 5. 📑 Socio-Economic Data Wrangling & Analytical Masterclass
* **Repository Link:** [`https://github.com/iPablo26/data-sceince-instruction`](https://github.com/iPablo26/data-sceince-instruction)
* **Tech Stack:** Python, Pandas, NumPy, Data Cleaning, Missing Data Imputation.
* **Key Achievements:**
  - Author of a 4-part modular data wrangling curriculum covering data auditing, missingness detection, demographic filtering, and multi-dimensional aggregations (`groupby`).
  - Implemented domain-specific missing value imputations and boundary validations across developmental economics and public health datasets.

---

## 📊 Summary of Repositories & Quick Links

| Repository | Focus Area | Key Technologies | Link |
| :--- | :--- | :--- | :--- |
| **`data-sci-ai-cloud-project`** | Cloud Infrastructure & AI Pipeline | GCP, Terraform, Cloud Run, BigQuery | [GitHub Repo](https://github.com/iPablo26/data-sci-ai-cloud-project) |
| **`anomaly-detection-and-model-evaluation`** | Anomaly Detection & Risk Modeling | Isolation Forest, Random Forest, Healthcare | [GitHub Repo](https://github.com/iPablo26/anomaly-detection-and-model-evaluation) |
| **`modelEvaluation-Python-DataScience`** | Model Evaluation & Risk Analysis | Precision/Recall, 5-Fold CV, ROC-AUC | [GitHub Repo](https://github.com/iPablo26/modelEvaluation-Python-DataScience) |
| **`data-science-review-Python`** | Production ML & Forecasting | Scikit-Learn Pipelines, Regression | [GitHub Repo](https://github.com/iPablo26/data-science-review-Python) |
| **`data-sceince-instruction`** | Data Wrangling & Data Cleaning | Pandas, NumPy, Missing Imputation | [GitHub Repo](https://github.com/iPablo26/data-sceince-instruction) |

---

## 📬 Contact & Professional Links

* 📧 **Email:** [peter.okwukogu@gmail.com](mailto:peter.okwukogu@gmail.com)
* 🌐 **GitHub Profile:** [github.com/iPablo26](https://github.com/iPablo26)
* 📄 **Complete Resume:** [Peter_Okwukogu_Resume.md](file:///Users/peterokwukogu/Documents/data_sci-ai-cloud-project/Resume/my-resume/Peter_Okwukogu_Resume.md)

---
*Developed with precision for roles in Data Science, Cloud Architecture, and AI/ML Engineering.*
