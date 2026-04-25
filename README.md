# Express API — She Code Africa
## Racheal Adeyemo

A simple Node.js Express API with 2 endpoints, containerized 
with Docker and monitored with Prometheus, Grafana and Blackbox.

## Endpoints
- `GET /` — Returns Hello World message
- `GET /health` — Returns server health status

## Running Containers
| Container | Image | Port |
|-----------|-------|------|
| express-api | custom build | 3000 |
| prometheus | prom/prometheus | 9090 |
| grafana | grafana/grafana | 3001 |
| blackbox | prom/blackbox-exporter | 9115 |

## How to Run
```bash
docker-compose up -d
```

## Services
- **Express API** → http://localhost:3000
- **Prometheus** → http://localhost:9090
- **Grafana** → http://localhost:3001 (admin/admin)
- **Blackbox** → http://localhost:9115