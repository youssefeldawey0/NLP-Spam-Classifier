# 🛡️ SpamShield – NLP Spam Detection

## Overview

SpamShield is a machine learning project that uses Natural Language Processing (NLP) to classify messages as Spam or Ham (legitimate messages).

The project compares three machine learning models using TF-IDF feature extraction to detect unwanted messages.

## Features

- Exploratory Data Analysis (EDA)
- Text cleaning and preprocessing
- Stopword removal and lemmatization
- TF-IDF feature extraction using unigrams, bigrams, and trigrams
- Training and comparison of three machine learning models
- Model evaluation using classification reports and confusion matrices
- Custom message prediction
- Model saving using Joblib

## Models Used

- Random Forest Classifier
- Support Vector Machine (SVM)
- Extra Trees Classifier

## Model Performance

| Model | Accuracy | Spam F1-Score |
|---|---:|---:|
| Random Forest | 97.29% | 0.88 |
| SVM | ~97% | 0.88 |
| Extra Trees | ~97% | 0.89 |

Extra Trees achieved the highest spam F1-score among the evaluated models.

## Technologies Used

- Python
- Pandas
- NumPy
- NLTK
- Scikit-learn
- Matplotlib
- Seaborn
- Joblib

## Project Workflow

1. Load and explore the dataset.
2. Remove duplicate records.
3. Clean and preprocess text messages.
4. Encode the target labels.
5. Split the dataset into training and testing sets.
6. Extract text features using TF-IDF.
7. Train and evaluate the machine learning models.
8. Save the trained models.
9. Test the model on custom messages.

## Installation

Install the required libraries:

```bash
pip install pandas numpy nltk scikit-learn matplotlib seaborn emoji contractions joblib
```

Open the Jupyter Notebook, update the dataset path if necessary, and run all cells.

## Prediction Examples

**Input:** Congratulations! You won a free prize, call now to claim.

**Prediction:** Spam

**Input:** Hey, are we still meeting for lunch tomorrow?

**Prediction:** Ham

## Future Improvements

- Improve spam detection recall.
- Handle class imbalance.
- Experiment with deep learning and transformer models.
- Develop an interactive Streamlit application.
- Save the TF-IDF vectorizer for deployment.
