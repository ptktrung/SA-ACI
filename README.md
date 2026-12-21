# Beyond Marginal Coverage: Spatial Coverage Equity of Uncertainty-Calibrated Online Graph Imputation

Official reproducibility repository for the manuscript:

> **Beyond Marginal Coverage: Auditing Spatial Coverage Disparity of Conformal and Empirical Uncertainty-Calibrated Graph Imputation Across Urban Sensor Deserts**  
> *Target Journal: International Journal of Intelligent Transportation Systems Research (Springer Nature)*

This repository reproduces all **30-seed experiments**, **paired Wilcoxon–Holm statistical tests**, **boundary sweeps** (`BLOCK` outage duration up to 160 minutes and `MNAR` censoring steepness), **Tables 1–4**, and **Figures 1–4** (vector `.pdf` + 300 DPI `.png`) across **METR-LA**, **PEMS-BAY**, and **PeMSD4-flow**.

---

## 1. Repository Structure

```text
.
├── manuscript.md                                # Final IJITSR 10-page 2-column manuscript
├── README.md                                    # This reproducibility guide
├── spatial_conformal_imputation_benchmark.py    # Master 30-seed Stage 1 benchmark & sweeps
├── generate_paper1_figures.py                   # Vector PDF + 300 DPI PNG figure generator
├── data/                                        # Public datasets (downloaded by user)
│   ├── metr-la.h5
│   ├── distances_la_2012.csv
│   ├── pems-bay.h5
│   ├── distances_bay_2017.csv
│   ├── pems04.npz
│   └── pems04_distance.csv
└── results_ijitsr/                              # Auto-generated CSVs, manifests, & figures
    ├── metr_la/
    ├── pems_bay/
    ├── pemsd4_flow/
    └── figures/
```

---

## 2. Environment Setup & Library Verification

### 2.1. Install Required Python Libraries

Python **3.9–3.15** is supported (tested on Windows/Linux CPU and optional CUDA GPU). Create a virtual environment and install the dependencies:

```bash
python -m venv .venv
# Windows PowerShell:
.\.venv\Scripts\Activate.ps1
# Linux / macOS:
# source .venv/bin/activate

pip install --upgrade pip
pip install numpy pandas scipy matplotlib h5py tables
```

*(Optional)* For GPU-accelerated diffusion matrix multiplications on NVIDIA GPUs, install PyTorch (`pip install torch`). The benchmark automatically falls back to NumPy BLAS on CPU if PyTorch or CUDA is unavailable.

### 2.2. Verify Installed Libraries (Quick Check)

Run this one-line verification command to confirm all required packages and HDF5 backends load cleanly before running experiments:

```bash
python -c "import sys, numpy, pandas, scipy, matplotlib; print('Python:', sys.version.split()[0]); print('NumPy:', numpy.__version__, '| Pandas:', pandas.__version__, '| SciPy:', scipy.__version__, '| Matplotlib:', matplotlib.__version__); h5 = []; exec('try:\n import h5py; h5.append(\"h5py \"+h5py.__version__)\nexcept ImportError: pass\ntry:\n import tables; h5.append(\"PyTables \"+tables.__version__)\nexcept ImportError: pass'); print('HDF5 backends:', ', '.join(h5) if h5 else 'MISSING! Install h5py or tables'); exec('try:\n import torch; print(\"PyTorch:\", torch.__version__, \"| CUDA available:\", torch.cuda.is_available())\nexcept ImportError: print(\"PyTorch: not installed (CPU NumPy mode active)\")')"
```

---

## 3. Public Dataset Preparation

Place the three public highway loop-detector benchmarks inside `./data/` using the filenames below:

