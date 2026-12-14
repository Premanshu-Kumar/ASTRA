<div align="center">

<h1>
  ASTRA
  <br/>
  <sub>Automated Stellar Transient Recognition &amp; Analysis</sub>
</h1>

<p>
  <img src="https://img.shields.io/badge/Python-3.11%20%7C%203.12%20%7C%203.13-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python 3.11+"/>
  <img src="https://img.shields.io/badge/PyTorch-2.15.0-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white" alt="PyTorch 2.15.0"/>
  <img src="https://img.shields.io/badge/License-Apache_2.0-22c55e?style=for-the-badge" alt="Apache 2.0 License"/>
  <img src="https://img.shields.io/badge/TESS-lightkurve-8B5CF6?style=for-the-badge" alt="TESS lightkurve"/>
  <img src="https://img.shields.io/badge/Data%20Source-VSX%20%7C%20MAST-0EA5E9?style=for-the-badge" alt="VSX MAST"/>
  <img src="https://img.shields.io/badge/Web-Next.js%2016%20%2B%20Three.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" alt="Next.js Three.js"/>
</p>

<p>
  <strong>An end-to-end research pipeline and interactive web platform for classifying stellar variability from NASA TESS light curves.</strong><br/>
  Dual-Branch Hybrid CNN + Transformer · SHA256-Locked Dataset &amp; Splits · Temperature Calibration · MC Dropout Uncertainty · Fail-Closed ONNX / PyTorch Inference
</p>

</div>

---

## 🔭 Overview

**ASTRA** classifies variable stars into five astrophysical categories — **RR Lyrae**, **Cepheid**, **Eclipsing Binary**, **Solar-like**, and **Stable** — directly from dual-channel (raw + phase-folded) TESS photometry. On the frozen 944-star dataset (`661` train / `141` validation / `142` held-out test), the production **HybridTransformer (`shared`)** achieves **78.17% test accuracy** and **0.7677 macro F1**.

Beyond model training, ASTRA enforces strict scientific provenance and engineering safeguards:
- **Cryptographic Data & Split Integrity:** Every processed star (`944 × 5` files) and train/val/test split is SHA256-verified before use (`pipeline/prepare_from_repo.py`).
- **Central Configuration & Provenance:** Path resolution (`astra/config.py` with `ASTRA_*` overrides) and experiment lineage (`astra/provenance.py`) eliminate hardcoded machine paths.
- **Single Source of Truth for Metrics:** Published figures in `models/published_metrics.json` generate both `docs/metrics.md` and the platform's JSON artifacts (`pipeline/build_platform_artifacts.py`).
- **Fail-Closed Web Platform:** `astra-platform/` serves a 3D stellar explorer, light-curve inspector, and inference APIs that return explicit `503 inference_unavailable` responses when checkpoint weights are absent—never synthetic outputs.

---

## 🏛️ System Architecture

```mermaid
flowchart LR
    classDef research fill:#e0f2fe,stroke:#0369a1,stroke-width:2px,color:#0f172a
    classDef records fill:#fef3c7,stroke:#b45309,stroke-width:2px,color:#0f172a
    classDef platform fill:#f0fdf4,stroke:#15803d,stroke-width:2px,color:#0f172a
    classDef core fill:#f3e8ff,stroke:#7e22ce,stroke-width:2px,color:#0f172a

    subgraph Core ["Shared Core (astra/)"]
        CFG["config.py (ASTRA_* overrides)"]
        PROV["provenance.py (git + env + data hashes)"]
        CONS["console.py (UTF-8 stdio)"]
    end

    subgraph Pipeline ["Data & Artifact Pipeline (pipeline/)"]
        CAT["build_catalog.py & candidate_expander.py"]
        DL["dataset_builder.py (TESS/MAST)"]
        PREP["preprocess.py & dataset_audit.py"]
        VERIFY["prepare_from_repo.py"]
        ARTGEN["build_platform_artifacts.py"]
    end

    subgraph Training ["ML & Evaluation (training/)"]
        MODELS["HybridTransformer & StarCNN"]
        TRAIN["train_transformer.py & train_cnn.py"]
        CV["cross_validate.py (Grouped Nested CV)"]
        CAL["calibration.py & uncertainty.py"]
        EVAL["evaluate.py & verify_weights.py"]
        EXP["export_model.py & export_explainability_model.py"]
    end

    subgraph Records ["Single Source of Truth (models/ & data/)"]
        PM["published_metrics.json"]
        PW["published_weights.json"]
        FREEZE[("scientific_dataset_freeze_v2.csv (944 stars)")]
        DB[("astra.sqlite + artifacts/*.json + *.onnx")]
    end

    subgraph Web ["Web Platform (astra-platform/)"]
        UI["Next.js 16 + React 19 + Three.js UI"]
        API["App Router API (/api/*)"]
        INF["inference.ts (Fail-Closed Weight Gate)"]
    end

    Core --> Pipeline
    Core --> Training
    CAT --> DL --> PREP --> FREEZE
    FREEZE --> VERIFY --> TRAIN
    TRAIN --> CV --> CAL --> EVAL
    EVAL --> EXP --> DB
    PM --> ARTGEN --> DB
    PW --> EVAL
    FREEZE --> DB
    DB --> API
    API --> INF
    API --> UI

    class CFG,PROV,CONS core
    class CAT,DL,PREP,VERIFY,ARTGEN,MODELS,TRAIN,CV,CAL,EVAL,EXP research
    class PM,PW,FREEZE,DB records
    class UI,API,INF platform
```

