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

_Options for logging_

---
#### `LOG_REQUESTS`

**Default Value**: `true`
<br/>
**Possible Values**: `true`/`false` 

If true, incoming web requests will be logged.

---
#### `LOG_LEVEL`

**Default Value**: `info`
<br/>
**Possible Values**: `silly`/`debug`/`info`/`warn`/`error` 

Controls which log levels are output and which are ignored.  When running in development mode this defaults to `silly`.

---

#### `LOG_FORMAT`

**Default Value**: `default`
<br/>
**Possible Values**: `default`/`json`

Controls how logs are formatted.  The `default` option is colorized and pretty-printed, whereas the `json` option is suitable for ingestion by log collectors.  When running in production mode this defaults to `json`.

---

#### `LOG_TIMESTAMPS`

**Default Value**: `true`
<br/>
**Possible Values**: `true`/`false`

When using `LOGFORMAT=default`, this determines whether or not timestamps are included in the log output.

---

### Server Settings

_General settings that don't fit into other categories_

---

#### `PORT`

**Default Value**: `3001`

Port number that the IEX service listens on.

---

#### `ENCRYPTION_KEY`

**Default Value**: _none_

This key is used to encrypt data at rest in the PostgreSQL database.  It must be compatible with [TweetNaCL's secretbox](https://github.com/dchest/tweetnacl-js).  

To obtain a suitable key, run this:

```bash
npx ts-node -e "import { generateKey } from './packages/backend/src/shared/crypto'; console.log(generateKey());"
```

---

#### `PUBLIC_URL`

**Default Value**: _none_

Specifies the user-facing URL which should be used to access Insights Explorer.  It will be used to configure GitHub webhooks, or displayed in documentation. 

---

#### `APOLLO_SANDBOX`

**Default Value**: `true`
<br/>
**Possible Values**: `true`/`false`

[Apollo Sandbox](https://www.apollographql.com/blog/announcement/platform/apollo-sandbox-an-open-graphql-ide-for-local-development/) is a GraphQL IDE for exploring GraphQL schemas and running queries.  This property enables (or disables) a footer link that loads Apollo Sandbox with the IEX schema link configured.

---

### OAuth Settings

_Configures the OAuth system to provide authorization_

---

#### `OAUTH_PROVIDER`

**Default Value**: `github`
<br/>
**Possible Values**: `github`/`okta`

Switches between different available OAuth providers.

---

#### `OAUTH_SCOPES`

**Default Value**: `user:email,read:user`
<br/>
**Possible Values**: _varies_

Configures which OAuth scopes are requested.  For Okta this should be set to `openid,profile,email,groups`.

---

#### `OAUTH_AUTHORIZE_URL`

**Default Value**: `https://github.com/login/oauth/authorize`
<br/>
**Possible Values**: _varies_

Provides the OAuth provider's authorization URL. IEX will redirect to this URL during the login path.

---

#### `OAUTH_CLIENT_ID`

**Default Value**: _none_
<br/>
**Possible Values**: _varies_

_Short description of variable_

---

#### `OAUTH_CLIENT_SECRET`

**Default Value**: _none_
<br/>
**Possible Values**: _varies_

_Short description of variable_

---

#### `OAUTH_PKCE_ENABLED`

**Default Value**: `false`
<br/>
**Possible Values**: 

_Short description of variable_

---



#### `OAUTH_GITHUB_ACCESS_TOKEN_URL`

**Default Value**: `https://github.com/login/oauth/access_token`
<br/>
**Possible Values**: 

_Short description of variable_

---



#### `OAUTH_OKTA_BASE_URL`

**Default Value**: ``
<br/>
**Possible Values**: 

_Short description of variable_

---

#### `OAUTH_OKTA_ADMIN_GROUPS`

**Default Value**: ``
<br/>
**Possible Values**: 

_Short description of variable_

---



#### `GITHUB_URL`

**Default Value**: ``
<br/>
**Possible Values**: 

_Short description of variable_

---

#### `GITHUB_REST_API_URL`

**Default Value**: ``
<br/>
**Possible Values**: 

_Short description of variable_

---

#### `GITHUB_GRAPHQL_API_URL`

**Default Value**: ``
<br/>
**Possible Values**: 

_Short description of variable_

---

#### `GITHUB_SERVICE_ACCOUNT`

**Default Value**: ``
<br/>
**Possible Values**: 

_Short description of variable_

---

#### `GITHUB_ACCESS_TOKEN`

**Default Value**: ``
<br/>
**Possible Values**: 

_Short description of variable_

---

#### `GITHUB_DEFAULT_ORG`

**Default Value**: ``
<br/>
**Possible Values**: 

_Short description of variable_

---

#### `GITHUB_USE_WEBHOOK`

**Default Value**: `true`
<br/>
**Possible Values**: 

_Short description of variable_

---



#### `CONVERSION_SQS_URL`

**Default Value**: ``
<br/>
**Possible Values**: 

_Short description of variable_

---



#### `ELASTICSEARCH_NODE`

**Default Value**: ``
<br/>
**Possible Values**: 

_Short description of variable_

---

#### `ELASTICSEARCH_MAX_RETRIES`

**Default Value**: `3`
<br/>
**Possible Values**: 

_Short description of variable_

---

#### `ELASTICSEARCH_REQUEST_TIMEOUT`

**Default Value**: `60000`
<br/>
**Possible Values**: 

_Short description of variable_

---

#### `ELASTICSEARCH_INIT_ON_STARTUP`

**Default Value**: `true`
<br/>
**Possible Values**: 

_Short description of variable_

---


 
#### `ELASTICSEARCH_SEARCH_TYPE`

**Default Value**: `query_then_fetch`
<br/>
**Possible Values**: 

_Short description of variable_

---



#### `DB_HOST`

**Default Value**: ``
<br/>
**Possible Values**: 

_Short description of variable_

---

#### `DB_USERNAME`

**Default Value**: ``
<br/>
**Possible Values**: 

_Short description of variable_

---

#### `DB_PASSWORD`

**Default Value**: ``
<br/>
**Possible Values**: 

_Short description of variable_

---

#### `DB_DATABASE`

**Default Value**: `iex`
<br/>
**Possible Values**: 

_Short description of variable_

---

#### `DB_INIT_ON_STARTUP`

**Default Value**: `true`
<br/>
**Possible Values**: 

_Short description of variable_

---

#### `DB_DEBUG`

**Default Value**: `false`
<br/>
**Possible Values**: 

_Short description of variable_

---



#### `S3_BUCKET`

**Default Value**: ``
<br/>
**Possible Values**: 

_Short description of variable_

---

#### `S3_REGION`

**Default Value**: ``
<br/>
**Possible Values**: 

_Short description of variable_

---

#### `S3_ENDPOINT`

**Default Value**: ``
<br/>
**Possible Values**: 

_Short description of variable_

---

#### `S3_FORCE_PATH_STYLE`

**Default Value**: ``
<br/>
**Possible Values**: 

_Short description of variable_

---

#### `S3_CONCURRENCY_LIMIT`

**Default Value**: `10`
<br/>
**Possible Values**: 

_Short description of variable_

---

### External Settings

_Settings that link to external content, e.g. help documentation, chat support._

---

#### `IEX_SCM_URL`

**Default Value**: `https://github.com/ExpediaGroup/insights-explorer`

Contains a link to the source code for Insights Explorer.

---

#### `EXTERNAL_DOC_URL`

**Default Value**: ``
<br/>
**Possible Values**: 

_Short description of variable_

---

#### `EXTERNAL_VIDEOS_URL`

**Default Value**: ``
<br/>
**Possible Values**: 

_Short description of variable_

---

#### `CHAT_PROVIDER`

**Default Value**: ``
<br/>
**Possible Values**: 

_Short description of variable_

---

#### `CHAT_CHANNEL`

**Default Value**: ``
<br/>
**Possible Values**: 

_Short description of variable_

---

#### `CHAT_URL`

**Default Value**: ``
<br/>
**Possible Values**: 

_Short description of variable_

---

### Activity Settings

_Settings related to activities._

---

#### `ACTIVITIES_IGNORE_LOGIN`

**Default Value**: `false`
<br/>
**Possible Values**: `false`/`true`

If `true`, login activities will not be tracked.  When running in development mode this defaults to `true` to avoid unnecessary activity spam.

---

