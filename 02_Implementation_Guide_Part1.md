# Implementation Guide – Part 1
Sparq Investor Portal (Core Backend & Data Model)

## Purpose

This guide specifies the **core backend architecture**, **database schema**, and **authentication system** for the Sparq Investor Portal, including support for **in‑app spreadsheet viewing** (Excel/CSV/Google Sheets) as view-only documents.

This document is primarily for:
- Replit Agent v3 (as a build spec)
- Human developers reviewing or extending the system

---

## 1. High-Level Architecture (Backend)

**Stack:**
- Runtime: Node.js (Next.js App Router on Replit)
- Database: Postgres (Replit Postgres) via Drizzle ORM
- Auth: Email + password + email verification (JWT sessions)
- Integrations:
  - Notion API (master content + investor/meeting records)
  - Google Drive API (PDFs, videos, spreadsheets)
  - Google Sheets API (live sheet embedding, view-only)
  - Vertex AI (Amaya)
  - Slack (internal alerts)
  - SendGrid (emails)

**Key Responsibilities:**
- Store and manage investors, documents, views, conversations, meetings.
- Expose API endpoints for:
  - Auth
  - Documents + metadata
  - Amaya chat
  - Meeting requests
  - Admin analytics
- Run automations for content sync (Notion/Drive) and logging.

---

## 2. Database Schema (Postgres via Drizzle)

### 2.1 Investors Table

Stores investors with secure credentials and profile for personalization.

```ts
// investors
id                SERIAL PK
email             VARCHAR(255) UNIQUE NOT NULL
password_hash     VARCHAR(255) NOT NULL
full_name         VARCHAR(255)
organization      VARCHAR(255)
investment_focus  JSONB      // array of strings
interests         TEXT       // free text
verified          BOOLEAN DEFAULT false
verification_code VARCHAR(6)
verification_expiry TIMESTAMP
last_login        TIMESTAMP
access_expires_at TIMESTAMP  // default now() + 30 days; auto-extend
created_at        TIMESTAMP DEFAULT now()
updated_at        TIMESTAMP DEFAULT now()
```

### 2.2 Documents Table

Represents all documents in the Data Room, including **spreadsheets**.

```ts
// documents
id                SERIAL PK
title             VARCHAR(500) NOT NULL
category          VARCHAR(100) NOT NULL   // one of 16 categories
importance        VARCHAR(20) NOT NULL    // 'critical' | 'important' | 'optional'
file_type         VARCHAR(50) NOT NULL    // 'pdf' | 'notion' | 'video' | 'gdoc' | 'image' | 'spreadsheet'
source_url        TEXT NOT NULL           // public/notion/embed URL
source_id         VARCHAR(255)            // Notion page ID / Drive file ID / Sheet ID
estimated_read_time INT                   // mins (or interaction time for spreadsheets)
last_updated      TIMESTAMP
view_count        INT DEFAULT 0
processing_status VARCHAR(50) DEFAULT 'pending' // 'pending' | 'processed' | 'failed'
metadata          JSONB                    // e.g. { sheetCount, rowCount, columnCount }
created_at        TIMESTAMP DEFAULT now()
```

#### Spreadsheet-specific `metadata` example

```json
{
  "sheetCount": 5,
  "sheetNames": ["P&L", "Cohorts", "UA", "Cap Table", "Scenarios"],
  "rowCount": 8500,
  "columnCount": 40,
  "driveFileId": "1Abc123",
  "sheetId": "some-google-sheet-id"
}
```

### 2.3 Document Views

Tracks per-investor engagement with documents (including spreadsheets).

```ts
// document_views
id          SERIAL PK
investor_id INT REFERENCES investors(id) NOT NULL
document_id INT REFERENCES documents(id) NOT NULL
viewed_at   TIMESTAMP DEFAULT now()
duration    INT        // seconds
completed   BOOLEAN DEFAULT false  // viewed >=80% or scrolled most of sheet
```

### 2.4 Conversations (Amaya)

Stores Amaya chat sessions.

```ts
// conversations
id          SERIAL PK
investor_id INT REFERENCES investors(id) NOT NULL
session_id  VARCHAR(255) NOT NULL
messages    JSONB DEFAULT []  // [{role, content, timestamp, sources?}]
started_at  TIMESTAMP DEFAULT now()
last_message_at TIMESTAMP DEFAULT now()
```

### 2.5 Meeting Requests

Tracks investor → CEO meeting request flow.

