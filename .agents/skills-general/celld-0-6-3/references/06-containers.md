# Containers and Sandboxes

A container runs a program that is not JavaScript beside the Worker that needs it. A Durable Object starts the container, reaches it over a TCP port, and stops it. The container disk is ephemeral, so durable state belongs in the storage of the object or in another binding. **Containers are experimental in celld** — the configuration keys, the `ctx.container` surface, the node defaults, and the security boundary can change without notice. See the [Cloudflare Containers docs](https://developers.cloudflare.com/containers/) for the standard API.

## Contents

- [The object and its container](#the-object-and-its-container)
- [The image and the node](#the-image-and-the-node)
- [The isolation boundary](#the-isolation-boundary)
- [Sleep, wake, and resources](#sleep-wake-and-resources)
- [Differences from Cloudflare](#differences-from-cloudflare)

## The object and its container

A `containers` entry names a SQLite-backed Durable Object class of the same script. Each object of that class gets a `ctx.container` handle and controls at most one container.

- `start()` accepts `entrypoint`, `env`, `enableInternet`, and `labels`.
- `running` reports the engine state, so an object that lost its `monitor()` sees the exit at its next event; `monitor()` settles when the container exits.
- `destroy()` stops the container; `signal()` sends it a signal; `exec()` runs a process in it.
- `getTcpPort(port).fetch()` sends an HTTP request to a port; `getTcpPort(port).connect()` opens a raw socket. On Linux every port is reached through the bridge address of the container. A fetch with `Upgrade: websocket` gives a 101 response with a `webSocket`, as on Cloudflare.
- `setInactivityTimeout()` sets the idle window.

`@cloudflare/containers` runs as published, including the `sleepAfter` alarm, `getContainer()`, `getRandom()`, and `switchPort()`. `@cloudflare/sandbox` also runs as published on the `cloudflare/sandbox` image over the HTTP and RPC transports; its preview URLs need a wildcard hostname at the load balancer, tunnels run cloudflared inside the container, and bucket mounts use the credentials the application passes.

## The image and the node

- `celld deploy` builds a Dockerfile in the project or pulls an image reference, using the `docker` CLI on `PATH` or the CLI that `CELLD_DOCKER` names (a Podman CLI works). It saves the image to `deploy/images/<key>.tar` in the fleet bucket, where the key hashes the image layers and config, so a redeploy of an unchanged image uploads nothing. A node loads the image into its own engine the first time a cell of the class starts, and never contacts a registry.
- `celld deploy` builds and pulls for `linux/amd64`, as Wrangler does; `CELLD_CONTAINER_PLATFORM` selects another platform. `celld dev` builds for the local machine and keeps the image in the local engine.
- The container runs on the node that owns the cell. Each node that serves a container class needs a Docker or Podman daemon (the Unix socket `DOCKER_HOST` names, or the default socket of Docker, Docker Desktop, OrbStack, or Podman). A node without an engine cannot activate a cell of a container class, and it serves every other class.

## The isolation boundary

Under the default runtime, a container shares the kernel of the node and is not a virtual machine. celld drops all Linux capabilities, sets `no-new-privileges`, keeps the daemon's default seccomp profile, limits the container to 1024 processes, runs an init as PID 1 that reaps orphans, and keeps two containers on one node from connecting to each other.

- Before the first container starts, the node installs nftables rules on its container bridges through a one-shot privileged container of the `celld-fence` image (which rides with every deployment that has a container). A container with `enableInternet: true` reaches the Internet, but not the node, another node, the private ranges `10/8`, `172.16/12`, `192.168/16`, or `100.64/10`, or the link-local range. A node that cannot install the rules starts no container.
- `enableInternet: false` attaches the container to an internal bridge with no route out. On macOS, an internal network publishes no port, so `celld dev` on macOS keeps egress on and logs a warning; the fence still applies.
- `CELLD_CONTAINER_RUNTIME` names the OCI runtime for every container on the node (for example `runsc` for gVisor or `kata` for a virtual machine); a `runtime` key in a `containers` entry overrides it for that class. If the daemon lacks the runtime, every `start()` fails with the daemon error. **For code you did not write, name a runtime that gives each container its own kernel, and keep the secrets in the Worker.**
- A container under a named runtime gets a written `/etc/resolv.conf` with `1.1.1.1` and `1.0.0.1` (or the `CELLD_CONTAINER_DNS` resolvers), because gVisor cannot reach the engine's built-in resolver. A container on the default runtime keeps the engine resolver unless `CELLD_CONTAINER_DNS` is set.

## Sleep, wake, and resources

- The inactivity timeout defaults to 10 minutes, as on Cloudflare. An idle eviction of the cell keeps the container running for that window, and the next activation on the same node reconnects to it. A move to another node, a node restart, a reset, or a node stop destroys the container. Ctrl-C on `celld dev` destroys the containers and keeps the local state.
- `instance_type` accepts `lite` (older name `dev`), `basic`, `standard-1` (alias `standard`), `standard-2`, `standard-3`, and `standard-4`, with the CPU and memory limits of the Cloudflare limits page. The default is `dev`: a sixteenth of a CPU and 256 MiB — name a larger type when the image boots an interpreter.
- The node counts the memory cap of every running container as committed memory, because the container cgroup is outside the node process. A container-heavy node therefore reports no headroom and sheds cells — set the node memory ceiling at or above the largest instance type in use, plus headroom.
- Each node publishes its running container count per class in the shared capacity sample. Before a start, a node sums the fleet count and its own live count against `max_instances`; a start over the cap fails and logs `container_start_failed` with the limit.

## Differences from Cloudflare

- A `containers` entry accepts `class_name`, `image`, `name`, `instance_type`, `max_instances`, and `runtime`; each other key stops the deployment. celld adds `runtime`, and it accepts `name` without using it.
- celld places a container on the node that owns the cell; Cloudflare can place a container away from its object.
- A node that serves a container class needs a Docker or Podman daemon; celld does not enforce the disk size of an instance type.
- `max_instances` converges across the fleet instead of holding centrally, so the fleet can exceed the cap for one refresh. `celld dev` enforces no cap.
- `inspect()`, `snapshotDirectory()`, `snapshotContainer()`, and the outbound interception methods reject with an error. `start()` checks `hardTimeout` and then ignores it (0 or less throws; a valid value has no effect).
- `getTcpPort(port).connect()` gives a socket with the lifetime of the event that opened it. A `monitor()` promise and an `exec()` process do not keep the object active after the handler answers.
- On macOS the node reaches a container through a published port, so the image must declare the port with `EXPOSE`; `enableInternet: false` has no effect on macOS.
- The container bridges carry no IPv6 address; the fence rejects the IPv6 link-local and unique-local ranges as well.
- A move of an object to another node stops its container, so the first `@cloudflare/sandbox` call after the move can fail with the SDK's `OperationInterruptedError`, as after a container restart on Cloudflare. The next call starts a fresh container.
