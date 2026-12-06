# AI-101 Machine Learning Assignment — Training ML Models on Three Data Modalities

| Field | Details |
| :--- | :--- |
| **Student Name** | Saad Wasim |
| **Roll Number** | 70172729 |
| **Section** | BS-RAI Section A |
| **Course** | AI-101: Introduction to Artificial Intelligence (Fall 2026) |
| **Institution** | Department of Intelligent Systems, The University of Lahore |
| **Instructor** | Dr. Muhammad Awais, AI Architect |
| **Repository** | https://github.com/GOJO360/AI101-ML-Assignment-70172729 |

## Graded vs. Bonus Tasks (All 9 Completed)

- **Graded Tasks (1 per pool — 30 marks):** `A1`, `B2`, `C3` *(update these 3 IDs before submission if you prefer a different graded trio)*
- **Bonus Tasks (6 remaining tasks — up to +5 bonus marks):** `A2`, `A3`, `B1`, `B3`, `C1`, `C2`

| Pool | Task ID | Role | Title | Notebook | Report PDF |
| :--- | :---: | :---: | :--- | :--- | :--- |
| **Pool A** (Numerical) | **A1** | **Graded** | Breast Cancer Diagnosis | [A1_notebook.ipynb](A1_Breast_Cancer/A1_notebook.ipynb) | [70172729_A1_Report.pdf](A1_Breast_Cancer/report/70172729_A1_Report.pdf) |
| Pool A (Numerical) | A2 | Bonus | Concrete Compressive Strength | [A2_notebook.ipynb](A2_Concrete_Strength/A2_notebook.ipynb) | [70172729_A2_Report.pdf](A2_Concrete_Strength/report/70172729_A2_Report.pdf) |
| Pool A (Numerical) | A3 | Bonus | Dry Bean Variety Recognition | [A3_notebook.ipynb](A3_Dry_Bean/A3_notebook.ipynb) | [70172729_A3_Report.pdf](A3_Dry_Bean/report/70172729_A3_Report.pdf) |
| Pool B (Mixed) | B1 | Bonus | Fraudulent Job Posting Detection | [B1_notebook.ipynb](B1_Fake_Job_Postings/B1_notebook.ipynb) | [70172729_B1_Report.pdf](B1_Fake_Job_Postings/report/70172729_B1_Report.pdf) |
| **Pool B** (Mixed) | **B2** | **Graded** | Wine Critic Score Prediction | [B2_notebook.ipynb](B2_Wine_Reviews/B2_notebook.ipynb) | [70172729_B2_Report.pdf](B2_Wine_Reviews/report/70172729_B2_Report.pdf) |
| Pool B (Mixed) | B3 | Bonus | Clothing Review Star Rating | [B3_notebook.ipynb](B3_Clothing_Reviews/B3_notebook.ipynb) | [70172729_B3_Report.pdf](B3_Clothing_Reviews/report/70172729_B3_Report.pdf) |
| Pool C (Seq2Seq) | C1 | Bonus | English-to-Urdu Machine Translation | [C1_notebook.ipynb](C1_English_Urdu_Translation/C1_notebook.ipynb) | [70172729_C1_Report.pdf](C1_English_Urdu_Translation/report/70172729_C1_Report.pdf) |
| Pool C (Seq2Seq) | C2 | Bonus | Abstractive News Summarisation (XSum) | [C2_notebook.ipynb](C2_News_Summarisation/C2_notebook.ipynb) | [70172729_C2_Report.pdf](C2_News_Summarisation/report/70172729_C2_Report.pdf) |
| **Pool C** (Seq2Seq) | **C3** | **Graded** | Image Captioning on Flickr8k | [C3_notebook.ipynb](C3_Image_Captioning/C3_notebook.ipynb) | [70172729_C3_Report.pdf](C3_Image_Captioning/report/70172729_C3_Report.pdf) |

## Repository Structure

```text
AI101-ML-Assignment-70172729/
├── README.md
├── AI_DISCLOSURE.md
├── requirements.txt
├── .gitignore
├── A1_Breast_Cancer/
│   ├── A1_notebook.ipynb
│   ├── report/
│   │   ├── 70172729_A1_Report.pdf
│   │   └── source/
│   ├── figures/
│   └── data/README.md
├── A2_Concrete_Strength/           (same layout)
├── A3_Dry_Bean/                    (same layout)
├── B1_Fake_Job_Postings/           (same layout)
├── B2_Wine_Reviews/                (same layout)
├── B3_Clothing_Reviews/            (same layout)
├── C1_English_Urdu_Translation/    (same layout)
├── C2_News_Summarisation/          (same layout)
└── C3_Image_Captioning/            (same layout)
```

## How to Run

1. **Environment setup (Python 3.11):**
   ```bash
   python3.11 -m venv venv
   source venv/bin/activate   # Windows: venv\Scripts\activate
   pip install -r requirements.txt
   ```
2. **Datasets:** Raw datasets and cached feature/checkpoint files (> 50 MB) are excluded from Git via `.gitignore`. See each task's `data/README.md` for exact download instructions (UCI via `ucimlrepo`, Kaggle via `kagglehub`/Kaggle CLI, and Hugging Face via `datasets`).
3. **Execution & Reproducibility:**
   - Every notebook uses fixed global seed `SEED = 42` and zero-leakage preprocessing pipelines fitted strictly on the training split.
   - **Pool A & Pool B** run on CPU (Google Colab CPU or local).
   - **Pool C (C1, C2, C3)** requires a GPU (executed on Google Colab Tesla T4 GPU).
