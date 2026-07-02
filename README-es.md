[English](README.md)

# gnn-go-target-prediction

# GNN-GO — Pipeline Replicable para Descubrimiento de Targets Moleculares en Redes PPI — ES

Este repositorio contiene el código, datos y resultados asociados al trabajo de **Macarena Madrid** y **Mabel Vidal Miranda** (Ingeniería Civil Informática, Universidad de Concepción).
Específicamente, el **código desarrollado para replicación** se encuentra en el directorio `notebooks/`.

El pipeline es completamente general: se ejecuta sobre **cualquier red PPI** derivada de datos transcriptómicos. La carpeta `example_data/` contiene un dataset listo para ejecutar de *Caligus rogercresseyi* / *Salmo salar* (infestación por piojo de mar en salmón del Atlántico).

## Objetivo

Esta plantilla permite ejecutar el pipeline completo sobre cualquier red PPI, desde los datos crudos hasta la caracterización de módulos funcionales:

1. Preparación de datos y features
2. Búsqueda de hiperparámetros para la GNN
3. Entrenamiento y evaluación de la GNN
4. Optimización de clustering sobre embeddings de nodos
5. Análisis y caracterización de módulos funcionales
6. Visualizaciones (UMAP, lollipop, enriquecimiento GO, composición de módulos)

---

## 1. Estructura

```
gnn-go-target-prediction/
├── notebooks/
│   ├── 01_data_preprocessing.ipynb
│   ├── 02_tuning.ipynb
│   ├── 03_model_training.ipynb
│   ├── 04_clustering_search.ipynb
│   ├── 05_module_analysis.ipynb
│   └── 06_visualizations.ipynb
├── example_data/          ← Ejemplo Caligus rogercresseyi (listo para ejecutar)
│   ├── Edge.csv
│   ├── GO.csv
│   ├── metadata_GO.csv
│   ├── metadata_proteins.csv
│   └── README.md
├── input/                 ← Coloca TUS archivos aquí
├── output/                ← Generado automáticamente
├── requirements.txt
└── README-es.md
```

---

## 2. Requisitos e Instalación

El proyecto fue desarrollado con **Python 3.10 o 3.11** y requiere la instalación de varias librerías adicionales para el procesamiento de datos y el entrenamiento del modelo GNN.

Instala todas las librerías requeridas con:

```bash
pip install -r requirements.txt
```

> :bulb: **Nota:** Si tienes una GPU, puedes acelerar el entrenamiento instalando la versión de PyTorch compatible con CUDA.
> Sigue la guía oficial: https://pytorch.org/get-started/locally

### Inicio rápido con el dataset de ejemplo

```bash
cp example_data/Edge.csv example_data/GO.csv \
   example_data/metadata_proteins.csv example_data/metadata_GO.csv \
   input/
```

Luego ejecuta los notebooks en orden: `01 → 02 → 03 → 04 → 05 → 06`.

---

## 3. Archivos de Entrada (carpeta `input/`)

> :warning: **¡Asegúrate de colocar tus archivos en esta carpeta antes de ejecutar el pipeline!**

### 1. `Edge.csv` (separador: tab `\t`, con encabezado)

| Columna | Descripción |
|---------|-------------|
| `proteina1` | Primera proteína de la interacción |
| `proteina2` | Segunda proteína de la interacción |
| `interaction_score` | Score combinado de StringDB (0–1) |

Ejemplo:
```
proteina1	proteina2	interaction_score
STAT1	IRF8	0.712
CEBPB	NFKB2	0.831
```

### 2. `GO.csv` (separador: tab `\t`, con encabezado)

| Columna | Descripción |
|---------|-------------|
| `proteina` | Identificador de la proteína |
| `GO_term` | Identificador del término GO (ej. GO:0006518) |

### 3. `metadata_proteins.csv` (separador: coma `,`, con encabezado)

| Columna | Descripción |
|---------|-------------|
| `proteina` | Identificador de la proteína |
| `Target_type` | `Single protein`, `Complex`, `Unknown` |
| `Target_group` | Etiqueta de condición (ej. `spring`, `autumn`) |
| `Target_group_score_normalized` | Score en [0, 1] |
| `DEG` | `up`, `down` o `none` |

### 4. `metadata_GO.csv` (separador: coma `,`, con encabezado)

| Columna | Descripción |
|---------|-------------|
| `GO_term` | Identificador del término GO |
| `Term_Name_Clean` | Nombre legible del término GO |
| `Ontology` | `Biological process`, `Molecular Function` o `Cellular Component` |

---

## 4. Modificación y Replicabilidad

### 📌 01_data_preprocessing.ipynb

El archivo clave para cargar nuevos datos es **`01_data_preprocessing.ipynb`**.
Para ejecutar el pipeline con una red PPI diferente, sigue estos pasos:

#### A. Modificar las rutas de archivos (Celda 2)

El **único lugar** donde se deben cambiar las rutas es la **Celda 2**:

```python
BASE_INPUT_DIR = './input'   # <-- Cambia si tus datos no están en ./input
EDGE_FILENAME = "Edge.csv"
GO_FILENAME = "GO.csv"
# ...
```

