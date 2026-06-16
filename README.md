# spam-email-classifier
# Spam Email Classifier

A machine learning model that classifies emails as Spam or Legitimate (Ham) 
using Natural Language Processing and TF-IDF feature extraction.

## Overview
This project builds an end-to-end text classification pipeline that 
preprocesses raw email text, extracts features, and predicts whether 
an email is spam or not.

## Technologies Used
- Python
- Scikit-learn
- Pandas
- NumPy
- TF-IDF Vectorization
- Logistic Regression / Naive Bayes

## Features
- Text preprocessing (lowercase, stopword removal, tokenization)
- TF-IDF feature extraction
- Multiple ML model comparison
- Real-time prediction via command-line interface

## How to Run
1. Clone the repository
   git clone https://github.com/karthikprasaddm/spam-email-classifier
2. Install dependencies
   pip install -r requirements.txt
3. Run the classifier
   python spam_classifier.py

## Dataset
Uses the SMS Spam Collection Dataset from UCI / Kaggle.
5,000+ labeled email/SMS samples (spam vs. ham).

## Results
| Model               | Accuracy |
|---------------------|----------|
| Logistic Regression | 97.2%    |
| Naive Bayes         | 96.8%    |

## Author
Karthik Prasad D M
GitHub: https://github.com/karthikprasaddm
