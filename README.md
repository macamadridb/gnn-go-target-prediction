[Español](README-es.md)

# gnn-go-target-prediction

# GNN-GO — Replicable Pipeline for Molecular Target Discovery from PPI Networks — EN

This repository contains the code, data, and results associated with the work of **Macarena Madrid** and **Mabel Vidal Miranda** (Computer Engineering / Informatics, Universidad de Concepción).
Specifically, the **code developed for replication** is located in the `notebooks/` directory.

The pipeline is fully general: it runs on **any PPI network** derived from transcriptomic data. The `example_data/` folder contains a ready-to-run dataset from *Caligus rogercresseyi* / *Salmo salar* (sea-louse infestation in Atlantic salmon).

## Objective

This template allows you to run the entire pipeline on any PPI network, starting from raw data to the characterisation of functional modules:

1. Data and feature preparation
2. Hyperparameter search for the GNN
3. GNN training and evaluation
4. Clustering optimisation on node embeddings
5. Analysis and characterisation of functional modules
6. Visualisations (UMAP, lollipop, GO enrichment, module composition)

---

## 1. Structure

```
gnn-go-target-prediction/
├── notebooks/
│   ├── 01_data_preprocessing.ipynb
│   ├── 02_tuning.ipynb
│   ├── 03_model_training.ipynb
│   ├── 04_clustering_search.ipynb
│   ├── 05_module_analysis.ipynb
│   └── 06_visualizations.ipynb
├── example_data/          ← Caligus rogercresseyi example (ready to run)
│   ├── Edge.csv
│   ├── GO.csv
│   ├── metadata_GO.csv
│   ├── metadata_proteins.csv
│   └── README.md
├── input/                 ← Place YOUR data files here
├── output/                ← Generated automatically
├── requirements.txt
└── README.md
```

---

## 2. Requirements and Installation

The project was developed using **Python 3.10 or 3.11** and requires the installation of several additional libraries for data processing and GNN model training.

Install all required libraries with:

```bash
pip install -r requirements.txt
```

> :bulb: **Note:** If you have a GPU, you can speed up model training by installing the CUDA-compatible version of PyTorch.
> Follow the official installation guide here: https://pytorch.org/get-started/locally

### Quick start with the example dataset

```bash
cp example_data/Edge.csv example_data/GO.csv \
   example_data/metadata_proteins.csv example_data/metadata_GO.csv \
   input/
```

Then run the notebooks in order: `01 → 02 → 03 → 04 → 05 → 06`.

---

## 3. Input Files (folder `input/`)

> :warning: **Make sure your data files are placed in this folder before running the pipeline!**

### 1. `Edge.csv` (separator: tab `\t`, with header)

| Column | Description |
|--------|-------------|
| `proteina1` | First protein of the interaction |
| `proteina2` | Second protein of the interaction |
| `interaction_score` | StringDB combined score (0–1) |

Example:
```
proteina1	proteina2	interaction_score
STAT1	IRF8	0.712
CEBPB	NFKB2	0.831
```

### 2. `GO.csv` (separator: tab `\t`, with header)

| Column | Description |
|--------|-------------|
| `proteina` | Protein identifier |
| `GO_term` | GO term identifier (e.g., GO:0006518) |

### 3. `metadata_proteins.csv` (separator: comma `,`, with header)

| Column | Description |
|--------|-------------|
| `proteina` | Protein identifier |
| `Target_type` | `Single protein`, `Complex`, `Unknown` |
| `Target_group` | Condition label (e.g., `spring`, `autumn`) |
| `Target_group_score_normalized` | Score in [0, 1] |
| `DEG` | `up`, `down`, or `none` |

### 4. `metadata_GO.csv` (separator: comma `,`, with header)

| Column | Description |
|--------|-------------|
| `GO_term` | GO term identifier |
| `Term_Name_Clean` | Human-readable GO term name |
| `Ontology` | `Biological process`, `Molecular Function`, or `Cellular Component` |

---

## 4. Modification and Replicability

### 📌 01_data_preprocessing.ipynb

The key file for loading new data is **`01_data_preprocessing.ipynb`**.
To run the pipeline with a different PPI network, follow these steps:

#### A. Modify File Paths (Cell 2)

The **only place** where file paths need to be changed is **Cell 2**:

```python
BASE_INPUT_DIR = './input'   # <-- Change if your data is not in ./input
EDGE_FILENAME = "Edge.csv"
GO_FILENAME = "GO.csv"
# ...
```

