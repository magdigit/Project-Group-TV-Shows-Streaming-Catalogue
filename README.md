# Project: Group the TV Shows for a Streaming Catalogue

This repository contains a Google Colab/Jupyter notebook for the Masai/E&ICT course assignment on clustering a streaming catalogue using K-Means and Ward hierarchical clustering.

## Files

- `Project_Group_TV_Shows_Streaming_Catalogue.ipynb` — completed notebook with code, charts, printed RESULTS dictionaries, and written-answer drafts.
- `requirements.txt` — Python dependencies.

## Dataset

The notebook requires `netflix_titles.csv`. The institute supplied this dataset for practice, but it is intentionally **not included** in this public repository because the assignment brief does not explicitly grant permission to redistribute it.

To run the notebook:
1. Obtain `netflix_titles.csv` through the institute/course's authorized source.
2. Open the notebook in Google Colab.
3. Run the first data-loading cell and upload `netflix_titles.csv` when prompted.
4. Run all cells from top to bottom.

For local Jupyter, place the CSV beside the notebook before running it.

## Reproducibility

The notebook follows the supplied brief:
- Five features: `seasons`, `release_year`, `maturity`, `n_genres`, `n_countries`
- `random_state=42`
- `n_init=10`
- Ward linkage for hierarchical clustering
- `K=4` consistently across Tasks 2–4
- A 40-show sample for the dendrogram

The notebook prints `results_1`, `results_2`, `results_3`, and `results_4`.

## Important academic note

The assignment brief says that the code, numbers, and written answers must be the student's own work. Review the notebook, verify the outputs, and rewrite the answer drafts in your own words before submitting. The formal assignment deliverable specified in the brief is one fully executed `.ipynb` notebook with all outputs visible.

## Dataset redistribution

Do not upload or redistribute the CSV publicly unless the institute confirms that its licence/terms permit this. A statement that a dataset is a public catalogue snapshot is not, by itself, explicit permission to republish the file.
