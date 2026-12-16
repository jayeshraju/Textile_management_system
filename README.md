# LoomIQ – Textile Factory Operations & Traceability Platform

> **Production Command Center, Explainable Delay Radar, Digital Fabric Passports, Multi-Stage Quality Gates, and Closed-Loop CAPA.**

---

## 1. Problem Statement

Textile mills and garment manufacturing plants operate across continuous physical stages (Weaving/Knitting → Dyeing → Finishing → Inspection → Dispatch) that are historically plagued by operational blind spots:

1. **Undetected Production Delays:** Factory supervisors lack real-time mathematical forecasting, discovering schedule slips only after delivery deadlines pass.
2. **Absence of Unit-Level Provenance:** Fabric rolls leave the loom without verifiable identity. Quality defects discovered downstream cannot be reliably traced back to specific machine spindles, yarn batches, or operator shifts.
3. **Subjective Quality Inspections:** Quality auditing is frequently documented on clipboards or disconnected spreadsheets without deterministic point scoring, allowing defective yardage to escape into final shipments.
4. **Uncoordinated Inventory Stockouts:** Dyes, chemicals, and yarns run out unpredictably because stock consumption isn't tied directly to active work order schedules.

---

## 2. The Solution: LoomIQ

**LoomIQ** is a purpose-built Operations Operating System for textile factories. It establishes a closed-loop digital thread connecting raw material stock, loom workcenters, fabric roll provenance, and deterministic quality control:

- **Mathematical Delay Radar:** Computes exact daily production rates versus remaining order yardage to predict schedule risks in plain language before delivery deadlines are breached.
- **Digital Fabric Passports:** Generates unique, tamper-evident digital passports and scannable QR codes for every physical fabric roll, recording its origin, physical specifications, inspection records, and chain of custody.
- **Stage Quality Gates:** Enforces strict server-side quality gates across four production phases (`GREY → DYEING → FINISHING → FINAL`) using 4-point ASTM defect formulas with override audits.
- **Quality Control Tower & CAPA:** Delivers executive visibility into First-Pass Yield (FPY), Rolled Throughput Yield (RTY), defect Pareto distributions, machine hotspots, and closed-loop Corrective and Preventive Actions (CAPA).

---

## 3. Key Modules & Features

### 📊 Factory Command Center (`/`)
- Real-time operational telemetry: active orders, machine workcenter utilization, stock warning alerts, and quality alerts.
- Prioritized **Orders Needing Attention** with practical next-step remediation banners.
- Real-time immutable audit ledger of material receipts, roll output, inspections, and warehouse dispatches.

### ⏱️ Explainable Delay Radar (`/delay-radar`)
- Pure arithmetic delay engine (`delayRadarEngine.js`) computing remaining yardage, resolved daily machine capacity, available working days, and projected completion date.
- **"Why is this at risk?"** explainability panel displaying transparent mathematical steps alongside a plain-language executive summary.
- Automated actionable suggestions (e.g. reallocating to an available rescue loom, splitting lots, or notifying the buyer).

### 🏷️ Digital Fabric Passport & QR Traceability (`/rolls`, `/rolls/:rollId`)
- Digital provenance certificate for each physical fabric roll.
- Dynamic QR code generation supporting three scanner modes: Direct Info (`text`), Web Link (`url`), and Data Specification (`json`).
- Visual **Digital Roll Lifecycle Timeline** detailing loom output, quality certifications, and chain of custody.
- Safe dispatch gate: Only rolls with certified `PASS` quality status can advance to `READY_FOR_DISPATCH` and `DISPATCHED`.

### 🛡️ Stage Quality Gates & Quality Control Tower (`/quality`)
- Multi-stage gate progression (`GREY → DYEING → FINISHING → FINAL`).
- Deterministic 4-point defect scoring: `(Total Defect Points × 100) / Roll Metres`.
- Automatic verdict recommendation (`PASS ≤ 20 pts/100m`, `REWORK ≤ 40 pts/100m`, `REJECT > 40 pts/100m`) with mandatory justifications for lenient overrides.
- Analytical intelligence: Stage FPY, factory RTY, defect Pareto breakdown, machine hotspots, and SLA inspection alerts.

