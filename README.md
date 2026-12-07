# Segmenting Mall Customers by Income and Spending Behaviour

**A K-means clustering approach with visual validation**

Version 1.5 · 7 December 2026

---

## 1. What this project does

A shopping mall wants to know whether its customers form distinct groups, so that marketing is not applied uniformly.
Using 200 customers with four attributes (gender, age, annual income, spending score), this project applies K-means
clustering, validates the result visually and statistically, and answers three research questions:

| RQ | Question | Answer |
|---|---|---|
| RQ1 | How many distinct, well-separated segments do income and spending reveal? | **Five**, supported by the Elbow method and the Silhouette score (0.555), identical in 20/20 random seeds (ARI = 1.000) |
| RQ2 | Do the segments differ in age and gender, which were not used to form them? | **Age differs strongly** (Kruskal–Wallis p < 0.001, ε² = 0.19): both high-spending segments are young. **Gender does not** (χ² p = 0.69) |
| RQ3 | Does adding age as a clustering variable make the segments clearer? | **No.** It splits the average segment into younger and older groups but weakens separation (silhouette 0.428) and stability (5/20 seeds) |

## 2. Folder structure

```
mall_segmentation/
├── analysis.ipynb          # the whole analysis: run top to bottom
├── data/
│   └── Mall_Customers.csv  # raw data (200 rows × 5 columns)
├── figures/                # created by the notebook
│   ├── fig01 … fig14.png   # annotated figures (notebook, slides); figNN = Fig. NN in paper
│   ├── paper/*.pdf         # caption-free vector figures for the paper (regenerated, not tracked)
│   ├── table1_segment_profiles.csv
│   └── table2_two_vs_three_features.csv
├── requirements.txt
└── README.md
```

## 3. How to run

Requires Python 3.10 or newer. Runtime: under one minute on a normal laptop.

**Windows (PowerShell)**
```
python -m venv .venv
Set-ExecutionPolicy -Scope Process -ExecutionPolicy RemoteSigned
.venv\Scripts\activate
pip install -r requirements.txt
```

**macOS / Linux**
```
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Then open `analysis.ipynb` in VS Code (select the `.venv` kernel) or Jupyter, and choose **Run All**.
Every figure and table in `figures/` is regenerated from the raw CSV. To run without an editor:

```
pip install nbconvert
jupyter nbconvert --to notebook --execute --inplace analysis.ipynb
```

## 4. Reproducibility

- **Fixed random seed:** `SEED = 42`, used by every K-means run; K-means uses k-means++ seeding and 10 initialisations per run.
- **No manual steps:** the notebook reads the raw file, and all numbers in figure titles are computed in the cell that draws them.
- **Tested versions** (printed in Section 10 of the notebook): Python 3.13, pandas 3.0, NumPy 2.5, scikit-learn 1.9, SciPy 1.18,
  Matplotlib 3.11, seaborn 0.13; re-run on 5 Dec 2026 with Python 3.11, pandas 2.2, NumPy 2.2, scikit-learn 1.9, SciPy 1.17,
  Matplotlib 3.10 with identical numbers.

## 5. Which step produced which figure

Figure numbers are the same in the notebook titles, the file names and the paper.

| File | Notebook section | Paper | Shows |
|---|---|---|---|
| `fig01_workflow` | Study workflow (before 1) | Fig. 1 | Pipeline; variables that form vs describe; evaluation vs testing |
| `fig02_distributions` | 2 | Fig. 2 | Distributions + Tukey boxplots (2 incomes beyond 1.5×IQR, none beyond 3×IQR) |
| `fig03_income_spending_scatter` | 3 | Fig. 3 | r = 0.01 yet five visible groups |
| `fig04_age_spending_scatter` | 3 | Fig. 4 | Older customers spend less (r = −0.33) |
| `fig05_kmeans_steps` | 4 | Fig. 5 | How K-means works, on the real data |
| `fig06_choose_k` | 5 | Fig. 6 | Elbow and Silhouette for k = 2–10 |
| `fig07_silhouette_k5` | 5 | Fig. 7 | Silhouette of every customer, k = 5 |
| `fig08_segments_k5` | 5 | Fig. 8 | The five segments |
| `fig09_stability` | 6 | Fig. 9 | Stability across 20 seeds |
| `fig10_age_by_segment` | 7 | Fig. 10 | Age by segment + Kruskal–Wallis |
| `fig11_gender_by_segment` | 7 | Fig. 11 | Gender by segment + chi-square |
| `fig12_segment_profiles` | 7 | Fig. 12 | Segment profile heatmap (formed-by vs tested variables) |
| `fig13_choose_k_3features` | 8 | Fig. 13 | Choosing k with age added |
| `fig14_two_vs_three_features` | 8 | Fig. 14 | How segments change when age is added |
| `table1_segment_profiles.csv` | 7 | Table II | Segment sizes, means, median age, % female |
| `table2_two_vs_three_features.csv` | 8 | Table III | Two- vs three-feature comparison |

## 6. Data

**Mall Customer Segmentation Data** — V. Choudhary, Kaggle:
<https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial-in-python> (public, free account required).

| Column | Meaning |
|---|---|
| CustomerID | Identifier (not analysed) |
| Gender | Female / Male (some copies label this column `Genre`; the notebook renames it) |
| Age | Years, 18–70 |
| Annual Income (k$) | Thousands of US dollars, 15–137 |
| Spending Score (1-100) | Score assigned by the mall; its formula is not documented |

Quality checks (Section 1): 0 missing values, 0 duplicate rows or IDs, all values in valid ranges.
The dataset is cross-sectional and widely used for teaching; it is likely synthetic, so results illustrate the method
rather than describe a real mall.

## 7. Method in brief

1. Profile the data (8 checks) and explore it visually.
2. Standardise income and spending (z-scores).
3. Run K-means for k = 2–10; choose k with the Elbow method and the mean Silhouette score.
4. Re-run the chosen model with 20 seeds and compare with the adjusted Rand index (ARI).
5. Profile segments: Kruskal–Wallis for age (with Holm-corrected pairwise tests), chi-square for gender.
6. Repeat steps 2–4 with age as a third feature and compare the two solutions.

## 8. Limitations

Small, likely synthetic sample (n = 200); undocumented Spending Score; K-means assumes compact, round clusters;
associations are not causes; stability across seeds does not guarantee the same segments in a new sample.

