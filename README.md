# Austin House Price Prediction Model
## 📘 Project Overview
This project explores feature engineering’s power in predictive modeling, demonstrating that improving input variables can often yield better accuracy than switching to more complex algorithms. Using data scraped from Zillow for over 13,000 Austin homes, I built a predictive model to estimate house prices while addressing data quality issues introduced by automated web scraping. Through thoughtful feature creation, including geographic proximity, temporal inflation, and text-based property descriptions, this model captures both the tangible and emotional attributes influencing Austin’s dynamic housing market.

## 🧠 Technologies Used

- Python – data analysis and modeling environment

- Pandas / NumPy – data manipulation and transformation

- Matplotlib / Seaborn – visualization and feature insights

- Scikit-learn – data preprocessing and evaluation

- XGBoost – final predictive modeling

- Geospatial Analysis (Haversine) – distance-based features

- Regex / Text Mining – keyword detection from property descriptions

## Task 1: Data Cleaning and Preparation

- Question: How can we remove noise and ensure modeling consistency from scraped Zillow data?
- Approach:
    - Loaded austinhouses.csv, removed duplicates and missing values.
    - Dropped outlier properties with prices above $1.5 million to prevent skew.
    - Eliminated irrelevant fields such as addresses, home type, and zip code.

- Insight: Cleaning ensured data reliability and helped the model generalize by focusing on the 99% of homes representing the true Austin market.

## Task 2: Feature Engineering
1. Age of House
- Calculated property age (latest_saleyear − yearBuilt) to capture depreciation and modernization effects.
2. Contain Keyword
- Used text mining on property descriptions to flag listings mentioning luxury or location-based terms (e.g., “lake”, “modern”, “tarrytown”).
→ Binary variable contain_keyword created using regex search for 19 curated keywords.
3. Geographic Proximity
- Applied the Haversine formula to compute distances from: Downtown Austin & Lake Austin
- These distances proxy commute desirability and scenic value.
4. Inflation Adjustment
- Merged the Federal Housing Price Index (ATNHPIUS12420Q) with property sale quarters to adjust for price changes over time.
5. Categorical Dummies
- Converted categorical fields (hasGarage, hasSpa, etc.) into dummy variables while avoiding multicollinearity.

Insight: This step added four major new dimensions: time, geography, design, and amenities, resulting in a far richer feature space for modeling.

## Task 3: Model Training and Evaluation
- Question: Which model best predicts housing prices using engineered features?

- Approach:
    - Defined predictors X and target y = latestPrice.
    - Split data (80/20) into train/test sets.
    - Trained XGBoost Regressor with 200 estimators, max_depth = 3, learning_rate = 0.1 (these parameters were tuned using cross-validation)
    - Evaluated performance using Root Mean Squared Error (RMSE).

Insight: The model’s Root Mean Squared Error (RMSE) of 118.90 means that, on average, its predicted home prices differ from the actual sale prices by about $118,900 (since the price unit in the dataset is thousands of dollars). In other words, the model’s typical prediction is within roughly $120K of the true selling price. Given the wide range of Austin home prices, this level of error indicates solid predictive performance and that the engineered features effectively capture most of the price variability, though there is still room to improve by refining location granularity or incorporating more economic variables.

## Task 4: Feature Importance Analysis
- Question: Which engineered features most strongly affect price predictions?
- Approach: Extracted XGBoost feature importances and visualized the top 15 contributors using Seaborn.
- Top Predictors:
    - Living Area (sq ft)
    - Lot Size (sq ft)
    - Distance to Downtown
    - Distance to Lake Austin
    - Average School Rating

- Insight: The model revealed that location and perceived luxury cues (keywords and amenities) significantly influence price, aligning with real-world market behavior.

## Task 5: Retraining Final Model on Full Dataset

After evaluating RMSE, the final XGBoost model was retrained on all available data to maximize predictive power for deployment.

## 🧩 Lessons Learned

- Feature quality > model complexity: smart engineering boosted accuracy more than algorithm tuning.
- Integrating domain knowledge (e.g., location & market trends) created interpretable, impactful variables.
- Combining structured and unstructured data (numeric + text) captured holistic property value.
- The workflow is fully scalable to other housing markets with similar Zillow-type data.
