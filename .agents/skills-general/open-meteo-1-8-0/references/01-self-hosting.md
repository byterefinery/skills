# Self-hosting Open-Meteo (source: docs/getting-started.md, docs/development.md, Dockerfile, docker-compose.yml)

## System architecture

Open-Meteo has three key components:

1. An HTTP API server providing the same API as open-meteo.com — Swift, compiled into a single binary.
2. A file-based database for weather data, stored in the `./data` directory, in a custom open-source binary format optimized for time-series compression (see https://github.com/open-meteo/om-file-format).
3. Download routines for the various weather models — from the Open-Meteo data distribution on AWS S3 (https://github.com/open-meteo/open-data) or directly from original providers. The server also supports cloud-native access to the AWS database.

## Hardware requirements

- Relatively modern CPU with SIMD instructions (like Intel AVX2); `x86-64` and Arm supported.
- Minimum 8 GB RAM, 16 GB recommended.
- At least 100 GB storage for small-to-medium deployments; prefer an NVMe SSD with high IOPS (storage doubles as cache).

## Running with Docker

The container exposes the API at `http://127.0.0.1:8080`, fetches current forecasts from the Open-Meteo AWS S3 distribution, and caches data locally. Images: `ghcr.io/open-meteo/open-meteo` (GitHub Container Registry) and `gallery.ecr.aws/w5w8t1y7/openmeteo` (AWS ECR Public Gallery).

```bash
# Create a Docker volume to store weather data and cache
docker volume create --name open-meteo-data

# Start the API service on http://127.0.0.1:8080
docker run -d --rm \
  --name open-meteo \
  -v open-meteo-data:/app/data \
  -e REMOTE_DATA_DIRECTORY=https://openmeteo.s3.amazonaws.com/data/ \
  -e CACHE_SIZE=8GB \
  -p 127.0.0.1:8080:8080 \
  ghcr.io/open-meteo/open-meteo

# Get your forecast. The first call will take a couple of seconds.
curl "http://127.0.0.1:8080/v1/forecast?latitude=47.1&longitude=8.4&models=ecmwf_ifs025&hourly=temperature_2m"
```

### Docker Compose

```yaml
volumes:
  open-meteo-data:

services:
  open-meteo:
    image: ghcr.io/open-meteo/open-meteo
    container_name: open-meteo
    volumes:
      - open-meteo-data:/app/data
    environment:
      REMOTE_DATA_DIRECTORY: https://openmeteo.s3.amazonaws.com/data/
    ports:
      - '127.0.0.1:8080:8080'
    restart: always
```

The repo's own `docker-compose.yml` additionally runs a `open-meteo-sync` container (`sync dwd_icon temperature_2m --past-days 2 --repeat-interval 1 --concurrent 1`) sharing the data volume, and starts the API with `serve --env production --hostname 0.0.0.0 --port 8080`.

## Installing the Ubuntu package

The APT repository supports **Ubuntu 22.04 (Jammy Jellyfish) only**.

```bash
sudo gpg --keyserver hkps://keys.openpgp.org --no-default-keyring --keyring /usr/share/keyrings/openmeteo-archive-keyring.gpg --recv-keys E6D9BD390F8226AE
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/openmeteo-archive-keyring.gpg] https://apt.open-meteo.com $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/openmeteo-api.list

sudo apt update
sudo apt install openmeteo-api
```

Edit `/etc/default/openmeteo-api.env` and uncomment `REMOTE_DATA_DIRECTORY=https://openmeteo.s3.amazonaws.com/data/` and `CACHE_SIZE=8GB`, then `sudo systemctl restart openmeteo-api`.

Inspect and manage:

```bash
sudo systemctl status openmeteo-api
sudo systemctl restart openmeteo-api
sudo journalctl -u openmeteo-api.service
```

Port 8080 is bound to `127.0.0.1` by default. To expose it, set `API_BIND="0.0.0.0:8080"` in the env file and restart; for production, use a reverse proxy (e.g., nginx) for TLS and access control.

## Performance

A self-hosted instance is generally slower than the free Open-Meteo API — producing a forecast reads small portions of compressed data from hundreds of files (several MB, a few seconds while the cache is cold). Self-hosting is most useful for workloads with enough repeated API calls to benefit from caching.

- S3-fetched data is stored in a local LRU cache. Increase `CACHE_SIZE` when retrieving many variables or large historical ranges; multi-terabyte caches are supported.
- The API checks S3 for forecast updates roughly every two minutes and preloads changes. Repeated requests and nearby coordinates are faster.
- Storage latency matters; for AWS deployments, run EC2/Fargate in the same `us-west-2` region as the public data.

## License

- Weather data: CC-BY-4.0, attribution required.
- Source code and Docker image: AGPL-3.0. Network use is distribution — modified code run as a network service must have its complete modified source provided to users; derivatives must be AGPL-3.0; original notices preserved; express patent grant from contributors.

## Build from source

```bash
git clone https://github.com/open-meteo/open-meteo.git
cd open-meteo
docker build -t open-meteo .

docker volume create --name open-meteo-data
docker run -d --rm -v open-meteo-data:/app/data -p 8080:8080 open-meteo

# Download the digital elevation model
docker run -it --rm -v open-meteo-data:/app/data open-meteo sync copernicus_dem90 static

# Download global temperature forecast from GFS 13 km resolution
docker run -it --rm -v open-meteo-data:/app/data open-meteo sync ncep_gfs013 temperature_2m --past-days 3

curl "http://127.0.0.1:8080/v1/forecast?latitude=47.1&longitude=8.4&models=gfs_global&hourly=temperature_2m"
```

Note: built from source, the image name is `open-meteo`, not `ghcr.io/open-meteo/open-meteo`.

## Development

Docker makes each change require a new image build; use `swift run` for a fast loop.

### Develop with Docker

```bash
docker build -f Dockerfile.development -t open-meteo-development .
docker run -it --security-opt seccomp=unconfined -p 8080:8080 -v ${PWD}:/app -v open-meteo-data:/app/data -t open-meteo-development /bin/bash
# inside the container:
swift run
swift run openmeteo-api download-ecmwf --run 00
```

### Develop on macOS

Install Xcode, then `brew install netcdf eccodes`, open `Package.swift`; `swift run` works as well.

### Develop on Linux natively

Ubuntu 22.04 is easiest (only Linux with Swift 5.8+ supported natively):

```bash
sudo apt install libnetcdf-dev libeccodes-dev libbz2-dev build-essential curl
sudo apt-get install binutils git gnupg2 libc6-dev libcurl4-openssl-dev libedit2 libgcc-9-dev libpython3.8 \
  libsqlite3-0 libstdc++-9-dev libxml2-dev libz3-dev pkg-config tzdata unzip zlib1g-dev
sudo apt install libbz2-dev libz-dev

wget https://download.swift.org/swift-5.8.1-release/ubuntu2204/swift-5.8.1-RELEASE/swift-5.8.1-RELEASE-ubuntu22.04.tar.gz
tar xvzf swift-5.8.1-RELEASE-ubuntu22.04.tar.gz
sudo mv swift-5.8.1-RELEASE-ubuntu22.04 /opt
ln -s /opt/swift-5.8.1-RELEASE-ubuntu22.04/ /opt/swift
echo 'export PATH=/opt/swift/usr/bin:$PATH' >> ~/.bashrc
source ~/.bashrc
```

Notes from the docs:

- To restart `swift run`, press Ctrl+C and run it again.
- Add `-c release` to `swift run` for a faster release build.