---

## ⚠️ Scientific Integrity Notice

> [!IMPORTANT]
> **Published results** — The project's reported metrics come from the Phase 7C ground-truth audit. The trained weights are not in this repository, so they can't be recomputed from a clone. The committed test confusion matrices do reproduce the point metrics. [`docs/metrics.md`](docs/metrics.md) lists every number with its source and status.
> - **Test Accuracy:** 78.17% (111/142; 95% CI: [71.13%, 85.21%])
> - **Macro F1:** 0.7677 (95% CI: [0.6944, 0.8320])
> - **Dataset:** 944 stars, SHA256 fingerprint `f99b4b06f16952033b5445bb0682d059e9ea4c3f99320a05d31aebb25c2dbf58` (verified from the shipped files by `pipeline/prepare_from_repo.py`)
> - **Ground Truth Audit:** all 8 checks reported PASS with 0 mismatches (Premanshu Kumar).

> [!WARNING]
> **Experimental / Under-Represented Class** — The **Solar-like** class achieves the lowest per-class F1 of **0.52** on the test set, significantly below all other classes. This class contains only 142 samples in the full dataset (15.04%) and has notably higher predictive uncertainty. Solar-like classification results should be interpreted with caution and are not considered production-ready. Additional data collection is recommended before deploying ASTRA predictions for Solar-like targets in any scientific analysis.

> [!CAUTION]
> **Known limitations (audit of 2026-11-09 — see [`PROJECT_AUDIT.md`](PROJECT_AUDIT.md) and [`PROJECT_STATUS.md`](PROJECT_STATUS.md))**
> - **Model weights are not published in this repository.** The metrics above are internally consistent with the committed confusion matrices, but can't yet be reproduced from a clean clone. Their SHA256 hashes are recorded in [`models/published_weights.json`](models/published_weights.json); the investigation and recovery plan are in [`docs/model_recovery.md`](docs/model_recovery.md).
> - **The web platform does not run the model on its current deployment.** Prediction, explanation and upload endpoints return `503 inference_unavailable`, and the UI says so. Earlier versions showed synthetic outputs derived from catalog labels; those have been removed.
> - **The class labels are confounded with pipeline metadata** (period source, source catalog, cadence), so the catalog-vs-BLS subgroup gap and the headline accuracy need re-evaluation. A 3-feature metadata baseline scores 86.6% on the same test split. This is being addressed in the roadmap ([`UPDATED_ROADMAP.md`](UPDATED_ROADMAP.md)).
> - All CLI commands below are continuously verified against script `--help` interfaces by `tests/test_readme_commands.py`.

---

## ✨ Key Results

### 🏆 Model Comparison — Held-Out Test Set (N = 142)

| Model | Params | Test Accuracy | 95% CI | Macro F1 | 95% CI |
|:---|:---:|:---:|:---:|:---:|:---:|
| **HybridTransformer (shared)** ⭐ | 1,373,701 | **78.17%** | [71.13%, 85.21%] | **0.7677** | [0.6944, 0.8320] |
| CNN Dual-Branch | 1,043,333 | 78.17% | [71.83%, 84.51%] | 0.7635 | [0.6923, 0.8301] |
| HybridTransformer (cross) | 1,240,965 | 80.99% | [73.94%, 87.32%] | 0.7949 | [0.7252, 0.8594] |
| HybridTransformer (separate) | 1,687,557 | 84.51% | [78.17%, 90.16%] | 0.8394 | [0.7712, 0.9012] |
| HybridTransformer (only) | 316,933 | 72.54% | [64.79%, 80.28%] | 0.7127 | [0.6420, 0.7834] |

