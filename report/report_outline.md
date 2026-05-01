# Cover Page

# Introduction

# Data

# Preprocessing

# Methods

# Results

# Conclusion

This project developed machine learning models to predict whether a flight would experience a departure delay greater than 15 minutes. Using a sampled dataset of 100,000 flight records, exploratory data analysis identified several meaningful predictors, including airline carrier, month of travel, scheduled departure time, and airport routing information.

Multiple machine learning models were tested, including Logistic Regression, Gaussian Naive Bayes, and K-Nearest Neighbors. Experimental comparisons showed that Balanced Logistic Regression provided the strongest overall performance because it achieved the best tradeoff between identifying delayed flights and limiting false predictions. While Naive Bayes produced extremely high recall, it generated too many false positives, and K-Nearest Neighbors favored overall accuracy while missing many delayed flights.

This project demonstrated that model evaluation should not rely only on accuracy, especially when working with imbalanced datasets. Metrics such as precision, recall, and F1-score provided a more meaningful understanding of model effectiveness.

Overall, Balanced Logistic Regression was selected as the best model for practical flight delay prediction.
# References

# Acknowledgement

# Source Code
