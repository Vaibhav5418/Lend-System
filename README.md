# Loanly / LendFlow CRM

A full-stack **Money Lending, Investor Portfolio, and Inquiry Management System** built with React, TypeScript, Express, and Neon PostgreSQL, featuring server-side pagination, hybrid Redis/in-memory caching, AI-powered document analysis, and dual deployment support for **Vercel (Multi-Service)** and **AWS EC2 (Nginx + PM2)**.

---

## Architecture & Repository Layout

```text
Lend System/
├── Lend-project/                 # Frontend SPA (React 18 + TypeScript + Vite + Tailwind CSS)
│   ├── src/
│   │   ├── api/                  # API client with in-flight deduplication & TTL caching
│   │   ├── components/           # Layout, protected routes, keep-alive, shared UI
│   │   ├── context/              # AuthContext & InquiryCacheContext
│   │   └── pages/                # Dashboard, Inquiries, Pipelines, Loans, Investments, Profit, Docs
│   └── vite.config.ts            # Vite build config & local /api proxy to port 3001
│
├── Lend-server/                  # Backend API (Node.js ESM + Express + Neon PostgreSQL)
│   ├── server.js                 # Express entrypoint (exports app for Vercel; listens on EC2/local)
│   ├── ecosystem.config.cjs      # PM2 production process configuration
│   ├── src/
│   │   ├── db/                   # PostgreSQL pool, schema.sql, migrations, and seed scripts
│   │   ├── middleware/           # JWT auth, request logging, role access, response caching
│   │   ├── models/               # PostgreSQL-backed domain models
│   │   ├── routes/               # Auth, inquiries, documents, loans, investor, proposals, profit
│   │   ├── services/             # Hybrid Redis/memory cache, stage workflow, documents, Groq AI
│   │   └── utils/                # Financial calculations & security/validation helpers
│   └── test/                     # Unit & integration test suites (node --test)
│
├── .github/workflows/deploy.yml  # GitHub Actions CI/CD workflow for AWS EC2
├── nginx.conf                    # Nginx reverse proxy & SPA routing config for EC2
└── vercel.json                   # Vercel multi-service config (lend-project + lend-server)
```

---

## Key Features

- **Dashboard & Analytics:** Pre-aggregated KPI metrics, 14-day inquiry trends, and borrower/investor pipeline breakdowns.
- **Borrower Lifecycle:** Inquiries → Pipeline stages → Proposals (Accept / Reject / Counter) → Active Loans with generated repayment schedules → Collections & overdue tracking.
- **Investor Lifecycle:** Investor Inquiries → Pipeline stages → Active Investments (`monthly`, `quarterly`, `on_maturity`) → Investor Payouts & upcoming payout tracking.
- **Profit Engine:** Real-time spread accounting across active/total deployed capital, collected vs. payable interest, and 12-month performance charts.
- **Document Vault & AI Assessment:** Multipart file uploads routed to **Cloudinary** (≤ 10 MB) or **Supabase Storage** (> 10 MB), with **Groq AI** per-document summaries and combined CIBIL-style profile scoring.
- **Performance & Caching:**
  - PostgreSQL server-side pagination, search, sorting, and JSONB indexing for 100,000+ records.
  - Dual-driver backend cache (`cacheService.js`) supporting **Redis / Upstash** via `ioredis` with automatic **LRU In-Memory fallback** and tag-based invalidation on writes.
  - Frontend request coalescing and short-lived TTL cache in `Lend-project/src/api/client.ts`.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React 18, TypeScript, Vite 5, React Router v6, Tailwind CSS, Recharts, Lucide Icons |
| **Backend** | Node.js (ES Modules), Express 4, Zod, JWT (`jsonwebtoken`), Bcrypt (`bcryptjs`), Multer |
| **Database** | Neon PostgreSQL (`pg` connection pool) |
| **Caching** | Redis / Upstash (`ioredis`) + LRU In-Memory Store |
| **Storage & AI** | Cloudinary, Supabase Storage, Groq API |

