# App Review Mining & Sentiment Analysis

## Project Overview
This project applies natural language processing (NLP) and machine learning techniques to analyze mobile app reviews with the goal of supporting software requirements engineering and product improvement decisions. It extracts, preprocesses, and analyzes user reviews to identify sentiment trends, recurring topics, and feature-related feedback, simulating how user feedback can be leveraged in real-world product development.

## Problem Statement
User reviews contain valuable insights about product usability, performance issues, and feature requests. However, this information is often unstructured and difficult to analyze at scale.This project addresses the challenge of:
* Understanding user sentiment beyond star ratings
* Identifying recurring themes and topics in user feedback
* Translating qualitative reviews into data-driven insights for product teams

## Methodology
### Data Preparation
* Loaded and structured user review data from CSV format
* Focused on review text and associated ratings
* Cleaned and standardized text for downstream analysis
### Text Preprocessing
* Implemented an NLP preprocessing pipeline including:
* Removal of punctuation, special characters, and emojis
* Lowercasing and whitespace normalization
* Stopword removal
* Lemmatization for word normalization
This ensured consistent and high-quality textual inputs for modeling.

### Sentiment Analysis
* Applied and compared multiple sentiment analysis approaches:
* TextBlob polarity scoring
* VADER sentiment analysis
* LLM-based sentiment interpretation
Sentiment outputs were compared against user ratings to uncover mismatches between numeric scores and textual emotion.

### Topic Modeling
* Applied Latent Dirichlet Allocation (LDA) to extract dominant topics from reviews
* Identified recurring themes related to usability, performance, and features
* Mapped reviews to dominant topics to highlight high-impact feedback areas

### Prompt Engineering for Product Insights
* Designed and iteratively refined structured prompts to extract actionable insights from a large language model
* Simulated stakeholder-style analysis to identify potential feature improvements and usability enhancements
* Evaluated LLM-generated insights alongside topic modeling results to validate relevance and consistency
* Demonstrated how prompt engineering can complement traditional NLP techniques in product and requirements analysis

## Tools & Technologies
* Python
* Pandas, NumPy
* NLTK, TextBlob, VADER
* Gensim (LDA Topic Modeling)
* Large Language Models (LLMs)
* Prompt Enginnering

