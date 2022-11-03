The carbon-intensity factors used The emission factors used for the map are computed through life-cycle analysis. Emissions resulting from the extraction of resources required to build up installed capacity, emissions from direct operations, and end-of-life related emissions are all accounted for. For some commercial purposes, we also support operational emission factors. These emission factors only account for emissions that directly result from the operation of a given electricity source.

These carbon-intensity factors are computed in two different ways.  

For some zones, direct power plant emissions are available. This is the case for the Unites States and the European Union. Carbon-intensity factors can be calculated at the regional level according to the methodology detailed in the corresponding wiki page. 

For other zones for which granular emissions are not available, default emission factors are used. 

* [Default emission factors](https://github.com/electricitymaps/electricitymaps-contrib/wiki/Emission-factors)
* [US emission factors](https://github.com/electricitymaps/electricitymaps-contrib/wiki/US-emission-factors)
* [European emission factors](https://github.com/electricitymaps/electricitymaps-contrib/wiki/EU-emission-factors)

Using regional emission factors increases the accuracy and quality of Electricity Maps' data. We are open to contributions to continuously enhance our dataset. In order to be added on the map, the data submission must follow these guidelines: 
* [Verify data sources](https://github.com/electricitymaps/electricitymaps-contrib/wiki/Verify-data-sources)
* Create a pull request with the following:
> 1. [Zone configuration file](https://github.com/electricitymaps/electricitymaps-contrib/tree/master/config/zones) is updated
> 2. [DATA_SOURCES.md](https://github.com/electricitymaps/electricitymaps-contrib/blob/master/DATA_SOURCES.md) is updated