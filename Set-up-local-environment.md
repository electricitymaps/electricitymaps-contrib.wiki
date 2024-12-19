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

## Setup frontend environment
1. Ensure you have [nodejs](https://nodejs.org/) 20 installed (based on [compatibility](https://github.com/search?q=repo%3Aelectricitymaps%2Felectricitymaps-contrib+%5C%22engines%5C%22&type=code)).
2. Run: 

   ```bash
   sudo npm install --global pnpm
   ```
3. In the web folder run:

   ```bash
   pnpm install
   ```
3. Do the same from the mockserver folder:

   ```bash
   pnpm install
   ```

### Running the frontend map
There are two ways to run the frontend map the quickest and easiest way is to use the vite dev server and the second way is to use build to create a full production build, the later is only recommended when testing the build pipeline.
#### Vite development server
1. Run the following command in the web folder:

   ```bash
   pnpm run dev
   ```
2. Go to [http://localhost:5173/](http://localhost:5173/) and you should see the map!
3. Color the map by opening a new terminal in the web folder and starting the mockserver with the following command:

   ```bash
   pnpm run mockserver
   ```

#### Vite production build
1. Provide a value for the required environment variables, listed [here](https://github.com/electricitymaps/electricitymaps-contrib/blob/master/web/README.md#building-for-production). These can be set in a [.env](https://vitejs.dev/guide/env-and-mode.html#env-files) file inside the web folder.

2. Run the following command in the web folder:

   ```bash
   pnpm run build
   ```

3. Start the preview server with:
   
   ```bash
   pnpm run preview
   ```
Notes:
   - The backend handles the calculation of carbon emissions.
   - The map data from the mock server provides dummy data under the [public folder](https://github.com/electricitymaps/electricitymaps-contrib/blob/master/mockserver/public).

See [Troubleshooting](https://github.com/electricitymaps/electricitymaps-contrib/wiki/Troubleshooting) for common issues and fixes when building the map locally.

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

