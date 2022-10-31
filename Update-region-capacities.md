If you want to update or add production capacities for a region, go to the regions zone file located at [config/zones](https://github.com/electricitymaps/electricitymaps-contrib/tree/master/config/zones) and make changes to the zones `capacity` map. Values are in MW. The zones use [ISO 3166-1 codes](https://en.wikipedia.org/wiki/ISO_3166-1#Current_codes) as identifiers.

Remember to update the source in [DATA_SOURCES.md](https://github.com/tmrowco/electricitymap-contrib/blob/master/DATA_SOURCES.md).

Are you editing the numbers in the GitHub interface directly and you have to also update `DATA_SOURCES.md`? Here's a [small guide on how to edit multiple files on GitHub in the browser](https://webapps.stackexchange.com/a/95961).