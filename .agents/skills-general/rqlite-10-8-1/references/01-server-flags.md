# rqlited flag reference (10.8.1)

Complete `rqlited` command-line flag reference for rqlite 10.8.1, from the server's flag definitions (`cmd/rqlited/flags.toml`).

Usage: `rqlited [flags] <data directory>` — the data directory is a required positional argument.


### General

| Flag | Type | Default | Description |
|---|---|---|---|
| `-version` | bool | false | Show version information and exit |
| `-node-id` | string | (none) | Unique ID for node. If not set, set to advertised Raft address |

### HTTP API

| Flag | Type | Default | Description |
|---|---|---|---|
| `-http-addr` | string | localhost:4001 | HTTP server bind address. To enable HTTPS, set X.509 certificate and key |
| `-http-adv-addr` | string | (none) | Advertised HTTP address. If not set, same as HTTP server bind address |
| `-http-allow-origin` | string | (none) | Value to set for Access-Control-Allow-Origin HTTP header |
| `-http-pprof` | bool | false | Enable serving of pprof profiling information over HTTP |

### HTTPS and client authentication

| Flag | Type | Default | Description |
|---|---|---|---|
| `-http-cert` | string | (none) | Path to HTTPS X.509 certificate |
| `-http-key` | string | (none) | Path to HTTPS X.509 private key |
| `-http-ca-cert` | string | (none) | Path to X.509 CA certificate for HTTPS |
| `-http-verify-client` | bool | false | Enable mutual TLS for HTTPS |
| `-http-verify-common-name` | string | (none) | Required Common Name on client certificates. If not set, no Common Name required |
| `-auth` | string | (none) | Path to authentication and authorization file. If not set, not enabled |

### Node-to-node encryption

| Flag | Type | Default | Description |
|---|---|---|---|
| `-node-cert` | string | (none) | Path to X.509 certificate for node-to-node mutual authentication and encryption |
| `-node-key` | string | (none) | Path to X.509 private key for node-to-node mutual authentication and encryption |
| `-node-ca-cert` | string | (none) | Path to X.509 CA certificate for node-to-node encryption |
| `-node-no-verify` | bool | false | Skip verification of any presented certificate |
| `-node-verify-client` | bool | false | Enable mutual TLS for node-to-node communication |
| `-node-verify-server-name` | string | (none) | Hostname to verify on certificate returned by a node |
| `-node-verify-common-name` | string | (none) | Required Common Name on incoming peer certificates. If not set, no Common Name required |

### Clustering

| Flag | Type | Default | Description |
|---|---|---|---|
| `-raft-addr` | string | localhost:4002 | Raft communication bind address |
| `-raft-adv-addr` | string | (none) | Advertised Raft communication address. If not set, same as Raft bind address |
| `-node-max-request-size` | int | 1073741824 | Maximum size in bytes of internode request |
| `-join` | string | (none) | Comma-delimited list of nodes, in host:port form, through which a cluster can be joined |
| `-join-attempts` | int | 5 | Number of join attempts to make |
| `-join-interval` | time.Duration | 3s | Period between join attempts |
| `-join-as` | string | (none) | Username in authentication file to join as. If not set, joins anonymously |
| `-bootstrap-expect` | int | 0 | Minimum number of nodes required for a bootstrap |
| `-bootstrap-expect-timeout` | time.Duration | 120s | Maximum time for bootstrap process |
| `-raft-non-voter` | bool | false | Configure as non-voting node |
| `-cluster-connect-timeout` | time.Duration | 30s | Timeout for initial connection to other nodes |
| `-compress-snap-transport` | bool | false | Enable compression when transferring snapshots between nodes |

### Node discovery

| Flag | Type | Default | Description |
|---|---|---|---|
| `-disco-mode` | string | (none) | Choose clustering discovery mode. If not set, no node discovery is performed |
| `-disco-key` | string | rqlite | Key prefix for cluster discovery service |
| `-disco-config` | string | (none) | Set discovery config, or path to cluster discovery config file |

### Raft consensus tuning