### 🛠️ Closed-Loop Corrective Actions / CAPA (`/quality/actions`)
- Root-cause investigations categorized by Machine, Man, Material, Method, or Environment.
- State-machine lifecycle: `OPEN → IN_PROGRESS → DONE → VERIFIED`.
- Automated recurrence monitoring tracking subsequent inspections after remediation dates.

### 📦 Material Stock Ledger (`/stock`)
- Atomic inventory transactions: Receive, Consume/Use, Cycle Count Adjustment, and Reorder tracking.
- Per-sector inventory breakdown with strict unit segregation (`kg`, `meters`, `liters`, `cones`).
- Critical shortfall alerts with suggested replenishment quantities.

---

## 4. System Architecture

```text
                               ┌───────────────────────────────────────────┐
                               │           LoomIQ React Frontend           │
                               │  Vite + React Router + Tailwind + Recharts │
                               └─────────────────────┬─────────────────────┘
                                                     │ HTTP / REST + Cookies
                                                     ▼
┌────────────────────────────────────────────────────────────────────────────────────────┐
│                               Express.js API Backend                                   │
├────────────────────────────────┬───────────────────────┬───────────────────────────────┤
│ Security Middleware            │ Business Logic Engines│ Controllers & Services        │
│ • Helmet Security Headers      │ • delayRadarEngine.js │ • Order & Machine Controllers │
│ • CORS Dynamic Allowlist       │ • qualityGateEngine.js│ • Roll & Passport Controllers │
│ • Double-Submit CSRF Defense   │ • rollRules.js        │ • Stock & Inventory Ledger    │
│ • Opaque Session Cookie Auth   │ • derivedMetrics.js   │ • Quality & CAPA Controllers  │
└────────────────────────────────┴───────────┬───────────┴───────────────────────────────┘
                                             │ Mongoose ORM
                                             ▼
                               ┌───────────────────────────┐
                               │       MongoDB Atlas       │
                               │ Production & Verification │
                               └───────────────────────────┘
```

---

## 5. Environment Configuration

### Backend (`backend/.env`)
Create `backend/.env` based on `backend/.env.example`:

```env
PORT=5000
NODE_ENV=development
MONGODB_URI=mongodb://127.0.0.1:27017/loomiq
CORS_ORIGINS=http://localhost:5173,http://localhost:3000
SESSION_SECRET=your-random-session-secret-key-at-least-32-chars
```

### Frontend (`frontend/.env`)
Create `frontend/.env` based on `frontend/.env.example`:

```env
VITE_API_URL=http://localhost:5000
VITE_PUBLIC_APP_URL=http://localhost:5173
```

---

## 6. Quick Start & Local Setup

### 1. Install Dependencies
```bash
# Install backend dependencies
cd backend
npm install

# Install frontend dependencies
cd ../frontend
npm install
```

### 2. Seed Realistic Demo Data
The seed script populates a realistic textile manufacturing dataset demonstrating at-risk orders, quality defect scenarios, and completed orders:

```bash
cd backend
npm run seed -- --reset
```

### 3. Run Development Servers
**Terminal 1 — Backend:**
```bash
cd backend
npm run dev
```

**Terminal 2 — Frontend:**
```bash
cd frontend
npm run dev
```

Open **http://localhost:5173** in your browser.

---

## 7. API Reference Overview

All protected routes require an authenticated session (`/api/auth/login`).

