# NLP Project — IMDB Sentiment Analysis

Natural Language Processing project performing sentiment analysis on the IMDB movie reviews dataset in Python (`imdb_sentiment_analysis.ipynb`).

## Overview

- **Dataset:** `IMDB Dataset.csv` (balanced stratified sampling of 20,000 reviews: 10,000 positive and 10,000 negative)
- **Train / Test Split:** Stratified 80% training (16,000) / 20% testing (4,000) with fixed random seed (`SEED = 42`)
- **Text Preprocessing:**
  - Lowercasing
  - HTML tag removal (e.g., `<br />`)
  - Date pattern & numeric removal
  - Punctuation stripping and whitespace normalization
  - Whitespace tokenization

## Tech Stack

- Python 3
- Jupyter Notebook
- NumPy, Matplotlib

## Getting Started

```bash
# Clone the repository
git clone https://github.com/metehanbucan/nlp-project.git
cd nlp-project

# Install required packages
pip install numpy matplotlib jupyter

# Launch Jupyter Notebook
jupyter notebook imdb_sentiment_analysis.ipynb
```

> **Note:** Make sure `DATA_PATH` in the first cell matches the filename `IMDB Dataset.csv`.
