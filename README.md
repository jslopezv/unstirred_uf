# Concentration Polarization in Unstirred Ultrafiltration of Polymer-Containing Solutions: Parameter Identification with Physics-Informed Neural Networks (PINNs)

José Sebastián López-Vélez

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25099705.svg)](https://doi.org/10.5281/zenodo.25099705)

Code, data and trained models that accompany the article. The framework identifies the thickness of the concentration boundary layer, $\delta$, and the specific resistance coefficient, $\alpha_{pol}$, for the unstirred dead-end ultrafiltration of poly(vinyl alcohol) (PVA)–water solutions on polyethersulfone (PES) membranes at steady state. It comprises three networks:

- **PINN1** (inverse problem): identifies one global $\delta$ and one $\alpha_{pol}$ per combination of bulk concentration $C_{2b}$ and applied pressure $\Delta P$ from the measured permeate flux $J_v$.
- **ANN**: interpolates $\alpha_{pol}$ as a continuous function of $C_{2b}$ and $\Delta P$.
- **PINN2** (forward problem): integrates the concentration profiles of PVA and water with $\delta$ fixed from PINN1 and $\alpha_{pol}$ supplied by the frozen ANN.

## Repository structure

```
.
├── 00_identifiability_PINN1.ipynb
├── 01_train_PINN1.ipynb
├── 02_train_ANN.ipynb
├── 03_train_PINN2.ipynb
├── 04_results_and_sample_run.ipynb
├── environment.yml
├── LICENSE
├── README.md
├── data/
│   ├── experimental_data.csv
│   └── constants.json
├── models/
│   ├── pinn1_model.pt
│   ├── pinn1_scaler.json
│   ├── ANN.pt
│   ├── ANN_scalers.json
│   └── pinn2_model.pt
└── results/
    ├── chi2_profile.csv
    ├── multistart_summary.csv
    ├── multistart_chi2.csv
    ├── pinn1_results.csv
    ├── pinn1_alpha_pol.csv
    ├── pinn2_results.csv
    └── pinn2_profiles.npz
```

## Installation

```bash
conda env create -f environment.yml
conda activate unstirred_uf
jupyter lab
```

All notebooks run on CPU and are executed from the repository root.

## Data

`data/experimental_data.csv`: 48 rows, four bulk concentrations × four applied pressures × three replicates.

| Column | Description | Unit |
|---|---|---|
| `C2b_mol_m3` | Bulk concentration of PVA (repeat unit) | mol m⁻³ |
| `dP_bar` | Applied pressure | bar |
| `m_g` | Mass of permeate | g |
| `t_s` | Collection time | s |
| `Jv_m_s` | Permeate flux | m s⁻¹ |

`data/constants.json`: physical constants with their units (`R`, `T`, `B22`, `Mpol`, `Mupol`, `mu_w`, `dh`, `Rm`, `rho1`, `M1`) and the coefficients `k1`, `k2` of the density correlation of the PVA–water solution (Supplementary Material S2).

## Notebooks and execution order

Notebook 00 is independent. Notebooks 01 to 04 form a chain and must be run in that order.

| Notebook | Content | Requires | Produces |
|---|---|---|---|
| `00_identifiability_PINN1` | Profile $\chi^2(\delta)$ with the closed-form solution and $\alpha_{pol}$ minimized at each $\delta$; PINN1 trained from twelve initial values $\delta_0$; $\chi^2$ of each run at its own $\delta$ and $\alpha_{pol}$ | `data/` | `results/chi2_profile.csv`, `results/multistart_summary.csv`, `results/multistart_chi2.csv` |
| `01_train_PINN1` | Training of PINN1 | `data/` | `models/pinn1_model.pt`, `models/pinn1_scaler.json`, `results/pinn1_results.csv`, `results/pinn1_alpha_pol.csv` |
| `02_train_ANN` | Training of the ANN interpolator of $\alpha_{pol}$ | `results/pinn1_alpha_pol.csv` | `models/ANN.pt`, `models/ANN_scalers.json` |
| `03_train_PINN2` | Training of PINN2 on the measured conditions and a 10 × 10 grid of $C_{2b}$ and $\Delta P$ | `data/`, `models/pinn1_model.pt`, `models/pinn1_scaler.json`, `models/ANN.pt`, `models/ANN_scalers.json` | `models/pinn2_model.pt`, `results/pinn2_results.csv`, `results/pinn2_profiles.npz` |
| `04_results_and_sample_run` | Values reported in the article from the trained models, without training, and evaluation of PINN2 at a condition chosen by the user | `data/constants.json`, outputs of 01 to 03 | — |

The trained models and results are included, so notebook 04 runs directly without retraining.

## Main results

Values returned by notebook 04 from the included models.

| Quantity | Value |
|---|---|
| $\delta$ | 6.5361 μm |
| PINN1, $J_v$: MAPE / R² | 6.64 % / 0.9549 |

Deviation of the membrane concentrations from the closed-form solution (%):

| Model | $\tilde{C}_{2m}$ MAPE | $\tilde{C}_{2m}$ max | $\tilde{C}_{2m}$ bias | $\tilde{C}_{1m}$ MAPE | $\tilde{C}_{1m}$ max | $\tilde{C}_{1m}$ bias |
|---|---|---|---|---|---|---|
| PINN1 | 4.8923 | 14.6463 | 0.1782 | 0.1284 | 0.3410 | −0.0270 |
| PINN2 | 0.3209 | 0.7398 | −0.0686 | 0.1481 | 0.6309 | −0.1435 |

The 16 values of $\alpha_{pol}$ are listed in `results/pinn1_alpha_pol.csv`.

Values returned by notebook 00.

| Quantity | Value |
|---|---|
| $\chi^2(\delta)$ minimum | 5.4210 × 10⁻³ at $\delta$ = 0.001 μm (lower bound of the grid) |
| Largest feasible $\delta$ | 14.125 μm |

| Run | $\delta_0$ (μm) | $\delta_{final}$ (μm) | MAPE$_{J_v}$ (%) | $\chi^2$ |
|---|---|---|---|---|
| 1 | 0.0100 | 0.928 | 4.22 | 0.006188 |
| 2 | 0.0281 | 1.347 | 4.41 | 0.006528 |
| 3 | 0.0792 | 1.902 | 4.55 | 0.006970 |
| 4 | 0.2230 | 2.609 | 4.84 | 0.007649 |
| 5 | 0.6278 | 4.069 | 5.45 | 0.009349 |
| 6 | 1.767 | 6.514 | 6.84 | 0.013444 |
| 7 | 4.974 | 6.559 | 7.30 | 0.013514 |
| 8 | 14.00 | 6.532 | 6.73 | 0.013504 |
| 9 | 25.00 | 6.209 | 6.96 | 0.013265 |
| 10 | 67.86 | 6.580 | 6.63 | 0.013470 |
| 11 | 184.2 | 2.257 | 4.81 | 0.007399 |
| 12 | 500.0 | 383.8 | 103.15 | — |

## Reproducibility

Random seeds are fixed (`SEED = 42`) and deterministic algorithms are enabled. The package versions used are listed in `environment.yml`. Floating-point results may differ slightly across hardware and library versions; the trained models used for the reported results are included.

## License

MIT. See `LICENSE`.

## Citation

Citation details will be added upon publication of the article.
