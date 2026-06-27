# Task 1: Exploring and Visualizing the Iris Dataset

## Objective
Load, inspect, and visualize the Iris dataset to understand feature distributions and relationships between species.

## Dataset
Iris dataset, loaded via `seaborn.load_dataset('iris')` — 150 samples, 4 numeric features (sepal/petal length & width), 3 species classes.

## Approach
- Inspected shape, dtypes, duplicates (`.info()`, `.describe()`, duplicate check + removal)
- Grouped statistics by species (`.groupby('species').mean()`)
- Visualizations:
  - Pairplot of all features colored by species
  - Boxplots per feature, split by species (outlier detection)
  - Correlation heatmap across numeric features

## Key Findings
- Petal length and petal width are the most strongly correlated features and the clearest separators between species.
- *Setosa* is linearly separable from *versicolor*/*virginica* on petal measurements alone; the latter two overlap more.
- No missing values; a small number of duplicate rows were identified and removed during cleaning.

## Tools
`pandas`, `seaborn`, `matplotlib`
