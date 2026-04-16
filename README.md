<div align="center">

# ⚡ OneFlow

### **Enterprise Project Management ERP — Plan to Bill in One Place**

[![CI/CD Pipeline](https://img.shields.io/badge/CI%2FCD-GitHub_Actions-2088FF?style=for-the-badge&logo=github-actions&logoColor=white)](https://github.com/features/actions)
[![Next.js](https://img.shields.io/badge/Next.js-16.0-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19.2-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-14+-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)](https://postgresql.org/)
[![Prisma](https://img.shields.io/badge/Prisma-6.19-2D3748?style=for-the-badge&logo=prisma&logoColor=white)](https://prisma.io/)
[![Docker](https://img.shields.io/badge/Docker-Multi--Stage-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://docker.com/)
[![Google Cloud](https://img.shields.io/badge/Google_Cloud-Cloud_Run-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white)](https://cloud.google.com/run)
[![Grafana](https://img.shields.io/badge/Grafana-Monitoring-F46800?style=for-the-badge&logo=grafana&logoColor=white)](https://grafana.com/)

> A **production-grade, cloud-native ERP** that unifies project planning, task execution, time tracking, and financial billing into a single automated platform — deployed with full CI/CD on Google Cloud Run.

</div>

---

## 🧩 Problem Statement

Modern engineering and service teams use **3–5 disconnected tools** to manage a project:

- A project board (Jira/Linear) for tasks
- A spreadsheet for time tracking
- Another spreadsheet or tool for invoicing  
- Email chains for approvals  
- Yet another dashboard for analytics

The result: **data is scattered, billing is delayed, financial visibility is zero, and managers spend hours manually syncing information between systems.**

### ✅ What OneFlow Solves

OneFlow is a **single, unified ERP** that manages the complete project lifecycle end-to-end:

```
Plan → Assign → Execute → Track Time → Approve → Bill → Analyze
```

Every action — task updates, hour logs, expense submissions, order approvals, invoice generation — flows through one system, giving real-time financial and operational visibility to every stakeholder.

---

## 🚀 Production Highlights

| Metric | Value |
|--------|-------|
| **Deployment** | Google Cloud Run (Serverless, Gen2) |
| **Region** | `us-central1` (Iowa, USA) |
| **Auto-scaling** | 0 → 10 instances based on load |
| **Docker Image Size** | ~500 MB (80% reduced via multi-stage build) |
| **Cold Start** | < 2 seconds |
| **API Response** | < 200ms average |
| **DB Query** | < 50ms average (60+ strategic indexes) |
| **Uptime SLA** | 99.9% (Google Cloud Run) |
| **CI/CD Trigger** | Every push to `main` — fully automated |
| **Secret Management** | Google Secret Manager (zero secrets in code) |

---

## 🏗️ System Architecture

```
┌──────────────────────────────────────────────────────────────────┐
│                        USER (Browser)                            │
│          Next.js 16 · React 19 · TailwindCSS 4                   │
│     Three.js (3D) · GSAP (Animations) · Recharts (Charts)       │
└────────────────────────┬─────────────────────────────────────────┘
                         │ HTTPS
                         ▼
┌──────────────────────────────────────────────────────────────────┐
│                   GOOGLE CLOUD RUN (Serverless)                  │
│  ┌─────────────────┐  ┌──────────────────┐  ┌────────────────┐  │
│  │  Next.js API    │  │  NextAuth.js     │  │  RBAC          │  │
│  │  Routes (16+)   │  │  Auth Layer      │  │  Middleware    │  │
│  └─────────────────┘  └──────────────────┘  └────────────────┘  │
└────────────────────────┬─────────────────────────────────────────┘
                         │
         ┌───────────────┼───────────────────┐
         ▼               ▼                   ▼
┌──────────────┐  ┌─────────────┐  ┌──────────────────┐
│  PostgreSQL  │  │  Redis      │  │  Google Cloud    │
│  (Primary DB)│  │  (Cache)    │  │  Storage (Files) │
└──────────────┘  └─────────────┘  └──────────────────┘
         │
         ▼
┌──────────────────────────────────────────────────────────────────┐
│                    MONITORING & OBSERVABILITY                     │
│   Google Cloud Monitoring · Grafana (Cloud Run) · Health API     │
└──────────────────────────────────────────────────────────────────┘
```

**Architecture Pattern:** Microservices-ready monolith with serverless deployment — designed to split into independent services as scale demands.

---

## ⚙️ Technology Stack

### Frontend
| Technology | Version | Purpose |
|---|---|---|
| **Next.js** | 16.0.0 | App Router + Server Components |
| **React** | 19.2.0 | UI with React Compiler optimization |
| **TailwindCSS** | 4.x | Utility-first CSS |
| **Radix UI** | Latest | Accessible headless components |
| **shadcn/ui** | Latest | Pre-built styled component library |
| **Three.js** | 0.180.0 | 3D graphics on landing page |
| **React Three Fiber** | 9.4.0 | React renderer for Three.js |
| **@dnd-kit** | 6.3.1 | Drag-and-drop Kanban board |
| **Recharts** | 2.15.4 | Analytics charts |
| **GSAP** | 3.13.0 | Advanced micro-animations |
| **Lucide React** | 0.548.0 | Icon system (2000+ icons) |

### Backend
| Technology | Version | Purpose |
|---|---|---|
| **Node.js** | 20.x LTS | JavaScript runtime |
| **Next.js API Routes** | 16.0.0 | RESTful API (16+ endpoint groups) |
| **NextAuth.js** | 4.24.13 | Multi-provider auth + JWT sessions |
| **Prisma ORM** | 6.19.0 | Type-safe DB client + migrations |
| **PostgreSQL** | 14+ | Primary relational database |
| **Redis (IORedis)** | 5.8.2 | Caching layer (optional, with fallback) |
| **bcryptjs** | 3.0.3 | Password hashing (10 rounds) |
| **Zod** | 4.1.12 | Runtime schema validation |

### Cloud Infrastructure (Google Cloud Platform)
| Service | What It Does |
|---|---|
| **Cloud Run** | Serverless container host — auto-scales 0→10 instances |
| **Artifact Registry** | Private Docker image registry (`us-central1`) |
| **Cloud Storage** | File storage for avatars, task covers, receipts (CDN-backed) |
| **Secret Manager** | Zero-secret-in-code strategy — 5 secrets managed |
| **Cloud Monitoring** | Native metrics, logs, request tracing |

### DevOps
| Tool | Role |
|---|---|
| **GitHub Actions** | Fully automated CI/CD pipeline |
| **Docker** | Optimized 3-stage multi-stage builds |
| **Grafana** | Custom monitoring dashboard (deployed on Cloud Run) |
| **ESLint** | Code quality and style enforcement |
| **Prisma Migrate** | Database version control and schema evolution |

---

## 🔄 CI/CD Pipeline — Deep Dive

Every `git push` to `main` triggers a **fully automated 3-stage pipeline** with zero manual intervention.

```
┌────────────────────────────────────────────────────────────┐
│  STAGE 1: CONTINUOUS INTEGRATION (CI)                      │
│  Runner: ubuntu-latest                                     │
│                                                            │
│  1. Checkout code (actions/checkout@v4)                    │
│  2. Set up Node.js 20 with npm cache                       │
│  3. npm install (720+ packages)                            │
│  4. npx prisma generate (type-safe DB client)              │
│  5. npm run lint (ESLint code quality)                     │
│  6. npm test (test suite)                                  │
└────────────────────────┬───────────────────────────────────┘
                         │ Tests pass ↓
┌────────────────────────▼───────────────────────────────────┐
│  STAGE 2: BUILD & CONTAINERIZATION                         │
│  Condition: push to main/master only                       │
│                                                            │
│  1. google-github-actions/auth@v2                          │
│     → Authenticates using GCP_SA_KEY secret               │
│  2. gcloud auth configure-docker (Artifact Registry)       │
│  3. docker build (multi-stage, 3 stages)                   │
│     • Tag: <sha> for immutable reference                   │
│     • Tag: latest for convenience                          │
│  4. docker push → Artifact Registry                        │
│     us-central1-docker.pkg.dev/[PROJECT]/oneflow/...      │
└────────────────────────┬───────────────────────────────────┘
                         │ Image built & pushed ↓
┌────────────────────────▼───────────────────────────────────┐
│  STAGE 3: CONTINUOUS DEPLOYMENT (CD)                       │
│                                                            │
│  gcloud run deploy oneflow                                 │
│    --memory=512Mi, --cpu=1, --cpu-boost                    │
│    --min-instances=0, --max-instances=10                   │
│    --concurrency=80, --timeout=300s                        │
│    --execution-environment=gen2 (faster cold starts)       │
│    --set-env-vars (6 runtime vars)                         │
│    --set-secrets (5 from Secret Manager)                   │
│                                                            │
│  → Health check: GET /api/health (HTTP 200 verification)  │
│  → Deployment summary posted to GitHub Step Summary        │
└────────────────────────────────────────────────────────────┘
```

### Trigger Conditions
```yaml
on:
  push:
    branches: [main, master]       # Full CI + CD
  pull_request:
    branches: [main, master]       # CI only (no deploy)
  workflow_dispatch:               # Manual trigger
```

### Secrets Injected at Deploy Time (via Google Secret Manager)
```
DATABASE_URL              → PostgreSQL connection string
NEXTAUTH_SECRET           → JWT signing key
GCP_SERVICE_ACCOUNT_KEY   → Storage credentials (JSON)
GOOGLE_CLIENT_ID          → OAuth 2.0 Client ID
GOOGLE_CLIENT_SECRET      → OAuth 2.0 Client Secret
```

### Runtime Environment Variables (set in workflow)
```
NODE_ENV=production
GCP_PROJECT_ID=xenon-notch-477511-g5
GCP_BUCKET_NAME=oneflow-storage
NEXTAUTH_URL=[Cloud Run Service URL]
REDIS_HOST=[Redis IP]
REDIS_PORT=6379
```

### Zero-Downtime Deployment Strategy
1. New container revision is created alongside the live revision
2. Traffic gradually shifts to the new revision
3. Health check is verified (`/api/health` returns 200)
4. Old revision is only terminated after new is confirmed healthy
5. Instant rollback available via Cloud Run revision history

---

## 🐳 Docker — Multi-Stage Optimized Build

The Dockerfile uses a **3-stage build** to produce a lean, secure production image:

```dockerfile
# ── Stage 1: deps ─────────────────────────────────────────
# Base: node:20-alpine (minimal Linux)
# Installs: libc6-compat, openssl
# Action: npm install → produces node_modules
# Output: dependency layer only

# ── Stage 2: builder ──────────────────────────────────────
# Copies node_modules from Stage 1
# Runs: npx prisma generate  (type-safe client)
# Runs: npm run build        (Next.js standalone mode)
# Output: .next/standalone   (self-contained server)

# ── Stage 3: runner (FINAL IMAGE) ─────────────────────────
# Base: node:20-alpine (fresh, no build tools)
# Security: non-root user nextjs:nodejs (UID/GID 1001)
# Copies ONLY: public/, .next/standalone/, .next/static/,
#              prisma/, node_modules/.prisma/
# Health check: HTTP GET /api/health every 30s
# CMD: node server.js    (Next.js standalone server)
# Port: 8080
```

**Image Size Results:**
| Stage | Size |
|---|---|
| Unoptimized (naive build) | ~2.5 GB |
| Multi-stage optimized | ~500 MB |
| **Reduction** | **80%** |

**Build Time:** ~3–5 minutes  
**Cold Start:** < 2 seconds (gen2 execution environment + CPU boost)

---

## 🗄️ Database Design — Prisma + PostgreSQL

### Schema Stats
- **23 Models** covering full ERP domain
- **598 lines** of Prisma schema
- **60+ indexes** for query performance
- **45+ foreign key** relationships
- **6 enums** for type-safe status management

### Core Domain Models

```
User ──────────────────────── Project
 │  (roles, approval, RBAC)      │   (budget, timeline, progress)
 │                               │
 ├── Timesheet ───────────── Task
 │   (hours, billable,          │  (Kanban, priority, deadlines
 │    rate, amount)             │   cover images, attachments)
 │                              │
 ├── Expense                TaskComment
 │   (receipt, billable,    Attachment (GCS URLs)
      approval workflow)
 │
Partner (Customer/Vendor)
 │
 ├── SalesOrder  ─────────► CustomerInvoice
 │   (approval workflow,         │
 │    line items, tax)        Payment
 │
 └── PurchaseOrder ────────► VendorBill
     (SO matching,               │
      activity log, tags)     Payment

Product (SKU, pricing, tax)
PurchaseOrderActivity (audit trail, tags, JSON metadata)
```

### Database Enums
```sql
Role:           ADMIN | PROJECT_MANAGER | TEAM_MEMBER | SALES | FINANCE
ProjectStatus:  PLANNED | IN_PROGRESS | ON_HOLD | COMPLETED | CANCELLED
TaskStatus:     NEW | IN_PROGRESS | BLOCKED | DONE
Priority:       LOW | MEDIUM | HIGH | CRITICAL
DocumentStatus: DRAFT | PENDING_APPROVAL | APPROVED | REJECTED |
                CONFIRMED | CANCELLED | PAID | PARTIAL | SENT | DONE
PartnerType:    CUSTOMER | VENDOR | BOTH
```

### Financial Document Workflow
```
SALES CYCLE:
  Customer Request → Sales Order (DRAFT → PENDING_APPROVAL → APPROVED)
                         ↓
                  Customer Invoice (DRAFT → SENT → PAID)
                         ↓
                      Payment

PROCUREMENT CYCLE:
  Vendor Selection → Purchase Order (linked to Sales Order)
                         ↓ (approval workflow)
                    Vendor Bill → Payment

PROJECT P&L:
  All documents linked to Project → Real-time Revenue vs Cost → Profit
```

---

## 🔐 Security Architecture

### Authentication (NextAuth.js — 3-layer)

**Provider 1: Google OAuth 2.0**
- `prompt: consent` + `access_type: offline` for refresh tokens
- Account linking — Google login auto-links to existing credential account
- Email verified on every OAuth login

**Provider 2: Email/Password (Credentials)**
- bcrypt hashing with 10 salt rounds
- Passwords never stored in plaintext
- Constant-time comparison (no timing attacks)

**Session Management:**
```
Strategy:  JWT (JSON Web Tokens)
Max Age:   30 days
Storage:   HTTP-only cookies (XSS-proof)
CSRF:      NextAuth built-in token validation
Refresh:   Automatic on every request
```

### Authorization (RBAC — 3 Protection Levels)

```
Level 1: middleware.js (Edge Network)
  → JWT token validation on every protected route
  → Unauthenticated requests redirected to /login

Level 2: lib/rbac.js (API Routes / Server)
  → requirePermission(resource, action) on every API handler
  → Role + resource + action matrix check
  → Returns 401 (unauthenticated) or 403 (forbidden)

Level 3: components/AccessControl.jsx (UI)
  → Conditional rendering based on session role
  → Feature flagging per role
  → Role-based navigation items
```

**Permission Matrix:**

| Resource | ADMIN | PROJECT_MANAGER | TEAM_MEMBER | SALES | FINANCE |
|---|---|---|---|---|---|
| Projects | CRUD | CRUD | Read | Read | Read |
| Tasks | CRUD | CRUD | Read+Update | Read | Read |
| Timesheets | CRUD | Read | CRUD (own) | Read | Read |
| Expenses | CRUD+Approve | Read+Approve | CRUD (own) | Read | Read+Approve |
| Sales Orders | CRUD | Read+Update | — | CRUD | Read |
| Purchase Orders | CRUD | Read+Create | — | Read+Update | CRUD |
| Users | CRUD | Read | Read | Read | Read |
| Analytics | Read | Read | — | Read | Read |
| Database | CRUD | — | — | — | — |

### User Onboarding — Admin Approval Workflow
```
1. User signs up (Google OAuth or Credentials)
   ↓
2. isApproved = false (default)
   ↓
3. New OAuth users → /auth/role-setup (select role)
   ↓  
4. /auth/pending-approval (blocked from dashboard)
   ↓
5. Admin approves at /dashboard/users
   ↓
6. User logs in → Full dashboard access
```

### Security Checklist
- ✅ All secrets in Google Secret Manager (zero secrets in `.env` committed)
- ✅ SQL injection prevention via Prisma parameterized queries
- ✅ XSS protection via React JSX escaping
- ✅ CSRF tokens via NextAuth
- ✅ Non-root Docker container user (UID 1001)
- ✅ Input validation via Zod schemas on every API route
- ✅ HTTPS enforced in production (Cloud Run)
- ✅ Password hashing with bcrypt (10 rounds)

---

## 📊 Monitoring & Observability

### Google Cloud Monitoring (Built-in)
- Cloud Run metrics: CPU, Memory, Request count, Latency
- Error rate alerting
- Request tracing
- Log explorer integration
- Direct link in deployment summary: `console.cloud.google.com/run/detail/...`

### Grafana Stack (Optional — deployed on Cloud Run)
```
monitoring/
├── Dockerfile.grafana         # Grafana + GCP plugin
├── deploy-grafana.sh          # One-command deploy to Cloud Run
└── provisioning/
    ├── datasources/gcp.yml    # Google Cloud Monitoring source
    └── dashboards/            # Pre-configured dashboards
```

Deploy Grafana alongside the app:
```bash
cd monitoring
./deploy-grafana.sh
# → Builds image, pushes to Artifact Registry
# → Deploys as oneflow-grafana service on Cloud Run
```

**Metrics Tracked:**
- Response time per endpoint
- Error rate by status code
- Memory + CPU utilization
- Database query performance
- Active user count
- Billable API usage

### Health Check Endpoint
```
GET /api/health → HTTP 200
```
Used by:
- Docker `HEALTHCHECK` (every 30s, 3 retries)
- Cloud Run deployment verification step
- Grafana uptime monitoring

---

## 🎯 Key Features

### 1. Project Management
- Full lifecycle: `PLANNED → IN_PROGRESS → ON_HOLD → COMPLETED → CANCELLED`
- Budget vs. actual cost tracking with real-time P&L
- Multi-manager assignment (many-to-many)
- Progress percentage with visual indicators
- Project health score and deadline alerts

### 2. Kanban Task Board (`@dnd-kit`)
- 4 columns: **New → In Progress → Blocked → Done**
- Drag-and-drop between columns
- Priority: LOW / MEDIUM / HIGH / CRITICAL
- Cover images and image galleries (GCS-backed)
- Task comments, file attachments, time estimate vs. actual
- Assignee management with deadline tracking

### 3. Time Tracking & Timesheets
- Daily hour logging per task
- Billable / Non-billable classification
- Auto-cost calculation: `hours × hourly_rate = amount`
- Link timesheet entries directly to customer invoice lines
- Weekly/monthly summary views
- Resource utilization analytics

### 4. Financial Management (Full ERP Cycle)
- **Sales Orders** — Customer orders with multi-line items, approval workflow, tax calculation
- **Purchase Orders** — Vendor orders linked to Sales Orders (procurement matching), activity log with tags (URGENT, REVIEWED, etc.)
- **Customer Invoices** — Auto-generated from Sales Orders or timesheets, payment tracking
- **Vendor Bills** — Cost tracking, linked to Purchase Orders, payment management
- **Payments** — In/Out payment recording with method and reference tracking

### 5. Expense Management
- Team expense submission with receipt upload (GCS)
- Billable vs. non-billable classification
- Project linking for cost attribution
- Manager approval workflow
- Reimbursement tracking

### 6. Analytics Dashboards (Role-Based)
- **Admin:** Full business overview — revenue, costs, profitability, active users
- **Project Manager:** Team performance, budget burn, task distribution, deadline alerts
- **Team Member:** Personal tasks, logged hours, pending approvals
- **Sales/Finance:** Order pipeline, invoice status, payment tracking
- Charts: Recharts (bar, line, pie) + Billable Hours breakdown

### 7. File Management
- Google Cloud Storage integration with CDN delivery
- UUID-based unique file naming (no collisions)
- Organized folder structure: `avatars/{userId}/`, `documents/{userId}/`, `receipts/`
- 1-year browser cache policy
- Max 5MB avatars / 10MB general files with validation

### 8. 3D Landing Page
- Interactive 3D model viewer (Three.js + React Three Fiber)
- GSAP scroll animations and micro-transitions
- Dark mode support with theme toggle
- Fully responsive design

---

## 📁 Project Structure

```
OneFlow/
├── .github/
│   └── workflows/
│       └── ci-cd.yml              # 182-line CI/CD pipeline
│
├── app/                           # Next.js App Router
│   ├── page.js                    # Landing page (3D + GSAP)
│   ├── layout.js                  # Root layout + providers
│   ├── globals.css                # Design system tokens
│   │
│   ├── api/                       # 16 API route groups
│   │   ├── auth/[...nextauth]/    # NextAuth handler
│   │   ├── projects/              # Project CRUD
│   │   ├── tasks/                 # Task + Kanban management
│   │   ├── timesheets/            # Time tracking
│   │   ├── expenses/              # Expense management
│   │   ├── sales-orders/          # SO approval workflow
│   │   ├── purchase-orders/       # PO + activity log
│   │   ├── partners/              # Customer/vendor CRM
│   │   ├── products/              # Product catalog
│   │   ├── users/                 # User + approval mgmt
│   │   ├── upload/                # GCS file upload
│   │   └── health/                # Health check endpoint
│   │
│   ├── dashboard/                 # Protected pages
│   │   ├── projects/              # Project views
│   │   ├── tasks/                 # Task board + list
│   │   ├── timesheets/            # Timesheet tracking
│   │   ├── expenses/              # Expense submission
│   │   ├── sales-orders/          # SO management
│   │   ├── purchase-orders/       # PO management
│   │   ├── users/                 # Admin user management
│   │   ├── analytics/             # Reports + dashboards
│   │   ├── profile/               # User profile + avatar
│   │   └── admin/                 # System admin panel
│   │
│   ├── login/                     # Auth pages
│   └── auth/
│       ├── role-setup/            # OAuth role selection
│       └── pending-approval/      # Approval pending screen
│
├── components/                    # 43 React components
│   ├── AccessControl.jsx          # RBAC UI gating
│   ├── KanbanBoard.jsx            # Drag-and-drop board
│   ├── ModelViewer.jsx            # Three.js 3D viewer
│   ├── RoleBasedNav.jsx           # Role-aware navigation
│   ├── LaserFlow.jsx              # GSAP particle animation
│   ├── dashboards/                # Role-specific dashboards
│   │   ├── AdminDashboard.jsx
│   │   ├── ProjectManagerDashboard.jsx
│   │   └── TeamMemberDashboard.jsx
│   ├── charts/                    # Recharts wrappers
│   └── ui/                        # shadcn/ui components (15+)
│
├── lib/                           # Core server utilities
│   ├── auth.js                    # NextAuth config (209 lines)
│   ├── rbac.js                    # Permission matrix (164 lines)
│   ├── rbac-client.js             # Client-side RBAC helpers
│   ├── storage.js                 # GCS integration (197 lines)
│   ├── cache.js                   # Redis + in-memory fallback
│   ├── redis.js                   # IORedis client
│   ├── prisma.js                  # Prisma client singleton
│   ├── validations.js             # Zod schemas (11,732 bytes)
│   └── utils.js                   # Shared helpers
│
├── prisma/
│   └── schema.prisma              # 598 lines, 23 models
│
├── monitoring/                    # Grafana observability stack
│   ├── Dockerfile.grafana         # Grafana + GCP plugin
│   ├── deploy-grafana.sh          # Cloud Run deploy script
│   └── provisioning/
│       ├── datasources/gcp.yml    # GCP Monitoring data source
│       └── dashboards/            # Dashboard provisioning
│
├── scripts/
│   └── list-users-projects.js    # Admin utility script
│
├── Dockerfile                     # 3-stage optimized build
├── .dockerignore                  # Build context exclusions
├── middleware.js                  # Edge JWT protection
├── next.config.mjs                # Next.js config (standalone)
└── .nvmrc                          # Node.js 20 pinned
```

---

## 🏃 Getting Started

### Prerequisites
- Node.js `>= 20.9.0` (see `.nvmrc`)
- npm `>= 10.0.0`
- PostgreSQL database
- Google Cloud account (OAuth + Storage)

### Local Development

```bash
# 1. Clone repository
git clone <your-repo-url>
cd OneFlow

# 2. Install dependencies
npm install

# 3. Configure environment
cp .env.example .env
# Fill in values (see Environment Variables section below)

# 4. Set up database
npm run prisma:generate   # Generate type-safe Prisma client
npm run prisma:push       # Sync schema to database

# 5. Start development server
npm run dev               # → http://localhost:3000

# 6. (Optional) Open Prisma Studio
npm run prisma:studio     # Visual database browser
```

### Available Scripts

```bash
npm run dev              # Dev server with hot reload (Turbopack)
npm run build            # Production build
npm run start            # Start production server
npm run lint             # ESLint code quality check
npm test                 # Run test suite

npm run prisma:generate  # Regenerate Prisma client
npm run prisma:migrate   # Create and run migration (dev)
npm run prisma:push      # Push schema without migration
npm run prisma:pull      # Pull schema from database
npm run prisma:studio    # GUI database editor
```

---

## 🔧 Environment Variables

```bash
# ─── Database ──────────────────────────────────────────────
DATABASE_URL="postgresql://user:password@host:5432/oneflow"

# ─── NextAuth ──────────────────────────────────────────────
NEXTAUTH_URL="http://localhost:3000"               # Production: Cloud Run URL
NEXTAUTH_SECRET="32-char-random-secret"

# ─── Google OAuth 2.0 ──────────────────────────────────────
GOOGLE_CLIENT_ID="xxxx.apps.googleusercontent.com"
GOOGLE_CLIENT_SECRET="GOCSPX-xxxx"

# ─── Google Cloud Storage ──────────────────────────────────
GCP_PROJECT_ID="your-project-id"
GCP_BUCKET_NAME="oneflow-storage"
GCP_SERVICE_ACCOUNT_KEY='{"type":"service_account",...}'  # Production
GCP_KEY_FILE="./service-account.json"                      # Local dev only

# ─── Redis Cache (Optional) ────────────────────────────────
REDIS_HOST="localhost"
REDIS_PORT="6379"
# Falls back to in-memory cache if Redis is unavailable
```

---

## 🐳 Docker

```bash
# Build optimized image locally
docker build -t oneflow:latest .

# Run container
docker run -p 8080:8080 \
  -e DATABASE_URL="your-db-url" \
  -e NEXTAUTH_URL="http://localhost:8080" \
  -e NEXTAUTH_SECRET="your-secret" \
  -e NODE_ENV=production \
  oneflow:latest

# Visit http://localhost:8080
```

---

## ☁️ Cloud Deployment

### Automated (Recommended)

Simply push to `main` — the GitHub Actions CI/CD pipeline handles everything:

```bash
git add .
git commit -m "feat: your feature"
git push origin main
# → CI tests run → Docker image built & pushed → Deployed to Cloud Run
```

### Manual Deployment

```bash
# Authenticate to GCP
gcloud auth login
gcloud config set project YOUR_PROJECT_ID

# Build and push image
docker build -t us-central1-docker.pkg.dev/YOUR_PROJECT/oneflow/oneflow:latest .
docker push us-central1-docker.pkg.dev/YOUR_PROJECT/oneflow/oneflow:latest

# Deploy to Cloud Run
gcloud run deploy oneflow \
  --image=us-central1-docker.pkg.dev/YOUR_PROJECT/oneflow/oneflow:latest \
  --platform=managed \
  --region=us-central1 \
  --allow-unauthenticated \
  --memory=512Mi \
  --cpu=1 \
  --min-instances=0 \
  --max-instances=10 \
  --set-secrets="DATABASE_URL=DATABASE_URL:latest,NEXTAUTH_SECRET=NEXTAUTH_SECRET:latest"
```

### GitHub Actions Secrets Required

Configure these in `Settings → Secrets and variables → Actions`:

```
GCP_SA_KEY          → Service Account JSON key (base64 or raw JSON)
NEXTAUTH_URL        → Your Cloud Run service URL
REDIS_HOST          → Redis server IP
REDIS_PORT          → Redis port (usually 6379)
```

---

## 📈 Project Metrics

| Metric | Count |
|--------|-------|
| Total Lines of Code | 15,000+ |
| React Components | 43 |
| API Endpoint Groups | 16 |
| Database Models | 23 |
| Prisma Schema Lines | 598 |
| Database Indexes | 60+ |
| npm Packages | 720+ |
| Docker Image Size | ~500 MB (optimized) |
| GitHub Actions Steps | 182 lines of workflow |

---

## 🤝 Contributing

```bash
# 1. Fork and clone
git checkout -b feature/your-feature

# 2. Make changes, ensure lint passes
npm run lint

# 3. Push and open a Pull Request to main
git push origin feature/your-feature
# PR to main triggers CI tests automatically
```

---

## 📄 License

Built as a production-grade ERP system. See `LICENSE` for details.

---

<div align="center">

**Built with ❤️ — Plan to Bill in One Place**

*Next.js · Prisma · PostgreSQL · Docker · GitHub Actions · Google Cloud Run · Grafana*

</div>