#### B. Ajustar los separadores de archivos (`def load_files`)

| Archivo | Separador (`sep`) | Valor |
|---------|-------------------|:-----:|
| `Edge.csv` | Tab | `'\t'` |
| `GO.csv` | Tab | `'\t'` |
| `metadata_proteins.csv` | Coma | `','` |
| `metadata_GO.csv` | Coma | `','` |

Si tus archivos usan un separador diferente, modifica el parámetro `sep` correspondiente en la función `load_files` (Celda 3).

#### C. Ajustar la codificación de features (`def create_node_features`)

La función utiliza dos estrategias de codificación:

**1. Label Encoding** — para columnas ordinales/binarias (`Target_type`, `DEG`):
```python
le = LabelEncoder()
protein_features['Target_type_encoded'] = le.fit_transform(
    protein_features['Target_type'].fillna('Unknown')
)
```

**2. Multi-Hot Encoding** — para columnas con múltiples valores simultáneos (`Target_group`, términos GO):
```python
mlb = MultiLabelBinarizer()
encoded = mlb.fit_transform(
    protein_features['Target_group'].apply(
        lambda x: [v.strip() for v in str(x).split(',') if v.strip()]
    )
)
```

> **Adaptar `Target_group` a tu estudio:**
>
> | Caso de uso | Valores de `Target_group` |
> |-------------|--------------------------|
> | Caligus (este ejemplo) | `spring`, `autumn` |
> | Estadios de enfermedad | `T1`, `T2`, `T3`, `T4` |
> | Enfermedad vs. control | `disease`, `control` |

---

### 📌 02_tuning.ipynb

Optimización de hiperparámetros usando **Optuna** (muestreador TPE + MedianPruner).

> :warning: **Nota sobre CPU/GPU:**
> El notebook detecta automáticamente si hay GPU disponible. En sistemas con memoria GPU limitada, fuerza CPU:
> ```python
> device = torch.device('cpu')
> ```

#### A. División de enlaces

`RandomLinkSplit` divide las aristas del grafo en:
- **80% Entrenamiento** (`train_data`)
- **10% Validación** (`val_data`) — guía el pruning de Optuna
- **10% Prueba** (`test_data`) — aislado hasta la evaluación final

#### B. Búsqueda de hiperparámetros

La función `objective` es llamada repetidamente por Optuna con combinaciones de:

| Hiperparámetro | Descripción |
|----------------|-------------|
| `hidden_channels` | Dimensiones de embedding en capas GATv2 |
| `out_channels` | Dimensión del embedding de salida |
| `num_heads` | Cabezas de atención |
| `learning_rate` | Tasa de aprendizaje del optimizador Adam |
| `dropout_rate` | Dropout de regularización |
| `epochs` | Épocas de entrenamiento por trial |

Los resultados se guardan en `output/optuna_study_results.csv`.

> :warning: **Tiempo de cómputo:**
>
> | Factor | Nota |
> |--------|------|
> | Trials | Por defecto: `20`. Aumentar para redes más grandes. |
> | Épocas | Rango: `50–200`. Ajustar según recursos disponibles. |
> | Hardware | En grafos pequeños (~183 nodos), 20 trials completan en < 1 min en CPU. |

```python
# Para reducir el tiempo de cómputo:
n_trials = 20  # <-- Ajustar según necesidad
```

---

### 📌 03_model_training.ipynb

Entrenamiento final usando los mejores hiperparámetros encontrados por Optuna.

#### A. Propósito

1. Carga los HPs óptimos desde `output/optuna_study_results.csv`
2. Entrena el modelo GATv2, guardando el mejor checkpoint según AUC de validación
3. Evalúa **una sola vez** sobre el conjunto de prueba aislado

#### B. Arquitectura

- **GNNEncoder:** dos capas GATv2Conv apiladas que producen embeddings de nodo de 32 dimensiones **Z** ∈ ℝ^(N×32). Cada capa aplica atención multi-cabeza con atributos de arista (`interaction_score`).
- **LinkPredictor:** MLP de dos capas que toma embeddings concatenados de dos nodos y predice la probabilidad de interacción.

#### C. Salidas (en `output/`)

| Archivo | Contenido |
|---------|-----------|
| `embeddings.csv` | Embeddings de 32 dimensiones (una fila por proteína) |
| `normalized_embeddings.csv` | Embeddings L2-normalizados |
| `training_metrics_results.csv` | Pérdida, AUC, F1 por época (train/val/test) |

---

### 📌 04_clustering_search.ipynb

Búsqueda de hiperparámetros para **tres algoritmos de clustering** aplicados a los embeddings L2-normalizados.

#### A. Flujo de trabajo

1. Cargar y L2-normalizar embeddings desde `output/normalized_embeddings.csv`
2. Aplicar UMAP para visualización 2D (métrica coseno)
3. Búsqueda exhaustiva en grilla sobre hiperparámetros de cada algoritmo
4. Seleccionar la mejor configuración basada en Silhouette score

#### B. Algoritmos

**K-Means**
- Búsqueda de K desde 2 hasta `min(50, N-1)`
- Salida: `kmeans_k_evaluation_metrics.png`

