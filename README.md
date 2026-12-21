# CivicConnect AI

A full-stack, AI-powered civic issue reporting and municipal resolution platform. Citizens snap a photo, drop a pin on an interactive map, and describe a problem in plain language. Our AI engine classifies the issue, estimates severity, flags nearby duplicates, and routes it to the right municipal department. Municipal administrators triage complaints, assign departments, visualize city hotspots, and track resolution metrics.

![CivicConnect AI](src/assets/civic-hero.jpg)

## Table of contents

- [Problem and solution](#problem-and-solution)
- [Team](#team)
- [Features](#features)
- [Tech stack](#tech-stack)
- [Project structure](#project-structure)
- [Getting started](#getting-started)
- [Demo accounts](#demo-accounts)
- [Database schema and security](#database-schema-and-security)
- [Jury documentation](#jury-documentation)
- [License](#license)

## Problem and solution

| Problem | How CivicConnect AI helps |
|---------|---------------------------|
| Citizens don't know which department handles an issue | Gemini AI suggests the category and municipal department from the photo and description |
| Manual queues lack urgency prioritization | Every report is scored by severity (`low`, `medium`, `high`, `critical`) |
| Duplicate complaints flood municipal queues | Nearby similar reports are surfaced before filing using Haversine distance and Jaccard text similarity |
| Citizens lack visibility after reporting | Every complaint gets a unique `CIV-XXXX` tracking ID and live status timeline |

## Team

- **Hitesh Bhattad** ([@hitesh-1908](https://github.com/hitesh-1908))
- **Shrikant Lunge** ([@shrikant-lunge](https://github.com/shrikant-lunge))
- **Manav**

## Features

### For citizens

- **Report in seconds (`/citizen/report`):** upload a photo (compressed client-side), add a description, and set the exact location on a draggable Leaflet map.
- **AI classification:** powered by Google Gemini (`gemini-3.5-flash-lite`) with automatic keyword-matching fallback so reporting never breaks if the AI API is unavailable.
- **Duplicate detection:** checks nearby complaints by distance and text similarity before submission.
- **Live tracking (`/citizen/dashboard`, `/citizen/issues`):** follow status from `Reported → AI Analyzed → Assigned → In Progress → Resolved → Citizen Verified` (or `Reopened`).
- **Personal map (`/citizen/map`):** view your reports with priority-colored pins.
- **Civi assistant:** ask plain-language questions grounded strictly in your visible complaint data.

### For administrators

- **City-wide dashboard (`/admin/dashboard`):** total complaints, open issues, resolution rate, and average resolution time.
- **Complaint queue & triage (`/admin/issues`, `/admin/issues/$id`):** search, filter, inspect AI analysis, assign departments/officers, and post status updates.
- **Interactive city map (`/admin/map`):** visualize all city complaints and hotspot heat circles.
- **Analytics (`/admin/analytics`) & Demo (`/analytics-demo`):** Recharts-powered trends, category/priority/status breakdowns, and an interactive `/analytics-demo` route with 420 synthetic complaints across 180 days and CSV export.
- **Department & user management (`/admin/departments`, `/admin/users`):** manage 8 municipal departments and promote/revoke admin access securely.

## Tech stack

- **Framework:** [TanStack Start](https://tanstack.com/start) (React 19, TypeScript, SSR, file-based routing, Vite 8)
- **Backend, Auth & Storage:** [Supabase](https://supabase.com) (PostgreSQL, Row-Level Security, private Storage)
- **AI & Vision:** Google Gemini (`gemini-3.5-flash-lite` via Google AI Studio OpenAI-compatible endpoint)
- **Styling & UI:** Tailwind CSS v4 (OKLCH color system + Claymorphism tokens), shadcn/ui, Radix UI
- **Maps & Charts:** Leaflet (client-only, SSR-safe) & Recharts
- **Validation & Caching:** Zod, React Hook Form, TanStack Query

## Project structure

```text
├── .env.example              # Public Supabase env template
├── .env.local.example        # Local overrides & server-only secret keys template
├── JURY_DOCUMENTATION.md     # Full technical & presentation guide
├── supabase/
│   ├── config.toml
│   └── migrations/           # PostgreSQL schema, RLS policies, private.has_role, storage policies
└── src/
    ├── assets/               # Hero image & media
    ├── components/
    │   ├── civic/            # AppShell, CiviAssistant, CivicMap, IssueCard, IssueImage, Logo, Clay
    │   └── ui/               # shadcn/ui primitives
    ├── hooks/
    │   └── useAuth.tsx       # Auth context (session, profile, role)
    ├── integrations/
    │   └── supabase/         # Supabase clients, auth middleware, JWT attacher, types
    ├── lib/
    │   ├── ai.functions.ts   # Server functions (analyzeIssue, askCivi, claimFirstAdmin, setUserRole)
    │   ├── ai.server.ts      # Gemini / OpenAI-compatible client, PII redaction, keyword fallback
    │   ├── civic.ts          # Categories, priorities, statuses, Haversine & Jaccard helpers
    │   ├── demo-analytics.ts # Synthetic analytics dataset & CSV export
    │   ├── image.ts          # Client-side image compression
    │   └── issues.ts         # TanStack Query options & dashboard summary helpers
    └── routes/               # File-based citizen, admin, auth, analytics-demo & sitemap routes
```

## Getting started

### Prerequisites

- Node.js 20+
- A [Supabase](https://supabase.com) project (free tier works)
- A [Google AI Studio](https://aistudio.google.com) Gemini API key (free tier works)

### 1. Clone and install

```sh
git clone https://github.com/hitesh-1908/CivicConnect.git
cd CivicConnect
npm install
```

### 2. Configure environment variables

Copy `.env.local.example` to `.env.local` (already git-ignored) and fill in your keys:

```env
AI_API_KEY="your-gemini-api-key"
AI_BASE_URL="https://generativelanguage.googleapis.com/v1beta/openai/chat/completions"
AI_MODEL="gemini-3.5-flash-lite"

SUPABASE_PROJECT_ID="your-supabase-project-id"
SUPABASE_URL="https://your-supabase-project-id.supabase.co"
SUPABASE_PUBLISHABLE_KEY="sb_publishable_your_publishable_key"

VITE_SUPABASE_PROJECT_ID="your-supabase-project-id"
VITE_SUPABASE_URL="https://your-supabase-project-id.supabase.co"
VITE_SUPABASE_PUBLISHABLE_KEY="sb_publishable_your_publishable_key"

SUPABASE_SERVICE_ROLE_KEY="sb_secret_your_service_role_key"
```

### 3. Set up Supabase database & storage

1. Create a **private** storage bucket named `issue-images`.
2. Run the 3 SQL migration files in `supabase/migrations/` in chronological order in your Supabase **SQL Editor**.

### 4. Run locally

```sh
npm run dev
```

Open `http://localhost:8080` (or `http://localhost:8081` if port `8080` is occupied).

### Build & preview

```sh
npm run build
npm run preview
```

## Demo accounts

Use the one-tap **Citizen demo** or **Admin demo** buttons on `/login`:

| Role | Email | Password |
|------|-------|----------|
| Citizen | `citizen@civicconnect.demo` | `Demo1234!` |
| Admin | `admin@civicconnect.demo` | `Demo1234!` |

## Database schema and security

- **Tables:** `profiles`, `user_roles`, `departments` (8 seeded departments), `issues` (`CIV-XXXX` sequence), `issue_updates`, `ai_analysis`, `duplicate_links`.
- **Row-Level Security (RLS):** Enabled on all tables; citizens can only view/create their own data while admins can triage city-wide.
- **Role isolation:** Admin checks use `private.has_role` (`SECURITY DEFINER` in a private schema, not exposed as a public RPC) and server-side `getClaims()` JWT verification.
- **Private image storage:** `issue-images` is non-public, scoped by owner `auth.uid()` / admin policies, and served via 1-hour signed URLs.
- **PII redaction:** Emails and phone numbers are stripped by `redactPii()` before sending complaint descriptions to the AI model.

## Jury documentation

See [JURY_DOCUMENTATION.md](JURY_DOCUMENTATION.md) for the complete architecture diagram, security breakdown, live demo script, and anticipated Q&A.

## License

This project is licensed under the [MIT License](LICENSE).
