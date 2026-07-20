# Cinexa — Project Architecture Context

## What We Are Building
**Cinexa** is a high-concurrency cinema seat-booking platform engineered for mathematical correctness under extreme contention. It guarantees zero double-bookings when multiple users attempt to reserve the same seat simultaneously.

## Tech Stack
- **Backend**: Go + Gin framework
- **Frontend**: Vue 3 SPA (served via Nginx)
- **Database**: MongoDB 7
- **Cache/Lock**: Redis 7 (distributed locking + keyspace notifications)
- **Realtime**: WebSockets (real-time push of seat map status)
- **Message Queue**: Redis Streams (durable consumer groups + async audit logging)
- **Auth**: Google OAuth 2.0 / Dev Auth -> JWT minting with role claims (USER, ADMIN)
- **Deploy**: Docker + Docker Compose (`docker compose up --build`)

## Key Architecture Decisions
- **Distributed Lock**: `SET seat:lock:{showtimeId}:{seatId} {ownerToken} NX EX <ttl>`.
  `ownerToken` is a unique UUID generated per attempt. Lock release is performed via an atomic Lua script that compares `ownerToken` before deletion.
- **Double-Booking Safety Net**: Unique compound MongoDB index on `bookings { showtimeId: 1, seatId: 1 }`.
- **Seat State Computation**: `BOOKED` is stored durably in MongoDB; `LOCKED` is an ephemeral Redis key; `AVAILABLE` means neither. Seat maps merge MongoDB and Redis states at read time.
- **Lock TTL**: Fully configurable via `LOCK_TTL_SECONDS` env variable.
- **Role Control**: `USER` and `ADMIN`. `ADMIN` users are authorized via `ADMIN_EMAILS` env allowlist or Dev Login.

## Code Conventions
- Structure: `cmd/server/main.go` entrypoint; `internal/{auth,booking,seat,showtime,realtime,queue,lock}`; `config/` for typed env loading.
- Zero hardcoded secrets/config — all environment variables are managed via `.env` / `.env.example`.