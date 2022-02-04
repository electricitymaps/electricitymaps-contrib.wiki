Carbon-intensity factors used in the map are detailed in [co2eq_parameters.json](https://github.com/tmrowco/electricitymap-contrib/blob/master/config/co2eq_parameters.json). These numbers come mostly from the following scientific peer reviewed literature: IPCC (2014) Fifth Assessment Report is used as reference in most instances (see a summary in the [wikipedia entry](https://en.wikipedia.org/wiki/Life-cycle_greenhouse-gas_emissions_of_energy_sources#2014_IPCC.2C_Global_warming_potential_of_selected_electricity_sources)). The IPCC report where the values can be found is [here](https://archive.ipcc.ch/pdf/assessment-report/ar5/wg3/ipcc_wg3_ar5_annex-iii.pdf#page=7).

Here is an overview of the default emission factors used:

| Mode              | Emission factor (gCO2eq/kWh) | Category            | Source                                      |
|-------------------|------------------------------|---------------------|---------------------------------------------|
| battery discharge | 301                          | Renewable (default) | World average intensity by electricityMap   |
| biomass           | 230                          | Renewable           | IPCC 2014                                   |
| coal              | 820                          | Fossil              | IPCC 2014                                   |
| gas               | 490                          | Fossil              | IPCC 2014                                   |
| geothermal        | 38                           | Renewable           | IPCC 2014                                   |
| hydro             | 24                           | Renewable           | IPCC 2014                                   |
| hydro discharge   | 301                          | Renewable (default) | World average intensity by electricityMap   |
| nuclear           | 12                           | Low-carbon          | IPCC 2014                                   |
| oil               | 650                          | Fossil              | [UK Parliamentary Office of Science and Technology](https://researchbriefings.files.parliament.uk/documents/POST-PN-268/POST-PN-268.pdf)                                   |
| solar             | 45                           | Renewable           | IPCC 2014                                   |
| unknown           | 700                          | Fossil              | Assumes thermal (coal, gas, oil or biomass) |
| wind              | 11                           | Renewable           | IPCC 2014                                   |