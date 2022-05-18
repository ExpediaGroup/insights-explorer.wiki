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
**Possible Values**: `trace`/`debug`/`info`/`warn`/`error` 

Controls which log levels are output and which are ignored.  When running in development mode this defaults to `trace`.

---

#### `LOG_FORMAT`

**Default Value**: `pretty`
<br/>
**Possible Values**: `pretty`/`json`/`default` (deprecated)

Controls how logs are formatted.  The `pretty` option is colorized and pretty-printed, whereas the `json` option is suitable for ingestion by log collectors.  When running in production mode this defaults to `json`.

The `default` value is deprecated, and works the same as `pretty`.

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

### Admin Settings

_Settings related to admin access._

---

#### `ADMIN_USERNAMES`

**Default Value**: ``

Allows one or more user names to be provided, separated by semicolons.  If a user's username matches one of the provided names, they will be logged in as an admin.

Applies regardless of how [`OAUTH_PROVIDER`](#oauth_provider) is configured.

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

Allows one or more Okta group names to be provided, separated by semicolons.  If Okta indicates a user is a member of one of the listed groups, that user will be logged in as an admin.

Only applies when [`OAUTH_PROVIDER`](#oauth_provider) is set to `okta`.  Requires Okta to be configured to return a `groups` array.

---

### GitHub Settings

_Settings for connecting to GitHub. By default, Insights Explorer uses [GitHub.com](https://github.com) when no values are configured._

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

### Convertbot Settings

_Settings for using Convertbot.  Note: Convertbot's own settings are not documented here._

---

#### `CONVERSION_SQS_URL`

**Default Value**: ``
<br/>
**Possible Values**: 

_Short description of variable_

---

### Elasticsearch Settings

_Settings for connecting to [Elasticsearch](https://www.elastic.co/elasticsearch/)._

---

#### `ELASTICSEARCH_NODE`

**Default Value**: ``

_Short description of variable_

---

#### `ELASTICSEARCH_MAX_RETRIES`

**Default Value**: `3`

_Short description of variable_

---

#### `ELASTICSEARCH_REQUEST_TIMEOUT`

**Default Value**: `60000`

_Short description of variable_

---

#### `ELASTICSEARCH_INIT_ON_STARTUP`

**Default Value**: `true`
<br/>
**Possible Values**: `true`/`false`

When `true`, the backend service will attempt to create or update Elasticsearch indices whenever it starts.  This can be disabled between updates to improve startup speed.  However this is not recommended as the startup performance benefit is minimal.

---
 
#### `ELASTICSEARCH_SEARCH_TYPE`

**Default Value**: `query_then_fetch`
<br/>
**Possible Values**: `query_then_fetch`/`dfs_query_then_fetch`

In situations when few documents are distributed across many Elasticsearch shards, relevance scoring may be inaccurate.  This can be improved by using `dfs_query_then_fetch`, which uses a pre-query to calculate global frequencies.  This is not recommended for most situations.

For more details please refer to https://www.elastic.co/blog/understanding-query-then-fetch-vs-dfs-query-then-fetch.

---

### Database Settings

_Settings for connecting to the database._

---


#### `DB_HOST`

**Default Value**: ``

_Short description of variable_

---

#### `DB_USERNAME`

**Default Value**: ``

_Short description of variable_

---

#### `DB_PASSWORD`

**Default Value**: ``

_Short description of variable_

---

#### `DB_DATABASE`

**Default Value**: `iex`

_Short description of variable_

---

#### `DB_INIT_ON_STARTUP`

**Default Value**: `true`
<br/>
**Possible Values**: `true`/`false`

When `true`, the backend service will attempt to apply the latest database migrations whenever it starts.  This can be disabled between upgrades to improve startup speed.  However this is not recommended as the startup performance benefit is minimal.

---

#### `DB_DEBUG`

**Default Value**: `false`
<br/>
**Possible Values**: 

_Short description of variable_

---

### S3 Settings

_Settings for connecting to S3 or S3-compatible object storage._

---

#### `S3_BUCKET`

**Default Value**: ``

_Short description of variable_

---

#### `S3_REGION`

**Default Value**: ``

_Short description of variable_

---

#### `S3_ENDPOINT`

**Default Value**: ``

_Short description of variable_

---

#### `S3_FORCE_PATH_STYLE`

**Default Value**: `false`
<br/>
**Possible Values**: `false`/`true`

[Path-style requests are deprecated in S3][path-style], but some S3-compatible APIs may require them (e.g. [MinIO][minio])

[path-style]: https://docs.aws.amazon.com/AmazonS3/latest/userguide/VirtualHosting.html#path-style-access
[minio]: https://github.com/minio/minio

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

### Insight Settings

_Settings related to Insights._

---

#### `INSIGHT_IGNORE_AUTHORS`

**Default Value**: ``

Allows one or more usernames or email addresses to be provided, separated by semicolons.  When syncing an Insight's authors, any authors that match username/email will be ignored.

These authors are ignored globally, in addition to any Insight-specific list of authors to ignore.

Note: changes to this value only take effect when syncing an Insight, so removing an author from an Insight requires a re-sync.

---

#### `EXAMPLES_INIT_ON_STARTUP`

**Default Value**: `false`
<br/>
**Possible Values**: `true`/`false`

When `true`, the backend service will sync Insights from the `packages/examples/insights` folder.  These example Insights are intended for demo or testing purposes.  The sync does not skip existing Insights, and slows down startup significantly, so it's recommended to disable after the initial startup.

Not recommended for production use.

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

