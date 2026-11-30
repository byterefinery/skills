# Downloading weather models (source: docs/downloading-datasets.md, docs/cronjobs.md)

Open-Meteo fetches raw weather data from national weather services and transforms it into a time-series database, distributed as open-data through the AWS Open-Data Sponsorship (https://github.com/open-meteo/open-data). All data is stored in the current working directory under `./data`; downloaders create required directories automatically and subsequent invocations update the data. **Deleting `./data` deletes all historical weather data.** With the prebuilt Ubuntu binaries, make sure cronjob users can reach it (`ln -s /var/lib/openmeteo-api/data`).

## The `sync` command

`sync` downloads the Open-Meteo weather database from an S3 server. It takes two required arguments: one or more weather models (e.g. `ecmwf_ifs025` or `dwd_icon,dwd_icon_eu,dwd_icon_d2`) and a list of weather variables (e.g. `temperature_2m,relative_humidity_2m`).

```bash
openmeteo-api sync copernicus_dem90 static
openmeteo-api sync ncep_gfs013 temperature_2m --past-days 3
```

## Automatic data synchronization (Ubuntu packages)

The prebuilt Ubuntu image installs a synchronization service. In `/etc/default/openmeteo-api.env`:

```
SYNC_ENABLED=true
SYNC_APIKEY=
SYNC_SERVER=
SYNC_PAST_DAYS=3
SYNC_DOMAINS=dwd_icon,ncep_gfs013,...
SYNC_VARIABLES=temperature_2m,dew_point_2m,relative_humidity_2m,...
SYNC_REPEAT_INTERVAL=5
```

Manage with `sudo systemctl status|restart openmeteo-sync` and `sudo journalctl -u openmeteo-sync.service`.

Cleanup cronjobs (also in the multi-node docs):

```
# Remove pressure level data after 10 days
0 * * * * find /var/lib/openmeteo-api/data/ -type f -name "chunk_*" -wholename "*hPa*" -mtime +10 -delete

# Remove surface level data after 90 days
5 * * * * find /var/lib/openmeteo-api/data/ -type f -name "chunk_*" -mtime +90 -delete
```

## Downloader commands

All arguments available for the binary are accessible via `openmeteo-api <command> --help`. Command list (from `openmeteo-api --help` at 1.8.0):

- `benchmark` — benchmark core functions (data manipulation, compression)
- `convert-om` — convert between om file format versions or to NetCDF
- `download` / `download-dwd` — DWD ICON or AICON model run
- `download-bom`, `download-cams`, `download-chmi`, `download-cma`, `download-cmip6`, `download-dem`, `download-dmi`, `download-dwd-sis`, `download-ecmwf`, `download-ecmwf-ecpds`, `download-ecmwf-seas`, `download-era5`, `download-eumetsat-lsa-saf`, `download-eumetsat-sarah`, `download-gem`, `download-geosphere`, `download-gfs`, `download-gfs-graphcast`, `download-glofas`, `download-iconwave`, `download-italia-meteo-arpae`, `download-jaxa-himawari`, `download-jma`, `download-kma`, `download-knmi`, `download-meteofrance`, `download-meteoswiss`, `download-metno`, `download-mfwave`, `download-nbm`, `download-satellite`, `download-ukmo`, `download-weathernext`
- `export` — export a dataset to NetCDF
- `merge-yearly` — merge database chunks into yearly files
- `migration` — perform database migration
- `routes` — display all registered routes
- `serve` — begin serving the app over HTTP
- `sync` — download the Open-Meteo weather database from an S3 server
- `validate-om-files` — recursively read the data variable of all `.om` files in `DATA_DIRECTORY`
- `version` — print the build version

## DWD ICON

Most important source for the 7-day weather API. Domains:

| Model | Resolution | Runs at |
|---|---|---|
| ICON global `icon` | 11 km | 00, 06, 12, 18 |
| ICON EU `icon-eu` | 7 km | 00, 03, 06, 09, 12, 15, 18, 21 |
| ICON D2 `icon-d2` | 2 km | 00, 03, 06, 09, 12, 15, 18, 21 |

```bash
# Download the 00 run, only the needed variables
<exe> download icon --run 00 --only-variables temperature_2m,weather_code
```

- `download` usage: `openmeteo-api download <domain> <run> [--only-variables] [--skip-existing]`.
- Omitting `--only-variables` downloads **all** ICON variables and can take a couple of hours. Only download required variables — it saves resources on the public DWD servers.
- The first run downloads additional domain geometry information and prepares reproduction weights, so it may take a while.
- ICON weather variable list: `Sources/App/Icon/IconVariable.swift` in the repo.

## ECMWF IFS and AIFS

```bash
<exe> download-ecmwf --domain ifs025 --run 00 --only-variables temperature_2m,precipitation
```

- Ensemble domains include `ifs025_ensemble` and `aifs025_ensemble`, runs at 00, 06, 12, 18.
- Pick an ECMWF Open Data cloud mirror with `--source ecmwf|aws|azure|google` (default `ecmwf`):

```sh
<exe> download-ecmwf --domain ifs025_ensemble --source azure --run 00 --concurrent 4
<exe> download-ecmwf --domain aifs025_ensemble --source google --run 00 --concurrent 4
```

- `--server https://example.com/forecasts/` sets a custom root URL instead of `--source`. Only `data.ecmwf.int` uses multiple ranges per request; other servers use separate range requests. Direct URLs to the public ECMWF Azure container obtain tokens automatically.

## ERA5 (Historical Weather API)

Requires registration at copernicus.eu and accepting the license terms for ERA5 hourly data; the CDS API key (form `234234:XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX`) is a required argument.

```bash
# Last 2 weeks of era5 data
<exe> download-era5 era5 --cdskey XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX

# A specific time range
<exe> download-era5 era5 --timeinterval 20220101-20220131 --cdskey ...
```

- Domains: `era5`, `era5_land`, `cerra`, `ecmwf_ifs` (marine: `era5_ocean`).
- Usage: `openmeteo-api download-era5 <domain> [--timeinterval,-t] [--stripseaYear,-s] [--cdskey,-k]`.
- A full year (`--timeinterval 20210101-20211231`) needs roughly **60 GB of disk per year**.

## Digital elevation model

For the Elevation API and better forecast accuracy, first fetch the Copernicus DEM (readme: https://copernicus-dem-30m.s3.amazonaws.com/readme.html):

```bash
sudo apt-get install awscli
aws s3 sync --no-sign-request --exclude "*" --include "Copernicus_DSM_COG_30*/*_DEM.tif" s3://copernicus-dem-90m/ dem-90m
```

Requires `gdal_translate` on the PATH (`brew install gdal` / `apt install gdal`). Then convert:

```bash
<exe> download-dem dem-90m
rm -R dem-90m data/dem90/   # remove input data
```

Converted files land in `data/omfile-dem90`.

## Cronjobs for continuous operation

`docs/cronjobs.md` lists every cronjob Open-Meteo runs to keep data current (DWD, GFS, HRRR, NBM, GEM, GraphCast, ECMWF, UKMO, MET Norway, MeteoFrance, ensemble models, ERA5 historical, marine, air quality, floods, seasonal). **Downloading all data generates 4–8 TB of traffic daily** — use the open-data distribution and select only required variables instead.

Representative entries (full list in the repo doc):

```bash
# DWD ICON surface groups
41 2,8,14,20 * * * /usr/local/bin/openmeteo-api download icon --group surface > ~/log/icon.log 2>&1 || cat ~/log/icon.log
41 2,5,8,11,14,17,20,23 * * * /usr/local/bin/openmeteo-api download icon-eu --group surface > ~/log/icon-eu.log 2>&1 || cat ~/log/icon-eu.log
44 0,3,6,9,12,15,18,21 * * * /usr/local/bin/openmeteo-api download icon-d2 --group surface > ~/log/icon-d2.log 2>&1 || cat ~/log/icon-d2.log

# GFS
40 3,9,15,21 * * * /usr/local/bin/openmeteo-api download-gfs gfs013 > ~/log/gfs013.log 2>&1 || cat ~/log/gfs013.log

# HRRR (hourly)
55 * * * * /usr/local/bin/openmeteo-api download-gfs hrrr_conus > ~/log/hrrr_conus.log 2>&1 || cat ~/log/hrrr_conus.log

# ECMWF
35 7,19 * * * /usr/local/bin/openmeteo-api download-ecmwf --concurrent 4 --domain ifs025 > ~/log/ecmwf025.log 2>&1 || cat ~/log/ecmwf025.log

# ERA5 historical (needs CDS key)
30 0 * * * /usr/local/bin/openmeteo-api download-era5 era5 --cdskey xxxxxx-xxxx-xxx... > ~/log/era5.log 2>&1 || cat ~/log/era5.log

# General cleanup: delete forecasts older than 30 days
5 * * * * find /var/lib/openmeteo-api/data/ -type f -name "chunk_*" -mtime +30 -delete
```

Notes from the cronjobs doc:

- All upper-level variables are commented out by default (uncomment `--group pressureLevel...` / `--upper-level` lines to enable).
- MeteoFrance requires an API key in `~/mfkey.env` — `export METEOFRANCE_API_KEY="eyJ4NXQi..."` — sourced by each cron line.
- JMA, BOM, and CMA require server URLs with username/password combinations that are not publicly disclosed (lines are commented out).
- Air quality: CAMS global needs FTP credentials; European forecasts need an ADS API key. Floods (GloFAS) need FTP credentials.
- Seasonal forecast cronjob is marked "not yet released".
