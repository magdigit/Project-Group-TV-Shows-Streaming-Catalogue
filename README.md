# Project: Group the TV Shows for a Streaming Catalogue

This project applies K-Means and Ward hierarchical clustering to numerical features derived from a streaming catalogue dataset.

## Project files

- `Project_Group_TV_Shows_Streaming_Catalogue.ipynb` — completed notebook containing data preparation, exploratory analysis, clustering, visualisations, result dictionaries, and written analysis.
- `requirements.txt` — Python dependencies.

## Dataset

The notebook uses `netflix_titles.csv`, which is not included in this repository. The dataset is supplied separately through the course's authorized source.

To run the notebook in Google Colab:
1. Open the notebook in Google Colab.
2. Run the dataset-loading cell.
3. Upload `netflix_titles.csv` when prompted.
4. Run the notebook cells from top to bottom.

For local Jupyter, place `netflix_titles.csv` in the same directory as the notebook.

## Methodology

The five clustering features are:
- `seasons`
- `release_year`
- `maturity`
- `n_genres`
- `n_countries`

The analysis uses StandardScaler, K-Means, the elbow method, Ward hierarchical clustering, a 40-show dendrogram sample, and a comparison of cluster assignments. The selected number of clusters is K=4.

## Reproducibility

The notebook uses `random_state=42`, `n_init=10`, and Ward linkage. It prints four result dictionaries: `results_1`, `results_2`, `results_3`, and `results_4`.
