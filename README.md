# Restaurant Review Sentiment Analysis

This APSSDC AI and Machine Learning project uses natural language processing (NLP) to classify restaurant reviews as positive or negative. The Python notebook explores 1,000 labeled reviews, represents text with TF-IDF, and trains a Multinomial Naive Bayes classifier.

## What the notebook covers

- **Data exploration**: Checks missing values and duplicates, plots the label distribution, and visualizes frequent words.
- **Text processing**: Demonstrates tokenization, stop-word removal, stemming, and lemmatization.
- **Classification**: Uses the `Review` column for TF-IDF features and the `Liked` column as the target. The notebook uses an 80/20 train-test split and prints accuracy, precision, recall, and F1-score.
- **Prediction**: Prompts for a new review and predicts its sentiment.

## Project files

| File | Purpose |
| --- | --- |
| [Sentiment analysis notebook](./Sentiment_Analysis_code.ipynb) | Data exploration, model training, evaluation, and interactive prediction |
| [Reviews.csv](./Reviews.csv) | 500 positive reviews (`Liked = 1`) and 500 negative reviews (`Liked = 0`) |
| [Project presentation](./APSSDC%20AIML%20project.pptx) | PowerPoint slides for the APSSDC project |

## Run locally

1. Download the repository and keep `Reviews.csv` in the same directory as the notebook.
2. In that directory, install the dependencies and download the NLTK resources.

   ```bash
   python -m pip install notebook pandas matplotlib seaborn wordcloud nltk contractions emoji beautifulsoup4 scikit-learn
   python -m nltk.downloader punkt punkt_tab stopwords wordnet
   python -m notebook
   ```

3. Open `Sentiment_Analysis_code.ipynb`, select a Python 3 kernel, and run the cells in order. The final cell prompts you to enter a review.

## Evaluation notes

The notebook fits TF-IDF before splitting the data, so the test set influences the vocabulary and term weights. It also applies additional preprocessing to new reviews. For a stricter evaluation, split the raw review text first, fit TF-IDF on the training set only, and apply the same preprocessing to training, test, and new reviews.