Accuracy and F1 are recomputed from each model's committed test confusion matrix; the CIs are recorded from the audit reports. The CNN row follows its confusion matrix and the Phase 7C audit; an earlier report (Phase 7A) lists different CNN figures that its matrix contradicts. Sources and status for every number: [`docs/metrics.md`](docs/metrics.md).

> **Note:** The `shared` variant is the production model selected for calibration, ONNX/TorchScript export, and the web platform — chosen for its balance of accuracy, parameter efficiency, and interpretable joint attention maps.

### 🧪 Baselines on the Same Test Split

Simple tabular baselines evaluated on the same frozen test split ([`training/baselines.py`](training/baselines.py), [ADR-0062](artifacts/decisions/ADR-0062-evaluation-protocol.md)):

| Baseline (Random Forest) | Inputs | Test Accuracy | 95% CI | Macro F1 |
|:---|:---|:---:|:---:|:---:|
| Pipeline shortcuts | cadence, sector count, period source | 62.68% | [54.93%, 70.42%] | 0.5722 |
| Light-curve statistics | 12 statistics of the network's own inputs (no period, no amplitude) | 79.58% | [72.54%, 85.92%] | 0.7867 |
| Physical scalars ¹ | log period, log amplitude, log SNR | 86.62% | [80.97%, 92.25%] | 0.8537 |
| All metadata ¹ | all six features above | 90.85% | [85.92%, 95.09%] | 0.8972 |

¹ For RR Lyrae, Cepheids and eclipsing binaries the period is the VSX catalog period (external information); for Solar-like and Stable stars it is a BLS-computed value.

The published transformer (78.17%, macro F1 0.7677) beats only the pipeline-shortcut baseline. Twelve statistics computed from its own inputs match it ([EXP-0003](artifacts/experiments/EXP-0003-lightcurve-feature-baseline.md)), and the metadata baselines reproduce [EXP-0001](artifacts/experiments/EXP-0001-metadata-baseline.md) exactly. Full details: [`docs/metrics.md`](docs/metrics.md).

### 🎯 Per-Class F1 — HybridTransformer (`shared`)

| Class | F1 Score | Interpretation |
|:---|:---:|:---|
| RR Lyrae | **0.94** | Excellent — highly discriminative periodic signature |
| Eclipsing Binary | **0.91** | Excellent — sharp transit morphology |
| Cepheid | **0.81** | Good — moderate light-curve variability |
| Stable | **0.66** | Moderate — confusion with low-amplitude variables |
| Solar-like | **0.52** | ⚠️ Experimental — low sample count, high ambiguity |

### 📊 Cross-Validation

> [!NOTE]
> No cross-validation result exists yet for the frozen 944-star dataset. The 5-fold, 3-seed table shown in earlier notes (mean validation accuracy 84.68%) came from an earlier experiment on a 269-star dataset ([`phase7_benchmark_report.md`](docs/engineering-log/phase7_benchmark_report.md)). `training/cross_validate.py` now excludes the frozen test stars, groups duplicates, picks each fold's epoch on an inner selection set, and scores the outer fold once with bootstrap CIs ([ADR-0062](artifacts/decisions/ADR-0062-evaluation-protocol.md)); a full run takes hours on CPU and has not been completed yet.

---

## 📁 Repository Structure

