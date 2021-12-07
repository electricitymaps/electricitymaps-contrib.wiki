This document outlines the estimation methodologies that electricityMap uses to create the most accurate and useful data possible.

### Duplicator Model

For now in `v0`, this is the only model in place. It duplicates the last 24 hours if the measured data is delayed.
It is intentionally simplified, as we for now mostly need it to test and implement support for estimated data on the map.