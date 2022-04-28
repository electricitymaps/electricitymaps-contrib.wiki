## Technical requirements for data sources
* Updated in real-time with less than 2 hours of delay. 
	* Can have a longer delay, but then the country may noy be colored on the map
        * Expected delays are stored in [zones.json](https://github.com/electricitymap/electricitymap-contrib/blob/master/config/zones.json)
* Have a granularity of hourly or higher.
* Contain a full breakdown of the production mix. 
	* It is acceptable to have thermal production sources grouped as unknown.
	* It won’t be possible to compute a carbon intensity if a significant portion of the unknown mix consists of renewable energy sources.
* Contain the net flow of cross-border exchanges.
	* Not required if the exchanges are insignificant for the electricity consumption in the zone.
* There must be historical data going back more than one year
	* Not required if it’s a new zone.
	* There are most likely people depending on the current historical data, so we might not be able to change the data source without a historical data source.

## Nice to have
* Electricity prices (Day-ahead)


## Open an issue
Go ahead and [create an issue](https://github.com/tmrowco/electricitymap-contrib/issues/new) if you’ve found a data source. You should still open an issue if you are unsure whether the data source lives up to the criterias. You can also search for [current issues](https://github.com/tmrowco/electricitymap-contrib/issues) to see if there have been discussions about the zone already