# Fairness Preservation under Computational Budgets in Probabilistic Decision Systems

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white) ![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white) ![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?logo=scipy&logoColor=white) ![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?logo=python&logoColor=white) ![PyYAML](https://img.shields.io/badge/PyYAML-CB171E?logo=yaml&logoColor=white) ![pytest](https://img.shields.io/badge/pytest-0A9EDC?logo=pytest&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white) ![LaTeX](https://img.shields.io/badge/LaTeX-008080?logo=latex&logoColor=white)

This project studies a practical failure mode in probabilistic decision systems: when an inference request exceeds a fixed compute budget, the system must use a cheaper fallback. If expensive requests occur more often for some groups, the budget can change who receives which predictions—and may affect fairness as well as predictive utility.

We evaluate this mechanism in a Bayesian-network decision pipeline for the UCI Bank Marketing dataset. The primary decision point is immediately before a marketing call. `duration` and other post-contact information are excluded. The study is an offline methodological evaluation, not a causal analysis or a recommendation for real-world customer targeting.

## Main result

The table reports the natural workload with real missingness/evidence patterns at the primary budget (the 75th percentile of exact inference operations on validation data: 11 operations). Average precision (AP) measures ranking quality; ΔEOpp is the range of true-positive rates across supported age-band × marital-status groups. Lower ΔEOpp indicates a smaller observed group gap, but does not by itself establish fairness.

| Method | AP | ΔEOpp |
|---|---:|---:|
| Exact inference (reference) | 0.421 | 0.465 |
| Global fallback | 0.350 | 0.303 |
| Utility-only selection | 0.354 | 0.717 |
| Threshold adjustment after budgeting | 0.350 | 0.317 |
| **Proposed fairness-aware selection** | **0.421** | **0.423** |

**Interpretation:** results do not confirm a general fairness-mitigation claim. The proposed method improves ΔEOpp relative to utility-only selection while retaining AP close to exact inference. The global fallback and post-budget threshold adjustment show smaller ΔEOpp in this comparison, but their AP is about 0.071 lower than exact inference—outside the predeclared 0.01 AP-loss tolerance. The paired, moving-block bootstrap comparison of the proposed method with threshold adjustment is inconclusive. The full estimates and intervals are in [`results/metrics/bootstrap.csv`](results/metrics/bootstrap.csv); the generated summary table is [`results/tables/main_table.csv`](results/tables/main_table.csv).

With natural missingness alone, the observed group fallback-rate gap is 0.222. Customers aged 60 and over have higher fallback rates (about 29–34%, compared with 12–18% for other age bands), largely associated with more `unknown` evidence. This describes this dataset and pipeline, not customers generally.

The exploratory synthetic group-dependent masking experiment is **simulated, not customer data**. In five seeds, the proposed rule selected an age-using fallback in three seeds and performed poorly on the held-out synthetic test set (ΔEOpp 0.684, AP 0.389). This is a caution about the proposed selection rule, not evidence about real customers.

## Data, split, and limitations

- **Dataset:** UCI Bank Marketing, `bank-additional-full.csv` (41,188 rows, 20 input columns plus target `y`; 4,640 positive labels). The raw data is not committed; see [Data](data/README.md).
- **Decision time:** before a call is placed. Post-contact fields, including `duration`, are excluded by a leakage guard.
- **Split:** positional 60/20/20 train/validation/test split of the date-ordered release. The resulting positive rates are 4.8%, 11.1%, and 30.8%, respectively, indicating substantial base-rate drift. The test selection rate is 38.3%; the nominal capacity setting should not be read as a guarantee of that realised rate under the evaluated thresholding procedure.
- **Predictive limits:** the Bayesian network is a weak predictor (AUROC 0.623; log loss 0.709). Logistic regression reaches AP 0.525. The project studies fairness under computational budgets, not the best predictive model.
- Only seven groups meet the minimum threshold of 30 positives for supported-group reporting. Smaller groups remain in the outputs and are marked exploratory.
- The dataset has no customer IDs. Repeated-customer dependence is uncontrolled, so bootstrap intervals may be too narrow.
- The data represents people who were contacted; results do not generalize to people who were never contacted. No causal marketing claims are made.
- Synthetic masks and simulated networks are always labelled **SYNTHETIC / SIMULATED** and illustrate mechanisms rather than facts about customers.

See the [frozen protocol](docs/protocol.md), [data card](docs/data_card.md), [model card](docs/model_card.md), and [assumptions](docs/assumptions.md) for definitions and additional caveats.

## What is in the project

- Exact Bayesian-network inference implemented from scratch: variable elimination with min-fill, min-weight, and min-degree heuristics; clique-tree calibration; operation counts and peak factor-size tracking. Correctness is checked against alternate inference orders and brute-force enumeration.
- Leakage checks that reject `duration` and other post-contact fields.
- Deterministic operation budgets and precomputed fallback options, including global-prior, blanket-style, and age-conditional fallbacks.
- Fairness and utility metrics: ΔEOpp (primary), ΔDP, ΔEOdds, decision flips relative to exact inference, and group denominators with exploratory-group flags.
- Baselines and ablations, including logistic regression, gradient-boosted trees, utility-only fallback selection, threshold adjustment, evidence simplification, and larger budgets.
- Robustness experiments across elimination heuristics, network structures, discretisation, budgets, masking patterns, and decision thresholds.
- Paired moving-block bootstrap intervals with Holm correction for the predeclared comparisons.
- Synthetic treewidth × evidence-availability experiments, with a group-independent masking control.
- Inference traces, induced-clique diagnostics, and evidence-propagation schedules.
- Automated tests (the repository audit records 93 passing tests in its inspected environment; run the test suite locally to verify your environment).

## Quick start

Python 3.10 or later is expected; the pinned environment was tested with Python 3.13 on Linux. From a shell:

```bash
git clone https://github.com/ShreeyaKamath/Fairness-Preservation-Under-Computational-Budgets-AFGML.git
cd Fairness-Preservation-Under-Computational-Budgets-AFGML
python -m venv .venv
# macOS/Linux
source .venv/bin/activate
# Windows PowerShell: .venv\\Scripts\\Activate.ps1
python -m pip install -r requirements.txt
python -m pytest -q
```

The test suite uses synthetic fixtures and does not require the UCI file. To download the data locally, review [data/README.md](data/README.md), then run:

```bash
python scripts/acquire_data.py
```

The script downloads and extracts `bank-additional-full.csv` to the ignored path `data/raw/` and prints its SHA-256 checksum. The real-data pipeline checks that the file is present and validates it during preprocessing.

### Run the real-data experiments

After acquiring the dataset, run these commands from the repository root, in order (about 20–25 minutes on the documented environment):

```bash
python scripts/run_experiments.py --mode real
python scripts/evaluate.py --out results
python scripts/make_results.py --out results --mode real
python scripts/profile_latency.py --mode real --out results
```

The experiment script writes metrics, logs, and run artifacts under `results/`. Evaluation computes bootstrap summaries, and `make_results.py` regenerates figures and tables. Latency is hardware-dependent. For a guided walkthrough, open [`notebooks/AFGML_P9_Project.ipynb`](notebooks/AFGML_P9_Project.ipynb) and run its cells after acquiring the data.

### Run a synthetic smoke test

This checks the pipeline without the UCI dataset; it is **not research evidence**. See [demo/README.md](demo/README.md) for the complete sequence. For example:

```bash
python scripts/run_experiments.py --mode smoke --quick --out results/demo
python scripts/evaluate.py --out results/demo --n-boot 200
python scripts/make_results.py --out results/demo --mode smoke
```

## Repository map

```text
configs/     Frozen data, model, experiment, and evaluation settings
 data/       Dataset acquisition notes; raw and processed data are kept locally
 src/        Data preparation, Bayesian network, inference, fallbacks, metrics, fairness, pipeline, profiling, synthetic experiments
 scripts/    Data acquisition, experiment execution, evaluation, figures/tables, latency profiling, inference verification
 notebooks/  End-to-end project walkthrough
 results/    Committed real-data outputs and clearly separated synthetic smoke outputs
 tests/      Automated tests
 docs/       Protocol, data/model cards, assumptions, related work, requirements, audit
 report/     Report source and PDF
 slides/     Presentation source and PDF/PPTX
 demo/       Short synthetic demonstration instructions
```

## Reproducibility

- Seeds are fixed to 0–4 for the relevant experiments. Operation-count budgets are deterministic; elapsed-time measurements depend on hardware.
- The committed `results/smoke/` outputs are generated from a synthetic fixture and are for file-format/pipeline demonstration only—not evidence.
- The recorded UCI file has SHA-256 `74adfc578bf77a7ff4bb1ba4a9f8709d9e3c6907342959c2c8416847e0afb4d8` (access recorded 2026-11-07; 41,188 rows × 21 columns, 4,640 `yes` labels). See [`results/logs/data_provenance.json`](results/logs/data_provenance.json) and [data/README.md](data/README.md).
- Configuration and evaluation choices are documented in `configs/` and [docs/protocol.md](docs/protocol.md). Test outcomes must not be used to tune the frozen choices.

## AI-assistance disclosure

An AI assistant contributed to the initial project scaffold and parts of the code and notebook. The authors reviewed the work and are responsible for the analysis and conclusions.

## Data and code license

The dataset is from Moro, Rita, and Cortez, *Bank Marketing*, UCI Machine Learning Repository, dataset 222, licensed under CC BY 4.0. The raw dataset is not included in this repository. Project code is licensed under the [MIT License](LICENSE).
