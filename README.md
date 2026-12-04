# NearHire - Installation, Execution and Test Guide

NearHire is a location-based local-services marketplace. Customers post jobs; workers within range
are discovered through Redis geospatial search, negotiate a price through chat, complete the job and
get paid through Razorpay. This README is the single installation/execution guide for the project
(the final report and testing package refer to it).

## 1. System requirements

| Item | Version / note |
|---|---|
| Node.js | 20 or newer (developed on 22.14) |
| npm | 10 or newer |
| MongoDB | 6+ local, or a free MongoDB Atlas cluster |
| Redis | 6.2+ (needs `GEOADD` / `GEORADIUS`); local, Docker or Redis Cloud |
| Browser | Current Chrome / Edge / Firefox (geolocation permission needed for workers) |
| Internet | Needed for map tiles / reverse geocoding (OpenStreetMap Nominatim) and Razorpay test checkout |

Quick Redis via Docker: `docker run -p 6379:6379 redis:7`

## 2. Folder layout

```
02_Source_Code/
  backend/   Express 5 API, Socket.IO, Mongoose models, Redis geo, tests/
  frontend/  React 19 + Vite + Tailwind 4 + Leaflet single-page app
```

## 3. Setup

```bash
# backend
cd backend
npm install
cp .env.example .env        # then edit values (see section 4)

# frontend (second terminal)
cd frontend
npm install
cp .env.example .env        # optional; default API is http://localhost:3000
```

## 4. Configuration (backend/.env)

| Variable | Purpose |
|---|---|
| `PORT` | API port (default 3000) |
| `MONGODB_URI` | MongoDB connection string |
| `JWT_SECRET` | Secret used to sign login tokens - **set your own** |
| `REDIS_URL` or `REDIS_HOST`/`REDIS_PORT`/`REDIS_USERNAME`/`REDIS_PASSWORD`/`REDIS_TLS` | Redis connection |
| `RAZORPAY_KEY_ID`, `RAZORPAY_KEY_SECRET` | Razorpay **test-mode** keys for the payment step |

No real credentials are shipped. Use Razorpay *Test Mode* only (test card numbers are on Razorpay docs).

## 5. Database initialisation

- MongoDB collections (`registerusers`, `workers`, `jobs`, `progressjobs`, `completedjobs`,
  `notifications`, `platformearnings`) are created automatically by Mongoose on first write. No manual schema step.
- Redis keys `worker:locations` and `job:locations` (geo sets) are created on first `GEOADD`.
- Migration (only for databases created before the earnings feature):
  `cd backend && node scripts/migrateWorkers.js` sets `totalEarnings: 0` on older worker documents.

## 6. Run

```bash
cd backend  && npm start        # API + Socket.IO on http://localhost:3000
cd frontend && npm run dev      # UI on http://localhost:5173
```

Typical demo flow (use your own sample accounts, e.g. `customer@example.com` / `worker@example.com`):
1. Register a **worker** (`/registerWorker`) - pick specialization and allow location.
2. Register a **customer** (`/registerUser`) and sign in.
3. Customer posts a job in the same category (user dashboard) - the worker gets a "New Job Nearby" notification.
4. Worker opens *Worker Jobs* (`/workerJobs`), sends a price request; both sides chat / renegotiate price.
5. Customer accepts the request - job moves to *in progress*; worker's live location appears on the map.
6. Worker requests completion; customer pays through Razorpay (test mode) and confirms.
7. 2 % commission goes to the platform ledger, 98 % to the worker's earnings.

## 7. Usage guide (short)

| Role | Pages | Main actions |
|---|---|---|
| Customer | `/signinUser`, `/userDashboard`, `/manageJob/:id` | post job, view requests, chat, accept, track worker, pay and confirm |
| Worker | `/signinWorker`, `/workerDashboard`, `/workerJobs` | see nearby jobs (20 km), quote price, chat, request completion, view earnings |

## 8. Tests

```bash
cd backend
npm test
```

Runs `backend/tests/api.test.js` (41 tests, Node built-in runner). The tests exercise the real route
handlers and auth middleware with in-memory stand-ins for MongoDB, Redis, Socket.IO and the Razorpay HTTP API,
so **no database or internet is needed**. Latest log: `03_Testing/Evidence/backend_test_log.txt`.
UI/end-to-end checks are manual - see `03_Testing/Test_Cases.xlsx` (sheet status column).

## 9. Troubleshooting

| Symptom | Fix |
|---|---|
| `MONGODB_URI is not defined` and process exits | Create `backend/.env` from `.env.example` |
| `querySrv ESERVFAIL` with Atlas | The app retries through Google DNS-over-HTTPS; otherwise use the non-SRV Atlas URI or local MongoDB |
| `Redis Client Error ECONNREFUSED` | Start Redis; check `REDIS_HOST/PORT` |
| `ERR unknown command GEORADIUS` | Redis older than 3.2 / unsupported managed service - use Redis 6.2+ |
| Job creation returns 500 "saving job location" | Redis unreachable; the job insert is rolled back automatically |
| Payment step says "Payment gateway is not configured" | Set both Razorpay test keys and restart the API |
| "No nearby workers" | Worker must share location and have the same specialization/category as the job, within 10 km |
| CORS / network error in browser | Confirm API runs on the URL in `VITE_API_BASE` |
