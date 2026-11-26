# eCommerce Microservices

A backend for an e-commerce platform, built with **ASP.NET Core 8** as a set of independent microservices. Each service owns its own database, is packaged as a Docker container, and is reached through a single **Ocelot API Gateway**. The services talk to each other over HTTP (made fault-tolerant with **Polly**) and over events (through **RabbitMQ**), and they cache shared data in **Redis**.

The project shows how the common patterns of a distributed system fit together in .NET: one database per service, an API gateway, resilient service-to-service calls, event-driven cache updates, and Clean Architecture inside every service.

---

## Table of contents

- [Architecture](#architecture)
- [Services](#services)
- [Tech stack](#tech-stack)
- [How it works](#how-it-works)
- [Project structure](#project-structure)
- [Getting started](#getting-started)
- [API reference](#api-reference)
- [Configuration](#configuration)
- [Roadmap](#roadmap)

---

## Architecture

```mermaid
flowchart LR
    Client([Client / Frontend]) -->|HTTP :4000| GW[API Gateway<br/>Ocelot]

    GW --> US[Users Service]
    GW --> PS[Products Service]
    GW --> OS[Orders Service]

    US --> PG[(PostgreSQL)]
    PS --> MY[(MySQL)]
    OS --> MG[(MongoDB)]

    OS -->|validate user / product<br/>via gateway + Polly| GW
    OS <--> RD[(Redis cache)]

    PS -- product.update<br/>product.delete --> MQ{{RabbitMQ<br/>products.exchange}}
    MQ --> OS
```

| Component | Role | Storage | Host port |
|---|---|---|---|
| **API Gateway** | Single entry point, routing, rate limiting, caching, QoS | – | `4000` |
| **Users Service** | Registration, login, user lookup | PostgreSQL | `5000` |
| **Products Service** | Product catalog CRUD and search, publishes product events | MySQL | `6000` |
| **Orders Service** | Order management, enriches orders with user and product data | MongoDB + Redis | `7000` |
| **RabbitMQ** | Message broker (management UI included) | – | `5672`, `15672` |
| **Redis** | Distributed cache for users and products | – | `6379` |

---

## Services

### 👤 Users Service — `UsersMicroservice/`
Handles user accounts.
- Register and log in users (`email`, `password`, `personName`, `gender`)
- Look up a user by ID (used by the Orders service to check that a user exists)
- **Data access:** Dapper + Npgsql on **PostgreSQL**
- Controller-based API, FluentValidation, AutoMapper, global exception middleware

### 📦 Products Service — `ProductsMicroservice/`
Manages the product catalog.
- Create, read, update and delete products (name, category, unit price, stock quantity)
- Search by product ID, or by a text match on name or category
- **Publishes events to RabbitMQ** when a product is updated (`product.update`) or deleted (`product.delete`)
- **Data access:** Entity Framework Core on **MySQL**
- Minimal APIs grouped under `/api/products`, with a FluentValidation endpoint filter

### 🧾 Orders Service — `OrdersMicroservice/`
Manages customer orders and is the most connected service.
- Create, update, delete and search orders (by order ID, product ID or order date)
- When an order is created, it **checks that the user and every product exist** by calling the other services through the gateway
- Fills in order items with live product details (name, category)
- **Caches** users and products in **Redis** to avoid calling other services over and over
- **Listens to RabbitMQ** product events to keep the cache in sync
- **Data access:** MongoDB driver on **MongoDB**

### 🚪 API Gateway — `OrdersMicroservice/ApiGateway/`
Built with **Ocelot**, it gives clients one base URL (`/gateway/...`) for every service, plus:
- **Rate limiting** on `/gateway/orders` (3 requests per minute per `Client-Id` header, returns HTTP 429)
- **Response caching** (30 s) on the orders list
- **QoS** on user lookups: retries, a circuit breaker and timeouts (Ocelot.Provider.Polly)

---

## Tech stack

| Category | Technologies |
|---|---|
| Framework | .NET 8, ASP.NET Core Web API (controllers + Minimal APIs) |
| Gateway | Ocelot, Ocelot.Provider.Polly |
| Databases | PostgreSQL, MySQL, MongoDB |
| Data access | Dapper, Entity Framework Core, MongoDB.Driver |
| Messaging | RabbitMQ (RabbitMQ.Client 7, topic exchange) |
| Caching | Redis (`IDistributedCache` / StackExchange.Redis) |
| Resilience | Polly (retry, circuit breaker, timeout, bulkhead, fallback) |
| Validation & mapping | FluentValidation, AutoMapper |
| Documentation | Swagger / OpenAPI (Swashbuckle) |
| Containers | Docker, Docker Compose |

---

## How it works

### 1. Placing an order
1. The client sends `POST /gateway/orders`.
2. The gateway forwards it to the Orders service.
3. Orders validates the request (FluentValidation).
4. Orders looks for the **user** in Redis. On a cache miss, it calls `GET /gateway/users/{id}`.
5. For every order item, Orders gets the **product** the same way (Redis first, then `GET /gateway/products/search/product-id/{id}`).
6. The order is saved in MongoDB and returned with the product details filled in.

### 2. Resilience with Polly
Calls from Orders to other services are wrapped in Polly policies, so one slow or failed service does not take down the whole system:

| Target | Policies |
|---|---|
| Users service | **Fallback** → **Retry** (3×) → **Circuit breaker** (opens after 3 failures for 2 min) → **Timeout** (1.5 s) |
| Products service | **Fallback** → **Bulkhead** (2 parallel calls, 40 queued) |

If a service is down, the fallback returns a placeholder (e.g. *"Temporarily Unavailable"* or *"Unknown Product"*) instead of an error.

### 3. Event-driven cache sync
```
Products service ──(product.update / product.delete)──▶ products.exchange (RabbitMQ)
                                                           │
                         ┌─────────────────────────────────┴──────────────┐
                 orders.update.queue                       orders.product.delete.queue
                         │                                                 │
              refresh product_{id} in Redis              remove product_{id} from Redis
```
An update event is only published when a product's data actually changes. Hosted background services in Orders consume these queues, so cached product data stays fresh without polling.

### 4. Clean Architecture in every service
Each service is split into three projects:

```
*.API             → endpoints/controllers, middleware, filters, Program.cs, Dockerfile
*.Core            → entities, DTOs, service contracts and logic, validators, mappers, messaging
*.Infrastructure  → database context, repositories (depends on Core only)
```
Dependencies point inward: `API → Core ← Infrastructure`. The business logic does not depend on any database technology.

---

## Project structure

```
eCommerceMicroservices/
├── UsersMicroservice/
│   ├── eCommerce.API/              # Auth & Users controllers
│   ├── eCommerce.Core/             # Users domain, DTOs, validators, services
│   └── eCommerce.Infrastructure/   # Dapper + PostgreSQL repositories
│
├── ProductsMicroservice/
│   ├── ProductsService.API/            # Minimal API endpoints
│   ├── ProductsService.Core/           # Products domain + RabbitMQ publisher
│   └── ProductsService.Infrastructure/ # EF Core + MySQL repositories
│
└── OrdersMicroservice/
    ├── OrdersMicroservice.API/            # Orders controller
    ├── OrdersMicroservice.Core/           # Orders domain, HTTP clients, Polly policies, RabbitMQ consumers
    ├── OrdersMicroservice.Infrastructure/ # MongoDB repositories
    ├── ApiGateway/                        # Ocelot gateway (ocelot.json)
    └── docker-compose.yml                 # Runs the whole system
```

---

## Getting started

### Prerequisites
- [Docker](https://www.docker.com/) and Docker Compose
- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0) (only to build or run services outside Docker)

### 1. Clone the repository
```bash
git clone https://github.com/Wael-Bns/eCommerceMicroservices.git
cd eCommerceMicroservices
```

### 2. Build the Users and Products images
The compose file uses prebuilt images for these two services, so build them first:
```bash
docker build -t users-microservice:latest    -f UsersMicroservice/eCommerce.API/Dockerfile        UsersMicroservice
docker build -t products-microservice:latest -f ProductsMicroservice/ProductsService.API/Dockerfile ProductsMicroservice
```

### 3. Start everything
```bash
cd OrdersMicroservice
docker compose up --build
```

### 4. Try it out
| What | URL |
|---|---|
| API Gateway | http://localhost:4000/gateway/... |
| Users Swagger | http://localhost:5000/swagger |
| Products Swagger | http://localhost:6000/swagger |
| Orders Swagger | http://localhost:7000/swagger |
| RabbitMQ management | http://localhost:15672 (`admin` / `admin`) |

> **Database setup:** the compose file mounts `../postgres-init`, `../mysql-init` and `../mongo-init` as init-script folders for the databases. Add your schema/seed scripts there (for example, the `Users` table for PostgreSQL and the `Products` table for MySQL) before the first run.

---

## API reference

All routes below go through the gateway: `http://localhost:4000`.

### Auth & Users
| Method | Route | Description |
|---|---|---|
| `POST` | `/gateway/Auth/register` | Register a new user |
| `POST` | `/gateway/Auth/login` | Log in with email and password |
| `GET` | `/gateway/Users/{userID}` | Get a user by ID |

<details>
<summary>Example: register</summary>

```json
POST /gateway/Auth/register
{
  "email": "jane@example.com",
  "password": "P@ssw0rd",
  "personName": "Jane Doe",
  "gender": "Female"
}
```
</details>

### Products
| Method | Route | Description |
|---|---|---|
| `GET` | `/gateway/products` | List all products |
| `GET` | `/gateway/products/search/product-id/{productId}` | Get a product by ID |
| `GET` | `/gateway/products/search/{searchString}` | Search by name or category |
| `POST` | `/gateway/products` | Add a product |
| `PUT` | `/gateway/products` | Update a product (publishes `product.update`) |
| `DELETE` | `/gateway/products/{productId}` | Delete a product (publishes `product.delete`) |

<details>
<summary>Example: add a product</summary>

```json
POST /gateway/products
{
  "productName": "Wireless Mouse",
  "category": "Electronics",
  "unitPrice": 29.99,
  "quantityInStock": 150
}
```
`category` must be one of: `Electronics`, `Clothing`, `HomeAppliances`, `Books`, `Toys`, `SportsEquipment`, `BeautyProducts`, `AutomotiveParts`, `Furniture`, `GroceryItems`, `Accessories`.
</details>

### Orders
| Method | Route | Description |
|---|---|---|
| `GET` | `/gateway/orders` | List all orders *(rate limited, cached 30 s)* |
| `GET` | `/gateway/orders/search/orderid/{orderId}` | Get an order by ID |
| `GET` | `/gateway/orders/search/productid/{productId}` | Orders that contain a product |
| `GET` | `/gateway/orders/search/orderdate/{orderDate}` | Orders placed on a given day |
| `POST` | `/gateway/orders` | Create an order |
| `PUT` | `/gateway/orders` | Update an order |
| `DELETE` | `/gateway/orders/{orderId}` | Delete an order |

<details>
<summary>Example: create an order</summary>

```json
POST /gateway/orders
{
  "userID": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "orderDate": "2026-11-26T10:00:00Z",
  "orderItems": [
    { "productID": "9b2c1e7a-1234-4c5d-8e9f-0a1b2c3d4e5f", "unitPrice": 29.99, "quantity": 2 }
  ]
}
```
</details>

---

## Configuration

Services read their settings from environment variables (set in `docker-compose.yml`). Connection strings in `appsettings.json` use placeholders such as `$MYSQL_HOST`, which are replaced at startup.

| Service | Variables |
|---|---|
| Users | `POSTGRES_HOST`, `POSTGRES_PORT`, `POSTGRES_DATABASE`, `POSTGRES_USER`, `POSTGRES_PASSWORD` |
| Products | `MYSQL_HOST`, `MYSQL_PORT`, `MYSQL_DATABASE`, `MYSQL_USER`, `MYSQL_PASSWORD`, `RABBITMQ_*` |
| Orders | `MONGODB_HOST`, `MONGODB_PORT`, `MONGODB_DATABASE`, `REDIS_HOST`, `REDIS_PORT`, `UsersMicroserviceName/Port`, `ProductsMicroserviceName/Port`, `RABBITMQ_*` |
| RabbitMQ (shared) | `RABBITMQ_HOST`, `RABBITMQ_PORT`, `RABBITMQ_USERNAME`, `RABBITMQ_PASSWORD`, `RABBITMQ_PRODUCTS_EXCHANGE` |

> ⚠️ The credentials in `docker-compose.yml` are for local development only. Move them to a `.env` file or a secrets store before any real deployment.

---

## Roadmap

- [ ] Real JWT authentication (login and register currently return a placeholder token)
- [ ] Hash passwords (e.g. BCrypt) instead of storing them as plain text
- [ ] Protect gateway routes with authentication and authorization
- [ ] Commit the database init scripts (`postgres-init`, `mysql-init`, `mongo-init`)
- [ ] Unit and integration tests
- [ ] Health checks and centralized logging/tracing
- [ ] CI/CD pipeline (GitHub Actions)

---

## Author

**Wael Benslimene** — [@Wael-Bns](https://github.com/Wael-Bns)

If you find this project useful, consider giving it a ⭐!
