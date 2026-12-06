# Task C1 Dataset — OPUS-100 (English–Urdu)

- **Source:** Hugging Face Datasets: https://huggingface.co/datasets/Helsinki-NLP/opus-100 (config `en-ur`)
- **Pretrained Comparison Model:** https://huggingface.co/Helsinki-NLP/opus-mt-en-ur
- **How to obtain:** Loaded automatically in `C1_notebook.ipynb` via Hugging Face `datasets`:
```python
from datasets import load_dataset
en_ur = load_dataset("Helsinki-NLP/opus-100", "en-ur")
```
