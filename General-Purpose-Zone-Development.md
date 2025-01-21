## Model overview
The General Purpose Zone Development (GPZD) model is used where only yearly electricity production data is available in a zone.

The GPZD estimates hourly production for various electricity sources in a zone, using yearly electricity production data and weather information (monthly and hourly). The model aims to provide plausible hourly generation estimates that aligns with the yearly production report for the zone. The model has been trained on zones where hourly and yearly data is available.

For every electricity production mode, GPZD guarantees that calculating the total electricity produced each hour will match the zone's yearly electricity production data.

## GPZD model: A high-level view
![pipeline_GPZD_simplify](https://github.com/user-attachments/assets/ce3abfb1-20c8-4fc8-a2b4-95adece55a08)

## Understanding the GPZD model: Predicting Namibia's hourly electricity production
### Step 1: From yearly to monthly - Capturing seasonality: estimating monthly electricity production from yearly data and weather.
![From yearly to monthly](https://github.com/user-attachments/assets/54789c44-6120-4903-88bc-dfcfb215c315)
This step involves building estimation models that learn the monthly seasonal patterns of each production mode. 

1. Gather the yearly production data for 2021 in Namibia
2. Scale into monthly production data by dividing by 12. 
3. Per production mode, estimate the monthly production data using a **machine learning model** that takes weather features like temperature, relative humidity, precipitation rate, wind speed, solar radiation, and cloud cover. 

The models ensures that the re-aggregated yearly production matches the input data.

### Step 2: From monthly to hourly - Hourly production allocation driven by weather data and monthly total.
![From monthly to hourly](https://github.com/user-attachments/assets/0a378c02-153b-414b-ba52-f22eefc2ba90)
This step will use estimation models that learn the hourly patterns of each production mode, based on weather data. 

4. Reuse the previously estimated monthly production data for December 2021 in Namibia
5. Scale into hourly production data by dividing by the number of hours in the month. (Kept only 7 days for illustration)
6. Per production mode, estimate the hourly production data using a **machine learning model** that takes weather features like temperature, relative humidity, precipitation rate, wind speed, solar radiation, and cloud cover. (Kept only 7 days for illustration)

The model is ensuring that the sum of the hourly production matches the monthly total for each electricity source and zone.

## Sources for the yearly electricity production
* International Energy Agency - [IEA](https://www.iea.org/data-and-statistics/data-tools/energy-statistics-data-browser?country=DENMARK&fuel=Energy%20supply&indicator=ElecGenByFuel)
* Ember - [EMBER](https://ember-energy.org/data/electricity-data-explorer/)
* International Renewable Energy Agency - [IRENA](https://pxweb.irena.org/pxweb/en/IRENASTAT/IRENASTAT__Power%20Capacity%20and%20Generation/Country_ELECSTAT_2024_H2.px/)
* Canada Energy Regulator - [CER](https://apps2.cer-rec.gc.ca/energy-future/?page=electricity&mainSelection=electricityGeneration&yearId=2023&sector=&unit=gigawattHours&view=region&baseYear=&compareYear=&noCompare=&priceSource=&scenarios=Global%20Net-zero&provinces=ALL&provinceOrder=YT,SK,QC,PE,ON,NU,NT,NS,NL,NB,MB,BC,AB&sources=BIO,COAL,GAS,HYDRO,NUCLEAR,OIL,SOLAR,WIND&sourceOrder=BIO,COAL,GAS,HYDRO,NUCLEAR,OIL,SOLAR,WIND)
* U.S. Energy Information Administration - [EIA](https://www.eia.gov/opendata/browser/electricity/electric-power-operational-data)
