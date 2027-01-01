# Week 5: Machine Learning Basics

## Day 29: ML life cycle
**Theory:** Problem → data → cleaning → training → testing → deployment → monitoring.
Supervised learning uses known answers. Regression predicts a number (rent); classification predicts a category (spam).

## Day 30: Data splits
**Theory:** Train to learn, validation to choose settings, test only for the final check.
```python
from sklearn.model_selection import train_test_split
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)
```

## Day 31: Linear regression
**Theory:** Fits a line or plane, `y = wx + b`, by minimising squared error.

## Day 32: Logistic regression
**Theory:** A classifier. The sigmoid turns a score into a probability; 0.5 is the usual threshold.

## Day 33: Metrics
- Accuracy = correct / total
- Precision = TP / (TP + FP)
- Recall = TP / (TP + FN)
- F1 = 2 × P × R / (P + R)

Screening usually puts recall first, because a missed case is costly. Precision still matters, to limit false alarms.

## Day 34: Overfitting and regularisation
**Theory:** Overfitting is good training but poor test performance. Use more data, simpler models, Ridge or Lasso.

## Day 35: House price project
California housing data: compare LinearRegression and Ridge using mean absolute error (target unit: $100,000).
