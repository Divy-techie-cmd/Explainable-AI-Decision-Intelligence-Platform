
<!-- ===================================================== -->
<!-- ENTERPRISE RAG QUALITY | PREMIUM ANIMATED README -->
<!-- ===================================================== -->

<div align="center">

# 🧠 ENTERPRISE RAG QUALITY

### ⚡ Retrieval-Augmented Generation Quality Prediction

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&duration=3000&pause=1000&color=00D9FF&center=true&vCenter=true&width=800&lines=Predicting+RAG+Answer+Groundedness;Retrieval+Quality+Analysis;Machine+Learning+%7C+NLP+%7C+AI;Building+Reliable+AI+Systems" alt="Typing Animation"/>

<br/>

<img src="https://img.shields.io/badge/Python-3.10%2B-blue?style=for-the-badge&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/Machine-Learning-orange?style=for-the-badge&logo=scikitlearn&logoColor=white"/>
<img src="https://img.shields.io/badge/RAG-Quality-purple?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Streamlit-Dashboard-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white"/>

<br/><br/>

**An end-to-end machine learning classification system for estimating answer groundedness using retrieval metadata and engineered features.**

<br/>

</div>

---

## 🚀 Project Overview

Enterprise RAG Quality is a machine learning classification project designed to predict whether an answer is grounded based on retrieval-related metadata.

The project generates **2,000 synthetic records** and predicts the `answer_grounded` target using multiple classification algorithms.

> **Important:** This project does not implement actual vector search, document retrieval, or LLM inference. It uses synthetic data to evaluate how well machine learning models recover simulated patterns. Results do not represent real-world RAG performance.

---

## ✨ Key Features

<table>
<tr>
<td width="50%">

### 🧠 Machine Learning
- Logistic Regression
- Random Forest
- Extra Trees
- Gradient Boosting
- ROC-AUC model selection

</td>
<td width="50%">

### 📊 Analytics Dashboard
- Interactive prediction form
- Model performance analytics
- Data visualizations
- CSV download
- Prediction interface

</td>
</tr>
<tr>
<td width="50%">

### ⚙️ Feature Engineering
- Retrieval score × chunks
- Document freshness
- Retrieval metadata analysis
- Synthetic dataset generation

</td>
<td width="50%">

### 📁 Model Management
- Model comparison
- 3-fold cross-validation
- Best model selection
- Saved model artifacts
- Automated output generation

</td>
</tr>
</table>

---

## 🔬 Input Features

| Feature | Description |
|---|---|
| `retrieval_score` | Retrieval relevance score |
| `chunks_retrieved` | Number of retrieved chunks |
| `query_length` | Length of user query |
| `doc_age_days` | Age of retrieved document in days |

### ⚡ Engineered Features

```python
score_chunks = retrieval_score * chunks_retrieved

freshness = 1 / (1 + doc_age_days)
```

---

## 🏗️ Machine Learning Workflow

```mermaid
flowchart TD
    A["📥 Synthetic Data Generation"] --> B["🧹 Data Loading"]
    B --> C["⚙️ Feature Engineering"]
    C --> D["✂️ Train-Test Split"]
    D --> E["🤖 Train Classification Models"]
    E --> F["📊 3-Fold Cross Validation"]
    F --> G["🏆 Best Model Selection"]
    G --> H["📈 Held-Out Test Evaluation"]
    H --> I["💾 Save Model & Results"]
    I --> J["🌐 Streamlit Dashboard"]

    style A fill:#164e63,color:#fff
    style G fill:#166534,color:#fff
    style J fill:#6b21a8,color:#fff
```

---

## 🤖 Models Compared

| Algorithm | Purpose |
|---|---|
| Logistic Regression | Linear classification baseline |
| Random Forest | Ensemble classification |
| Extra Trees | Randomized tree ensemble |
| Gradient Boosting | Sequential boosting classification |

**Model selection:** The model with the highest 3-fold cross-validated ROC-AUC is selected as the best model. Its performance is then evaluated on the held-out test dataset.

---

## 📊 Model Evaluation

The project generates:

- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- Confusion matrix
- Model comparison leaderboard

All generated results are saved inside the `outputs/` directory.

---

## 🖥️ Dashboard Preview

<div align="center">

<img src="https://placehold.co/1000x500/0d1117/00d9ff?text=Enterprise+RAG+Quality+Dashboard+Preview" width="90%" alt="Enterprise RAG Quality Dashboard"/>

**Interactive Streamlit Prediction Dashboard**

</div>

Replace this placeholder with your actual Streamlit dashboard screenshot.

---

## 📂 Project Structure

```text
Enterprise-RAG-Quality/
│
├── README.md
├── app.py
├── main.py
├── requirements.txt
├── LICENSE
├── .gitignore
│
├── outputs/
│   └── .gitkeep
│
└── src/
    ├── __init__.py
    ├── generate_data.py
    ├── data_loader.py
    └── model.py
```

---

## ⚡ Installation & Execution

### 1. Clone Repository

```bash
git clone https://github.com/Divya-techie-cmd/Enterprise-RAG-Quality.git

cd Enterprise-RAG-Quality
```

### 2. Create Virtual Environment

```bash
python -m venv .venv
```

### 3. Activate Environment

**Windows:**

```bash
.venv\Scripts\activate
```

**macOS / Linux:**

```bash
source .venv/bin/activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Generate Synthetic Dataset

```bash
python -m src.generate_data
```

### 6. Train & Evaluate Models

```bash
python main.py
```

### 7. Launch Dashboard

```bash
streamlit run app.py
```

---

## 🛠️ Technology Stack

<div align="center">

<img src="https://skillicons.dev/icons?i=python,sklearn,numpy,pandas,git,github,vscode" alt="Technology Stack"/>

<br/><br/>

<img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white"/>
<img src="https://img.shields.io/badge/Matplotlib-11557C?style=flat-square"/>
<img src="https://img.shields.io/badge/Joblib-3776AB?style=flat-square"/>

</div>

---

## 🎯 Project Objectives

- Understand RAG retrieval quality signals.
- Explore answer groundedness prediction.
- Apply feature engineering to retrieval metadata.
- Compare multiple classification algorithms.
- Optimize model selection using cross-validation.
- Evaluate classification performance.
- Build an interactive ML prediction dashboard.
- Generate reproducible model evaluation reports.

---

## 👨‍💻 Author

<div align="center">

### Divytosh Upadhyay

**AI Engineer | Machine Learning | Data Science | Generative AI**

<a href="https://github.com/Divya-techie-cmd">
<img src="https://img.shields.io/badge/GitHub-Divya--techie--cmd-181717?style=for-the-badge&logo=github"/>
</a>

<a href="https://linkedin.com/in/divytosh-upadhyay-250387290">
<img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin"/>
</a>

<br/><br/>

**Building intelligent systems through Machine Learning, Generative AI and Automation.**

</div>

---

<div align="center">

### ⭐ If you find this project useful, consider giving it a star!

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:00D9FF,100:7B2FF7&height=120&section=footer" width="100%"/>

</div>
