# Task C2 Dataset — XSum (BBC News Extreme Summarisation)

- **Source:** Hugging Face Datasets: https://huggingface.co/datasets/EdinburghNLP/xsum
- **Citation:** S. Narayan, S. B. Cohen, and M. Lapata, "Don't Give Me the Details, Just the Summary! Topic-Aware Convolutional Neural Networks for Extreme Summarization," *EMNLP*, 2018.
- **How to obtain:** Loaded automatically in `C2_notebook.ipynb` via Hugging Face `datasets`:
```python
from datasets import load_dataset
xsum = load_dataset("EdinburghNLP/xsum")
```
