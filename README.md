# 🎬 IMDb Movies India – Data Analysis & Insights

This project explores and analyzes a dataset of Indian movies from IMDb.  
The goal is to understand trends across **ratings, duration, genres, votes, year-wise performance, actors, and directors**, and to derive insights using **EDA, visualization, and basic ML modeling**.

---

## 📁 Project Files

- `IMDb Movies India.csv` — Dataset
- `IMDB movies india analysis.ipynb` — Main analysis notebook

---

## 🚀 Project Objectives

- Clean and preprocess the movie dataset  
- Handle missing values, string-to-numeric conversions, and outliers  
- Analyze relationships between:
  - Ratings vs Votes
  - Duration trends
  - Genre performance
- Perform **correlation analysis and visualization**
- Identify **top actors, directors, and genres**
- Build basic predictive models (optional)

---

## 🧹 Data Cleaning Steps

Key preprocessing performed:

- Converted `Duration`, `Votes`, and `Year` to numeric values  
- Extracted 4-digit year values  
- Cleaned genre text fields  
- Removed invalid and extreme outliers using z-score thresholds  
- Ensured numeric dtypes before correlation analysis

---

## 📊 Exploratory Data Analysis (EDA)

The notebook includes:

- Distribution plots of Ratings, Votes, Duration  
- Year-wise movie trends  
- Genre-wise comparisons  
- Correlation heatmaps  
- Pairwise relationships between numeric variables  
- Actor & Director performance highlights

---

## 🛠️ Tech Stack

- Python
- Pandas, NumPy
- Matplotlib, Seaborn
- SciPy / Stats
- Scikit-Learn (optional modeling)

---

## ▶️ How to Run the Notebook

1. Clone this repository  
2. Place the dataset in the project folder  
3. Open the notebook:

```bash
jupyter notebook "IMDB movies india analysis.ipynb"
