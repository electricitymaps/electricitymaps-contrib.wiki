## Setup Python development environment

1. Ensure you are using Python 3.10 (We recommend using [pyenv](https://github.com/pyenv/pyenv) to handle different Python versions.)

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

To ensure all dependencies required by opencv are installed, you can run `apt-get update && apt-get install -y python3-opencv`

### Having problems?

First up, make sure you're using Python `3.10`. Also, see [Troubleshooting](https://github.com/electricitymaps/electricitymaps-contrib/wiki/Troubleshooting) for fixes to common issues.

If it's still not working, please create an issue where you include the output from `poetry debug` so that we can help debug it.


## Code formatting

Your code contributions can't be merged with the codebase unless they respect the Electricity Maps contrib code formatting.

To check whether you code respects the formatting, you can run the following commands:
### Python
```bash
poetry run check
```

If you see that your code fails the formatting check, you can autoformat it by running:

```bash
poetry run format
```
### JavaScript, JSON, CSS, YML and more:
```bash
npx prettier --check .
```
And if the check fails you can run the following command to fix it:
```bash
npx prettier --write .
```

