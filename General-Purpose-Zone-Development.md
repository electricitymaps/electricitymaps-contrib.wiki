## Model overview
The General Purpose Zone Development (GPZD) model is used where only yearly electricity production data is available in a zone.

The GPZD estimates hourly production for various electricity sources in a zone, using yearly electricity production data and weather information (monthly and hourly). The model aims to provide plausible hourly generation estimates that aligns with the yearly production report for the zone. The model has been trained on zones where hourly and annual data is available.

## GPZD model: A high-level view
![pipeline_GPZD_simplify](https://github.com/user-attachments/assets/ce3abfb1-20c8-4fc8-a2b4-95adece55a08)

## How the GPZD model works: A two-step process
### Step 1: From yearly to monthly - Capturing seasonality: estimating monthly electricity production from yearly data and weather.
`TODO: Add a picture that illustrate the transformation from fixed monthly value for a mode into different ones. `

This step involves building estimation models that learn the monthly seasonal patterns of each production mode. Weather features like temperature, relative humidity, precipitation rate, wind speed, solar radiation, and cloud cover are used to estimate monthly production. The models ensure that the re-aggregated yearly production matches the input data.

### Step 2: From monthly to hourly - Hourly production allocation driven by weather data and monthly total.
`TODO: Add a picture that illustrate the transformation from fixed hourly value for a mode into different ones. `

In this step, the monthly production estimates are further refined into hourly values by leveraging hourly weather data. The model utilizes this granular weather information, along with the monthly production targets, to allocate production to each hour. This ensures that the sum of the hourly production matches the monthly total for each electricity source and zone.

## Sources for the yearly electricity production
* International Energy Agency - [IEA](https://www.iea.org/data-and-statistics/data-tools/energy-statistics-data-browser?country=DENMARK&fuel=Energy%20supply&indicator=ElecGenByFuel)
* Ember - [EMBER](https://ember-energy.org/data/electricity-data-explorer/)
* International Renewable Energy Agency - [IRENA](https://pxweb.irena.org/pxweb/en/IRENASTAT/IRENASTAT__Power%20Capacity%20and%20Generation/Country_ELECSTAT_2024_H2.px/)
* Canada Energy Regulator - [CER](https://apps2.cer-rec.gc.ca/energy-future/?page=electricity&mainSelection=electricityGeneration&yearId=2023&sector=&unit=gigawattHours&view=region&baseYear=&compareYear=&noCompare=&priceSource=&scenarios=Global%20Net-zero&provinces=ALL&provinceOrder=YT,SK,QC,PE,ON,NU,NT,NS,NL,NB,MB,BC,AB&sources=BIO,COAL,GAS,HYDRO,NUCLEAR,OIL,SOLAR,WIND&sourceOrder=BIO,COAL,GAS,HYDRO,NUCLEAR,OIL,SOLAR,WIND)
* U.S. Energy Information Administration - [EIA](https://www.eia.gov/opendata/browser/electricity/electric-power-operational-data)
