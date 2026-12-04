# shop

Shop service of the ShopHub platform, written in Go. Each shop created on the platform runs as its own instance of this service, deployed on Kubernetes by [shop-operator](https://github.com/shophub-project-2026/shop-operator).

Team project (two students).

## Features

- Article catalog, cart and orders
- Payment verification on the Ethereum Sepolia testnet (disabled when no RPC URL is set)
- Two storage backends: PostgreSQL (default) or Redis
- Admin endpoints protected by the `X-Admin-Key` header
- CSRF protection, rate limiting, body size limit and security headers
- Prometheus metrics and OpenTelemetry tracing
- Unit and integration tests

## API

Health and metrics: `GET /healthz`, `GET /readyz`, `GET /metrics`. The endpoints below are served under `/api/v1`.

| Area | Endpoints |
|---|---|
| Articles | `GET /articles`, `GET /articles/{id}`, `POST`, `PUT`, `DELETE` (admin) |
| Cart | `GET /cart`, `POST /cart`, `DELETE /cart/{articleId}` |
| Orders | `POST /orders`, `GET /orders` (admin) |
| Payment | `GET /payment/pending`, `POST /payment/verify` |

## Run locally

Requires Go 1.25 and Docker.

```bash
docker compose -f docker-compose.dev.yml up -d
go run .
```

The service listens on `:8080`. It is configured through `SHOP_*` environment variables, for example `SHOP_DB_TYPE`, `SHOP_DB_HOST`, `SHOP_ADMIN_KEY`, `SHOP_ETH_RPC_URL` and `SHOP_OTLP_ENDPOINT`; see [internal/config/config.go](internal/config/config.go) for the full list and local defaults.

## Tests

```bash
go test ./...
go test -tags=integration ./...   # needs Docker
```
