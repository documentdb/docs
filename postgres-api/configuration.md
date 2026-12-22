---
title: Configuration
description: Server GUCs and gateway environment variables for configuring DocumentDB 1.2, including the required extended RUM index library, collation, and role management flags.
---

# Configuration

DocumentDB is configured at two layers: the PostgreSQL extension (via GUCs in `postgresql.conf`) and the gateway process (via environment variables or a JSON config file). This page covers the most commonly adjusted settings in DocumentDB 1.2.

## Extension GUCs

`pg_documentdb` exposes tuning and feature-flag settings as PostgreSQL GUCs under the `documentdb.` prefix. Set them in `postgresql.conf`, per session with `SET`, or per role/database with `ALTER ROLE ... SET`.

### Schema validation

| GUC | Default | Description |
| --- | --- | --- |
| `documentdb.enableSchemaValidation` | `on` | Enforces collection `$jsonSchema` validators on write operations. When `off`, a collection's validator is stored but not enforced. |

Collections with a `validator` are enforced on `insert`, `update`, `findAndModify`, and aggregation output stages (`$merge`, `$out`) when the collection's `validationLevel` is not `off` and its `validationAction` is `error`. (A `validationAction` of `warn` is not rejected on the write path, and a write that sets `bypassDocumentValidation` skips enforcement — see `documentdb.enableBypassDocumentValidation`.)

### RUM index library

| GUC | Default | Description |
| --- | --- | --- |
| `documentdb.rum_library_load_option` | `require_documentdb_extended_rum` | Requires the DocumentDB extended RUM library (`pg_documentdb_extended_rum`) on every supported PostgreSQL major version. Set this in `postgresql.conf` and restart PostgreSQL for a change to take effect. |

