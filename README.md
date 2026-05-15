# Market Basket Analysis & Clustering

This  zip contains the full implementation and report artefacts for the Data Mining coursework of the MSc in Data Science programme. The coursework consists of two parts:

- **Part 1 – Market Basket Analysis (MBA)** on the **Online Retail** transactional dataset 
- **Part 2 – Clustering** on the **Wine Quality** red and white wine datasets (also from UCI).
The implementation is in **Python**, executed via **Jupyter Notebooks** in VS Code.

---

## 1. Repository structure

Data Mining CW
.
├── Report/
│   └── Data-Mining-Coursework-Report.pdf
├── Market Basket Analysis
│   └── venv
├── Cluster Analysis
│   └── venv
├── Code/
│   ├── part1_market_basket.ipynb
│   └── part2_wine_clustering.ipynb
├── Data/
│   ├── Online Retail.xlsx
│   └── Wine-data.xlsx
├── Outputs/
│   ├── Part1/
│   │   ├── part1_freq_summary.csv
│   │   ├── part1_top_rules_client.csv
│   │   ├── part1_all_filtered_rules.csv
│   │   ├── part1_top_items.png
│   │   └── part1_support_confidence_lift.png
│   └── Part2/
│       ├── part2_obj1_confusion_matrix.csv
│       ├── part2_obj2_k_summary.csv
│       ├── part2_obj2_candidate_summary.csv
│       ├── part2_obj2_cluster_profile.csv
│       ├── part2_obj2_elbow_silhouette.png
│       ├── part2_obj2_quality_by_cluster.png
│       ├── part2_obj3_cophenetic_summary.csv
│       └── part2_obj3_dendrograms.png
├── README.md
└── requirements.txt


## 2. Datasets

### 2.1 Online Retail (Part 1)

- **Source:** UCI Machine Learning Repository – *Online Retail* dataset.
- **Description:** Transactional data from a UK‑based non‑store online retailer, with invoices, product codes and descriptions, quantities, timestamps, prices, customer IDs and countries.
- **Usage in this coursework:**
  - Invoice‑level market basket analysis.
  - Focus on UK transactions, positive quantities/prices, non‑cancelled invoices.

### 2.2 Wine Quality (Part 2)

- **Source:** UCI Machine Learning Repository – *Wine Quality* datasets (red and white Vinho Verde wines).
- **Description:** 1,599 red and 4,898 white wines, each with 11 physicochemical attributes and an ordinal quality score (0–10) based on sensory   evaluation.[^3]
- **Usage in this coursework:**
  - Objective 1: k‑means clustering on combined red + white wines (k = 2) and confusion matrix vs true wine type.
  - Objective 2: k‑means clustering on white wines only, selection of k via elbow and silhouette, cluster profiling and relation to quality.
  - Objective 3: hierarchical clustering (single, complete, average linkage) on white wines with cophenetic correlations and dendrograms.



## 3. How to set up the environment

### 3.1 Using `requirements.txt`

1. Create and activate a virtual environment (recommended):

   python -m venv venv
   source venv/bin/activate      # macOS/Linux
   venv\Scripts\activate.bat     # Windows
   ```

2. Install dependencies:

   pip install -r requirements.txt
   

This will install compatible versions of `pandas`, `numpy`, `scikit-learn`, `scipy`, `matplotlib`, `seaborn`, `mlxtend` and `openpyxl`, which are used for data handling, plotting, association‑rule mining and clustering.


## 4. How to run the notebooks

### 4.1 Part 1 – Market basket analysis

1. Open `Code/part1_market_basket.ipynb` in VS Code (or Jupyter).
2. Ensure `Data/Online Retail.xlsx` is present and the notebook’s file path points to it.
3. Run all cells in order.
4. The notebook will:
   - Clean and preprocess the Online Retail data.
   - Construct an invoice–item matrix.
   - Run frequent itemset mining (Apriori or FP‑Growth).
   - Generate association rules and filter them by support, confidence and lift.
   - Export summary tables and plots to `Outputs/Part1/`.

### 4.2 Part 2 – Wine clustering

1. Open `Code/part2_wine_clustering.ipynb`.
2. Ensure `Data/Wine-data.xlsx` is present with both red and white sheets.
3. Run all cells in order.
4. The notebook will:
   - Standardise the 11 physicochemical predictors.
   - Objective 1: fit k‑means with k = 2 on combined red + white wines and output the confusion matrix and metrics.
   - Objective 2: fit k‑means for k = 2–10 on white wines, compute inertia and silhouette, evaluate k = 2 and k = 3 in detail, and export cluster profiles and quality‑by‑cluster plots.
   - Objective 3: run hierarchical clustering (single, complete, average linkage) on white wines, compute cophenetic correlations and generate dendrograms.



## 5. Reproducibility notes

- Both notebooks are designed to be run from top to bottom after importing the required libraries.
- Random seeds (e.g. for `KMeans(random_state=42)`) are fixed to ensure reproducible clustering results.[^5]
- Any parameter values reported in the coursework report (e.g. minimum support thresholds, chosen k values) are set explicitly in the notebooks.