```text
ASTRA/
├── README.md, CITATION.cff, LICENSE, NOTICE    # Apache-2.0 licensed project documentation & citation
├── pyproject.toml, requirements.txt, requirements-lock.txt
├── lineage.json                                # Dataset freeze provenance
│
├── astra/                                      # Core configuration, console & provenance
│   ├── config.py                               # Repo-relative defaults + ASTRA_* env overrides
│   ├── console.py                              # UTF-8 stdio handling on Windows/Linux
│   └── provenance.py                           # Git SHA, package versions, dataset/split hashes
│
├── pipeline/                                   # Data acquisition, preprocessing & artifact build
│   ├── prepare_from_repo.py                    # Verify shipped data & rebuild data/phase6/
│   ├── build_catalog.py, candidate_expander.py # VSX/AAVSO + TIC catalog expansion
│   ├── dataset_builder.py, download_manager.py # TESS/MAST downloads via lightkurve
│   ├── preprocess.py                           # Normalize, detrend, phase-fold, resample (2, 1000)
│   ├── dataset_audit.py, freeze_phase6_splits.py
│   ├── build_platform_artifacts.py             # Generates docs/metrics.md & platform JSON artifacts
│   └── cli_validation.py, cleanup_data.py
│
├── training/                                   # Neural models, training, calibration & export
│   ├── models/
│   │   ├── hybrid_transformer.py               # HybridTransformer (shared, cross, separate, only)
│   │   ├── star_cnn.py                         # StarCNN dual-branch baseline
│   │   └── explainable_wrapper.py              # Wraps shared model to output [250x250] attention
│   ├── train_transformer.py, train_cnn.py      # Deterministic model training
│   ├── baselines.py, cross_validate.py         # Tabular baselines & test-free grouped nested CV
│   ├── calibration.py, uncertainty.py          # Temperature scaling & 30-pass MC Dropout
│   ├── evaluate.py, verify_weights.py          # Frozen-split evaluation + SHA256 verification
│   ├── export_model.py, export_explainability_model.py
│   ├── predict.py, visualize_attention.py
│   └── predict_inference.py, explain_inference.py, upload_inference.py
│
├── data/                                       # Catalog manifests & class definitions
│   ├── catalog_full.json, dataset_summary.json, labels.py
│
├── models/                                     # Authoritative records & published logs (no weights)
│   ├── published_metrics.json                  # Canonical published metrics & baseline records
│   ├── published_weights.json                  # Canonical SHA256 manifest for checkpoints & ONNX
│   └── saved/                                  # Experiment metadata, histories, matrices, T=1.257665
│
├── astra-platform/                             # Next.js 16 web application & shipped dataset
│   ├── data/processed/TIC_*/                   # 944 stars × 5 files, hash-locked
│   ├── data/scientific_dataset_freeze_v2.csv   # Cryptographic manifest
│   ├── data/astra.sqlite                       # Read-only SQLite star catalog
│   ├── data/artifacts/                         # Generated benchmark, calibration & registry JSON
│   ├── data/*.onnx                             # ONNX graphs (external .onnx.data weights absent)
│   ├── src/app/                                # UI pages + 16 API routes
│   ├── src/lib/server/                         # db.ts, query.ts, validation.ts, health.ts, inference.ts
│   └── tests/                                  # Vitest suite (351 tests)
│
├── docs/                                       # Metrics, model recovery, reproducibility & audit logs
├── tests/                                      # Pytest suite (264 tests + 1 xfail)
└── artifacts/decisions/                        # Architecture Decision Records (ADRs)
```

Runtime-generated directories (git-ignored): `data/phase6/` (created by `prepare_from_repo.py`), `outputs/` (script reports and checkpoints), `.venv/`, and `astra-platform/node_modules/`.

---

## 🚀 Quick Start

### Prerequisites

- **Python 3.11, 3.12, or 3.13**
- **PyTorch ≥ 2.0** (`2.15.0` CPU verified in CI and local `.venv`; CUDA/MPS used automatically if available)
- **Node.js ≥ 22.5** (for `astra-platform/`)

### 1. Clone the Repository

```bash
git clone https://github.com/premanshu-kumar/ASTRA.git
cd ASTRA
```

### 2. Install Python Dependencies

```bash
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install torch==2.15.0 --index-url https://download.pytorch.org/whl/cpu
pip install -r requirements.txt
```

For the exact CI dependency lock (excluding PyTorch, Python 3.11/3.12):

```bash
pip install torch==2.15.0 --index-url https://download.pytorch.org/whl/cpu
pip install -r requirements-lock.txt
```

### 3. Verify and Prepare the Frozen Dataset

Verify the shipped 944-star dataset (`astra-platform/data/`) and reconstruct the `data/phase6/` layout expected by training and evaluation scripts:

```bash
python pipeline/prepare_from_repo.py --verify-only   # Verify manifest + 944 stars x 5 files
python pipeline/prepare_from_repo.py                 # Build data/phase6/{processed,splits,audits}
```

### 4. Run Local Verification Suites

```bash
python -m pytest
python tools/scripts/validate_agentos.py
```

---

## ⚙️ End-to-End Pipeline

ASTRA executes in four sequential stages, passing SHA256-verified artifacts from data acquisition through deployment.