#### B. Adjust File Separators (`def load_files`)

| File | Separator (`sep`) | Value |
|------|-------------------|:-----:|
| `Edge.csv` | Tab | `'\t'` |
| `GO.csv` | Tab | `'\t'` |
| `metadata_proteins.csv` | Comma | `','` |
| `metadata_GO.csv` | Comma | `','` |

If your files use a different separator, modify the corresponding `pd.read_csv` call in the `load_files` function (Cell 3).

#### C. Adjust Feature Encoding (`def create_node_features`)

The function uses two encoding strategies:

**1. Label Encoding** — for ordinal/binary columns (`Target_type`, `DEG`):
```python
le = LabelEncoder()
protein_features['Target_type_encoded'] = le.fit_transform(
    protein_features['Target_type'].fillna('Unknown')
)
```

**2. Multi-Hot Encoding** — for columns with multiple simultaneous values (`Target_group`, GO terms):
```python
mlb = MultiLabelBinarizer()
encoded = mlb.fit_transform(
    protein_features['Target_group'].apply(
        lambda x: [v.strip() for v in str(x).split(',') if v.strip()]
    )
)
```

> **Adapting `Target_group` to your study:**
>
> | Use case | `Target_group` values |
> |----------|-----------------------|
> | Caligus (this example) | `spring`, `autumn` |
> | Disease stages | `T1`, `T2`, `T3`, `T4` |
> | Disease vs. control | `disease`, `control` |

---

### 📌 02_tuning.ipynb

Hyperparameter optimisation using **Optuna** (TPE sampler + MedianPruner).

> :warning: **Note on device selection (CPU/GPU):**
> The notebook auto-detects GPU availability. On systems with limited GPU memory, force CPU:
> ```python
> device = torch.device('cpu')
> ```

#### A. Link Splitting

`RandomLinkSplit` divides graph edges into:
- **80% Training** (`train_data`)
- **10% Validation** (`val_data`) — used to guide Optuna pruning
- **10% Test** (`test_data`) — kept isolated until final evaluation

#### B. Hyperparameter Search

The `objective` function is called repeatedly by Optuna with different combinations of:

| Hyperparameter | Description |
|----------------|-------------|
| `hidden_channels` | Embedding dimensions in GATv2 layers |
| `out_channels` | Output embedding dimension |
| `num_heads` | Attention heads |
| `learning_rate` | Adam optimiser learning rate |
| `dropout_rate` | Regularisation dropout |
| `epochs` | Training epochs per trial |

Results are saved to `output/optuna_study_results.csv`.

> :warning: **Computation time:**
>
> | Factor | Note |
> |--------|------|
> | Trials | Default: `20`. Increase for larger networks. |
> | Epochs | Range: `50–200`. Adjust to available compute. |
> | Hardware | On small graphs (~183 nodes), 20 trials complete in < 1 min on CPU. |

```python
# To reduce computation time:
n_trials = 20  # <-- Adjust as needed
```

---

### 📌 03_model_training.ipynb

Final training using the best hyperparameters found by Optuna.

#### A. Purpose

1. Loads optimal HPs from `output/optuna_study_results.csv`
2. Trains the GATv2 model, saving the best checkpoint based on validation AUC
3. Evaluates **once** on the isolated test set

#### B. Architecture

- **GNNEncoder:** two stacked GATv2Conv layers that produce 32-dimensional node embeddings **Z** ∈ ℝ^(N×32). Each layer applies multi-head attention with edge attributes (`interaction_score`).
- **LinkPredictor:** two-layer MLP that takes concatenated node embeddings and outputs interaction probability.

#### C. Outputs (in `output/`)

| File | Content |
|------|---------|
| `embeddings.csv` | 32-dim node embeddings (one row per protein) |
| `normalized_embeddings.csv` | L2-normalised embeddings |
| `training_metrics_results.csv` | Loss, AUC, F1 per epoch (train/val/test) |

---

### 📌 04_clustering_search.ipynb

Hyperparameter search for **three clustering algorithms** applied to the L2-normalised embeddings.

#### A. Workflow

1. Load and L2-normalise embeddings from `output/normalized_embeddings.csv`
2. Apply UMAP for 2D visualisation (cosine metric)
3. Exhaustive grid search over algorithm hyperparameters
4. Select the best configuration based on Silhouette score

#### B. Algorithms

**K-Means**
- Searches K from 2 to `min(50, N-1)`
- Output: `kmeans_k_evaluation_metrics.png`

