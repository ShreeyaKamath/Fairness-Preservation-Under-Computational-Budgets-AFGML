# Fairness Preservation under Computational Budgets in Probabilistic Decision Systems

When a decision system caps the compute it spends per query, queries that need more computation fall back to cheaper approximations. If those queries are concentrated in certain groups, the cap can create unfairness even though no one intended it. This project studies that effect on the UCI Bank Marketing data, using a Bayesian network with exact inference built from scratch and **deterministic operation-count budgets** instead of wall-clock time.

## Key results

Real data: UCI `bank-additional-full.csv` (41,188 rows, 21 columns). Decision time is before the call, so `duration` and all post-contact fields are excluded. Test set n = 8,238. Primary budget = 11 operations per query (75th percentile of natural validation cost). Fairness metric: ΔEOpp (equal-opportunity gap) over age band × marital status, supported groups only (≥ 30 positives).

| Method (natural, real evidence) | AP | ΔEOpp |
|---|---|---|
| Exact inference (reference) | 0.421 | 0.465 |
| Global fallback | 0.350 | 0.303 |
| Utility-only selection | 0.354 | 0.717 |
| Threshold adjustment after budgeting | 0.350 | 0.317 |
| **Proposed fairness-aware selection** | **0.421** | **0.423** |

**What this shows**
- **The mechanism is real.** With real missing data only, the fallback-rate gap between groups is 0.222. Customers aged ≥ 60 fall back most (29–34% vs 12–18%), mainly because of more `unknown` education values.
- **Pre-declared tests (natural workload, Holm-corrected, 1,000 block-bootstrap replicates).**
  - The proposed rule beats utility-only selection: −0.294 [−0.370, −0.210], p = 0.006.
  - The global fallback has a lower ΔEOpp (+0.120 [+0.015, +0.226], p = 0.036) only because it loses accuracy (AP 0.350 vs 0.421, outside the 0.01 tolerance).
  - Comparison with threshold adjustment is inconclusive (+0.106 [−0.006, +0.251]).
  - **The mitigation claim is therefore mixed, not confirmed.**
- **Exploratory finding (synthetic group-dependent masking, 5 seeds).** The proposed rule picked a fallback that uses age in 3 of 5 seeds, and it failed on test (ΔEOpp 0.684, AP 0.389). The same rule restricted to fallbacks that never use the protected attribute (`proposed_unaware`) kept exact-level accuracy (AP 0.438) with ΔEOpp 0.336 (difference −0.609 [−0.685, −0.489]). This was not a pre-declared comparison, so treat it as a hypothesis for follow-up work.

## Limitations

- The data has a positional (date-ordered) split with strong base-rate drift: positive rate 4.8% (train), 11.1% (validation), 30.8% (test). The realised test selection rate is 38.3%, not the nominal 20%.
- The Bayesian network is a weak predictor (AUROC 0.623; log loss 0.709 is above a constant 50/50 predictor). Logistic regression reaches AP 0.525. This project is about fairness under compute budgets, not about maximising accuracy.
- Only 7 groups meet the 30-positive support threshold. Smaller groups are reported as exploratory, never dropped.
- There are no customer IDs, so dependence from repeated customers is uncontrolled and the bootstrap intervals may be too narrow.
- The data covers only customers who were already contacted, so results do not describe never-contacted people. No causal marketing claims are made.
- Synthetic masks and simulated networks are labelled **SYNTHETIC / SIMULATED** throughout. They show a mechanism, not facts about customers.

## What is implemented

- **Exact inference from scratch:** variable elimination (min-fill, min-weight, min-degree), clique-tree calibration, operation counters and peak factor size. Verified against brute-force enumeration to within 1e-6.
- **Leakage guard** that rejects `duration` and other post-contact columns.
- **Deterministic operation budgets**; over-budget queries use precomputed fallbacks (global prior, blanket-style, age-conditional).
- **Fairness evaluation:** ΔEOpp (primary), ΔDP, ΔEOdds, decision flips vs exact, group denominators with exploratory flags.
- **Baselines and ablations:** logistic regression, gradient-boosted trees, utility-only selection, threshold adjustment, no evidence simplification, generous budgets.
- **Robustness:** elimination heuristics, network density, discretisation, budgets, masks, decision thresholds (5 seeds throughout).
- **Statistics:** paired moving-block bootstrap with Holm correction.
- **Synthetic study:** treewidth × availability-gap grid with a no-group-dependence control.
- **Interpretability:** elimination traces, induced cliques, evidence-propagation schedule.
- 93 automated tests.

## Quick start

```bash
git clone <your-repo-url>
cd <repo-folder>
python -m venv .venv && source .venv/bin/activate     # Windows: .venv\\Scripts\\activate
pip install -r requirements.txt
pytest -q                                             # 93 tests
```

**Data.** The raw file is not committed. Download `bank-additional-full.csv` from the [UCI Bank Marketing page](https://archive.ics.uci.edu/dataset/222/bank+marketing) (CC BY 4.0) and place it at `data/raw/bank-additional-full.csv`, or run `python scripts/acquire_data.py`.

**Run everything on the real data** (about 20–25 minutes):

```bash
python scripts/run_experiments.py --mode real
python scripts/evaluate.py --out results
python scripts/make_results.py --out results --mode real
python scripts/profile_latency.py --mode real --out results
```

Or open `notebooks/AFGML_P9_Project.ipynb` and run all cells. It checks the dataset against the published counts and refuses to run on missing or synthetic data.

## Repository layout

```text
configs/    frozen settings (data, model, experiments, evaluation)
src/        inference, data, bn, fallbacks, fairness, metrics, pipeline, profiling, synth, diagnostics
scripts/    data download, experiments, statistics, figures, latency
notebooks/  full walkthrough notebook
results/    metrics, tables, figures, manifest, logs
tests/      automated tests
docs/       protocol, requirements matrix, related work
report/ slides/ demo/
```

## Reproducibility notes

- Seeds are fixed (0–4). Budgets are operation counts and are deterministic; wall-clock latency is measured separately and is hardware dependent.
- `results/smoke/` contains a synthetic fixture used only to show file formats. It is **not evidence**.
- Dataset SHA-256: 2026-11-07 / `74adfc578bf77a7ff4bb1ba4a9f8709d9e3c6907342959c2c8416847e0afb4d8` (41,188 rows x 21 columns, 4,640 yes; matches the published UCI counts; recorded in `results/logs/data_provenance.json`). License: CC BY 4.0 (UCI page).

## AI-assistance disclosure

The initial project scaffold and parts of the code and notebook were produced with an AI assistant. The authors reviewed the work and are responsible for the analysis and conclusions. <edit to match your course policy>

## Data and license

Data: Moro, Rita and Cortez, *Bank Marketing*, UCI Machine Learning Repository (CC BY 4.0). Code license: <MIT, or whatever your LICENSE file says>.
