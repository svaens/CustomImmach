# Immich on vanmedia1

This checkout reproduces the Immich v4.0.1 deployment in
`/home/sean/Immich/ImmichCustomized` on `vanmedia1.fritz.box`.
Run the commands below from the project root. For an existing installation,
keep its private files and follow the upgrade section below.

## Fresh installation

Install Docker Engine with Compose v2 and OpenSSL. For folder imports also
install ExifTool, jq and flock. The user running imports needs Docker access.

1. Mount the media disk at `/mnt/data_removable1` before starting Docker.
   Verify it with `mountpoint /mnt/data_removable1`. The library lives under
   `Immich/data/images` on that disk. PostgreSQL, the model cache and the
   server cache live under `./data` on the system disk.
2. On a new installation only, create the private settings file.

   ```bash
   install -m 600 .env.example .env
   sed -i "s/^DB_PASSWORD=$/DB_PASSWORD=$(openssl rand -hex 32)/" .env
   ```

   Review `PUBLIC_HOSTNAME` and `UPLOAD_LOCATION` before continuing.
   The example matches vanmedia1. Use a separate empty media directory
   for a new library. Recovering an existing library requires its database
   and media together.
3. Restore the existing TLS files to `config/nginx/certs/` when rebuilding
   vanmedia1. For a new CA only, run `./scripts/generate-local-ca-certificates.sh`
   and trust the resulting public `ca.crt` on clients. Keep the private keys
   outside Git. See [certificate instructions](config/nginx/certs/README.md).
4. Start the regular stack and check the API.

   ```bash
   docker compose config --quiet
   docker compose up -d --wait --wait-timeout 1800
   docker compose exec nginx nginx -t
   curl -fsS --cacert config/nginx/certs/ca.crt https://vanmedia1.fritz.box/api/server/version
   ```

Open [Immich](https://vanmedia1.fritz.box/) and create the first administrator.
Nginx publishes only port 443. Apache owns port 80. The `/gramps` shortcut
redirects to the separate [Gramps service](GRAMPS-ROUTING.md) on port 8443.
The Immich settings in `config/immich-config.json` enable storage templates
and scheduled checksum checks.

## Folder imports

Create an Immich API key for the importing user. For a one-time import, copy
`config/importer.env.example` to `config/importer.env` with mode 600, set
`IMMICH_API_KEY` and run `./scripts/import-to-immich.sh /mnt/data_removable1/Uplink`.
The importer repairs missing timestamps in place even during a dry run.
After upload it moves processed files into `.complete` when it can parse the CLI output.

For the server's recurring setup, run the installer once. It writes both
private env files from the supplied settings and installs the systemd units.
The examples show the expected paths. The CLI uses the server's cached
`latest` image, version 4.0.1 at deployment.

```bash
read -rsp 'Immich API key ' import_key
sudo ./scripts/install-folder-import-daemon.sh \
  --import-dir /mnt/data_removable1/Uplink \
  --server-url https://vanmedia1.fritz.box/api \
  --api-key "$import_key" --run-user sean --interval-minutes 10
unset import_key
systemctl list-timers immich-folder-import.timer
```

Check `data/import-daemon.log` for scan results.

## Back up and upgrade Immich

This checkout pins Immich v4.0.1. For an existing v3 installation, follow
[Immich’s v4 migration guide](https://immich.app/blog/v4-migration) before
starting the new stack. Keep the existing media path and database credentials.
Pause folder imports, stop nginx, the server, ML and Redis, then dump the running
old database and verify the dump. Save the original Compose file and .env.
Stop the old database before switching files and setting `IMMICH_VERSION=v4.0.1`.

Run the following once for a PostgreSQL 14 data directory with checksums enabled.
Check the logs for major upgrade completion and verify asset counts before
continuing with the regular image.

```bash
docker compose -f docker-compose.yml -f docker-compose.pg-upgrade.yml up -d --wait --wait-timeout 1800 database
docker compose logs database
docker compose up -d --wait database
docker compose up -d --wait --wait-timeout 1800
```

Check the server logs for index rebuilds and schema drift, then resume imports.
Retain `14.bak` under the database directory for rollback with the old files.
The server cache uses `./data/server-cache`. ML downloads new models as needed.

For subsequent v4 updates, set the desired tag in .env and run
`scripts/backup-and-upgrade-immich.sh` with PostgreSQL 19 running.
It stops application services, verifies a compressed database dump in `bak/`,
pulls the configured images and waits for startup. If backup or pull fails,
the application stays stopped for investigation.

The dump contains database metadata only. Back up `UPLOAD_LOCATION` separately
to preserve your photos and videos. Keep a copy of both backups outside this
server. Immich's [backup and restore guide](https://docs.immich.app/administration/backup-and-restore/)
describes the files needed for recovery.
