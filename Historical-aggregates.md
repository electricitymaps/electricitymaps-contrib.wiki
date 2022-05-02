This document outlines the methodology that electricityMap uses to generate, based on hourly data, aggregates for daily, weekly, monthly or yearly data. The aggregates cover all fields provided at an hourly level by electricityMap, e.g., carbon intensity, production and consumption breakdowns, imports and exports, and percentage of carbon-free and renewable electricity.

## Temporal averaging

<img width="641" alt="image (2)" src="https://user-images.githubusercontent.com/32778266/166238887-7294ea52-46f4-4a74-b13d-29ebc9939d40.png">

**Figure 1:** Graph detailing the hierarchy of aggregates

The different aggregates are generated according to a temporal hierarchy. Daily aggregates are generated from hourly values, weekly aggregates are generated from daily aggregates and so on. A threshold is set to ensure that the values used to generate the aggregate for the temporal granularity above are representative. For example, it is required to have at most 34% missing hourly values to generate a daily aggregate. 

| Aggregation   | Max missing threshold (%) |
|---------------|---------------------------|
| hourly->daily | 34                        |
| ...           | ...                       |

**Table 1:** Missing thresholds allowed for aggregations

Aggregates that don't respective their set threshold are reported as missing data. 
Nevertheless, in order to keep any aggregates as faithful to the hourly data as possible, aggregates that don't respect their given threshold will be considered in the computation of the higher level aggregates.


***
 
_Example_:

Let's image that for a zone we have the following values for a given week. The 1st and 3rd days have full data, the 2nd day only has one hour of data, and all the rest is just missing.

| Datetime            | Value | Respects threshold |
|---------------------|-------|--------------------|
| 2022-01-01 00:00:00 | 100   | -                  |
| 2022-01-01 01:00:00 | 200   | -                  |
| ...                 | ...   | ...                |
| 2022-01-01 23:00:00 | 125   | -                  |
| 2022-01-02 03:00:00 | 175   | -                  |
| 2022-01-03 00:00:00 | 75    | -                  |
| 2022-01-03 01:00:00 | 100   | -                  |
| ...                 | ..    | ...                |
| 2022-01-03 23:00:00 | 100   | -                  |

We would then be able to generate the following daily aggregates. Only the 1st and 3rd day would respect the missing values threshold.

| Datetime   | Value | Respects threshold |
|------------|-------|--------------------|
| 2022-01-01 | 122   | True               |
| 2022-01-02 | 175   | False              |
| 2022-01-03 | 103   | True               |

Finally, when computing the weekly averages ...

TODO: 

Figure out
- Should we weight by the number of points used in each lower aggregate
- What to do for values that are weighted average?

## Weighted averaging

Some values' aggregation relies on weighting respective contributions based on another variable. For example, the carbon intensity hourly figures for a given zone must be weighted by the hourly total consumption. This is explained by the composite nature of the carbon intensity, which is computed as the ratio of total emissions divided by total consumption.


***


_Example_:

| Datetime            | Carbon Intensity (gCO2eq/kWh) | Total Consumption (MWh) |
|---------------------|-------------------------------|-------------------------|
| 2022-01-01 00:00:00 | 100                           | 100                     |
| 2022-01-01 01:00:00 | 200                           | 150                     |
| 2022-01-01 02:00:00 | 50                            | 200                     |


Then for these three hours, the aggregated carbon intensity would be:

c = ((100 * 100) + (200 * 150) + (50 * 200)) / (100 + 150 + 200)
  = 111.1 gCO2eq/kWh


***


The following provides an overview of all classes of variables whose aggregation requires weighting, with the weights used:

| Class of values                 | Example                                | Weight used           |
|---------------------------------|----------------------------------------|-----------------------|
| carbon_intensity_*_avg          | carbon_intensity_avg                   | total_consumption_avg |
| carbon_intensity_production_avg | carbon_intensity_production_avg        | total_production_avg  |
| power_origin_percent_*_avg      | power_origin_percent_renewable_avg     | total_consumption_avg |
| power_production_percent_*_avg  | power_production_percent_renewable_avg | total_production_avg  |