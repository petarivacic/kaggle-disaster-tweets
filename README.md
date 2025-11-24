# Disaster Tweets Classification

This repository contains a deep learning solution for the [Kaggle Natural Language Processing with Disaster Tweets Challenge](https://www.kaggle.com/competitions/nlp-getting-started) challenge. The goal is to classify tweets as either describing a real disaster or using disaster-related language figuratively.

The project includes:

- data cleaning and preprocessing of tweets
- tokenization and sequence preparation
- integration of pre-trained GloVe Twitter embeddings (200d)
- a hybrid LSTM model that combines tweet text and keyword features
- training utilities with class weighting, early stopping, and learning rate scheduling

The final model achieves ~81–82% validation accuracy and ~0.78 F1, with smaller architectures outperforming more complex ones due to dataset size and noise.

## Possible Improvements

Future work could include:

- Transformer-based models (BERT, DistilBERT)
- More extensive hyperparameter tuning
- Ensemble approaches
