## Setup Python development environment

1. Ensure you are using Python Python 3.8 (We recommend using [pyenv](https://github.com/pyenv/pyenv) to handle different Python versions.)

2. Ensure you have the dependency management tool [Poetry](https://python-poetry.org) installed by this [guide](https://python-poetry.org/docs/#installation). The easiest is to do `pip install poetry`

3. Ensure you have the dependency tool tesseract installed, following the instructions in [this guide](https://github.com/tesseract-ocr/tesseract).

4. From the root folder, install the dependencies in a virtual environment:
   ```
   poetry install -E parsers
   ```

You can now run a few different commands:
```
poetry run lint # linting
poetry run test # run unit tests
poetry run check # run both linting and tests
```

You might need to have `zlib` and `libjpeg` installed on your machine.

### Having problems?

First up, make sure you're using Python `3.8`. Also, see [Troubleshooting](https://github.com/tmrowco/electricitymap-contrib/wiki/Troubleshooting) for fixes to common issues.

If it's still not working, please create an issue where you include the output from `poetry debug` so that we can help debug it.

## Code formatting

Your code contributions can't be merged with the codebase unless they respect the electricityMap contrib code formatting.

To check whether you code respects the formatting, you can run 

```bash
poetry run check
```

If you see that your code fails the formatting check, you can autoformat it by running:

```bash
poetry run format
```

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

5. You can run the mockserver to color the map by running:

   ```
   yarn run mockserver
   ```

Notes:
   - These steps only build with the English language (which will be faster as not all languages need to be built). To build all languages, change the `command` of the `web-watch-en` section of docker-compose.yml from `command: npm run watch-en` to `command: npm run watch`.
   - The backend handles the calculation of carbon emissions. The map data from the mock server provides dummy data from the [state file](https://github.com/tmrowco/electricitymap-contrib/blob/master/mockserver/public/v4/state).

See [Troubleshooting](https://github.com/tmrowco/electricitymap-contrib/wiki/Troubleshooting) for common issues and fixes when building the map locally.
