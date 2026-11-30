# Running Open-Meteo on multiple nodes (source: docs/sync-command.md)

Open-Meteo is designed to run distributed across many servers, data centers, and continents. Given the data volume, run weather-model downloaders on a different server and synchronize only the final database to API servers. Synchronization uses HTTP: API nodes **pull** the database every couple of minutes. The server implements an S3 file-list API; clients pull the file list, compare it with local files, and download any missing or newly modified file via HTTP. The sync code is `Sources/App/Commands/SyncCommand.swift`; the S3 server part is `Sources/App/Controllers/S3DataController.swift`. Any S3-compatible endpoint can serve as the source.

## Configuring the server

The database server downloads one or more weather models into `data/omfile-*` and can serve the `omfile` database to other API nodes (disabled by default).

1. Set the environment variable `API_SYNC_APIKEYS=mykey123` for the API service (`/etc/default/openmeteo-api.env` on Ubuntu packages, prepended to the Docker command otherwise).
2. Put a reverse proxy in front; the doc's nginx example serves the internal data path and proxies everything else:

```nginx
upstream vapor {
    server 127.0.0.1:8080 fail_timeout=0;
    keepalive 2048;
}

server {
    server_name myserver.com;

    location /data-internal {
       internal;
       alias /var/lib/openmeteo-api/data;
    }

    location / {
        try_files $uri @proxy;
    }

    location @proxy {
        proxy_pass http://vapor;
        proxy_set_header Connection "";
        proxy_http_version 1.1;
        proxy_pass_header Server;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_connect_timeout 3s;
        proxy_read_timeout 10s;
    }
}
```

3. Check the list endpoint `https://myserver.com/?list-type=2&delimiter=/&prefix=data/&apikey=mykey123` and confirm downloads work, e.g. `http://myserver.com/data/cmc_gem_gdps/shortwave_radiation/chunk_1430.om?apikey=123` (that file may not exist on your machine).

## Configuring the client

Run `sync` with `--repeat-interval` to keep the database updated indefinitely:

```bash
openmeteo-api sync cmc_gem_gdps,dwd_icon temperature_2m,shortwave_radiation --apikey mykey123 --server https://myserver.com/ --repeat-interval 5
```

With Docker, spawn the command and leave it running in the background. The Ubuntu package ships the systemd service `openmeteo-sync`, configured in `/etc/default/openmeteo-api.env`: `SYNC_ENABLED=true`, `SYNC_APIKEY=mykey123`, `SYNC_DOMAINS=cmc_gem_gdps,dwd_icon`, `SYNC_VARIABLES=temperature_2m,shortwave_radiation`, `SYNC_REPEAT_INTERVAL=5`, then `systemctl restart openmeteo-sync`.

## Syncing a region only

`--bounding-box lat1,lon1,lat2,lon2` keeps only data around a latitude/longitude box (e.g. `--bounding-box 45,5,48,11`). A grid cell is inside if its coordinate lies in the box. Every chunk holding a cell inside the box is copied byte for byte without decoding; all other chunks are written empty and read as NaN, so the API returns `null` for those chunks while the file keeps its dimensions, chunking, and compression. Chunks are whole, so data reaches a little beyond the box.

- Selected chunks separated by gaps up to 128 KiB (default) share an HTTP range request of up to 8 MiB; a single larger chunk is fetched in one request. Gap bytes are downloaded but discarded.
- The last 8 KiB of each file are prefetched for metadata; up to eight requests run concurrently per file, and chunks are written serially in file order.
- A box beyond a regional model's grid keeps the cells inside the grid; a box without any cell fails with an error.

Options for both bounding-box and polygon syncing:

- `--max-merge-gap-bytes` — default 128 KB, range 0 KB–1 MB. `0KB` merges only adjacent chunks; `1MB` merges across larger gaps. Merged requests stay capped at 8 MiB unless a single chunk is larger.
- `--max-concurrent-reads` — default 8 per file, range 1–32.
- `--concurrent` — defaults to 2 files per model, must be 1–32; its product with `--max-concurrent-reads` must not exceed 128. Concurrent models can further increase total requests.

Defaults are conservative for the shared AWS open-data S3 repository; increase them only when needed, accounting for file and model concurrency.

## Polygon syncing

`--polygon` selects one or more regions, including regions with holes, using a GeoJSON **MultiPolygon coordinates array** in WGS84 degrees. Positions are `[longitude, latitude]` — unlike the latitude-first `--bounding-box`. Pass the coordinates array only, without the GeoJSON geometry object.

```bash
# Rectangle from 5E/45N to 20E/55N (illustrative Central Europe selection area)
openmeteo-api sync ecmwf_ifs temperature_2m,shortwave_radiation --polygon '[[[[5,45],[20,45],[20,55],[5,55],[5,45]]]]'
```

That rectangle selects the same cells as `--bounding-box 45,5,55,20`. For detailed boundaries that exceed command-line length limits, save the coordinates to a file (e.g. `central-europe.json`) and use `--polygon @central-europe.json`.

Rules:

- Nesting is polygons → rings → positions; each position is exactly two numbers (longitude, latitude). Altitude is not supported.
- Each ring needs at least four positions and must repeat its first position at the end. The first ring is the exterior; subsequent rings are holes. Exterior rings run counter-clockwise, holes clockwise — otherwise the command fails with the ring named.
- Use a GeoJSON MultiPolygon's `coordinates` field directly; wrap a GeoJSON Polygon's `coordinates` field in one additional array.
- A grid cell is selected when its centre lies inside the polygon and outside its holes. Whole compressed chunks containing selected cells are retained, so data can extend beyond the boundary; unselected chunks read as `null`. A region containing no grid cells fails with an error.
- `--polygon` and `--bounding-box` cannot be combined. Rings must not cross the antimeridian — split such regions into separate polygons.

## Caveats

- Static files, `meta.json`, and files that are not float arrays on the model grid are copied whole. The grid may be preceded or followed by other dimensions (e.g. ensemble members).
- Files synced with a box or polygon are compared by **modification time only**, because their size differs from the remote file. The first failing file stops that model with its error; a file is retried up to 10 times if the remote file changes during the copy or a request times out. Files whose layout does not match the model grid are copied whole, with an info log line.
- **When changing the box or polygon, use a fresh data directory or remove the previously synced weather files first** — modification times alone cannot detect a changed region.
- Files containing empty chunks require the updated OM reader.

## Cleanup old data

```
# Remove pressure level data after 10 days
0 * * * * find /var/lib/openmeteo-api/data/ -type f -name "chunk_*" -wholename "*hPa*" -mtime +10 -delete

# Remove surface level data after 90 days
5 * * * * find /var/lib/openmeteo-api/data/ -type f -name "chunk_*" -mtime +90 -delete
```
