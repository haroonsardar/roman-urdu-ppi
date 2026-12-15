# How Many Human Labels Does Roman Urdu Need?

Code, LLM scores and results for the paper **"How Many Human Labels Does Roman Urdu Need? Valid Prevalence Estimation from Open-LLM Annotations"** (Haroon Sardar, Riphah International University, Lahore).

We ask how many human labels are needed to get statistically valid prevalence estimates for Roman Urdu text when cheap labels from an open LLM are combined with a small human-labelled sample through **prediction-powered inference (PPI)**.

![Human labels saved by PPI++ for each LLM labeler](results/figures/fig5_labeler_comparison.png)

## Main findings

| | Offensive tweets (RUHSOLD) | Negative sentiment (UCI) |
|---|---|---|
| LLM-only 95% interval contains the truth | 0 of 1,000 draws | 0 of 1,000 draws |
| Human labels saved by PPI++ (Qwen2.5-7B) | 30–37% | 20–25% |
| Textbook active inference (LLM uncertainty) | needs 1–17% *more* labels | needs 12–28% *more* labels |

* LLM-only estimates are biased and their intervals never cover the true prevalence.
* PPI++ keeps coverage near 95% and was never worse than human-only labelling in our runs. Use at least ~100 human labels.
* Open LLMs are **over-confident** on Roman Urdu: about a fifth of their near-certain labels are wrong, so sampling by LLM uncertainty backfires. The notebook includes a corrected two-stage active PPI++.

## Repository layout

```
notebooks/RomanUrdu_PPI_Project.ipynb   # the whole study in one notebook
llm_labels/                             # cached LLM scores (idx, s0[, s1]) for 3 labelers x 2 datasets
results/tables/                         # simulation summaries, label quality, regression, diagnostics
results/figures/                        # notebook figures (coverage, CI width, RMSE, intervals, labeler comparison)
paper_figures/                          # figures used in the paper (PDF)
```

Labeler tags: `qwen253b` = Qwen2.5-3B-Instruct, one answer order; `qwen253b_debiased` = Qwen2.5-3B, both answer orders averaged; `qwen257b_debiased` = Qwen2.5-7B, both orders averaged.

## Run it

The notebook downloads both datasets from their original GitHub mirrors, cleans them, and uses the cached LLM scores in `llm_labels/`, so **no GPU is needed** to reproduce the results.

```bash
pip install -r requirements.txt
cd notebooks
HF_MODEL=Qwen/Qwen2.5-7B-Instruct ORDER_DEBIAS=1 jupyter nbconvert --to notebook --execute RomanUrdu_PPI_Project.ipynb
```

Settings are read from environment variables (or edited in the settings cell): `LABELER` (`hf_llm`), `HF_MODEL`, `ORDER_DEBIAS` (`1`/`0`), `N_REPS` (default 1000). One full run takes about 4 minutes per labeler on a 2-core CPU. To label new texts with an LLM, run the notebook on a GPU (e.g. Google Colab); in Colab it stores everything in `MyDrive/SMMDS_RomanUrdu_PPI_Project`.

## Data

The raw texts are **not** redistributed here; the notebook fetches them from the sources:

* **RUHSOLD** — Rizwan, Shakeel & Karim (EMNLP 2020), MIT licence: https://github.com/haroonshakeel/roman_urdu_hate_speech
* **Roman Urdu Data Set** — Sharf (2018), UCI Machine Learning Repository, CC BY 4.0, doi:10.24432/C58325 (GitHub mirror: https://github.com/Smat26/Roman-Urdu-Dataset)

RUHSOLD contains offensive language. It is used only to measure prevalence.

## Estimators

Naive (LLM only), classical (human only), PPI, PPI++, recalibrated PPI (DSL-style), stratified PPI++ (by code-mixing and by LLM confidence), active inference with raw LLM uncertainty, and our two-stage active PPI++. PPI++ is checked against the reference implementation [`ppi_py`](https://github.com/aangelopoulos/ppi_py).

## Licence

Code: MIT (see `LICENSE`). Datasets keep their original licences.
