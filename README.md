# Smart Campus Operations Hub — Group 58

[![CI](https://github.com/AK-29-Shay/it3030-paf-2026-smart-campus-group58/actions/workflows/validate-postman-artifacts.yml/badge.svg)](https://github.com/AK-29-Shay/it3030-paf-2026-smart-campus-group58/actions/workflows/validate-postman-artifacts.yml)
[![Java](https://img.shields.io/badge/Java-17-ED8B00?logo=openjdk&logoColor=white)](https://adoptium.net/)
[![Spring Boot](https://img.shields.io/badge/Spring_Boot-4.0.5-6DB33F?logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot)
[![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)](https://react.dev/)
[![MongoDB](https://img.shields.io/badge/MongoDB-Atlas-47A248?logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![Vite](https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=white)](https://vite.dev/)

A full-stack **Spring Boot 4 + React (Vite) + MongoDB** platform for university operations: facility and equipment cataloging, conflict-safe booking with QR check-in, incident ticketing with image attachments and technician workflows, JWT/OAuth2 authentication, role-based access control, and in-app notifications.

## Architecture

```mermaid
flowchart LR
    U[Student / Admin / Technician] --> FE[React 19 + Vite SPA]
    FE -->|Axios + JWT Bearer| BE[Spring Boot 4 REST API]
    BE --> SEC[Spring Security + OAuth2 + JWT]
    BE --> DB[(MongoDB / Atlas)]
    BE --> NOTIF[In-App Notification Service]
```

## Key Features

- **Facilities & Assets Catalogue:** Resource CRUD, active/out-of-service status, capacity, location, and availability windows.
- **Conflict-Safe Booking & QR Check-In:** `PENDING → APPROVED/REJECTED → CANCELLED/CHECKED_IN` workflow with overlap prevention and QR verification.
- **Incident Ticketing:** Ticket creation, image attachments, technician assignment history, status updates, and threaded comments.
- **Authentication & RBAC:** Google OAuth2 client login + local JWT login across `USER`, `ADMIN`, and `TECHNICIAN` roles.
- **Notifications:** Real-time in-app alerts for booking decisions, ticket updates, assignments, comments, and role changes.
- **API Verification:** 5 Postman collections + environment files validated automatically in GitHub Actions.

## My Module & Team Contributions

| Module | Member |
| --- | --- |
| **Authentication, User Management, Google OAuth2 & Notifications** | **Akshayan Ilankovan (`AK-29-Shay` / IT23587106)** |
| Facilities catalogue and resource management | IN Chinthana - IT23699526 |
| Booking workflow and QR check-in | Abinayan K - IT23764552 |
| Incident ticketing and attachments | Dhayabari B - IT23741478 |

## Technology Stack

- **Backend:** Java 17, Spring Boot 4.0.5, Spring Web, Spring Security, OAuth2 Client, JWT, Spring Data MongoDB, Maven Wrapper (`mvnw`)
- **Frontend:** React 19, Vite 8, Axios, Bootstrap 5, Tailwind CSS v4, HTML5 QR Scanner (`html5-qrcode`), Day.js
- **Database & Testing:** MongoDB Atlas / local MongoDB 7, JUnit/Spring Boot Test, ESLint, Postman collections, GitHub Actions CI

## Local Setup

### Backend

1. Ensure Java 17 is installed (Maven Wrapper is included).
2. Create `backend/smartcampus/.env` (never commit real secrets):

```env
SERVER_PORT=8080
SPRING_DATA_MONGODB_URI=mongodb+srv://<username>:<password>@<cluster>/<database>?retryWrites=true&w=majority
AUTH_JWT_SECRET=<strong-random-local-secret>
AUTH_JWT_EXPIRATION_SECONDS=86400
SPRING_SECURITY_OAUTH2_CLIENT_REGISTRATION_GOOGLE_CLIENT_ID=<google-client-id>
SPRING_SECURITY_OAUTH2_CLIENT_REGISTRATION_GOOGLE_CLIENT_SECRET=<google-client-secret>
APP_FRONTEND_URL=http://localhost:5173
APP_CORS_ALLOWED_ORIGINS=http://localhost:5173,http://localhost:3000
APP_SEED_ENABLED=true
```

3. Run:

```powershell
cd backend/smartcampus
.\mvnw.cmd spring-boot:run
```

### Frontend

```powershell
cd frontend/smartcampus
npm ci
npm run dev
```

Open `http://localhost:5173`.

## Demo Accounts (Seeded Locally)

| Role | Email | Password |
| --- | --- | --- |
| USER | `student@example.com` | `ChangeMe123!` |
| ADMIN | `admin@example.com` | `ChangeMe123!` |
| TECHNICIAN | `technician@example.com` | `ChangeMe123!` |

## Testing & CI

```powershell
# Backend tests (requires MongoDB on TEST_MONGODB_URI)
cd backend/smartcampus
.\mvnw.cmd test

# Frontend lint & production build
cd frontend/smartcampus
npm run lint
npm run build
```

GitHub Actions (`.github/workflows/validate-postman-artifacts.yml`) runs backend tests with a MongoDB 7 service container, frontend lint/build, and Postman JSON schema validation.

## Screenshots

Screenshots are stored in `docs/screenshots/`.

## Live Demo

- **Frontend:** *(Pending Phase 4 Vercel deployment.)*
- **Backend API:** *(Spring Boot 4 + MongoDB Atlas; deployable via Docker/Cloud Run.)*

## Security & AI Usage Disclosure

- Keep all secrets in untracked `.env` files. Rotate any exposed MongoDB or OAuth2 secret before production use.
- AI assistance (Codex/ChatGPT) was used during initial development for scaffolding, configuration, Postman artifacts, and documentation; all outputs were reviewed, tested, and adapted by the team.

## License

All rights reserved by Group 58 contributors unless a separate license is selected.
