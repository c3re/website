# spenden.c3re.de

Eigenständige Spendenseite, eine einzelne HTML-Datei ohne externe Aufrufe. Hugo baut sie nicht mit.
Der Menüpunkt „Spenden“ auf c3re.de steht in `config.toml`, das Logo der Spendenseite führt zurück auf
<https://c3re.de/>.

| | |
|---|---|
| Host | wau02.c3re.de |
| DNS | `spenden.c3re.de` CNAME → `c3re.de` (INWX) |
| Projektordner | `/opt/docker/spenden/` (root:root), Kopie dieses Ordners |
| Proxy | Traefik, Netz `traefik_proxy`, Router `spenden`/`spenden-secure`, Zertifikat über Resolver `http` |
| Container | Dienst `web`, `nginx:stable-alpine`, Zugriffslog aus |

Der c3re-Updater aktualisiert nur das nginx-Image. **Änderungen an der Seite gehen nicht automatisch live**,
sondern müssen ausgerollt werden (aus dem Wurzelordner des Repos):

```sh
tar -C spenden --no-xattrs -cf - docker-compose.yml nginx.conf html | ssh <admin>@wau02.c3re.de \
  'sudo -n sh -c "mkdir -p /opt/docker/spenden && tar -C /opt/docker/spenden --no-same-owner -xf - && cd /opt/docker/spenden && docker compose up -d --force-recreate"'
```

Die IBAN steht in `html/index.html` als Text (zweimal, Bildschirm und Druck) und zusätzlich in den beiden
GiroCode-Bildern. Bei einem Kontowechsel alle Stellen ändern.

Offline nehmen: `cd /opt/docker/spenden && docker compose down`, dazu den Menüpunkt aus `config.toml` entfernen.
