# Inventra — Event-Driven Inventory Management System

Inventra is a multi-tenant SaaS platform designed to streamline inventory management across multiple businesses. It enables organizations to manage products, monitor stock levels in real time, and process simultaneous purchase requests while maintaining data consistency.

The system combines atomic database operations, asynchronous event processing, and real-time communication to provide a responsive inventory management experience.

---

## Architecture & Core Engineering Concepts

### 1. Multi-Tenant Architecture

Inventra allows multiple businesses to operate independently within a shared application infrastructure.

Each registered business is assigned a dedicated workspace identified by a unique `brandId`. Database queries, REST API operations, webhook integrations, and socket connections are scoped to their respective tenants, ensuring logical separation of business data.

### 2. Concurrency-Safe Inventory Management

When multiple customers attempt to purchase a limited-stock product simultaneously, traditional read-and-update operations can introduce race conditions and inventory inconsistencies.

Inventra addresses this challenge through:

- Atomic database updates using MongoDB's `findOneAndUpdate()`.
- Conditional stock validation through MongoDB's `$expr` operator.
- Prevention of overselling and negative inventory quantities.
- Consistent inventory updates during concurrent purchase requests.

### 3. Event-Driven Background Processing

Inventra utilizes Redis and BullMQ to decouple secondary operations from the primary API request lifecycle.

Inventory events are dispatched to the `inventory-events` queue, where background workers independently handle:

- Real-time stock synchronization.
- Automated low-stock email notifications.
- Third-party webhook delivery.
- Product availability updates.

This architecture reduces synchronous processing overhead and improves API responsiveness.

---

## Technology Stack

### Frontend

| Technology | Purpose |
|---|---|
| React 18 | Component-based user interface |
| Vite | Development server and build tooling |
| Axios | HTTP requests and interceptors |
| Socket.io Client | Real-time inventory synchronization |
| CSS3 | Custom responsive dark-themed interface |

### Backend

| Technology | Purpose |
|---|---|
| Node.js | Server-side JavaScript runtime |
| Express.js | REST API architecture |
| Express Validator | Request validation |
| Socket.io | Tenant-scoped real-time communication |

### Database & Event Infrastructure

| Technology | Purpose |
|---|---|
| MongoDB | Persistent inventory and business data storage |
| Mongoose | Database modeling and document operations |
| Redis | Caching and queue infrastructure |
| BullMQ | Asynchronous background job processing |

### Notifications & Security

| Technology | Purpose |
|---|---|
| Nodemailer | Automated email notifications |
| Node.js Crypto | Cryptographic signature generation |
| HMAC-SHA256 | Webhook payload authentication |

---

## Setup & Installation

### Prerequisites

- Node.js and npm
- MongoDB
- Redis
- Git

Ensure MongoDB and Redis are running locally before launching the application.

### 1. Install Backend Dependencies

```bash
cd server
npm install
```

### 2. Install Frontend Dependencies

```bash
cd ../client
npm install
```

### 3. Environment Configuration

Configure the required environment variables inside `server/.env`.

The default local development configuration uses the following ports:

| Service | Port |
|---|---|
| MongoDB | 27017 |
| Redis | 6379 |
| Vite | 5173 |

Update database connections, Redis settings, and email credentials according to your environment.

### 4. Start the Backend

```bash
cd server
npm run dev
```

### 5. Start the Frontend

Open a separate terminal from the project root:

```bash
cd client
npm run dev
```

Access the application at:

```
http://localhost:5173
```

---

## Webhook Integration

Inventra supports external application integrations through configurable webhook endpoints.

When an inventory-related event occurs, the system dispatches a signed payload to the registered endpoint. Webhook signatures use HMAC-SHA256 through the `X-InventoryOS-Signature` header to enable payload authentication and integrity verification.

### Supported Events

| Event | Description |
|---|---|
| `stock.updated` | Product inventory has been modified |
| `stock.low` | Inventory has reached a low-stock condition |
| `stock.out` | Product inventory has been exhausted |
| `purchase.completed` | A purchase has been successfully processed |

---

## Key Engineering Highlights

- Multi-tenant SaaS architecture
- Atomic database operations
- Concurrent transaction handling
- Race condition prevention
- Event-driven system architecture
- Asynchronous job queues
- Producer-consumer design pattern
- Real-time WebSocket communication
- Tenant-level data isolation
- Cryptographically signed webhooks
- Inventory consistency management

---

## Project Overview

Inventra demonstrates practical backend engineering and system design principles through a multi-tenant inventory management platform. Its architecture combines concurrency-safe database operations, asynchronous event processing, and real-time communication to address common challenges in modern inventory management systems.