```mermaid
flowchart TD
    classDef p1 fill:#e0f2fe,stroke:#0369a1,stroke-width:2px,color:#0f172a
    classDef p2 fill:#f0fdf4,stroke:#15803d,stroke-width:2px,color:#0f172a
    classDef p3 fill:#fef3c7,stroke:#b45309,stroke-width:2px,color:#0f172a
    classDef p4 fill:#faf5ff,stroke:#6b21a8,stroke-width:2px,color:#0f172a

    subgraph P1 ["Stage 1: Data Acquisition (Network)"]
        A["build_catalog.py"] -->|VSX/AAVSO via VizieR| B["candidate_expander.py"]
        B -->|TIC Cross-Matching| C["dataset_builder.py"]
        C -->|TESS Light Curves via lightkurve| D[("Raw Light Curves")]
    end

    subgraph P2 ["Stage 2: Preprocessing & Freeze"]
        D --> E["preprocess.py"]
        E -->|Normalize, Detrend, Fold, 1000-pt Resample| F["dataset_audit.py"]
        F -->|Integrity & Duplicate Audit| G["freeze_phase6_splits.py"]
        G -->|SHA256 Manifest Lock| H[("944-Star Frozen Dataset")]
    end

    subgraph P3 ["Stage 3: Training, CV & Uncertainty"]
        H --> I["train_transformer.py / train_cnn.py"]
        I -->|Grouped Nested CV| J["cross_validate.py"]
        I -->|NLL Minimization| K["calibration.py"]
        K -->|30-Pass MC Dropout| L[("Checkpoints & Temperature")]
    end

    subgraph P4 ["Stage 4: Evaluation & Export"]
        L --> M["evaluate.py & verify_weights.py"]
        M -->|Bootstrap CIs & Hash Gate| N["export_model.py"]
        N -->|ONNX & TorchScript| O["visualize_attention.py"]
        O --> P["astra-platform Web App"]
    end

    class A,B,C,D p1
    class E,F,G,H p2
    class I,J,K,L p3
    class M,N,O,P p4
```

### Stage 1 — Data Acquisition (Historical / Network-Bound)

These scripts document how the catalog and raw light curves were originally retrieved from VizieR and MAST (raw light curves are not shipped in git):

```bash
python pipeline/build_catalog.py
python pipeline/candidate_expander.py
python pipeline/dataset_builder.py
```

### Stage 2 — Preprocessing & Freeze

```bash
python pipeline/preprocess.py
python pipeline/dataset_audit.py
python pipeline/freeze_phase6_splits.py
```

```mermaid
flowchart TD
    classDef step fill:#f8fafc,stroke:#64748b,stroke-width:2px,color:#0f172a
    classDef dec fill:#fef3c7,stroke:#d97706,stroke-width:2px,color:#0f172a
    classDef out fill:#f0fdf4,stroke:#16a34a,stroke-width:2px,color:#0f172a

    Raw["Raw TESS FITS/CSV Light Curve"] --> Norm["Median Normalization"]
    Norm --> Detrend["Detrending (window_length=0.5 days)"]
    Detrend --> Check{"Has Catalog Period?"}
    Check -->|Yes| Cat["Use VSX/AAVSO Catalog Period"]
    Check -->|No| BLS["Compute Period via Box Least Squares (BLS)"]
    Cat --> Fold["Phase-Fold: phase = (time mod period) / period"]
    BLS --> Fold
    Fold --> Resample["Dual-Channel Binning (1000 linear points)"]
    Detrend --> Resample
    Resample --> Out[("Dual-Channel Tensor (2, 1000): Raw & Folded")]

    class Raw,Norm,Detrend,Cat,BLS,Fold,Resample step
    class Check dec
    class Out out
```

### Stage 3 — Training, Calibration & Uncertainty

All training scripts read from `data/phase6/` (or `ASTRA_*` overrides) and write to `outputs/` by default:

```bash
# Train the production HybridTransformer (shared variant)
python training/train_transformer.py --variant shared --seed 42 --out-dir outputs/run_shared

# Train the CNN dual-branch baseline
python training/train_cnn.py --use-folded --augment --seed 42 --tag dual_aug --out-dir outputs/run_cnn

# Run test-free grouped nested cross-validation
python training/cross_validate.py --seeds 42 100 2026 --folds 5 --epochs 50

# Fit temperature scaling on validation logits
python training/calibration.py --checkpoint outputs/run_shared/best_star_transformer_shared.pt \
    --temperature-out outputs/run_shared/optimal_temperature.txt

# Quantify predictive entropy via 30-pass MC Dropout
python training/uncertainty.py --checkpoint outputs/run_shared/best_star_transformer_shared.pt \
    --temperature-file outputs/run_shared/optimal_temperature.txt --n-passes 30
```

### Stage 4 — Evaluation, Export & Attention Maps

```bash
# Single-star MC Dropout prediction
python training/predict.py --input data/phase6/processed/TIC_100009973 \
    --checkpoint outputs/run_shared/best_star_transformer_shared.pt

# Export attention visualization maps
python training/visualize_attention.py --checkpoint outputs/run_shared/best_star_transformer_shared.pt \
    --output-dir outputs/attention

# Export TorchScript & ONNX + benchmark CPU latency
python training/export_model.py --checkpoint outputs/run_shared/best_star_transformer_shared.pt \
    --out-dir outputs/export

# Evaluate on the frozen test split with 95% bootstrap CIs & provenance checks
python training/evaluate.py --checkpoint outputs/run_shared/best_star_transformer_shared.pt \
    --temperature-file outputs/run_shared/optimal_temperature.txt --out-dir outputs/evaluation
```

