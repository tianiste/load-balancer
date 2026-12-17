# load-balancer

A small HTTP load balancer in Go. I built it to see what actually happens between "request comes in" and "some backend answers": how you pick a server, how you notice one died, and what you do with a request that was already on its way to it.

It's one file (`cmd/main.go`, ~230 lines) and uses only the standard library.

## What it does

- **Round-robin** across backends, using an atomic counter so concurrent requests don't fight over the index.
- **Skips dead backends.** If the next one is down, it walks forward until it finds a live one.
- **Retries, then fails over.** If a backend errors, the same request is retried on it up to 3 times (10 ms apart). After that the backend is marked down and the request moves to the next one. When there's nowhere left to go, the client gets a `503`.
- **Background health checks.** Every 20 seconds it opens a TCP connection to each backend and marks it up or down, so a server that comes back gets traffic again.
- Each backend sits behind Go's `httputil.ReverseProxy`; up/down state is guarded by a `sync.RWMutex`.

## Run it

You need Go and a couple of things listening on HTTP. Any servers work, for example:

```bash
python -m http.server 8080
python -m http.server 8081
```

Then start the load balancer:

```bash
go run ./cmd -port 3030 -backends "http://localhost:8080,http://localhost:8081"
```

and hit it a few times:

```bash
curl http://localhost:3030
```

Stop one of the backends and keep sending requests: they keep working, and the log shows the dead one being retried, marked down, and skipped.

| Flag | What it is | Default |
| --- | --- | --- |
| `-port` | port the load balancer listens on | `3030` |
| `-backends` | comma-separated backend URLs | `http://localhost:8080,http://localhost:8081` |

## Things I'd add next

- Least-connections or weighted round-robin instead of plain round-robin
- HTTP health checks (a real `/health` endpoint, not just "the port is open")
- A config file and HTTPS
- Tests that start fake backends and kill them mid-run

## Credits

Started from Kasvith's post ["Let's create a simple load balancer with Go"](https://kasvith.me/posts/lets-create-a-simple-lb-go/), then reworked and extended.
