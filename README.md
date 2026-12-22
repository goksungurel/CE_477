# Analyzing Fire Incidents in Izmir

CE 477 course project, Izmir University of Economics

This project analyzes 31,861 fire intervention records of the Izmir Fire Department for 2024 and 2025. It covers exploratory analysis, preprocessing, classification, regression, association mining, clustering and ensemble learning.

**Authors:** Çiçek Karakaş, Göksun Gürel, Sezen Çetinkaya

## Data

The raw data come from the [Izmir Metropolitan Municipality Open Data Portal](https://acikveri.bizizmir.com). They are not stored in this repository: `preprocessing.ipynb` and `section2_eda.ipynb` download them directly from the portal.

| File | Rows | Columns | Created by | Description |
|---|---|---|---|---|
| `preprocessed_data.csv` | 31,845 | 18 | `preprocessing.ipynb` | Duplicates removed, missing values filled, casualty attributes aggregated, `fire_severity` and `arrival_cat` added |
| `standardized_data.csv` | 31,845 | 18 | `preprocessing.ipynb` | Same data with the seven quantity attributes z-score standardized (before the outlier correction) |
| `outlier_checked_data.csv` | 31,845 | 19 | `outliers_pca.ipynb` | Five implausible water values corrected and the `iso_outlier` flag added. **Input of all modeling notebooks** |

Train/validation/test splits, one-hot encoded inputs and SMOTENC samples are created inside the notebooks, with a fixed random seed (42) for the splits and SMOTENC.

<details>
<summary>Columns of <code>outlier_checked_data.csv</code></summary>

| Column | Description |
|---|---|
| `fire_type`, `fire_cause` | Type and cause of the fire |
| `fire_result` | Outcome: extinguished early, partially burned or completely burned |
| `building_type` | Structure type (`Not applicable` for non-structure fires) |
| `foam_kg`, `water_m3`, `dry_powder_kg` | Resources used |
| `district`, `region` | Location (region: urban, rural or outside province) |
| `year`, `month`, `dispatch_hour` | Time of the incident |
| `arrival_min` | Arrival time in minutes |
| `human_deaths`, `human_injured`, `animal_deaths` | Casualties |
| `fire_severity` | Numeric outcome (0 = early, 1 = partial, 2 = complete) |
| `arrival_cat` | Short (≤ 4 min), Medium (5-6 min), Long (> 6 min) |
| `iso_outlier` | Flagged by Isolation Forest |

</details>

## Notebooks

Run the first two in this order. The others only need `outlier_checked_data.csv` and can be run in any order.

| Step | Notebook | Content |
|---|---|---|
| 1 | `preprocessing.ipynb` | Exploratory analysis, cleaning, correlation, discretization, scaling, one-hot encoding |
| 2 | `outliers_pca.ipynb` | Outlier detection, PCA, SMOTENC |
| 3 | `classification02.ipynb` | Decision tree, random forest and SVM |
| 4 | `regression.ipynb` | Linear regression and decision tree for arrival time and water use |
| 5 | `association_mining.ipynb` | Apriori and association rules |
| 6 | `clustering.ipynb` | k-Means, hierarchical clustering and DBSCAN on 30 districts |
| 7 | `ensemble.ipynb` | AdaBoost vs. random forest, feature importance, partial dependence |

`section2_eda.ipynb` contains the exploratory analysis on its own. `classification.ipynb` is an earlier version of the classification step, without the SVM.

## How to Run

The notebooks were written for Google Colab.

1. Open a notebook in Colab and upload the CSV file it reads to the working directory.
2. Run all cells. Plots are saved to `figures/`, and association rule tables to `tables/`.

To run locally:

```bash
git clone https://github.com/goksungurel/CE_477.git
cd CE_477
pip install jupyter numpy pandas scipy scikit-learn imbalanced-learn "mlxtend>=0.23.4" matplotlib seaborn openpyxl
jupyter notebook
```

Outside Colab, skip the `apt-get` and `google.colab` cells. Some plots use LaTeX text, so either install a LaTeX distribution or set `plt.rcParams["text.usetex"] = False`.

## Main Results

Classification of the fire outcome on the test set (6,369 records):

| Model | Accuracy | Macro F1 |
|---|---|---|
| Decision tree | 0.844 | 0.544 |
| AdaBoost | 0.862 | 0.575 |
| SVM | 0.909 | 0.595 |
| **Random forest** | **0.918** | **0.620** |

Always predicting "extinguished early" already gives an accuracy of 0.922, so macro F1 is the main metric.

- Fires peak in June and in the afternoon in both years.
- Fire type has the strongest association with the outcome (Cramér's V = 0.42).
- Districts with a longer median arrival time have a higher damage rate (r = 0.71).
- Arrival time can be modeled moderately well (r = 0.58), water use less well (r = 0.50).
- k-Means groups the districts into central urban, rural and intermediate clusters.

These are associations, not causal effects. Water use is known only after the intervention, so the models describe the outcome rather than predict it at the time of the call.
