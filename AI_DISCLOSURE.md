# AI Use Disclosure — AI-101 ML Assignment (All 9 Tasks)

**Student:** Saad Wasim | **Roll No.:** 70172729 | **Section:** BS-RAI Section A

In accordance with Section 7 of the AI-101 assignment specification, all generative AI assistance used across the nine tasks is disclosed below and matches the AI Use Disclosure section in each task's report.

---

### Task A1 — Breast Cancer Diagnosis
I used Gemini for generating the structured Jupyter notebook boilerplate, plotting scripts, and LaTeX report formatting for Task A1. The following parts were generated or substantially assisted by AI: initial code templates for EDA, 5-fold GridSearchCV pipelines, threshold study, correlated-feature ablation, and drafting the IEEE LaTeX structure from my executed notebook outputs. I verified this content by running every notebook cell top-to-bottom on Google Colab, checking all metrics, confusion matrices, and figures against the dataset and scikit-learn documentation. All experiments, results, and analysis in this report were produced and checked by me, and I take full responsibility for this work.

### Task A2 — Concrete Compressive Strength
I used Gemini for generating the structured Jupyter notebook boilerplate, leakage-free scikit-learn pipeline templates, and IEEE LaTeX report formatting for Task A2. I verified all code by running every notebook cell top-to-bottom on Google Colab, checking all cleaning counts, CV/test metrics, residuals, and feature importances myself. All experiments, results, and analysis in this report come verbatim from my executed notebook outputs, and I take full responsibility for this work.

### Task A3 — Dry Bean Variety Recognition
I used Gemini to generate the structured Jupyter notebook boilerplate, zero-leakage scikit-learn pipeline templates, and IEEE LaTeX report formatting for Task A3. I verified all code by executing every cell top-to-bottom on Google Colab, inspecting cleaning counts, validation/test metrics, confusion matrix errors, and PCA outputs myself. All numbers and figures in this report come verbatim from my executed notebook outputs, and I take full responsibility for this work.

### Task B1 — Fraudulent Job Posting Detection
I used Gemini to design the zero-leakage scikit-learn `ColumnTransformer` + `Pipeline` code, validation threshold-tuning helpers, and IEEE LaTeX report formatting for Task B1. I ran every cell myself on Google Colab, inspected cleaning counts, model metrics, ablation deltas, LR coefficients, and false positives, and take full responsibility for this work.

### Task B2 — Wine Critic Score Prediction
I used Gemini to design the deduplication audit, zero-leakage scikit-learn `ColumnTransformer` + `Pipeline` code, 3-way ablation, and IEEE LaTeX report formatting for Task B2. I ran every cell myself on Google Colab, inspected all deduplication counts, test metrics, Ridge coefficients, score-band errors, and leakage results, and take full responsibility for this work.

### Task B3 — Clothing Review Star Rating
I used Gemini to design the zero-leakage scikit-learn `ColumnTransformer` + `Pipeline`, class-weighting experiments, 3-way ablation, 3-class re-framing code, and IEEE LaTeX report formatting for Task B3. I ran every cell myself on Google Colab, verified all leakage exclusions, metrics, confusion matrices, and misclassified review texts, and take full responsibility for this work.

### Task C1 — English-to-Urdu Machine Translation
I used Gemini to design the OPUS-100 cleaning pipeline, SentencePiece BPE training, PyTorch BiGRU + Luong Attention architecture, beam search decoder, MarianMT evaluation, automated error audit, and IEEE LaTeX report formatting for Task C1. I executed every notebook cell myself on Google Colab (Tesla T4 GPU), verified all training logs, BLEU/chrF metrics, error rates, and qualitative Urdu translations, and take full responsibility for this work.

### Task C2 — Abstractive News Summarisation (XSum)
I used Gemini to design the XSum cleaning and sampling pipeline, shared SentencePiece BPE tokeniser, PyTorch BiLSTM + Luong Attention architecture, `t5-small` fine-tuning loop, ROUGE and truncation-bucket evaluation code, and IEEE LaTeX report formatting for Task C2. I executed every notebook cell myself on Google Colab (Tesla T4 GPU), verified all training logs, ROUGE scores, and qualitative outputs, and am personally performing the manual 20-summary hallucination judgement in Cell 18 without AI assistance. I take full responsibility for this work.

### Task C3 — Image Captioning on Flickr8k
I used Gemini to design the Flickr8k by-image splitting pipeline, frozen CNN feature-caching script, PyTorch MergeCaptionModel (ResNet-50 and EfficientNet-B0), beam-search decoder, zero-shot BLIP evaluation, category error audit, and IEEE LaTeX report formatting for Task C3. I executed every notebook cell myself on Google Colab (Tesla T4 GPU), verified all split counts, loss curves, BLEU-1–4 scores, distinct-word counts, category error rates, and qualitative test images, and take full responsibility for this work.
