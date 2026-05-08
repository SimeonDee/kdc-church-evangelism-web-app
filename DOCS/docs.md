# KDC Evangelism Portal — Technical Documentation

> **Version:** 1.0.0  
> **Last Updated:** May 2026  
> **License:** MIT  
> **Author:** Adeyemi Adedoyin Simeon

---

## Table of Contents

- [1. Overview](#1-overview)
- [2. Architecture](#2-architecture)
  - [2.1 High-Level Architecture](#21-high-level-architecture)
  - [2.2 Tech Stack](#22-tech-stack)
  - [2.3 Project Structure](#23-project-structure)
- [3. Getting Started](#3-getting-started)
  - [3.1 Prerequisites](#31-prerequisites)
  - [3.2 Installation](#32-installation)
  - [3.3 Environment Variables](#33-environment-variables)
  - [3.4 Database Setup](#34-database-setup)
  - [3.5 Creating the First Admin](#35-creating-the-first-admin)
  - [3.6 Running Locally](#36-running-locally)
- [4. Deployment](#4-deployment)
  - [4.1 Vercel (Recommended)](#41-vercel-recommended)
  - [4.2 Vercel CLI](#42-vercel-cli)
  - [4.3 Environment Variables on Vercel](#43-environment-variables-on-vercel)
- [5. Authentication & Authorization](#5-authentication--authorization)
  - [5.1 Authentication Flow](#51-authentication-flow)
  - [5.2 Role-Based Access Control](#52-role-based-access-control)
  - [5.3 Route Protection](#53-route-protection)
- [6. Database Schema](#6-database-schema)
  - [6.1 Tables](#61-tables)
  - [6.2 Row-Level Security (RLS)](#62-row-level-security-rls)
  - [6.3 Audit Trail](#63-audit-trail)
  - [6.4 Duplicate Prevention](#64-duplicate-prevention)
- [7. Application Features](#7-application-features)
  - [7.1 Member Form (Data Entry)](#71-member-form-data-entry)
  - [7.2 Admin Dashboard](#72-admin-dashboard)
  - [7.3 Analytics](#73-analytics)
  - [7.4 Member Management](#74-member-management)
  - [7.5 DOCX Export](#75-docx-export)
  - [7.6 Offline Support](#76-offline-support)
- [8. API Reference](#8-api-reference)
  - [8.1 Serverless Function: `/api/admin-users`](#81-serverless-function-apiadmin-users)
  - [8.2 Supabase Client Functions](#82-supabase-client-functions)
- [9. Components Reference](#9-components-reference)
- [10. Data Constants](#10-data-constants)
- [11. Security](#11-security)
- [12. Contributing](#12-contributing)
- [13. Troubleshooting](#13-troubleshooting)
- [14. License](#14-license)

---

## 1. Overview

The **KDC Evangelism Portal** is a full-stack web application built for **Kingdom Dominion Church (KDC) — Love Embassy** to digitize and streamline evangelism outreach tracking. It replaces manual record-keeping with a responsive, offline-capable form and a powerful admin dashboard.

### Key Capabilities

- **Convert/Invitee Data Entry** — Members submit records of people reached during evangelism outreach, individually or in bulk via CSV upload.
- **Admin Dashboard** — View, search, edit, and delete all convert records with an offline-first data table.
- **Visual Analytics** — Interactive charts breaking down converts by gender, location, occupation, ministry, and response level.
- **User Management** — Admins create/delete user accounts with role-based access (admin vs. member).
- **DOCX Report Export** — Download filtered convert data as formatted Word documents.
- **Offline-First Architecture** — IndexedDB caching ensures the admin dashboard works without an internet connection.
- **Audit Trail** — Every insert, update, and delete on convert records is logged for accountability.

---

## 2. Architecture

### 2.1 High-Level Architecture

```
┌──────────────────────────────────────────────────────────────┐
│                        Client (Browser)                      │
│  ┌──────────┐  ┌──────────┐  ┌───────────┐  ┌────────────┐  │
│  │  React   │  │ Tailwind │  │  React    │  │  Recharts  │  │
│  │  18 SPA  │  │   CSS    │  │  Router   │  │  Charts    │  │
│  └────┬─────┘  └──────────┘  └───────────┘  └────────────┘  │
│       │                                                      │
│  ┌────┴──────────────────────────────────────────────────┐   │
│  │              IndexedDB (Offline Cache)                 │   │
│  └───────────────────────────────────────────────────────┘   │
└──────────────┬───────────────────────────────┬───────────────┘
               │                               │
               ▼                               ▼
┌──────────────────────┐         ┌──────────────────────────┐
│   Supabase Backend   │         │   Vercel Serverless API  │
│  ┌────────────────┐  │         │  ┌────────────────────┐  │
│  │  PostgreSQL    │  │         │  │  /api/admin-users  │  │
│  │  (RLS + Audit) │  │         │  │  (Service Role)    │  │
│  ├────────────────┤  │         │  └────────────────────┘  │
│  │  Auth (GoTrue) │  │         └──────────────────────────┘
│  │  (JWT-based)   │  │
│  └────────────────┘  │
└──────────────────────┘
```

### 2.2 Tech Stack

| Layer | Technology | Purpose |
|---|---|---|
| **Frontend** | React 18, Vite 5 | UI framework and build tooling |
| **Styling** | Tailwind CSS 3.4 | Utility-first CSS framework |
| **Routing** | React Router v6 | Client-side SPA routing |
| **Charts** | Recharts 2.12 | Data visualization (pie, bar, donut) |
| **Backend** | Supabase (PostgreSQL) | Database, authentication, RLS |
| **Serverless** | Vercel Functions | Privileged admin operations |
| **Offline Cache** | IndexedDB (via `idb`) | Client-side data persistence |
| **Document Export** | `docx` + `file-saver` | DOCX report generation |
| **Deployment** | Vercel | Hosting, CI/CD, serverless functions |

### 2.3 Project Structure

```
kdc-evangelism-form/
├── api/
│   └── admin-users.js            # Vercel serverless function (service role key)
├── public/
│   └── kdc_logo.png              # Church logo used in UI and DOCX exports
├── src/
│   ├── App.jsx                   # Root component with routing
│   ├── main.jsx                  # React entry point
│   ├── index.css                 # Global styles, Tailwind directives
│   ├── components/
│   │   ├── AddConvertModal.jsx   # Multi-form + CSV bulk add modal
│   │   ├── ContextMenu.jsx       # Right-click/long-press context menu
│   │   ├── ConvertFormFields.jsx # Reusable convert form fields
│   │   ├── DeleteConfirmModal.jsx# Generic confirmation dialog
│   │   ├── DownloadModal.jsx     # DOCX export with date/ministry filters
│   │   ├── EditConvertModal.jsx  # Single convert edit modal
│   │   ├── Toast.jsx             # Toast notification system
│   │   └── TypingTitle.jsx       # Typewriter animation component
│   ├── contexts/
│   │   └── AuthContext.jsx       # Auth state provider (user, profile, role)
│   ├── layouts/
│   │   └── AdminLayout.jsx       # Admin sidebar shell with responsive nav
│   ├── pages/
│   │   ├── Login.jsx             # Phone + password login with Bible quotes
│   │   ├── MemberForm.jsx        # Member-facing data entry form
│   │   └── admin/
│   │       ├── Dashboard.jsx     # Admin data table with CRUD + offline cache
│   │       ├── Analytics.jsx     # Charts dashboard (5 chart types)
│   │       └── MembersConfig.jsx # User account management
│   └── utils/
│       ├── adminApi.js           # Client wrapper for serverless API
│       ├── docxExport.js         # DOCX report generator
│       ├── formConstants.js      # Form options, validation, CSV parsing
│       ├── indexedDB.js          # IndexedDB cache operations
│       └── supabase.js           # Supabase client + all DB operations
├── supabase/
│   └── schema.sql                # Complete database schema with RLS + audit
├── .env.example                  # Environment variable template
├── package.json
├── vite.config.js
├── tailwind.config.js
├── postcss.config.js
└── vercel.json                   # Vercel deployment configuration
```

---

## 3. Getting Started

### 3.1 Prerequisites

- **Node.js** >= 18.0.0
- **npm** (comes with Node.js)
- A **Supabase** project ([supabase.com](https://supabase.com))
- A **Vercel** account for deployment ([vercel.com](https://vercel.com)) — optional for local development

### 3.2 Installation

```bash
# Clone the repository
git clone https://github.com/<your-username>/kdc-church-evangelism-web-app.git
cd kdc-church-evangelism-web-app/kdc-evangelism-form

# Install dependencies
npm install
```

### 3.3 Environment Variables

Create a `.env` file in the `kdc-evangelism-form/` directory based on `.env.example`:

```env
# Supabase (public — safe to expose in client-side code)
VITE_SUPABASE_URL=https://your-project.supabase.co
VITE_SUPABASE_PUBLISHABLE_DEFAULT_KEY=your_anon_key_here

# Supabase Service Role Key (server-only — NEVER prefix with VITE_)
# Required only for the Vercel serverless function
SUPABASE_SERVICE_ROLE_KEY=your_service_role_key_here
```

| Variable | Scope | Where to Find |
|---|---|---|
| `VITE_SUPABASE_URL` | Client | Supabase Dashboard → Settings → API → Project URL |
| `VITE_SUPABASE_PUBLISHABLE_DEFAULT_KEY` | Client | Supabase Dashboard → Settings → API → `anon` public key |
| `SUPABASE_SERVICE_ROLE_KEY` | Server only | Supabase Dashboard → Settings → API → `service_role` key |

> **Security Note:** The `SUPABASE_SERVICE_ROLE_KEY` bypasses Row-Level Security. It must **never** be prefixed with `VITE_` and must **never** be exposed to the browser. It is only used in the `/api/admin-users` serverless function.

### 3.4 Database Setup

1. Open your Supabase project dashboard
2. Navigate to **SQL Editor** → **New Query**
3. Paste the entire contents of [`supabase/schema.sql`](../kdc-evangelism-form/supabase/schema.sql)
4. Click **Run**
5. Verify that the following were created:
   - Tables: `profiles`, `converts`, `converts_audit_log`, `pending_admin_actions`
   - Function: `is_admin()`
   - Trigger: `converts_audit_trigger`
   - RLS policies on all tables

### 3.5 Creating the First Admin

Admin accounts cannot be created through the application UI without an existing admin. The first admin must be created manually:

**Step A — Create the Auth User:**

1. Go to **Authentication** → **Users** → **Add User**
2. Set:
   - **Email:** `08012345678@kdc.app` (use the 11-digit phone number as prefix)
   - **Password:** A strong password (minimum 8 characters)
3. Copy the generated **UUID**

**Step B — Insert the Profile Row:**

```sql
INSERT INTO profiles (id, full_name, phone_number, role)
VALUES (
  'paste-uuid-here',
  'Admin Full Name',
  '08012345678',
  'admin'
);
```

The admin can now log in with:
- **Phone:** `08012345678`
- **Password:** (the password set above)

### 3.6 Running Locally

```bash
# Start the development server
npm run dev
```

The app will be available at `http://localhost:5173`.

> **Note:** The `/api/admin-users` serverless function only works when deployed to Vercel. For local development of admin operations, use `vercel dev` instead.

---

## 4. Deployment

### 4.1 Vercel (Recommended)

1. Push the repository to GitHub
2. Go to [vercel.com](https://vercel.com) → **New Project** → Import the repository
3. Set the **Root Directory** to `kdc-evangelism-form`
4. Framework Preset: **Vite**
5. Add environment variables (see [Section 4.3](#43-environment-variables-on-vercel))
6. Click **Deploy**

### 4.2 Vercel CLI

```bash
npm install -g vercel
vercel login
cd kdc-evangelism-form
vercel --prod
```

### 4.3 Environment Variables on Vercel

Add these in the Vercel dashboard under **Settings → Environment Variables**:

| Variable | Value |
|---|---|
| `VITE_SUPABASE_URL` | Your Supabase project URL |
| `VITE_SUPABASE_PUBLISHABLE_DEFAULT_KEY` | Your Supabase anon key |
| `SUPABASE_SERVICE_ROLE_KEY` | Your Supabase service role key |

---

## 5. Authentication & Authorization

### 5.1 Authentication Flow

The app uses **Supabase Auth** with a phone-to-email mapping strategy:

```
User enters phone: 08012345678
        ↓
App converts to email: 08012345678@kdc.app
        ↓
Supabase signInWithPassword({ email, password })
        ↓
JWT returned → stored in session
        ↓
Profile fetched from `profiles` table
        ↓
Role determined → route redirected
```

This approach allows phone-based login using Supabase's email/password auth without requiring SMS verification setup.

### 5.2 Role-Based Access Control

| Role | Permissions |
|---|---|
| **admin** | Full CRUD on all converts, view analytics, manage users, export DOCX, access audit log |
| **member** | Submit new convert records only (own records) |

Roles are enforced at three levels:
1. **Client-side** — React Router guards (`ProtectedRoute`)
2. **Database** — Supabase Row-Level Security (RLS) policies
3. **Server-side** — Vercel serverless function validates admin role via JWT

### 5.3 Route Protection

| Route | Access | Component |
|---|---|---|
| `/login` | Public | `Login` |
| `/form` | Authenticated (any role) | `MemberForm` |
| `/admin/dashboard` | Admin only | `Dashboard` |
| `/admin/analytics` | Admin only | `Analytics` |
| `/admin/members` | Admin only | `MembersConfig` |

---

## 6. Database Schema

### 6.1 Tables

#### `profiles`

Stores user account information. Linked 1:1 to Supabase Auth users.

| Column | Type | Constraints |
|---|---|---|
| `id` | UUID (PK) | References `auth.users(id)` ON DELETE CASCADE |
| `full_name` | TEXT | NOT NULL |
| `phone_number` | TEXT | UNIQUE, NOT NULL, must match `^\d{11}$` |
| `role` | TEXT | NOT NULL, must be `'admin'` or `'member'` |
| `ministry_department` | TEXT | Nullable, optional |
| `created_at` | TIMESTAMPTZ | Defaults to `NOW()` |

#### `converts`

Stores evangelism outreach records.

| Column | Type | Constraints |
|---|---|---|
| `id` | UUID (PK) | Auto-generated |
| `full_name` | TEXT | NOT NULL |
| `gender` | TEXT | `'Male'` or `'Female'` |
| `phone_calling` | TEXT | Nullable, must match `^\d{11}$` |
| `phone_whatsapp` | TEXT | Nullable, must match `^\d{11}$` |
| `date_reached` | DATE | NOT NULL, must be ≤ current date |
| `location_address` | TEXT | NOT NULL, from predefined list |
| `salvation_status` | TEXT | `'Saved Believer'` or `'Yet to be Saved'` |
| `occupation` | TEXT | From predefined list of 10 occupations |
| `level_of_response` | TEXT | `'High'`, `'Middle'`, or `'Low'` |
| `visited_kdc` | TEXT | `'YES'` or `'NO'` |
| `remark` | TEXT | Nullable, free-text |
| `minister_name` | TEXT | Name of the person who submitted the form |
| `submitted_by` | UUID | References `profiles(id)` |
| `created_at` | TIMESTAMPTZ | Defaults to `NOW()` |

#### `converts_audit_log`

Immutable audit trail for all changes to the `converts` table.

| Column | Type | Description |
|---|---|---|
| `id` | UUID (PK) | Auto-generated |
| `convert_id` | UUID | The affected convert record |
| `action` | TEXT | `'INSERT'`, `'UPDATE'`, or `'DELETE'` |
| `changed_by` | UUID | The user who made the change |
| `old_data` | JSONB | Previous state (NULL for inserts) |
| `new_data` | JSONB | New state (NULL for deletes) |
| `changed_at` | TIMESTAMPTZ | Timestamp of the change |

#### `pending_admin_actions`

Tracks the two-step admin removal workflow.

| Column | Type | Description |
|---|---|---|
| `id` | UUID (PK) | Auto-generated |
| `action_type` | TEXT | Defaults to `'remove_admin'` |
| `target_user_id` | UUID | The admin to be removed |
| `initiated_by` | UUID | The admin who started the removal |
| `confirmed_by` | UUID | The admin who confirmed (must differ from initiator) |
| `status` | TEXT | `'pending'`, `'completed'`, or `'cancelled'` |
| `created_at` | TIMESTAMPTZ | Timestamp |

### 6.2 Row-Level Security (RLS)

All tables have RLS enabled. Key policies:

**`profiles`:**
- Users can read their own profile
- Admins can read and update all profiles

**`converts`:**
- Authenticated users can insert (with `submitted_by = auth.uid()` enforced)
- Members can SELECT only their own submitted records
- Admins can SELECT, UPDATE, and DELETE all records

**`converts_audit_log`:**
- Read-only for admins (writes happen via database trigger only)

### 6.3 Audit Trail

A PostgreSQL trigger (`converts_audit_trigger`) fires after every INSERT, UPDATE, or DELETE on the `converts` table. It records the action, the user who performed it, and the before/after state as JSONB — providing a complete, immutable change history.

### 6.4 Duplicate Prevention

Partial unique indexes prevent the same phone number from being recorded on the same date:

```sql
CREATE UNIQUE INDEX converts_no_dup_calling
  ON converts (phone_calling, date_reached)
  WHERE phone_calling IS NOT NULL;

CREATE UNIQUE INDEX converts_no_dup_whatsapp
  ON converts (phone_whatsapp, date_reached)
  WHERE phone_whatsapp IS NOT NULL;
```

---

## 7. Application Features

### 7.1 Member Form (Data Entry)

The member-facing form (`/form`) allows users to submit evangelism convert records.

**Features:**
- **Multi-form entry** — Add multiple forms simultaneously and submit as a batch
- **CSV bulk upload** — Import records from a CSV file for mass data entry
- **Form validation** — All required fields validated before submission; 11-digit phone format enforced
- **Auto-populated fields** — Minister name is derived from the logged-in user's profile
- **Long-press / right-click** — Clear or delete individual forms from the batch
- **Success feedback** — Banner confirmation after successful submission

**Convert Record Fields:**
| Field | Type | Required | Notes |
|---|---|---|---|
| Full Name | Text | Yes | |
| Gender | Radio (Male/Female) | Yes | |
| Phone Number | Text (11 digits) | Yes | Type: Calling or WhatsApp |
| Date Reached | Date | Yes | Cannot be in the future |
| Location Address | Dropdown | Yes | 13 predefined areas + "Other" option |
| Salvation Status | Dropdown | Yes | Saved Believer / Yet to be Saved |
| Occupation | Dropdown | Yes | 10 predefined options |
| Level of Response | Dropdown | Yes | High / Middle / Low |
| Visited KDC | Dropdown | Yes | YES / NO |
| Remark | Textarea | No | Free-text notes |

### 7.2 Admin Dashboard

The admin dashboard (`/admin/dashboard`) provides a comprehensive data management interface.

**Features:**
- **Stat cards** — Today's converts count, total records count
- **Search** — Filter records by name, phone number, or location
- **12-column data table** — All convert fields displayed in a scrollable table
- **CRUD operations** — Add, edit, and delete records via modals
- **Context menu** — Right-click (desktop) or long-press (mobile) for quick actions
- **Color-coded badges** — Visual indicators for salvation status and response level
- **Offline-first** — Displays cached data immediately, syncs fresh data in background
- **Last sync timestamp** — Shows when data was last refreshed from the server

### 7.3 Analytics

The analytics page (`/admin/analytics`) provides visual insights via 5 chart types:

1. **Gender Distribution** — Donut chart showing Male/Female ratio
2. **Level of Response by Gender** — Grouped bar chart
3. **Converts by Location** — Pie chart breakdown by area
4. **Converts by Occupation** — Pie chart breakdown by occupation
5. **Converts by Ministry Department** — Horizontal bar chart

**Filters:** Toggle between "All Time" and "Last 30 Days" views.

### 7.4 Member Management

The members config page (`/admin/members`) allows admins to manage user accounts.

**Features:**
- **Create users** — Add members or admins with phone, password, role, and ministry department
- **Edit users** — Modify name, role, and ministry department (phone is read-only)
- **Delete members** — Instant removal via serverless API
- **Remove admins** — Two-step confirmation requiring a *different* admin to approve
- **Member stats** — Each row shows the user's convert submission counts (monthly and total)
- **Ministry filter** — Filter the member list by ministry department

### 7.5 DOCX Export

Admins can export convert records as formatted Word documents.

**Features:**
- Date range filter (from/to)
- Optional ministry department filter
- Live record count preview before download
- Landscape-oriented document with KDC branding
- 12-column formatted table matching the dashboard layout
- Filename format: `KDC_Converts_{fromDate}_to_{toDate}.docx`

### 7.6 Offline Support

The application implements an offline-first pattern for the admin dashboard:

```
Page Load
    ↓
Show cached IndexedDB data immediately
    ↓
Fetch fresh data from Supabase in background
    ↓
┌─ Success → Update UI + Update cache + Update lastSync
└─ Failure → Keep showing cached data + Show warning
```

**IndexedDB Schema:**
- **Store:** `converts` — Keyed by `id`, indexed on `date_reached`, `full_name`, `created_at`
- **Store:** `meta` — Key-value store for metadata (e.g., `lastSync` timestamp)

Cache operations are non-blocking and fail silently — errors are logged to `console.warn` but never interrupt the user experience.

---

## 8. API Reference

### 8.1 Serverless Function: `/api/admin-users`

A Vercel serverless function that performs privileged user management operations using the Supabase service role key.

**Base URL:** `POST /api/admin-users`

**Headers:**
```
Authorization: Bearer <jwt_access_token>
Content-Type: application/json
```

**Authentication:** The caller must be an authenticated admin. The function:
1. Extracts the Bearer token
2. Calls `supabase.auth.getUser(token)` to verify
3. Checks the caller's `profiles.role === 'admin'`

#### Actions

**`create` — Create a new user**

```json
{
  "action": "create",
  "phone": "08012345678",
  "password": "securepassword",
  "fullName": "John Doe",
  "role": "member",
  "ministryDepartment": "Follow up and Retention ministry"
}
```

Validations:
- Phone must be exactly 11 digits
- Password must be at least 8 characters
- Role must be `'admin'` or `'member'`

The function creates a Supabase Auth user (email: `{phone}@kdc.app`) and a `profiles` row. If the profile insert fails, the auth user is rolled back.

**`delete` — Delete a user**

```json
{
  "action": "delete",
  "userId": "uuid-of-user-to-delete"
}
```

Deletes the profile row and the Supabase Auth user. Self-deletion is blocked.

**`downgrade` — Downgrade an admin to member**

```json
{
  "action": "downgrade",
  "userId": "uuid-of-admin-to-downgrade"
}
```

Updates the user's role from `'admin'` to `'member'`. Self-downgrade is blocked.

**Response Format:**

```json
// Success
{ "success": true, "user": { ... }, "profile": { ... } }

// Error
{ "error": "Error message description" }
```

### 8.2 Supabase Client Functions

All functions are exported from `src/utils/supabase.js`:

| Function | Description | Returns |
|---|---|---|
| `signInWithPhone(phone, password)` | Sign in with phone number | Auth session data |
| `signOut()` | Sign out the current user | — |
| `fetchProfile(userId)` | Fetch a single profile by ID | Profile object |
| `fetchConverts()` | Fetch all converts (ordered by `created_at` desc) | Array of converts |
| `insertConvert(payload)` | Insert a single convert record | Created record |
| `insertConverts(payloads)` | Batch insert multiple convert records | Array of created records |
| `updateConvert(id, payload)` | Update a convert record by ID | Updated record |
| `deleteConvert(id)` | Delete a convert record by ID | — |
| `fetchProfiles()` | Fetch all profiles (ordered by role) | Array of profiles |
| `fetchPendingActions()` | Fetch pending admin removal actions | Array with joined profiles |
| `initiateAdminRemoval(targetId)` | Start two-step admin removal | Pending action record |
| `confirmAdminRemoval(actionId)` | Confirm admin removal (different admin) | Completed action |
| `cancelPendingAction(actionId)` | Cancel a pending admin removal | — |

---

## 9. Components Reference

| Component | File | Description |
|---|---|---|
| `AddConvertModal` | `components/AddConvertModal.jsx` | Full-screen modal for batch adding converts with CSV upload support |
| `ContextMenu` | `components/ContextMenu.jsx` | Floating context menu for Edit/Delete actions on records |
| `ConvertFormFields` | `components/ConvertFormFields.jsx` | Reusable form fields for convert data entry |
| `DeleteConfirmModal` | `components/DeleteConfirmModal.jsx` | Generic confirmation dialog for destructive actions |
| `DownloadModal` | `components/DownloadModal.jsx` | DOCX export modal with date range and ministry filters |
| `EditConvertModal` | `components/EditConvertModal.jsx` | Modal for editing a single existing convert record |
| `Toast` / `ToastProvider` | `components/Toast.jsx` | Toast notification system with success/error/info/warning types |
| `TypingTitle` | `components/TypingTitle.jsx` | Typewriter animation cycling through role titles |

---

## 10. Data Constants

All form dropdown options are centralized in `src/utils/formConstants.js`:

**Locations (13 areas):**
40 Rooms Area, Arab suit/Health tech Area, Atari/Abuja gate Area, Church Area, Mini campus Area, Obanimomo/Hallelujah Area, Omo_owo Area, Orita_merin Area, PS Area, Saint Claire Area, Secretariat Area, Tipper Garage Area, Thomade Area

**Ministry Departments (7):**
Discipleship and Empowerment, Follow up and Retention, Street Evangelism and Outreach, Intercessory and Mobilization, Media and Technical, Welfare and Helps, Worship and Music

**Occupations (10):**
Student, Lecturer, Navy Personnel/Navy Student, Corp Member, Business Owner, Skilled Worker, Market Trader, Agricultural Farmer, Professional Worker, Civil Servant

**Other Constants:**
- Salvation Statuses: Saved Believer, Yet to be Saved
- Response Levels: High, Middle, Low
- KDC Visited: YES, NO
- Phone Types: Calling, WhatsApp
- Genders: Male, Female

---

## 11. Security

The application implements multiple layers of security:

| Layer | Mechanism |
|---|---|
| **Authentication** | Supabase Auth (JWT-based, session tokens) |
| **Authorization** | Role-based access at route, database, and API levels |
| **Row-Level Security** | PostgreSQL RLS policies on all tables |
| **Ownership enforcement** | `submitted_by = auth.uid()` enforced on insert |
| **Service role isolation** | Service role key is server-side only (Vercel function) |
| **Input validation** | 11-digit phone format, future-date prevention, enum constraints |
| **Duplicate prevention** | Partial unique indexes on phone + date combinations |
| **Audit logging** | Immutable trigger-based change log |
| **Two-admin confirmation** | Admin removal requires approval from a different admin |
| **Self-action prevention** | Admins cannot delete/downgrade themselves |
| **CORS** | Configured on the serverless function |
| **Rollback on failure** | Auth user creation is rolled back if profile insert fails |

### Environment Variable Safety

- `VITE_`-prefixed variables are bundled into client code — only use for public keys
- `SUPABASE_SERVICE_ROLE_KEY` is **never** prefixed with `VITE_` and is only accessible server-side
- The `.env` file is gitignored and must never be committed

---

## 12. Contributing

### Development Workflow

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature`
3. Make your changes
4. Test locally with `npm run dev`
5. Commit with descriptive messages: `git commit -m "feat: add export filter"`
6. Push and open a Pull Request

### Code Style

- **React**: Functional components with hooks
- **State management**: React Context (AuthContext) + component-level state
- **Styling**: Tailwind CSS utility classes
- **File naming**: PascalCase for components, camelCase for utilities
- **Imports**: Absolute paths from `src/`

### Adding New Form Fields

1. Add the constant to `src/utils/formConstants.js`
2. Update `EMPTY_FORM()` with the new field's default value
3. Update `isFormValid()` if the field is required
4. Update `buildConvertPayload()` to map the field to the database column
5. Add the field to `ConvertFormFields.jsx`
6. Update `parseCSVToForms()` if CSV import should support the field
7. Add the database column via Supabase SQL migration
8. Update DOCX export in `docxExport.js` if the field should appear in reports

---

## 13. Troubleshooting

### Common Issues

| Issue | Cause | Solution |
|---|---|---|
| "Missing Supabase environment variables" on startup | `.env` file missing or incomplete | Copy `.env.example` to `.env` and fill in values |
| Login fails with "Invalid login credentials" | Phone/password mismatch or user not created | Verify the user exists in Supabase Auth and has a matching `profiles` row |
| Admin operations fail (create/delete user) | Serverless function not deployed or service role key missing | Deploy to Vercel and set `SUPABASE_SERVICE_ROLE_KEY` in environment variables |
| "Duplicate key" error on convert insert | Same phone number already recorded on the same date | This is expected behavior — the duplicate prevention index is working correctly |
| Dashboard shows stale data | IndexedDB cache is showing old data | Click refresh or clear browser data; the app will re-sync from Supabase |
| Admin removal stuck in "pending" | Requires a different admin to confirm | A second admin must log in and confirm the pending action |
| DOCX export has no logo | `kdc_logo.png` missing from `public/` | Add the logo file to the `public/` directory |

### Vercel-Specific

- **Root directory**: Must be set to `kdc-evangelism-form` in Vercel project settings
- **Framework preset**: Must be set to **Vite**
- **Serverless function path**: Vercel auto-detects `api/admin-users.js` as a serverless function

---

## 14. License

This project is licensed under the **MIT License**. See the [LICENSE](../LICENSE) file for details.

Copyright (c) 2026 Adeyemi Adedoyin Simeon
