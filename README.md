
<div align="center">

# 🌐 AYO TradeFlow

### AI-Powered Import & Export Management System

**Document Intelligence • Predictive Analytics • Full Stack • DevOps**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)

![Machine Learning](https://img.shields.io/badge/Machine_Learning-FF6F00?style=for-the-badge&logo=scikitlearn&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=for-the-badge&logo=ollama&logoColor=white)

---

[Overview](#-project-overview) •
[Features](#-key-features) •
[Architecture](#-system-architecture) •
[Technologies](#-technology-stack) •
[DevOps](#-devops--cicd)

</div>

## 🚀 Project Overview

**AYO TradeFlow** is an intelligent web-based platform designed to automate, centralize and optimize international import and export operations.

Developed during an engineering internship at **STE EXPORTUNS**, the platform combines artificial intelligence, document processing, predictive analytics and modern software engineering to address real-world business challenges.

The system transforms commercial documents into structured data and supports operational decision-making through machine learning.

## 🎯 Project Objectives

- Automate manual data entry from commercial documents.
- Centralize import and export operations.
- Reduce repetitive administrative tasks.
- Predict delivery delays and assess operational risks.
- Improve data consistency and validation.
- Support data-driven business decisions.
- Improve software reliability through automated testing.

## ✨ Key Features

### 📦 Import & Export Management

- Import and export operation management.
- Customer and supplier management.
- Operation status tracking.
- Commercial document management.
- Centralized business dashboard.
- Manual and automated data entry.

### 🧠 Document Intelligence

An intelligent document processing pipeline combining OCR, document parsing and Large Language Models.

| Document format | Technology |
| :--- | :--- |
| Images | PaddleOCR |
| Scanned PDF | PyMuPDF & PaddleOCR |
| Digital PDF | PyMuPDF |
| Excel (.xlsx) | OpenPyXL |
| CSV | Python CSV |

The extracted information is processed using **Llama 3.2 through Ollama**, structured into business fields and validated using Pydantic.

Users can review and correct extracted information before confirming an operation.

### 📊 Machine Learning & Predictive Analytics

- Delivery delay prediction.
- Operational risk assessment.
- Historical data preprocessing.
- Feature engineering.
- Predictive model training and evaluation.
- Integration of trained models into the backend.

### 🔐 Authentication & Data Validation

- JWT-based authentication.
- REST API integration.
- Structured data validation.
- Business rule validation.
- PostgreSQL data persistence.

## 🤖 Document AI Pipeline

```mermaid
flowchart TD
    A["📄 Document Upload"] --> B{"Document Format"}
    B -->|Image| C["PaddleOCR"]
    B -->|Scanned PDF| D["PyMuPDF + PaddleOCR"]
    B -->|Digital PDF| E["PyMuPDF"]
    B -->|Excel| F["OpenPyXL"]
    B -->|CSV| G["CSV Parser"]

    C --> H["Extracted Content"]
    D --> H
    E --> H
    F --> H
    G --> H

    H --> I["Ollama - Llama 3.2"]
    I --> J["Structured JSON"]
    J --> K["Pydantic Validation"]
    K --> L["User Review"]
    L --> M[("PostgreSQL")]
```

### Extracted Business Fields

| # | Field |
|---|---|
| 01 | Operation reference |
| 02 | Operation type |
| 03 | Product |
| 04 | Quantity |
| 05 | Unit price |
| 06 | Currency |
| 07 | Operation status |
| 08 | Country of origin |
| 09 | Destination country |
| 10 | Operation date |
| 11 | Delivery date |

## 🏗 System Architecture

```mermaid
flowchart TD
    U["User"] --> F["React Frontend"]
    F -->|REST API| B["Django REST Framework"]
    B --> A["Authentication - JWT"]
    B --> O["Business Logic"]
    B --> D["Document AI Engine"]
    B --> ML["Machine Learning Engine"]

    D --> OCR["OCR & Document Parsing"]
    OCR --> LLM["Ollama / Llama 3.2"]
    LLM --> V["Pydantic Validation"]

    ML --> SK["Scikit-learn / XGBoost"]

    O --> DB[("PostgreSQL")]
    V --> O

    CI["GitHub Actions"] --> T["Pytest"]
    T --> DK["Docker Build"]
    DK --> GH["GitHub Container Registry"]
```

## 🛠 Technology Stack

<div align="center">

### Frontend

<img src="https://skillicons.dev/icons?i=react,js,html,css,vite" />

### Backend & Database

<img src="https://skillicons.dev/icons?i=python,django,postgres" />

### Artificial Intelligence & Data Science

<img src="https://skillicons.dev/icons?i=py,sklearn,pytorch" />

### DevOps & Development Tools

<img src="https://skillicons.dev/icons?i=docker,github,githubactions,git,pycharm,vscode" />

</div>

| Category | Technologies |
| :--- | :--- |
| Frontend | React, JavaScript, Vite |
| Backend | Python, Django, Django REST Framework |
| Database | PostgreSQL |
| Machine Learning | Scikit-learn, XGBoost |
| OCR | PaddleOCR |
| Document Processing | PyMuPDF, OpenPyXL, CSV |
| Generative AI | Ollama, Llama 3.2 |
| Data Validation | Pydantic |
| Authentication | JWT |
| Testing | Pytest |
| Containerization | Docker |
| CI/CD | GitHub Actions |
| Container Registry | GitHub Container Registry |
| Version Control | Git, GitHub |

## 🔬 Research & Experimentation

Several document intelligence approaches were explored during development:

- Tesseract OCR.
- PaddleOCR.
- LayoutLMv3.
- Transfer learning and fine-tuning.
- Synthetic document generation.
- OCR and LLM integration.

The LayoutLMv3 approach was evaluated but showed limitations when processing unfamiliar document layouts with a limited training dataset.

The final document processing pipeline combines OCR, format-specific document parsing, local LLM inference and structured data validation.

## ⚙️ DevOps & CI/CD

The project integrates software engineering practices to improve reproducibility, maintainability and reliability.

```mermaid
flowchart LR
    A["Developer"] --> B["Git Push"]
    B --> C["GitHub Actions"]
    C --> D["Automated Tests"]
    D --> E["Docker Build"]
    E --> F["Container Registry"]
```

### Continuous Integration

- Automated dependency installation.
- Django system checks.
- Automated testing with Pytest.
- Early detection of software regressions.

### Continuous Delivery

- Backend and frontend containerization.
- Automated Docker image builds.
- Docker image publication to GitHub Container Registry.
- Reproducible application environments.

## 🧪 Software Testing

![Pytest](https://img.shields.io/badge/Pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white)

Automated tests focus on:

- Document data validation.
- Business field validation.
- Operation status normalization.
- Input consistency.
- Detection of invalid business data.

## 💡 Engineering Contributions

- Full-stack application development.
- Integration of artificial intelligence into business workflows.
- Multi-format document processing.
- Local LLM integration.
- Machine learning model development and integration.
- Automated software testing.
- Containerization and CI/CD implementation.

## 🔮 Future Improvements

- Expand the document training and evaluation datasets.
- Improve extraction robustness across document layouts.
- Introduce advanced model monitoring.
- Implement automated production deployment.
- Extend multilingual document processing.
- Improve business analytics and reporting.

## 👨‍💻 Author

**Ayoub BOUAZIZ**

AI & Big Data Engineering Student

🎓 ISGA — Rabat, Morocco

🏢 Engineering Internship — STE EXPORTUNS

[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/ayoubinto)

---

<div align="center">

### 🌐 AYO TradeFlow

**Transforming international trade through Artificial Intelligence.**

Made with Python, Artificial Intelligence & Software Engineering.

</div>
