# 🎬 Cinexa — Concurrent Cinema Ticket Booking Platform

**Cinexa** is a high-concurrency seat reservation system engineered to guarantee zero double-bookings under heavy contention.

---

## ✨ Key Features

- 🛡️ **Zero Double-Bookings**: Guaranteed single-seat reservation using 3-layer protection:
  1. Redis atomic `SET NX EX` distributed lock.
  2. Lua script token validation on release.
  3. MongoDB compound unique index `{ showtimeId: 1, seatId: 1 }`.
- ⚡ **Real-Time Push**: WebSockets push instant seat map updates (`LOCKED`, `BOOKED`, `RELEASED`) to connected clients.
- 📬 **Async Event Queue**: Redis Streams (`XADD` / `XREADGROUP` / `XAUTOCLAIM`) for durable audit logging and async worker execution.
- 🔑 **Flexible Auth**: Supports Google OAuth 2.0 and instant **Dev Auth** (`DEV_AUTH=true`) for fast testing.

---

## 🛠️ Tech Stack

- ⚙️ **Backend**: Go 1.26 + Gin Framework
- 🎨 **Frontend**: Vue 3 + Vite + Pinia (Served via Nginx)
- 🍃 **Database**: MongoDB 7
- ⚡ **Cache & Locks**: Redis 7
- 🐳 **Containers**: Docker & Docker Compose

---

## 📁 Project Structure

```text
cinexa/
├── backend/                # Go Gin REST API & WebSocket server
│   ├── cmd/                # Entry point for backend server & workers
│   ├── config/             # Configuration & environment loader
│   ├── internal/           # Handlers, services, DB models, & Redis locks
│   └── test/               # Concurrency & integration tests
├── frontend/               # Vue 3 SPA with Vite & Pinia
│   ├── src/                # Components, views, & store
│   ├── nginx.conf          # Nginx configuration for production container
│   └── Dockerfile          # Multi-stage frontend container build
├── docker-compose.yml      # Orchestrates Go, Vue, Mongo, & Redis services
└── README.md               # Documentation
```

---

## 🚀 Quick Start

### 1. ⚙️ Configure Environment
```bash
cp .env.example .env
```
*(By default, `DEV_AUTH=true` and `SEED_ON_START=true` are enabled for immediate evaluation).*

### 2. 🐳 Run with Docker Compose
```bash
docker compose up --build -d
```

### 3. 🌐 Access Services
- 🖥️ **Frontend App**: [http://localhost](http://localhost)
- ⚙️ **Backend API**: [http://localhost:8080](http://localhost:8080)
- 💓 **Health Check**: [http://localhost:8080/healthz](http://localhost:8080/healthz)

---

## 🔌 API & Testing

### 🧪 Concurrency Test Suite
Run 50 concurrent goroutines racing for the exact same seat:
```bash
cd backend
LOCK_TTL_SECONDS=15 go test ./test/ -v -count=1
```

### 📌 Endpoints Overview

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/healthz` | System health check (Mongo & Redis) |
| `POST` | `/dev/token` | Mint instant JWT token (Dev Auth mode) |
| `GET` | `/api/showtimes` | List available movie showtimes |
| `GET` | `/api/showtimes/:id/seats` | Fetch live seat availability grid |
| `POST` | `/api/showtimes/:id/seats/:seatId/select` | Acquire ephemeral 15s/300s seat hold |
| `POST` | `/api/showtimes/:id/seats/:seatId/pay` | Finalize seat booking |
| `DELETE` | `/api/showtimes/:id/seats/:seatId/select` | Release seat hold explicitly |
| `WS` | `/api/ws?showtimeId=:id` | Real-time WebSocket seat updates |

---

## 📄 License

MIT License © 2026 Krishna Kumar
