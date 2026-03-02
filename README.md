# Disaster Tweet Classification

## Overview
This project classifies tweets as disaster-related or non-disaster using Natural Language Processing techniques.

The dataset contains 11,370 tweets with an imbalanced distribution (81% non-disaster and 19% disaster). TF-IDF vectorization was used to convert text into numerical features, and Logistic Regression with class balancing was applied to improve recall for disaster tweets.

## Models Used
- Logistic Regression
- Logistic Regression (class balanced)
- Linear SVM

## Results
- Accuracy: ~86%
- Recall (Disaster class): 0.77
- False Negatives: 93

## Key Insight
Applying class balancing significantly improved recall and reduced missed disaster tweets.

## Technologies
- Python
- Scikit-learn
- TF-IDF
- Pandas
- Matplotlib