---

## 🏗️ Model Architecture

### HybridTransformer (`shared` variant) — 1,373,701 Parameters

The model accepts a dual-channel tensor `(B, 2, 1000)` combining raw and phase-folded light curves, extracts `125` local morphological tokens from each branch via 1D CNN tokenizers, concatenates them with learnable positional and branch embeddings (`250 × 128`), and encodes global temporal relationships through a 2-layer Pre-LN Transformer encoder before fusing with deep CNN tail representations.

```mermaid
flowchart TD
    classDef input fill:#e0f2fe,stroke:#0369a1,stroke-width:2px,color:#0f172a
    classDef raw fill:#fee2e2,stroke:#dc2626,stroke-width:2px,color:#0f172a
    classDef folded fill:#fef3c7,stroke:#d97706,stroke-width:2px,color:#0f172a
    classDef shared fill:#f3e8ff,stroke:#7c3aed,stroke-width:2px,color:#0f172a
    classDef head fill:#f0fdf4,stroke:#16a34a,stroke-width:2px,color:#0f172a

    Input["Dual-Channel Input (B, 2, 1000)"] --> RawCh["Raw Channel (B, 1, 1000)"]
    Input --> FoldCh["Folded Channel (B, 1, 1000)"]

    subgraph RawBranch ["Raw CNN Tokenizer & Tail"]
        RawCh --> RC1["Conv1d(1->32, k=7) + BN + ReLU + MaxPool(2)"]
        RC1 --> RC2["Conv1d(32->64, k=5) + BN + ReLU + MaxPool(2)"]
        RC2 --> RC3["Conv1d(64->128, k=5) + BN + ReLU + MaxPool(2)"]
        RC3 --> RTok["Raw Tokens (B, 125, 128)"]
        RC3 --> RTail["Conv1d(128->256->512) + AdaptiveAvgPool(1)"]
        RTail --> REmb["Raw Global Feature (B, 512)"]
    end

    subgraph FoldedBranch ["Folded CNN Tokenizer & Tail"]
        FoldCh --> FC1["Conv1d(1->32, k=7) + BN + ReLU + MaxPool(2)"]
        FC1 --> FC2["Conv1d(32->64, k=5) + BN + ReLU + MaxPool(2)"]
        FC2 --> FC3["Conv1d(64->128, k=5) + BN + ReLU + MaxPool(2)"]
        FC3 --> FTok["Folded Tokens (B, 125, 128)"]
        FC3 --> FTail["Conv1d(128->256) + AdaptiveAvgPool(1)"]
        FTail --> FEmb["Folded Global Feature (B, 256)"]
    end

    RTok --> PosR["Add Positional + Branch Embedding"]
    FTok --> PosF["Add Positional + Branch Embedding"]
    PosR --> CatTok["Concat Tokens (B, 250, 128)"]
    PosF --> CatTok

    subgraph Encoder ["Shared Pre-LN Transformer Encoder"]
        CatTok --> L1["Encoder Layer 1 (4 Heads, FFN=256) -> Attention (250x250)"]
        L1 --> L2["Encoder Layer 2 (4 Heads, FFN=256) -> Attention (250x250)"]
        L2 --> Pool["Global Mean Pool (B, 128)"]
    end

    Pool --> Fuse["Concat Features (B, 896)"]
    REmb --> Fuse
    FEmb --> Fuse

    subgraph Classifier ["Classification Head"]
        Fuse --> H1["Linear(896->384) + BN + ReLU + Dropout(0.2)"]
        H1 --> H2["Linear(384->128) + BN + ReLU + Dropout(0.2)"]
        H2 --> H3["Linear(128->5)"]
    end

    H3 --> Logits["5-Class Logits (B, 5)"]

    class Input,RawCh,FoldCh input
    class RC1,RC2,RC3,RTok,RTail,REmb,PosR raw
    class FC1,FC2,FC3,FTok,FTail,FEmb,PosF folded
    class CatTok,L1,L2,Pool shared
    class Fuse,H1,H2,H3,Logits head
```

Other implemented architectures in `training/models/`:
- **`cross` (1,240,965 params):** Folded tokens cross-attend over raw tokens.
- **`separate` (1,687,557 params):** Independent self-attention encoders per channel.
- **`only` (316,933 params):** Linear patch-projection (`kernel=8, stride=8`) Transformer without CNN hierarchy.
- **`StarCNN` (1,043,333 params):** Pure dual-branch CNN baseline without self-attention.

---

## 📈 Results

### Test Set Performance (`N = 142`, Held-Out)

