# County Crop Yield Prediction from Weather

## Project summary

Build a regression model that predicts a US county's crop yield for a given year from that year's weather. The project joins two free government datasets: USDA county-level harvest records and NOAA county-level monthly weather.

The model answers a simple question:

> Given the weather a county experienced this growing season, how much of each major crop did it likely produce per acre?

It also explains which weather conditions matter most, for example how much a hot, dry July reduces corn yield.

## Why this matters

Weather is the largest year-to-year driver of crop yields. Droughts and heat waves, such as the 2012 Midwest drought, can cut yields sharply across entire regions. Understanding how weather maps to yield helps with:

- Forecasting harvests before the season ends
- Estimating the impact of droughts and heat waves
- Understanding how crops may respond to a warming climate
- Informing crop insurance, commodity markets, and food-supply planning

## Data

### 1. USDA NASS Quick Stats (target: crop yield)

[NASS Quick Stats](https://quickstats.nass.usda.gov/) is the US Department of Agriculture's public database of agricultural statistics. It is built from surveys of farmers.

- **Unit:** one county, one crop, one year
- **Target:** yield (corn and soybeans in bushels per acre)
- **Coverage:** thousands of counties, decades of history
- **Access:** free; the API requires a free key, and the web tool allows CSV downloads

Example row:

| County | State | FIPS | Year | Crop | Yield (bu/acre) |
| ------ | ----- | ---- | ---- | ---- | --------------- |
| Story  | IA    | 19169 | 2019 | Corn | 190            |

### 2. NOAA nClimDiv / nClimGrid county data (features: weather)

NOAA's National Centers for Environmental Information publishes monthly climate values averaged over each US county, going back to 1895.

- **Variables:** precipitation, average/maximum/minimum temperature, and drought indices such as the Palmer Drought Severity Index
- **Unit:** one county, one month
- **Access:** free, no key required

### How the two are joined

Both datasets identify counties by **FIPS code**. The join key is `(FIPS, year)`. Monthly weather is reshaped to one row per county-year, with one column per month and variable, for example `precip_jul` and `tmax_jul`.

Resulting modeling table:

| FIPS | Year | Crop | precip_jun | precip_jul | tmax_jul | pdsi_jul | ... | Yield |
| ---- | ---- | ---- | ---------- | ---------- | -------- | -------- | --- | ----- |

## Scope

The project uses the full available scope from the start:

- **Crops:** all major field crops with county yield estimates, including corn for grain, soybeans, winter wheat, spring wheat, cotton, sorghum, and others with enough coverage
- **Region:** the entire contiguous United States (every county with reported yields)
- **Years:** the full overlapping history of NASS county yields and NOAA county weather
- **Weather window:** crop-specific growing seasons (for example April–September for corn and soybeans, roughly October–June for winter wheat, which is planted in fall and harvested the next summer)

### What full scope adds

- **Crop-specific seasons:** each crop needs its own weather window, so features must be built per crop rather than shared.
- **One model or many:** either train one model per crop, or train a single model with crop as a feature. Comparing the two is part of the project.
- **Regional diversity:** response to weather differs sharply between, for example, rain-fed Iowa corn, irrigated Nebraska corn, and Texas cotton. State or region features, and per-region error reporting, become essential.
- **Uneven coverage:** some crops and regions have far fewer county-years than corn in the Midwest. Results for thinly covered crops should carry wider uncertainty.
- **Data volume:** the joined table will be large (likely hundreds of thousands of county-crop-years), so downloads should be scripted and cached, not done by hand.

## Features

- Monthly precipitation over the crop's growing season
- Monthly mean and maximum temperature over the crop's growing season
- Monthly drought index over the crop's growing season
- Crop type (if using a single combined model)
- Engineered features (optional):
  - Total growing-season precipitation
  - Mean July–August maximum temperature (kernel-filling period)
  - Squared temperature or precipitation terms, since both too little and too much can hurt yield
- County identifier or state, to capture persistent differences in soil and management
- Year, to capture the long-run technology trend

## Important data-quality issues

- **Technology trend:** yields rise over time because of better seeds, fertilizer, and equipment. Without accounting for this, the model may mistake later years' technology gains for good weather. Options: include year as a feature, or predict the deviation from each county's trend instead of raw yield.
- **Missing counties:** NASS withholds county estimates when too few farms respond, and some recent years may have reduced county reporting. Coverage should be checked after download.
- **County-average weather:** NOAA's county values average over the whole county, including towns and forest, not only cropland. This is acceptable for this project but should be stated as a limitation.
- **Irrigation:** irrigated counties, common in parts of Nebraska and Kansas, respond less to rainfall. Consider separating irrigated and non-irrigated yield, or noting it as a limitation.
- **Unit consistency:** confirm that all yields use the same unit and statistic (for example `YIELD, MEASURED IN BU / ACRE` for `CORN, GRAIN`).

## Modeling plan

1. **Baseline:** predict each county's yield from its own linear trend over time, with no weather. The weather model must beat this to show value.
2. **Linear regression:** trend plus weather features, for interpretability.
3. **Tree-based models:** random forest and gradient boosting (for example XGBoost or LightGBM) to capture nonlinear effects such as heat thresholds.
4. **Interpretation:** feature importance and SHAP values, plus partial-dependence plots showing how yield responds to July temperature and precipitation.

## Evaluation

- **Split by year, not by row.** Train on earlier years and test on later years, or hold out entire years. A random row split leaks information because neighboring counties share the same weather in the same year.
- **Metrics:** RMSE and MAE in bushels per acre, and R².
- **Stress test:** check performance specifically in extreme years such as 2012 (drought), where the model matters most.
- **Break down errors** by crop and by region, so strong results for Midwest corn do not hide weak results elsewhere.
- **Compare units fairly:** crops use different yield units (bushels per acre for grains, pounds per acre for cotton), so compare across crops using percentage error or deviation from trend, not raw RMSE.

## Questions the project can answer

- How well does growing-season weather predict county corn yield?
- Which months and weather variables matter most?
- At what July temperature do yields begin to fall sharply?
- How much yield was lost in drought years compared with what the trend predicted?
- Do some states or regions respond to weather more strongly than others?
- Which crops are most and least sensitive to weather?
- Does one combined model across all crops beat separate per-crop models?

## Limitations

- County-level data averages over many farms; it cannot predict a single field's yield.
- The model captures historical relationships and may not hold under weather outside the historical range.
- Weather explains year-to-year variation, but soil, management, pests, and prices also matter and are only partly captured by the county identifier and trend.
- The project estimates association between weather and yield. It is not a full crop-growth simulation.

## Sources

- [USDA NASS Quick Stats](https://quickstats.nass.usda.gov/)
- [USDA NASS Quick Stats API](https://quickstats.nass.usda.gov/api)
- [NOAA NCEI Climate at a Glance: County data](https://www.ncei.noaa.gov/access/monitoring/climate-at-a-glance/county/)
- [NOAA nClimGrid / nClimDiv](https://www.ncei.noaa.gov/products/land-based-station/nclimgrid-monthly)
