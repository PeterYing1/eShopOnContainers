# eShopOnContainers API Interface Reference

## Web Applications (Browser)

| Service | External URL |
|---|---|
| **WebMVC** (MVC shopping app) | `http://host.docker.internal:5100` |
| **WebSPA** (Angular shopping app) | `http://host.docker.internal:5104` |
| **WebStatus** (Health checks dashboard) | `http://host.docker.internal:5107` |

---

## APIs — External (localhost access)

| Service | HTTP | gRPC |
|---|---|---|
| Catalog API | `http://localhost:5101` | `localhost:9101` |
| Ordering API | `http://localhost:5102` | `localhost:9102` |
| Basket API | `http://localhost:5103` | `localhost:9103` |
| Identity API | `http://localhost:5105` | — |
| Payment API | `http://localhost:5108` | — |
| Locations API | `http://localhost:5109` | — |
| Marketing API | `http://localhost:5110` | — |
| Ordering Background Tasks | `http://localhost:5111` | — |
| Ordering SignalR Hub | `http://localhost:5112` | — |
| Webhooks API | `http://localhost:5113` | — |
| Webhooks Client | `http://localhost:5114` | — |
| Mobile Shopping Aggregator | `http://localhost:5120` | — |
| Web Shopping Aggregator | `http://localhost:5121` | — |

---

## APIs — Internal (Docker network, container-to-container only)

| Service | Internal URL |
|---|---|
| Identity API | `http://identity-api` |
| Basket API | `http://basket-api` / `http://basket-api:81` (gRPC) |
| Catalog API | `http://catalog-api` / `http://catalog-api:81` (gRPC) |
| Ordering API | `http://ordering-api` / `http://ordering-api:81` (gRPC) |
| Marketing API | `http://marketing-api` |
| Payment API | `http://payment-api` |
| Locations API | `http://locations-api` |
| Webhooks API | `http://webhooks-api` |
| Ordering SignalR Hub | `http://ordering-signalrhub` |
| Mobile Shopping Aggregator | `http://mobileshoppingagg` |
| Web Shopping Aggregator | `http://webshoppingagg` |

---

## API Gateways (Envoy)

| Gateway | External | Admin |
|---|---|---|
| Web Shopping | `http://localhost:5202` | `http://localhost:15202` |
| Web Marketing | `http://localhost:5203` | `http://localhost:15203` |
| Mobile Shopping | `http://localhost:5200` | `http://localhost:15200` |
| Mobile Marketing | `http://localhost:5201` | `http://localhost:15201` |

---

## Swagger UI

Each API exposes Swagger at `{external-url}/swagger`, e.g.:

- `http://localhost:5101/swagger` (Catalog)
- `http://localhost:5102/swagger` (Ordering)
- `http://localhost:5103/swagger` (Basket)
- `http://localhost:5105/swagger` (Identity)
- `http://localhost:5108/swagger` (Payment)
- `http://localhost:5109/swagger` (Locations)
- `http://localhost:5110/swagger` (Marketing)
- `http://localhost:5113/swagger` (Webhooks)

---

## Infrastructure

| Service | URL |
|---|---|
| Seq (log viewer) | `http://localhost:5340` |
| RabbitMQ Management | `http://localhost:15672` |
| SQL Server | `localhost:5433` |
| MongoDB | `localhost:27017` |
| Redis | `localhost:6379` |