| Metric | Value | 95% CI |
|:---|:---:|:---:|
| Accuracy | **78.17%** | [71.13%, 85.21%] |
| Macro F1 | **0.7677** | [0.6944, 0.8320] |
| Weighted F1 | 0.7784 | [0.7076, 0.8485] |
| ECE (raw → calibrated, `T = 1.257665`) | 0.0810 → 0.0442 | — |
| NLL (calibrated) | not recorded | — |

Calibration values come from [`ground_truth_calibration.md`](docs/engineering-log/ground_truth_calibration.md). That audit lists NLL equal to ECE (a copy error), so no valid NLL is recorded. The ECE 0.0478 and NLL 0.5332 shown in earlier notes came from the superseded 269-star experiment.

<p align="center">
  <img src="models/saved/test_confusion_matrix_transformer_shared.png" alt="Test set confusion matrix — HybridTransformer (shared)" width="480"/>
</p>

### Selective Prediction via MC Dropout Uncertainty

By thresholding on model confidence across 30 stochastic MC Dropout passes, accuracy can be traded for coverage (recorded in [`ground_truth_uncertainty.md`](docs/engineering-log/ground_truth_uncertainty.md)):

| Confidence Threshold | Coverage | Accuracy |
|:---:|:---:|:---:|
| 0.5 | 86.6% | 84.6% |
| 0.6 | 78.9% | 88.4% |
| 0.7 | 71.8% | 92.2% |
| 0.8 | 63.4% | 93.3% |
| 0.9 | 43.0% | 98.4% |

**Uncertainty correlation:** incorrect predictions have a mean predictive entropy of **0.9998 nats**, versus **0.4973 nats** for correct ones, yielding an error-detection AUROC of **0.8628**. (Earlier notes reporting 85.82% coverage and 0.84 / 0.53 nats came from the superseded 269-star experiment.)

### Period Source Subgroup Analysis (Test Set, `shared`)

| Subgroup | N | Accuracy |
|:---|:---:|:---:|
| Catalog Period (VSX-sourced) | 90 | 90.00% |
| BLS Fallback (computed) | 52 | 57.69% |

> [!NOTE]
> The 32-percentage-point gap between catalog-period and BLS-fallback stars reflects the difficulty of classifying stars whose periods were estimated by Box Least Squares rather than verified in cataloged surveys ([`docs/engineering-log/phase7_testset_results.md`](docs/engineering-log/phase7_testset_results.md)).

---

## 🔁 Reproducing Results

| Step | Status | Details |
|---|---|---|
| Dataset, manifest & frozen splits | ✅ Verified | Checked by `pipeline/prepare_from_repo.py` |
| Training & cross-validation CLIs | ✅ Runnable | Verified end-to-end on CPU in `tests/test_train_cli.py` |
| Frozen test evaluation & bootstrap CIs | ✅ Verified | `training/evaluate.py` reproduces published point metrics from confusion matrices |
| Exact published test checkpoint (`78.17%`) | ❌ Missing weights | `best_star_transformer_shared.pt` (`bf374ce4…`) is not in git ([recovery plan](docs/model_recovery.md)) |

### Verify Split Integrity

```bash
python -c "
import hashlib, pathlib

hashes = {
    'docs/engineering-log/phase6_train_ids.json': '5a9bf6c6ad40757a52d0f4a044626e82a4876839b175f5070fb28834c815eed0',
    'docs/engineering-log/phase6_val_ids.json':   'c733ab95c4a22ebc29ca123b2e923c8b8069933ccdff2e9f03a3fdc882f761b3',
    'docs/engineering-log/phase6_test_ids.json':  '2b62970d610f66f12711b6d9594305b33961a04d17c48807bd6123562350f4c0',
}

for path, expected in hashes.items():
    actual = hashlib.sha256(pathlib.Path(path).read_bytes()).hexdigest()
    print('OK  ' if actual == expected else 'FAIL', path)
"
```

### Verify Recovered Weights

```bash
python training/verify_weights.py --require best_star_transformer_shared.pt
python training/evaluate.py --checkpoint models/saved/best_star_transformer_shared.pt \
    --temperature-file models/saved/optimal_temperature_transformer_shared.txt --require-published
```

### Cryptographic Artifact Registry

