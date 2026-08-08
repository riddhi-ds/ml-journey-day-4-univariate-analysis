# 📊 Day 4 — Univariate Analysis | Machine Learning Journey

> **Understanding one variable at a time before studying relationships between variables.**

## 🎯 Overview

As part of my Machine Learning journey, Day 4 focused on **Univariate Analysis**, an important part of Exploratory Data Analysis (EDA).

The objective was to understand the distribution, characteristics, and behavior of individual features in a dataset.

## 🔍 What I Covered

### 1. Categorical Data

For categorical features, I explored:

* Count plots
* Bar charts
* Pie charts
* Frequency of categories

These visualizations help understand how observations are distributed across different categories.

### 2. Numerical Data

For numerical features, I explored:

* Histograms
* Distribution plots
* Boxplots
* Minimum and maximum values
* Variance
* Standard deviation
* Skewness

These techniques help understand the distribution, spread, and shape of numerical variables.

## 📈 Statistical Analysis

I practiced using statistical measures such as:

```python
df['age'].min()
df['age'].max()
df['age'].mean()
df['age'].std()
df['age'].var()
df['age'].skew()
```

I also explored **skewness** to understand whether numerical features are symmetrically distributed or have a longer tail on one side.

## 🧠 Key Learning

Univariate analysis answers a fundamental question:

> **"How does this individual feature behave?"**

Understanding individual variables is an important step before moving to:

**Univariate Analysis → Bivariate Analysis → Multivariate Analysis**

## 🛠️ Tools & Technologies

* Python
* Pandas
* Matplotlib
* Seaborn
* Jupyter Notebook

## 📂 Project Structure

```text
ml-journey-day-4-univariate-analysis/
│
├── EDA_univariate_.ipynb
│
├── data/
│   └── insurance.csv
│
├── README.md
└── .gitignore
```

## 📊 Dataset

The analysis uses the **insurance dataset** included in the `data/` directory.

## 🚀 Key Takeaway

EDA is not just about creating visualizations.

It is about asking the right questions about the data and using statistics and visualizations to understand what the data is telling us.

> **Before understanding relationships between features, understand each feature individually.**

## 🔮 Next Step

Continue the EDA journey with:

* Bivariate Analysis
* Multivariate Analysis
* Feature Relationships
* Deeper Statistical Analysis

---

### 📅 Machine Learning Journey

**Day 4 — Univariate Analysis ✅**

Building strong Machine Learning fundamentals one concept at a time.
