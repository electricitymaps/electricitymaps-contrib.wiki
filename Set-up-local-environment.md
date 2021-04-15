## Setup Python development environment

1. Ensure you are using Python 3.6 or Python 3.7 (We recommend using [pyenv](https://github.com/pyenv/pyenv) to handle different Python versions.)

2. Ensure you have the dependency management tool [Poetry](https://python-poetry.org) installed by this [guide](https://python-poetry.org/docs/#installation). The easiest is to do `pip install poetry`

3. From the root folder, install the dependencies in a virtual environment:
   ```
   poetry install -E parsers
   ```

You can now run a few different commands:
```
poetry run lint # linting
poetry run test # run unit tests
```

You might need to have `zlib` and `libjpeg` installed on your machine.

## Running and testing parsers locally

1. Follow the steps mentioned in the section above to setup your Python development environment

2. From the root folder, use the `test_parser.py` command line utility:

   ```python
   poetry shell # activate virtual environment

   python test_parser.py FR price  # get latest price parser for France
   python test_parser.py FR  # defaults to production if no data type is given
   # test a specific datetime (parser needs to be able to fetch past datetimes)
   python test_parser.py DE --target_datetime 2018-01-01T08:00
   ```

Many of the tests require API keys of the data or web service providers, and therefore fail with an error message like

```
Exception: No ENTSOE_TOKEN found! Please add it into secrets.env!
```

In such cases, please browse the website related to the provider and ask for an API key. Once you get hold of the API key, make it an environment variable (Have a look [here](https://www.twilio.com/blog/2017/01/how-to-set-environment-variables.html) if you don't know how to.). This fixes the error.

## Running the frontend map

1. Install [docker](https://docs.docker.com/engine/install/)
2. First, you need to compile the frontend. Open a terminal in the root directory and run:

   ```
   docker-compose build
   ```

3. Start the application by running:

   ```
   docker-compose up
   ```

   This will watch over source file changes, run nonstop and watch changes you make in the code to recompile the frontend if needed.

4. Go to [http://localhost:8000/](http://localhost:8000/) and you should now see the map!

Notes:
   - These steps only build with the English language (which will be faster as not all languages need to be built). To build all languages, change the `command` of the `web-watch-en` section of docker-compose.yml from `command: npm run watch-en` to `command: npm run watch`.
   - The backend handles the calculation of carbon emissions. The map data displayed comes from a mock server providing dummy data from the [state file](https://github.com/tmrowco/electricitymap-contrib/blob/master/mockserver/public/v3/state).

See [Troubleshooting](Troubleshooting) for common issues and fixes when building the map locally.
