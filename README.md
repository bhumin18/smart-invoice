# Smart Invoice + GST Tool

A full-stack invoicing and GST management application for Indian freelancers and small businesses. The project demonstrates invoice workflows, tax-aware calculations, PDF generation, reporting, role-based access, and a client-facing invoice portal.

> **Development demonstration:** This repository is prepared as a portfolio and local development example. It is not production-ready. The current dependency audit reports unresolved security advisories; review and address them before any production deployment. Never use the included demo credentials or placeholder secrets in a shared or public environment.

![Smart Invoice dashboard](docs/images/dashboard.png)

## Screenshots

| Dashboard | Invoice list |
|---|---|
| ![Dashboard](docs/images/dashboard.png) | ![Invoice list](docs/images/invoice-list.png) |

| Invoice editor | Payment tracking |
|---|---|
| ![Invoice editor](docs/images/invoice-form.png) | ![Payment tracking](docs/images/invoice-payment-tracking.png) |

| Invoice PDF | GST reports |
|---|---|
| ![Invoice PDF](docs/images/invoice-pdf-preview.png) | ![GST report, recurring invoices, and reminders](docs/images/reports-recurring-reminders.png) |

More screens: [client portal](docs/images/client-portal.png), [company settings](docs/images/company-settings.png), and [users and permissions](docs/images/users-admin.png).

Screenshots use sample/demo data. Replace it with non-sensitive demo data before capturing new images or sharing a live instance.

## Features

- Create and manage invoices with intrastate CGST/SGST or interstate IGST calculations.
- Preview and download invoice PDFs; record payments and download receipt PDFs.
- Manage clients, products/services, estimates, expenses, and recurring invoice profiles.
- Track invoice status, audit history, payment reminders, and client portal messages/payment proof.
- Generate GST reports and export data to Excel/JSON; create and restore backups.
- Configure company details, logo, signature, invoice numbering, and user permissions.
- Expose API documentation at `/api/docs` and OpenAPI JSON at `/api/docs/openapi.json`.

Email, scheduled reminders, S3-compatible storage, and public client links require configuration. PostgreSQL, MySQL, and MongoDB are not active database adapters; the current application uses SQLite.

## Technology

- **Frontend:** React 19, TypeScript, TanStack Router/Start and Query, Vite, Tailwind CSS, Radix UI.
- **Backend:** Python, Flask, SQLite (`sqlite3`), Flask-CORS.
- **Documents and reports:** ReportLab, Pandas, OpenPyXL.
- **Other:** YAML configuration, optional APScheduler, Docker Compose, pytest, Playwright.

## Run locally

Prerequisites: Python 3.10+ and Node.js 22.12+ with npm. The locked TanStack Start dependencies require Node 22.12 or newer.

### 1. Start the API

```powershell
cd backend
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python app.py
```

The API starts at `http://localhost:5000`; check `http://localhost:5000/api/health`. On first start, the backend creates its SQLite database and tables under `backend/database/` and seeds the configured admin account.

The local development login defaults to `admin` / `admin123`. These are public development defaults; change them before using any shared or deployed instance. For configuration, copy `backend/.env.example` as a reference and set variables in your shell or hosting environment. The backend does not automatically load a `.env` file.

### 2. Start the web app

In another PowerShell window, from the repository root:

```powershell
cd frontend/gst-gem-main
Copy-Item .env.example .env
npm ci
npm run dev
```

Open the local URL printed by Vite (normally `http://localhost:5173`). `.env.example` points the frontend at `http://localhost:5000/api`; change `VITE_API_BASE` if the API uses another address. Vite reads the frontend `.env` file automatically.

### Demo data

To populate the local database with the included sample company, clients, products, invoices, estimate, expenses, and recurring profile, stop the backend and run this from the repository root:

```powershell
python backend/scripts/seed_demo.py --reset
```

`--reset` replaces the local demo database. Do not use it against data you need to keep.

## Docker

```powershell
docker compose up --build
```

The frontend is served at `http://localhost:3000` and the API at `http://localhost:5000`. The compose file contains placeholder development secrets; replace them before exposing this setup beyond a private local machine.

## Tests and build

```powershell
python -m pytest backend/tests
cd frontend/gst-gem-main
npm run typecheck
npm run lint
npm run build
```

The browser end-to-end suite is `npm run test:e2e` and requires Playwright Chromium. See [Deployment Guide](docs/DEPLOYMENT.md) for hosting notes.

## Repository layout

```text
backend/                  Flask API, SQLite models, services, and tests
frontend/gst-gem-main/    React/TypeScript application
docs/images/              Portfolio screenshots
docs/DEPLOYMENT.md        Deployment configuration notes
docker-compose.yml        Local container setup
```

## Security and deployment notes

- Never use the default admin password or placeholder `SECRET_KEY` in a shared deployment.
- Keep real `.env` files, database files, uploads, generated output, and backups out of Git.
- Email and production CORS settings require explicit configuration.
- SQLite is the active adapter. The SQLAlchemy adapter is a migration scaffold; other database engine settings are not currently supported by the application.

## License

See [LICENSE](LICENSE).