---

## Local Development Setup

### 1. Backend (`Lend-server`)

```bash
cd Lend-server
npm install
cp .env.example .env
```

Configure `Lend-server/.env`:
- `DATABASE_URL` (or `DB_URI`): Neon PostgreSQL connection string (`?sslmode=require`)
- `JWT_SECRET`: Secret for signing JWT tokens
- `PORT`: `3001` (default)
- `FRONTEND_ORIGIN`: `http://localhost:5173`
- `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET`
- `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY`, `SUPABASE_BUCKET_DOCUMENTS`
- `GROQ_API_KEY`
- *(Optional)* `REDIS_URL` (or `REDIS_HOST`, `REDIS_PORT`, `REDIS_PASSWORD`) — falls back to in-memory cache if omitted.

Initialize the schema and run the server:

```bash
npm run db:migrate
npm run dev
```

*(Optional)* Seed sample records:

```bash
npm run db:seed
npm run db:seed:ecosystem
```

### 2. Frontend (`Lend-project`)

```bash
cd Lend-project
npm install
npm run dev
```

The Vite dev server runs on `http://localhost:5173` and proxies `/api` requests to `http://localhost:3001` automatically (via `vite.config.ts`).

---

## Deployment

### Option A: Vercel (Multi-Service Project)

The root [`vercel.json`](./vercel.json) deploys both services under a single Vercel project and domain:
- `/api/(.*)` → **`lend-server`** (`Lend-server`, Express, entrypoint `server.js`)
- `/(.*)` → **`lend-project`** (`Lend-project`, Vite SPA)

1. Configure all backend environment variables (`DATABASE_URL`, `JWT_SECRET`, `REDIS_URL`, Cloudinary, Supabase, Groq) in your Vercel Project Settings.
2. Test locally with:
   ```bash
   npx vercel dev
   ```
   *(If `Lend-project/.env` sets `VITE_API_URL=http://localhost:3001/api`, remove/comment it out when using `vercel dev` so requests flow through `/api` on Vercel's local router.)*
3. Deploy via `vercel` or Git integration.

### Option B: AWS EC2 (GitHub Actions + PM2 + Nginx)

Pushes to `main` trigger [`.github/workflows/deploy.yml`](./.github/workflows/deploy.yml), which:
1. Validates the frontend TypeScript/Vite build and backend dependencies.
2. Connects to EC2 via SSH, pulls `main`, installs production backend dependencies, reloads **`lend-server`** with PM2 (`server.js`), rebuilds `Lend-project/dist`, and reloads Nginx using [`nginx.conf`](./nginx.conf).

Required GitHub Actions Secrets:
- `EC2_HOST` (EC2 Public IPv4 / DNS)
- `EC2_USER` (e.g., `ubuntu`)
- `EC2_SSH_KEY` (private SSH key)

---

## Testing & Verification

### Backend Tests (`Lend-server`)

```bash
cd Lend-server
npm test
```

Individual suites in `Lend-server/test/`:
- `test/cache.test.js` — LRU in-memory store, TTL expiration, tag/pattern invalidation, middleware headers
- `test/routes.cache.test.js` — End-to-end route caching & invalidation
- `test/security.test.js` — ID/query injection checks, CRLF log sanitization, file magic bytes, stage validation
- `test/routes.security.test.js` — Express route input validation & security integration checks
- `test/reliability.test.js` — Financial calculation boundaries, ReDoS resilience, concurrency retries
- `test/postgres.integration.test.js` — PostgreSQL integration checks

### Frontend Build Check (`Lend-project`)

```bash
cd Lend-project
npm run build
```

---

## Cache & Health Endpoints

- `GET /api/health` — Server health check
- `GET /api/cache/stats` — Active cache driver (`redis` or `memory`), hits, misses, hit rate, and active keys
- `POST /api/cache/flush` — Clear all cached entries

For detailed backend API endpoint documentation, see [`Lend-server/README.md`](./Lend-server/README.md).
