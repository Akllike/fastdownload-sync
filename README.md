# Fast Download Sync

Small Go utility for scanning configured game-server folders and publishing selected assets to a web-download directory.

## Installation and first run (Linux)

You need Git, Go 1.22 or later, and a web server to serve the files. SQLite is embedded; no separate database server is required.

```bash
git clone https://github.com/Akllike/fastdownload-sync.git
cd fastdownload-sync
go build -o ./fastdownload-sync ./cmd/fastdownload-sync
sudo install -D -m 0755 ./fastdownload-sync /opt/fastdownload-sync/bin/fastdownload-sync
sudo install -d /etc/fastdownload-sync /var/lib/fastdownload-sync /var/www/html/fastdownload
sudo cp -n configs/config.example.yaml /etc/fastdownload-sync/config.yaml
```

Edit `/etc/fastdownload-sync/config.yaml`:

- `sources`: Give each game server a unique `name` and set `path` to its actual `cstrike` directory. For Docker, use the path on the **host**, not the path inside the container. `extensions` selects which files to publish; `exclude` lists patterns to skip.
- `destination`: The directory served by your web server. The destination and source directories must not be nested inside each other.
- `state_file` and `scan_interval`: Set the location of the SQLite state file and the time between full scans (default: `5m`).

Validate the configuration and review the file list before publishing. `scan` does not publish files, but it may create the state database. Run `sync` to publish files once:

```bash
sudo /opt/fastdownload-sync/bin/fastdownload-sync validate
sudo /opt/fastdownload-sync/bin/fastdownload-sync scan
sudo /opt/fastdownload-sync/bin/fastdownload-sync sync
sudo /opt/fastdownload-sync/bin/fastdownload-sync status
```

To use a different YAML file, place `-config /path/to/config.yaml` **before** the command. Use `watch` to keep files in sync continuously. Do not start a second watcher for the same destination.

### Run automatically with systemd

In `deploy/fastdownload-sync.service`, set `ReadOnlyPaths` to match your source directories and `ReadWritePaths` to match the destination and state directories. Replace any example directories that do not exist on your host, such as the Pterodactyl volume path. The service must be able to read the sources and write to the destination and state directories.

```bash
sudo install -m 0644 deploy/fastdownload-sync.service /etc/systemd/system/fastdownload-sync.service
sudo systemctl daemon-reload
sudo systemctl enable --now fastdownload-sync.service
sudo systemctl status fastdownload-sync.service
sudo journalctl -u fastdownload-sync.service -f
```

### Configure FastDL on the game server

Set up your web server to serve `destination` over HTTP(S). With `name: css-main`, a file at `cstrike/maps/custom.bsp` should be available at `https://example.com/fastdownload/css-main/maps/custom.bsp`. Check that URL first, then set the base URL (without `maps/...`) in your game server configuration:

```cfg
sv_downloadurl "https://example.com/fastdownload/css-main"
```

`fastdownload-sync` does not configure your web server, compress assets, or delete published files. In `watch` mode, changes to files that do not pass the filters do not trigger a sync. Periodic full scans still run.

## Current commands

- `fastdownload-sync validate` — validate configuration.
- `fastdownload-sync scan` — list eligible files and SHA-256 hashes.
- `fastdownload-sync sync` — copy new/changed files using a temporary file and atomic rename.
- `fastdownload-sync watch` — synchronize on filesystem events and run a periodic reconciliation scan.
- `fastdownload-sync status` — show tracked file count and last successful run.
- `fastdownload-sync version` — print version.

## Safety

- Only configured source paths and extensions are scanned.
- Symbolic links and non-regular files are rejected or skipped; destination symlinks are never followed.
- Files are verified with SHA-256 before publication.
- Files are never automatically deleted from the destination.
- Run `validate` and `scan` before enabling the systemd service template in `deploy/fastdownload-sync.service`. The service is not installed or enabled automatically.
- The destination path is intentionally not wired into Nginx by this program.

## Configuration

See `configs/config.example.yaml`. The example source path contains a placeholder and must be changed to a real Pterodactyl server UUID before use.

## Runtime behavior

The `watch` command performs an initial synchronization, reacts to filesystem events with a short debounce, and also repeats a full reconciliation at `scan_interval`. It handles SIGINT/SIGTERM for clean shutdown. The SQLite database stores file hashes, sizes, modification times and run history. The scanner avoids re-hashing unchanged files when size and modification time match the saved state. Published file permissions are normalized to 0644.

Published paths follow `destination/source-name/relative-path`. For example, a file at `cstrike/maps/custom.bsp` from source `css-main` is published at `fastdownload/css-main/maps/custom.bsp`. The corresponding server FastDL URL must include `/fastdownload/css-main`; this project does not modify game-server configuration or Nginx.
