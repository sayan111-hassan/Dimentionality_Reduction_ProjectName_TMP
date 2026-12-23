# Dimensionality Reduction Project — Academic Profiles

## Problem statement
Explore student academic profiles by reducing eight subject-grade features using PCA and t-SNE.

## Project files
- `01_PCA_Academic_Profiles.ipynb`: EDA, preprocessing, PCA variance, loadings, 2D/3D maps.
- `02_TSNE_Academic_Profiles.ipynb`: t-SNE perplexity benchmark, trustworthiness, comparison with PCA.
- `Presentation_Template_Academic_Profiles.pptx`: final-pitch slide template with placeholders.
- `data/`: place the original CSV here.

## Dataset format
Required columns: `student_id, math, science, cs, band, english, history, spanish, physed`

Save the file as `data/student_performance.csv`. The notebooks exclude `student_id` from model features, coerce grade fields to numeric, median-impute missing values, and standardize features.

## Setup
```bash
python -m venv .venv
# Windows: .venv\\Scripts\\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
jupyter lab
```
Run both notebooks from top to bottom.

## Summary of findings
Complete this section after running the notebooks on the real dataset. Do not invent variance percentages, clusters, or student archetypes.

## Responsible use
PCA/t-SNE maps are exploratory, not ground-truth labels or diagnoses. Never assign an at-risk label from an embedding alone. Protect student privacy and pseudonymize identifiers before sharing.
