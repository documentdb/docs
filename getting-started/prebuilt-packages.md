---
title: Pre-built Packages
description: Install the complete DocumentDB stack with a setup wizard, or choose individual PostgreSQL and gateway packages. Includes PGDG and source-build options.
---

# Pre-built Packages

Install a complete MongoDB-compatible service, or add only the components you need to a PostgreSQL instance you manage. Since v0.116, DocumentDB's packages include a setup wizard, administrator tools, and systemd integration.

Get first-party packages from [documentdb.io](https://documentdb.io/packages), extension packages from [PGDG](#pgdg-extension-packages), or [build packages for another target](#community-builds) with the provided scripts.

## Choose an installation path

| You want | Installation |
| --- | --- |
| A working DocumentDB instance with minimal setup | **[Stand-alone stack](#set-up-and-connect), recommended:** install `documentdb` and run the wizard. |
| MongoDB-compatible access to a PostgreSQL instance you manage | [Extension + gateway](#add-a-gateway): configure the components separately and retain your PostgreSQL service lifecycle. |
| DocumentDB through SQL, without a gateway | [Extension only](#extension-only-installation): install the extension and optional administrator tools. |

## First-party packages

See the [1.3 release notes](release-notes-1.3.md) for what's new in [`v1.3-0`](https://github.com/documentdb/documentdb/releases/tag/v1.3-0). First-party CI builds and tests the full stack on these platforms.

| Distribution | PostgreSQL | Architectures |
| --- | --- | --- |
| Ubuntu 24.04 (DEB) | 17, 18 | amd64, arm64 |
| RHEL-compatible 9 (RPM) | 17, 18 | x86_64, aarch64 |

Ubuntu 24.04 with PostgreSQL 18 is the recommended default. Other targets may be available through PGDG or the build scripts; they are not part of this hosted matrix.

To install **1.3.0** on a clean systemd host, download the installer from the release and pin the version. This works before the package channels carry 1.3.

```sh
curl -fsSLo documentdb-install.sh https://github.com/documentdb/documentdb/releases/download/v1.3-0/install.sh &&
sudo sh documentdb-install.sh --version 1.3.0
```

The installer uses PostgreSQL 18 by default. Use `--pg-major 17` for PostgreSQL 17. Run it with `sudo` to avoid a separate `sudo -v` password prompt.

The [installer on documentdb.io](https://documentdb.io/install.sh) also lets you choose a release.

| Command | Installs | Later `apt upgrade` / `dnf upgrade` |
| --- | --- | --- |
| `sudo sh documentdb-install.sh` | The channel the host already follows, otherwise `latest` | Follows that channel |
| `sudo sh documentdb-install.sh --stable` | The `stable` channel, which can lag `latest` | Follows `stable` |
| `sudo sh documentdb-install.sh --version 1.3.0` | Exactly 1.3.0 from GitHub, verified against `SHA256SUMS` | No automatic DocumentDB upgrades because the installer configures no DocumentDB repository |

Use `--version latest` or `--stable` to select a channel explicitly. The installer refuses to rewrite an existing channel. You can remove the repository file to switch channels before installing DocumentDB. On an installed host, [edit the repository entry](#choose-the-package-source).

You can pin a release from 1.0.0 on. `1.3-0`, `v1.3-0` and `1.3` also select `1.3.0`. The installer refuses a pin if a DocumentDB repository is configured or if the shared packages or those for the selected PostgreSQL major are at another version.

The installer asks you to confirm the plan and choose the admin password. For an unattended install, store one line of UTF-8 text without control characters in a protected file.

```sh
printf 'DocumentDB admin password: '; IFS= read -r -s PW; echo
printf '%s\n' "$PW" | sudo install -m 600 /dev/stdin /root/documentdb-admin.pw
sudo sh documentdb-install.sh --version 1.3.0 --yes \
  --admin-password-file /root/documentdb-admin.pw --accept-external-listen
```

`--accept-external-listen` acknowledges that the gateway listens on all interfaces. Use `--admin-user` or `--listen-port` to change the defaults (`admin` and `10260`).

Use `--dry-run` to preview the plan, `--packages-only` to skip setup, or `--no-enable` to configure the instance without starting or enabling the gateway. For an existing installation, see [Upgrading to 1.3](#upgrading-to-13).

## Set up and connect

These manual steps are for a **new stand-alone installation**. If your repository doesn't yet offer 1.3, [install the release files](#install-from-downloaded-assets) in place of step 1.

### 1. Install the stack

Use the [Package Finder](https://documentdb.io/packages) or [Linux Packages Quick Start](https://documentdb.io/docs/getting-started/packages/) to configure the repositories for your distribution and architecture. First-party packages depend on PostgreSQL and extensions from PGDG; EL9 also needs EPEL and CRB / CodeReady Builder.

With the repositories configured, install the stack on Ubuntu:

```bash
sudo apt install documentdb
```

On EL9, use `sudo dnf install documentdb`. Both `documentdb` (the PG18 default) and `documentdb-18` (used by the Package Finder) install the complete stack.

### 2. Run the setup wizard

> The gateway listens on all interfaces by default. Restrict access to port `10260` before setup on a network-accessible host; use a trusted certificate before allowing remote clients.

```bash
sudo documentdb-setup --pg-version 18 --use-new-postgres-instance --admin-user admin
```

The wizard prompts for the admin password, creates a private PostgreSQL 18 instance, configures extensions and the admin user, and starts the gateway. On systemd hosts it also enables the stack at boot.

### 3. Connect

Install [mongosh](https://www.mongodb.com/docs/mongodb-shell/install/) separately, then connect interactively:

```bash
mongosh localhost:10260 --authenticationMechanism SCRAM-SHA-256 \
  --tls --tlsAllowInvalidCertificates -u admin -p
```

Enter the password set in the wizard, then run:

```javascript
db.runCommand({ ping: 1 })
```

The local example accepts the generated self-signed certificate. A bare `-p` prompts for a password; non-interactive scripts must supply a password explicitly. `db.version()` reports the MongoDB version DocumentDB is compatible with, not the DocumentDB version; see [Check the version](#check-the-version).

### Optional setup controls

| Requirement | How |
| --- | --- |
| Use PostgreSQL 17 | Install `documentdb-17` and use `--pg-version 17`. The wizard requires the stand-alone package for each major. The extension package `postgresql-17-documentdb` alone won't work. |
| Preview changes | Add `--dry-run` before applying setup. |
| Change the gateway port | Add `--listen-port 27017`, or another unused port. |
| Load sample data | Add `--load-sample-data` to load [StoreData](https://documentdb.io/docs/documentdb-local/#built-in-sample-data); requires `mongosh`. |
| Automate setup | Use `--yes` with `--admin-password-file /path/to/protected-file` (mode `0600`) or `--admin-password-stdin`. |
| Adopt an existing local PostgreSQL instance | Replace `--use-new-postgres-instance` with `--target-postgres-instance 18/main`; review the proposed changes and plan PostgreSQL restarts. |

Inspect state with `sudo documentdb-setup --pg-version 18 --status`. On systemd, restart this stack with `sudo systemctl restart documentdb-local@18.target`; adopted PostgreSQL retains its own lifecycle. See [Operating a package install](https://documentdb.io/docs/linux-packages/) for TLS and other operational guidance.

### Remove the stack

On systemd hosts, `apt remove documentdb-18` stops the instance. Reinstalling the package re-enables `documentdb-local@18.target` only if it was enabled before removal. Purging keeps the `documentdb-gateway` system account so the retained gateway files still have an owner.

| Command | Setup state | Data in `/var/lib/documentdb-local/18/data` |
| --- | --- | --- |
| `apt remove documentdb-18` | Kept | Kept |
| `documentdb-setup --pg-version 18 --restore` | Removed | Kept |
| `apt purge documentdb-18` or `dnf remove documentdb-18` | Removed | Kept |
| `documentdb-local-reset --pg-version 18 --confirm-destroy` | Removed | Removed |

**To reuse the data after a purge or `--restore`**, install `documentdb-18` if needed and run `sudo documentdb-setup --pg-version 18`. Pass the original `--data-dir` for a custom directory. The clean-host installer refuses leftover data without setup state.

The wizard asks before reusing the databases and setting the admin password you supply. For unattended reuse, pass `--admin-user`, `--admin-password-file` and `--yes`. With `--yes`, the wizard warns and proceeds without confirmation.

**To start empty**, back up your data and run `sudo documentdb-local-reset --pg-version 18 --confirm-destroy` before purging the packages. The reset is irreversible and applies only to a private instance. It ships in `documentdb-common` and can find a custom data directory only while the setup state still exists.

## What each release publishes

`N` is the PostgreSQL major version. The package manager installs the dependencies of your selected package.

| Package | Purpose |
| --- | --- |
| `documentdb` | Convenience meta package selecting `documentdb-18`; also provides the `documentdb-local.target` alias. |
| `documentdb-N` | Complete stand-alone stack for major N; owns its systemd lifecycle. |
| `postgresql-N-documentdb` (DEB) / `postgresqlN-documentdb` (RPM) | Extension libraries and SQL files only; does not configure existing PostgreSQL instances. |
| `documentdb-postgresql-tools` | `documentdb-tune`, `documentdb-createcluster`, `documentdb-register-gateway`, and `documentdb-gateway-admin`. |
| `documentdb-gateway` | MongoDB wire-protocol runtime and its service; does not configure PostgreSQL. |
| `documentdb-common` | Shared wizard, service templates, helpers, and sample data, pulled in by `documentdb-N`. |

## Extension-only installation

This **alternative** uses first-party packages on Ubuntu 24.04 with an administrator-managed PostgreSQL 18 cluster named `main`. Install only the extension and tools, not `documentdb` or `documentdb-N`:

```bash
sudo apt install postgresql-18-documentdb documentdb-postgresql-tools
sudo documentdb-tune --pg-version 18 --cluster main --dry-run
```

Review the proposed configuration, then apply it during a suitable restart window:

```bash
sudo documentdb-tune --pg-version 18 --cluster main --yes &&
sudo systemctl restart postgresql@18-main &&
sudo -u postgres /usr/bin/psql --cluster 18/main -d postgres -v ON_ERROR_STOP=1 \
  -c "CREATE EXTENSION IF NOT EXISTS documentdb CASCADE;" \
  -c "CREATE EXTENSION IF NOT EXISTS documentdb_extended_rum CASCADE;"
```

Both extension statements are required after the restart; `CASCADE` does not create `documentdb_extended_rum`. Adjust the major and cluster name for your instance. For other layouts, follow the restart and connection commands printed by `documentdb-tune`.

For a **new** Debian/Ubuntu cluster, `sudo documentdb-createcluster 18 docdb --start` combines cluster creation, tuning, startup, and extension creation. Choose a cluster name that does not already exist.

### Add a gateway

After the extension-only steps, install and register a gateway. Store the admin password in a protected file (mode `0600`) and substitute its path below:

```bash
sudo apt install documentdb-gateway
sudo documentdb-register-gateway --target-postgres-instance 18/main \
  --admin-user admin --admin-password-file /path/to/admin-password --yes
sudo systemctl reload postgresql@18-main
sudo systemctl enable --now documentdb-gateway
```

Registration configures authentication and the admin user. Connect with `mongosh` as above. This path uses `documentdb-gateway.service`, not the stand-alone target, and requires PostgreSQL on the **same host**; remote TCP/password backends are not supported by package-managed registration.

## PGDG extension packages

DocumentDB is also included in the **PostgreSQL Global Development Group (PGDG) APT repository**, with packaging maintained by the Debian PostgreSQL team. This is an extension-only distribution: it does not include the first-party gateway, setup wizard, or administrator tools.

As of **2026-11-15**, PGDG publishes DocumentDB **1.2** (extension `1.2-0`, package version `1.2-0-1.pgdg…`) for PostgreSQL **15-18** on Debian 13 (`trixie-pgdg`), Debian 14 (`forky-pgdg`, testing) and Ubuntu 26.04 (`resolute-pgdg`), including **amd64 and arm64**, and on Ubuntu 26.10 (`stonking-pgdg`) for amd64 only. PGDG builds can lag first-party releases, and its targets differ from the first-party matrix; check the [PGDG package pool](https://apt.postgresql.org/pub/repos/apt/pool/main/d/documentdb/) for what it publishes now.

For a new installation, follow the PGDG repository setup instructions for [Debian](https://www.postgresql.org/download/linux/debian/#apt) or [Ubuntu](https://www.postgresql.org/download/linux/ubuntu/#apt), then inspect the candidate for your chosen PostgreSQL major version:

```bash
sudo apt update
apt-cache policy postgresql-18-documentdb
```

If the candidate is `1.2-0-1.pgdg…` or later, install it:

```bash
sudo apt install postgresql-18-documentdb
```

Configure PostgreSQL and create the extensions for that packaged version separately; the first-party helper commands above do not apply. Do not use another distribution's repository to obtain a missing package, or treat a provider switch as an in-place upgrade.

An earlier PGDG installation upgrades in place; the 1.2 package carries the upgrade scripts for every version PGDG has published, 0.108 on. Back up first; there is no downgrade. Stop applications and any gateway you run, and keep them stopped until the extensions are updated. The commands below use PostgreSQL 18, cluster `main` and database `postgres`: substitute yours throughout, and update every database where you created the extensions.

Upgrade the package and check where `shared_preload_libraries` is set:

```bash
sudo apt update && sudo apt install --only-upgrade postgresql-18-documentdb
sudo -u postgres psql --cluster 18/main -d postgres -Atc \
  "SELECT setting, sourcefile FROM pg_settings WHERE name = 'shared_preload_libraries';"
```

If `pg_documentdb_extended_rum` isn't listed (it may be missing on 0.116 and older), add it next to the existing `pg_cron, pg_documentdb_core, pg_documentdb` in the file shown, usually `/etc/postgresql/18/main/postgresql.conf`; a value set with `ALTER SYSTEM` lives in `postgresql.auto.conf` and overrides it. DocumentDB [loads the library only from there](#extension-and-gateway-on-your-own-postgresql), and when `documentdb_extended_rum` already exists the extension update succeeds without it while index builds fail later. Then restart PostgreSQL either way, so it loads the new libraries, and confirm all four are listed:

```bash
sudo systemctl restart postgresql@18-main &&
sudo -u postgres psql --cluster 18/main -d postgres -Atc "SHOW shared_preload_libraries;"
```

Then update the extensions, and check the package, extension and library versions; PGDG has no gateway for the `mongosh` check below:

```bash
sudo -u postgres psql --cluster 18/main -d postgres -1 -v ON_ERROR_STOP=1 \
  -c "ALTER EXTENSION documentdb_core UPDATE;" \
  -c "ALTER EXTENSION documentdb UPDATE;" \
  -c "CREATE EXTENSION IF NOT EXISTS documentdb_extended_rum CASCADE;" \
  -c "ALTER EXTENSION documentdb_extended_rum UPDATE;"
dpkg-query -W -f='${Version}\n' postgresql-18-documentdb
sudo -u postgres psql --cluster 18/main -d postgres -At \
  -c "SELECT extname, extversion FROM pg_extension WHERE extname LIKE 'documentdb%';" \
  -c "SELECT documentdb_api.binary_version();"
```

Expect package `1.2-0-1.pgdg…`, `1.2-0` for every extension and library `1.2.0`.

A host on PGDG's `1.0~RC1` is offered `1.2-0` by `apt upgrade`, but upgrading a release candidate isn't supported. Check `dpkg-query` before upgrading: RC1 already reports extension `1.0-0` and library `1.0.0`, so only the package version tells it apart from 1.0, and newer libraries don't repair data the RC wrote. Move the data to a fresh 1.2 instance instead. `mongodump` and `mongorestore` need a MongoDB-compatible gateway in front of both instances, which PGDG doesn't ship.

## Community builds

No package for your target? The supplied scripts build DEB or RPM packages with Docker; select the distribution and PostgreSQL major version rather than writing packaging files yourself.

Use a Linux build environment with Git, Docker, Bash 4+, and GNU utilities, on the target architecture. For example, build the extension for Debian 12 and PostgreSQL 18:

```bash
git clone --depth 1 --branch v1.3-0 https://github.com/documentdb/documentdb.git
cd documentdb
./packaging/build_packages.sh --os deb12 --pg 18 --version 1.3.0 --output-dir packages
```

Pass `--version 1.3.0` explicitly, so the packages carry the release version.

For the full stand-alone DEB set, make `dpkg-deb` available on the build host, then build the gateway and shared packages:

```bash
./packaging/gateway/build_gateway_packages.sh --os deb12 --pg 18 \
  --version 1.3.0 --output-dir packages
./packaging/build_extra_packages.sh --type deb --pg 18 \
  --version 1.3.0 --output-dir packages
```

Outputs go into `packages/`. RPM extras instead require host `rpmbuild` and applicable RPM macros. The [versioned packaging guide](https://github.com/documentdb/documentdb/blob/v1.3-0/packaging/README.md) lists targets, prerequisites, and clean-install checks.

Validate builds for targets outside the first-party CI matrix in your environment. PostgreSQL 15 is extension-only; package-managed gateway setup requires PostgreSQL 16 or newer.

## Download and verify

Use release assets when you need an exact first-party version rather than a repository install. Each release publishes its Linux packages with `SHA256SUMS` and `manifest.txt`.

```bash
gh release download v1.3-0 -R documentdb/documentdb -D pkgs && cd pkgs && sha256sum -c SHA256SUMS
```

This downloads all formats, architectures, and PostgreSQL major versions. Install only the matching subset below, not every downloaded file.

## Install from downloaded assets

Enable the dependency repositories first: PGDG, plus EPEL and CRB / CodeReady Builder on EL9. Pass the matching local files to **one** `apt` or `dnf` command so dependencies resolve in the same transaction.

These examples install `documentdb-18` and its dependencies; the optional `documentdb` meta package is not needed.

### DEB (Ubuntu 24.04, PostgreSQL 18, amd64)

For arm64, replace `amd64` with `arm64`. Only the gateway and extension files are architecture-specific.

```bash
sudo apt install ./ubuntu24.04-documentdb-18_1.3.0_all.deb \
                 ./ubuntu24.04-documentdb-common_1.3.0_all.deb \
                 ./ubuntu24.04-documentdb-postgresql-tools_1.3.0_all.deb \
                 ./ubuntu24.04-documentdb-gateway_1.3.0_amd64.deb \
                 ./ubuntu24.04-postgresql-18-documentdb_1.3-0_amd64.deb
```

### RPM (RHEL-compatible 9, PostgreSQL 18, x86_64)

For arm64, replace `x86_64` with `aarch64`; leave `noarch` files unchanged.

```bash
sudo dnf install ./documentdb-18-1.3.0-1.noarch.rpm \
                 ./documentdb-common-1.3.0-1.noarch.rpm \
                 ./documentdb-postgresql-tools-1.3.0-1.noarch.rpm \
                 ./documentdb-gateway-1.3.0-1.el9.x86_64.rpm \
                 ./rhel9-postgresql18-documentdb-1.3.0-1.el9.x86_64.rpm
```

For PostgreSQL 17, replace the two PostgreSQL-specific files with their `17` equivalents; the shared packages stay the same. The `documentdb` meta package always selects PG18.

For extension-only use, install the extension and tools files, then [configure PostgreSQL](#extension-only-installation). For a full stack, [run the wizard](#2-run-the-setup-wizard) with the installed major: use `--pg-version 17` for PG17.

Filename prefixes such as `ubuntu24.04-` and `rhel9-` identify release assets. The DEB extension version is `1.3-0` and the other DEB packages use `1.3.0`. RPMs use `1.3.0-1` for `noarch` packages and `1.3.0-1.el9` for architecture-specific packages.

### Offline / air-gapped

Release assets do not include the full dependency set. Stage PostgreSQL, its required extensions, and all other dependencies on a connected machine of the **same distro, release, and architecture**. Include dependencies already installed on the staging machine. Follow [Offline / air-gapped install](https://documentdb.io/docs/linux-packages/offline/) to serve the bundle as a local repository.

## Upgrading to 1.3

Back up the data directory first. You can upgrade 1.0 or 1.2 in place on the same PostgreSQL major. Downgrades aren't supported.

Upgrade all DocumentDB packages together. The packages restart an active gateway. You still need to restart PostgreSQL to load the new libraries and update the extensions in each database.

Hosts that ran a release candidate have no supported upgrade path. Install 1.3 on a fresh host and move the data with `mongodump` and `mongorestore`.

### Choose the package source

If you pinned a release with `--version`, installed from release files, or your channel doesn't yet offer 1.3, [download and verify the 1.3 files](#download-and-verify). [Install the matching files](#install-from-downloaded-assets) in place of the repository upgrade below. Running the installer again won't upgrade an existing installation.

Hosts on `latest` can use a normal package upgrade once that channel carries 1.3. The 1.0 installer and `--stable` select `stable`. To switch an installed host from `stable` to `latest`, edit the repository entry for your distribution.

```bash
# Debian / Ubuntu
sudo sed -i 's# stable ubuntu24$# latest ubuntu24#' /etc/apt/sources.list.d/documentdb.list

# RHEL-compatible 9
sudo sed -i 's#^baseurl=https://documentdb.io/rpm/rhel9$#baseurl=https://documentdb.io/rpm/latest/rhel9#' /etc/yum.repos.d/documentdb.repo
```

### Gateway configuration

The packaged `/etc/documentdb/gateway/SetupConfiguration.json` changed in 1.3. On Ubuntu, if you edited it, `dpkg` prompts during the upgrade. Without a terminal it can fail with `end of file on stdin at conffile prompt` and leave packages unconfigured. To keep your file on an unattended repository upgrade, use the following command.

```bash
sudo apt update &&
sudo DEBIAN_FRONTEND=noninteractive apt-get upgrade -y \
  -o Dpkg::Options::=--force-confdef -o Dpkg::Options::=--force-confold
```

For downloaded files, pass the same two `-o` options to `apt-get install`. The new default is saved as `SetupConfiguration.json.dpkg-dist`. If the upgrade already stopped at the prompt, run `sudo dpkg --force-confold --configure -a`. On EL9, RPM keeps edited files without prompting (`%config(noreplace)`).

The 1.3 gateway configuration leaves metrics and traces off unless you enable them. Set `OTEL_METRICS_ENABLED=true` or `OTEL_TRACES_ENABLED=true` and point `OTEL_EXPORTER_OTLP_ENDPOINT` at your collector. For a stand-alone instance, put these settings in `/etc/documentdb/local/<major>/gateway.env` outside the managed block before restarting.

Keys in `TelemetryOptions` override matching environment variables. For example, if `--force-confold` kept the 1.2 file, `TelemetryOptions.Metrics.Enabled` set to `false` still overrides `OTEL_METRICS_ENABLED=true`. Remove the matching JSON keys to use the environment settings.

### Stand-alone stack

If you're upgrading from a repository and haven't already run the unattended upgrade above, use your distribution's package manager.

```bash
# Debian / Ubuntu
sudo apt update && sudo apt upgrade

# RHEL-compatible 9
sudo dnf upgrade
```

After installing the packages from either source, follow the two steps printed by `documentdb-18`. For the default private PostgreSQL 18 instance, restart the stack and run setup again.

```bash
sudo systemctl restart documentdb-local@18.target &&
sudo documentdb-setup --pg-version 18 --yes
```

- Repeat any `--data-dir` and `--pg-port` options you used at setup. For PostgreSQL 17, use `17` throughout. If both majors are installed, finish the upgrade for each.
- If you used `--no-enable`, restart `documentdb-postgresql@18.service` instead of the target and pass `--no-enable` again to keep the gateway down. Without systemd, use the `pg_ctl` command printed by the package.
- The wizard updates `documentdb_core`, `documentdb` and `documentdb_extended_rum`. Omit `--admin-user` to keep the admin users and their passwords. Supplying it resets that user's password. `--yes` skips confirmation prompts so the command works without a terminal.

### Extension and gateway on your own PostgreSQL

For an adopted instance (`--target-postgres-instance`), restart its own PostgreSQL service after upgrading the packages and run the `ALTER EXTENSION` statements below in the `postgres` database.

For an extension and gateway installed separately, stop the gateway, upgrade the packages, restart PostgreSQL and update the extensions in each database where you created them. The order matters because `ALTER EXTENSION` doesn't update dependencies. This example uses the Ubuntu repository and a cluster named `main`.

```bash
sudo systemctl stop documentdb-gateway &&
sudo apt update && sudo apt install --only-upgrade postgresql-18-documentdb \
  documentdb-postgresql-tools documentdb-gateway &&
sudo systemctl restart postgresql@18-main &&
sudo -u postgres /usr/bin/psql --cluster 18/main -d postgres -1 -v ON_ERROR_STOP=1 \
  -c "ALTER EXTENSION documentdb_core UPDATE;" \
  -c "ALTER EXTENSION documentdb UPDATE;" \
  -c "ALTER EXTENSION documentdb_extended_rum UPDATE;" &&
sudo systemctl start documentdb-gateway
```

Leave out the gateway commands if you installed only the extension. Include the last `ALTER EXTENSION` only if `documentdb_extended_rum` is installed. `-1` runs the statements as one transaction, so a failure leaves every extension at its old version, and the gateway starts again only on success. Keep `pg_documentdb_extended_rum` in `shared_preload_libraries`.

### Check the version

Connect with `mongosh` and run:

```javascript
db.hello().internal.documentdb_versions
```

Expect `[ '1.3-0', '1.3.0' ]`. The first value is the installed extension version and the second is the loaded library version. If the first is still `1.0-0` or `1.2-0`, the extensions weren't updated. See [`hello`](https://documentdb.io/docs/reference/commands/diagnostic/hello/).

### Containers

A newer DocumentDB Local image updates the extensions on an existing data volume when it starts. See [Upgrading the image](../documentdb-local/index.md#upgrading-the-image).

## Retired targets

The hosted matrix excludes PostgreSQL 15/16, Debian 11/12/13, Ubuntu 22.04, and RHEL-compatible 8. Since v0.116, older packages for retired targets are not carried forward, including PG16 extensions formerly hosted for Ubuntu 24.04 and EL9. Existing installations keep running, but cannot update or reinstall those packages from documentdb.io.

For older installations, use matching [GitHub release assets](https://github.com/documentdb/documentdb/releases), including their dependencies, or consider PGDG and source builds where available. Changing provider or platform requires compatibility and recovery planning; it is not an automatic migration.

Retired URLs retain empty signed metadata so package-manager refreshes do not disrupt unrelated operations. If a host will no longer use first-party packages, remove its DocumentDB repository entry. This removes neither packages nor data; keep PGDG if other packages still use it.

```bash
# Debian / Ubuntu
sudo rm -f /etc/apt/sources.list.d/documentdb.list
sudo apt update

# RHEL-compatible
sudo rm -f /etc/yum.repos.d/documentdb.repo
sudo dnf clean all
```

## Container image

For macOS, Windows, or a container-based installation, follow [DocumentDB Local](../documentdb-local/index.md). Release 1.3 provides Linux amd64 and arm64 images for PostgreSQL 15 to 18. Use a versioned tag for a reproducible setup.