The package setup wizard and container startup handle the required extension setup. For a manually configured PostgreSQL instance, create both `documentdb` and `documentdb_extended_rum`; `CREATE EXTENSION documentdb CASCADE` does not create `documentdb_extended_rum` automatically. Follow the [package setup guidance](https://documentdb.io/docs/getting-started/packages/) before creating indexes.

Leave this at the default on package and container installs: they also set `documentdb.alternate_index_handler_name = 'extended_rum'`, and with `none` index builds crash the server (and the PostgreSQL 18 image, which ships no upstream `rum` library, doesn't start). On a server you built yourself, `none` loads the upstream `rum` library instead, which must be installed. `prefer_documentdb_extended_rum` falls back to `rum` only when the extended library loads but lacks its index handler; if the library itself is missing, PostgreSQL still fails to start.

### Non-blocking unique index builds

| GUC | Default | Description |
| --- | --- | --- |
| `documentdb.enableNonBlockingUniqueIndexBuild` | `on` | Builds unique ordered indexes without holding a long write lock, using `CREATE INDEX CONCURRENTLY` with post-processing to register the exclusion constraint and validate existing rows. |

When enabled, creating a unique ordered index on an existing collection no longer blocks concurrent writes for the duration of the build.

### Collation

Enable the settings for the collation features you use. Command collation needs only the `documentdb_core` setting. To use collated indexes, also enable ordered-index collation. Collated unique indexes need both unique-index settings in addition to ordered-index collation.

| GUC | Description |
| --- | --- |
| `documentdb_core.enableCollation` | Enables the `collation` option on supported queries, aggregations, and writes. |
| `documentdb.enableCollationWithNonUniqueOrderedIndexes` | Enables collation on supported ordered indexes, both non-unique and unique. |
| `documentdb.enable_collated_unique_indexes` | Enables collated unique indexes. |
| `documentdb.enable_composite_unique_optional_key` | Enables optional-key support required by collated unique indexes. |

Collated indexes require the [extended RUM library](#rum-index-library). `distinct`, `findAndModify`, and `update` accept collation starting with extension version `1.2-0`. Some aggregation stages still don't support it; see [Limitations in 1.2](../getting-started/collation.md#limitations-in-12).

Follow the [collation setup](../getting-started/collation.md#enable-collation) to apply and verify the settings. They must take effect in the gateway's PostgreSQL sessions, not just the `psql` session where you configure them.

### Off-by-default feature flags

These flags gate functionality that is otherwise silently unavailable — in each case the command still succeeds, so the symptom is a missing effect rather than an error.

| GUC | Default | Description |
| --- | --- | --- |
| `documentdb.enableCompactVacuumFull` | `off` | Allows `compact` with `mode: "full"`, the blocking `VACUUM FULL` that returns space to the operating system. While `off`, that mode returns `{ "ok": 1, "bytesFreed": 0 }` without doing any work. The default `standard` mode, a plain `VACUUM` that normally allows concurrent reads and writes, runs regardless. |
| `documentdb.enablePreImages` | `off` | Allows the `changeStreamPreAndPostImages` collection option. While `off`, `create` and `collMod` reject that option. |
| `documentdb.indexBuildsScheduledOnBgWorker` | `off` | Drains the background index build queue from a PostgreSQL background worker instead of a pg_cron job. Leave `off` where pg_cron is configured and working; turn it on where pg_cron cannot run the job, otherwise queued index builds never start. |

### Role management flags

Unlike the flags above, these two produce an error rather than a missing effect, so a caller sees the failure immediately.

| GUC | Default | Description |
| --- | --- | --- |
| `documentdb.enableRoleCrud` | `off` | Enables custom roles through the data plane. When `on`, `createRole` creates the role and records it in the `documentdb_api_catalog.roles` table, and `dropRole` drops only roles recorded there. While `off`, `create_role`, `drop_role`, and `roles_info` each raise before doing any work, for example "The CreateRole command is currently unsupported." `update_role` is not implemented either way and always raises "UpdateRole command is not supported in preview." |
| `documentdb.enableRolesAdminDBCheck` | `on` | Requires the wire-protocol role commands to be issued against the `admin` database, raising "CreateRole must be called from 'admin' database." otherwise. The user management commands are governed separately by `documentdb.enableUsersAdminDBCheck`, which is `off` by default. |

## Gateway configuration

The gateway (`pg_documentdb_gw`) reads its settings from a JSON configuration file and/or `DOCUMENTDB_*` environment variables. Environment variables override the JSON file, which makes them convenient for systemd-managed and container deployments.

> **Note:** The packaged gateway service — its systemd unit and per-major `gateway.env` file — is published as a release asset (`documentdb-gateway`, together with `documentdb-common`, which owns the unit templates). The `DOCUMENTDB_*` settings below apply to that packaged service, to the `documentdb-gateway` binary directly (which the `documentdb-local` container image configures internally), and to downstream packaging that installs its own unit. On a packaged install, `documentdb-setup` writes the managed block in `/etc/documentdb/local/<major>/gateway.env`; edits outside that block are preserved, but the managed block is rebuilt whenever the wizard re-runs.

| Environment variable | Purpose |
| --- | --- |
| `DOCUMENTDB_PG_URL_FILE` | Path to a file containing the PostgreSQL connection URL, read at startup. For package-managed installs the URL must not contain a password — the gateway connects over a local Unix socket using peer/trust authentication. |
| `DOCUMENTDB_LISTEN_ADDR` | Address the gateway listens on, in `host:port` or `:port` form (for example `:10260`). |
| `DOCUMENTDB_TLS_CERT_FILE` | Path to the TLS certificate file. |
| `DOCUMENTDB_TLS_KEY_FILE` | Path to the TLS private key file. |
| `DOCUMENTDB_TLS_AUTO_GENERATE` | When `true`, auto-generate a self-signed certificate if no cert/key files are provided. |
| `DOCUMENTDB_TLS_STATE_DIR` | Directory where an auto-generated certificate/key is written and re-read on restart (defaults to `/var/lib/documentdb-gateway/tls`). When that directory is not writable — as in the `documentdb-local` container image — the gateway falls back to a per-user state directory under `$HOME/.local/state` and logs the path it chose. |
| `DOCUMENTDB_LOG_LEVEL` | Log level for the gateway's tracing subscriber (for example `info`, `debug`). |

For systemd-managed installs these are typically set through the unit's `EnvironmentFile` (for example `gateway.env`).

### Connectivity check

The gateway binary provides a `check` subcommand that acts as a post-install connectivity probe:

```bash
documentdb-gateway check [--config <path>]
```

It connects to the configured PostgreSQL backend, runs the same startup validation as the service-start path, and reports the installed `documentdb` extension version. It exits `0` on success and `1` on failure (printing a human-readable message and a hint on stderr), which makes it suitable for post-install smoke tests and health checks.
