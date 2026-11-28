# SpaceX Falcon 9 Landing Prediction

Predicting whether a SpaceX Falcon 9 first stage will land successfully, using launch data collected from the SpaceX API and Wikipedia.

A successful landing lets SpaceX reuse the first stage, which is a large part of why its launches cost far less than competitors'. If you can predict the landing, you can estimate the cost of a launch.

This project covers the full data science workflow: data collection, cleaning, SQL and visual exploration, an interactive map, an interactive dashboard, and machine learning classification.

![Launch success rate by year](images/success-rate-by-year.png)

## Results

Four classifiers were tuned with 10-fold cross-validated grid search.

| Model | Cross-validation accuracy | Test accuracy |
|---|---|---|
| **Decision Tree** | **0.875** | 0.833 |
| SVM | 0.848 | 0.833 |
| K-Nearest Neighbors | 0.848 | 0.833 |
| Logistic Regression | 0.846 | 0.833 |

The Decision Tree scored best in cross-validation. On the test set, all four models scored the same.

<img src="images/confusion-matrix-decision-tree.png" width="420" alt="Decision tree confusion matrix">

**Limitation:** the test set has only 18 launches, too few to tell the models apart. Every error is a false positive, meaning the model predicted a landing that failed.

## Key findings

- **Landing success has risen sharply since 2013.** It went from 0% before 2013 to about 80–90% in 2017, 2019 and 2020, with a dip to about 60% in 2018.
- **The success rate varies by orbit.** Some orbits had a 100% success rate (ES-L1, GEO, HEO and SSO), but several of these have only a handful of launches. GTO had the lowest success rate among orbits with many launches, at about 50%.
- **Later flights succeed more often.** Most failures happened in the first ~20 flights. Heavy payloads (over 14,000 kg) were flown only in later flights, and most of them landed.

<img src="images/success-rate-by-orbit.png" width="420" alt="Success rate by orbit">

## Project structure

```
├── notebooks/
│   ├── 01-data-collection-api.ipynb       # SpaceX REST API → dataset
│   ├── 02-web-scraping-wikipedia.ipynb    # Falcon 9 launch tables from Wikipedia (BeautifulSoup)
│   ├── 03-data-wrangling.ipynb            # Cleaning, missing values, landing outcome labels
│   ├── 04-eda-sql.ipynb                   # Exploratory analysis with SQL (SQLite)
│   ├── 05-eda-visualization.ipynb         # Exploratory charts and feature engineering
│   ├── 06-launch-site-map-folium.ipynb    # Interactive launch site map (Folium)
│   └── 07-ml-landing-prediction.ipynb     # Model training, tuning, and evaluation
├── dashboard/
│   └── app.py                             # Interactive Plotly Dash dashboard
├── data/                                  # Intermediate datasets and the SQLite database
├── images/                                # Charts used in this README
└── requirements.txt
```

> Folium maps (notebook 06) don't render on GitHub. Open the notebook in Jupyter, or paste its link into [nbviewer](https://nbviewer.org/), to see them.

## Tools used

Python · pandas · NumPy · scikit-learn · Matplotlib · seaborn · Folium · Plotly Dash · SQLite · BeautifulSoup · REST APIs

## How to run

```bash
git clone https://github.com/ElijioKu14/spacex-launch-prediction.git
cd spacex-launch-prediction
pip install -r requirements.txt
```

**Notebooks:** run `jupyter notebook` and open the files in `notebooks/` in order.

**Dashboard:**

```bash
python dashboard/app.py
```

Then open http://127.0.0.1:8056 in your browser. The dashboard has a launch-site filter, a success pie chart, and a payload-vs-outcome scatter plot with a payload range slider.

## About

This is the capstone project of IBM's [Applied Data Science Capstone](https://www.coursera.org/learn/applied-data-science-capstone) course on Coursera, part of the IBM Data Science Professional Certificate. The notebooks are built on the course's lab templates.