**DBSCAN**
- Grilla sobre `eps` (distancia coseno) y `min_samples`
- Salidas: `dbscan_silhouette_heatmap.png`, `dbscan_noise_percentage_heatmap.png`

**HDBSCAN** ← recomendado
- Grilla sobre `min_cluster_size`, `min_samples`, `cluster_selection_epsilon`, `alpha`
- Salidas: `hdbscan_silhouette_best_heatmap.png`, `hdbscan_noise_best_heatmap.png`

> HDBSCAN es preferido porque no requiere especificar el número de clusters y maneja distribuciones de densidad variable de forma natural.

#### C. Configuración manual para `05_module_analysis.ipynb`

Tras revisar los heatmaps, define los parámetros HDBSCAN óptimos:

| Variable | Descripción | Ejemplo (Caligus) |
|----------|-------------|:-----------------:|
| `OPTIMAL_MIN_CLUSTER_SIZE` | Tamaño mínimo de cluster | `10` |
| `OPTIMAL_MIN_SAMPLES` | Muestras mínimas para definir densidad | `9` |
| `OPTIMAL_CLUSTER_SELECTION_EPSILON` | Umbral de fusión | `0.0` |
| `OPTIMAL_ALPHA` | Factor de suavizado | `0.5` |

---

### 📌 05_module_analysis.ipynb

Caracterización funcional de módulos proteicos mediante análisis de enriquecimiento GO.

> :warning: **Configuración crítica:** ajusta el sufijo de parámetros para que coincida con el archivo de clusters generado en el paso 4:
> ```python
> HDBSCAN_PARAMS_SUFFIX = "mcs10_ms9_cse0.00_alpha0.5"  # <<< AJUSTAR >>>
> ```

#### A. Método de Enriquecimiento GO

1. **Test hipergeométrico:** sobrerepresentación de términos GO dentro de cada cluster vs. la red completa
2. **FDR (Benjamini–Hochberg):** corrección por comparaciones múltiples (α = 0.05)
3. **Combined Score:** −log₁₀(p_adj) × Z-score — utilizado para rankear y seleccionar el término GO representativo por módulo

#### B. Salidas (en `output/final_hdbscan_clusters/final_clusters_analysis/`)

| Archivo | Contenido |
|---------|-----------|
| `hdbscan_module_analysis_summary.csv` | Una fila por módulo: tamaño, término GO representativo, p-valor, Combined Score, distribución DEG/Target_group |
| `hdbscan_proteins_with_representative_go.csv` | Cada proteína mapeada a su módulo y término GO representativo |

---

### 📌 06_visualizations.ipynb

Genera todas las figuras de calidad para publicación a partir de las salidas del pipeline.

| Celda | Figura | Descripción |
|-------|--------|-------------|
| `cell-deg-overview` | A1, A2 | Volcano plot y lollipop de top DEGs (log₂FC por estación) |
| `cell-network-plot` | B1 | Red PPI coloreada por módulo HDBSCAN y por estación |
| `cell-training-curves` | C1 | Curvas AUC-ROC y pérdida BCE durante el entrenamiento |
| `cell-umap-plots` | D1, D1b | UMAP completo y UMAP limpio (solo DEGs anotados, con etiquetas de proteínas) |
| `cell-module-composition` | E1 | Gráficos de torta: composición estacional y de regulación por módulo |
| `cell-go-enrichment` | E2 | Gráfico de barras de enriquecimiento GO (Combined Score por módulo) |
| `cell-module-proteins` | E3 | Lollipop de log₂FC por proteína por módulo |
| `cell-pipeline-summary` | E4 | Panel resumen (tamaños de módulos, scores GO, métricas del modelo) |

Todas las figuras se guardan en `output/figures/`.

---

## 5. Visualización en Cytoscape

Los archivos de clusters generados pueden importarse en Cytoscape para visualización interactiva de la red PPI.

1. **Abrir Cytoscape** → https://cytoscape.org/
2. `File → Import → Network → File` → seleccionar `Edge.csv`
3. `File → Import → Table → File` → seleccionar `hdbscan_proteins_with_representative_go.csv`
4. `Layout → Group Attributes Layout` → seleccionar columna `Term_Name_Clean` para agrupar nodos por módulo funcional

---

## Citación

Si utilizas este pipeline, por favor cita:

```
Madrid M., Vidal M. (2026). GNN-Based Identification of Therapeutic Target Modules
in the Atlantic Salmon Transcriptome during Caligus rogercresseyi Infestation.
Jornadas Chilenas de Computación (JCC 2026). Universidad de Talca.
```

Fuente del dataset de ejemplo:

> Cerda-Celis A., Vidal M., et al. (2025). Seasonal Temperature Differentially Modulates
> the Immunotranscriptomic Performance in Atlantic Salmon Skin in Response to Natural
> *Caligus rogercresseyi* Infestation in Open-Ocean Cages.
> *Animals*, 15(16), 2369. https://doi.org/10.3390/ani15162369

---

## Licencia

Este proyecto se distribuye bajo la Licencia MIT.
