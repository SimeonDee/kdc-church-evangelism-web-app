<div align="center">

# KDC Evangelism Portal

**A full-stack church evangelism data collection and management web app.**

Built with React + Supabase, deployed on Vercel.

[![MIT License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Node.js](https://img.shields.io/badge/Node.js-%3E%3D18-green.svg)](https://nodejs.org/)
[![React](https://img.shields.io/badge/React-18-61DAFB.svg)](https://react.dev/)
[![Supabase](https://img.shields.io/badge/Supabase-PostgreSQL-3ECF8E.svg)](https://supabase.com/)
[![Deploy with Vercel](https://img.shields.io/badge/Deploy-Vercel-black.svg)](https://vercel.com/)

</div>

---

## Overview

The **KDC Evangelism Portal** is a web application built for **Kingdom Dominion Church (KDC) — Love Embassy** to digitize evangelism outreach tracking. Members submit convert/invitee records via a mobile-friendly form, while admins manage data through a powerful dashboard with analytics, DOCX export, and offline support.

### Key Features

- **Convert Data Entry** — Individual or bulk submission (CSV upload supported)
- **Admin Dashboard** — Full CRUD with search, offline-first caching, and context menus
- **Visual Analytics** — 5 interactive chart types (gender, location, occupation, ministry, response level)
- **User Management** — Role-based access (admin/member) with two-step admin removal
- **DOCX Export** — Download filtered reports as formatted Word documents
- **Offline-First** — IndexedDB caching ensures the dashboard works without internet
- **Audit Trail** — Every data change is logged for accountability
- **Security** — Row-Level Security, JWT auth, input validation, duplicate prevention

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React 18, Vite 5, Tailwind CSS 3.4 |
| Routing | React Router v6 |
| Charts | Recharts |
| Backend | Supabase (PostgreSQL + Auth) |
| Serverless API | Vercel Functions |
| Offline Cache | IndexedDB (via `idb`) |
| Document Export | `docx` + `file-saver` |

## Quick Start

### Prerequisites

- **Node.js** >= 18.0.0
- A [Supabase](https://supabase.com) project
- A [Vercel](https://vercel.com) account (for deployment)

### Installation

```bash
git clone https://github.com/<your-username>/kdc-church-evangelism-web-app.git
cd kdc-church-evangelism-web-app/kdc-evangelism-form
npm install
```

### Environment Setup

Copy `.env.example` to `.env` and fill in your Supabase credentials:

```env
VITE_SUPABASE_URL=https://your-project.supabase.co
VITE_SUPABASE_PUBLISHABLE_DEFAULT_KEY=your_anon_key
SUPABASE_SERVICE_ROLE_KEY=your_service_role_key   # Server-only, never expose to client
```

### Database Setup

1. Open your Supabase project → **SQL Editor**
2. Paste and run the contents of [`supabase/schema.sql`](kdc-evangelism-form/supabase/schema.sql)
3. Create the first admin user — see [detailed instructions](DOCS/docs.md#35-creating-the-first-admin)

### Run Locally

```bash
npm run dev
```

Open [http://localhost:5173](http://localhost:5173).

## Project Structure

```
kdc-evangelism-form/
├── api/admin-users.js        # Vercel serverless function (privileged operations)
├── public/kdc_logo.png       # Church logo
├── src/
│   ├── components/           # Reusable UI components (modals, forms, toast, etc.)
│   ├── contexts/             # Auth context (user, profile, role)
│   ├── layouts/              # Admin sidebar layout
│   ├── pages/                # Login, MemberForm, admin/ (Dashboard, Analytics, MembersConfig)
│   └── utils/                # Supabase client, IndexedDB, DOCX export, form constants
├── supabase/schema.sql       # Complete database schema with RLS + audit triggers
├── .env.example              # Environment variable template
├── vercel.json               # Vercel deployment config
└── package.json
```

## Deployment

### Vercel (Recommended)

1. Push to GitHub
2. Import in [Vercel](https://vercel.com) → Set root directory to `kdc-evangelism-form`
3. Framework preset: **Vite**
4. Add environment variables in Vercel dashboard
5. Deploy

See the [full deployment guide](DOCS/docs.md#4-deployment) for detailed steps.

## Documentation

For comprehensive technical documentation including architecture details, API reference, database schema, security model, component reference, and troubleshooting, see:

**[Full Documentation →](DOCS/docs.md)**

## Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature`
3. Commit your changes: `git commit -m "feat: add your feature"`
4. Push and open a Pull Request

See the [contributing guide](DOCS/docs.md#12-contributing) for code style and conventions.

## License

This project is licensed under the [MIT License](LICENSE).

Copyright (c) 2026 Adeyemi Adedoyin Simeon
