# Service access notes

These instructions are for authorized access to this homeserver. Never request that secrets be pasted into chat or committed to the repository.

## Secret handling (mandatory)

- `.junie/.secrets/` contains local credentials. It is excluded by `.junie/.gitignore` and `.junie/.aiignore`.
- Credential files are local-only; some may be empty placeholders, while the Grafana file contains the upstream-documented default noted below. Treat all contents as secrets.
- Never open, read, print, search, summarize, or otherwise inspect a file under `.junie/.secrets/`. Do not pass its contents to a tool, transcript, log, or response.
- Use a credential file only as a command-line tool's config-file argument, for example `curl --config .junie/.secrets/home-assistant.curl`. Do not put secrets in command arguments, environment variables, shell history, URLs, or output. Never use verbose or trace options with authenticated requests.
- Keep permissions restrictive (`0700` on `.junie/.secrets/`, `0600` on each credential file). If a file is absent, create an empty one without reading any existing credential file.

## SSH

### VM Host

SSH to the host uses the user's SSH agent; no SSH password or key material belongs in this repository. From the repository root, use the checked-in host key and require strict verification:

```sh
ssh -o UserKnownHostsFile=inventory/known_hosts \
  -o GlobalKnownHostsFile=/dev/null \
  -o StrictHostKeyChecking=yes \
  root@brainbox.project-creative.net
```

The host key is recorded in `inventory/known_hosts`. Do not disable host-key checking or accept a changed key without verifying it with the owner.

### Home Assistant

Home Assistant also has direct SSH access on the home network. Authenticate with the user's SSH agent and verify its host key using the hostname-specific key recorded in `.junie/homeassistant_known_hosts`:

```sh
ssh -o UserKnownHostsFile=.junie/homeassistant_known_hosts \
  -o GlobalKnownHostsFile=/dev/null \
  -o StrictHostKeyChecking=yes \
  root@hassio.brainbox.project-creative.net
```

Do not disable host-key checking or accept a changed key without verifying it with the owner.

## Home Assistant API

Home Assistant is directly reachable at `http://hassio.brainbox.project-creative.net:8123` on the home network. Use its API bearer token from `.junie/.secrets/home-assistant.curl`:

```sh
curl --config .junie/.secrets/home-assistant.curl --fail-with-body --silent --show-error \
  http://hassio.brainbox.project-creative.net:8123/api/
```

The owner can populate the otherwise-empty curl config file locally with this format, replacing the placeholder with a Home Assistant long-lived access token:

```curl
header = "Authorization: Bearer LONG_LIVED_ACCESS_TOKEN"
```

Home Assistant API traffic is plain HTTP on the local network; use it only on the trusted home network. This direct endpoint avoids the public reverse-proxy/Vouch layer.

## InfluxDB v1

InfluxDB v1 is directly reachable at `http://hassio.brainbox.project-creative.net:8086`; the configured database and username are both `homeAssistant`. The empty `.junie/.secrets/influxdb.curl` file can be populated locally with the configured username and the InfluxDB password:

```curl
user = "homeAssistant:INFLUXDB_PASSWORD"
```

Check connectivity without displaying credentials:

```sh
curl --config .junie/.secrets/influxdb.curl --fail --silent --show-error \
  http://hassio.brainbox.project-creative.net:8086/ping
```

For an authenticated InfluxQL request, for example:

```sh
curl --config .junie/.secrets/influxdb.curl --fail --silent --show-error --get \
  --data-urlencode 'db=homeAssistant' \
  --data-urlencode 'q=SHOW MEASUREMENTS' \
  http://hassio.brainbox.project-creative.net:8086/query
```

InfluxDB credentials and queries use plain HTTP on the local network; use this only on the trusted home network.

## Grafana

Grafana is the Home Assistant app `a0d7b954_grafana`. For programmatic access, tunnel to its internal port through Home Assistant SSH. The destination address below was verified, but the app's internal IP may change:

```sh
ssh -o BatchMode=yes -o ExitOnForwardFailure=yes \
  -o UserKnownHostsFile=.junie/homeassistant_known_hosts \
  -o GlobalKnownHostsFile=/dev/null -o StrictHostKeyChecking=yes \
  -L 127.0.0.1:18300:172.30.33.2:3000 -N \
  root@hassio.brainbox.project-creative.net
```

The documented default native Grafana credentials for `.junie/.secrets/grafana.curl` are:

```curl
user = "admin:hassio"
```

These are Grafana credentials, not Home Assistant credentials. While the SSH tunnel is running, use them from another terminal to list dashboards:

```sh
curl --config .junie/.secrets/grafana.curl --fail-with-body --silent --show-error \
  'http://127.0.0.1:18300/api/search?type=dash-db&limit=5000'
```

Stop the SSH tunnel when finished. Anonymous Grafana requests may return `401`; use the authenticated request above. Direct access to Grafana on port `3000` was unavailable.
