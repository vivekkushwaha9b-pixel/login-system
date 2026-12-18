# Login System Backend

Secure user registration, login, and role-based access control using Express, MongoDB (Mongoose), bcryptjs, and JWT.

## Setup
1. `npm install`
2. Copy `.env.example` to `.env` and set `MONGO_URI` and a strong `JWT_SECRET`.
3. Run `npm run dev` (or `npm start`).

## Endpoints
- `POST /api/auth/register` — Register a new user (`name`, `email`, `password`)
- `POST /api/auth/login` — Authenticate and receive a JWT token (`email`, `password`)
- `GET /api/auth/profile` — Protected route (send `Authorization: Bearer <token>`)
- `GET /api/auth/admin` — Role-protected admin route (`Authorization: Bearer <admin-token>`)
