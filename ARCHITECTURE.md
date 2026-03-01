# SecureLite — System Architecture

## Overview
SecureLite is a cybersecurity toolkit SaaS that helps small businesses, schools, and private organizations identify and fix basic cybersecurity risks. The platform provides automated vulnerability scanning, password analysis, and real-time security monitoring through a modern web dashboard.

---

## Architecture Diagram (Textual)

```
┌─────────────────────────────────────────────────────────────────────┐
│                        CLIENT (Browser)                            │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │                   React (Vite) Frontend                      │  │
│  │  ┌─────────┐ ┌──────────┐ ┌──────────┐ ┌────────────────┐  │  │
│  │  │  Auth    │ │Dashboard │ │ Scanner  │ │  Password      │  │  │
│  │  │  Pages   │ │  Panel   │ │   UI     │ │  Analyzer      │  │  │
│  │  └─────────┘ └──────────┘ └──────────┘ └────────────────┘  │  │
│  │  ┌─────────┐ ┌──────────┐ ┌──────────┐ ┌────────────────┐  │  │
│  │  │ Alerts  │ │ Pricing  │ │  Admin   │ │  Monitoring    │  │  │
│  │  │  Panel  │ │  Page    │ │  Panel   │ │  Status        │  │  │
│  │  └─────────┘ └──────────┘ └──────────┘ └────────────────┘  │  │
│  └──────────────────────────────────────────────────────────────┘  │
└─────────────────────┬───────────────────────────────────────────────┘
                      │ HTTPS / REST API
                      ▼
┌─────────────────────────────────────────────────────────────────────┐
│                     API GATEWAY (Express.js)                       │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌────────────────────┐   │
│  │  Auth    │ │  Rate    │ │  CORS    │ │  JWT Middleware     │   │
│  │Middleware│ │ Limiter  │ │  Config  │ │  + Plan Enforcer   │   │
│  └──────────┘ └──────────┘ └──────────┘ └────────────────────┘   │
└─────────────────────┬───────────────────────────────────────────────┘
                      │
        ┌─────────────┼────────────────────────┐
        ▼             ▼                        ▼
┌──────────────┐ ┌──────────────┐  ┌──────────────────────┐
│  Auth        │ │  Scan        │  │  Payment             │
│  Service     │ │  Service     │  │  Service (Stripe)    │
│  ─ Register  │ │  ─ URL Scan  │  │  ─ Subscriptions     │
│  ─ Login     │ │  ─ Port Scan │  │  ─ Webhooks          │
│  ─ Profile   │ │  ─ SSL Check │  │  ─ Plan Management   │
│  ─ JWT       │ │  ─ Headers   │  │                      │
└──────┬───────┘ └──────┬───────┘  └──────────┬───────────┘
       │                │                      │
       ▼                ▼                      ▼
┌─────────────────────────────────────────────────────────────────────┐
│                       MongoDB Database                             │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌────────────────────┐   │
│  │  Users   │ │  Scans   │ │  Alerts  │ │  Subscriptions     │   │
│  └──────────┘ └──────────┘ └──────────┘ └────────────────────┘   │
│  ┌──────────┐ ┌──────────┐                                       │
│  │ Monitors │ │ Payments │                                       │
│  └──────────┘ └──────────┘                                       │
└─────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────┐
│                    Background Services                             │
│  ┌──────────────────┐  ┌──────────────────┐  ┌────────────────┐  │
│  │  Scan Worker     │  │  Monitor Cron    │  │  Email Service │  │
│  │  (Bull Queue)    │  │  (node-cron)     │  │  (Nodemailer)  │  │
│  └──────────────────┘  └──────────────────┘  └────────────────┘  │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Component Breakdown

### 1. Frontend (React + Vite)
- **Technology**: React 18, React Router, Vanilla CSS
- **Purpose**: User-facing dashboard, scanning interface, authentication
- **Key Features**:
  - Responsive design (mobile-first)
  - Client-side password analysis (zero-knowledge)
  - Real-time scan progress indicators
  - Interactive charts for risk visualization

### 2. Backend API (Node.js + Express)
- **Technology**: Express.js, Mongoose ODM
- **Purpose**: REST API, business logic, security scanning orchestration
- **Key Modules**:
  - `auth/` — Registration, login, JWT management
  - `scan/` — Vulnerability scanning engine
  - `monitor/` — Website monitoring service
  - `payment/` — Stripe subscription management
  - `admin/` — User and subscription administration

### 3. Scanning Engine
- **SSL/TLS Check**: Uses `ssl-checker` and `tls` Node.js module
- **Port Scanning**: Custom TCP port scanner (legal, authorized only)
- **HTTP Headers**: Checks security headers (HSTS, CSP, X-Frame-Options, etc.)
- **HTTPS Check**: Validates SSL certificate presence and validity
- **Directory Exposure**: Checks common exposed paths (/admin, /.env, etc.)

### 4. Database (MongoDB)
- **Why MongoDB**: Flexible schema for scan results, easy horizontal scaling
- **Collections**: Users, Scans, Alerts, Monitors, Subscriptions

### 5. Background Services
- **node-cron**: Periodic website monitoring (uptime, SSL expiry)
- **Bull Queue**: Async scan processing with Redis
- **Nodemailer**: Email notifications and alerts

### 6. Payment System (Stripe)
- **Stripe Checkout**: Hosted payment pages
- **Webhooks**: Subscription lifecycle management
- **Plans**: Free, Pro ($9/mo), Business ($20/mo)

---

## Security Considerations
- All passwords hashed with bcrypt (12 rounds)
- JWT tokens with 24h expiry + refresh tokens
- Rate limiting on all endpoints
- CORS whitelist configuration
- Input validation and sanitization
- Helmet.js for security headers
- Environment-based configuration (no secrets in code)
- Client-side-only password analysis (never sent to server)

---

## Deployment Architecture
- **Docker Compose**: Multi-container setup
- **Nginx**: Reverse proxy + SSL termination
- **MongoDB**: Containerized or managed (Atlas)
- **Redis**: Session store + job queue
- **Volumes**: Persistent data storage
