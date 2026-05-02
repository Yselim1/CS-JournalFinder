# CS-JournalFinder

Recommends the top 5 most relevant Computer Science journals for a given article abstract, using TF-IDF cosine similarity and K-Means topic clustering.

## Requirements

- Python 3.8+
- Jupyter Notebook (`pip install notebook`)

All other dependencies (scikit-learn, pandas, numpy, matplotlib, nltk) are installed automatically when you run the first cell.

## Required Files

The following file must be present in the **same folder** as the notebook:

| File | Description |
|---|---|
| `CompSciencePub.sqlite` | WoS CS publication database (52 MB) |

## How to Run

```bash
jupyter notebook journal_finder.ipynb
```

Then in the browser: **Kernel → Restart & Run All** and wait for all cells to finish. The full run takes 3–5 minutes (the t-SNE cell is the slowest).

## Getting a Journal Recommendation

Scroll to **Section 8 – Demo** and find the cell with `USER_ABSTRACT`. Replace the placeholder text with your article abstract and press `Shift+Enter`:

```python
USER_ABSTRACT = """Paste your abstract here."""
results = recommend_journals(USER_ABSTRACT)
print(results.to_string(index=False))
```

Use a full abstract (2–5 sentences) for best results. Single keywords produce low similarity scores.

## Output Files

The notebook saves the following figures to the same folder:

| File | Content |
|---|---|
| `eda_overview.png` | Article counts per journal and subject area |
| `abstract_lengths.png` | Abstract length distribution |
| `cluster_selection.png` | Elbow and silhouette plots for K selection |
| `tsne_clusters.png` | t-SNE 2D cluster visualization |
| `evaluation_metrics.png` | Hit Rate and MRR bar chart |