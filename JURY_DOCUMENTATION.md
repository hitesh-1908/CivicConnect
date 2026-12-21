# CivicConnect AI — Jury Presentation & Technical Documentation

## 1. Executive Summary (30-Second Pitch)
**CivicConnect AI** is a full-stack, AI-powered civic issue reporting and municipal resolution platform.  
Citizens snap a photo, drop a pin on an interactive map, and describe a problem in plain language. Our AI engine (**Gemini** via OpenAI-compatible gateway) automatically classifies the issue into 11 municipal categories, estimates severity, detects nearby duplicate reports, and routes the complaint to the right municipal department with a unique tracking ID (`CIV-XXXX`). Municipal administrators use a dedicated console with city-wide KPIs, hotspot maps, triage workflows, analytics, and an AI assistant (**Civi**) to resolve issues transparently.

---

## 2. Problem Statement & Motivation
- **Fragmented reporting:** Citizens often don't know which municipal department handles potholes, water leaks, broken streetlights, or illegal dumping.
- **Duplicate complaints & slow triage:** Multiple citizens report the same issue, flooding manual queues without severity prioritization.
- **Lack of transparency:** Citizens rarely receive clear status updates after filing a complaint.

**How CivicConnect AI solves this:**
1. **Zero-guesswork reporting:** AI auto-classifies the issue from photo + text and recommends the exact department.
2. **Smart duplicate detection:** Surfaces nearby similar complaints before submission using geospatial distance (Haversine formula) and text similarity (Jaccard index).
3. **End-to-end lifecycle tracking:** Every complaint moves through a transparent timeline (`Reported → AI Analyzed → Assigned → In Progress → Resolved → Citizen Verified`, plus `Reopened`).
4. **Data-driven governance:** Admins get live hotspot maps, resolution-time analytics, and CSV exportable reports.

---

## 3. System Architecture

```mermaid
flowchart LR
    U[Citizen / Admin Browser] -->|"React 19 + TanStack Start (SSR)"| S[Server Functions & Auth Middleware]
    U -->|"Auth + RLS Queries + Signed Image URLs"| SB[(Supabase: Auth, Postgres, Storage)]
    S -->|"JWT Verification (getClaims)"| SB
    S -->|"PII-Redacted Prompt + Photo"| AI[Gemini API: gemini-3.5-flash-lite]
    AI -->|"Category, Severity, Department, Summary"| S
    S -->|"Keyword Fallback if AI Unavailable"| S
```

### Tech Stack
| Layer | Technology | Why It Was Chosen |
|---|---|---|
| **Frontend & SSR** | **TanStack Start** (React 19, TypeScript, Vite 8) | Type-safe file-based routing, SSR, and built-in server functions (`createServerFn`) with CSRF protection. |
| **Styling & UI** | **Tailwind CSS v4** + **shadcn/ui** + **Radix UI** | Custom OKLCH color tokens and Claymorphism design system (`.clay`, `.clay-lg`, `.clay-inset`), accessible primitives. |
| **Backend & Database** | **Supabase (PostgreSQL)** | Managed Auth, PostgreSQL with Row-Level Security (RLS), and private Storage buckets. |
| **AI & Vision** | **Google Gemini (`gemini-3.5-flash-lite`)** | Multimodal (image + text) issue classification in JSON mode + conversational **Civi** assistant, with automatic keyword fallback. |
| **Maps** | **Leaflet** | Lightweight, interactive, SSR-safe client maps with draggable location pins, priority-colored markers, and heat circles. |
| **Analytics & Charts** | **Recharts** | Responsive line, bar, and pie charts for admin analytics and `/analytics-demo`. |
| **Validation** | **Zod** + **React Hook Form** | Strict schema validation on both client forms and server functions. |

---

## 4. Core Features

### A. Citizen Portal (`/citizen/*`)
- **Multi-step Issue Reporting (`/citizen/report`):**
  - Client-side image compression before upload to private Supabase storage.
  - Interactive Leaflet map with draggable pin + geolocation support.
  - **AI Classification (`analyzeIssue`):** Analyzes photo + description to suggest category, confidence score (0–100), severity (`low`, `medium`, `high`, `critical`), department, title, and administrator summary.
  - **Duplicate Detection:** Checks nearby complaints using `metresBetween()` (Haversine distance in metres) and `textSimilarity()` (Jaccard token similarity) to warn citizens of existing reports.
- **Live Complaint Tracking (`/citizen/dashboard`, `/citizen/issues`, `/citizen/issues/$id`):**
  - Auto-assigned tracking numbers (`CIV-1024`, `CIV-1025`, …).
  - Visual status timeline and audit log (`issue_updates`).
- **Personal Issue Map (`/citizen/map`):** Priority-colored pins for all of the citizen's reports.
- **Civi AI Assistant:** Floating chat assistant grounded strictly in the logged-in user's visible complaint records.

### B. Municipal Admin Console (`/admin/*`)
- **City-Wide Dashboard (`/admin/dashboard`):** Total reports, open issues, resolution rate, and average resolution time.
- **Complaint Queue & Triage (`/admin/issues/`, `/admin/issues/$id`):** Search, filter by status/priority/category, inspect AI explanation, assign to a department/officer, and post status updates.
- **City Hotspot Map (`/admin/map`):** Visualizes all city complaints and hotspot heat circles.
- **Analytics (`/admin/analytics`) & Demo (`/analytics-demo`):**
  - `/analytics-demo` generates **420 synthetic complaints across 180 days** with interactive filters (30/90/180 days, day/week/month grouping, ward, category, status) and **CSV download**.
