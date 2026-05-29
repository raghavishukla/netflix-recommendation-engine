# Netflix Recommendation Engine

## Overview
Built a hybrid recommendation engine on 9.8M MovieLens ratings 
combining content-based and collaborative filtering to deliver 
personalised movie recommendations across 27,278 titles.

## Tools & Libraries
Python, Pandas, NumPy, Scikit-learn, Scikit-surprise, Matplotlib, Seaborn

## Dataset
- 27,278 movies, 9.8M ratings from 138K users
- Source: Kaggle — MovieLens 20M Dataset
- Sampled 1M ratings for training

## Three Approaches Built

### 1. Content-Based Filtering
- TF-IDF vectorisation on movie genres
- Cosine similarity between all 27K movies
- Works for new users with no rating history

### 2. Collaborative Filtering (SVD)
- Singular Value Decomposition on user-movie matrix
- Learns hidden taste dimensions from rating patterns
- RMSE: 0.9093 | MAE: 0.7032

### 3. Hybrid Recommender
- Combines content-based + collaborative filtering
- Seed movie finds similar content
- SVD ranks results by predicted user rating
- Powers "Because you watched X" feature

## Model Performance
| Metric | Score | Netflix Winner |
|--------|-------|---------------|
| RMSE   | 0.9093 | 0.8567       |
| MAE    | 0.7032 | —            |

## Key Visuals
![Evaluation](images/actual_vs_predicted.png)
![Distribution](images/rating_distribution_top_movies.png)

## Business Recommendations
- Use content-based for new users (cold start problem)
- Use collaborative for users with 20+ ratings
- Use hybrid for "Because you watched X" feature
- Retrain SVD monthly as new ratings come in