# SecureLite MVP Deployment & Build Guide

## Pre-requisites
- Node.js (v18+)
- MongoDB running locally or MongoDB Atlas URI
- Docker & Docker Compose (for production deployment)
- Stripe Account (for payments)
- Gmail account (or SMTP server) (for email alerts)

---

## 🚀 1. Local Development Setup

### Database
Ensure MongoDB is running locally on `localhost:27017` or update the URI in `.env`.

### Backend Configuration
1. Open terminal and navigate to `backend/`
2. Run `npm install`
3. Copy `.env.example` to `.env`:
   ```bash
   cp .env.example .env
   ```
4. Update the `.env` variables if necessary (Stripe keys, SMTP).
   *Note: If Stripe keys are missing or use default test keys, the app simulates successful checkout locally!*
5. Start the server:
   ```bash
   npm run dev
   ```
   *Runs on http://localhost:5000*

### Frontend Configuration
1. Open a new terminal and navigate to `frontend/`
2. Run `npm install`
3. Start the dev server:
   ```bash
   npm run dev
   ```
   *Runs on http://localhost:5173*

---

## 🐳 2. Production Deployment (Docker Compose)

SecureLite is fully containerized for easy deployment to AWS EC2, DigitalOcean Droplets, or any VPS.

1. SSH into your VPS.
2. Clone your repository.
3. Modify `.env` variables inside `docker-compose.yml` (e.g., set real `JWT_SECRET`, `SMTP_HOST`, `STRIPE_KEYS`).
4. Build and run containers in background:
   ```bash
   docker-compose up -d --build
   ```
5. View logs if needed:
   ```bash
   docker-compose logs -f
   ```

**Services Deployed via Docker:**
- MongoDB (`mongo` on port 27017 inside network)
- Node.js API (`backend` on port 5000)
- Nginx + React (`frontend` on port 5173 to match Vite mapping)

---

## 💳 3. Stripe Monetization Setup

1. Go to [Stripe Dashboard](https://dashboard.stripe.com/test/dashboard).
2. Create two Products (Recurring Subscriptions):
   - **Pro Plan** ($9/month) -> Copy the `price_...` ID.
   - **Business Plan** ($20/month) -> Copy the `price_...` ID.
3. Go to API Keys and copy your `Secret key`.
4. Go to Webhooks and add endpoint: `https://your-domain.com/api/payment/webhook`.
   - Event to listen for: `checkout.session.completed` and `customer.subscription.deleted`.
   - Copy the Webhook Signing Secret.
5. Paste all these keys into your backend `.env` file and restart server.

---

## 🛡️ 4. Security Notes for Production
- **Nginx Setup**: Ensure you put an Nginx reverse proxy with SSL (Let's Encrypt / Certbot) in front of the application on your VPS. Configure requests to `/api/*` to route to port 5000, and everything else to 5173.
- **Port Scanner Warning**: Hosting providers limit aggressive outbound port scanning. The `scannerService.js` in this repo uses a limited number of common ports to prevent your VPS from being blocklisted.

## ✅ Project Scope Verification
- ✔️ Monolithic SaaS Architecture Designed
- ✔️ MongoDB Schema Created
- ✔️ Vulnerability Scanner Module Complete
- ✔️ Real-time Uptime Monitor with Cron Complete
- ✔️ Zero-Knowledge Password Analyzer Complete
- ✔️ Stripe Subscription Flow Attached
- ✔️ Dockerized and Ready for VPS