- **Department & User Management (`/admin/departments`, `/admin/users`):**
  - 8 pre-seeded municipal departments (`Roads & Infrastructure`, `Waste Management`, `Water Supply`, `Electrical Maintenance`, `Drainage & Sanitation`, `Parks & Environment`, `Public Works`, `General Municipal Services`).
  - Role management (`setUserRole`) guarded server-side; prevents admins from removing their own admin access.
  - **First-Admin Bootstrap (`claimFirstAdmin`):** Allows the first signed-in user to claim admin access only when zero admins exist.

---

## 5. Database Schema & Security Design

### PostgreSQL Tables (7 Core Tables)
1. `profiles` — User profile metadata (`name`, `email`, `phone`, `ward`), auto-created by the `handle_new_user()` trigger on signup.
2. `user_roles` — Dedicated role table (`citizen`, `admin`), isolated from `profiles` to prevent privilege escalation.
3. `departments` — 8 seeded municipal departments.
4. `issues` — Civic complaints with sequence-generated `complaint_number` (`CIV-XXXX`), coordinates, category, priority, AI confidence, department, and status.
5. `issue_updates` — Chronological audit trail of status and assignment changes.
6. `ai_analysis` — Stored AI classification results (category, confidence, severity, explanation, summary).
7. `duplicate_links` — Links between potentially duplicate complaints with similarity scores.

### Security Highlights (Strong Points for Jury)
- **Row-Level Security (RLS) on every table:** Citizens can only read/create their own issues and updates; admins can read and triage across the city.
- **Private Role-Check Function (`private.has_role`):** Moved out of the `public` schema into `private` so it cannot be called as a public RPC, and marked `SECURITY DEFINER` to avoid recursive RLS policy loops.
- **Server-Side Auth Middleware (`requireSupabaseAuth`):** Validates Bearer JWTs via `supabase.auth.getClaims(token)` before executing any server function.
- **Private Storage Bucket (`issue-images`):** Non-public bucket; ownership-scoped storage policies restrict uploads/reads to the owner's folder (`auth.uid()`) or admins, served via short-lived signed URLs (`createSignedUrl(path, 3600)`).
- **PII Redaction before AI Calls (`redactPii`):** Strips email addresses and phone numbers from citizen descriptions before sending text to the Gemini API.
- **Graceful AI Degradation (`fallbackClassification`):** If the AI API is unreachable or rate-limited, the system automatically falls back to keyword-based classification and flags `degraded: true` so reporting never breaks.

---

## 6. Live Demo Script for Jury (3–5 Minutes)

1. **Landing & Design (`/`):** Show the clean Claymorphism UI, clear problem statement, and 11 supported civic categories.
2. **Citizen Sign-In (`/login`):** Click **Citizen demo** (`citizen@civicconnect.demo` / `Demo1234!`).
3. **Report an Issue (`/citizen/report`):**
   - Upload a pothole/garbage photo, enter a description (e.g., *"Large pothole near Main Road bus stop"*), and adjust the map pin.
   - Highlight **live Gemini AI classification** (auto-fills category, severity, department, and explanation).
   - Submit and show the generated `CIV-XXXX` tracking number.
4. **Ask Civi:** Open the **Civi** assistant and ask *"What is the status of my latest complaint?"* — point out that it answers strictly from real database rows.
5. **Switch to Admin (`/login` → Admin demo):**
   - Show **Admin Dashboard (`/admin/dashboard`)** KPIs and **City Map (`/admin/map`)** hotspots.
   - Open the newly submitted complaint in **Triage (`/admin/issues/$id`)**, assign a department, and move status to `In Progress`.
6. **Analytics Demo (`/analytics-demo`):** Filter 420 synthetic complaints by ward/category/time range and click **Export CSV**.

---

## 7. Anticipated Jury Questions & Answers

- **Q: What happens if the AI service is down or hits a free-tier rate limit?**  
  **A:** `analyzeIssue` catches any gateway error and runs `fallbackClassification()`, which uses keyword matching and marks the result as `degraded: true` for human admin review. Citizens can still submit complaints without interruption.
- **Q: How do you protect citizen privacy when using an external LLM?**  
  **A:** All citizen text passes through `redactPii()` in `src/lib/ai.server.ts` to strip emails and phone numbers before calling Gemini. For Civi chat, RLS ensures the query only fetches complaints the logged-in user is authorized to see.
- **Q: How do you prevent a normal user from making themselves an admin?**  
  **A:** Roles live in a separate `user_roles` table with no client `INSERT/UPDATE` policy. Role changes only happen inside server functions (`claimFirstAdmin` when 0 admins exist, or `setUserRole` after verifying the caller is already an admin) using the server-only `SUPABASE_SERVICE_ROLE_KEY`.
- **Q: How does duplicate detection work?**  
  **A:** It combines Haversine geospatial distance (`metresBetween`) with token-level Jaccard text similarity (`textSimilarity`) in `src/lib/civic.ts` to surface nearby similar issues before a duplicate is filed.
- **Q: Why is the `issue-images` bucket private instead of public?**  
  **A:** To protect citizen-uploaded photos from unauthenticated scraping. Images are stored under `<user_id>/...` and rendered using 1-hour signed URLs (`createSignedUrl`) enforced by storage RLS policies.
