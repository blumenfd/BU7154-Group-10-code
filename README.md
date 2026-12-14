# BU7154 Group 10: What predicts successful Airbnb bookings?

**Module:** BU7154 Foundations of Business Analytics
**Group:** 10
**Cities:** Copenhagen and Edinburgh

This repository contains the code for our group project report. Following Biswas et al. (2020) and
Sengupta et al. (2021), we use the number of guest reviews a listing receives as a proxy for successful
bookings, and test which host, listing and guest features predict it, using Poisson, Negative Binomial,
log-linear (OLS) and hurdle models. The third notebook compares the two cities in a pooled model with
city interactions.

## Notebooks (run in this order, in Google Colab)

| File | What it does |
|---|---|
| `BU7154_Group10_code_1_Copenhagen.ipynb` | Copenhagen: loads and checks the data, aggregates reviews to listings, builds the variables (including text-mining and sentiment features), fits Model A (Poisson vs Negative Binomial), Model A+ (with text variables), Model B (reviewed listings, guest-side variables), an OLS robustness check and a hurdle model |
| `BU7154_Group10_code_2_Edinburgh.ipynb` | The same steps for Edinburgh |
| `BU7154_Group10_code_3_Copenhagen_vs_Edinburgh.ipynb` | Stacks both cities' model data and compares them: Model A per city, a pooled model with city × predictor interactions, robustness checks, and a comparison table against Sengupta et al. (2021) |

Notebooks 1 and 2 must be run before notebook 3, which reads the `Copenhagen_*` and `Edinburgh_*`
files they save. All saved outputs (tables and charts) are visible in the notebooks without running them.

## Data

Source: Inside Airbnb, detailed `listings.csv.gz` and `reviews.csv.gz` for each city
(https://insideairbnb.com/get-the-data/). Field definitions follow the Inside Airbnb Data Dictionary.

| | Copenhagen | Edinburgh |
|---|---|---|
| Inside Airbnb snapshot date | 2026-09-17 | 2026-09-17 |
| Download date | 2026-10-17 | 2026-10-17 |
| Listings (raw) | 22,845 | 6,342 |
| Reviews (raw) | 495,775 | 714,112 |
| Listings after sampling, aggregation and join | 22,845 | 6,342 |
| Listings with zero reviews | 2,245 | 423 |

Both cities are within the brief's 5,000 to 50,000 listing range, so no sampling was needed.

**The data files are not included in this repository** because of their size (the review files are
60 to 85 MB compressed). To reproduce the results, download the files from Inside Airbnb. Inside Airbnb
replaces each city's files every quarter, so a later download will give slightly different numbers.

## How to run

1. Create a folder `Airbnb_Project` in your Google Drive (`MyDrive/Airbnb_Project/`).
2. Put the data files in it, named as the notebooks expect:
   - Copenhagen: `listings.csv.gz` and `reviews.csv.gz`
   - Edinburgh: `listings_edinburgh.csv.gz` and `reviews_edinburgh.csv.gz`
3. Open each notebook in Google Colab and run all cells in order (notebook 1, then 2, then 3).
   The first code cell mounts Google Drive; approve access when asked. All intermediate files and
   results are saved to the same Drive folder, with the city name as a prefix.

The notebooks are written for Google Colab (they use `google.colab` to mount Drive). Libraries are
listed in `requirements.txt`; the extra ones are installed inside the notebooks with `!pip install`.

## Reading the hurdle model in Cell 20

The first stage estimates whether a listing has at least one review. For binary predictors,
`AME_pp` is the average predicted probability difference in percentage points when the indicator
changes from 0 to 1. Continuous predictors use average derivatives.

| Indicator | Copenhagen (pp) | Edinburgh (pp) |
|---|---:|---:|
| Superhost | +8.98 | +5.66 |
| Entire home versus other room types | +2.58 | +3.12 |

These are adjusted associations. The second stage models review counts among listings with at least one review.

## Note on the random seed

The settings cell sets a seed from the group number: `SEED = "BU7154G10"`. The seed is only used
(a) to draw a random sample of listings when a city has more than 50,000 (neither city does, so all listings
are used), (b) to choose comments for translation (switched off, `RUN_TRANSLATION = False`), and (c) to pick
five example comments to print. The comparison notebook does not use the seed.

## References

Biswas, B., Sengupta, P. and Chatterjee, D. (2020) 'Examining the determinants of the count of customer
reviews in peer-to-peer home-sharing platforms using clustering and count regression techniques',
*Decision Support Systems*, 135, 113324.

Sengupta, P., Biswas, B., Kumar, A., Shankar, R. and Gupta, S. (2021) 'Examining the predictors of successful
Airbnb bookings with Hurdle models: Evidence from Europe, Australia, USA and Asia-Pacific cities',
*Journal of Business Research*, 137, pp. 538–554.

Inside Airbnb (2026) *Get the Data*. Available at: https://insideairbnb.com/get-the-data/