**DBSCAN**
- Grid search over `eps` (cosine distance) and `min_samples`
- Outputs: `dbscan_silhouette_heatmap.png`, `dbscan_noise_percentage_heatmap.png`

**HDBSCAN** ← recommended
- Grid search over `min_cluster_size`, `min_samples`, `cluster_selection_epsilon`, `alpha`
- Outputs: `hdbscan_silhouette_best_heatmap.png`, `hdbscan_noise_best_heatmap.png`

> HDBSCAN is preferred because it does not require specifying the number of clusters and handles variable-density distributions naturally.

#### C. Manual configuration for `05_module_analysis.ipynb`

After reviewing the heatmaps, set the optimal HDBSCAN parameters:

| Variable | Description | Example (Caligus) |
|----------|-------------|:-----------------:|
| `OPTIMAL_MIN_CLUSTER_SIZE` | Min cluster size | `10` |
| `OPTIMAL_MIN_SAMPLES` | Min samples for density | `9` |
| `OPTIMAL_CLUSTER_SELECTION_EPSILON` | Merge threshold | `0.0` |
| `OPTIMAL_ALPHA` | Smoothing factor | `0.5` |

---

### 📌 05_module_analysis.ipynb

Functional characterisation of protein modules via GO enrichment analysis.

> :warning: **Critical configuration:** adjust the parameter suffix to match the cluster file generated in step 4:
> ```python
> HDBSCAN_PARAMS_SUFFIX = "mcs10_ms9_cse0.00_alpha0.5"  # <<< ADJUST THIS >>>
> ```

#### A. GO Enrichment Method

1. **Hypergeometric test:** overrepresentation of GO terms within each cluster vs. the full network
2. **FDR (Benjamini–Hochberg):** multiple testing correction (α = 0.05)
3. **Combined Score:** −log₁₀(p_adj) × Z-score — used to rank and select the representative GO term per module

#### B. Outputs (in `output/final_hdbscan_clusters/final_clusters_analysis/`)

| File | Content |
|------|---------|
| `hdbscan_module_analysis_summary.csv` | One row per module: size, representative GO term, p-value, Combined Score, DEG/Target_group percentages |
| `hdbscan_proteins_with_representative_go.csv` | Each protein mapped to its module and representative GO term |

---

### 📌 06_visualizations.ipynb

Generates all publication-quality figures from the pipeline outputs.

| Cell | Figure | Description |
|------|--------|-------------|
| `cell-deg-overview` | A1, A2 | Volcano plot and top DEGs lollipop (log₂FC by season) |
| `cell-network-plot` | B1 | PPI network coloured by HDBSCAN module and by season |
| `cell-training-curves` | C1 | AUC-ROC and BCE loss curves over training epochs |
| `cell-umap-plots` | D1, D1b | Full UMAP and clean UMAP (annotated DEGs only, with protein labels) |
| `cell-module-composition` | E1 | Pie charts: season and regulation composition per module |
| `cell-go-enrichment` | E2 | GO enrichment bar plot (Combined Score per module) |
| `cell-module-proteins` | E3 | log₂FC lollipop per protein per module |
| `cell-pipeline-summary` | E4 | Summary panel (module sizes, GO scores, model metrics) |

All figures are saved to `output/figures/`.

---

## 5. Visualisation in Cytoscape

The generated cluster files can be imported into Cytoscape for interactive PPI network visualisation.

1. **Open Cytoscape** → https://cytoscape.org/
2. `File → Import → Network → File` → select `Edge.csv`
3. `File → Import → Table → File` → select `hdbscan_proteins_with_representative_go.csv`
4. `Layout → Group Attributes Layout` → select column `Term_Name_Clean` to group nodes by functional module

---

## Citation

If you use this pipeline, please cite:

```
Madrid M., Vidal M. (2026). GNN-Based Identification of Therapeutic Target Modules
in the Atlantic Salmon Transcriptome during Caligus rogercresseyi Infestation.
Jornadas Chilenas de Computación (JCC 2026). Universidad de Talca.
```

Example dataset source:

> Cerda-Celis A., Vidal M., et al. (2025). Seasonal Temperature Differentially Modulates
> the Immunotranscriptomic Performance in Atlantic Salmon Skin in Response to Natural
> *Caligus rogercresseyi* Infestation in Open-Ocean Cages.
> *Animals*, 15(16), 2369. https://doi.org/10.3390/ani15162369

---

## License

This project is distributed under the MIT License.
