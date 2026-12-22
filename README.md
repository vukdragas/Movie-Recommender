# Movie-Recommender

## Objective
Recommend movies based on user preferences and previous ratings.

## Dataset
[MovieLens latest-small](https://grouplens.org/datasets/movielens/) by GroupLens: 100,836 ratings (0.5 to 5) from 610 users on 9,724 movies. The notebook loads it from a GitHub mirror.

## Methods
- Bias baseline (global mean, user bias, movie bias)
- Collaborative filtering with KNN, user-based and item-based
- Truncated Singular Value Decomposition (SVD)
- Matrix factorization with alternating least squares (ALS)

Each user's ratings are split at random into 80% train, 10% validation and 10% test. Settings are chosen on validation, then models are refitted on train plus validation and tested.

## Results
| Model | RMSE | MAE |
|---|---|---|
| KNN item-based | 0.847 | 0.645 |
| Matrix factorization | 0.851 | 0.648 |
| Truncated SVD | 0.858 | 0.656 |
| Bias baseline | 0.868 | 0.665 |
| KNN user-based | 0.879 | 0.667 |
| Global mean | 1.042 | 0.826 |

## Experiment: movie similarity vs user similarity
Item-based KNN had a lower RMSE than user-based KNN in every movie popularity group. Across 30 sampled users, their top-10 lists shared only 2.7 movies on average.

## How to run
Requirements: Python 3, `numpy pandas matplotlib scipy`.

    pip install numpy pandas matplotlib scipy jupyter
    jupyter notebook movie_recommender.ipynb

Run all cells (an internet connection is needed). To get your own recommendations, edit `my_ratings` in section 7.

## Limitations
One random split that ignores rating time, and no ranking metric such as precision@k.
