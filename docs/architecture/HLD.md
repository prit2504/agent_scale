# Agentic AI Workspace — High-Level Design

## Milestone 1 local foundation

```mermaid
flowchart LR
    Browser -->|Pages, assets, and user actions| Web["Next.js"]
    Web -->|Private HTTP requests| API["FastAPI"]
    API -->|SQL| DB[("PostgreSQL")]
```

- **Next.js** owns pages, rendering, and user interaction.
- **FastAPI** owns the application API, authentication, authorization,
  business operations, and database access.
- **PostgreSQL** stores durable relational state and enforces data constraints.
- **Docker Compose** defines the local runtime and network for the three components.

## Backend deployment

FastAPI runs as one application with logical modules for domains such as
workspace membership and conversations as those capabilities are added.
Next.js is the browser-facing entry point. Its server forwards application
requests to FastAPI, which is reachable only from Next.js on the private
application network in production. Local development may publish FastAPI
on a loopback-only host port for direct developer testing via Swagger UI.
