# Inventory Management System

A full-stack Inventory & Order Management System built with FastAPI, React, PostgreSQL, Docker, and Docker Compose.

The application allows businesses to manage products, customers, orders, and inventory while enforcing real-world business rules such as stock validation, automatic inventory updates, and unique customer/product constraints.

---

## Live Demo

### Frontend

https://inventory-management-frontend-gamma-flax.vercel.app/

### Backend API

https://inventory-management-backend-v2er.onrender.com

### Swagger Documentation

https://inventory-management-backend-v2er.onrender.com/docs

---

## Features

### Product Management

* Create products
* Update products
* Delete products
* Auto-generated SKU codes
* Inventory tracking

### Customer Management

* Create customers
* View customers
* Delete customers
* Unique email validation

### Order Management

* Create orders with multiple products
* Automatic order total calculation
* Inventory validation before order creation
* Automatic stock reduction
* Order cancellation with inventory restoration

### Dashboard

* Total products
* Total customers
* Total orders
* Low stock products
* Total inventory value

---

## Business Rules

The application enforces the following rules:

* Product SKU must be unique
* Customer email must be unique
* Product quantity cannot be negative
* Orders cannot exceed available inventory
* Order totals are calculated by the backend
* Creating an order reduces inventory
* Cancelling an order restores inventory

---

## Architecture

```text
React (Vercel)
      |
      v
FastAPI (Render)
      |
      v
PostgreSQL
```

### Backend Architecture

```text
Routes
  |
  v
Services
  |
  v
SQLAlchemy Models
  |
  v
PostgreSQL
```

### Frontend Architecture

```text
Pages
  |
  v
Custom Hooks
  |
  v
Services
  |
  v
Axios
  |
  v
Backend API
```

---

## Tech Stack

| Layer            | Technology                    |
| ---------------- | ----------------------------- |
| Frontend         | React, Vite, Axios            |
| Backend          | FastAPI, SQLAlchemy, Pydantic |
| Database         | PostgreSQL                    |
| Containerization | Docker                        |
| Orchestration    | Docker Compose                |
| Deployment       | Render, Vercel                |

---

## Project Structure

```text
inventory-management-system/
│
├── inventory-management-backend/
│
├── inventory-management-frontend/
│
├── docker-compose.yml
│
├── .env
│
└── README.md
```

### Backend

```text
app/
├── api/
├── services/
├── models/
├── schemas/
├── database/
└── core/
```

### Frontend

```text
src/
├── pages/
├── components/
├── hooks/
├── services/
└── layouts/
```

---

## Running Locally

### Clone Repository

```bash
git clone <repository-url>
cd inventory-management-system
```

### Start Application

```bash
docker compose up --build
```

Application URLs:

| Service    | URL                        |
| ---------- | -------------------------- |
| Frontend   | http://localhost:3000      |
| Backend    | http://localhost:8000      |
| Swagger    | http://localhost:8000/docs |
| PostgreSQL | localhost:5433             |

### Stop Application

```bash
docker compose down
```

---

## Docker Services

The Docker Compose setup includes:

### Frontend

* React production build
* Served through nginx

### Backend

* FastAPI application
* Uvicorn server

### Database

* PostgreSQL 16
* Persistent Docker volume

---

## Environment Variables

### Backend

```env
DATABASE_URL=
CORS_ORIGINS=
```

### Frontend

```env
VITE_API_URL=
```

---

## API Endpoints

### Products

```http
GET    /products
POST   /products
GET    /products/{id}
PUT    /products/{id}
DELETE /products/{id}
```

### Customers

```http
GET    /customers
POST   /customers
GET    /customers/{id}
DELETE /customers/{id}
```

### Orders

```http
GET    /orders
POST   /orders
GET    /orders/{id}
DELETE /orders/{id}
```

### Dashboard

```http
GET /dashboard
```

---

## Screenshots

### Dashboard

Add screenshot here

### Products

Add screenshot here

### Customers

Add screenshot here

### Orders

Add screenshot here

---

## Key Design Decisions

### FastAPI

Chosen for:

* Automatic OpenAPI documentation
* Strong request validation
* High performance
* Developer productivity

### PostgreSQL

Chosen for:

* Transaction support
* Data consistency
* Relational integrity

### Service Layer Architecture

Business logic is separated from route handlers to improve:

* Maintainability
* Testability
* Scalability

### Docker Compose

Used to provide:

* Reproducible local environments
* Easy onboarding
* Consistent deployment workflow

---

## Future Enhancements

* JWT Authentication
* Role-Based Access Control
* Pagination and Filtering
* Automated Testing
* CI/CD Pipeline

---

## Author

Udbhav Kanth
