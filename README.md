# Classical vs. Quantum Kernels for Binary Classification and Their Practicality

Code and results for the 18-619 final project (Fall 2026)

## Structure

```
README.md
requirements.txt          Python packages (everything except the real-hardware run)
requirements-hardware.txt extra package for the AWS Braket run
configs/default.yaml      all default and sweep settings
data/raw/mnist_3v5.npz    MNIST 3 vs 5 subset (Breast Cancer loads from scikit-learn)
src/                      library code, imported by the scripts
  data/                   load, split, PCA, scale to [0, pi]
  classical/              linear and RBF kernels, MLP
  quantum/                Z/ZZ feature maps, fidelity kernel, hardware helpers
  evaluation/             metrics, timing, C tuning, sweep runner
scripts/                  entry points (run from the project root)
  checks/                 sanity checks of the data and kernels
  design/                 bandwidth and PCA selection studies
  experiments/            main sweeps and summary tables
  hardware/               AWS Braket run
  plots/                  figures from saved results
results/                  saved CSVs from every sweep and the hardware run
figures/                  all figures
```

## Setup

Tested with Python 3.13 on macOS. Python 3.11+ should work.

```bash
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

## Regenerate the figures from saved results

```bash
python scripts/plots/plot_qsvm_results.py
python scripts/plots/plot_classical_results.py
python scripts/plots/plot_datasets.py
python scripts/hardware/run_hardware.py --from-saved    # hardware plot and summary
```

## Rerun the experiments

Run from the project root. Each sweep appends to its CSV in `results/` and skips runs already there, so delete the CSV (or pass `--out <file>`) to start fresh.

```bash
# Sanity checks (optional)
python scripts/checks/check_data.py
python scripts/checks/check_kernels.py

# Sweeps
python scripts/experiments/run_experiment.py --sweep baseline   
python scripts/experiments/run_experiment.py --sweep features   
python scripts/experiments/run_experiment.py --sweep params     
python scripts/experiments/run_experiment.py --sweep shots      
python scripts/experiments/run_experiment.py --sweep train_size  

# Mean ± std tables
python scripts/experiments/summarize.py results/baseline.csv
```

Quick test: `python scripts/experiments/run_experiment.py --sweep baseline --seeds 0 --datasets breast_cancer --out results/test.csv`. Add `--dry-run` to list runs without running them.

Design studies (optional, validation split only):

```bash
python scripts/design/compare_reduction.py
python scripts/design/pick_bandwidth.py
python scripts/design/bandwidth_study.py
```

## Real hardware (optional, paid)

Needs `pip install -r requirements-hardware.txt` and AWS credentials (`aws configure`, region `us-west-1`). Settings are in the `hardware:` section of `configs/default.yaml`.

| Command | Cost |
|---|---|
| `python scripts/hardware/run_hardware.py --from-saved` | free: rebuilds results from the saved device run |
| `python scripts/hardware/run_hardware.py` | free: prints circuit count and cost per device |
| `python scripts/hardware/run_hardware.py --local aer` | free: full pipeline on a local simulator |
| `python scripts/hardware/run_hardware.py --smoke-test` | ~$0.39: one circuit on the device |
| `python scripts/hardware/run_hardware.py --submit` | ~$29: the full run |

Paid modes ask you to type the dollar amount first and refuse if a run would exceed $50 or total spend would exceed $80.

## AI Acknowledgement

We used Claude and ChatGPT to debug and set up the scripts needed to run the list of experiments that we proposed. They helped us format the scripts, such that appropriate actions are taken. They also explained what libraries can be used to do certain operations and to generate figures. For running on hardware, Claude gave guidance on how to ensure we do not go above the maximum usage credit. AI tools also helped us understand concepts, edit text and write documentation. The group chose the experiments, ran them, checked the results, and is responsible for the implementation, results and conclusions.
