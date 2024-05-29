# What are emission factors?

Emission factors are used to compute emissions related to electricity consumption with the simple formula:


<p align="center">
    <img width="500" alt="image" src="https://user-images.githubusercontent.com/107848894/202441474-66bc78e4-4ee7-42cb-b860-04bf36931339.png">
</p>
<p align="center">
    <b>Figure 1:</b> Schematic representation of emission factors
</p>


They thus describe how much carbon is emitted per unit of energy used.

# What emission factors does Electricity Maps use?

<p align="center">
<a href="https://docs.google.com/spreadsheets/d/1ukTAD_oQKZfq-FgLpbLo_bGOv-UPTaoM_WS316xlDcE/edit?usp=sharing"><img width="300" alt="image" src="https://user-images.githubusercontent.com/32778266/202731014-7a274dfd-f19d-4489-8634-7a03bd41a124.png"></a>
</p>


The carbon-intensity factors used by Electricity Maps are computed through life-cycle analysis.

Emissions from direct operations (ex: carbon emitted during the combustion of coal), emissions resulting from the extraction of resources required to build up installed capacity (ex: emissions from the exhaust of the trucks used in coal mines), and end-of-life related emissions (ex: emissions resulting from the dismantlement of a coal power plant) are all accounted for.

For some commercial purposes, we also support operational (or direct) emission factors. These emission factors only account for emissions that directly result from the operation of a given electricity source.

__The emission factors used by Electricity Maps come from different sources__

* __Default emission factors__

See our [Default emission factors](Default-emission-factors) wiki entry for details


* __Zone specific emission factors__

For some zones, Electricity Maps is able to source specific emission factors.

For example, for the US and the EU direct power plant emissions are publicly available. It is thus possible to match these emissions with power plant generation data and compute per power plant emission factors, which can be aggregated at a zone level.

There are also some reputable sources, such as peer-reviewed scientific papers, or meta-analysis that offer direct emission factors with a precise geographical granularity.

There are dedicated wiki entries for regions of the world for which Electricity Maps uses zone specific emission factors, where you can read more about the exact methodology used:

* [US emission factors](https://github.com/electricitymaps/electricitymaps-contrib/wiki/US-emission-factors)
* [European emission factors](https://github.com/electricitymaps/electricitymaps-contrib/wiki/EU-emission-factors)

## Emission factors for storage

The emission factors of storage is calculated based on average intensity of the grid, see [detailed description of how/why we do it this way](https://github.com/electricitymaps/electricitymaps-contrib/wiki/Carbon-intensity-calculations#storage).

# Help Electricity Maps identify new regional emission factors

Using regional emission factors increases the accuracy and quality of Electricity Maps' data. We are open to contributions to continuously enhance our dataset. In order to be added on the map, the data submission must follow these guidelines: 
* [Verify data sources](https://github.com/electricitymaps/electricitymaps-contrib/wiki/Verify-data-sources)
* Create a pull request with the following:
> 1. [Zone configuration file](https://github.com/electricitymaps/electricitymaps-contrib/tree/master/config/zones) is updated
> 2. [EMISSION_FACTORS_SOURCES.md](https://github.com/electricitymaps/electricitymaps-contrib/blob/master/EMISSION_FACTORS_SOURCES.md) is updated. (You can run `poetry run python scripts/update_emission_factors_sources.py` once the zone configuration has been updated)

#### Citation style
Sources should be formatted using the MLA citation style, you can use [this](https://www.grammarly.com/citations) free citation generator if you are unsure about how it should be styled.