# Movie Ticket Booking Platform

Full-stack movie browsing, seat booking, and cinema administration demo built with React, Express, Node.js, and MongoDB.

![Docker](https://img.shields.io/badge/docker-ready-blue?style=flat-square)
![Node.js](https://img.shields.io/badge/node-18+-green?style=flat-square)
![MongoDB](https://img.shields.io/badge/database-mongodb-brightgreen?style=flat-square)
![React](https://img.shields.io/badge/react-16.11+-61DAFB?style=flat-square)
![Express](https://img.shields.io/badge/express-4.16+-FF6347?style=flat-square)

---

## Application preview

![Historical movie booking homepage](Assets/2024-08-17-23-10-25.png)

The screenshot shows the original movie browsing interface. This verification pass syntax-checked 20 tracked backend JavaScript files and parsed the package manifests and Compose configuration. It did not run the browser, database, or email flows.

## Overview

A full-stack movie ticketing platform supporting user authentication, movie browsing, seat selection, and reservation management. Designed for production deployment with Docker Compose orchestration, comprehensive API documentation via Swagger/OpenAPI 3.0, and database seeding for immediate demo usage. Portfolio-grade architecture demonstrating full DevOps capabilities.

---

## Architecture

```
┌─────────────────────────────┐
│   React SPA (Port 3000)     │
│   Nginx Reverse Proxy       │
└────────────┬────────────────┘
             │ HTTPS/REST API
             ▼
┌─────────────────────────────┐
│  Node.js + Express API      │
│  (Port 8080)                │
│  - JWT Authentication       │
│  - Business Logic           │
│  - Swagger/OpenAPI Docs     │
└────────────┬────────────────┘
             │ Mongoose ODM
             ▼
┌─────────────────────────────┐
│   MongoDB Database          │
│   (Port 27017)              │
│   - Seeded Demo Data        │
│   - Live Bookings           │
└─────────────────────────────┘
```

---

## Features

### User

- Register & Login with JWT authentication
- Browse movies filtered by genre, language, release date
- Select showtimes and cinema locations
- Visual seat booking interface
- Real-time seat availability status
- View booking history
- Instant confirmation with QR-encoded ticket

### Admin

- Create and manage movies with metadata
- Configure cinema locations and seating arrangements
- Schedule showtimes with availability control
- View all reservations and manage cancellations
- Analytics dashboard with revenue/occupancy metrics
- Approval workflow for admin access

---

## Environment Variables

### Backend (server/.env)

```env
# Database
MONGODB_URI=mongodb://mongo:27017/movieticketdb
SEED_ON_START=true

# JWT
JWT_SECRET=your_secure_secret_key
JWT_EXPIRY=7d

# Server
PORT=8080
NODE_ENV=development
CLIENT_URL=http://localhost:3000

# Email (Nodemailer)
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_USER=your_email@gmail.com
EMAIL_PASSWORD=your_app_password
```

### Frontend (client/.env)

```env
REACT_APP_API_BASE_URL=http://localhost:8080
```

---

## Quick Start

### With Docker Compose (Recommended)

```bash
# Clone repository
git clone https://github.com/Mithileshan/movie-ticket-booking-platform.git
cd movie-ticket-booking-platform

# Start all services
docker compose up -d --build

# Access application
# Frontend:  http://localhost:3000
# Backend:   http://localhost:8080
# API Docs:  http://localhost:8080/api/docs
```

### Local Development

```bash
# Backend
cd server
npm install --legacy-peer-deps
npm run dev

# Frontend (in another terminal)
cd client
npm install --legacy-peer-deps
npm start
```

---

### Idempotent Seeding

Seed script checks if data exists before insertion — safe to restart containers without duplicate data.

### Manual reset for disposable local data

```bash
# Delete database and reseed
docker compose down -v
docker compose up -d

# Or manually seed
npm run seed
```

### Disable Auto-Seed (Production)

```env
SEED_ON_START=false
```

---

## API Documentation

### Interactive Swagger UI

```
GET http://localhost:8080/api/docs
```

Complete OpenAPI 3.0 specification with:
- 50+ documented endpoints
- Request/response examples
- JWT authorization token support
- Direct endpoint testing

### Health Check

```bash
curl http://localhost:8080/health
# { "status": "healthy", "timestamp": "..." }

curl http://localhost:8080/version
# { "version": "1.0.0", "name": "Movie Ticket Booking Platform", "environment": "production" }
```

### Core Endpoints

```
POST   /api/auth/register
POST   /api/auth/login
GET    /api/movies
GET    /api/cinemas
POST   /api/showtimes
POST   /api/reservations
```

Full API reference: See `/api/docs` after running application.

---

## Docker & Deployment

### Build & Run

```bash
# Development (backend + MongoDB)
docker compose -f docker-compose.dev.yml up -d

# Production (frontend + backend + MongoDB)
docker compose up -d --build

# View logs
docker compose logs -f backend
docker compose logs -f frontend
docker compose logs -f mongo
```

### Containerization Details

- **Backend**: node:16-alpine (150MB)
- **Frontend**: Multi-stage build using nginx:alpine (40MB)
- **Health checks**: Built-in for auto-recovery
- `.dockerignore`: Optimized build context

---

## Testing

### Using Swagger UI

1. Start: `docker compose up -d`
2. Open: http://localhost:8080/api/docs
3. Authorize with JWT token
4. Test any endpoint

### Using cURL

```bash
# Get all movies
curl http://localhost:8080/api/movies

# Health status
curl http://localhost:8080/health

# Make a reservation (requires token)
curl -X POST http://localhost:8080/api/reservations \
  -H "Authorization: Bearer YOUR_JWT_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"showtimeId":"...", "seats":["A1","A2"], "totalPrice":500}'
```

---
## Author

**Mithileshan**  
GitHub: [Mithileshan](https://github.com/Mithileshan)
