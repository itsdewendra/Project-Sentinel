# Project Sentinel

> [!IMPORTANT]
> **Project Status — Discontinued / No Longer Hosted:**
> Project Sentinel's hosted web application and backend services have been permanently shut down (`project-sentinel` on Vercel is offline). This repository is maintained with updated dependencies and Node.js engine alignment for local reference only.

Identity threat detection and stateful session management system built with TypeScript, Express 5, React 19, MongoDB, Redis, and BullMQ. Project Sentinel evaluates anomalous logins using device fingerprinting, impossible-travel velocity scoring, adaptive MFA challenges, and per-user session concurrency limits.

---

## Table of Contents

- [Architecture](#architecture)
- [Core Security Capabilities](#core-security-capabilities)
- [Technology Stack](#technology-stack)
- [Prerequisites](#prerequisites)
- [Configuration and Environment Variables](#configuration-and-environment-variables)
- [Build and Run Locally](#build-and-run-locally)
- [API Reference](#api-reference)
- [Screenshots](#screenshots)
- [License](#license)

---

## Architecture

Project Sentinel combines a persistent MongoDB audit store with a low-latency Redis speed layer for session validation, IP/device velocity tracking, and OTP challenge storage, while offloading security notification emails to a BullMQ background worker.

```mermaid
flowchart LR
    Browser["React 19 SPA (client/)"] -->|"/api/* (Credentials / Cookies)"| Express["Express 5 API (server/)"]
    Express -->|"Rate Limit + Fingerprint + JWT"| Auth["Auth & Risk Pipeline"]
    Auth -->|"Fast Session Cache & OTPs"| Redis[("Redis")]
    Auth -->|"Users & Session Audit Trail"| Mongo[("MongoDB")]
    Auth -->|"Security Alerts & OTPs"| BullMQ["BullMQ EmailQueue + Worker"]
    BullMQ -->|"Nodemailer SMTP"| SMTP["Email Provider"]
```

---

## Core Security Capabilities

- **Device Fingerprinting and Hijack Prevention**: Combines an HTTP-only `clientFingerprint` cookie with normalized request attributes (`User-Agent`, browser/OS parser output, `Accept-Language`, `Accept-Encoding`, viewport/timezone headers, and request IP) into a SHA-256 fingerprint. Mid-session fingerprint mismatches revoke the session, flag `isSuspicious: true`, and dispatch an alert email.
- **Impossible Travel Detection**: Resolves IP geolocation (`geo.utils.ts`) and computes Haversine travel speed across consecutive requests. Movement exceeding `800 km/h` triggers a critical security alert and elevates the user's risk score.
- **Session Concurrency Cap (Max 3 Active Sessions)**: Blocks a 4th concurrent login (`HTTP 403`) and emails single-use, 2-minute scoped JWT revocation links (`/api/user/auth/revoke-via-email?token=...`) so older sessions can be terminated.
- **Adaptive Risk-Based MFA**: Scores logins across IP velocity (`+80`), fingerprint velocity (`+80`), unseen device (`+30`), country geo-jump (`+50`), impossible travel (`+100`), and elevated stored user risk (`+60`). Scores exceeding `40` (or unverified accounts) require a 6-digit Redis-backed OTP challenge bound to IP and fingerprint.
- **Just-in-Time Legacy Token Migration**: Legacy JWTs lacking `sessionId` are migrated transparently to tracked session documents during authentication without forcing user logouts.
- **Redis-First Activity Caching**: Validates active sessions against Redis (`refresh:<hash>`, 15-minute sliding TTL capped by refresh expiry) and throttles MongoDB `lastActiveAt` write-backs to 5-minute intervals or IP changes.

---

## Technology Stack

| Layer | Technologies |
| :--- | :--- |
| Frontend (`client/`) | React 19, TypeScript 5.9, Vite 7, Tailwind CSS 4, Zustand 5, React Router 7, Axios, Lucide React, Sonner |
| Backend (`server/`) | Node.js, Express 5, TypeScript 5.9, `bcryptjs`, `jsonwebtoken`, `express-rate-limit`, `ua-parser-js`, Pino |
| Data and Queues | MongoDB (Mongoose 9), Redis (`ioredis` 5), BullMQ 5, Nodemailer 10 |

---

## Prerequisites

- **Node.js**: Version `20.0.0` or higher (`engines.node >= 20.0.0`).
- **npm**: Version `10+`.
- **MongoDB**: Local MongoDB server or MongoDB Atlas cluster.
- **Redis**: Local Redis server or Upstash Redis instance.
- **SMTP Credentials**: Gmail App Password or SMTP credentials for delivering OTP and security alert emails.

---

## Configuration and Environment Variables

Copy the environment templates before running locally:

```bash
cp server/.env.example server/.env
cp client/.env.example client/.env
```

### Server Environment (`server/.env`)

| Variable | Required | Default | Description |
| :--- | :---: | :--- | :--- |
| `PORT` | Optional | `5000` | Express server listening port. |
| `NODE_ENV` | Optional | `development` | Runtime environment (`development` or `production`). |
| `MONGO_URI` | Yes | - | MongoDB connection URI. |
| `REDIS_URL` | Yes | - | Redis / Upstash connection URI (`rediss://...` or `redis://...`). |
| `JWT_SECRET` | Yes | - | Secret for signing access tokens and email revocation tokens. |
| `JWT_REFRESH_SECRET` | Yes | - | Secret reserved for refresh token configuration. |
| `SALT` | Yes | - | Bcrypt salt rounds or pre-generated bcrypt salt string. |
| `EMAIL_USER` | Yes | - | SMTP sender email address for OTP and security alert emails. |
| `EMAIL_PASS` | Yes | - | SMTP password or Gmail App Password. |
| `CLIENT_URL` | Optional | `http://localhost:5173` | Allowed frontend origin for CORS (`credentials: true`). |
| `API_URL` | Optional | `http://localhost:5000/api` | Public API base URL used in email revocation links. |
| `SUPER_ADMIN_EMAIL` | Optional | - | Designated email permitted to promote or demote admin roles via `/api/admin/users/:userId/role`. |

### Client Environment (`client/.env`)

| Variable | Required | Default | Description |
| :--- | :---: | :--- | :--- |
| `VITE_API_BASE_URL` | Optional | `http://localhost:5000/api` | Backend API base URL consumed by the Axios client. |

---

## Build and Run Locally

Install dependencies and build both workspaces:

```bash
# Backend
cd server
npm install
npm run build

# Frontend
cd ../client
npm install
npm run build
```

Run locally in development mode:

```bash
# Terminal 1 (Server on http://localhost:5000)
cd server
npm run dev

# Terminal 2 (Client on http://localhost:5173)
cd client
npm run dev
```

---

## API Reference

### Authentication (`/api/user/auth`)

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `POST` | `/api/user/auth/register` | Creates user account, hashes password, and sends email verification OTP. |
| `POST` | `/api/user/auth/login` | Evaluates login risk, challenges via OTP if required, or issues session cookies. |
| `POST` | `/api/user/auth/logout` | Deactivates current session in MongoDB/Redis and clears auth cookies. |
| `GET` | `/api/user/auth/revoke-via-email` | Revokes an active session using a 2-minute scoped email token. |

### User Profile (`/api/user`)

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/user/me` | Returns authenticated user identity (`email`, `role`). |
| `GET` | `/api/user/profile` | Returns user risk summary, current session, and other active sessions. |
| `GET` | `/api/user/sessions/history` | Returns up to 100 inactive and revoked sessions. |
| `DELETE` | `/api/user/sessions` | Revokes a specified session owned by the authenticated user. |
| `DELETE` | `/api/user/sessions/others` | Signs out all active sessions except the current session. |

### Admin (`/api/admin`, Requires `admin` Role)

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/admin/users` | Lists paginated users sorted by risk score and creation time with active session counts. |
| `GET` | `/api/admin/users/:userId/sessions` | Inspects active or historical sessions for a target user. |
| `PATCH` | `/api/admin/users/:userId/role` | Promotes or demotes a user (`SUPER_ADMIN_EMAIL` only). |
| `DELETE` | `/api/admin/users/:userId/sessions` | Force-revokes all active sessions for a non-admin user. |
| `DELETE` | `/api/admin/sessions/:sessionId` | Revokes a single non-admin session. |

---

## Screenshots

<table>
  <tr>
    <td align="center">
      <a href="docs/images/home.png"><img src="docs/images/home.png" width="420" alt="Landing Page" /></a><br />
      <strong>Landing Page</strong>
    </td>
    <td align="center">
      <a href="docs/images/login.png"><img src="docs/images/login.png" width="420" alt="Sentinel Access Login" /></a><br />
      <strong>Login Portal</strong>
    </td>
  </tr>
  <tr>
    <td align="center">
      <a href="docs/images/register.png"><img src="docs/images/register.png" width="420" alt="Account Registration" /></a><br />
      <strong>Registration</strong>
    </td>
    <td align="center">
      <a href="docs/images/profile.png"><img src="docs/images/profile.png" width="420" alt="Security Profile and Sessions" /></a><br />
      <strong>Security Profile &amp; Active Sessions</strong>
    </td>
  </tr>
  <tr>
    <td align="center" colspan="2">
      <a href="docs/images/admin.png"><img src="docs/images/admin.png" width="640" alt="Admin Console Risk & Session Monitoring" /></a><br />
      <strong>Admin Console (Risk Scoring &amp; Session Inspection)</strong>
    </td>
  </tr>
</table>

| Screen | Asset Path | Description |
| :--- | :--- | :--- |
| Landing Page | [docs/images/home.png](docs/images/home.png) | Dark-mode hero landing view with entry CTAs |
| Login Portal | [docs/images/login.png](docs/images/login.png) | Credential authentication entry supporting adaptive OTP challenge |
| Registration | [docs/images/register.png](docs/images/register.png) | New account sign-up preceding email OTP verification |
| Security Profile | [docs/images/profile.png](docs/images/profile.png) | User risk score badge, current/other active sessions, and inactive/revoked history |
| Admin Console | [docs/images/admin.png](docs/images/admin.png) | User risk monitoring table with expanded per-user active &amp; suspicious sessions |

---

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details. Maintained by [Devendra Suryavanshi](https://github.com/itsdewendra).
