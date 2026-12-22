# xurl

![ci tests](https://github.com/brsyuksel/xurl/actions/workflows/ci.yml/badge.svg)

[![Scala Steward badge](https://img.shields.io/badge/Scala_Steward-helping-blue.svg?style=flat&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAA4AAAAQCAMAAAARSr4IAAAAVFBMVEUAAACHjojlOy5NWlrKzcYRKjGFjIbp293YycuLa3pYY2LSqql4f3pCUFTgSjNodYRmcXUsPD/NTTbjRS+2jomhgnzNc223cGvZS0HaSD0XLjbaSjElhIr+AAAAAXRSTlMAQObYZgAAAHlJREFUCNdNyosOwyAIhWHAQS1Vt7a77/3fcxxdmv0xwmckutAR1nkm4ggbyEcg/wWmlGLDAA3oL50xi6fk5ffZ3E2E3QfZDCcCN2YtbEWZt+Drc6u6rlqv7Uk0LdKqqr5rk2UCRXOk0vmQKGfc94nOJyQjouF9H/wCc9gECEYfONoAAAAASUVORK5CYII=)](https://scala-steward.org)

![Cats Friendly Badge](https://typelevel.org/cats/img/cats-badge-tiny.png) 

An HTTP URL shortener built with Scala and functional programming libraries.

## Stack

| Component | Version |
|-----------|---------|
| Scala | 2.13.18 |
| Cats | 2.13.0 |
| Cats Effect | 3.7.1 |
| Refined | 0.11.4 |
| http4s | 0.23.39 |
| http4s Play JSON | 0.23.16 |
| http4s Prometheus metrics | 0.26.0 |
| Skunk | 1.0.0 |
| redis4cats | 2.0.6 |
| Play JSON | 3.0.6 |
| PureConfig | 0.17.12 |
| SLF4J Simple | 2.0.20 |
| Weaver (tests) | 0.13.2 |

## Run locally

The application uses PostgreSQL and Redis. Start those services with Docker Compose; PostgreSQL initializes its schema from `ci/ddl`:

```bash
docker compose up -d postgres redis
sbt run
```

The server listens on `http://localhost:8888`. Defaults are defined in `src/main/resources/application.conf`:

| Setting | Default |
|---------|---------|
| HTTP host / port | `*` / `8888` |
| PostgreSQL host / port | `localhost` / `5432` |
| PostgreSQL database / user | `xurl` / `postgres` |
| PostgreSQL password | `postgres` |
| Redis URL | `redis://localhost` |
| Cache expiration | `24 h` |

Change `application.conf` for other local or deployment settings. The PostgreSQL credentials shown here are development defaults.

## Test and package

Unit tests do not require running services. Integration tests use PostgreSQL and Redis:

```bash
sbt test
docker compose up -d postgres redis
sbt it:test
```

`sbt ci` runs Scalafix and Scalafmt checks, then unit and integration tests; start PostgreSQL and Redis before running it.

To stage a runnable distribution:

```bash
sbt Universal/stage
./target/universal/stage/bin/xurl
```

The application still needs PostgreSQL and Redis when launched from the staged distribution.

## HTTP API

- `GET /_health` reports the status of PostgreSQL and Redis:

  ```json
  {
    "storage": true,
    "cache": true
  }
  ```

- `GET /api/v1/urls?offset=0&limit=10` lists shortened URLs. `offset` defaults to `0` and `limit` to `10`.
- `GET /api/v1/urls/{code}` returns one URL, or `404` if the code is unknown.
- `POST /api/v1/urls` creates a short URL and returns `201 Created`:

  ```bash
  curl -i -X POST http://localhost:8888/api/v1/urls \
    -H 'Content-Type: application/json' \
    -d '{"url":"https://example.com"}'
  ```

  ```json
  {
    "code": "Fb",
    "address": "https://example.com",
    "hit": 0,
    "created_at": "2026-01-15T12:30:00"
  }
  ```

- `GET /{code}` permanently redirects to the original URL (`301 Moved Permanently`).
- `GET /_prometheus/metrics` exposes Prometheus JVM and HTTP server metrics.

## Monitoring

Start the full local monitoring stack with `docker compose up -d`. This starts PostgreSQL, Redis, Prometheus, Grafana, and their exporters; the xurl application is started separately with `sbt run`.

- Grafana: `http://localhost:3000` (default credentials: `admin` / `admin`)
- Grafana dashboard: `xurl`
- Prometheus metrics: `http://localhost:8888/_prometheus/metrics`

Prometheus is configured to scrape the xurl process on the host at `host.docker.internal:8888`.

## Docker image

The Dockerfile builds a GraalVM native image:

```bash
docker build -t xurl:latest .
docker run --rm --network host xurl:latest
```

The example uses host networking so the container can reach PostgreSQL and Redis on the host using the default configuration. If using a different network setup, configure the database and Redis hosts in `application.conf` accordingly.

> Native-image builds have a known issue where the Prometheus metrics endpoint may return HTTP 500.
