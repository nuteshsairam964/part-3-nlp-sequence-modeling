# NLP and Sequence Modeling Mini Project

## Project Overview
This project focuses on NLP and sequence modeling using customer support text data.

The goal is to classify customer messages into:
- Positive
- Neutral
- Negative

---

# Dataset Understanding

Dataset contains:
- customer_message
- sentiment_label
- channel
- word_count
- urgent_flag

Total records, average text length, and class distribution were analyzed.

---

# Text Preprocessing

The following preprocessing steps were performed:

- Lowercasing
- Removing special characters
- Removing stopwords
- Tokenization
- Sequence padding

---

# Text Vectorization

TF-IDF vectorization was used to convert text into numerical vectors.

Why vectorization is needed:
Machine learning models cannot understand raw text directly. Text must be converted into numbers before training.

---

# Baseline Model

Model Used:
- Logistic Regression with TF-IDF

Evaluation Metrics:
- Accuracy Score
- Classification Report
- Confusion Matrix

---

# Sequence Model

LSTM (Long Short-Term Memory) model was used.

Architecture:
- Embedding Layer
- LSTM Layer
- Dense Layer
- Output Layer

Loss Function:
- sparse_categorical_crossentropy

Optimizer:
- Adam

---

# Attention and Transformers Reflection

## Why RNNs struggle with long-term dependencies
RNNs forget earlier information when sequences become long.

## How LSTMs help with memory
LSTMs use gates to remember important information for longer durations.

## What attention solves
Attention helps models focus on important words in a sentence.

## Why transformers are important
Transformers process text faster and capture context better than RNNs and LSTMs. Modern AI models like ChatGPT use transformers.

---

# Libraries Used

- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- TensorFlow
- NLTK
