# Customer Review Sentiment Analyzer

This repository contains a simple **customer review sentiment analysis** project.
It includes:

- A trained TF-IDF vectorizer (`tfidf_vectorizer.pkl`)
- A trained sentiment classification model (`sentiment_model.pkl`)
- A Streamlit web app (`app.py`) for live predictions
- A notebook (`CUSTOMER_REVIEW_SENTIMENT_ANALYZER.ipynb`) used for experimentation/training workflow

## Features

- Cleans and preprocesses review text
- Uses NLP steps (tokenization, stopword removal, lemmatization)
- Predicts review sentiment as **Positive**, **Negative**, or **Neutral**
- Interactive UI built with Streamlit

## Project Structure

```text
.
├── app.py
├── CUSTOMER_REVIEW_SENTIMENT_ANALYZER.ipynb
├── sentiment_model.pkl
├── tfidf_vectorizer.pkl
└── README.md
```

## Requirements

- Python 3.9+

Install dependencies:

```bash
pip install -r requirements.txt
```

> If you do not have a `requirements.txt` generated in your environment, install the minimum packages directly:
>
> ```bash
> pip install streamlit scikit-learn nltk joblib
> ```

## Run the App

From the repository root:

```bash
streamlit run app.py
```

Then open the local URL shown in your terminal (usually `http://localhost:8501`).

## Usage

1. Enter a customer review in the text area.
2. Click **Analyze Sentiment**.
3. View the predicted sentiment label.

## Notes

- The app downloads required NLTK resources the first time it runs.
- Model quality depends on the training data and preprocessing choices.

## Credits

Original project reference:
- https://github.com/HassanCodesIt/CUSTOMER-REVIEW-SENTIMENT-ANALYZER
