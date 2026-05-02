# ✈️ Predicting Flight Delays Using Machine Learning

## Overview

Flight delays create major challenges for both airlines and passengers, including missed connections, scheduling disruptions, and increased operational costs. This project applies machine learning classification techniques to predict whether a flight will be delayed by more than **15 minutes** using historical U.S. airline data.

The objective was not only to build a prediction model, but also to compare multiple classification algorithms and evaluate which model performs best for identifying delayed flights.

---

## Project Objective

Build and evaluate machine learning models capable of classifying flights into:

- **0 → On Time / Not Delayed**
- **1 → Delayed (15+ minutes)**

This project focuses on understanding:

- Which flight features contribute most to delays
- How class imbalance affects model performance
- Which classification model provides the best real-world predictive value

---

## Models Compared

Three supervised machine learning models were trained and evaluated:

### 1) Logistic Regression
A strong baseline classification model that provides interpretable results and balanced performance.

### 2) Gaussian Naive Bayes
A fast probabilistic classifier that performed extremely well in recall, but generated many false positives.

### 3) K-Nearest Neighbors (KNN)
A distance-based classifier that achieved strong accuracy, but struggled to detect delayed flights consistently.

---

## Evaluation Metrics

Because the dataset is imbalanced (**82% non-delayed / 18% delayed**), accuracy alone is misleading.

Models were evaluated using:

- **Accuracy** → Overall correctness
- **Precision** → How often predicted delays were actually delays
- **Recall** → How many actual delays were successfully identified
- **F1-score** → Balance between precision and recall
- **Confusion Matrix** → Detailed breakdown of predictions

---

## Dataset

Source: **Kaggle – 2015 Flight Delays and Cancellations Dataset**

Original dataset:

- **5,862,373 flights**

Working sample used:

- **100,000 cleaned flights**

### Features Used

- Month
- Day
- Day of Week
- Airline
- Origin Airport
- Destination Airport
- Scheduled Departure Time
- Scheduled Flight Duration
- Distance

### Target Variable

**Delayed**

- `1` → Flight delayed more than 15 minutes  
- `0` → Flight not delayed

---

## Key Findings

Key insights discovered during exploratory analysis:

- Airline carrier strongly influences delay probability
- Delay rates vary significantly by month (seasonality effect)
- Later scheduled departures are more likely to be delayed
- Class imbalance greatly impacts evaluation
- **Balanced Logistic Regression produced the strongest overall model performance**

---

## Best Model

🏆 **Balanced Logistic Regression**

Why it performed best:

✅ Strong recall for delayed flights  
✅ Reasonable precision  
✅ Best overall F1-score balance  
✅ Most practical real-world prediction model among tested classifiers

---

## Project Structure

```text
flight-delay-ml/
├── data/
│   └── flights_sample_100k.csv
│
├── figures/
│   ├── visualizations
│   └── confusion matrices
│
├── notebooks/
│   ├── 01_eda.ipynb
│   └── 02_modeling.ipynb
│
├── report/
│   └── Vasista_Vegesana_Flight_Delay_ML_Project.pdf
│
├── README.md
├── requirements.txt
└── .gitignore
```

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-Learn
- Jupyter Notebook

---

## Installation

Clone repository:

```bash
git clone https://github.com/YOUR_USERNAME/flight-delay-ml.git
cd flight-delay-ml
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Launch notebooks:

```bash
jupyter notebook
```

---

## Final Conclusion

This project demonstrates that machine learning can effectively predict flight delays using historical airline data. More importantly, it shows that **choosing the right evaluation metric matters just as much as choosing the right model**.

While some models achieved higher raw accuracy, **Balanced Logistic Regression delivered the most useful real-world performance by providing the best balance between precision, recall, and F1-score.**