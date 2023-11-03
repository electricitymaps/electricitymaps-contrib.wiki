## Capacity update - AU-NT

This page contains guidelines to update the capacity of AU-NT. You can find more information about the process [here](https://github.com/electricitymaps/electricitymaps-contrib/wiki/Capacity-update-process).

For AU-NT, Capacity data is available from two different sources.

For conventional power generation:

- **Main link**: https://territorygeneration.com.au/about-us/our-power-stations/

Solar capacity is available on **OPENNEM**, this data can be collected using the OPENNEM parser by doing the following:

- Run `poetry run capacity_parser --zone AU-NT --target_datetime 2023-01-01` 
- Update other capacity manually using the same format
  