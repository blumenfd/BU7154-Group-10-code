# BU7154 Group 10: Predictors of Airbnb booking success (Copenhagen & Edinburgh)

## Data
Inside Airbnb (https://insideairbnb.com/get-the-data/), downloaded 7 October 2026.
- Copenhagen: listings.csv.gz and reviews.csv.gz (saved as listings_Copenhagen.csv / Reviews_Copenhagen.csv)
- Edinburgh: listings.csv.gz and reviews.csv.gz (saved as listings_Edinburgh.csv / reviews_Edinburgh.csv)
Data files are not included in this repository because of their size.

## How to run (in this order)
1. explore_and_clean.py: cleans Copenhagen data, saves copenhagen_analysis_dataset.csv
2. explore_and_clean_edinburgh.py: cleans Edinburgh data, saves edinburgh_analysis_dataset.csv
3. model_reviews.py: fits logit, Poisson and Negative Binomial models; results in model_results/

## Requirements
Python 3, pandas, numpy, matplotlib, statsmodels, scipy, vaderSentiment
