# Direct emissions

The US Environment Protection Agency publishes the Emissions & Generation Resource Integrated Database (eGRID) every year. The eGRID data  includes generation, emissions among other attributes for almost all power plants on the US territory. The dataset is available [here](https://www.epa.gov/egrid/download-data).

To compute regional emission factors for the US, each power plant in the eGRID dataset was matched to the corresponding Electricity Maps zone. Emission factors for each plant in a zone are then aggregated to create the emissions factors per production mode per zone.

The methodology to compute the US direct emission factors is detailed in this following notebook: [US_emission_factors.ipynb](https://colab.research.google.com/drive/1_FAAuTtIdMuORZKsqHnd9vMNHlQgYarh#scrollTo=IjloJbBZzub3).

The datasets used in the process are available and are listed below:
* eGRID data 2020 ([spreadsheet](https://docs.google.com/spreadsheets/d/1zjIUnB1WJ1_1By1MIpTWgdhZKW7PQIpW/edit?usp=share_link&ouid=108717734257144491459&rtpof=true&sd=true))


The figure below shows the difference between the US average lifecycle emission factors and the default lifecycle emission factors. 


<img width="612" alt="image" src="https://user-images.githubusercontent.com/107848894/202720706-d280f0e9-cb79-4fc2-b433-9df6ba05e41d.png">


**Figure 1:** Comparison of US lifecycle emission factors and default lifecycle factors


# Upstream emissions 

Upstream emissions represent all lifecycle emissions that are not directly generated during the operation of power plants.

Production modes not expanded upon below see their upstream emissions computed as the difference between our default lifecycle and direct emission factors as specified in the [Default emission factors](https://github.com/electricitymaps/electricitymaps-contrib/wiki/Default-emission-factors) page.

## Coal

The coal upstream emissions are generated from the data that was aggregated for Oberschelp, Christopher, et al. "Global emission hotspots of coal power generation." Nature Sustainability 2.2 (2019): 113-121.

They provide a comprehensive [dataset](https://data.mendeley.com/datasets/dm3rjb9ymc/1) for worldwide upstream coal emissions.

## Solar

Solar upstream emissions were computed using the [INCER-ACV](http://viewer.webservice-energy.org/incer-acv/app/) tool. Developed by [the French Agency for Ecological Transition](https://www.ademe.fr/en/frontpage/), it allows to compute lifecycle (and thus upstream) emission factors for photovoltaic solar based on average solar irradiance of a zone.

## Biomass

Direct biomass emissions are generally accounted as 0 (See [BEIS 2021]). We have therefore accounted reported emissions from power plants as upstream emissions.

# Acknowledgements

* Thomas Gibon for helping Electricity Maps identify some of these key data sources and for validating the methodology
* Dave Jones and [Ember](https://ember-climate.org/) for reviewing the methodology