| Dataset | Traffic Matrix File | Road-Geodesic Distance File | Public Source |
| :--- | :--- | :--- | :--- |
| **METR-LA** (207 sensors, 5-min speed) | `data/metr-la.h5` | `data/distances_la_2012.csv` | [DCRNN GitHub / Li et al. (2018)](https://github.com/liyaguang/DCRNN) |
| **PEMS-BAY** (325 sensors, 5-min speed) | `data/pems-bay.h5` | `data/distances_bay_2017.csv` | [DCRNN GitHub / Li et al. (2018)](https://github.com/liyaguang/DCRNN) |
| **PeMSD4** (307 sensors, 5-min flow/occ/speed) | `data/pems04.npz` | `data/pems04_distance.csv` | [ASTGCN GitHub / Guo et al. (2019)](https://github.com/guoshnBJTU/ASTGCN) |

### Verify Dataset Files Before Running

```bash
python -c "from pathlib import Path; req=['data/metr-la.h5','data/distances_la_2012.csv','data/pems-bay.h5','data/distances_bay_2017.csv','data/pems04.npz','data/pems04_distance.csv']; [print(('OK     ' if Path(f).exists() else 'MISSING'), f) for f in req]"
```

---

## 4. Running the Python Reproduction Scripts

### Step 1: 10-Second Synthetic Smoke Test (No Dataset Downloads Required)

Verify the full pipeline end-to-end (3 seeds, `p_miss = 0.20`, all 5 uncertainty wrappers):

```bash
python spatial_conformal_imputation_benchmark.py --dataset synthetic --smoke-test --out-dir ./results_ijitsr/smoke_test
```

### Step 2: Full 30-Seed Real-World Benchmarks & Boundary Sweeps

Each command runs **30 paired PCG64 seeds** across all 4 mechanisms (`MCAR`, `MAR`, `BLOCK`, `MNAR`) $\times$ 4 rates (`0.10`, `0.20`, `0.30`, `0.40`), all 5 uncertainty wrappers (`Global_Gaussian`, `SCP`, `ERLT_36`, `Global_ACI`, `SA_ACI`), paired Wilcoxon–Holm tests, plus both boundary sweeps (`--run-block-sweep` and `--run-mnar-sweep`).

#### Windows PowerShell

```powershell
# 1. METR-LA (Speed, mph)
python .\spatial_conformal_imputation_benchmark.py `
  --dataset metr_la `
  --data-file .\data\metr-la.h5 `
  --dist-file .\data\distances_la_2012.csv `
  --seeds 30 --run-block-sweep --run-mnar-sweep `
  --out-dir .\results_ijitsr\metr_la

# 2. PEMS-BAY (Speed, mph)
python .\spatial_conformal_imputation_benchmark.py `
  --dataset pems_bay `
  --data-file .\data\pems-bay.h5 `
  --dist-file .\data\distances_bay_2017.csv `
  --seeds 30 --run-block-sweep --run-mnar-sweep `
  --out-dir .\results_ijitsr\pems_bay

# 3. PeMSD4-flow (Traffic Flow, veh/5min, channel=0)
python .\spatial_conformal_imputation_benchmark.py `
  --dataset pemsd4 `
  --data-file .\data\pems04.npz `
  --dist-file .\data\pems04_distance.csv `
  --pemsd4-channel 0 `
  --seeds 30 --run-block-sweep --run-mnar-sweep `
  --out-dir .\results_ijitsr\pemsd4_flow
```

#### Linux / macOS Bash

```bash
python spatial_conformal_imputation_benchmark.py --dataset metr_la --data-file data/metr-la.h5 --dist-file data/distances_la_2012.csv --seeds 30 --run-block-sweep --run-mnar-sweep --out-dir results_ijitsr/metr_la
python spatial_conformal_imputation_benchmark.py --dataset pems_bay --data-file data/pems-bay.h5 --dist-file data/distances_bay_2017.csv --seeds 30 --run-block-sweep --run-mnar-sweep --out-dir results_ijitsr/pems_bay
python spatial_conformal_imputation_benchmark.py --dataset pemsd4 --data-file data/pems04.npz --dist-file data/pems04_distance.csv --pemsd4-channel 0 --seeds 30 --run-block-sweep --run-mnar-sweep --out-dir results_ijitsr/pemsd4_flow
```

### Step 3: Generate All 4 Publication Figures

Once all three dataset folders exist under `./results_ijitsr/`, generate all vector `.pdf` and 300 DPI `.png` figures:

```bash
python generate_paper1_figures.py --results-dir ./results_ijitsr --out-dir ./results_ijitsr/figures
```

---

## 5. Optional Reviewer Sensitivity Commands (Audit Lag, Step Size, & Stratification Cutoff)

If a referee requests numerical sensitivity tables during peer review, run these single-command ablations directly (example shown for `PeMSD4-flow` at `BLOCK 20%` and `MNAR 30%`):

```powershell
# A. Causal audit lag (30-min delayed log flush: --audit-lag 6) & live observed probe mode (--aci-feedback probe)
python .\spatial_conformal_imputation_benchmark.py --dataset pemsd4 --data-file .\data\pems04.npz --dist-file .\data\pems04_distance.csv --pemsd4-channel 0 --mechanisms BLOCK MNAR --rates 0.20 0.30 --seeds 30 --audit-lag 6 --out-dir .\results_ijitsr\sens_lag6
python .\spatial_conformal_imputation_benchmark.py --dataset pemsd4 --data-file .\data\pems04.npz --dist-file .\data\pems04_distance.csv --pemsd4-channel 0 --mechanisms BLOCK MNAR --rates 0.20 0.30 --seeds 30 --aci-feedback probe --out-dir .\results_ijitsr\sens_probe

# B. Online step-size sensitivity (gamma_aci in {0.005, 0.02, 0.05})
python .\spatial_conformal_imputation_benchmark.py --dataset pemsd4 --data-file .\data\pems04.npz --dist-file .\data\pems04_distance.csv --pemsd4-channel 0 --mechanisms BLOCK MNAR --rates 0.20 0.30 --seeds 30 --gamma-aci 0.02 --out-dir .\results_ijitsr\sens_gamma002

# C. Core-Periphery stratification cutoff sensitivity (rho_periph in {0.25, 0.50})
python .\spatial_conformal_imputation_benchmark.py --dataset pemsd4 --data-file .\data\pems04.npz --dist-file .\data\pems04_distance.csv --pemsd4-channel 0 --mechanisms BLOCK MNAR --rates 0.20 0.30 --seeds 30 --rho-periph 0.25 --out-dir .\results_ijitsr\sens_rho025
```

---

## 6. Expected Output Files & Manuscript Mapping

### 6.1. Per-Dataset Numerical Outputs (`results_ijitsr/<dataset>/`)

| Output File | Description | Maps To in `manuscript.md` |
| :--- | :--- | :--- |
| `run_manifest.json` | Exact Python/library versions, split indices, core/periphery counts, hyperparameters, runtime | **Table 1** & Section 3.2 |
| `table_point_imputation_summary.csv` | 30-seed mean, SD, and 95% bootstrap CI for `SLD-UG-P`, `LOCF`, and `Geodesic_kNN` RMSE/MAE | **Table 2** (Section 4.2) |
| `table_calibration_summary.csv` | Full 48-cell 30-seed audit (`PICP_90`, Core/Periph, `Delta_PICP_90`, `MPIW_90`, `Winkler_90`) for all 5 wrappers | **Table 3** (Section 4.3) & **Figure 2** |
| `table_wilcoxon_holm_tests.csv` | Two-sided paired Wilcoxon $W$, raw $p$, Holm-adjusted $p_{\text{Holm}}$, and paired Cohen's $d_z$ (`SA_ACI` vs. all 4 baselines) | Section 4.4 |
| `table_block_duration_sweep.csv` | 30-seed `BLOCK` outage sweep ($L_{\text{block}} \in \{1, 2, 4, 8, 12, 16, 32\}$ steps at $p_{\text{miss}}=0.20$) | **Table 4** (left) & **Figure 3** |
| `table_mnar_severity_sweep.csv` | 30-seed `MNAR` logistic steepness sweep ($\text{severity\_scale} \in \{0.5, 1.0, 2.0, 4.0\}$ at $p_{\text{miss}}=0.20$) | **Table 4** (right) & **Figure 4** |
| `raw_calibration_per_seed.csv` | Unaggregated per-seed interval metrics (2,400 rows per dataset) for full auditability | Supplementary Verification |
| `raw_point_imputation_per_seed.csv` | Unaggregated per-seed point imputation errors (1,440 rows per dataset) | Supplementary Verification |

### 6.2. Publication Figures (`results_ijitsr/figures/`)

| Figure Files (`.pdf` & 300 DPI `.png`) | Description | Manuscript Placement |
| :--- | :--- | :--- |
| `fig01_pipeline_architecture.(pdf\|png)` | Stage 1 strictly causal pipeline (`SLD-UG-P` + `ERLT_36` + `SA-ACI` + delayed audit loop) | **Figure 1** (Section 3) |
| `fig02_spatial_disparity_inversion.(pdf\|png)` | Core vs. Sensor-Desert $\text{PICP}_{90}$ inversion & $\Delta\text{PICP}_{90}$ bar chart across 3 cities | **Figure 2** (Section 4.3) |
| `fig03_block_duration_sweep.(pdf\|png)` | 30-seed `BLOCK` outage duration curves (5–160 min) with 95% bootstrap CI bands | **Figure 3** (Section 4.5) |
| `fig04_mnar_failure_boundary.(pdf\|png)` | 30-seed `MNAR` steepness sweep & *burst-lag* boundary marker at $\text{severity\_scale} = 2.0$ | **Figure 4** (Section 4.5) |
## Note on script versions (added 21 Dec 2026)

The run_manifest.json files name `spatial_conformal_imputation_benchmark.py` (13 Dec), the script that produced the reported results. The released `spatial_conformal_graph_imputation_benchmark.py` (14 Dec) has identical logic. It differs only in comments and in two added CLI flags (`--alpha-s`, `--rho-periph`) whose defaults equal the reported values. A CPU-only rerun of the released script (`--force-cpu`, PeMSD4-flow, seeds 0 to 1, BLOCK and MNAR at 20%) reproduced the stored per-seed coverage values exactly. Widths and Winkler scores agreed to a relative difference of 1.1e-7 or less.
