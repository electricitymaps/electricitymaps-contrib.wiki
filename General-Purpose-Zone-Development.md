## Model overview
The General Purpose Zone Development (GPZD) is a model to estimate the hourly production per mode of a country when there is only annual production numbers. 
The model is using the following inputs:
* The yearly production per mode for the country 
* The monthly and hourly weather of the country

The overall idea of the GPZD model is to have a "plausible" hourly generation for a country that, once sum up, match the annual report for this country. 

## Detailed description
![pipeline_GPZD_simplify](https://github.com/user-attachments/assets/76cce458-ba2f-4f2e-8ef4-40428ad9abd6)

### Step 1: From yearly to monthly: Some production modes are producing more on average for certain months if the weather is on average more windy. 
`TODO: Add a picture that illustrate the transformation from fixed monthly value for a mode into different ones. `

In this step, the objective is to build estimation models that learn the monthly seasonal patterns of each production mode. A key point is also to guaranty that once re-aggregated at a year level, the distribution is the same as the yearly input. 
The estimation models are currently using the following weather features:
- Temperature -> Used for seasonality
- Relative humidity -> Mostly used for hydro production
- Precipitation rate -> Mostly used for hydro production
- Wind speed -> Mostly used for wind production
- Solar radiation -> Direct measurement of actual solar energy reaching the surface
- Cloud cover -> Measures percentage of sky covered by clouds

### Step 2: From monthly to hourly: If it is windy the first 15 days then allocates more wind production for those days.
`TODO: Add a picture that illustrate the transformation from fixed hourly value for a mode into different ones. `

In this step, the objective is to break down the monthly data into hourly data by learning daily patterns based on the weather data.
Once again, for a given mode and zone keys, the sum of the hourly production is matching the monthly total. 
The estimation models are currently using the following weather features:
- Temperature -> Can be used for detecting day/night cycle
- Relative humidity -> Mostly used for hydro production
- Precipitation rate -> Mostly used for hydro production
- Wind speed -> Mostly used for wind production
- Solar radiation -> Direct measurement of actual solar energy reaching the surface + day/night cycle
- Cloud cover -> Measures percentage of sky covered by clouds