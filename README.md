# Task Manager API

Production-ready secure Task Management System built with Node.js, Express, MongoDB, and Redis.

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Runtime | Node.js (ES Modules) |
| Framework | Express.js |
| Database | MongoDB + Mongoose |
| Cache / Blacklist | Redis (ioredis) |
| Auth | JWT (Access + Refresh) |
| Password hashing | bcryptjs |
| Email | Nodemailer |
| Validation | express-validator |
| Logging | Winston + Morgan |

---

## Quick Start

```bash
# 1. Install dependencies
npm install

# 2. Copy env template
cp .env.example .env
# → Fill in your MONGO_URI, Redis details, SMTP credentials, JWT secrets

# 3. Run in development
npm run dev

# 4. Run in production
NODE_ENV=production npm start
```

---

## Folder Structure

```
src/
├── config/
│   ├── database.js        # MongoDB connection with retry logic
│   └── redis.js           # Redis client + helper wrappers
├── controllers/
│   ├── auth.controller.js # Thin HTTP layer for auth
│   └── task.controller.js # Thin HTTP layer for tasks
├── middleware/
│   ├── auth.middleware.js      # protect + restrictTo
│   ├── error.middleware.js     # Global error handler
│   ├── rateLimiter.middleware.js
│   └── validate.middleware.js  # express-validator chains
├── models/
│   ├── user.model.js      # User schema + indexes + instance methods
│   └── task.model.js      # Task schema + compound indexes
├── routes/
│   ├── auth.routes.js
│   └── task.routes.js
├── services/
│   ├── auth.service.js    # All auth business logic
│   ├── task.service.js    # All task business logic + caching
│   └── email.service.js   # Nodemailer wrapper
├── utils/
│   ├── appError.js        # AppError class + catchAsync + sendSuccess
│   ├── jwt.js             # Sign / verify / TTL helpers
│   ├── logger.js          # Winston logger
│   └── otp.js             # OTP generation + hashing
├── app.js                 # Express app (middleware + routes)
└── server.js              # Entry point + graceful shutdown
```

---

## API Reference

### Auth

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| POST | `/api/v1/auth/register` | — | Register new user |
| POST | `/api/v1/auth/send-otp` | — | Resend OTP |
| POST | `/api/v1/auth/verify-otp` | — | Verify email with OTP |
| POST | `/api/v1/auth/login` | — | Login → access + refresh tokens |
| POST | `/api/v1/auth/refresh` | — | Rotate tokens |
| POST | `/api/v1/auth/logout` | Bearer | Revoke tokens |
| GET  | `/api/v1/auth/me` | Bearer | Get current user |

### Tasks

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | `/api/v1/tasks` | Bearer | List tasks (paginated + filtered) |
| POST | `/api/v1/tasks` | Bearer | Create task |
| GET | `/api/v1/tasks/:id` | Bearer | Get single task |
| PATCH | `/api/v1/tasks/:id` | Bearer | Update task |
| DELETE | `/api/v1/tasks/:id` | Bearer | Delete task |
| GET | `/api/v1/tasks/admin/all` | Bearer + Admin | All tasks |

### Query Parameters (GET /tasks)

```
?page=1&limit=10&status=todo&priority=high&sortBy=createdAt&order=desc
```

---

## Example Requests

### Register
```json
POST /api/v1/auth/register
{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "Secret123"
}
```

### Login
```json
POST /api/v1/auth/login
{
  "email": "john@example.com",
  "password": "Secret123"
}
// Response includes accessToken; refreshToken set as httpOnly cookie
```

### Create Task
```json
POST /api/v1/tasks
Authorization: Bearer <accessToken>
{
  "title": "Build the API",
  "description": "Complete the task management backend",
  "priority": "high",
  "status": "in_progress",
  "dueDate": "2025-12-31"
}
```

---

## Security Design

- **Access tokens** expire in 15 minutes — short-lived, low blast radius
- **Refresh tokens** stored as httpOnly cookies — immune to XSS
- **Token blacklist** in Redis — enables true logout before expiry
- **Token rotation** — new refresh JTI on every refresh; old one blacklisted
- **OTP hashed** before storage — DB leak doesn't expose codes
- **Passwords** hashed with bcrypt (12 rounds)
- **Rate limiting** — 10 auth attempts / 3 OTP requests per window
- **Helmet** — sets 14 security-related HTTP headers
- **Ownership checks** — users can only access their own tasks
- **Payload size limit** — 10kb max to prevent DoS
