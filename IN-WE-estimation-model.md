# Model Overview
***
The data fetched from the Western Regional Load Dispatch Center (WRLDC) is incomplete. This data only includes generation from power plants connected to the main grid. Data is available for the following production modes: 
* Coal,
* Gas,
* Oil,
* Nuclear,
* Hydro.

Distributed generation is not included in this dataset. This includes variable renewable sources (solar and wind) as well as other renewable generation. 

Production for IN-WE is estimated using the **Mode Breakdown model**. The estimation process is as follows:
1. Solar and wind production is estimated using Electricity Maps models.
2. Unknown production is estimated as the difference between total demand and total net production, see figure below.

<img width="600" alt="image" src="https://user-images.githubusercontent.com/107848894/211567494-595f2abd-549a-4cbc-a72b-f34e04288ea3.png">

**Figure 1:** Estimation of unknown production for IN-WE