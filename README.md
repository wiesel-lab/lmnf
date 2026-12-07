# Levenberg–Marquardt with Normalizing-Flow Priors for Power System State Estimation

Shir Schneorson, David Hay, Tirza Routtenberg, [Ami Wiesel](https://www.cs.huji.ac.il/~amiw/)

The Hebrew University of Jerusalem · Ben Gurion University · Princeton University

Official implementation of *Levenberg–Marquardt with Normalizing-Flow Priors for
Power System State Estimation* (2026), which introduces LMNF.

> **Status: incomplete.** This repository holds the code of
> [shir-schneorson/LM_NF_PSSE](https://github.com/shir-schneorson/LM_NF_PSSE) at
> commit `ebd627e`. That commit does not include the experiment runner
> (`run_experiments.py`), the plotting script, the FLOWER and ProxNet
> baselines, the Gaussian prior of LMGS, the model configs, the trained
> checkpoints, or the normalization tensors and operating-point datasets, and
> `src/optimizers/se_loss.py` imports a module that is not included
> (`src/learn_prior/NF/NF_compact_strong.py`). Until these files are added, the
> figures and Table I cannot be reproduced from this repository.

## Abstract

We study nonlinear inverse problems using a normalizing-flow (NF) priors. These
provide explicit posteriors through the change-of-variables formula, but in
practice the resulting objective is often simplified by dropping the
log-determinant term or by optimizing in latent space. We revisit this
formulation in the context of power system state estimation (PSSE), a
large-scale and ill-conditioned nonlinear problem. First, we compare three
variants of NF-based inference: the full posterior, a simplified objective
without the log-determinant term and latent-space optimization. This comparison
demonstrates the advantages of working in the realistic state-space with the
explicit prior. Second, we develop a trust-region Levenberg–Marquardt (LM)
method that incorporates the full NF prior while preserving the structure of
classical nonlinear least-squares solvers. Experiments on the IEEE 118-bus
system show that the proposed method improves in-distribution accuracy in
low-observability regimes. Under distribution shift, we observe a tradeoff
between prior strength and robustness.

## The method

The state `x` holds the bus voltage angles and magnitudes, and the measurements
are `z = h(x) + w`, with `h` the AC power-flow model. LMNF computes the MAP
estimate under a normalizing-flow prior trained on simulated operating points.
The prior enters the objective through its exact log-density in the state space,
including the log-determinant of the flow's Jacobian, and a trust-region
Levenberg–Marquardt method minimizes it. The solver is `LMOpt` in
`src/optimizers/LM_opt.py`; the prior is chosen by the loss in
`src/optimizers/se_loss.py`:

| Estimator | Loss |
|---|---|
| LM (no prior) | `SELossCart` |
| LMGS (Gaussian prior) | `SELossGNCartLat` |
| LMNF / LMNF-NLD (with / without the log-determinant) | `SELossCartNFLat`, `with_log_det` |
| LBFGSNF (L-BFGS on the LMNF objective) | `LBFGS_se` in `src/optimizers/FO_se.py` |

## Installation

```bash
git clone https://github.com/wiesel-lab/lmnf.git
cd lmnf
pip install -r requirements.txt
```

Python 3.10 or later. A GPU is optional. The network parsing, the AC power flow
and the measurement generation were checked with Python 3.12 on macOS.

## Reproducing the results

The paper's experiments run on the IEEE 118-bus system:

| Result in paper | Command |
|---|---|
| Figure 1 (RMSE vs. observability, in-distribution) | `run_experiments.py --experiment fig-id` (not yet included) |
| Figure 2 (RMSE vs. observability, out-of-distribution) | `run_experiments.py --experiment fig-ood` (not yet included) |
| Table I (RMSE and time to convergence, ID and OOD) | `run_experiments.py --experiment table` (not yet included), then `python experiments/table1.py` |

`experiments/table1.py` reads the ID and OOD result JSONs from
`results/table_id/` and `results/table_ood/` and writes the LaTeX table to
`results/table/table_id_ood.tex`. Every trial is seeded
(`base_seed + trial_index * seed_step`). Times in Table I depend on the machine.

## Data

The IEEE 118-bus test case is in `data/ieee118_186.mat` (Power Systems Test Case
Archive, University of Washington). `src/data_generator.py` samples operating
points around the base case, solves the AC power flow by Newton–Raphson for the
ground-truth states, and draws noisy measurements at a given observability
level. The datasets used in the paper (the training states and the ID and OOD
operating points) are not yet included.

## Repository structure

```
src/
  data_generator.py   operating points, power-flow solutions and noisy measurements
  utils.py            start point, measurement normalization, RMSE
  PF_equations/       AC measurement model (polar and cartesian)
  net_preprocess/     IEEE .mat parsing, measurement composition
  optimizers/
    LM_opt.py         trust-region Levenberg-Marquardt (LM, LMGS, LMNF, LMNF-NLD)
    FO_se.py          L-BFGS estimator (LBFGSNF)
    se_loss.py        MAP objectives: data fit plus prior
    NR_acpf.py        Newton-Raphson AC power flow
  learn_prior/
    NF/               normalizing-flow prior and its training (nf_model.py)
    FM/               flow-matching model of FLOWER and its training
experiments/          scripts for the paper's figures and table
data/                 IEEE 118-bus test case
docs/                 project page (served via GitHub Pages)
```

## Citation

If you find this work useful, please cite:

```bibtex
@misc{schneorson2026levenberg,
  title  = {Levenberg--Marquardt with Normalizing-Flow Priors for Power System State Estimation},
  author = {Schneorson, Shir and Hay, David and Routtenberg, Tirza and Wiesel, Ami},
  year   = {2026}
}
```

## License

This project is released under the MIT License. See [LICENSE](LICENSE).

*The code was written by Shir Schneorson. This repository follows the original
code release at [shir-schneorson/LM_NF_PSSE](https://github.com/shir-schneorson/LM_NF_PSSE).*
