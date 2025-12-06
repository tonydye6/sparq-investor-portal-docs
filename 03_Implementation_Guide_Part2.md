# Implementation Guide – Part 2
API Routes, Integrations & Amaya Backend

## Purpose

This document defines:
- REST/JSON API routes for the portal
- Integrations with Notion, Google Drive/Sheets, Slack, SendGrid
- Backend integration with Vertex AI / Amaya (text + spreadsheet-aware)

---

## 1. API Route Overview

Base structure (Next.js App Router):

- `/api/auth/login` – POST
- `/api/auth/verify` – POST
- `/api/auth/logout` – POST
- `/api/investors/me` – GET
- `/api/investors/onboarding` – POST
- `/api/documents` – GET (list)
- `/api/documents/[id]` – GET (details)
- `/api/documents/[id]/view` – POST (view tracking)
- `/api/amaya/chat` – POST
- `/api/amaya/recommendations` – GET
- `/api/meetings/request` – POST
- `/api/admin/stats` – GET
- `/api/admin/investors` – GET
- `/api/admin/investors/[id]` – GET
- `/api/sync/notion` – POST (internal/cron)
- `/api/sync/drive` – POST (internal/cron)

All APIs return JSON with `{ data, error }` pattern.

---

## 2. Auth APIs

### 2.1 POST /api/auth/login

**Body:**
```json
{
  "email": "investor@example.com",
  "password": "Secret123!"
}
```

**Responses:**
- 200:
```json
{
  "success": true,
  "investor": {
    "id": 1,
    "email": "investor@example.com",
    "fullName": "Sarah Example",
    "needsOnboarding": true
  }
}
```

- 403 (`needsVerification = true`):
```json
{
  "error": "Email not verified",
  "needsVerification": true
}
```

- 401 (invalid credentials)

Also sets `session_token` cookie on success.

### 2.2 POST /api/auth/verify

**Body:**
```json
{
  "email": "investor@example.com",
  "code": "123456"
}
```

**Response 200:**
```json
{ "success": true }
```

Otherwise: 400 or 403 with error.

### 2.3 POST /api/auth/logout

Clears `session_token` cookie and deletes session record.

---

## 3. Investor APIs

### 3.1 GET /api/investors/me

Auth required.

Returns current investor profile and computed engagement:

```json
{
  "id": 1,
  "email": "investor@example.com",
  "fullName": "Sarah Example",
  "organization": "Sequoia",
  "investmentFocus": ["AI/ML", "Gaming"],
  "interests": "AI dev cost reduction",
  "engagementScore": 88,
  "documentsViewed": 15,
  "createdAt": "...",
  "lastLogin": "..."
}
```

### 3.2 POST /api/investors/onboarding

**Body:**
```json
{
  "fullName": "Sarah Example",
  "organization": "Sequoia",
  "investmentFocus": ["AI/ML", "Gaming"],
  "interests": "Interested in AI dev cost reduction and CLC licensing"
}
```

Updates `investors` record and optionally syncs to Notion investor DB.

---

## 4. Document APIs

### 4.1 GET /api/documents

Optional query params: `category`, `importance`.

**Response:**
```json
{
  "documents": [
    {
      "id": 1,
      "title": "Executive Summary",
      "category": "Start Here",
      "importance": "critical",
      "fileType": "pdf",
      "estimatedReadTime": 4,
      "lastUpdated": "2025-12-01T00:00:00Z",
      "viewCount": 32
    },
    {
      "id": 5,
      "title": "5-Year Financial Model",
      "category": "Financial Information & Cap Table",
      "importance": "critical",
      "fileType": "spreadsheet",
      "estimatedReadTime": 15,
      "metadata": {
        "sheetCount": 5,
        "sheetNames": ["P&L", "Cohorts", "UA", "Cap Table", "Scenarios"]
      }
    }
  ]
}
```

### 4.2 GET /api/documents/[id]

Returns details, including `source_url` for embedding.

```json
{
  "id": 5,
  "title": "5-Year Financial Model",
  "category": "Financial Information & Cap Table",
  "importance": "critical",
  "fileType": "spreadsheet",
  "sourceUrl": "https://drive.google.com/...",
  "metadata": {
    "sheetCount": 5,
    "sheetNames": ["P&L", "Cohorts", "UA", "Cap Table", "Scenarios"]
  }
}
```

### 4.3 POST /api/documents/[id]/view

Called by frontend when user has spent time in viewer.

**Body:**
```json
{
  "duration": 65,
  "completed": true
}
```

Records a `document_views` row, increments `documents.view_count`.

---