| Module | Method | Endpoint | Description |
| :--- | :--- | :--- | :--- |
| **Health** | `GET` | `/api/health` | Service health status & database connectivity |
| **Auth** | `POST` | `/api/auth/login` | Authenticate user & issue httpOnly session cookie |
| | `POST` | `/api/auth/logout` | Terminate session & clear cookies |
| | `GET` | `/api/auth/me` | Fetch currently authenticated user profile |
| **Dashboard**| `GET` | `/api/dashboard/summary` | Aggregated factory KPIs, attention orders, & activity feed |
| **Orders** | `GET` | `/api/orders` | Paginated production orders with filters & sort |
| | `POST` | `/api/orders` | Create new production work order |
| | `GET` | `/api/orders/:orderNumber` | Detailed order specification, machine assignment & rolls |
| | `PATCH` | `/api/orders/:orderNumber` | Update order schedule, target yardage, or status |
| **Machines** | `GET` | `/api/machines` | List loom and finishing machine workcenters |
| | `POST` | `/api/machines` | Register new workcenter |
| **Passports**| `GET` | `/api/rolls` | List fabric roll passports with stage & quality filters |
| | `POST` | `/api/rolls` | Register newly woven roll from loom output |
| | `GET` | `/api/rolls/:rollId` | Fetch digital fabric passport & provenance history |
| | `POST` | `/api/rolls/:rollId/inspect` | Record stage gate inspection & calculate 4-point verdict |
| | `POST` | `/api/rolls/:rollId/advance-stage` | Advance roll to next pipeline stage |
| | `PATCH` | `/api/rolls/:rollId/dispatch` | Update warehouse dispatch lifecycle status |
| **Delay Radar**| `GET` | `/api/delay-radar` | Factory-wide delay assessments for active orders |
| | `GET` | `/api/delay-radar/:orderNumber` | Mathematical calculation trace & explainability |
| **Quality** | `GET` | `/api/quality/tower` | Quality Control Tower analytics (FPY, RTY, Pareto) |
| | `GET` | `/api/quality/alerts` | Active quality alerts (SLA breaches, hotspots, escapes) |
| | `GET` | `/api/quality/config` | Defect catalogs & point calculation thresholds |
| **CAPA** | `GET` | `/api/corrective-actions` | List Corrective and Preventive Actions |
| | `POST` | `/api/corrective-actions` | Open new root-cause CAPA ticket |
| | `PATCH` | `/api/corrective-actions/:actionNumber/status` | Advance CAPA lifecycle (`IN_PROGRESS`, `DONE`, `VERIFIED`) |
| **Stock** | `GET` | `/api/stock` | Material inventory catalog & shortfall summary |
| | `POST` | `/api/stock/:sku/receive` | Record incoming material delivery |
| | `POST` | `/api/stock/:sku/use` | Deduct material consumed by production work order |
| | `POST` | `/api/stock/:sku/adjust` | Record cycle count physical adjustment |

---

## 8. Verification & Smoke Testing

LoomIQ includes automated verification suites covering data integrity, delay calculations, quality stage gate transitions, and security:

```bash
# Run unit & model verification
cd backend
npm run test:models

# Run authentication & authorization tier tests
npm run test:tier1

# Run inventory & atomic stock transaction tests
npm run test:tier2

# Run full integration suite (95 assertions)
npm run test:all

# Run frontend production build & lint validation
cd ../frontend
npm run lint
npm run build
```

---

## 9. Verify a Deployed Backend

After deploying the backend, run the deployment smoke checks from the repository root:

```bash
npm run verify:deploy
```

By default, the script checks `http://127.0.0.1:5000`. To target a hosted API, set `DEPLOY_URL` before running it:

```bash
# macOS / Linux
DEPLOY_URL=https://your-backend.example.com npm run verify:deploy

# PowerShell
$env:DEPLOY_URL = "https://your-backend.example.com"
npm run verify:deploy
```

The script checks the public health endpoint and verifies that protected endpoints reject unauthenticated requests. Optional authenticated smoke tests require `VERIFY_EMAIL` and `VERIFY_PASSWORD` to be supplied securely through the shell environment; do not commit credentials to the repository.

---

## 10. Cloud Deployment

### Frontend (Vercel)
1. Import repository into Vercel.
2. Set Root Directory to `frontend`.
3. Framework Preset: **Vite**.
4. Configure Environment Variables:
   - `VITE_API_URL`: `https://your-backend-api.onrender.com`
   - `VITE_PUBLIC_APP_URL`: `https://your-frontend.vercel.app`
5. Deploy. `vercel.json` provides automatic SPA rewrite routing.

### Backend (Render / Railway)
1. Deploy `backend` as a Node.js Web Service.
2. Build Command: `npm install`
3. Start Command: `node src/server.js`
4. Configure Environment Variables:
   - `NODE_ENV`: `production`
   - `PORT`: `5000` (or host assigned)
   - `MONGODB_URI`: `mongodb+srv://<user>:<password>@cluster.mongodb.net/loomiq?retryWrites=true&w=majority`
   - `CORS_ORIGINS`: `https://your-frontend.vercel.app`
   - `SESSION_SECRET`: `secure-random-production-key-at-least-32-chars`
5. Test connectivity: `GET /api/health` returns `200 OK` with database connected.

---

## 10. License

Developed for the LoomIQ Textile Operations Platform Hackathon Demonstration.
All rights reserved.