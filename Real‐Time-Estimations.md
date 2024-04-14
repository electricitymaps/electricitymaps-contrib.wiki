## Model overview

The _Real-Time_ estimation model is a hierarchal estimation model that first tries to use external forecasts to estimate the production, if this fails it then tries to use our own internal forecasts to calculate the production values. If both of these fails it falls back to using the [_Time Slicer Average_](https://github.com/electricitymaps/electricitymaps-contrib/wiki/Time-Slicer-Average) estimation model.

>[!NOTE]
> This is currently limited to solar and wind forecasts, other modes are using _Time Slicer Average_ only only used for a select few zones for the moment.

### Examples
#### Example 1:
We have forecasts from ENTSO-E for 1 day ahead, internal forecasts for 2 days ahead. The estimation model will then use the ENTSO-E values for day 1, internal forecasts for day 2 and Time Slicer Average for day 3(+) if needed.

#### Example 2:
We are missing external forecasts but have internal forecasts for 2 days ahead.
The estimation model will then use the internal forecasts for day 1 and day 2 and then fall back to Time Slicer Average for day 3(+) if needed.

Related external documentation:
* [ENTSO-E Transparency Platform - Generation forecasts for Solar and Wind](https://transparency.entsoe.eu/content/static_content/Static%20content/knowledge%20base/data-views/generation/Data-view%20Generation%20Forecasts%20-%20Day%20Ahead%20for%20Wind%20and%20Solar.html)