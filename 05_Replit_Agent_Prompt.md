# Prompt for Replit Agent v3
Build Sparq Investor Portal

Use this prompt as the **initial instruction** to Replit Agent v3 when creating the project.

---

You are building a production-ready web app called **Sparq Investor Portal** for Sparq Games.

## Goal

Create a **secure, AI-native investor data room** with:

- Password-protected access.
- In-app viewing of all investor documents (PDF, Notion pages, videos, Google Docs, **spreadsheets**).
- An AI assistant named **Amaya**, powered by **Google Vertex AI Agent Builder**, that:
  - Answers questions about Sparq's documents (including spreadsheet data).
  - Recommends what to read next.
  - Collects structured meeting requests for the CEO.
- An internal admin dashboard for Sparq to see investor engagement.

I will provide you with detailed specs in Markdown files. You MUST strictly follow them:

- `01_PRD.md`
- `02_Implementation_Guide_Part1.md`
- `03_Implementation_Guide_Part2.md`
- `04_Implementation_Guide_Part3.md`
- `07_Notion_Database_Schema.md`
- `08_UX_UI_Specification.md`
- `09_Wireframes.md`
- `10_Amaya_Specification.md`
- `11_API_Reference.md`
- `12_Environment_Setup.md`

### Core Requirements

1. **Stack**
   - Next.js (App Router)
   - Tailwind + shadcn/ui
   - Postgres via Drizzle ORM (use Replit's Postgres)
   - JWT-based session auth; HTTP-only cookie `session_token`
   - Integrate with external services via environment variables

2. **Authentication**
   - Email + password.
   - Password rules: min 12 chars, upper/lower/number/special.
   - 6-digit email verification code on first login.
   - Access auto-expires after 30 days unless renewed by login.
   - Rate limit: max 5 failed logins per hour per email/IP.

3. **Documents**
   - Load documents from Postgres `documents` table.
   - Support file types: `pdf`, `notion`, `video`, `gdoc`, `image`, `spreadsheet`.
   - For spreadsheets:
     - View-only in-app.
     - Use a spreadsheet viewer (Luckysheet/x-spreadsheet or Drive/Sheets embed) so user never has to leave app to view spreadsheets.
   - Track views with `/api/documents/[id]/view`.

4. **Amaya**
   - UI: collapsible right sidebar chat.
   - Backend: call a placeholder function `queryAmaya()` that we will later connect to Vertex AI.
   - This function must accept investor context and return structured `answer` + `sources`, including `sheet`/`cell` for spreadsheet data.

5. **Meeting Requests**
   - From Amaya or a button, submit to `/api/meetings/request`.
   - Persist to DB and Notion, and send Slack notification.

6. **Admin Dashboard**
   - Separate `/admin` UI.
   - Protected by an admin password or special admin account.
   - View investor engagement, document stats, meeting queue.

7. **Code Quality**
   - Clean, modular structure per the implementation guides.
   - Environment variables read from `.env`.
   - Add clear TODOs where manual keys or Vertex AI config is needed.

### What To Do

1. Scaffold full Next.js app with the described routes and layout.
2. Implement all database schemas and migrations described in `02_Implementation_Guide_Part1.md`.
3. Implement all API routes described in `03_Implementation_Guide_Part2.md`.
4. Build UI components and layout per `08_UX_UI_Specification.md` and `09_Wireframes.md`.
5. Implement `SpreadsheetViewer` per `04_Implementation_Guide_Part3.md` with a simple but solid in-app viewing experience.
6. Implement stubbed integration modules:
   - `lib/integrations/notion.ts`
   - `lib/integrations/drive.ts`
   - `lib/integrations/vertex-ai.ts`
   - `lib/integrations/slack.ts`
   - `lib/integrations/sendgrid.ts`
   where actual API calls are behind TODOs.

Do NOT invent new APIs or behaviors beyond what the Markdown documents describe.

Focus first on:
- Auth
- Document listing/viewing (including spreadsheet support)
- Amaya chat UI with placeholder backend
Then implement admin dashboard and sync scaffolding.

---