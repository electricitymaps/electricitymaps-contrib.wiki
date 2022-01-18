# How are the geometries set up?

All geometries are stored in the [world.geojson](https://github.com/electricitymap/electricitymap-contrib/blob/master/web/geo/world.geojson). Each feature of the geojson file contains a property "zoneName" to map it the correct zone.

All edits to geometries should be done directly to the world.geojson file. To publish new changes, run update-world.js which validates the geometries and creates a new world file.




