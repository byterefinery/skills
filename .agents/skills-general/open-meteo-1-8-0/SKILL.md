---
name: open-meteo-1-8-0
description: Run, self-host, and extend the Open-Meteo weather API server 1.8.0 (Swift, Vapor). Query the forecast, archive, air quality, climate, elevation, ensemble, flood, marine, and seasonal JSON endpoints; deploy with Docker or the Ubuntu APT package; download weather model datasets (DWD ICON, ECMWF, GFS, ERA5, DEM) and synchronize a database across nodes; understand weighted rate limits. Use when deploying or operating open-meteo, working with the openmeteo-api binary and its download/sync commands, or building clients against the Open-Meteo HTTP API.
license: AGPL-3.0
compatibility: x86-64 or Arm CPU with SIMD support; 8 GB RAM minimum, 16 GB recommended; 100 GB+ storage. Docker or Ubuntu 22.04 APT package; Swift 5.8+ toolchain for source builds.
metadata:
  tags:
    - weather
    - api
    - self-hosting
    - swift
---

# open-meteo 1.8.0

## Overview

Open-Meteo is an open-source weather API, free for non-commercial use with no API key required. This repository is the API server: a Swift/Vapor application that compiles to a single `openmeteo-api` binary serving JSON weather data from a file-based time-series database (custom OM format) stored in `./data`. API data is CC BY 4.0 (attribution required); the source code and Docker image are AGPL-3.0.

Endpoints provided by the server (see `openapi/` in the repo for the full specs):

- `/v1/forecast` — hourly forecast up to 16 days
- `/v1/archive` — 80 years of historical weather
- `/v1/air-quality`, `/v1/climate`, `/v1/elevation`, `/v1/ensemble`, `/v1/flood`, `/v1/marine`, `/v1/seasonal`

## Usage

### Query the public API

No key needed. The first call after a cold cache can take a couple of seconds.

```bash
curl "https://api.open-meteo.com/v1/forecast?latitude=52.52&longitude=13.41&hourly=temperature_2m"
```

### Self-host

Docker is the quickest start: a data volume plus `REMOTE_DATA_DIRECTORY=https://openmeteo.s3.amazonaws.com/data/` makes the server fetch forecasts from the Open-Meteo AWS S3 open-data distribution and cache them locally — no need to download complete weather models. See [01-self-hosting](references/01-self-hosting.md) for the full commands (Docker, Docker Compose, Ubuntu APT package), hardware requirements, and performance notes.

### Load weather data

Two paths, documented in [02-downloading-datasets](references/02-downloading-datasets.md):

- `sync` — pull the prepared Open-Meteo database from the AWS S3 open-data (or any S3-compatible endpoint); the recommended default
- `download-*` commands — fetch raw data directly from national weather services (DWD ICON, ECMWF IFS/AIFS, GFS, ERA5, DEM, and ~30 other providers); all arguments are listed in `openmeteo-api --help`

For distributed deployments (downloaders on one node, API nodes pulling the database), see [03-multi-node-sync](references/03-multi-node-sync.md).

### Rate limits

The free API charges **weighted API calls**, not raw HTTP requests, and reports them in `X-RateLimit-*` headers. See [04-api-rate-limiting](references/04-api-rate-limiting.md) for the cost formula, quotas, and 429 handling.

### Develop from source

Build the image with `docker build -t open-meteo .`; for fast iteration run `swift run` (debug) or `swift run -c release` natively — Ubuntu 22.04 with Swift 5.8+ is the only Linux with a native toolchain. Details in [01-self-hosting](references/01-self-hosting.md).

## Gotchas

- **All data lives in `./data` relative to the working directory** (Ubuntu package: `/var/lib/openmeteo-api/data`) — downloaders create subdirectories automatically, and deleting the directory deletes all historical weather data. If you run cronjobs under a different user, symlink the data directory (e.g., `ln -s /var/lib/openmeteo-api/data`).
- **First requests are slow** — a forecast reads small portions of compressed data from hundreds of files (several MB, a few seconds on a cold cache). Self-hosting only pays off for workloads with enough repeated calls to benefit from the LRU cache.
- **Always pass `--only-variables`** to `download-*` commands where supported — omitting it downloads every variable of a model and can take hours, and it is a courtesy to the provider's open-data servers.
- **Downloading all models from providers generates 4–8 TB of traffic daily** — prefer the open-data distribution and select only the variables you need.
- **The APT repository supports Ubuntu 22.04 only**; on other distros use Docker or build from source.
- **Port 8080 binds to `127.0.0.1` by default** — set `API_BIND="0.0.0.0:8080"` in `/etc/default/openmeteo-api.env` to expose it, and put a reverse proxy (nginx) in front for TLS and access control in production.
- **Rate limits count weighted API calls** — one HTTP request can cost multiple calls (more variables, more days, more models, ensemble members). Check `X-RateLimit-Cost` and friends; wait at least `Retry-After` seconds on 429 and add a small random delay.
- **Free API processes one HTTP request at a time per client**; more than 5 concurrent requests (including queued ones) from the same identity yield 429. Send requests sequentially for predictable response times.
- **Changing `--bounding-box` or `--polygon` on a synced database requires a fresh data directory** — synced files are compared by modification time only, so a changed region is not detected.
- **Coordinate order differs between region selectors** — `--bounding-box lat1,lon1,lat2,lon2` is latitude-first, while `--polygon` takes a GeoJSON MultiPolygon coordinates array with `[longitude, latitude]` positions.
- **Some providers need credentials** — ERA5 needs a Copernicus CDS API key (~60 GB of disk per year of data), MeteoFrance needs `METEOFRANCE_API_KEY`, and JMA/BOM/CMA need private server URLs with credentials that are not publicly disclosed.
- **AGPL-3.0 is network copyleft** — if you modify the server and run it as a network service, you must provide the complete modified source to the service's users.

## References

- [01-self-hosting](references/01-self-hosting.md) — Docker, Docker Compose, Ubuntu APT package, hardware requirements, performance, build from source, development workflow
- [02-downloading-datasets](references/02-downloading-datasets.md) — `sync` command, `download-*` commands (ICON, ECMWF, GFS, ERA5, DEM), cronjobs, data cleanup
- [03-multi-node-sync](references/03-multi-node-sync.md) — distributed deployments, S3-style list API, bounding-box and polygon syncing, options
- [04-api-rate-limiting](references/04-api-rate-limiting.md) — weighted API call cost, free and customer quotas, response headers, 429/403 handling
