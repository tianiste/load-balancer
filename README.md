# load-balancer

An HTTP load balancer in Go using only the standard library. It spreads requests across backends with round-robin, skips backends that are down, and retries failed requests on another backend.

## How it works

- **Reverse proxy.** Each backend gets its own `httputil.ReverseProxy`.
- **Round-robin with an atomic counter.** `sync/atomic` picks the next index without a global lock; backends marked down are skipped.
- **Per-backend state.** Each backend's up/down flag is guarded by a `sync.RWMutex`, so many requests can read it while the health checker writes it.
- **Active health checks.** Every 20 seconds a goroutine opens a TCP connection to each backend (2 s timeout) and marks it up or down.
- **Passive health checks and retries.** When a proxied request fails, the proxy's `ErrorHandler` retries the same backend up to 3 times (10 ms apart), then marks it down and sends the request to the next backend. Retry and attempt counts travel in the request `context`. Once more than 3 attempts have failed, the client gets `503 Service Unavailable`.

## Run

Requires Go 1.25+.

Start two or more backends. Any HTTP server works, for example:

```sh
python3 -m http.server 8080
python3 -m http.server 8081
```

Start the load balancer:

```sh
go run ./cmd -port 3030 -backends "http://localhost:8080,http://localhost:8081"
```

Send requests:

```sh
curl -i http://localhost:3030/
```

Requests alternate between the backends. Stop one backend and requests keep succeeding on the other; stop both and you get `503`.

## Flags

| Flag | Description | Default |
| --- | --- | --- |
| `-port` | Port the load balancer listens on | `3030` |
| `-backends` | Comma-separated backend URLs | `http://localhost:8080,http://localhost:8081` |

## Possible improvements

- Weighted round-robin or least-connections
- Bringing a backend back up as soon as it recovers, not only on the next health-check tick
- Config file instead of flags
- HTTPS

## Credits

Built by following [Let's create a simple load balancer with Go](https://kasvith.me/posts/lets-create-a-simple-lb-go/).
