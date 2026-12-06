# Synthetic demonstration (about 3 minutes)

This demo exercises the inference verifier and experiment pipeline with synthetic data. It does **not** use the UCI customer records and its outputs are **not research evidence**. Run the commands from the repository root.

First install dependencies and run the test suite as described in the [main README](../README.md). No dataset download is needed for this smoke demo.

```bash
python scripts/verify_inference.py --mode smoke
python scripts/run_experiments.py --mode smoke --quick --out results/demo
python scripts/evaluate.py --out results/demo --n-boot 200
python scripts/make_results.py --out results/demo --mode smoke
```

The verifier reports whether exact-inference implementations agree within the configured tolerance. The experiment outputs are written under `results/demo/`, including figures, tables, metrics, and logs. They are generated from a synthetic bank-like fixture and must not be interpreted as findings about customers. The repository's committed `results/smoke/` directory is also a synthetic fixture output, included to illustrate artifact formats.

For a short walkthrough, demonstrate one variable-elimination query and its operation count, point out where the leakage guard rejects post-contact fields, and explain that different elimination orders can change computation cost while preserving the exact posterior. For real-data experiments, follow the acquisition and run instructions in the [main README](../README.md).
