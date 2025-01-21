## Model overview
The General Purpose Zone Development (GPZD) model is used where only yearly electricity production data is available in a zone.

The GPZD estimates hourly production for various electricity sources in a zone, using yearly electricity production data and weather information (monthly and hourly). The model aims to provide plausible hourly generation estimates that aligns with the yearly production report for the zone. The model has been trained on zones where hourly and annual data is available.

## GPZD model: A high-level view
![pipeline_GPZD_simplify](https://github.com/user-attachments/assets/76cce458-ba2f-4f2e-8ef4-40428ad9abd6)

## How the GPZD model works: A two-step process
### Step 1: From yearly to monthly - Capturing seasonality: estimating monthly electricity production from yearly data and weather.
`TODO: Add a picture that illustrate the transformation from fixed monthly value for a mode into different ones. `

This step involves building estimation models that learn the monthly seasonal patterns of each production mode. Weather features like temperature, relative humidity, precipitation rate, wind speed, solar radiation, and cloud cover are used to estimate monthly production. The models ensure that the re-aggregated yearly production matches the input data.

### Step 2: From monthly to hourly - Hourly production allocation driven by weather data and monthly total.
`TODO: Add a picture that illustrate the transformation from fixed hourly value for a mode into different ones. `

In this step, the monthly production estimates are further refined into hourly values by leveraging hourly weather data. The model utilizes this granular weather information, along with the monthly production targets, to allocate production to each hour. This ensures that the sum of the hourly production matches the monthly total for each electricity source and zone.