Carbon-intensity factors used in the map are detailed in [co2eq_parameters.json](https://github.com/tmrowco/electricitymap-contrib/blob/master/config/co2eq_parameters.json). These numbers come mostly from the following scientific peer reviewed literature: IPCC (2014) Fifth Assessment Report is used as reference in most instances (see a summary in the [wikipedia entry](https://en.wikipedia.org/wiki/Life-cycle_greenhouse-gas_emissions_of_energy_sources#2014_IPCC.2C_Global_warming_potential_of_selected_electricity_sources)). The IPCC report where the values can be found is [here](https://archive.ipcc.ch/pdf/assessment-report/ar5/wg3/ipcc_wg3_ar5_annex-iii.pdf#page=7).

Here is an overview of the default emission factors used:

| Mode              | Emission factor (gCO2eq/kWh) | Source                                      |
|-------------------|------------------------------|---------------------------------------------|
| battery discharge | 301                          | World average intensity by electricityMap   |
| biomass           | 230                          | IPCC 2014                                   |
| coal              | 820                          | IPCC 2014                                   |
| gas               | 490                          | IPCC 2014                                   |
| geothermal        | 38                           | IPCC 2014                                   |
| hydro             | 24                           | IPCC 2014                                   |
| hydro discharge   | 301                          | World average intensity by electricityMap   |
| nuclear           | 12                           | IPCC 2014                                   |
| oil               | 650                          | IPCC 2014                                   |
| solar             | 45                           | IPCC 2014                                   |
| unknown           | 700                          | Assumes thermal (coal, gas, oil or biomass) |
| wind              | 11                           | IPCC 2014                                   |