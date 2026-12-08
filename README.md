# Classical vs. Quantum Kernels for Binary Classification and Their Practicality

Code and results for the 18-619 final project (Fall 2026)

**Team:** Steve Cho, Kushal Agrawal, Shunzhe Yang, Prateek Tandon, and Collin Shen

This repository is the cleaned submission snapshot. The full development history (commits by each team member) is at <https://github.com/kagrawal6/Quantum-Kernels-vs.-Classical-Kernels-for-Binary-Classification>.

## Results

Details are in our final report (submitted separately). All numbers are test F1, mean ± std over 5 seeds, at 4 features and 100 training points unless stated.

- **Accuracy:** the quantum kernel SVM (QSVM) ties the classical models but does not beat the best one: 0.934 vs. 0.919–0.939 on Breast Cancer and 0.866 vs. 0.857–0.870 on MNIST 3 vs 5 (`results/baseline.csv`).
- **Bandwidth:** at λ = 1 the kernel concentrates (mean off-diagonal value ≈ 0.08) and F1 drops to ≈ 0.5. The default λ = 0.05 was chosen on a validation split, not the test set.
- **Entanglement:** the Z map (no entangling gates, classically computable) scores within one standard deviation of the ZZ map; more repetitions or full entanglement do not help.
- **Shots:** at 1,024 shots per kernel entry F1 falls to 0.846 / 0.797; it approaches the exact kernel only around 10^5 shots.
- **Cost and hardware:** the simulated kernel is 2–3 orders of magnitude slower than classical kernels, and a 100 + 100 point run would cost about $11,000 on Amazon Braket at 1,024 shots. Our ~$31 run on Rigetti Cepheus-1-108Q tracked the exact kernel (correlation 0.98) with about four times the error expected from shot noise.

## Report figures and their sources

| Report | File | Made by | Data |
|---|---|---|---|
| Fig. 1 | `figures/qsvm_circuit.png` | diagram, no script | – |
| Fig. 2 | `figures/qsvm_bandwidth.png` | `scripts/plots/plot_qsvm_results.py` | `results/params.csv` |
| Fig. 3 | `figures/qsvm_circuit_design.png` | `scripts/plots/plot_qsvm_results.py` | `results/params.csv` |
| Fig. 4 | `figures/qsvm_shots.png` | `scripts/plots/plot_qsvm_results.py` | `results/shots.csv` |
| Fig. 5 | `figures/compare_features.png`, `figures/compare_train_size.png` | `scripts/plots/plot_classical_results.py` | `results/features.csv`, `results/train_size.csv` |
| Fig. 6 | `figures/compare_decision_boundaries.png` | `scripts/plots/plot_classical_results.py` | refits the models on 2 PCA features |
| Fig. 7 | `figures/timing.png`, `figures/qsvm_hardware_cost.png` | `scripts/plots/plot_qsvm_results.py` | `results/train_size.csv`, `results/features.csv`; prices in `configs/default.yaml` |
| Fig. 8 | `results/hardware/Cepheus-1-108Q_.../kernel_vs_exact.png` | `scripts/hardware/run_hardware.py --from-saved` | `results/hardware/Cepheus-1-108Q_.../` |
| Table I | – | – | `configs/default.yaml` |
| Table II | – | `scripts/experiments/summarize.py` | `results/baseline.csv` |
| RBF γ and training-size text (Sec. VI-B) | `figures/classical_gamma.png`, `figures/classical_learning_curves.png` | `scripts/plots/plot_classical_results.py` | `results/params.csv`, `results/train_size.csv` |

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

These overwrite the committed files in `figures/` and `results/hardware/` (the contents match up to floating-point rounding). Running any sweep also rewrites `results/machine.txt`. Use `--out <file>` for test runs; `git checkout -- figures results` restores the committed versions.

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
