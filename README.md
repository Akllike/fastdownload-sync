# Fast Download Sync

Small Go utility for scanning configured game-server folders and publishing selected assets to a web-download directory.

## Установка и первый запуск (Linux)

Понадобятся Git, Go 1.22 или новее и веб-сервер для раздачи файлов. SQLite входит в состав программы, отдельный сервер БД не нужен.

```bash
git clone https://github.com/Akllike/fastdownload-sync.git
cd fastdownload-sync
go build -o ./fastdownload-sync ./cmd/fastdownload-sync
sudo install -D -m 0755 ./fastdownload-sync /opt/fastdownload-sync/bin/fastdownload-sync
sudo install -d /etc/fastdownload-sync /var/lib/fastdownload-sync /var/www/html/fastdownload
sudo cp -n configs/config.example.yaml /etc/fastdownload-sync/config.yaml
```

Откройте `/etc/fastdownload-sync/config.yaml` и настройте:

- `sources`: для каждого сервера задайте своё `name` и реальный `path` до папки `cstrike`. Для Docker указывайте путь **на хосте**, а не внутри контейнера. `extensions` определяет, какие файлы публиковать, `exclude` — какие пропускать.
- `destination`: каталог, который раздаёт веб-сервер. Он не должен находиться внутри источника, и наоборот.
- `state_file` и `scan_interval`: где хранить состояние SQLite и как часто делать полную сверку (по умолчанию `5m`).

Сначала проверьте настройки и список файлов. `scan` ничего не публикует, но может создать файл состояния. `sync` запускает разовую публикацию:

```bash
sudo /opt/fastdownload-sync/bin/fastdownload-sync validate
sudo /opt/fastdownload-sync/bin/fastdownload-sync scan
sudo /opt/fastdownload-sync/bin/fastdownload-sync sync
sudo /opt/fastdownload-sync/bin/fastdownload-sync status
```

Чтобы использовать другой YAML, укажите `-config /путь/к/config.yaml` **перед** командой. Для фоновой работы используйте `watch`; не запускайте вручную второй `watch` на той же папке назначения.

### Автозапуск через systemd

В шаблоне `deploy/fastdownload-sync.service` сверьте `ReadOnlyPaths` с путями источников, а `ReadWritePaths` — с каталогами назначения и состояния. Если каталогов из примера нет (например, вы не используете Pterodactyl), замените их реальными путями перед установкой. У процесса должны быть права чтения источников и записи в каталог назначения и состояния.

```bash
sudo install -m 0644 deploy/fastdownload-sync.service /etc/systemd/system/fastdownload-sync.service
sudo systemctl daemon-reload
sudo systemctl enable --now fastdownload-sync.service
sudo systemctl status fastdownload-sync.service
sudo journalctl -u fastdownload-sync.service -f
```

### Подключение FastDL к игровому серверу

Настройте веб-сервер так, чтобы `destination` был доступен по HTTP(S). При `name: css-main` файл `cstrike/maps/custom.bsp` будет доступен по адресу вида `https://example.com/fastdownload/css-main/maps/custom.bsp`. Сначала откройте этот URL, затем укажите базовый адрес без `maps/...` в конфиге игрового сервера:

```cfg
sv_downloadurl "https://example.com/fastdownload/css-main"
```

`fastdownload-sync` сам не настраивает веб-сервер, не сжимает файлы и не удаляет их из веб-каталога. В режиме `watch` изменение файлов, которые не проходят фильтры, не запускает синхронизацию; периодическая полная сверка остаётся.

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
