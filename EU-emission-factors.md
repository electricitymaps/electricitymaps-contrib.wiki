# Direct Emissions

The European Commission publishes verified emissions and allocations for all installations included in the EU emissions trading scheme (EU-ETS). This dataset is updated on an annual basis and is available [here](https://climate.ec.europa.eu/eu-action/eu-emissions-trading-system-eu-ets/union-registry_en). This dataset includes emissions and allocations for all EU thermal power plants.

ENTSO-E publishes generation per unit for the majority of European transmission system operators (TSO). 

Extracting latest available data, the ENTSO-E power plants were matched to the corresponding installations in the EU-ETS dataset. The carbon intensity of the power plant can then be calculated. Power plant carbon intensities are then averaged per mode to get regional emission factors at the zone level.

For zones for which generation per unit data is not available, the emission factors used will be the average of all available factors. These factors will be the European average emission factors. 

The methodology to compute the EU direct emission factors is detailed in this following notebook: [EU_emission_factors.ipynb](https://colab.research.google.com/drive/1IkDXX4p1xQIuY3WicL94TUkRcZQnS9c7?usp=sharing). For 2023 we changed how the calculations are done slightly and used this notebook: [EU_emission_factors_2023.ipynb](https://colab.research.google.com/drive/1kKRM1jB5tV6f27SPSpgEB5mXTyr_0WcB).

All the datasets used in the process are available and are listed below: 
* ENTSO-E generation per unit ([csv](https://drive.google.com/file/d/1g3n3SsecqU19ks_YgAISbmSqmovnEGOP/view?usp=share_link))
* EU-ETS allocations and verified emissions ([csv](https://drive.google.com/file/d/1eGsLkodrG3ZfvfWSlFllmiItGHU_Lmky/view?usp=share_link))
* Power plants mapped manually ([csv](https://drive.google.com/file/d/14tVoxM-iADBR1VO5zvqV8bptdXkZlPVH/view?usp=share_link))
* Heat allocation model ([spreadsheet](https://docs.google.com/spreadsheets/d/1iBxG626cH1l4sGdqUOLBB47YS1EStWlEfycULGqytRE/edit?usp=share_link)). Follows the same methodology as in [this mapping of generation and emissions data for Germany](https://zenodo.org/record/7316186)

The figure below shows the difference between the European average lifecycle emission factors and the default lifecycle emission factors in 2021. 


<img width="600" alt="image" src="https://user-images.githubusercontent.com/107848894/206183961-b77b217f-9633-4761-8fa9-d7a2932916c6.png">


**Figure 1:** Comparison of European lifecycle emission factors and default lifecycle factors for 2021

# Life-cycle emissions (also known as "upstream") emissions

## Biomass

Direct biomass emissions are generally accounted as 0 (See Article 38 in the [EU-ETS regulation](https://eur-lex.europa.eu/legal-content/EN/TXT/PDF/?uri=CELEX:32018R2066&rid=1)). For the EU, we will continue using the IPCC 2014 emission factor (230 gCO2eq/kWh) for lifecycle emissions.

## Coal

The coal upstream emissions are generated from the data that was aggregated for Oberschelp, Christopher, et al. "Global emission hotspots of coal power generation." Nature Sustainability 2.2 (2019): 113-121.

They provide a comprehensive [dataset](https://data.mendeley.com/datasets/dm3rjb9ymc/1) for worldwide upstream coal emissions.

## Gas

Upstream gas emissions are computed as the difference between lifecycle and direct emissions from the [IPCC (2014) Fifth Assessment Report](https://www.ipcc.ch/site/assets/uploads/2018/02/ipcc_wg3_ar5_annex-iii.pdf#page=7). They account for 120 gCO2eq/kWh.

## Geothermal

As in the [IPCC (2014) Fifth Assessment Report](https://www.ipcc.ch/site/assets/uploads/2018/02/ipcc_wg3_ar5_annex-iii.pdf#page=7), lifecycle and upstream emissions are equivalent for Geothermal.

## Hydro

Upstream hydro emissions were taken from the [UNECE 2022 report](https://unece.org/sites/default/files/2022-04/LCA_3_FINAL%20March%202022.pdf) "Integrated Life-cycle Assessment of Electricity Sources"

## Nuclear

Upstream nuclear emissions were taken from the [UNECE 2022 report](https://unece.org/sites/default/files/2022-04/LCA_3_FINAL%20March%202022.pdf) "Integrated Life-cycle Assessment of Electricity Sources"

## Oil

Upstream oil emissions are computed as the difference between lifecycle emissions from the [UK Parliamentary Office of Science and Technology](https://researchbriefings.files.parliament.uk/documents/POST-PN-268/POST-PN-268.pdf) and direct emissions as computed [here](https://docs.google.com/spreadsheets/d/1n0WHf_p9x7pAU7H-HJjWlYzs8w-ibA9_KtXE9yeGC1E). They account for 244 gCO2eq/kWh.

## Solar

Solar upstream emissions were computed using the [INCER-ACV](http://viewer.webservice-energy.org/incer-acv/app/) tool. Developed by [the French Agency for Ecological Transition](https://www.ademe.fr/en/frontpage/), it allows to compute lifecycle (and thus upstream) emission factors for photovoltaic solar based on average solar irradiance of a zone.

## Unknown

Upstream unknown emissions are computed as the difference between lifecycle and direct emissions as computed [here](https://docs.google.com/spreadsheets/d/1T83oWbqX0LzyuKB2BA4NetxoX-YTWguWsadFhI9bTnI). They account for 125 gCO2eq/kWh.

## Wind

Upstream wind emissions were taken from the [UNECE 2022 report](https://unece.org/sites/default/files/2022-04/LCA_3_FINAL%20March%202022.pdf) "Integrated Life-cycle Assessment of Electricity Sources". The report splits out specific emission factors for onshore and offshore wind.

A simple weighted average was realised using [WindEurope "Wind energy in Europe, 2021 Statistics and the outlook for 2022-2026" Wind Europe Proceedings (2021)](https://proceedings.windeurope.org/biplatform/rails/active_storage/disk/eyJfcmFpbHMiOnsibWVzc2FnZSI6IkJBaDdDRG9JYTJWNVNTSWhORFJ0ZDJJMWVUbG9OMll6TVRaaGEza3lkamgxZG1aM056WnZZZ1k2QmtWVU9oQmthWE53YjNOcGRHbHZia2tpQVk1cGJteHBibVU3SUdacGJHVnVZVzFsUFNKWGFXNWtaWFZ5YjNCbExWZHBibVF0Wlc1bGNtZDVMV2x1TFVWMWNtOXdaUzB5TURJeExYTjBZWFJwYzNScFkzTXVjR1JtSWpzZ1ptbHNaVzVoYldVcVBWVlVSaTA0SnlkWGFXNWtaWFZ5YjNCbExWZHBibVF0Wlc1bGNtZDVMV2x1TFVWMWNtOXdaUzB5TURJeExYTjBZWFJwYzNScFkzTXVjR1JtQmpzR1ZEb1JZMjl1ZEdWdWRGOTBlWEJsU1NJVVlYQndiR2xqWVhScGIyNHZjR1JtQmpzR1ZBPT0iLCJleHAiOiIyMDIyLTExLTAyVDE1OjU0OjAzLjEyNFoiLCJwdXIiOiJibG9iX2tleSJ9fQ==--c25280a7345257bd91bfaf6d64ddb75c55eef799/Windeurope-Wind-energy-in-Europe-2021-statistics.pdf?content_type=application%2Fpdf&disposition=inline%3B+filename%3D%22Windeurope-Wind-energy-in-Europe-2021-statistics.pdf%22%3B+filename%2A%3DUTF-8%27%27Windeurope-Wind-energy-in-Europe-2021-statistics.pdf)'s data on total installed capacity of both onshore and offshore wind power.

# Acknowledgements

The methodology for computing direct emission factors was highly influenced by the work of [Unnewehr, Jan Frederick, et al. "Open-data based carbon emission intensity signals for electricity generation in European countries–top down vs. bottom up approach." Cleaner Energy Systems 3 (2022): 100018.](https://www.sciencedirect.com/science/article/pii/S2772783122000176)

* Mirko Schäfer for his extensive help on the methodology
* Thomas Gibon for helping Electricity Maps identify some of these key data sources and for validating the methodology
* Dave Jones and [Ember](https://ember-climate.org/) for reviewing the methodology


