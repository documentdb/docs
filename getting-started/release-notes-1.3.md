---
title: DocumentDB 1.3 Release Notes
description: What's new in DocumentDB 1.3, which gateway and container settings to check before restarting, and how to upgrade from 1.0 or 1.2.
---

# DocumentDB 1.3 release notes

[DocumentDB v1.3-0](https://github.com/documentdb/documentdb/releases/tag/v1.3-0) (**Unreleased**) follows 1.2.

## Where to get it

| Channel | 1.3 version | Platforms |
| --- | --- | --- |
| [Linux packages](prebuilt-packages.md) | Packages `1.3.0`, SQL extension `1.3-0` | Ubuntu 24.04 and RHEL-compatible 9, PostgreSQL 17 and 18, amd64 and arm64 |
| [Container image](../documentdb-local/index.md) | `pg15-1.3.0` through `pg18-1.3.0` | Linux amd64 and arm64 |

On a clean host, the [release installer](prebuilt-packages.md#first-party-packages) with `--version 1.3.0` installs from the release files without configuring a DocumentDB repository. For the PostgreSQL 17 image, pull `ghcr.io/documentdb/documentdb/documentdb-local:pg17-1.3.0`.

In `mongosh`, `db.hello().internal.documentdb_versions` reports `[ '1.3-0', '1.3.0' ]` for the extension and library.

## What's new since 1.2

- **Dynamic cursors** are on by default. If a collection is dropped and recreated or another collection is renamed over it between pages, `getMore` now returns `QueryPlanKilled`. Set `documentdb.enableDynamicCursors = off` to keep the previous cursor behavior.
- **`compact` with `mode: "full"`** now runs a blocking `VACUUM FULL` because `documentdb.enableCompactVacuumFull` defaults to `on`. With no mode, `compact` still runs a regular, non-blocking `VACUUM`.
- **Indexes.** `find` queries with a projection can use index-only scans by default. New indexes track metadata per path where supported, and those indexes reject parallel arrays. New unique indexes can include optional shard-key terms. Existing index definitions are unchanged.
- **Empty arrays** now mark composite indexes as multi-key so index-only scans don't miss documents on array range filters. Rebuild existing composite indexes that already contain empty arrays to apply the fix.
- **Collation** is still off by default. With `documentdb_core.enableCollation = on`, `$addToSet` in `$group` uses the collation to remove duplicates and keeps the original values. Creating an unsharded collection with a collation also requires `documentdb.enable_collation_with_create_collection`. Collated indexes require `documentdb.enableCollationWithNonUniqueOrderedIndexes` and, for unique indexes, `documentdb.enable_collated_unique_indexes`.
- **Change streams.** Support for pre-images is on by default. Use `changeStreamPreAndPostImages` on `create` or `collMod` to enable them for a collection.
- **Password expiry.** `createUser` and `updateUser` accept a BSON date in `customData.validUntil` to set when the password expires.
- **Write errors.** Supported insert and update errors now use wire-protocol error codes, including errors in batched inserts (`documentdb.enable_write_error_code_conversion`, on by default).
- **Regular expressions.** The container image and Linux packages now bundle PCRE2 10.49.
- **Retired settings.** Remove `documentdb.enable_min_max_skip_null_values`, `documentdb.enableSortPushToAccumulatorWithPrefix` and `documentdb.skip_legacy_id_index_stats_check` from your configuration.

## Gateway changes

- **Check your OpenTelemetry environment variables before upgrading.** The shipped `SetupConfiguration.json` no longer sets `TelemetryOptions.Metrics` or `TelemetryOptions.Tracing`. `OTEL_METRICS_ENABLED`, `OTEL_TRACES_ENABLED` and `OTEL_EXPORTER_OTLP_ENDPOINT` now take effect. Metrics and tracing stay off by default. To keep them off regardless of the environment, set `TelemetryOptions.Metrics.Enabled` and `TelemetryOptions.Tracing.Enabled` to `false`.
- New metrics cover the backend connection pools and whether connection attempts succeeded, failed or timed out. `docdb.gateway.operation.duration` now uses explicit histogram buckets.
- **`writeConcern`** is validated. On a single node, `w` values from 2 through 50 return `BadValue`. Values outside 0 to 50, `NaN` and a `wtimeout` above the signed 32-bit maximum return `FailedToParse`.

## Container image changes

- **By default, the image resets the admin password to the supplied value on every start**, including on existing volumes. Use `--create-user false` to keep a password you manage from a client.
- **`PASSWORD_FILE` or `--password-file`** reads a mounted secret and keeps the password out of `docker inspect`. You can't also supply `PASSWORD` or `--password`.
- The image refuses data from a different PostgreSQL major and rejects data paths containing spaces, tabs, newlines, backslashes, `*`, `?` or `[`. It won't create a user named after a built-in role such as `root`. For an existing user with that name, use `--create-user false`.
- Custom init scripts skip volumes that already hold collections. After a script fails, restarting with the scripts mounted leaves the container unhealthy. Use a fresh volume to retry.
- `--enable-telemetry true` now enables gateway metrics over OTLP unless `OTEL_METRICS_ENABLED` is already set. [Usage telemetry](../documentdb-local/index.md#usage-telemetry) remains separate and on by default.

## Upgrading

Back up the data directory or volume before upgrading from 1.0 or 1.2. Downgrades and upgrades from release candidates aren't supported.

- **Packages.** Upgrade the packages and restart PostgreSQL. For a private instance, run `sudo documentdb-setup --pg-version <major> --yes` again with any original `--data-dir`, `--pg-port` and `--no-enable` options. Omit `--admin-user` to keep existing passwords. See [Upgrading to 1.3](prebuilt-packages.md#upgrading-to-13).
- **Containers.** Start the 1.3 image for the same PostgreSQL major on the existing volume. It updates the extensions at startup. See [Upgrading the image](../documentdb-local/index.md#upgrading-the-image).

## Report issues

Open an issue in [documentdb/documentdb](https://github.com/documentdb/documentdb/issues) with your DocumentDB and PostgreSQL versions and either the package versions or the `Release Version` line from `docker logs`.