| Flag | Type | Default | Description |
|---|---|---|---|
| `-raft-log-level` | string | WARN | Minimum log level for Raft module |
| `-raft-snap` | uint64 | 8192 | Number of outstanding log entries which triggers Raft snapshot |
| `-raft-snap-wal-size` | uint64 | 4194304 | SQLite WAL file size in bytes which triggers Raft snapshot. Set to 0 to disable |
| `-raft-snap-int` | time.Duration | 5s | Snapshot threshold check interval |
| `-raft-leader-lease-timeout` | time.Duration | 0s | Raft leader lease timeout. Use 0s for Raft default |
| `-raft-heartbeat-timeout` | time.Duration | 1s | Raft heartbeat timeout |
| `-raft-commit-timeout` | time.Duration | 50ms | Raft commit timeout |
| `-raft-election-timeout` | time.Duration | 1s | Raft election timeout |
| `-raft-apply-timeout` | time.Duration | 10s | Raft apply timeout |
| `-raft-remove-shutdown` | bool | false | Shutdown Raft if node removed from cluster |
| `-raft-cluster-remove-shutdown` | bool | false | Node removes itself from cluster on graceful shutdown |
| `-raft-shutdown-stepdown` | bool | true | If leader, stepdown before shutting down. Enabled by default |
| `-raft-reap-node-timeout` | time.Duration | 0h | Time after which a non-reachable voting node will be reaped. If not set, no reaping takes place |
| `-raft-reap-read-only-node-timeout` | time.Duration | 0h | Time after which a non-reachable read replica (non-voting) node will be reaped. If not set, no reaping takes place |

### SQLite database

| Flag | Type | Default | Description |
|---|---|---|---|
| `-fk` | bool | false | Enable SQLite foreign key constraints |
| `-db-max-ro-conns` | int | 256 | Maximum number of read-only connections to database |
| `-auto-vacuum-int` | time.Duration | 0s | Period between automatic VACUUMs. If not set, not enabled |
| `-auto-optimize-int` | time.Duration | 24h | Period between automatic 'PRAGMA optimize'. Set to 0h to disable |
| `-extensions-path` | []string | (none) | Comma-delimited list of paths to directories, zipfiles, or tar.gz files containing SQLite extensions |
| `-query-log` | string | (none) | Set to 'stderr' to log every SQL statement, or to path of query-log config file. If not set, query logging not enabled |

### Queued Writes

| Flag | Type | Default | Description |
|---|---|---|---|
| `-write-queue-capacity` | int | 1024 | Queued Writes queue capacity |
| `-write-queue-batch-size` | int | 128 | Queued Writes queue batch size |
| `-write-queue-timeout` | time.Duration | 50ms | Queued Writes queue timeout |
| `-write-queue-tx` | bool | false | Use a transaction when processing a queued write |
| `-write-queue-retry` | int | 1 | How many times to retry a queued write |

### Backup and restore

| Flag | Type | Default | Description |
|---|---|---|---|
| `-auto-backup` | string | (none) | Path to automatic backup configuration file. If not set, not enabled |
| `-auto-restore` | string | (none) | Path to automatic restore configuration file. If not set, not enabled |

### Change Data Capture

| Flag | Type | Default | Description |
|---|---|---|---|
| `-cdc-config` | string | (none) | Set CDC HTTP endpoint, or path to CDC config file. If not set, CDC not enabled |

### Clustering

| Flag | Type | Default | Description |
|---|---|---|---|
| `-cdc-as` | string | (none) | Username in authentication file to perform internode CDC operations. If not set, performs CDC operations anonymously |

### Observability and profiling

| Flag | Type | Default | Description |
|---|---|---|---|
| `-otlp-endpoint` | string | (none) | Address of OpenTelemetry Collector for metrics. If not set, OTLP reporting not enabled |
| `-otlp-metrics-interval` | time.Duration | 30s | Period between OTLP metric exports |
| `-otlp-insecure` | bool | false | Use plaintext gRPC when communicating with the OpenTelemetry Collector |
| `-otlp-no-verify` | bool | false | Skip verification of the OpenTelemetry Collector certificate |
| `-otlp-ca-cert` | string | (none) | Path to X.509 CA certificate for verifying the OpenTelemetry Collector |
| `-otlp-cert` | string | (none) | Path to X.509 certificate for mutual TLS with the OpenTelemetry Collector |
| `-otlp-key` | string | (none) | Path to X.509 private key for mutual TLS with the OpenTelemetry Collector |
| `-cpu-profile` | string | (none) | Path to file for CPU profiling information |
| `-mem-profile` | string | (none) | Path to file for memory profiling information |
| `-trace-profile` | string | (none) | Path to file for trace profiling information |
