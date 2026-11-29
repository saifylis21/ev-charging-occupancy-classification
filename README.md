# EV Charging Station Occupancy Classification

This master's thesis project uses historical data from Caltech's Adaptive Charging Network (ACN) to predict whether the charging site will be **Busy** or **Not Busy** in a given 15-minute window. A window is labeled Busy when more than 10 of the site's 54 charging spaces are occupied. That cutoff is the dataset median, so Busy means above typical occupancy for this dataset.

## Files

| File | Contents |
| --- | --- |
| [Thesis_Analysis_Final.ipynb](Thesis_Analysis_Final.ipynb) | Feature engineering, model training, evaluation plots, and example predictions. |
| [acn_aggregated_time_windows_new.csv](acn_aggregated_time_windows_new.csv) | 22,272 preprocessed 15-minute windows with occupancy counts, rates, and labels. |
| [Charging_Station_Occupancy_Classification_Busy_vs_Not_Busy.pdf](Charging_Station_Occupancy_Classification_Busy_vs_Not_Busy.pdf) | Full thesis, including how raw charging sessions were converted into time windows. |

## Method and findings

The notebook combines calendar features, such as hour and day of week, with the observed occupancy class one hour and 24 hours earlier. It trains on April–October 2018 and tests on later data from November–December 2018. The five models are Logistic Regression, K-Nearest Neighbors, Decision Tree, Random Forest, and XGBoost. XGBoost is tuned using time-series cross-validation.

| Source | Model | Accuracy | F1 score |
| --- | --- | ---: | ---: |
| Thesis, Chapter 4, Table 6 | Tuned XGBoost | 95.54% | 93.00% |
| Saved notebook output | Logistic Regression | 88.10% | 83.97% |
| Saved notebook output | Tuned XGBoost | 85.76% | 81.30% |

The thesis identifies occupancy one hour earlier as the most influential feature in its tuned XGBoost model. In the notebook's saved output, Logistic Regression leads the five models on accuracy and F1. The saved notebook metrics differ from the thesis table. Use the notebook's generated metrics when reporting a run from this repository.

## Run locally

You can open the notebook on GitHub to browse its saved plots and results. To rerun it:

1. Download the repository via **Code → Download ZIP** and extract it, or clone it. Open a terminal in the folder containing the notebook and CSV.
2. With Python 3 installed, create a virtual environment and activate it.

   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   ```

   On Windows PowerShell, use `py -m venv .venv` and then `.\.venv\Scripts\Activate.ps1`.

3. Install the dependencies and start JupyterLab.

   ```bash
   python -m pip install jupyterlab ipykernel pandas numpy matplotlib seaborn scikit-learn xgboost
   jupyter lab
   ```

4. In JupyterLab, open `Thesis_Analysis_Final.ipynb` and choose **Run → Run All Cells**. The model comparison, confusion matrices, ROC curves, feature importance, and example predictions appear in the notebook.

Keep the CSV in the same folder as the notebook with its original filename. The notebook starts from this prepared CSV, so the raw ACN session data is only needed to recreate the aggregation described in the thesis.
