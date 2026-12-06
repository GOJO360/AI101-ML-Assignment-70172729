# Task C3 Dataset — Flickr8k

- **Source:** Kaggle: https://www.kaggle.com/datasets/adityajn105/flickr8k
- **Citation:** M. Hodosh, P. Young, and J. Hockenmaier, "Framing image description as a ranking task: Data, models and evaluation metrics," *JAIR*, vol. 47, pp. 853–899, 2013.
- **Contents:** `Images/` (8,091 JPG images) and `captions.txt` (40,455 captions). Cached CNN `.npy` feature arrays and raw images are excluded from Git via `.gitignore`.
- **How to obtain:**
```bash
kaggle datasets download -d adityajn105/flickr8k --unzip -p data/
```
Or automatically via `kagglehub.dataset_download("adityajn105/flickr8k")` in `C3_notebook.ipynb`.
