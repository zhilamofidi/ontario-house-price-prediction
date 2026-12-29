# Ontario House Price Prediction Analysis

A location-based study of Ontario property listing prices using exploratory data analysis and machine learning.

## Business Question

**How much information does location provide about Ontario property prices, and is location information alone sufficient to make useful property price predictions?**

## Dataset and Preparation

The supplied dataset, [Ontario_properties.csv](data/Ontario_properties.csv), contains 25,351 property listings with an address, area name, asking price, latitude and longitude. Prices are in Canadian dollars (CAD).

| Preparation step | Listings remaining |
|---|---:|
| Original dataset | 25,351 |
| Remove missing area names | 24,868 |
| Remove zero or negative prices | 24,715 |
| Filter coordinates using approximate Ontario bounds | 24,692 |
| Remove exact duplicate records | 23,785 |
| Exclude listings priced below $10,000 | **23,126** |

The final dataset covers 1,101 area names. The median listing price was $385,000 and the mean was $582,356. The $10,000 threshold was used to reduce the influence of implausibly low prices. High-priced listings were retained after review.

## Exploratory Analysis

![Average listing prices in the ten most represented areas](ontario_area_prices.png)

Among the ten area names with the most listings, Oakville and Midtown Toronto had higher average prices than the other areas shown. The number of listings varies by area, and the average can be influenced by a small number of high-priced properties. These are descriptive comparisons, not estimates of the effect of location alone.

Price had a weak linear correlation with latitude (−0.069) and almost no linear correlation with longitude (−0.002). This does not rule out more complex geographic relationships.

## Modeling Approach

- Target: property listing price.
- Predictors: area name, latitude and longitude.
- 80/20 train-test split (random state 42): 18,500 training listings and 4,626 test listings.
- One-hot encoding of area names, fitted on the training data only.
- Linear Regression, Random Forest Regression and Gradient Boosting Regression were evaluated using the same test set.

## Model Results

| Model | MAE (CAD) | RMSE (CAD) | R² | Median Absolute Error (CAD) |
|---|---:|---:|---:|---:|
| Linear Regression | $348,238 | $783,445 | 0.121 | $190,658 |
| Random Forest | **$292,680** | $778,651 | 0.131 | **$109,680** |
| Gradient Boosting | $352,719 | **$773,321** | **0.143** | $224,465 |

![Comparison of model test prediction errors and R-squared](ontario_model_comparison.png)

Random Forest had the lowest mean and median absolute errors. About half of its test predictions were within $109,680 of the observed asking price. Gradient Boosting had the lowest RMSE and the highest R², explaining approximately 14.3% of the variation in test listing prices relative to the test-set mean. The low R² values across all three models show the limitations of using location alone.

## Conclusion and Limitations

Location provides useful information about geographic differences in listing prices, but the models are not accurate enough for individual property valuation. Property type, floor area, bedrooms, bathrooms, condition and listing date would be useful variables to test in future models.

The dataset contains asking prices rather than confirmed sale prices. Geographic bounds provide an approximate coordinate check, not exact provincial boundary validation. The random holdout does not establish performance on future listings or entirely unseen geographic areas. Results describe the supplied dataset, not current Ontario market prices.

## Tools

Python · pandas · NumPy · Matplotlib · Seaborn · Plotly · scikit-learn

## Project Files

- [Original analysis notebook](notebooks/Ontario_House_Price_Prediction_Analysis%20.ipynb)
- [Property dataset](data/Ontario_properties.csv)

To rerun the notebook from its folder, change the CSV-loading path to `../data/Ontario_properties.csv`. The saved interactive Plotly output was removed to reduce notebook size; its plotting code remains available.

*December 2026 portfolio update: AI assistance was used to verify the cleaning counts, prepare the two summary charts, and review the project documentation. The original analysis code and saved numerical results were preserved.*
