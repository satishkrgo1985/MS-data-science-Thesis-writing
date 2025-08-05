# Complaint Severity Classification using Interpretable Machine Learning

This repository contains the complete codebase developed as part of my master's thesis:

**"An interpretable ML-based framework to assess complaint severity and help banks prioritize urgent customer issues."**

## 🔍 Overview

Banks receive thousands of consumer complaints every day. However, most current systems treat all complaints equally or rely on keywords — missing truly urgent issues.

This project builds an interpretable ML pipeline that:

- Quantifies **Customer Frustration (CFS)** using sentiment + emotional cues
- Measures **Complaint Structure** using syntactic graph analysis
- Combines both into a **Composite Severity Score**
- Classifies complaints as **High, Medium, or Low Severity**
- Explains each prediction using **SHAP**

## 📁 Files Included

- `notebook.ipynb` – End-to-end workflow with all code and visualizations  
- `data/` – Cleaned subset of CFPB complaint narratives (if applicable)  
- `models/` – Saved ML models (optional)  
- `outputs/` – Graphs, SHAP plots, and performance charts  
- `README.md` – Project summary  

## 💡 Techniques Used

- Natural Language Processing (NLP)
- TF-IDF, Empath, VADER, TextBlob
- Dependency Parsing (spaCy)
- XGBoost, LightGBM, Logistic Regression
- SHAP (SHapley Additive exPlanations)

## 📈 Results

- Accuracy: **99.8%**
- Macro F1-Score: **0.9842**
- Class-wise performance balanced across all severity levels

## ✅ Key Contribution

This framework allows banks to:
- Identify high-severity issues early
- Explain model decisions to regulators
- Prioritize complaint resolution transparently

## 📜 License

This repository is for academic and research use. Attribution required if reused.

