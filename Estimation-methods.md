This document outlines the estimation methodologies that electricityMap uses to create the most accurate and useful data possible.

## Estimation models

* [**Real-Time Estimations**](https://github.com/electricitymaps/electricitymaps-contrib/wiki/Real%E2%80%90Time-Estimations) is a hierarchal estimation model that uses external forecasts then internal forecasts, and lastly falls back to Time Slicer Average if both the external and internal forecasts are unavailable. Limited to solar and wind forecasts for now.
* [**Time Slicer Average**](https://github.com/electricitymap/electricitymap-contrib/wiki/Time-Slicer-Average) is used for filling holes where data is missing from the provider.
* [**Construct Breakdown**](https://github.com/electricitymap/electricitymap-contrib/wiki/Construct-Breakdown) is used to construct production breakdown for zones where real-time, hourly data is unavailable.
* [**Reconstruct Breakdown**](https://github.com/electricitymap/electricitymap-contrib/wiki/Reconstruct-Breakdown) is used to re-construct production breakdown for zones where the real-time hourly data we obtain from public sources is either too unreliable or incomplete to be integrated as is into electricityMap.
* Zone specific models:
  * [**AE & OM & QA**](https://github.com/electricitymaps/electricitymaps-contrib/wiki/AE,-OM-and-QA-estimation-models): United Arab Emirates, Oman, Qatar
  * [**CH**](https://github.com/electricitymap/electricitymap-contrib/wiki/CH-Estimation-Model): Switzerland
  * [**IE & GB-NIR**](https://github.com/electricitymap/electricitymap-contrib/wiki/IE-and-GB-NIR-estimation-model): Ireland and Northern Ireland
  * [**IN**](https://github.com/electricitymaps/electricitymaps-contrib/wiki/IN-estimation-model): India
  * [**JP**](https://github.com/electricitymaps/electricitymaps-contrib/wiki/JP-estimation-model): Japan
  * [**NL**](https://github.com/electricitymap/electricitymap-contrib/wiki/NL-Estimation-Model): The Netherlands




## Estimated zones

For now, only specific zones are estimated, but we are constantly working on expanding the list 🌍
