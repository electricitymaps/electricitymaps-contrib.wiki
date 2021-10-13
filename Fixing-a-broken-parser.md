There are sometimes changes to data sources which breaks the parsers. You can see the log files on our public [logger](https://kibana.electricitymap.org/app/kibana#/discover/10af54f0-0c4a-11e9-85c1-1d63df8c862c?_g=()&_a=(columns:!(message,extra.key,level),filters:!(('$state':(store:appState),meta:(alias:!n,disabled:!f,index:'96f67170-0c49-11e9-85c1-1d63df8c862c',key:level,negate:!f,params:(query:ERROR,type:phrase),type:phrase,value:ERROR),query:(match:(level:(query:ERROR,type:phrase))))),index:'96f67170-0c49-11e9-85c1-1d63df8c862c',interval:auto,query:(language:lucene,query:''),sort:!('@timestamp',asc))) to see if your parser(s) can fetch data successfully. The logs show warnings and errors for all parsers.

It might also be a good idea, to look through some old issues on [how other contributors have fixed parsers](https://github.com/tmrowco/electricitymap-contrib/issues?q=is%3Aopen+is%3Aissue+label%3Aparser).

## Running and testing parsers locally

1. Set up your local [development environment](https://github.com/tmrowco/electricitymap-contrib/wiki/Building-a-new-parser/Set-up-local-environment.md)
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
