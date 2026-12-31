# Gramps routing on vanmedia1

Immich remains on https://vanmedia1.fritz.box/ and its Nginx listens on port 443. The exact paths /gramps and /gramps/ redirect with HTTP 308 to https://vanmedia1.fritz.box:8443/, where the separate Gramps HTTPS proxy runs. Gramps Web is served at the root of that port. The address bar changes to :8443.

The two location rules are in config/nginx/conf.d/immich.conf inside the TLS server block. The pre-change file is config/nginx/conf.d/immich.conf.before-gramps.bak. The backup has a .bak extension so Nginx does not include it. To revert, restore that file, then validate and reload Nginx (or recreate the Immich stack).

The Gramps Compose directory is /home/sean/Gramps. Its .env points its HTTPS proxy at this Immich installation's config/nginx/certs directory, so the existing certificate and key are reused. After certificate renewal, recreate or restart the Gramps HTTPS container to load the new certificate. The private key remains on the server.

Start Immich from this folder with docker compose up -d. Start Gramps from /home/sean/Gramps with docker compose --profile https up -d. Validate Immich Nginx after a change with docker compose exec nginx nginx -t, then docker compose exec nginx nginx -s reload. Port 80 on this server belongs to Apache; this Immich Compose publishes only port 443, so the shortcut must use HTTPS.
