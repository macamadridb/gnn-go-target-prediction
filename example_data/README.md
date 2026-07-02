# Example dataset: Caligus rogercresseyi / Salmo salar

This folder contains the ready-to-run input files for the GNN-GO pipeline,
built from the DEG dataset of Cerda-Celis et al. (2025).

## Files

| File | Rows | Description |
|------|------|-------------|
| `Edge.csv` | 322 | PPI edges from StringDB (taxon 8030, *S. salar*), score threshold 0.4 |
| `GO.csv` | ~2,558 term-protein pairs | GO annotations from StringDB for the 183 network proteins |
| `metadata_proteins.csv` | 183 | One row per protein: type, seasonal condition, regulation direction |
| `metadata_GO.csv` | ~2,558 | GO term descriptions and ontology category |

## Source

> Cerda-Celis A., Vidal M., Goldstein M., et al. (2025).
> Seasonal Temperature Differentially Modulates the Immunotranscriptomic Performance
> in Atlantic Salmon Skin in Response to Natural *Caligus rogercresseyi* Infestation
> in Open-Ocean Cages. *Animals*, 15(16), 2369.
> https://doi.org/10.3390/ani15162369

Starting from 355 DEG entries (306 unique gene symbols) from Supplementary Table 1,
proteins were queried in StringDB (string-db.org, organism: *Salmo salar*, taxon 8030)
to obtain the PPI network and GO annotations.

## Target_group values

`spring` — DEGs identified in spring infestation condition
`autumn` — DEGs identified in autumn infestation condition
`both`   — DEGs present in both conditions

Adapt these labels in `01_data_preprocessing.ipynb` Cell 2 for your own dataset.
