# Project Descriptions:

# Projects

A collection of data science, machine learning, and artificial intelligence projects focused on building practical, data-driven solutions. These projects explore applications of predictive modeling, natural language processing, generative AI, recommendation systems, financial analytics, and MLOps.

## 1. Foundation Product Matcher
**Technologies:** Python, Pandas, Scikit-learn, Streamlit, JavaScript, JSON

Developed a personalized beauty foundation recommendation system that matches users with foundation products based on skin characteristics and product preferences.

- Curated a dataset of 291 foundation shade entries across 41 brands and 62 product lines, incorporating shade depth, undertone, finish, coverage, skin type suitability, SPF, and pricing.
- Developed a questionnaire-based user profiling system to translate individual preferences into structured product-matching criteria.
- Implemented a rule-based filtering and weighted scoring engine to rank products according to shade compatibility, skin type, finish, and budget.
- Incorporated a machine learning ranking layer with Logistic Regression and XGBoost options to refine recommendations using interaction and preference data.
- Built interactive interfaces using Streamlit and JavaScript to display ranked recommendations, scoring breakdowns, and explanations for individual matches.

**Key Focus:** Recommendation Systems, Feature Engineering, Ranking Algorithms, Machine Learning, Full-Stack Development.

## 2. Cost Analysis Project
**Technologies:** Python, SQL, SQLite, Pandas, Jupyter Notebook

Explored sales and cost analysis using relational database structures and transactional data to investigate business performance.

- Connected to and explored the Chinook sample SQLite database, examining its relational schema and underlying data structures.
- Extracted and loaded invoice, invoice-line, track, and customer records into Pandas DataFrames for analysis.
- Examined transactional data, customer information, and sales-related records to establish a foundation for cost and sales analysis.
- Organized supporting datasets and dashboard resources for further business intelligence and analytical exploration.

**Key Focus:** SQL, Data Analysis, Relational Databases, Data Exploration, Business Analytics.

## 3. GenAI Fraud Detector
**Technologies:** Python, Pandas, NumPy, Scikit-learn, XGBoost, MongoDB, Faker

Developed a synthetic financial transaction simulator and fraud detection experimentation environment to explore suspicious transaction behavior and machine learning approaches to fraud identification.

- Generated synthetic user profiles and financial transaction records using Faker and Python, incorporating attributes such as transaction amounts, timestamps, merchants, devices, and geographic locations.
- Designed synthetic fraud scenarios representing card testing, transaction bursts, geographic anomalies, and automated bot purchases.
- Stored and managed generated user and transaction records in MongoDB Atlas.
- Explored classification approaches using Logistic Regression, Random Forest, and XGBoost.
- Incorporated transaction-level and behavioral features to support the identification of potentially fraudulent activity.

**Key Focus:** Fraud Detection, Synthetic Data Generation, Classification, Anomaly Detection, Feature Engineering, MongoDB.

## 4. GenAI Song Generator
**Technologies:** Python, Pandas, NumPy, Hugging Face Transformers, Sentence Transformers, Scikit-learn, Genius API

Developed a mood-based music recommendation system designed to generate personalized 10-song playlists from a user-provided song.

- Explored music and lyric datasets containing track metadata, genres, lyrics, and audio-related features.
- Integrated the Genius API to retrieve song lyrics for additional text-based analysis.
- Implemented zero-shot classification using Facebook's BART-large-MNLI model to categorize song lyrics into mood and emotional categories.
- Experimented with sentence embeddings using Sentence Transformers to capture semantic similarities between song lyrics.
- Explored K-Means clustering and cosine similarity to identify relationships between songs and their underlying moods.
- Developed the foundation for generating playlists based on the emotional tone and characteristics of an input song.

**Key Focus:** NLP, Generative AI, Semantic Similarity, Recommendation Systems, Embeddings, Unsupervised Learning.

## 5. LGBTQ.AI+
**Technologies:** Python, NLP, BERT, Sentence Transformers, MongoDB, RAG, React, Flask

Developed an AI-powered content analysis and information retrieval platform designed to help LGBTQ+ communities access relevant, trustworthy information and identify potential bias in news content.

- Explored NLP-based approaches to classify and analyze pro- and anti-transgender content.
- Experimented with deep learning and triplet-loss-based classification to distinguish between different content perspectives.
- Developed semantic similarity capabilities using Sentence Transformers and the all-MiniLM-L6-v2 embedding model.
- Explored Retrieval-Augmented Generation (RAG) to retrieve relevant information and provide contextual responses to user queries.
- Incorporated MongoDB for data storage and developed web application components using Flask and React.

**Key Focus:** NLP, Deep Learning, RAG, Semantic Search, Text Classification, Responsible AI.
