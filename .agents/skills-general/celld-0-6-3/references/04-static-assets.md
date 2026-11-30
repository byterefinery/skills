# Static assets

Static assets serve the files of a directory, with a Worker or without one. `celld deploy` uploads the directory to the fleet bucket with the deployment, and a node caches a file on its own disk when it first serves it. See the [Cloudflare Static Assets docs](https://developers.cloudflare.com/workers/static-assets/) for the standard behavior.

The [static-assets example](https://github.com/denoland/celld/tree/v0.6.3/examples/static-assets) serves an HTML file from the `public` directory without a Worker; a `_headers` file adds a response header and a `_redirects` file moves `/home` to `/`.

## Configuration

The `assets` block accepts `directory` (the directory to upload), `binding` (exposes `env.ASSETS.fetch()` to a Worker), `html_handling`, `not_found_handling` (`single-page-application` or `404-page`), and `run_worker_first` — any other key stops the deployment. A project with `assets` and no `main` cannot set `run_worker_first` or declare a binding.

- `celld deploy` stores each file body once under its SHA-256 digest, and a redeploy uploads only the changed bodies. A file with an unknown extension gets no `Content-Type` header, as with Wrangler.
- A deployment can contain 20,000 assets and 1 GiB in total; a file can be at most 25 MiB (`CELLD_MAX_ASSET_FILE_BYTES` changes the per-file limit, read once per process, and must match on the deployer and all serving nodes). Each `_headers` or `_redirects` file has a 100 KiB limit.
- `celld deploy` refuses a `.assetsignore` file (it stops the deployment instead of ignoring it), a symbolic link, a special file, a non-UTF-8 name, an unsafe decoded path, and a `_worker.js` entry.

## Routing

celld looks up an asset only for `GET` or `HEAD`; every other method goes to the Worker. `run_worker_first` takes `true` or a list of up to 100 route patterns (a `!` prefix excludes a path); a match sends the request to the Worker first. The exact `/` pattern matches only the root path.

- `_redirects` rules run before any file lookup; the first match wins. Status 301, 302, 303, 307, or 308 answers with a `Location` header; status 200 restarts routing at the local path and keeps the original URL.
- `html_handling` defaults to `auto-trailing-slash` (`/about` → `/about.html`, `/about/` → `/about/index.html`); the other modes are `force-trailing-slash`, `drop-trailing-slash`, and `none`. A non-canonical spelling gets a `307` to the canonical path with the query string.
- After a miss, a node re-reads the deployment pointer at most once in five seconds, so during a rolling restart a newer index can serve a file that an upgraded node references.
- `not_found_handling`: `single-page-application` returns `/index.html` with 200; `404-page` returns the nearest `404.html` with 404. With a Worker, celld applies it only to a navigation request, and the Worker answers any other miss. With no Worker and no match, the node answers `404`. A body the fleet bucket cannot supply gives `502` and never reaches the Worker.

## Responses

- The per-node disk cache holds 512 MiB by default (`CELLD_ASSET_CACHE_BYTES` changes it), evicting least recently used.
- The `ETag` is the strong SHA-256 digest of the body, so `If-None-Match` gives `304`; a `Range` header gives `206`, an unsatisfiable range `416`, and a `HEAD` response keeps the real `Content-Length`. A plain response carries `Cache-Control: public, max-age=0, must-revalidate` — use a `_headers` rule for a long `Cache-Control` on a content-hashed file.
- The `binding` exposes `env.ASSETS.fetch()` (a `Request`, `URL`, or string). It answers `405` for a method other than `GET` or `HEAD`, and it always applies `not_found_handling`.

## Differences from Cloudflare

- celld does not compress an asset response — use a compressing ingress proxy.
- There is no edge cache; each node keeps its own disk cache and requires browser revalidation.
- celld reads `If-None-Match` and `If-Range`, sends no `Last-Modified` header, and reads no `If-Modified-Since`.
- A `_headers` file cannot change `connection`, `content-length`, or `transfer-encoding`.
- The assets binding has one method, `fetch()`; there is no `unstable_` helper.
