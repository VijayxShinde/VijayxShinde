# Vijay Shinde

**AI/ML & Data Engineer · B.E. Computer Engineering**

I build end-to-end machine learning, data engineering, and agentic AI systems — from raw ingestion pipelines and leakage-free modeling to streaming inference and live web apps.

[LinkedIn](https://www.linkedin.com/in/vijay-shinde-1a6b58292) · [GitHub](https://github.com/VijayxShinde) · [Portfolio](https://vijayxshinde.github.io/) · [ORCID](https://orcid.org/0009-0007-6962-0274) · [Email](mailto:vijayxshinde@gmail.com)

---

## About Me

I’m a Computer Engineering graduate who likes taking ML ideas all the way to working software. Most of my time goes into combining data pipelines, predictive models, explainability, and practical user interfaces rather than stopping at a notebook.

Across my projects I focus on:
- Clean data pipelines with strict data-leakage checks and proper time-based evaluation
- Classical ML, time-series forecasting, and explainable risk scoring
- Streaming data architectures (Kafka, Spark, Airflow) and cloud storage (AWS S3 & EC2)
- Tool-calling AI assistants grounded in real model outputs instead of guesswork
- Automated tests, Dockerized setups, and clear documentation

---

## Featured Projects

### 1. ResilientSupply AI — Supply Chain Disruption Prediction & Agentic Mitigation

[![GitHub Repository](https://img.shields.io/badge/GitHub-Repository-black)](https://github.com/VijayxShinde/ResilientAI-SupplyChain-With-AgenticAI)
[![License: AGPL v3](https://img.shields.io/badge/License-AGPL_v3-blue.svg)](https://github.com/VijayxShinde/ResilientAI-SupplyChain-With-AgenticAI/blob/main/LICENSE)

An end-to-end supply chain risk platform that predicts shipment disruptions in real time, forecasts upcoming delay windows, and uses a tool-calling Gemini copilot to compare concrete mitigation options.

**What it does**
- Orchestrates raw multi-table ingestion and batch ETL into **AWS S3** with **Apache Airflow** and **PySpark**
- Enforces strict zero-leakage guardrails (lagged rolling features, chronological train/replay splits, automated pytest checks)
- Trains and benchmarks classification (`will_be_disrupted`) and regression (`shipping_delay_days`) models using **PySpark MLlib** & **Scikit-learn**
- Replays held-out shipment telemetry through **Apache Kafka** and **Spark Structured Streaming** for live risk scoring
- Combines live ML alerts with real-world disruption signals (**GDELT** news, **GDACS** disasters, and **Open-Meteo** port weather)
- Runs a **12-week Holt-Winters forecast** with 80% confidence bands and a **Gemini Agentic Copilot** backed by 5 model-driven what-if tools (rerouting, supplier switching, and ranked cost/delay/CO₂ trade-offs)
- Packaged with **Docker Compose** for deployment on **AWS EC2** with an interactive **Streamlit** command center

**Stack:** `Python` `PySpark` `Spark Structured Streaming` `Apache Kafka` `Apache Airflow` `Scikit-learn` `Google Gemini (Tool Calling)` `AWS S3` `AWS EC2` `Docker` `Streamlit` `Plotly` `Pytest`

---

### 2. AI-Driven Risk Prediction and Mitigation Framework

[![Live Demo](https://img.shields.io/badge/Live-Demo-blue)](https://ai-risk-prediction-framework.streamlit.app/)
[![GitHub Repository](https://img.shields.io/badge/GitHub-Repository-black)](https://github.com/VijayxShinde/ai-risk-prediction-framework)

An end-to-end application for predicting, explaining, and analyzing project delivery risks from Jira-style ticket data.

**What it does**
- Multi-tier (Low / Medium / High) risk classification with **XGBoost**
- Per-prediction **SHAP** explainability and **Isolation Forest** anomaly detection
- **Prophet** time-series forecasting and **spaCy** NLP ticket analysis
- Interactive What-If scenario simulation and AI-assisted mitigation suggestions
- **Jira REST API & OAuth** integration with SQLite authentication and audit trails

**Stack:** `Python` `XGBoost` `Scikit-learn` `SHAP` `Prophet` `spaCy` `Pandas` `NumPy` `Streamlit` `SQLite` `Jira REST API`

---

## Technical Skills

- **Languages:** `Python` `SQL` `Java` `C++` `R` `Linux` `Git`
- **Machine Learning & GenAI:** `Scikit-learn` `XGBoost` `PySpark MLlib` `SHAP` `Prophet` `Time-Series Forecasting` `NLP` `Agentic AI & Tool Calling (Gemini)` `Explainable AI`  
  *(Academic & guided exposure: `PyTorch` `TensorFlow` `Keras` `Hugging Face`)*
- **Data Engineering & Streaming:** `Apache Spark` `Spark Structured Streaming` `Apache Kafka` `Apache Airflow` `Apache Hadoop` `Apache Hive` `Pandas` `NumPy` `PyArrow` `PostgreSQL` `MySQL`
- **Cloud & DevOps:** `AWS EC2` `AWS S3` `AWS IAM` `AWS Lambda` `AWS SageMaker` `AWS CloudFormation` `AWS CloudWatch` `Docker` `Docker Compose` `Pytest`
- **Security & Networking:** `Network Security` `Wireshark` `Nmap` `Burp Suite` `Splunk` `ELK Stack` `SQLi & XSS Testing` `Digital Forensics`

---

## Experience

### Cyber Security Intern — CODTECH IT Solutions
*December 2024 – January 2025*

- Built Python and C++ security utilities, including file integrity monitoring and AES-256 encryption helpers
- Developed SQL injection and XSS testing scripts alongside a modular penetration-testing toolkit
- Analyzed network traffic and logs using Wireshark, Nmap, Burp Suite, Splunk, and the ELK Stack

### Internet of Things Intern — Symphonix IT Services LLP
*July 2022 – August 2022*

- Programmed Arduino-based embedded prototypes integrating temperature, motion, gas, IR, and ultrasonic sensors
- Built lightweight web-controlled monitoring dashboards and calibrated circuits for better sensor reliability

---

## Education

- **Sinhgad College of Engineering** — B.E. in Computer Engineering *(Sep 2023 – Jun 2026)*
- **Government Polytechnic, Yavatmal** — Diploma in Computer Engineering *(Aug 2020 – Jun 2023)*

---

## Certifications & Training

- AWS Cloud Quest: Machine Learning *(Training Badge)*
- AWS Cloud Quest: Cloud Practitioner *(Training Badge)*
- AWS Academy Graduate — Cloud Foundations
- EC-Council Digital Forensics Essentials
- Google AI Essentials
- Google Cybersecurity Certificates *(Foundations of Cybersecurity, Manage Security Risks, Networks & Network Security)*

> *Note: AWS Cloud Quest and AWS Academy items are hands-on training badges, not AWS Associate/Professional exam certifications.*

---

## Achievement

- **Third Prize — IdeaSpark Competition**

---

## What I’m Working On Right Now

- Deploying and scaling real-time ML pipelines on AWS EC2 + S3 with Docker
- Building FastAPI model-serving backends and MLflow experiment tracking
- Deepening PyTorch, transformer fundamentals, and retrieval/tool-grounded LLM workflows
- Writing stronger tests, cleaner evaluation loops, and reproducible data projects

---

## Connect

- **LinkedIn:** https://www.linkedin.com/in/vijay-shinde-1a6b58292
- **GitHub:** https://github.com/VijayxShinde
- **Portfolio:** https://vijayxshinde.github.io/
- **ORCID:** https://orcid.org/0009-0007-6962-0274
- **Email:** vijayxshinde@gmail.com

Open to roles in **Applied Machine Learning, Data Engineering, MLOps, Generative AI, and Software Engineering**.
