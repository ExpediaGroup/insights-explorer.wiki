# Configuration

🎯 The default configuration file can be found here: [`/packages/backend/env/.env`](https://github.com/ExpediaGroup/insights-explorer/blob/main/packages/backend/env/.env).

## Configuring Insights Explorer

Configuration of Insights Explorer is done through environment variables.  Environment variables can be provided in a few different ways depending on how Insights Explorer is being run.

- Default configs are provided in the [`/packages/backend/env/.env`](https://github.com/ExpediaGroup/insights-explorer/blob/main/packages/backend/env/.env) file (and environment-specific overrides)
- Overrides can be included in `.env.local` files
- The `docker-compose.yml` includes a number of configs specific to the local services it runs
- Environment variables can be provided to docker via `-e` or `--env-file`

### Running from Source

Environment files are loaded using the [dotenv-flow](https://github.com/kerimdzhanov/dotenv-flow) library.  Insights Explorer provides base defaults and environment-specific overrides.

Files are loaded in this order, with later values taking precedence:

- The default `.env` file provides base defaults
- _If defined_, `.env.local` provides local overrides
- Environment-specific files load depending on the `NODE_ENV` environment variable: `.env.development`, `.env.production`, `.env.test`
- _If defined_, an environment-specific `.env.*.local` file provides local environment overrides

The `.gitignore` is configured to ignore any `.env*.local` files, so feel free to create `.local` override files without worrying about accidentally committing them~

---

## Configuration Options

### Logging Settings

*Options for logging*

---
#### `LOG_REQUESTS`
**Possible Values:** [`true`]/`false`

If true, incoming web requests will be logged.

---