| Artifact | SHA256 |
|:---|:---|
| Dataset manifest (`scientific_dataset_freeze_v2.csv`) | `f99b4b06f16952033b5445bb0682d059e9ea4c3f99320a05d31aebb25c2dbf58` |
| Train split IDs | `5a9bf6c6ad40757a52d0f4a044626e82a4876839b175f5070fb28834c815eed0` |
| Validation split IDs | `c733ab95c4a22ebc29ca123b2e923c8b8069933ccdff2e9f03a3fdc882f761b3` |
| Test split IDs | `2b62970d610f66f12711b6d9594305b33961a04d17c48807bd6123562350f4c0` |
| Transformer Shared checkpoint | `bf374ce492825916f2f97a4e29673a1eca35f76cc08f603b384d103fbe95d388` |
| CNN Dual checkpoint | `65da1034868c5460b2c269e1a11936864fe6191fa81116d5fe2be934d8478af2` |

---

## 🌐 Web Platform (`astra-platform/`)

The interactive research platform is built with **Next.js 16.2.9**, **React 19.2.4**, **Three.js (`@react-three/fiber`)**, **ONNX Runtime Node 1.26.0**, **Recharts 3.8.1**, **Tailwind CSS 4**, and **Zustand 5**, backed by a shared read-only SQLite handle (`astra.sqlite`).

### Request & Fail-Closed Inference Architecture

```mermaid
sequenceDiagram
    actor User
    participant UI as Next.js Client UI
    participant API as App Router API (/api/*)
    participant DB as SQLite & Artifacts (db.ts)
    participant Gate as Weight & Input Gate (inference.ts)
    participant Runtime as ONNX / PyTorch Worker (shell: false)

    User->>UI: Explore catalog, target dossier, or upload curve
    UI->>API: GET /api/stars, /api/metrics, or POST /api/upload
    API->>Gate: Validate query / JSON payload (400 on invalid input)
    API->>DB: Query immutable astra.sqlite or artifacts/*.json
    alt Catalog / Metrics / Health Request
        DB-->>API: Verified rows, hashes, or DEGRADED status
        API-->>UI: 200 JSON response
    else Live Inference Request (/api/predict, /api/explain, /api/upload)
        Gate->>Gate: Check .onnx.data / .pt weights on disk
        alt Weights Present & Verified
            Gate->>Runtime: Spawn Python (args array + stdin) or ONNX Session
            Runtime-->>API: Calibrated probabilities + 250x250 attention
            API-->>UI: 200 Prediction + Attention Map
        else Weights Missing on Clone
            Gate-->>API: inference_unavailable
            API-->>UI: 503 inference_unavailable (never fabricated)
        end
    end
```

### Running the Web Platform Locally

```bash
cd astra-platform
npm ci
npm run dev         # http://localhost:3000
```

Verification suite:

```bash
npm run typecheck   # TypeScript (tsc --noEmit)
npm run lint        # ESLint
npm test            # Vitest (351 tests: API, security, accessibility, no-fabrication)
npm run build       # Production Next.js build
```

---

## 📋 Dataset Summary

| Property | Value |
|:---|:---|
| Total Stars | **944** |
| Classes | 5 (`RR Lyrae`, `Cepheid`, `Eclipsing Binary`, `Solar-like`, `Stable`) |
| Train / Val / Test Split | `661` / `141` / `142` |
| Input Tensor Shape | `(2, 1000)` — raw photometry + phase-folded |
| Period Sources | `597` catalog (VSX/AAVSO) · `347` BLS-computed |
| SHA256 Fingerprint | `f99b4b06f16952033b5445bb0682d059e9ea4c3f99320a05d31aebb25c2dbf58` |

| Class | Count | Share |
|:---|:---:|:---:|
| Cepheid | 230 | 24.36% |
| RR Lyrae | 217 | 22.99% |
| Stable | 205 | 21.72% |
| Eclipsing Binary | 150 | 15.89% |
| Solar-like | 142 | 15.04% |

---

## 💬 Citation

If you use ASTRA in your research, please cite [`CITATION.cff`](CITATION.cff):

```bibtex
@software{kumar2026astra,
  author    = {Kumar, Premanshu},
  title     = {{ASTRA}: Automated Stellar Transient Recognition \& Analysis},
  year      = {2026},
  version   = {1.0.0},
  url       = {https://github.com/premanshu-kumar/ASTRA},
  license   = {Apache-2.0},
  abstract  = {An end-to-end machine learning pipeline for automated classification
               of stellar variability from TESS light curves, implementing a Hybrid
               CNN + Transformer architecture achieving 78.17\% test accuracy across
               five stellar variability classes on a verified dataset of 944 stars
               with cryptographic integrity guarantees.}
}
```

---

## 📄 License

This project is licensed under the **Apache License 2.0** — see [`LICENSE`](LICENSE) and [`NOTICE`](NOTICE) for details.

---

<div align="center">
<sub>Built with 🔭 by <a href="https://github.com/premanshu-kumar">Premanshu Kumar</a> · ASTRA v1.0.0 · 2026</sub>
</div>
