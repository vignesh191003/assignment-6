# Credit Default Prediction: Missing Data Analysis

## Overview

This project analyzes how different methods of handling missing data affect the performance of machine learning models for predicting credit card defaults. We compare 6 different strategies to see which one works best.

## What This Does

Imagine you have a dataset about credit card customers, but some information is missing (like age or bill amounts). This notebook tests different ways to fill in those missing values and sees which approach gives the most accurate predictions.

## The Methods We Test

1. **Original Data** - Perfect data with no missing values (our gold standard)
2. **Simple Fill** - Replace missing values with the median (middle value)
3. **Linear Prediction** - Use math to predict missing values based on other data
4. **Smart Neighbors** - Look at similar customers to guess missing values
5. **Decision Tree** - Use decision rules to predict what's missing
6. **Advanced Method** - Multiple rounds of smart predictions (MICE)
7. **Delete Rows** - Just remove any row with missing data

## Key Findings

✅ **Decision Tree method works best** - It's almost as good as having perfect data!
- Achieved 71% accuracy vs 72% with perfect data
- Much better than simple methods

✅ **Simple methods aren't terrible** - Even basic median filling works okay as a backup

❌ **Deleting data is wasteful** - You lose valuable information

## How to Run

1. Install required packages:
```bash
pip install pandas numpy matplotlib seaborn scikit-learn kagglehub
```

2. Run the notebook:
   - The dataset downloads automatically from Kaggle
   - All analysis runs step by step
   - Results and visualizations appear automatically

## What You'll See

- **Performance Charts** - Bar graphs showing which method works best
- **Distribution Plots** - How the data looks before and after filling gaps
- **Confusion Matrices** - Detailed breakdown of prediction accuracy
- **Quality Scores** - Technical measures of how good each method is

## Results Summary

| Method | Performance | When to Use |
|--------|-------------|-------------|
| Decision Tree | 🏆 Best (71%) | When you need the highest accuracy |
| Simple Median | 👍 Good baseline | When you need something quick and simple |
| Linear Regression | 📊 Moderate | When relationships are mostly linear |
| Advanced MICE | 🔬 Complex but good | When you have time for sophisticated analysis |
| Delete Data | ❌ Avoid | Only when you have tons of extra data |

## Why This Matters

In real life, data is messy. Credit card companies, banks, and financial institutions often have incomplete customer information. This analysis shows that:

- **You don't have to throw away incomplete data**
- **Smart imputation can recover most of the predictive power**
- **Simple methods can work well as starting points**
- **The right approach depends on your specific situation**

## Technical Details

- **Dataset**: UCI Credit Card Default Dataset (30,000 customers)
- **Target**: Predict if someone will default on payments
- **Missing Data**: Artificially created 8% missing values in AGE and BILL_AMT1
- **Evaluation**: Logistic Regression classifier with balanced classes
- **Metrics**: Precision, Recall, F1-Score, and Mean Squared Error

## Files

- `da25e004.ipynb` - Main analysis notebook
- `README.md` - This guide
- Data downloads automatically when you run the notebook

## Student Information

- **Name**: Vignesh Babu
- **Roll**: DA25E004
- **Course**: DA5401 Assignment 6

---

*This analysis demonstrates that thoughtful handling of missing data can significantly improve machine learning model performance, making it valuable for real-world applications in finance and other domains.*