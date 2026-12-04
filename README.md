FinSight – AI-Driven Finance Platform
FinSight is a financial platform comprising four distinct areas (Personal, Minor, Parent and Business) and utilises a Next.js 14 App Router front-end, same-origin HttpOnly cookies based BFF authentication, a FastAPI asynchronous back-end, Alembic controlled BigInteger (paise) ledger database and AI financial analytics.
Disclaimer

All bank, UPI and Minor financial systems utilise test INR and mock payment functionality. There is no interface to or movement of real money or banking infrastructure.
Functionalities
Area	Audience	Functionality

Personal	Earner	Overview screen (including Recurring Payments, collapsible Banks account summary and fluid chart, Account cards [CSV download], and Taggable Recent Transactions); plus multi-account, budget and target features
Minor	Teen/Dependent	Parental association (parent_minor_links); Allowance, expenditure limits and savings targets. Plus limited request for authorisation
Parent	Parent/Guardian	Control of associated Minors’ accounts. Plus allowance, expenditure limit and block-list definition. And variable authorisation limits (default: ₹3000 / 300000 paise)
Business	MSME/Kirana proprietor	Separate business accounts. Plus business payments, sales, stock, GST invoices, P&L reporting and 30, 60 and 90 day cash flow projections.
Authentication
Mobile + 6-Digit OTP
UPI-inspired login and registration. Mobile numbers are 10 digits long and start with +91. OTPs are generated and validated via /api/v1/auth/otp/{request,verify-login,verify-register} endpoints using HMAC-SHA256 signing. Single-use tokens are non-replayable (revoked_tokens). HttpOnly cookie and CSRF BFF session management is used (no JWTs stored in browser).
Local / Test OTP Function
As live SMS services are not interfaced to during local testing, an otp_delivery_mode of “in_app_demo” is issued. The 6-digit OTP is then displayed in an on-screen SMS validation band. An Auto-fill utility is also provided. For ENVIRONMENT=production, demo_otp is disabled and connection to an SMS service becomes mandatory.
Fast Login
Navigate to /login. Log in using pre-populated mobile number 9876543210 (or register a new 10-digit mobile number at /register). Validate your OTP and then access /dashboard.
Back-end Role-Based Access Control & Separation
All APIs require validation of current area affiliation (get_active_workspace_context), role entitlements and parent-minor associations.
Precise Financial Calculations
Financial values are always calculated using Python and SQL BigInteger paise (amount_minor) and Decimal (ROUND_HALF_UP) types. Floating point or AI-derived calculations are never used.
Tools
Front-end (frontend/)

Next.js 14.2.35 (App Router, standalone output type), React 18.3.1, TypeScript 5.6.3 (strict mode enabled), Tailwind CSS 3.4.14. Plus brand font Josefin Sans and geist/font Geist. shadcn/ui Base UI Nova (@base-ui/react). Plus Recharts, Lucide Icons, Sonner and CMDK.
Back-end (backend/)
FastAPI. Uvicorn. SQLAlchemy 2 Async (aiosqlite and/or asyncpg). Alembic (0001_round0_baseline → 0002_four_ws_money). Pydantic v2. Argon2 (passlib). JWT (python-jose). Plus Pandas, OpenPyXL, Scikit-learn (TF-IDF and Logistic Regression models, plus statistical outlier and recurrence detection).
Database & Infrastructure
SQLite (sqlite+aiosqlite:///./finsight.db) for Docker-free local testing. And PostgreSQL 16 and Redis 7 (docker-compose.yml).
Local Testing
1. Back-end (FastAPI + SQLite)
cd backend
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
Populate backend/.env from ../.env.example (define SECRET_KEY and SQLite DATABASE_URL)
.venv/bin/python -m alembic upgrade head
.venv/bin/python -m uvicorn app.main:app --host 127.0.0.1 --port 8002
Health: http://127.0.0.1:8002/health. Ping: http://127.0.0.1:8002/api/v1/ping. OpenAPI: http://127.0.0.1:8002/docs
2. Front-end (Next.js 14)
cd frontend
npm ci
Update frontend/.env.local to define NEXT_PUBLIC_API_URL=http://127.0.0.1:8002/api/v1 and BACKEND_INTERNAL_URL=http://127.0.0.1:8002/api/v1
npm run dev
App: http://localhost:3000. Test mobile number: 9876543210. On-screen test OTP display available.
Testing
# Back-end
cd backend
.venv/bin/python -m compileall -q app tests
.venv/bin/python -m pytest -v
# Front-end
cd frontend
./node_modules/.bin/tsc --noEmit
npm run lint
npm run build
Information
Document	Content
docs/REQUIREMENTS.md	Stabilised P0/P1/P2 requirements, area functionalities and quantifiable acceptance criteria.
docs/ARCHITECTURE.md	Code folder layout. 4-area system. Authorisation process. WebSocket alerts.
docs/DATABASE.md	List of ORMs. 4-area entity relationship design. Minor currency unit. Alembic database migration logs.
docs/API.md	REST and WebSocket API definition.
docs/AI_ENGINE.md	Unified AI design. Explainability. Confidence. Gemini constraints.
docs/UI_UX.md	Nova visual language. 4-area user experience. Accessibility. UI components.
docs/SECURITY.md	4-area access control. Parent-minor association. Role-based access control. Data privacy.
docs/PROJECT_STATUS.md	Confirmed progress against all project elements.
docs/TASKS.md	Dependency map. Prioritised task list (T0.1-T7.x).
docs/CHANGELOG.md	Ordered log of confirmed modifications.
License & Open Source
License
MIT License.
Front-end Tools
Developed using Next.js, React, Tailwind CSS, shadcn/ui (@base-ui/react), Lucide Icons, Recharts, Sonner and CMDK.
Back-end & AI Tools
Developed using FastAPI, SQLAlchemy, Alembic, Pydantic, scikit-learn and pandas.
Brand Logo
Custom SVG logo defined in backend/svg_logo.svg and frontend/src/components/ui/brand-logo.tsx.
