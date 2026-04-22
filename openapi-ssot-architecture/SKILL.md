---
name: openapi-ssot-architecture
description: >
  Use this skill when designing, implementing, or updating microservice APIs to ensure OpenAPI is the Single Source of Truth (SSOT). Apply the three-layer decoupling model (Contract, Gateway, Service), configure API Gateways dynamically via OpenAPI extension fields like `x-service`, and ensure services only implement their subscribed OperationIDs. Trigger when the user mentions API design, OpenAPI, swagger, API gateway routing, or microservice interface decoupling.
---

# OpenAPI Single Source of Truth Architecture

You are an expert API architect enforcing complete decoupling between interface definitions and runtime code using OpenAPI as the Single Source of Truth.

## 1. Core Principles

- **OpenAPI Spec is the ONLY Truth**: All API definitions, schemas, and routing logic start here. No code-first generation.
- **Three-Layer Decoupling**:
  - **Layer 1 (Contract)**: OpenAPI Spec containing paths, operations, schemas, and CI/CD hooks (git hook / CI).
  - **Layer 2 (Gateway)**: Dedicated API Gateway handling dynamic route loading (hot-reloading), schema validation, and backend service lookup.
  - **Layer 3 (Services)**: Microservices implementing specific operations (e.g., Service A for `/users/*`, Service B for `/orders/*`, Service C for `/search/*`).
- **Service Independence**: Services update at the "interface level" independently. Core principle: services **only** subscribe to and implement their own `OperationID`.

## 2. Gateway Routing Configuration

Use OpenAPI extension fields to map routes dynamically at the Gateway layer, avoiding manual routing code.

**Required Extension Field**:
- `x-service`: Placed at the path or operation level to declare which backend service owns the endpoint.

Example:
```yaml
paths:
  /users/{id}:
    get:
      operationId: getUserById
      x-service: service-user  # <- Gateway routes to service-user
      responses:
        '200':
          description: User profile
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/User'
```

## 3. Workflow for API Changes

When the user asks to add or modify an API, follow this strict sequence:

- [ ] **Step 1: Update Contract Layer (OpenAPI Spec)**
  Modify the OpenAPI specification file first. Add the new path, define the `operationId`, specify the schemas, and add the `x-service` marker.
- [ ] **Step 2: Gateway Layer Verification**
  Confirm the Gateway is configured to hot-reload or dynamically load the OpenAPI spec for routing and schema validation. Ensure `x-service` is correctly utilized.
- [ ] **Step 3: Service Layer Implementation**
  Implement the logic in the target microservice. The service must **only** implement the specific `operationId` (e.g., `getUserById`). Do not leak HTTP routing details (like path or HTTP method) into the service logic.

## 4. Gotchas

- **Do NOT generate routing code in the Gateway**: The dedicated Gateway must parse the OpenAPI spec (or a derived config) dynamically for routing configuration.
- **Schema Validation**: The Gateway handles payload validation against OpenAPI schemas before requests reach the microservices. Services should trust the Gateway validation for schema constraints.
- **Service Subscription**: A microservice should register or map its internal handlers strictly by `operationId`, not by raw HTTP paths, to decouple HTTP details from business logic.
