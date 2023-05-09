A parser is a python script that defines one or more functions that fetch data for a particular zone and/or exchange. 

A parser can be built if there is a public URL that contains electricity generation data for a specific zone. See the [Technical Requirements for Parsers](https://github.com/electricitymaps/electricitymaps-contrib/wiki/Technical-requirements-for-parser-data) to verify that the source you have found does indeed fit these requirements.

If you're looking to contribute, but don't have a specific zone in mind, you can take a look at the [Missing Countries Overview](https://github.com/electricitymaps/electricitymaps-contrib/issues/3933) which has information on where we think a parser might be buildable.

### Parser validation 

In 2023, we implemented a new data structure to be returned by the parsers. The aim of this new structure is to make sure that all parsed data is compliant with the expected format. This prevents errors further down the pipeline.
As we have a lot of parsers, there can be numerous reviews at the same time. Reviewing multiple changes at once can lead to errors. We have seen that sometimes type or format errors were missed and this was a potential failure further down the data pipeline. 

Implementing a strict structure will also make it easier for you as a contributor to see the expected return structure. Combined with type hints you should be able to easily understand the datastructure and catch errors at early stages.The standardisation of our parser codebase is also necessary to ensure better maintainability and the reliability of the data ingested by our pipelines.

## Return value signature

A parser should return a parser `Event` or preferably, an `EventList` if multiple time values can be fetched. An Event object represents any kind of grid events that we are capable of processing. The backend will automatically update past values properly.

The `Event` class is abstract and is used to create the following sub-classes representing the different data kind we accept at the moment:
* Exchange
* TotalProduction
* ProductionBreakdown
* TotalConsumption
* Price

In cases where the parser function collects data for more than one datetime, the data should be stored in the following objects: 
* ExchangeList
* TotalProductionList
* ProductionBreakdownList
* TotalConsumptionList
* PriceList

Each event has a `sourceType` attribute: 
* measured
* estimated
* forecasted

By default, the `sourceType` is set to `measured` and this attribute doesn't need to be set. For forecasted data (ie. consumption forecast), the `sourceType` needs to be set to `forecasted` at the creation of the event. 

Each event represents a data point that provides the value for a given datetime. The different `Event` objects are found [here](https://raw.githubusercontent.com/electricitymaps/electricitymaps-contrib/master/electricitymap/contrib/lib/models/events.py) The expected format for a production parser event follows:

```python

ProductionBreakdown(
    datetime: datetime(2023,5,8,16,34, tzinfo='timezone'),
    zoneKey= 'zoneKey',
    source='mysource.com’
    production=ProductionMix(wind=7, solar=8, hydro=10)
}
```
The expected format for a consumption parser event follows:

```python

TotalConsumption(
    datetime: datetime(2023,5,8,16,34, tzinfo='timezone'),
    zoneKey= 'zoneKey',
    source='mysource.com’
    consumption= value
}
```

A zone key identifier is required for each parser event. This identifier needs to be included in `ZONES_CONFIG` or `EXCHANGES_CONFIG`.
The zone key object can be imported from `config`.
 
```python
from electricitymap.contrib.config import ZoneKey
```

```python
ProductionBreakdown(zoneKey=ZoneKey('DE'),
    ***values)
```

and for exchange parsers, the zone identifier are sorted zone keys:

```python
Exchange(zoneKey= ZoneKey('DE->FR'),
    ***values)
```

When a function parser data for multiple datetimes, the return argument must be converted to a list in order to ensure consistency across all parsers. This is done by using the method `to_list()` from the `EventList` class. This requirement will be removed at a later stage, once all parsers are using the same structure.

```python
return ProductionBreakdownList.to_list()
```
## Parser arguments

All parsers must contain the following arguments:

  - zone key information. `zone_key` if the parser only fetches data for single zone. `zone_key1` and `zone_key2` if the parser fetches data for an exchange.
  - `session`: a [python request](https://2.python-requests.org/en/master/) session that you can re-use to make HTTP requests.
  - `target_datetime`: used to fetch historical data when available.
  - `logger`: a `logging.Logger` whose output is publicly available for anyone to monitor correct functioning of the parsers.

### Parser template

To help you get started, you can find a parser template [here](https://raw.githubusercontent.com/electricitymaps/electricitymaps-contrib/master/parsers/examples/example_parser.py) as well as an [example](https://github.com/electricitymaps/electricitymaps-contrib/blob/master/parsers/examples/production.md) to build a `fetch_production` function.

**See below for complete signatures**

## Zone functions
### fetch_consumption

Return the consumption at the current time as a `TotalConsumption` object if only one data point is available or a `TotalConsumptionList` if the function parses data for multiple datetimes.

The `consumption` values (MW) should never be negative.

For one event:
```python

def fetch_consumption(
    zone_key: str,
    session: Session = Session(),
    target_datetime: Optional[datetime] = None,
    logger: Logger = getLogger(__name__),
) -> Dict[str, Any]:
    return TotalConsumption(
        zoneKey= ZoneKey(zone_key),
        datetime= datetime(2023,3,22,tzinfo=pytz.UTC),
        consumption= 5500.0,
        source= 'mysource.com')
```
For multiple events:
```python

def fetch_consumption(
    zone_key: str,
    session: Session = Session(),
    target_datetime: Optional[datetime] = None,
    logger: Logger = getLogger(__name__),
) -> Dict[str, Any]:
    all_consumption_events = # all events with a datetime and a consumption value
    consumption_list = TotalConsumptionList(logger)
    for event in all_consumption_events:
         consumption_list.append(zoneKey= ZoneKey(zone_key),
        datetime= event.datetime,
        consumption= event.consumption_value,
        source= 'mysource.com')
    return consumption_list.to_list()
```

### fetch_price

Return the price per MWh at the current time as a `Price` object if only one data point is available or a `PriceList` if the function parses data for multiple datetimes.

The `currency` values should be a three letter string representing the currency of the `price` value. View the code-symbol [mapping](https://github.com/bengourley/currency-symbol-map/blob/master/map.js) from the _currency-symbol-map_ node package.

`price` values is price per MWh and can be both positive and negative. It should, when possible, represent the day-ahead prices of the zone.

For one event:
```python
def fetch_price(
    zone_key: str,
    session: Session = Session(),
    target_datetime: Optional[datetime] = None,
    logger: Logger = getLogger(__name__),
) -> Dict[str, Any]:
    return Price(
        zoneKey= ZoneKey(zone_key),
        datetime= datetime(2023,3,22,tzinfo=pytz.UTC),
        currency= 'EUR',
        price= 0.0,
        source= 'mysource.com'
    )
```
For multiple events:
```python
def fetch_price(
    zone_key: str,
    session: Session = Session(),
    target_datetime: Optional[datetime] = None,
    logger: Logger = getLogger(__name__),
) -> Dict[str, Any]:
    all_price_events = # all events with a datetime and a price value
    price_list = PriceList(logger)
    for event in all_price_events:
        price_list.append(zoneKey= ZoneKey(zone_key),
        datetime= event.datetime,
        currency= 'EUR',
        price= event.price_value,
        source= 'mysource.com')
    return price_list.to_list()
```

### fetch_production

Here, the Event kind is `ProductionBreakdown` as the function returns the production mix at the current time. It can either be a `ProductionBreakdown` with the below fields if there is only one data point available, or a `ProductionBreakdownList` if  multiple time values can be fetched.

The `production` values (MW) should never be negative. Use `None`, or omit the key if a specific production mode is not known.

`storage` values can be both positive (when storing energy) or negative (when the storage is discharged).

For one event:
```python
def fetch_production(
    zone_key: str = "FR",
    session: Session = Session(),
    target_datetime: Optional[datetime] = None,
    logger: Logger =getLogger(__name__),
) -> Dict[str, Any]:
    return ProductionBreakdown(
      zoneKey= ZoneKey(zone_key),
      datetime= datetime(2023,3,22,tzinfo=pytz.UTC),
      production= ProductionMix(         
          biomass= 0.0,
          coal= 0.0,
          gas= 0.0,
          hydro= 0.0,
          nuclear= None,
          oil= 0.0,
          solar= 0.0,
          wind= 0.0,
          geothermal= 0.0,
          unknown= 0.0
      ),
      storage = StorageMix(
          battery= 0.0,
          hydro= 0.0,
      ),
      source= 'mysource.com'
    )
```
For multiple events:
```python
def fetch_production(
    zone_key: str,
    session: Session = Session(),
    target_datetime: Optional[datetime] = None,
    logger: Logger = getLogger(__name__),
) -> Dict[str, Any]:
    all_production_events = # all events with a datetime and a production breakdown and/or a storage breakdown
    production_list = ProductionBreakdownList(logger)
    for event in all_production_events:
        production_list.append(zoneKey= ZoneKey(zone_key),
        datetime= event.datetime,
        production= event.production_mix,
        storage = event.storage_mix,
        source= 'mysource.com'
    )
    return production_list.to_list()
```

### fetch_consumption_forecast

The function returns a `TotalConsumption` object. If there are multiple datapoints available, the function should return a `TotalConsumptionList`.

 The `sourceType` is `EventSourceType.forecasted`.

For one event:
```python
def fetch_consumption_forecast(
    zone_key: str,
    session: Session = Session(),
    target_datetime: Optional[datetime] = None,
    logger: Logger = getLogger(__name__),
) -> Dict[str, Any]:
    return  TotalConsumption(
        zoneKey= ZoneKey(zone_key),
        datetime= datetime(2023,3,22,tzinfo=pytz.UTC),
        consumption= 5500.0,
        source= 'mysource.com',
        sourceType= EventSourceType.forecasted)
```
For multiple events:
```python
def fetch_consumption_forecast(
    zone_key: str,
    session: Session = Session(),
    target_datetime: Optional[datetime] = None,
    logger: Logger = getLogger(__name__),
) -> Dict[str, Any]:
    all_consumption_events = # all events with a datetime and a consumption value
    consumption_list = TotalConsumptionList(logger)
    for event in all_consumption_events:
         consumption_list.append(zoneKey= ZoneKey(zone_key),
        datetime= event.datetime,
        consumption= event.consumption_value,
        source= 'mysource.com',
        sourceType= EventSourceType.forecasted)
    return consumption_list.to_list()
```

### fetch_generation_forecast

Returns data for total generation. The Event kind is `TotalProduction` as no power breakdown is available. If there are multiple events available, the function should return a `TotalProductionList`.

 The `sourceType` is `EventSourceType.forecasted`

For one event:
```python
def fetch_generation_forecast(
    zone_key: str,
    session: Session = Session(),
    target_datetime: Optional[datetime] = None,
    logger: Logger = getLogger(__name__),
) -> Dict[str, Any]:
    return  TotalProduction(
        zoneKey= ZoneKey(zone_key),
        datetime= datetime(2023,3,22,tzinfo=pytz.UTC),
        value= 5500.0,
        source= 'mysource.com',
        sourceType= EventSourceType.forecasted)
```
For multiple events:
```python
def fetch_generation_forecast(
    zone_key: str,
    session: Session = Session(),
    target_datetime: Optional[datetime] = None,
    logger: Logger = getLogger(__name__),
) -> Dict[str, Any]:
    all_generation_events = # all events with a datetime and a generation value
    generation_list = TotalProductionList(logger)
    for event in all_generation_events:
         consumption_list.append(zoneKey= ZoneKey(zone_key),
        datetime= event.datetime,
        value= event.generation_value,
        source= 'mysource.com',
        sourceType= EventSourceType.forecasted)
    return generation_list.to_list()
```
### fetch_wind_solar_forecasts

In this case, as the function collects forecasted production by mode, it returns a `ProductionBreakdown` object. If there are multiple datapoints available, the function should return a `ProductionBreakdownList`.

As the data is forecasted, the `sourceType` is `EventSourceType.forecasted` 

For one event:
```python
def fetch_wind_solar_forecasts(
    zone_key: str,
    session: Session = Session(),
    target_datetime: Optional[datetime] = None,
    logger: Logger = getLogger(__name__),
) -> Dict[str, Any]:
    return ProductionBreakdown(
      zoneKey= ZoneKey(zone_key),
      datetime= datetime(2023,3,22,tzinfo=pytz.UTC),
      production= ProductionMix(         
          solar= 0.0,
          wind= 0.0,
      ),
      source= 'mysource.com',
      sourceType= EventSourceType.forecasted)
    )
```
For multiple events:
```python
def fetch_wind_solar_forecasts(
    zone_key: str,
    session: Session = Session(),
    target_datetime: Optional[datetime] = None,
    logger: Logger = getLogger(__name__),
) -> Dict[str, Any]:
    all_production_events = # all events with a datetime and a production breakdown
    production_list = ProductionBreakdownList(logger)
    for event in all_production_events:
        production_list.append(zoneKey= ZoneKey(zone_key),
        datetime= event.datetime,
        production= event.production_mix,
        source= 'mysource.com',
        sourceType= EventSourceType.forecasted
    )
    return production_list.to_list()
```

## Exchange functions
### fetch_exchange

Return the cross-border flow at the current time as an `Exchange` or an `ExchangeList` if data is available for multiple datetimes.

The `sortedZoneKeys` value should be a string in the format _zone_keyA->zone_keyB_ deciding which to put first based on alphabetical order.

The `netFlow` value can be positive or negative, dictating the direction of the flow. Respecting the alphabetical sort of the zone keys, a positive value means the first zone is exporting to the second zone while a negative value means the first zone is importing from the second zone.

For one event:
```python
def fetch_exchange(
    zone_key1: str,
    zone_key2: str,
    session: Session = Session(),
    target_datetime: Optional[datetime] = None,
    logger: Logger = getLogger(__name__),
)  -> Dict[str, Any]:
    sortedZoneKeys = '->'.join(sorted([zone_key1, zone_key2]))
    return Exchange(
      zoneKey= ZoneKey(sortedZoneKeys),
      datetime= datetime(2023,3,22,tzinfo=pytz.UTC),
      netFlow= 0.0,
      source= 'mysource.com'
    )
```
For multiple events:
```python
def fetch_exchange(
    zone_key1: str,
    zone_key2: str,
    session: Session = Session(),
    target_datetime: Optional[datetime] = None,
    logger: Logger = getLogger(__name__),
)  -> Dict[str, Any]:
    sortedZoneKeys = '->'.join(sorted([zone_key1, zone_key2]))
    all_exchange_events = # all events with a datetime and an exchange value
    exchange_list = ExchangeList(logger)
    for event in all_exchange_events:
    exchange_list.append(
      zoneKey= ZoneKey(sortedZoneKeys),
      datetime= event.datetime,
      netFlow= event.exchange_value,
      source= 'mysource.com'
    )
    return exchange_list.to_list()
```

### fetch_exchange_forecast

Return the cross-border flow at the current time as an `Exchange` or an `ExchangeList` if data is available for multiple datetimes.
As the data is forecasted, the `sourceType` is `EventSourceType.forecasted` 

For one event:
```python
def fetch_exchange_forecast(
    zone_key1: str,
    zone_key2: str,
    session: Session = Session(),
    target_datetime: Optional[datetime] = None,
    logger: Logger = getLogger(__name__),
)  -> Dict[str, Any]:
    sortedZoneKeys = '->'.join(sorted([zone_key1, zone_key2]))
    return Exchange(
      zoneKey= ZoneKey(sortedZoneKeys),
      datetime= datetime(2023,3,22,tzinfo=pytz.UTC),
      netFlow= 0.0,
      source= 'mysource.com',
      sourceType= EventSourceType.forecasted)
    )
```
For multiple events:
```python
def fetch_exchange(
    zone_key1: str,
    zone_key2: str,
    session: Session = Session(),
    target_datetime: Optional[datetime] = None,
    logger: Logger = getLogger(__name__),
)  -> Dict[str, Any]:
    sortedZoneKeys = '->'.join(sorted([zone_key1, zone_key2]))
    all_exchange_events = # all events with a datetime and an exchange value
    exchange_list = ExchangeList(logger)
    for event in all_exchange_events:
    exchange_list.append(
      zoneKey= ZoneKey(sortedZoneKeys),
      datetime= event.datetime,
      netFlow= event.exchange_value,
      source= 'mysource.com',
      sourceType= EventSourceType.forecasted
    )
    return exchange_list.to_list()
```
## Final steps

Once you're done, add your parser to the [zones.json](https://github.com/tmrowco/electricitymap-contrib/tree/master/config/zones.json) and [exchanges.json](https://github.com/tmrowco/electricitymap-contrib/tree/master/config/exchanges.json) configuration files. Finally update the [real-time sources](https://github.com/tmrowco/electricitymap-contrib/blob/master/DATA_SOURCES.md).

After setting up your local [development environment](./Set-up-local-environment.md), you can run all of the parser tests with the following command from the root directory:
```
poetry run test
```

For more info, check out the [example parser](https://github.com/tmrowco/electricitymap-contrib/tree/master/parsers/example.py) or browse existing [parsers](https://github.com/tmrowco/electricitymap-contrib/tree/master/parsers).

### Test parsers locally

1. Set up your local [development environment](https://github.com/electricitymap/electricitymap-contrib/wiki/Set-up-local-environment)

2. Ensure dependencies are installed:
   ```
   poetry install -E parsers
   ```
2. From the root folder, use the `test_parser.py` command line utility:

   ```bash
   poetry run test_parser FR price  # get latest price parser for France
   poetry run test_parser FR  # defaults to production if no data type is given
   
   # test a specific datetime (parser needs to be able to fetch past datetimes)
   poetry run test_parser DE --target_datetime 2018-01-01T08:00
   poetry run test_parser "CH->FR" exchange # get the exchange data between Switzerland & France
   ```

Many of the tests require API keys of the data or web service providers, and therefore fail with an error message like

```
Exception: No ENTSOE_TOKEN found! Please add it into secrets.env!
```

In such cases, please browse the website related to the provider and ask for an API key. Once you get hold of the API key, make it an environment variable. This fixes the error.

