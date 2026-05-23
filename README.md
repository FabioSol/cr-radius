# cr-radius

Companion code for the CCE 2026 paper:

> **Metric-Agnostic Calibration of Wasserstein DRO: The Cramer-Rao Radius**
> Fabio Solorzano Flores, Luis Felipe Gomez Estrada, Juan Diego Sanchez Torres

## What is the Cramer-Rao radius?

A closed-form ambiguity radius for Wasserstein distributionally robust optimization:

$$\varepsilon_{\mathrm{CR}} = \sqrt{\frac{\mathrm{tr}(\hat{\Sigma})}{N}}$$

Under linear or linearized loss, the DRO adversary is a pure mean-shift for every Wasserstein-p metric. The regularization surplus factors into a metric-independent **scale** and a metric-dependent **geometry**. The Cramer-Rao radius captures the correct scale: model-free, tuning-free, computable in O(Nd), and well-defined even when d > N.

## Repository contents

```
companion_cce2026.ipynb   # Reproduces all paper figures and tables (master seed 42)
```

## Reproducing the results

```bash
pip install numpy matplotlib scikit-learn pandas
jupyter notebook companion_cce2026.ipynb
```

Run all cells. The notebook generates four figures in `figures/` and prints Tables I-III matching the paper.

## Experiments

| Experiment | What it tests | Key result |
|---|---|---|
| A: Dimension sweep | Dimension-free scaling at SNR=1 | Within 2% of oracle across all (d, N) |
| B: SNR sweep | Operating regime | Within 3% for SNR in [0.7, 1.5] |
| C: Wp universality | Scale-geometry separation | Scale calibration within 0.3% at p=2 |

## License

MIT
