# Cyber Intrusion Detection: Ensemble Classification

Two notebooks, one dataset: a baseline neural network (`baseline_models.ipynb`) followed by an ensemble comparison — Random Forest, Gradient Boosting, XGBoost, KNN, Logistic Regression, combined via Voting and Stacking classifiers, plus AdaBoost (`ensemble_models.ipynb`) — for detecting DDoS attacks (UDP flood, DNS reflection/amplification, SYN flood) in network traffic, versus benign traffic.

## Why it's interesting

This isn't a "look at my 99% accuracy" project — it's a story about why in-distribution accuracy can be a misleading number, told through two separate, real findings uncovered while rebuilding this repo:

**Finding 1 — a reporting bug that made a working model look broken.** The baseline neural network has a single sigmoid output neuron (correct for binary classification), but its evaluation code calls `np.argmax(y_pred, axis=1)` — which, on a single-column array, always returns index 0, regardless of what the model actually predicted. The resulting classification report showed 0% recall on the attack class, making the model look like it learned nothing. Its *actual* accuracy, measured correctly via Keras's own `model.evaluate()`, is **95.12%**. This is annotated directly in the notebook rather than silently fixed — retraining to regenerate corrected outputs is out of scope for a documentation pass, so the notebook stays an honest record of what was actually run, with a clear note explaining the discrepancy.

**Finding 2 — a real generalization gap.** The ensemble models (which don't have the argmax issue — sklearn's `.predict()` returns real class labels) hit 99.97–100% accuracy on a held-out split from the same training distribution. On `real_comb.csv`, a separate test file with a different underlying traffic mix, every single ensemble method collapses to ~40.5% accuracy — which is just the BENIGN base rate in that file. In other words, the models learned to distinguish the specific traffic captures they were trained on, not a generalizable signature of what a DDoS attack looks like. That's a genuinely useful, honest result: it demonstrates why testing only on a random split of the same data can hide a model that hasn't actually generalized.

## Tech stack

pandas/numpy · TensorFlow/Keras (baseline neural network) · scikit-learn (Random Forest, Gradient Boosting, KNN, Logistic Regression, Voting/Stacking classifiers, AdaBoost) · XGBoost

## Data

Built on **[CIC-DDoS2019](https://www.unb.ca/cic/datasets/ddos-2019.html)**, a public benchmark from the Canadian Institute for Cybersecurity — flow-level network traffic features (packet timing, size, flag counts, etc.) labeled as `BENIGN`, `UDP`, `DrDoS_DNS`, or `Syn`. Not included in this repo (multi-GB). To reproduce:

- `comb2019.csv` — the training pool the notebooks sample from (1% of each attack class, all of BENIGN, to handle class imbalance)
- `real_comb.csv` — a separate held-out file with a different traffic mix, used as the "genuinely independent" test set

Download from the official CIC source and place both files alongside the notebooks (or update the `pd.read_csv(...)` paths).

## How to run

```bash
pip install -r requirements.txt
jupyter notebook notebooks/baseline_models.ipynb   # neural network baseline
jupyter notebook notebooks/ensemble_models.ipynb   # ensemble comparison
```

Both expect `comb2019.csv` and `real_comb.csv` in the working directory — see Data above.

## Results

**In-distribution test accuracy** (held-out split from the same data the models were trained on):

| Model | Accuracy |
|---|---|
| Baseline neural network | 95.12% (via `model.evaluate()` — see Finding 1 above) |
| Voting Classifier | 99.97% |
| Stacking Classifier | 100.0% |
| AdaBoost | 99.99% |

**On `real_comb.csv`** (a different traffic capture — the genuine generalization test):

| Model | Accuracy |
|---|---|
| Baseline neural network | Unknown — never correctly measured (see Finding 1) |
| Voting Classifier | 40.53% |
| Stacking Classifier | 40.53% |
| AdaBoost | 40.52% |

All three ensemble methods land within 0.01% of each other and within 0.01% of the file's BENIGN base rate (~40.5%) — strong evidence they're all defaulting to the majority class rather than detecting anything, despite near-perfect scores one cell earlier.

## Project structure

```
notebooks/
  baseline_models.ipynb    Neural network baseline; see the in-notebook bug annotations
  ensemble_models.ipynb    Voting/Stacking/AdaBoost ensemble comparison
```

## License

MIT — see [LICENSE](LICENSE).
