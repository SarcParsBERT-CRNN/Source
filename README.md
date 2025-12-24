# SarcParsBERT-CRNN
**Persian Sarcasm Detection in Social Networks using ParsBERT + CRNN (CNN+RNN)**

SarcParsBERT-CRNN is a deep-learning pipeline for **sarcasm detection in Persian social-media text**. The approach combines a transformer encoder (**ParsBERT**) with a **CRNN** classifier (a CNN block followed by an RNN block), optionally enhanced with an **attention** layer, to predict whether a post is *sarcastic* or *non-sarcastic*.

This README is written to be **Zenodo-ready**: it includes installation guidance, reproducibility notes, and citation templates.

---

## Highlights
- Persian-focused sarcasm detection for social-network text
- Transformer encoder: **ParsBERT**
- Sequence classifier: **CRNN** (CNN + (Bi)LSTM/GRU) + optional attention
- Notebook-first workflow (training/fine-tuning in Jupyter)
- Reproducibility checklist for Zenodo releases

---

## Repository origin
This project is associated with the following public repository (used as a reference/starting point and/or upstream inspiration):

- `hassanzadehmahdi/Sarcasm-detection-in-social-networks-in-Persian-language` (GitHub)

The upstream repo contains (at minimum) these items:  
- `parsbert-fine-tune.ipynb`  
- `ParsBert-deep-network.ipynb`  
- `Attention_Class.py`  
- `LICENSE` (MIT) citeturn0search0turn0search2turn0search5

> If your team forked or modified the upstream code, **keep a clear provenance note**: what came from upstream vs. what your team added/changed.

---

## Method overview (high-level)
Typical flow:

1. **Text preprocessing** (Persian normalization, social-media cleaning)
2. **Tokenization** using ParsBERT tokenizer
3. **Contextual encoding** with ParsBERT (token-level representations)
4. **CNN block** to capture local patterns (n-gram-like features)
5. **RNN block** (BiLSTM/BiGRU) to capture long-range dependencies
6. *(Optional)* **Attention** to emphasize informative tokens/spans
7. **Classification head** → probability of sarcasm

---

## Requirements
You can run this project using **either** TensorFlow/Keras or PyTorch, depending on how your team implemented the CRNN head.  
The upstream repo includes a Keras-style attention layer implementation (`Attention_Class.py`), so **TensorFlow/Keras is a common choice**. citeturn0search5

### Recommended environment
- Python: 3.9+
- Jupyter: latest stable

### Example `requirements.txt`
Adjust based on your actual code:

```txt
transformers>=4.40
tensorflow>=2.12
keras>=2.12
scikit-learn>=1.3
pandas>=2.0
numpy>=1.24
tqdm>=4.66
matplotlib>=3.7
jupyter>=1.0
```

> If you use PyTorch instead of TF, replace TF/Keras with `torch` and ensure your notebooks/scripts match that backend.

---

## Installation
```bash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -U pip
pip install -r requirements.txt
```

---

## Data
### Expected format
A simple and common format is a CSV with:
- `text`: Persian post/tweet/comment text
- `label`: `1` (sarcastic) / `0` (non-sarcastic)

Example:

```csv
text,label
"چه عالی! باز اینترنت قطع شد...",1
"امروز هوا خوبه.",0
```

### Notes on sharing datasets
For Zenodo deposition, you may **not** be able to redistribute your dataset due to privacy/licensing. If you cannot publish the data:
- Provide a link/instructions to obtain it (if possible)
- Document exact preprocessing steps
- Provide train/val/test split strategy (or share split indices)

---

## Preprocessing (recommended for Persian social text)
- Normalize Arabic/Persian variants (`ي/ی`, `ك/ک`)
- Handle ZWNJ (half-space) consistently
- Remove or replace URLs, mentions, and hashtags with special tokens
- Consider keeping emojis (they can be informative for sarcasm)
- Remove repeated whitespace and invisible characters

---

## How to run (Notebook workflow)
The upstream repository is notebook-centric. Typical order:

1) **Fine-tune ParsBERT**  
Open and run:
- `parsbert-fine-tune.ipynb` citeturn0search2

2) **Train the deep network (ParsBERT + CRNN)**  
Open and run:
- `ParsBert-deep-network.ipynb` citeturn0search0

3) *(Optional)* **Attention layer**  
See:
- `Attention_Class.py` citeturn0search5

> If your team created scripts (e.g., `train.py`, `evaluate.py`), add those commands here as well.

---

## Outputs and artifacts (recommended)
For Zenodo-friendly releases, consider including:
- Model checkpoints (or a link to them)
- Training logs
- Evaluation report (metrics + confusion matrix)
- Exact dependency lock (pip freeze / conda env export)

Suggested structure:

```
outputs/
  checkpoints/
  logs/
  reports/
```

---

## Evaluation
Recommended metrics:
- Accuracy
- Precision / Recall / F1 (macro recommended if classes are imbalanced)
- Confusion Matrix

If you have official numbers, add a table:

| Model | Encoder | Head | F1-macro | Accuracy |
|------|---------|------|----------|----------|
| SarcParsBERT-CRNN | ParsBERT | CRNN (+Attn) | TBD | TBD |

---

## Reproducibility checklist
For a “clean” Zenodo record, document:
- Random seeds (Python/NumPy/TF or Torch)
- Exact versions (include `pip freeze > requirements.lock.txt`)
- Hardware details (GPU model/VRAM, CPU, RAM)
- Training configuration (epochs, batch size, max length, LR, optimizer, warmup, weight decay)
- Data split method (and fixed split indices if possible)

---

## Intended use & limitations
- Designed for **Persian social-media** style text; performance may degrade on other domains.
- Sarcasm is context-dependent; short texts may be ambiguous without conversation context.
- Do not use the model as the sole decision-maker in high-stakes applications.

---

## License
MIT (recommended to keep consistent with the upstream repository). citeturn0search0

---

## How to cite (Zenodo)
Once Zenodo assigns a DOI, replace placeholders below.

### APA
> Team Name. (2025). *SarcParsBERT-CRNN: Persian Sarcasm Detection in Social Networks using ParsBERT + CRNN* (Version X.Y.Z) [Software]. Zenodo. https://doi.org/10.5281/zenodo.XXXXXXX

### BibTeX
```bibtex
@software{sarcparsbertcrnn_2025,
  author       = {TEAM NAME},
  title        = {SarcParsBERT-CRNN: Persian Sarcasm Detection in Social Networks using ParsBERT + CRNN},
  year         = {2025},
  version      = {X.Y.Z},
  publisher    = {Zenodo},
  doi          = {10.5281/zenodo.XXXXXXX},
  url          = {https://doi.org/10.5281/zenodo.XXXXXXX}
}
```

---

## Contributing
Contributions are welcome:
1. Open an issue describing the change
2. Create a feature branch
3. Submit a pull request with a clear description and (if possible) a minimal reproducible example

---

## Acknowledgements
- ParsBERT / Persian NLP community and open-source tooling (HuggingFace Transformers)
- Upstream repository author(s) and contributors (if applicable)
