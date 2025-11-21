# Amazon Review Sentiment Analysis

Here is a clean, professional line you can place in your README:

The full Amazon Reviews dataset used in this project can be downloaded from the following link: [https://www.kaggle.com/datasets/bittlingmayer/amazonreviews](https://www.kaggle.com/datasets/bittlingmayer/amazonreviews)


## Brief One Line Summary

A comparative sentiment analysis project that evaluates Amazon customer reviews using both traditional NLP methods and state-of-the-art transformer models.

## Overview

This project analyzes thousands of Amazon product reviews to determine whether customers express positive or negative sentiment in their written feedback. The goal is to convert unstructured text into meaningful sentiment insights that businesses can use for customer understanding, product improvements, and decision making.

To achieve this, the project applies multiple Natural Language Processing techniques and compares how effectively each method understands customer emotions. The notebook demonstrates how sentiment classification improves when moving from rule-based approaches to deep learning transformer models.

## Problem Statement

E-commerce platforms receive an overwhelming number of customer reviews every day. Manually reading and analyzing these reviews is slow and inconsistent, while the content often contains complex expressions, mixed emotions, and context-dependent opinions.
The challenge is to automatically classify review sentiment and evaluate whether written text aligns with the numerical star rating provided by the customer.

This project aims to solve that challenge by building a sentiment analysis pipeline and comparing traditional NLP techniques with modern transformer-based models.

## Dataset

The dataset consists of Amazon customer reviews and includes attributes such as
Id
ProductId
UserId
ProfileName
HelpfulnessNumerator and HelpfulnessDenominator
Score
Time
Summary
Text

The Text and Summary fields provide the main content for sentiment analysis. The Score column (1 to 5) is used to derive ground-truth sentiment labels that help validate the model outputs.

## Tools and Technologies

Python
Pandas and NumPy for data handling
Matplotlib and Seaborn for visualizations
NLTK for text preprocessing
VADER sentiment analyzer
HuggingFace Transformers library
RoBERTa pretrained model
Jupyter Notebook

## Methods

Data preprocessing includes removing duplicates, handling missing values, and cleaning text.
Tokenization, stopword removal, and other NLTK techniques prepare the text for analysis.
The project evaluates three main sentiment analysis approaches:

1. VADER Rule-Based Sentiment
   A lexicon-driven method that assigns sentiment based on known word lists, intensity modifiers, punctuation patterns, and capitalization rules.

2. RoBERTa Transformer Model
   A powerful pretrained deep learning model capable of understanding context, sarcasm, and nuanced expressions across longer text.

3. HuggingFace Sentiment Pipeline
   A fast, flexible interface that provides transformer-powered predictions with minimal configuration.

Using these methods, the project computes sentiment scores, visualizes sentiment distributions, and compares predicted results with actual star ratings.

## Key Insights

Traditional models like VADER handle short, simple sentences effectively but struggle with complex wording, context-dependent sentiment, and sarcasm.
Transformer models such as RoBERTa provide significantly better accuracy by understanding context and the relationship between words.
There are many cases where customer sentiment in the written text does not match the star rating. Customers sometimes give low ratings with positive comments or high ratings despite complaints.
Text-based sentiment offers complementary insight beyond numeric ratings and can uncover issues that ratings alone cannot show.

## Dashboard or Model Output

The notebook displays
Word frequency patterns
Sentiment score distributions
Transformer-based prediction outputs
Confusion between sentiment and star rating
Example reviews where models disagree with each other or with the rating

These outputs help visualize how the algorithm interprets sentiment and where inconsistencies appear.

## How to Run This Project

Clone the repository
Install all dependencies using pip install -r requirements.txt
Place the dataset in the data folder
Open the Amazon_Review_Sentiment_Analysis.ipynb notebook
Run the cells in sequence to preprocess data, analyze sentiment, compare models, and view results

## Results and Conclusion

The project demonstrates that while VADER is fast and interpretable, it lacks the depth required for complex real-world reviews. RoBERTa and other transformer models provide far better sentiment understanding because they capture context, tone, and subtle emotional expressions.
The comparison shows clear improvements when transitioning from rule-based methods to deep learning models. Reviewer text often contains mixed sentiment, and the analysis reveals interesting mismatches between what customers write and the ratings they choose.

Overall, the project highlights how NLP can convert noisy customer feedback into structured insights and why modern transformer models are essential for reliable sentiment classification.

## Future Work

Use BERT-based or instruction-tuned models for improved contextual understanding
Build a web dashboard for real-time sentiment visualization
Deploy the model as an API endpoint
Explore aspect-based sentiment to classify opinions on specific product features
Train a custom model on domain-specific Amazon data for greater accuracy

## Author and Contact

Het Patel
Email : hetp9374@gmail.com

