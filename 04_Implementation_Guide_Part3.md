# Implementation Guide – Part 3
Frontend Components, Spreadsheet Viewer & Content Sync

## Purpose

This document covers:
- Frontend layout & key components
- Spreadsheet viewer implementation
- Content sync jobs (Replit automations)

---

## 1. Frontend Layout (Option C)

Main layout: **left nav + central document area + right Amaya panel**.

- `/portal/layout.tsx`:
  - `Sidebar` on left
  - `MainContent` in center
  - `AmayaPanel` on right (collapsible drawer)

---

## 2. Core Components

### 2.1 Sidebar

`components/portal/Sidebar.tsx`

- Shows:
  - Profile summary: name, org, engagement badge.
  - Category list (16 categories).
- Each category:
  - Label + icon + number of docs.
  - Expand/collapse to show documents (title + importance badge).

### 2.2 DocumentViewer

`components/portal/DocumentViewer.tsx`

Handles different file types:

- `pdf` → PDF.js
- `notion` → iframe
- `video` → video iframe/player (YouTube/Vimeo)
- `image` → image viewer
- `gdoc` → Google Doc iframe
- `spreadsheet` → **spreadsheet viewer component**

Props:
```ts
interface DocumentViewerProps {
  document: {
    id: number;
    title: string;
    fileType: string;
    sourceUrl: string;
    metadata?: any;
  };
  onView: (durationSeconds: number, completed: boolean) => void;
}
```

### 2.3 SpreadsheetViewer

`components/portal/SpreadsheetViewer.tsx`

**Goal:** In-app, view-only spreadsheet experience with:
- Sheet tabs
- Scroll
- Zoom
- Cell selection
- Formula bar showing cell content

**Implementation options:**
- Use **Luckysheet** or **x-spreadsheet** with React wrapper.
- For `.xlsx`/`.csv`:
  - Fetch and parse on backend using SheetJS and serve a normalized JSON to frontend.
  - Or: serve a pre-generated JSON snapshot of the sheets in a separate API.
- For Google Sheets:
  - Prefer read-only embed via iframe + query params to hide toolbars.
  - Optionally, still parse structure server-side for Amaya indexing.

Minimal interface for MVP:
- Use iframe for Google Sheets and embed for complex Excel directly from Drive, **but**:
  - Wrap iframe with helpful header and tips.
  - No toolbar/menus, just grid.

**Component behavior:**
- On mount:
  - Start timer.
- On unmount:
  - Compute duration, infer `completed` (if active long enough; optionally track scroll).
  - Call `onView(duration, completed)`.

If a full React spreadsheet control is used:
- Display:
  - Top toolbar: document title, zoom control, sheet selector.
  - Left/Top headings: row numbers, column letters.
  - Main grid: read-only cells.
- Do not save edits; disable editing interactions.

### 2.4 Amaya Chat UI

`components/amaya/ChatInterface.tsx`, `ChatMessage.tsx`, `ContextPanel.tsx`.

- Sticky header with Amaya intro.
- Scrollable messages area.
- Textarea with "Enter to send / Shift+Enter for newline".
- Show citations and, for spreadsheets, show "Sheet/Cell" hints.

---

## 3. Content Sync (Frontend-visible Result)

Although sync logic is backend, the frontend relies on:
- Up-to-date `documents` list.
- Correct metadata including:
  - `fileType`
  - `metadata.sheetCount`, `sheetNames`.

For performance, front-end should:
- Use client-side caching (React Query/SWR).
- Show skeleton loaders for document list and viewer frame.

---

## 4. Spreadsheet UX Guidelines

- Default zoom: 100%; allow quick toggle to 75% / 125%.
- Keep header area ~48px, main grid uses remaining height.
- On mobile:
  - Prefer horizontal scrolling with finger drag.
  - Possibly render simplified "summary view" instead of entire sheet.

---

## 5. View Tracking Integration

`DocumentViewer` wraps all file types:

- On mount: `const startTime = Date.now();`
- On unmount:
  - `duration = (Date.now() - startTime)/1000`.
  - `completed` heuristic:
    - For PDFs: page scroll near bottom or duration > threshold.
    - For spreadsheets: if user stayed longer than threshold or scrolled vertical/horizontal.
- Calls `POST /api/documents/[id]/view`.

---

## 6. Error Handling in UI

- If spreadsheet fails to load:
  - Show message:
    - "We're having trouble rendering this model in-app. You can request a PDF export, or ask Amaya to summarize the key numbers."
  - Log via backend for later triage.

---

## 7. Admin Dashboard UI

Components:
- `InvestorCard`, `EngagementChart`, `DocumentStats`, `MeetingRequestTable`.
- Focus on clarity, not fancy visuals:
  - Bar charts for most viewed docs.
  - Simple table for investors sorted by engagement.

---