# Digital-Banking-App-Reviews-Sentiment-Analysis

This project implements sentiment analysis to evaluate user reviews of a digital banking application. This analysis utilizes Natural Language Processing (NLP) techniques, starting from data collection (scrapping) to building a Deep Learning model to classify review sentiments as Positive, Negative, or Neutral.

## 🎯 Objective
The primary goals of this project are:
- To Scrape Review Data from the Google Play Store (or other sources) to obtain raw data.
- To perform Sentiment Analysis on the reviews to gauge customer satisfaction and identify common user issues.
- To build a Deep Learning model (using TensorFlow/Keras) capable of automatically predicting the sentiment of a review.

## 🛠 Methodology
This project is divided into two main stages, implemented in two separate notebooks:
1. 🔍 Data Acquisition (Scrapping)
    - Utilizes a Python library to scrape digital banking application reviews (e.g., Blu by BCA Digital) from the Google Play Store.
    - The data collected includes the review text, rating, date, and app version.
    - The raw data is saved in CSV format.
2. 🧹 Sentiment Analysis (Deep Learning)
    - Data Preprocessing: Performs case folding, text cleaning (removing punctuation, numbers), tokenizing, removing stopwords, and slang word correction.
    - Vectorization & Padding: Converts text data into a numerical representation (using Keras Tokenizer) and performs padding to ensure all sequences have the same length.
    - Model Creation: Builds a Deep Learning model, likely using Embedding Layer and LSTM/GRU architecture, for sentiment classification.
    - Model Evaluation: Measures the model's performance using metrics such as Accuracy, Precision, Recall, and F1-Score.

## 📂 Directory Structure
```bash
Digital-Banking-App-Reviews-Sentiment-Analysis/
│
├── scrapping.ipynb                 
├── sentiment_analysis.ipynb 
├── requirements.txt
└── README.md
```

## 👩🏻‍💻 Author
[@Ika Nurfitriani](https://github.com/ikanurfitriani)