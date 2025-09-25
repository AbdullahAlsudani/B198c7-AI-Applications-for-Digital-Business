# AI-Powered Job Matching

This project implements an **AI-powered pipeline for resume screening and candidate-job matching** using public datasets from Kaggle.  
The system processes resumes (CVs), extracts structured information (skills, education, experience), and computes **eligibility scores** relative to job descriptions (JDs).

---

## 🚀 Project Overview
1. **CV Parsing** → Extract text from PDF/DOCX resumes.  
2. **Information Extraction** → Identify education, experience, skills, certifications.  
3. **Normalization** → Standardize degrees, skills (using ontologies like ESCO/O*NET).  
4. **Matching** → Compare candidate profiles with job descriptions using embeddings + rules.  
5. **Eligibility Scoring** → Produce a score and explanation for recruiters and applicants.  
6. **Secondary Analysis** → Compare datasets to measure how CV quality correlates with hiring decisions.

---

## 📂 Project Structure

```
job-matching-ai/
├── data/                 # raw and processed datasets
├── notebooks/            # exploration and prototyping
├── src/
│   ├── parsing/          # CV text parsing
│   ├── extraction/       # entity extraction (skills, edu, exp)
│   ├── normalization/    # cleaning & ontology mapping
│   ├── matching/         # eligibility scoring & ranking
│   ├── analysis/         # CV quality analysis
│   ├── ui/               # user interface (streamlit/gradio)
│   └── utils/            # helpers (logging, config)
├── config/
│   └── settings.yaml     # parameters & weights
├── tests/                # unit tests
└── main.py               # entrypoint
```

---

## 📊 Datasets

This project relies on **two public Kaggle datasets**:

1. **AI-Powered Resume Screening Dataset (2025)**  
   [Kaggle Link](https://www.kaggle.com/datasets/mdtalhask/ai-powered-resume-screening-dataset-2025)  

   Contains resumes and features designed for AI-based resume screening and skill extraction.

2. **Predicting Hiring Decisions in Recruitment Data**  
   [Kaggle Link](https://www.kaggle.com/datasets/rabieelkharoua/predicting-hiring-decisions-in-recruitment-data)  

   Provides structured recruitment data with labels on hiring decisions.

### 🔽 How to Download
```bash
# Install Kaggle CLI
pip install kaggle

# Configure your Kaggle API key (place kaggle.json in ~/.kaggle/)
# Download datasets:
kaggle datasets download -d mdtalhask/ai-powered-resume-screening-dataset-2025 -p data/ --unzip
kaggle datasets download -d rabieelkharoua/predicting-hiring-decisions-in-recruitment-data -p data/ --unzip
```

---

## 🛠️ Key Libraries

- **Parsing/OCR:** `pdfminer.six`, `PyMuPDF`, `pytesseract`  
- **NLP/IE:** `spaCy`, `dateparser`, `presidio`, `regex`  
- **Embeddings/ML:** `sentence-transformers`, `scikit-learn`, `xgboost`  
- **Data Handling:** `pandas`, `numpy`  
- **UI:** `streamlit` or `gradio`  
- **Config:** `pyyaml`  
- **Testing:** `pytest`  

---

## 🖥️ User Interface

A simple **Streamlit or Gradio app** will allow users to:

1. Upload a CV (PDF/DOCX).  
2. Upload or paste a Job Description.  
3. Receive:  
   - **Eligibility score** (0–100).  
   - **List of must-have skills** matched/missing.  
   - **Top contributing skills** to the score.  
   - **Recommendations** for improving the CV.  

---

## 📈 Secondary Analysis

The project also investigates **CV quality** as a factor in hiring decisions by:

- Creating a **CV Quality Index (CQI)** (length, structure, grammar, quantified achievements).  
- Comparing CQI with hiring outcomes in the "Predicting Hiring Decisions" dataset.  
- Evaluating correlations and biases.

---

## ✅ Next Steps

- Implement parsing and extraction modules.  
- Train/validate eligibility scoring models.  
- Build a demo UI for recruiters and applicants.  
- Document fairness and bias considerations.  

---

## 📜 License
This project uses datasets licensed by their respective Kaggle contributor mentioned in the datasets part in this file.

