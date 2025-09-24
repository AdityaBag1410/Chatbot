# Chatbot# FAQ Chatbot

A simple FAQ chatbot built with **Python**, **NLTK**, **scikit-learn**, and **Gradio**. The bot can answer frequently asked questions about a store, such as shipping, returns, payment methods, and more.  

---

## Features

- Preprocesses user queries with tokenization, stopword removal, and lemmatization.
- Uses **TF-IDF vectorization** to find the most relevant FAQ answer.
- Calculates similarity between user query and FAQs using **cosine similarity**.
- Friendly Gradio-based chat interface for interactive conversations.
- Handles unrecognized questions gracefully with a fallback message.

---

## Installation

Run the following commands to install the required libraries:

```bash
pip install nltk scikit-learn gradio
