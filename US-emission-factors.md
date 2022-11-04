# Direct emissions

The US Environment Protection Agency publishes the Emissions & Generation Resource Integrated Database (eGRID) every year. The eGRID data  includes generation, emissions among other attributes for almost all power plants on the US territory. The dataset is available [here](https://www.epa.gov/egrid/download-data).

To compute regional emission factors for the US, each power plant in the eGRID dataset was matched to the corresponding Electricity Maps zone. Emission factors for each plant in a zone are then aggregated to create the emissions factors per production mode per zone.

The methodology to compute the EU direct emission factors is detailed in this following notebook: [US_emission_factors.ipynb](https://colab.research.google.com/drive/1_FAAuTtIdMuORZKsqHnd9vMNHlQgYarh#scrollTo=IjloJbBZzub3).

The datasets used in the process are available and are listed below:
* eGRID data 2020 ([spreadsheet](https://docs.google.com/spreadsheets/d/1zjIUnB1WJ1_1By1MIpTWgdhZKW7PQIpW/edit?usp=share_link&ouid=108717734257144491459&rtpof=true&sd=true))


The figure below shows the difference between the US average lifecycle emission factors and the default lifecycle emission factors. 



<img width="634" alt="image" src="https://user-images.githubusercontent.com/107848894/199745687-56c775fa-4875-4151-966d-d85e57798788.png">

**Figure 1:** Comparison of US lifecycle emission factors and default lifecycle factors


# Upstream emissions 

## Coal

## Solar

