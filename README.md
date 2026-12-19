# Can Weather Predict Crop Yields? 
By: Kevin Singh and Derick Luo

## 1. Introduction

**OverView:** This project focuses on combining data about county-level crop yields from the USDA (United States Department of Agriculture) with data about county-level monthly weather from the NOAA (National Oceanic and Atmospheric Administration) and asks whether knowing about the weather can improve yield predictions. 

**Predictive Task:** For 2018-2025, given a county, crop, and year, predict the yield (in terms of log to normalize and scale). To see if weather is useful, compare a model that uses it against a baseline that knows everything except it. So in our models, y is going to be yield, and we vary X to determine whether we can find significance in weather.

**Potential Real-Life Uses:** If we determine that weather significantly impacts crop yields, we can identify which types of weather farmers should look for and provide planning solutions for specific crop groups to ensure the food supply isn't disrupted by certain weather conditions. 

**Summary of Findings** 
- After taking into account long-term trends, corn tends to do worse in Julys that are hotter. August PDSI (Palmer Drought Severity Index, where higher means wetter) was the strongest single-month correlation with corn (with a 0.21) and soybeans (with a 0.28).
- LightGBM performed best on the test years, showing a MAPE (mean absolute percentage error) of 18.1%, in comparison to the 19.4% for the no-weather baseline.
- Weather is a helpful tool, but the improvement is moderate as most of a county's yield seems to already be explained by its typical productivity and trend.

## 2. Data Description

**Sources**
- **USDA NASS Quick Stats API:** county-level survey yields for 17 crops (corn
  for grain, soybeans, winter/spring/durum wheat, cotton, sorghum, barley, oats,
  rice, peanuts, sunflower, canola, alfalfa hay, corn silage, sugarbeets and
  potatoes). Each crop also has its own unit (bushels, pounds, tons or cwt per acre).
- **NOAA nClimDiv (county level):** monthly precipitation, temperature (average, maximum, and minimum), and PDSI

**Cleaning and Merging**
- Built a 5-digit county FIPS code to properly identify each county as using two different datasets and dropped NASS's "other (combined) counties" rows (county code 998)
- Converted yields to numbers. Withheld values such as `(D)` became missing and
  were dropped. Duplicates were removed.
- Converted NOAA's alphabetical state codes to FIPS codes and masked its negative missing-data codes
- Add the previous year's September-December weather for each county-year because winter wheat is planted a year before harvest
- Joined yields to weather on county and year, keeping rows with both

**Resulting Dataset:** 17 crops across 2,977 counties from 1910 to 2025. The number of counties reporitng each year varies, specifically toward the end, so some patterns (like the 2024 winter wheat spike) are difficult to interpret. For modeling, we used 1980 onward and dropped 1,254 zero yields (log of 0 is undefined). 

**Exploratory Findings**
- Yields rise over time and some counties are consistently more productive. To account for this, we defined a "yield anomaly," which is just yield divided by the crop-year median divided by the county's average of that ratio minus 1. So a value of 0.10 would mean 10% above normal.
- Weather was measured against its respective county's average. This way the plots and correlations can reflect unusual weather rather than climate differences between places.

## 3. Models and Methods 

**Train / Validation / Test Split**

| Years | Use |
| --- | ---| 
| 1980-2012 | Fit baseline, calculate normal weather, train models | 
| 2013-2017 | Early stopping for LightGBM and ensemble weights | 
| 2018-2025 | Final comparison of predictions with actual yields | 

Splitting by year forces the models to be tested on years that they've never seen.

**Baseline (no weather):** A straight-line trend through each crop's median log yield per year plus each county's average offset from that trend. The models predict the remaining difference "y," which is log yield minus the baseline.

**Features:** Each monthly weather variable minus the county's average (from 1980-2012), with missing differences set to 0 (for normal weather). Crop and state are also included, but as categorical inputs. 

**Models**
We decided to use a variety of models in order to see if the data might be better suited to a particular learning method. These include models for which we tuned the parameters, as well as pre-tuned models from Hugging Face. They are below:

- **Ridge Regression:** one model per crop, using weather variables and their squares so relationships can curve. Variables are standardized and "RidgeCV" picks the penalty from 12 values.
- **LightGBM:** one gradient-boosted tree model for all crops, with 3,000 trees and early stopped after 100 rounds without any improvement in validation.
- **TabPFN v2:** a pretrained model that's already been given 4,000 training examples, using the 40 weather features LightGBM ranked highest plus crop and state
- **Ensemble:** a weighted average of the three models above. Non-negative least squares on the validation years chose the weights, and then it was normalized to sum to one.

**Evaluation Metrics:** R^2 on the anomaly and on log yield, RMSE on log yield, and MAPE on actual yield after converting back with "np.exp".

## 4. Results and Interpretation 

**Ensemble Weights:** The validation years gave approximately 17% of the weight to Ridge and 83% to LightGBM. TabPFN received zero weight, so it only appears in its individual score. 

**Test Performance (2018-2025)**

| Model | MAPE | Log RMSE | Anomaly R^2 | Log Yield R^2 |
|---|---|---|---|---|
| Baseline (no weather) | 19.4% | 0.246 | -0.037 | 0.965 | 
| Ridge | 20.2% | 0.249 | -0.066 | 0.964 |
| LightGBM | 18.1% | 0.229 | 0.098 | 0.969 |
| TabPFN | 18.8% | 0.238 | 0.022 | 0.967 | 
| Ensemble | 18.2% | 0.229 | 0.095 | 0.969 | 

**Interpretation**
- LightGBM improved on baseline by about 1.3 percentage points for MAPE. Weather carries real signal, but it only explains a small share of what is left once county productivity and trend have been accounted for.
- The ensemble didn't beat LightGBM alone, which is expected as one model receives most of the weight
- Ridge doing worse than the baseline suggests that for per-crop linear models with squared terms, they overfit or miss the interactions between months, crops, and regions that tree models do accurately capture.
- Results by crop cover 16 of the 17 crops (only 16 have observations in test years).
- LightGBM relied most on crop and state, which account for nearly 38% of the gain among the top 15 features. Among weather variables, "July maximum temperature" (about 17%) was the most important, followed by "July PDSI" (about 10%) "August PDSI" (about 7%), and "August maximum temperature" (about 6%). This fits the exploratory analysis which is that summer heat and drought conditions during peak growing season is what matters most. 

## 5. Conclusion and Next Steps

**Summary:** We built a county-level dataset that connected crop yields with weather for 17 crops. We adjusted yields for trend and county differences, compared Ridge, LightGBM, TabPFN, and an ensemble against the baseline (no weather). LightGBM performed best. It reduced test error from 19.4% to 18.1% MAPE, showing that weather moderately improves predictions. 

**Possible Next Steps**
- Add more predictors (soil quality, planting dates, fertilizer use) as weather alone explain very little of the remaining error.
- Fit separate models for major crops or tune models by region.
- Address change number of reporting counties over time by checking whether results hold on counties that report every year.

## Reproducing This Work

1. Install: "pandas", "numpy", "requests", "beautifulsoup4", "python-dotenv", "pyarrow", "matplotlib", "seaborn", "scikit-learn", "scipy", "lightgbm", "tabpfn".
2. Put your USDA key in ".env" as "NASS_API_KEY="
3. Run "project.ipynb" from the "Final" folder.
4. To recompute TabPFN predictions, delete "data/processed/tabpfn_predictions.parquet" and run with TabPFN installed 

