# Predicting Flight Delays Using Machine Learning Classification Models

## Project Goal

This project uses machine learning classification models to predict whether a flight will be delayed by more than 15 minutes.

The goal is to compare different classification algorithms and determine which model performs best for identifying delayed flights.

## Models Used

- Logistic Regression
- Gaussian Naive Bayes
- K-Nearest Neighbors (KNN)

## Evaluation Metrics

Model performance was evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

## Dataset

The original flight dataset contains over **5.8 million rows**.

To improve speed and efficiency, a cleaned random sample of **100,000 flights** was used for exploratory data analysis and predictive modeling.

Dataset features include:

- Month
- Day
- Day of Week
- Airline
- Origin Airport
- Destination Airport
- Scheduled Departure
- Scheduled Time
- Distance

Target variable:

- **Delayed** (1 = delayed more than 15 minutes, 0 = not delayed)

## Project Structure

```text
flight-delay-ml/
├── data/
│   └── flights_sample_100k.csv
├── figures/
├── notebooks/
│   ├── 01_eda.ipynb
│   └── 02_modeling.ipynb
├── report/
│   └── report_outline.md
├── README.md
├── requirements.txt
└── .gitignore
```

## Setup

```bash
pip install -r requirements.txt
jupyter notebook
```

## Key Findings

- Airline carrier has a strong influence on flight delays
- Delay rates vary by month and season
- Scheduled departure time is an important predictor
- Logistic Regression produced the strongest overall balance between precision, recall, and F1-score