```ts
// meeting_requests
id              SERIAL PK
investor_id     INT REFERENCES investors(id) NOT NULL
topic           TEXT NOT NULL
preferred_format VARCHAR(50) NOT NULL // 'video_30' | 'phone_15' | 'in_person'
urgency         VARCHAR(50) NOT NULL   // 'this_week' | 'next_2_weeks' | 'flexible'
specific_questions TEXT
requested_at    TIMESTAMP DEFAULT now()
status          VARCHAR(50) DEFAULT 'pending'   // 'pending' | 'scheduled' | 'completed' | 'declined'
meeting_link    TEXT
meeting_date    TIMESTAMP
notes           TEXT
notion_record_id VARCHAR(255)     // link to Notion Meeting DB
```

### 2.6 Sessions

JWT session tracking (also validates token hasn't been manually revoked).

```ts
// sessions
id          SERIAL PK
investor_id INT REFERENCES investors(id) NOT NULL
token       VARCHAR(500) UNIQUE NOT NULL
expires_at  TIMESTAMP NOT NULL
created_at  TIMESTAMP DEFAULT now()
```

### 2.7 Login Attempts

Rate-limiting table.

```ts
// login_attempts
id          SERIAL PK
email       VARCHAR(255) NOT NULL
ip_address  VARCHAR(45)  NOT NULL
success     BOOLEAN NOT NULL
attempted_at TIMESTAMP DEFAULT now()
```

### 2.8 Sync Logs

Content sync operations (Notion/Drive).

```ts
// sync_logs
id                  SERIAL PK
source              VARCHAR(50) NOT NULL  // 'notion' | 'drive'
status              VARCHAR(50) NOT NULL  // 'success' | 'failed' | 'partial'
documents_processed INT
documents_updated   INT
errors              JSONB      // string[]
started_at          TIMESTAMP NOT NULL
completed_at        TIMESTAMP
```

---

## 3. Authentication & Session Logic

### 3.1 Password Rules

- Minimum 12 characters
- Must contain:
  - Uppercase letter
  - Lowercase letter
  - Number
  - Special character

Use `bcrypt` with cost factor 12.

### 3.2 Access Duration

- `access_expires_at` default: now + 30 days.
- On each successful login, auto-extend by 30 days from current date.
- If `access_expires_at < now`, deny login with "access expired; contact Sparq".

### 3.3 Login Flow

1. Investor enters email + password.
2. Rate limit check: no more than 5 failed attempts/hour per email + IP.
3. Validate credentials against `investors`.
4. If `verified == false` → return `needsVerification = true`.
5. If `access_expires_at < now` → return "access expired".
6. On success:
   - Write `sessions` row with JWT token + 24h expiry.
   - Update `last_login`.
   - Set HTTP-only cookie `session_token`.

### 3.4 Email Verification Flow

- On first login attempt:
  1. Generate 6-digit code.
  2. Store in `verification_code` + `verification_expiry = now + 15 minutes`.
  3. Send email with code.
  4. Frontend redirects to `/verify`.

- On `/verify`:
  - Validate code:
    - Code matches.
    - Not expired.
  - Set `verified = true`, clear `verification_code` and `verification_expiry`.
  - Proceed to onboarding screen.

### 3.5 Middleware

- Protect all `/portal/*` and `/admin/*` routes using a middleware that:
  - Reads `session_token` cookie.
  - Validates JWT and checks `sessions` table and `expires_at`.
  - Redirects to `/login` on failure.

---

## 4. Spreadsheet Support in Backend

### 4.1 File Types

`documents.file_type` MUST support:
- `spreadsheet` for:
  - Excel (.xlsx)
  - CSV (.csv)
  - Google Sheets (via API/iframe)

### 4.2 Spreadsheet Metadata

When syncing from Google Drive/Notion:

- For `.xlsx` / `.csv`:
  - Use SheetJS to:
    - Count sheets
    - Count rows/columns
    - Extract sheet names
  - Store in `documents.metadata`.

- For Google Sheets:
  - Use Google Sheets API:
    - Get sheet metadata (titles, grid properties).
    - Store `sheetId` and other relevant info.

### 4.3 View Tracking for Spreadsheets

When API endpoint `/api/documents/[id]/view` is called:
- Record `duration` and `completed` as:
  - `completed = true` if:
    - Document open > N seconds (e.g., 45s), OR
    - User scrolled near bottom rows.

The **frontend** will decide when to call `view` API with `duration` and `completed`.

---

## 5. Non-Functional Requirements (Backend)

- All secret keys from environment variables.
- Reject any request without HTTPS in production (Replit handles TLS).
- Log all errors but never leak stack traces to clients.
- DB queries must use parameterized queries via Drizzle.

---