# Project-Camp-Backend

A REST API backend for collaborative project management, built with **Node.js**, **Express**, and **MongoDB**. The implemented core is a complete user authentication system with role-based access control; the project, task, subtask, and notes APIs are specified in `PRD.md` and are the next build-out on top of this foundation.

## What is implemented

### Authentication & Authorization
- **Registration & login** — validated input (express-validator), bcrypt password hashing
- **Email verification** — verification link sent on registration, with a resend endpoint
- **Access + refresh tokens** — JWTs delivered as secure HTTP-only cookies, with a refresh endpoint
- **Password management** — change password while logged in, forgot/reset password flow
- **Role-based access control** — three roles: `admin`, `project_admin`, `member`, enforced by authorization middleware
- **Templated emails** — verification and password-reset emails built with Mailgen and sent via Nodemailer (Mailtrap SMTP)

### System
- **Health check** — `GET /api/v1/healthcheck` for system status monitoring

## Tech Stack

- **Runtime & framework:** Node.js, Express 5
- **Database:** MongoDB, Mongoose
- **Auth:** JSON Web Tokens (jsonwebtoken), bcrypt
- **Validation:** express-validator
- **Email:** Nodemailer, Mailgen
- **Other:** cookie-parser, CORS, dotenv

## API Endpoints (implemented)

Base paths: `/api/v1/auth`, `/api/v1/healthcheck`

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| POST | `/api/v1/auth/register` | — | Register a new user, sends verification email |
| POST | `/api/v1/auth/login` | — | Log in, sets access + refresh token cookies |
| GET | `/api/v1/auth/verify-email/:verificationToken` | — | Verify a user's email address |
| POST | `/api/v1/auth/resend-email-verification` | Yes | Resend the verification email |
| POST | `/api/v1/auth/refresh-token` | — | Issue a new access token from the refresh token |
| POST | `/api/v1/auth/logout` | Yes | Log out, clears token cookies |
| POST | `/api/v1/auth/current-user` | Yes | Get the logged-in user's profile |
| POST | `/api/v1/auth/change-password` | Yes | Change the current password |
| POST | `/api/v1/auth/forgot-password` | — | Request a password-reset email |
| POST | `/api/v1/auth/reset-password/:resetToken` | — | Reset the password with a valid token |
| GET | `/api/v1/healthcheck` | — | System health status |

## Roadmap (specified in PRD.md)

The product requirements document (`PRD.md`) specifies the project-management API to be built on this auth foundation:

- **Projects** — create, list, view, update, and delete projects, with member management and role assignment
- **Tasks** — tasks with assignees and three-state status (`todo`, `in_progress`, `done`), plus file attachments
- **Subtasks** — subtasks with completion tracking that members can mark complete
- **Notes** — project notes, managed by admins
- **Permission model** — Admins manage projects and members; Project Admins manage tasks; Members view and update their own work

## Project Structure

```
Project-Camp-Backend/
├── PRD.md              # Product requirements: full API spec and permission matrix
├── package.json
└── src/
    ├── app.js          # Express app, CORS, cookie parsing, route mounting
    ├── index.js        # Entry point
    ├── routes/
    │   ├── auth.routes.js
    │   └── healthcheck.routes.js
    ├── controllers/
    │   ├── auth.controllers.js
    │   └── healthcheck.controllers.js
    ├── models/
    │   └── user.models.js
    ├── middlewares/    # JWT verification, role-based authorization
    ├── validators/     # Request validation rules
    └── utils/          # Email sending (Nodemailer + Mailgen)
```

## Getting Started

### Prerequisites

- Node.js 18+
- A MongoDB database (local or Atlas)
- A Mailtrap SMTP account (for verification and reset emails)

### Installation & Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/kailash1354/Project-Camp-Backend.git
   cd Project-Camp-Backend
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Configure environment variables:
   Copy `.env.example` to `.env` and fill in your own values (variable **names** only are listed here):
   ```env
   PORT=8000
   MONGODB_URI="your_mongodb_connection_string"
   CORS_ORIGIN="http://localhost:5173"
   ACCESS_TOKEN_SECRET="your_access_token_secret"
   ACCESS_TOKEN_EXPIRY="1d"
   REFRESH_TOKEN_SECRET="your_refresh_token_secret"
   REFRESH_TOKEN_EXPIRY="10d"
   MAILTRAP_SMTP_HOST="your_mailtrap_smtp_host"
   MAILTRAP_SMTP_PORT="your_mailtrap_smtp_port"
   MAILTRAP_SMTP_USER="your_mailtrap_smtp_user"
   MAILTRAP_SMTP_PASS="your_mailtrap_smtp_password"
   FORGOT_PASSWORD_REDIRECT_URL="your_frontend_reset_password_url"
   ```

4. Start the server:
   ```bash
   npm run dev
   ```

   The API runs at `http://localhost:8000` (or your configured `PORT`).

> Never commit `.env` files. They are git-ignored; no secrets are stored in this repository.

## License

ISC
