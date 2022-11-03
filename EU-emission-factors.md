The European Commission publishes verified emissions and allocations for all installations included in the EU emissions trading scheme (EU-ETS). This dataset is updated on an annual basis and is available [here](https://climate.ec.europa.eu/eu-action/eu-emissions-trading-system-eu-ets/union-registry_en). This dataset includes emissions and allocations for all EU thermal power plants.

ENTSO-E publishes generation per unit for the majority of European transmission system operators (TSO). 

Extracting data from 2021, the ENTSO-E power plants were matched to the corresponding installations in the EU-ETS dataset. The carbon intensity of the power plant can then be calculated. Power plant carbon intensities are then averaged per mode to get regional emission factors at the zone level.

For zones for which generation per unit data is not available, the emission factors used will be the average of all available factors. These factors will be the European average emission factors. 

The methodology to compute the EU direct emission factors is detailed in this following notebook: [EU_emission_factors.ipynb](https://colab.research.google.com/drive/15UeUHyhcjVw8fGLc0Zx_HELSx20cw_-e#scrollTo=n6Ot_PnywdaA). 

All the datasets used in the process are available and are listed below: 
* ENTSO-E generation per unit for 2021 ([csv](https://drive.google.com/file/d/1g3n3SsecqU19ks_YgAISbmSqmovnEGOP/view?usp=share_link))
* EU-ETS allocations and verified emissions ([csv](https://drive.google.com/file/d/1eGsLkodrG3ZfvfWSlFllmiItGHU_Lmky/view?usp=share_link))
* Power plants mapped manually ([csv](https://drive.google.com/file/d/14tVoxM-iADBR1VO5zvqV8bptdXkZlPVH/view?usp=share_link))
* Heat allocation model ([spreadsheet](https://docs.google.com/spreadsheets/d/1iBxG626cH1l4sGdqUOLBB47YS1EStWlEfycULGqytRE/edit?usp=share_link))

The figure below shows the difference between the European average lifecycle emission factors and the default lifecycle emission factors. 

**Figure 1:** Comparison of European lifecycle emission factors and default lifecycle factors

<img width="612" alt="image" src="https://user-images.githubusercontent.com/107848894/199747149-44371552-dd5b-4670-a7ef-6ecaa7308c40.png">


