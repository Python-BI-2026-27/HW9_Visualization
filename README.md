# Data Visualization in Python

This repository contains solutions for **Homework 9: Data Visualization in Python**, implemented in `HW9_Visualization.ipynb` using `matplotlib`, `seaborn`, `pandas`, and `numpy`. The project covers reproducing bioinformatics plots, building custom multi-panel and zoomed visualizations on electoral data, and creating vector graphics from scratch.

Author: Angelina Popova

---

## Project Structure

```text
├── HW9_Visualization.ipynb      # Main Jupyter Notebook with code and analysis
├── data/
│   ├── DE_data_1.tsv            # Normalized gene expression counts
│   ├── DE_data_2.gz             # Differential expression statistical results
│   └── russian_elections_2018.csv # 2018 Russian presidential election precinct data
├── heatmap.png                  # Task 1.1 output: Clustered heatmap of top 100 genes
├── volcano_plot.png             # Task 1.2 output: Differential expression volcano plot
├── elections_1.png              # Task 2.1 output: Heatmap with custom zoom inset
├── elections_2.png              # Task 2.2 output: Multi-panel dashboard with shared axes
├── meme.png                     # Task 3 output: Vector meme drawn purely with Matplotlib
└── README.md                    # Project documentation
```
---

## Implemented Visualizations

### 1. Reproducing Reference Bioinformatics Plots
* **1.1 Clustered Heatmap (`heatmap.png`):**
  * Uses `DE_data_1.tsv` filtered to the **top 100 most highly expressed genes** (ranked by total expression across all samples).

* **1.2 Volcano Plot (`volcano_plot.png`):**
  * Uses `DE_data_2.gz` to visualize statistical significance ($-\log_{10}(\text{adjusted } p\text{-value})$) versus magnitude of change ($\log_2(\text{Fold Change})$).

### 2. Custom Visualizations (`russian_elections_2018.csv`)
* **2.1 Heatmap with Zoom Inset (`elections_1.png`):**
  * Aggregates precinct-level voting data by federal subject (`region_name`) and ranks regions and candidates by total votes.
  * Uses `ax.inset_axes()` and custom `ConnectionPatch` pointers to magnify the top 5 regions and top 4 candidates, displaying exact vote counts inside the zoomed cells.

* **2.2 Multi-Panel Dashboard with Shared Axes (`elections_2.png`):**
  * Arranged via `GridSpec` and `subgridspec` into three coordinated subplots:
    1. **Regional Scatter Plot:** Compares total regional votes against the winner's vote share, encoded with a continuous `colorbar` representing the 2nd place's share.
    2. **Top-3 Candidates Share (`sharex`):** Line plot comparing percentage shares of the top three candidates across the 10 largest regions, complete with a legend.
    3. **Total Regional Turnout (`sharex`):** Bar chart aligned directly beneath the line plot along a shared regional axis  with exact vote totals annotated above each bar.

### 3. Vector Meme (`meme.png`)
* Drawn **exclusively using Matplotlib** (`matplotlib.path.Path`, `matplotlib.patches.PathPatch`) without importing external raster images.

### 4. Publication-Quality Export
* All 5 figures are exported as high-resolution (`300 DPI`) PNG files using `bbox_inches='tight'` and explicit white backgrounds to prevent label clipping or overlapping elements.

---


