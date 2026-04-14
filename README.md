# Case Study Portfolio

This repository contains five Jupyter notebook case studies covering retail analytics, healthcare risk prediction, fraud detection, student placement analysis, and basic web scraping. Most notebooks are end-to-end workflows that include data loading, cleaning, exploratory analysis, modeling, visualizations, and business recommendations.

## Project Structure

| Case Study | Notebook | Focus | Main Dataset / Source |
| --- | --- | --- | --- |
| Retail Sales Optimization | `Retails Case/Retail_Sales_Optimization.ipynb` | Revenue analysis, seasonality, RFM segmentation, purchase prediction | `Retails Case/online_retail_II.xlsx` |
| Healthcare Risk Prediction | `healthcare/Healthcare_Risk_Prediction_FIXED.ipynb` | Diabetes risk analysis, feature selection, classification, bias checks | `healthcare/diabetes.csv` |
| Financial Fraud Detection | `Fraud case/Financial_Fraud_Detection.ipynb` | Imbalanced learning, anomaly detection, fraud classification | `Fraud case/creditcard.csv` |
| Student Performance Analysis | `Student_performance/TechAxis_Student_Performance_Analysis.ipynb` | Placement analysis, predictive modeling, KPI dashboard, at-risk detection | `Student_performance/TechAxis_Dataset.xlsx` and files in `Student_performance/datasets/` |
| Web Scraping | `Web-scraping/scrap.ipynb` | Scraping job listings from JobsNepal using `requests` and `BeautifulSoup` | Live pages from `https://www.jobsnepal.com/jobs/` |

## Case Study Summaries

### 1. Retail Sales Optimization

This notebook analyzes retail transaction data to identify the strongest drivers of revenue and customer behavior.

Key work covered:
- data loading and cleaning
- revenue distribution and outlier checks
- top revenue-driving countries, products, and customer activity patterns
- monthly and quarterly seasonal trend analysis
- RFM feature engineering and K-Means customer segmentation
- customer purchase probability modeling with model comparison
- final strategy recommendations and dashboard visuals

Related outputs in the folder include segmentation charts, feature importance plots, model evaluation visuals, and seasonal analysis figures.

### 2. Healthcare Risk Prediction

This notebook uses the CDC Diabetes Health Indicators dataset to study diabetes risk and build predictive classification models.

Key work covered:
- initial inspection and cleaning of medical indicator data
- missing value handling, duplicate checks, and class balance review
- exploratory analysis across binary, numeric, age, and general health features
- correlation analysis and mutual information for feature selection
- multi-model classification using common machine learning algorithms
- evaluation with precision, recall, F1 score, ROC curves, and threshold analysis
- bias and ethics discussion with subgroup performance checks
- executive dashboard summarizing outcomes

The `healthcare/` folder also contains exported charts such as ROC curves, feature importance, class balance, and dashboard images.

### 3. Financial Fraud Detection

This notebook focuses on credit card fraud detection using an imbalanced dataset.

Key work covered:
- dataset loading and cleaning
- class imbalance analysis
- oversampling with SMOTE
- exploratory plots for transaction amount and fraud timing
- correlation analysis
- anomaly detection with Isolation Forest
- supervised fraud modeling with Logistic Regression and Random Forest
- evaluation using confusion matrices, ROC curves, F1 score, and feature importance

### 4. Student Performance Analysis

This notebook analyzes student performance and placement outcomes for a training and placement scenario.

Key work covered:
- dataset generation/loading and initial quality checks
- analysis of factors affecting placement success
- predictive modeling for placement outcome
- KPI dashboard creation
- identification of at-risk students
- strategy suggestions to improve placement rate
- final summary presentation

The `Student_performance/` folder includes several exported visuals for each task area, plus spreadsheet files used by the notebook.

### 5. Web Scraping

This notebook is a lightweight scraping exercise that collects job listing information from JobsNepal.

Key work covered:
- fetching pages with `requests`
- parsing HTML using `BeautifulSoup`
- extracting company name, job title, and location
- trying both fixed-page pagination and next-page traversal approaches

Note: this notebook depends on the current HTML structure of JobsNepal, so selectors may need updates if the site layout changes.

## Tech Stack

The notebooks mainly use:

- Python
- Jupyter Notebook
- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn
- imbalanced-learn
- openpyxl
- requests
- beautifulsoup4

## Setup

1. Create and activate a virtual environment.
2. Install the existing requirements:

```bash
pip install -r requirements.txt
```

3. Install the additional notebook dependencies used across the case studies:

```bash
pip install pandas matplotlib seaborn scikit-learn imbalanced-learn openpyxl jupyter
```

## How To Run

From the project root:

```bash
jupyter notebook
```

Then open any notebook from its folder and run the cells in order. For the best experience, keep each dataset in the same folder as the notebook that uses it.

## Notes

- Several folders already include exported `.png` charts generated from the notebooks.
- The healthcare and student analysis notebooks are the most presentation-ready and include dashboards/final summary sections.
- The web scraping notebook is more exploratory than the others and may require internet access plus selector adjustments if the target site changes.
