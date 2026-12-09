
# Food Delivery — Event-Driven Microservices

**Independent services. Asynchronous communication. Distributed workflows.**

A microservices-based food ordering application built to explore service boundaries, event-driven communication and containerised deployment.

The project separates authentication, food listings, orders, payments and expiration processing into independently organised services.

---

## System Architecture

```mermaid
flowchart TD
    UI[Next.js Client] --> AUTH[Auth Service]
    UI --> FOOD[Foods Service]
    UI --> ORD[Orders Service]
    UI --> PAY[Payment Service]

    FOOD <--> NATS[NATS Streaming]
    ORD <--> NATS
    PAY <--> NATS
    EXP[Expiration Worker] <--> NATS

    ORD --> OM[(MongoDB)]
    FOOD --> FM[(MongoDB)]
    AUTH --> AM[(MongoDB)]
    PAY --> PM[(MongoDB)]

    EXP --> REDIS[(Redis / Bull Queue)]
    PAY --> STRIPE[Stripe]
```

## Services

| Service | Responsibility |
|---|---|
| `auth/` | Registration, login, logout and current-user endpoints |
| `client/` | Next.js application for browsing and ordering |
| `foods/` | Food listing and management |
| `orders/` | Order creation, retrieval and cancellation |
| `payment/` | Payment processing and payment events |
| `expiration/` | Delayed order expiration workflows |
| `custom/` | Shared event contracts, errors and middleware |

## Engineering Concepts

### Event-Driven Communication

Services exchange domain events through **NATS Streaming** rather than relying exclusively on synchronous HTTP calls.

Examples represented in the codebase include:

- Food creation and updates.
- Order creation and cancellation.
- Payment creation.
- Order expiration.

### Distributed Order Lifecycle

```text
Create Order
     |
     v
OrderCreated Event
     |
     +----> Payment Service
     |
     +----> Expiration Worker
                 |
                 v
          ExpirationComplete Event
```

A successful payment publishes a payment event which the order service can consume to update order state.

### Infrastructure

- Dockerfiles for application services.
- Kubernetes Deployments and Services.
- NGINX ingress manifests.
- Skaffold development configuration.
- GitHub Actions workflows for service builds and deployment.

## Technology Stack

| Area | Technologies |
|---|---|
| Backend | Node.js, Express, TypeScript |
| Frontend | Next.js, React |
| Messaging | NATS Streaming |
| Persistence | MongoDB, Mongoose |
| Background jobs | Redis, Bull |
| Payment integration | Stripe |
| Containers | Docker |
| Orchestration | Kubernetes |
| Local workflow | Skaffold |
| Automation | GitHub Actions |

## Project Structure

```text
auth/
client/
custom/
expiration/
foods/
orders/
payment/
infra/
├── k8s/
├── k8s-dev/
└── k8s-prod/
.github/workflows/
skaffold.yaml
```

## Local Development

The repository uses a Kubernetes-oriented development workflow.

Prerequisites include:

- Docker
- Kubernetes cluster
- kubectl
- Skaffold compatible with the repository's configuration
- Configured ingress, image names and application secrets

The checked-in `skaffold.yaml` defines local image builds and Kubernetes manifests.

With the required local configuration in place:

```bash
skaffold dev
```

The repository uses older framework and NATS Streaming versions, so modern local environments may require dependency and tooling updates.

## Project Scope

This is a **distributed-systems engineering reference project**, not a currently maintained production food-delivery service.

Its value is in demonstrating event-driven workflows, independently structured services, data ownership boundaries and container orchestration.

---

**Built by [Aravind Kumar](https://github.com/aravindkdev)**