## 5. Amaya APIs

### 5.1 POST /api/amaya/chat

Amaya conversational endpoint.

**Body:**
```json
{
  "question": "What's your CAC for Crown U?",
  "conversationHistory": [
    { "role": "user", "content": "I'm focused on AI cost savings" },
    { "role": "assistant", "content": "..." }
  ]
}
```

Backend responsibilities:
- Read investor context:
  - investmentFocus
  - last few viewed documents (titles)
  - last questions (last N messages)
- Construct prompt and call Vertex AI Agent Builder.
- Save conversation to `conversations`.

**Response:**
```json
{
  "answer": "According to our 5-year financial model (Sheet: UA, cell E15)...",
  "sources": [
    {
      "title": "5-Year Financial Model",
      "url": "https://...",
      "type": "spreadsheet",
      "sheet": "UA",
      "cell": "E15"
    }
  ],
  "confidence": 0.87
}
```

Spreadsheets: include `sheet` and `cell` when available so front-end can highlight or reference.

### 5.2 GET /api/amaya/recommendations

Returns recommended documents based on:
- Investment focus
- Viewed docs
- Global priority.

**Response:**
```json
{
  "recommendations": [
    {
      "documentId": 5,
      "title": "5-Year Financial Model",
      "reason": "Details how AI reduces dev costs by ~40%",
      "priority": 1
    },
    {
      "documentId": 9,
      "title": "CLC Partnership Overview",
      "reason": "Deep dive into college sports licensing",
      "priority": 1
    }
  ]
}
```

---

## 6. Meeting Request API

### 6.1 POST /api/meetings/request

**Body:**
```json
{
  "topic": "CLC licensing details and rollout timeline",
  "preferredFormat": "video_30",
  "urgency": "next_2_weeks",
  "specificQuestions": "How does revenue share work? How do we avoid EA overlap?"
}
```

Steps:
1. Get investor from session.
2. Compute engagementScore, documentsViewed, topInterests.
3. Create `meeting_requests` row.
4. Create Notion page in Meeting DB (Notion integration).
5. Send Slack notification to `#investor-alerts` (Slack integration).
6. Send confirmation email to investor.

**Response:**
```json
{
  "success": true,
  "requestId": 12
}
```

---

## 7. Admin APIs

### 7.1 GET /api/admin/stats

Returns aggregated stats for Admin Dashboard:

```json
{
  "totals": {
    "investors": 18,
    "activeLast7Days": 12,
    "hot": 3,
    "warm": 6,
    "cold": 9
  },
  "documents": {
    "mostViewed": [
      { "title": "AI Development Strategy (MIT CSAIL)", "views": 45 },
      { "title": "CLC Partnership Overview", "views": 38 }
    ],
    "leastViewed": [
      { "title": "Token White Paper", "views": 8 }
    ]
  },
  "amaya": {
    "avgResponseTimeMs": 1800,
    "questionsLast7Days": 120
  },
  "security": {
    "failedLoginAttemptsLast7Days": 3
  }
}
```

### 7.2 GET /api/admin/investors

Returns paginated investor list with engagement metrics.

### 7.3 GET /api/admin/investors/[id]

Detailed profile:
- Basic info
- Document view history
- Amaya conversation stats
- Meeting requests.

---

## 8. Integrations

### 8.1 Notion

Use existing workspace with:
- Investor DB
- Meeting Requests DB
- Documents DB

Backend wrappers:
- `syncInvestorToNotion(investorData)`
- `createMeetingRequestNotionPage(data)`
- `fetchDocumentsFromNotion()` – used by sync job.

### 8.2 Google Drive & Google Sheets

- Use Drive API:
  - List files under configured folder.
  - Identify PDFs, spreadsheets, videos, others.
- Use Sheets API for `file_type = 'spreadsheet'` where appropriate:
  - Get sheet metadata.
  - Optional: content snapshots for indexing.

No downloads needed at runtime: use **view-only embed URLs** in `source_url`.

### 8.3 Slack

- `sendMeetingRequestAlert()` – DM or send to `#investor-alerts`.
- `sendSyncReport()` – for content sync summary.

### 8.4 SendGrid

Used for:
- Verification emails.
- Login notification (optional).
- Meeting request confirmation to investor.

---

## 9. Vertex AI / Amaya Backend

- Use Agent Builder with:
  - Data sources: Notion pages, Drive docs, Sheets.
  - Tools: None initially—just RAG and summarization.
- Backend wraps it in `queryAmaya()` which:
  - Injects investor context.
  - Logs question and answer.
  - Returns structured answer with sources (including spreadsheets).

---