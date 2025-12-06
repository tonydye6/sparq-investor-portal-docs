# Product Requirements Document (PRD)
Sparq Investor Portal

## 1. Executive Summary

### Product Vision
Create a **secure, AI-native investor data room** for Sparq Games that transforms the traditional static document repository into an **intelligent, personalized experience**. The portal will enable qualified investors to explore Sparq's opportunity through an intuitive interface while an AI assistant (Amaya) provides contextual guidance, answers questions in real-time, and facilitates direct engagement with leadership.

### Core Value Proposition
- **For Investors**: Instant access to comprehensive due diligence materials with AI-powered assistance, eliminating the frustration of sifting through dozens of documents to find specific answers.
- **For Sparq**: Professional investor experience that scales, with built-in analytics to understand investor interests and prioritize follow-ups based on genuine engagement.

### Success Metrics
- **Investor Engagement**: 80%+ of invited investors complete onboarding and view critical documents within 48 hours.
- **AI Utilization**: 70%+ of investors ask Amaya at least 3 questions during their first session.
- **Meeting Conversion**: 40%+ of highly engaged investors (>75 engagement score) request meetings with Jan.
- **Time-to-Decision**: Reduce investor due diligence time from typical 2-4 weeks to under 1 week.

---

## 2. Problem Statement

### Current Pain Points

**For Investors:**
- Receive massive email attachments or Dropbox links with 20+ unorganized documents.
- No context on what to read first or which documents matter most.
- Must email back-and-forth to get specific questions answered, creating delays.
- Difficult to navigate complex financial models and spreadsheets without guidance.
- No way to signal genuine interest vs. casual browsing.

**For Sparq:**
- Cannot track which investors are actually engaged vs. those who never opened the deck.
- Spending hours answering repetitive questions that could be automated.
- Missing opportunities to proactively follow up with hot leads.
- No efficient way to organize and present complex information including large spreadsheet models.
- Difficult to maintain a professional, scalable investor experience during fundraising.

---

## 3. Target Users

### Primary: Qualified Investors
**Profile:**
- Institutional VCs (Sequoia, a16z, Bessemer, etc.)
- Strategic corporate investors (Tencent, EA, sports leagues)
- High-net-worth individuals with gaming/sports expertise
- Family offices focused on tech/entertainment

**Needs:**
- Quick access to critical information to make initial go/no-go decision.
- Ability to deep-dive on specific areas of interest (AI, licensing, financials, spreadsheet models).
- Direct path to book time with founding team when ready.

### Secondary: Sparq Leadership (Jan, Tony)
**Needs:**
- Real-time visibility into which investors are engaged and what they care about.
- Data to prioritize follow-ups.
- Reduce time spent on repetitive Q&A.
- Professional presentation that reinforces Sparq's AI-native positioning.

---

## 4. Proposed Solution

### Overview
A **Next.js web application** hosted on Replit that serves as a password-protected investor portal with:

1. **Secure Access**: Email-based authentication with verification, time-limited access.
2. **Organized Content**: 16 categorized sections covering all aspects of Sparq (corporate, product, market, AI, licensing, financials including spreadsheets, team, etc.).
3. **AI Assistant (Amaya)**: Powered by Google Vertex AI Agent Builder, trained on all investor documents, capable of:
   - Answering questions about Sparq's strategy, financials, technology, partnerships.
   - Understanding and referencing spreadsheet data (financial models, cap tables, unit economics).
   - Recommending relevant documents based on investor profile.
   - Facilitating meeting requests with structured context.
4. **In-App Spreadsheet Viewing**: Investors can view, navigate, and explore spreadsheet files (Excel, CSV, Google Sheets) directly within the portal without needing to download or use external applications.
5. **Engagement Analytics**: Backend tracks document views, time spent, questions asked, and generates engagement scores.
6. **Admin Dashboard**: Internal view for Sparq team to see investor activity, identify hot leads, and manage meeting requests.

---

## 5. Key Features

### 5.1 Authentication & Access Management
- **Email + Password Login**: Simple, familiar auth flow.
- **Email Verification**: 6-digit code sent on first login to verify investor identity.
- **Time-Limited Access**: 30-day rolling access window, automatically extended on each login.
- **Rate Limiting**: Prevent brute-force attacks (max 5 failed login attempts per hour per email/IP).

### 5.2 Investor Onboarding
- **Profile Setup** (first-time only):
  - Full name
  - Organization
  - Investment focus areas (multi-select: AI/ML, Gaming, Sports/Entertainment, Web3, Licensing, etc.)
  - Free-text: "What would you like to learn about Sparq?"
- **Personalized Welcome**: Amaya greets investor and immediately recommends 2-3 starting documents based on their stated interests.

### 5.3 Document Organization & Viewing

#### 16 Content Categories
1. **Start Here**: Executive summary, quick overview video.
2. **Corporate Overview & Deck**: Pitch deck, one-pager, vision doc.
3. **Corporate Formation & Governance**: Formation docs, bylaws, board structure.
4. **Financial Information & Cap Table**: Financial models (spreadsheets), cap table (spreadsheet), historical financials, projections.
5. **Legal, Contracts & Compliance**: Key contracts, IP filings, compliance docs.
6. **Product & Technology**: Product roadmap, tech architecture, game design docs.
7. **Market, Industry & Go-to-Market**: Market analysis, competitive landscape, GTM strategy.
8. **Traction & Customer Evidence**: User metrics, testimonials, case studies.
9. **Team & Human Resources**: Bios, org chart, hiring plan.
10. **College Sports IP & Licensing**: CLC partnership details, rights breakdown, expansion plan.
11. **Web3 & Tokenomics**: Token white paper, blockchain strategy, use cases.
12. **AI Strategy & Capabilities**: AI roadmap, MIT CSAIL partnership, cost savings analysis.
13. **Investor Documents**: Term sheet templates, SAFE docs, FAQ.
14. **Investor Relations & Communications**: Updates, newsletters, previous fundraise materials.
15. **Reference Library**: Industry reports, third-party research, press coverage.
16. **Concept Media**: Game concept art, videos, trailers, UI mockups.

#### Document Metadata
Each document tagged with:
- **Importance**: Critical / Important / Optional
- **Estimated Read Time**: Minutes (or interaction time for spreadsheets)
- **Last Updated**: Timestamp
- **File Type**: PDF, Notion page, Video, Google Doc, Image, **Spreadsheet**

#### In-App Viewing Experience
- **PDFs**: Embedded PDF viewer (PDF.js) with page navigation, zoom, search.
- **Notion Pages**: Embedded iframe of published Notion pages.
- **Videos**: Embedded YouTube/Vimeo/Loom players.
- **Google Docs/Slides**: Embedded Google Drive viewer.
- **Images**: Simple image viewer with zoom.
- **Spreadsheets**: 
  - **View-only interface** displaying Excel (.xlsx), CSV, or Google Sheets.
  - **Sheet tab navigation** for multi-sheet workbooks.
  - **Cell selection and formula bar** showing cell contents.
  - **Zoom controls** and responsive scrolling.
  - **No downloads required** - full exploration within the portal.
  - Amaya can reference specific sheets and cells when answering questions about financial models.

### 5.4 AI Assistant – Amaya

#### Core Capabilities
- **Document Q&A**: Answer questions like:
  - "What's your TAM for college sports gaming?"
  - "Explain the CLC partnership structure."
  - "What are your AI development cost savings?"
  - "What's the Year 3 revenue projection?" (referencing spreadsheet data)
  - "Show me the CAC breakdown by game in the financial model" (referencing specific spreadsheet cells)
- **Spreadsheet Intelligence**: 
  - Parse and understand financial models, cap tables, and unit economics spreadsheets.
  - Reference specific sheet names and cell ranges in responses.
  - Example: "According to the 5-Year Financial Model (Sheet: P&L, Cell E15), Year 3 revenue is projected at $47.2M."
- **Contextual Recommendations**: Based on:
  - Investor's stated focus areas
  - Documents already viewed
  - Common next-step patterns
- **Meeting Facilitation**: When investor wants to go deeper, Amaya collects:
  - Topic/questions for discussion
  - Preferred format (video 30min / phone 15min / in-person)
  - Urgency (this week / next 2 weeks / flexible)
  - Then creates structured meeting request for Jan/team.

#### Technical Implementation
- **Google Vertex AI Agent Builder**: Pre-configured agent with:
  - Data sources: All Notion pages + Google Drive documents (including spreadsheets via Drive API or exported snapshots)
  - For spreadsheets: Index key sheets, cells, and formulas for Q&A.
  - Grounding: Answers must cite specific documents (including sheet/cell references for spreadsheet data).
  - Tone: Professional, confident, sports-industry savvy.

#### UI Integration
- **Collapsible Right Sidebar**: Chat interface always accessible.
- **Contextual Triggers**: When viewing complex docs (especially spreadsheets), Amaya offers:
  - "Quick summary of key metrics"
  - "Common questions about this model"
- **Citation Links**: When Amaya cites a source, investor can click to jump directly to that document (or specific sheet/cell in spreadsheet viewer).

### 5.5 Engagement Tracking

#### Tracked Metrics (per investor)
- **Documents Viewed**: Which docs, how long spent on each.
- **Spreadsheet Interactions**: Which sheets viewed, scroll depth, time spent.
- **Amaya Questions**: Count and content of questions asked.
- **Meeting Requests**: Whether submitted, topic, urgency.
- **Login Activity**: Last login, total sessions.

#### Engagement Score (0-100)
Algorithm:
```
Base Score = 0
+ 5 points per critical document viewed
+ 3 points per important document viewed  
+ 1 point per optional document viewed
+ 10 points for viewing comprehensive spreadsheet models (>5 minutes)
+ 2 points per Amaya question asked (max 20)
+ 15 points for submitting meeting request
+ 10 points for returning to portal 3+ times
Cap at 100
```

#### Engagement Tiers
- **Hot (75-100)**: Viewed most critical docs + spreadsheet models, asked multiple questions, likely to convert.
- **Warm (50-74)**: Solid engagement, needs nurturing.
- **Cold (0-49)**: Minimal activity, may need direct outreach or not interested.

### 5.6 Meeting Request Flow

#### Investor Experience
1. **Trigger**: Via Amaya chat ("I'd like to meet Jan") OR dedicated "Request Meeting" button.
2. **Form** (can be conversational via Amaya or structured form):
   - **Topic**: What do you want to discuss?
   - **Format**: Video 30min / Phone 15min / In-person
   - **Urgency**: This week / Next 2 weeks / Flexible
   - **Specific Questions** (optional): Any particular items to prepare?
3. **Confirmation**: "Thanks! Jan's team will reach out within 24 hours to confirm availability."

#### Backend Process
1. **Capture Context**: Along with form data, record:
   - Investor engagement score
   - Documents viewed (especially which ones)
   - Top interests from profile
   - Recent Amaya questions
2. **Notion Integration**: Create page in "Meeting Requests" database with all context.
3. **Slack Notification**: Alert in `#investor-alerts` channel with investor summary.
4. **Email**: Send confirmation to investor + notification to Jan.

### 5.7 Admin Dashboard

Internal view at `/admin` with:

#### Investor Overview
- **List of all investors** with:
  - Name, org, email
  - Engagement score + tier badge (Hot/Warm/Cold)
  - Last active timestamp
  - Documents viewed count
  - Amaya questions count
- **Sortable/filterable** by engagement, last activity, org.

#### Investor Detail View (click any investor)
- **Profile**: Name, org, focus areas, interests.
- **Activity Timeline**: Chronological log of docs viewed, questions asked, logins.
- **Document Engagement**: Which docs viewed, time spent on each (including spreadsheets).
- **Amaya Conversations**: Read-only view of questions + answers.
- **Meeting Requests**: Status of any meeting requests.
- **Quick Actions**: 
  - Send email
  - Mark as priority
  - Add internal notes

#### Document Analytics
- **Most viewed documents**: Bar chart.
- **Least viewed documents**: Identify gaps in content or interest.
- **Spreadsheet engagement**: Which financial models are viewed most, average interaction time.
- **Average time spent per doc type**.

#### Meeting Request Queue
- **Table view** of all meeting requests:
  - Investor name + org
  - Topic
  - Urgency
  - Status (Pending / Scheduled / Completed)
  - Engagement score at time of request
- **Sort by urgency or score**.

#### System Health
- **Active investors** (logged in last 7 days).
- **Avg engagement score**.
- **Amaya performance**: Avg response time, most common questions.
- **Auth stats**: Failed login attempts (security monitoring).

---

## 6. User Flows

### Flow 1: First-Time Investor Access
1. Investor receives email: "You've been invited to the Sparq Investor Portal" with unique link and temporary password.
2. Clicks link → lands on login page.
3. Enters email + temporary password → prompted to set new password (must meet requirements).
4. System sends 6-digit verification code to email.
5. Enters code → verified.
6. **Onboarding screen**: Fill out profile (name, org, interests).
7. **Amaya welcome**: "Hi [Name], I'm Amaya. Based on your interest in [AI/Licensing], I recommend starting with these 3 documents..."
8. Investor clicks first recommended doc → opens in viewer.
9. Amaya sidebar suggests: "Want a quick summary of this doc?" or "Common questions about this section."
10. Investor explores, asks Amaya questions, views more docs including spreadsheet models.

### Flow 2: Asking Amaya About Financials (Spreadsheet)
1. Investor viewing "5-Year Financial Model" spreadsheet (opened in-app spreadsheet viewer).
2. Sees multiple sheets: P&L, Cohorts, UA, Cap Table, Scenarios.
3. Navigates to UA sheet, scrolls through CAC/LTV projections.
4. Types in Amaya: "What's your blended CAC in Year 3?"
5. Amaya responds: "According to our 5-Year Financial Model (Sheet: UA, Cell E15), our blended CAC for Year 3 is projected at $1.85. This is driven by a mix of paid UA (60%) and organic (40%). [Click to view in spreadsheet]"
6. Investor clicks link → spreadsheet viewer highlights Cell E15.
7. Investor asks follow-up: "How does that compare to industry benchmarks?"
8. Amaya: "Based on our market analysis doc..."

### Flow 3: Requesting a Meeting
1. Investor has been exploring for 30 minutes, viewed 8 docs (including key spreadsheets), asked 5 Amaya questions.
2. Amaya proactively suggests: "You've covered a lot of ground! Would you like to schedule time with Jan to discuss specific opportunities?"
3. Investor: "Yes, I'd like to discuss the CLC partnership and financial projections in detail."
4. Amaya: "Great! Let me collect a few details..."
   - Topic: [pre-filled: CLC partnership and financial projections]
   - Format: Video 30min ✓ / Phone 15min / In-person
   - Urgency: This week / **Next 2 weeks** ✓ / Flexible
   - Specific questions: [optional text box]
5. Investor submits.
6. Amaya: "Done! Jan's team will reach out within 24 hours. In the meantime, you might also want to review [related doc]."
7. Backend logs meeting request, creates Notion page, sends Slack alert, emails confirmation.

### Flow 4: Admin Monitoring & Follow-Up
1. Jan logs into admin dashboard at `/admin`.
2. Sees overview:
   - 18 active investors
   - 3 Hot (Sarah @ Sequoia - 92, Mike @ Sports Fund - 88, Alex @ a16z - 81)
   - 6 Warm
   - 9 Cold
3. Clicks on Sarah → sees:
   - Viewed 15/18 critical docs (including all financial models and cap table)
   - Spent 45 minutes on AI Strategy doc and 30 minutes exploring financial model spreadsheet
   - Asked 12 Amaya questions (mostly about AI cost savings and unit economics)
   - Submitted meeting request yesterday (urgent: this week)
4. Jan sees Sarah is highly engaged on AI + economics → decides to prioritize this meeting and prep specific AI ROI examples.
5. Jan updates meeting status to "Scheduled" and adds Zoom link in Notion.
6. System automatically emails Sarah with meeting confirmation.

---

## 7. Technical Architecture

### Stack
- **Frontend**: Next.js 14+ (App Router), React, TypeScript
- **Styling**: Tailwind CSS + shadcn/ui components
- **Backend**: Next.js API routes (serverless)
- **Database**: PostgreSQL (via Replit Postgres add-on)
- **ORM**: Drizzle ORM
- **Auth**: JWT sessions with HTTP-only cookies, bcrypt for password hashing
- **Hosting**: Replit (for rapid development and deployment)
- **AI**: Google Vertex AI Agent Builder
- **Integrations**:
  - Notion API (document source + investor/meeting records)
  - Google Drive API (document storage, including spreadsheets)
  - Google Sheets API (for live spreadsheet data access and parsing)
  - Slack API (internal notifications)
  - SendGrid (email verification and notifications)

### Database Schema (High-Level)

#### investors
- id, email, password_hash, full_name, organization, investment_focus (JSONB array), interests (text), verified (boolean), verification_code, verification_expiry, last_login, access_expires_at, created_at, updated_at

#### documents
- id, title, category, importance, file_type (includes 'spreadsheet'), source_url, source_id (Notion page ID / Drive file ID / Sheet ID), estimated_read_time, last_updated, view_count, processing_status, metadata (JSONB - for spreadsheets: sheet names, row/column counts, cell ranges), created_at

#### document_views
- id, investor_id (FK), document_id (FK), viewed_at, duration (seconds), completed (boolean)

#### conversations (Amaya chats)
- id, investor_id (FK), session_id, messages (JSONB array of {role, content, timestamp, sources}), started_at, last_message_at

#### meeting_requests
- id, investor_id (FK), topic, preferred_format, urgency, specific_questions, requested_at, status, meeting_link, meeting_date, notes, notion_record_id

#### sessions
- id, investor_id (FK), token, expires_at, created_at

#### login_attempts (for rate limiting)
- id, email, ip_address, success (boolean), attempted_at

#### sync_logs (content sync from Notion/Drive)
- id, source (notion/drive), status, documents_processed, documents_updated, errors (JSONB), started_at, completed_at

### Spreadsheet Handling

#### Storage & Access
- **Google Sheets**: Store in Google Drive, use Google Sheets API for metadata and optional content indexing.
- **Excel/CSV**: Store in Google Drive or upload to server, parse server-side using SheetJS (xlsx library).

#### Metadata Extraction
For each spreadsheet in `documents` table:
- Store in `metadata` JSONB field:
  ```json
  {
    "sheetCount": 5,
    "sheetNames": ["P&L", "Cohorts", "UA", "Cap Table", "Scenarios"],
    "rowCount": 8500,
    "columnCount": 40,
    "keyMetrics": {
      "Year 3 Revenue": { "sheet": "P&L", "cell": "F12", "value": 47200000 },
      "Blended CAC": { "sheet": "UA", "cell": "E15", "value": 1.85 }
    }
  }
  ```

#### Frontend Viewer
- Use a React-based spreadsheet component (e.g., Luckysheet, x-spreadsheet, or custom with react-data-grid).
- **Read-only mode**: Disable editing.
- Features:
  - Sheet tab navigation
  - Cell selection (for Amaya linking)
  - Formula bar display
  - Zoom controls
  - Horizontal/vertical scrolling

#### Amaya Integration
- **Indexing**: When syncing spreadsheets, extract key cell values and ranges, send to Vertex AI data store.
- **Query Response**: Vertex AI returns answers with cell references → Amaya formats as "Sheet: [name], Cell: [ref]".
- **Frontend Link**: When investor clicks a citation to a spreadsheet cell, open spreadsheet viewer and highlight that cell.

### Content Sync Process
1. **Scheduled Job** (daily or on-demand via admin trigger):
   - Fetch document list from Notion "Data Room Documents" database.
   - For each doc:
     - Check if exists in Postgres `documents` table (by source_id).
     - If new → insert.
     - If updated (compare timestamps) → update.
     - If spreadsheet → extract metadata (sheet names, etc.) and store in `metadata` field.
   - Sync investor profiles from Notion "Investor Directory" to Postgres `investors` (for Jan's manual updates).
2. **Google Drive Integration**:
   - List files in designated "Investor Data Room" folder.
   - For spreadsheets:
     - Use Drive API to get file metadata.
     - Use Sheets API (if Google Sheets) to get sheet structure.
     - For Excel: download and parse with SheetJS.
   - Store file IDs and public/embed URLs.

### Security & Access Control
- **Password Requirements**: Min 12 characters, must include uppercase, lowercase, number, special character.
- **Rate Limiting**: Max 5 failed login attempts per hour per email + IP combo.
- **Session Management**: JWT tokens in HTTP-only cookies, 24-hour expiration, refresh on activity.
- **Access Expiration**: Automatically expire access after 30 days of no activity (configurable).
- **HTTPS Only**: Enforce TLS (Replit provides this).
- **Secrets Management**: All API keys and credentials in environment variables, never committed to repo.
- **Database Security**: Postgres credentials in Replit secrets, parameterized queries only (via Drizzle ORM).

---

## 8. MVP Scope & Phasing

### Phase 1: MVP (Weeks 1-3)
**Goal**: Functional portal with core features ready for first 5 investor invites.

**Features**:
- ✅ Auth (login, verification, password reset)
- ✅ Document browsing (all 16 categories)
- ✅ In-app viewing: PDF, Notion, Video
- ✅ **Basic spreadsheet viewing**: Embed Google Sheets via iframe OR simple CSV/Excel rendering
- ✅ Amaya Q&A (basic, may not yet have deep spreadsheet integration)
- ✅ Meeting request form (creates Notion record + Slack alert)
- ✅ Basic engagement tracking (view counts, login activity)
- ✅ Admin dashboard (investor list, basic stats)

**Out of Scope for MVP**:
- Advanced Amaya features (proactive suggestions, deep spreadsheet cell referencing)
- Full spreadsheet viewer with formula bar and advanced navigation (can use simple embed initially)
- Real-time notifications
- Mobile-optimized UI (desktop-first)

### Phase 2: Enhanced Intelligence (Weeks 4-6)
**Goal**: Elevate Amaya to "wow" status and improve spreadsheet experience.

**Features**:
- ✅ **Advanced spreadsheet viewer**: Full React-based component with sheet tabs, cell selection, zoom
- ✅ **Amaya spreadsheet intelligence**: Parse and index key financial model cells, enable Q&A with cell references
- ✅ Amaya contextual suggestions (based on investor profile + viewed docs)
- ✅ Engagement score algorithm refinement
- ✅ Admin dashboard enhancements (detailed investor drill-downs, Amaya conversation logs)
- ✅ Email notifications (meeting confirmations, access expiring soon)
- ✅ Content sync automation (daily job to pull from Notion/Drive)

### Phase 3: Scale & Polish (Weeks 7-8)
**Goal**: Production-ready for broad fundraising push.

**Features**:
- ✅ Mobile-responsive UI
- ✅ Performance optimizations (lazy loading, caching)
- ✅ Advanced analytics (cohort analysis, funnel tracking)
- ✅ Amaya fine-tuning based on real investor interactions
- ✅ White-glove onboarding flows for VIP investors
- ✅ Integration with calendar tools (Calendly or similar for meeting scheduling)

---

## 9. Non-Functional Requirements

### Performance
- **Page Load**: <2 seconds for document list, <3 seconds for document viewer.
- **Spreadsheet Rendering**: <4 seconds to load and display large spreadsheets (up to 10,000 rows).
- **Amaya Response**: <3 seconds for typical Q&A.
- **Concurrent Users**: Support 50 simultaneous investors without degradation.

### Reliability
- **Uptime**: 99.5% (acceptable for early-stage, investor-facing tool).
- **Data Backup**: Automated daily backups of Postgres database.
- **Error Logging**: Comprehensive logging via Replit's logging or external service (Sentry).

### Scalability
- **Database**: Postgres on Replit can handle 100+ investors easily; migrate to managed Postgres (e.g., Supabase, Neon) if needed.
- **Vertex AI**: Pay-per-query model scales automatically.
- **Spreadsheet Processing**: For very large files, consider server-side chunking or summary extraction.

### Usability
- **Accessibility**: WCAG 2.1 AA compliance (semantic HTML, keyboard navigation, screen reader support).
- **Browser Support**: Chrome, Safari, Firefox, Edge (latest 2 versions).
- **Mobile**: Usable on tablets; phone support in Phase 3.

### Security
- **Data Privacy**: No investor data shared with third parties (except necessary integrations like SendGrid for email).
- **Audit Trail**: Log all access attempts, document views, Amaya questions for compliance.
- **Password Storage**: Bcrypt with cost factor 12.
- **API Security**: All endpoints validate session tokens; rate limit all public endpoints.

---

## 10. Open Questions & Assumptions

### Open Questions
1. **Spreadsheet Viewer UX**: Do we allow basic Excel functions (like filtering) read-only, or strictly static view?
   - **Decision**: Static view for MVP; filtering in Phase 2 if needed.

2. **Amaya Training Data**: How often do we re-train/update Vertex AI data sources as new docs are added?
   - **Approach**: Weekly automated sync initially; move to real-time if critical.

3. **Meeting Scheduling**: Do we integrate with Calendly/Google Calendar API to auto-schedule, or manual?
   - **MVP**: Manual (Jan receives request, books manually). Phase 3: Explore Calendly integration.

4. **Document Permissions**: Do we ever restrict certain docs to certain investor types?
   - **Current Assumption**: All invited investors see all docs. If needed later, add `investor_tiers` and `document_access` tables.

5. **Spreadsheet Security**: How do we prevent investors from extracting proprietary models?
   - **Mitigation**: 
     - Watermark sensitive sheets with investor email.
     - Disable download buttons in viewer.
     - Log all access.
     - Legal NDA in invitation email.

### Assumptions
- **Investors will primarily access from desktop** (laptops in office/home). Mobile is secondary.
- **Jan/Tony will manually curate and update Notion document database**; sync script just mirrors it.
- **Google Workspace is already set up** with Drive and Sheets for document storage.
- **Vertex AI Agent Builder is available** and Tony/Jan have access to configure it.
- **Replit environment is sufficient** for MVP; we'll migrate hosting only if scaling demands it.
- **Budget**: Acceptable to pay for:
  - Replit Pro/Teams plan (~$20-50/month)
  - Google Cloud (Vertex AI usage, estimated ~$100-300/month during fundraising)
  - SendGrid (free tier or ~$20/month)
  - Notion, Slack, Drive (already covered by Sparq's existing subscriptions)

---

## 11. Success Criteria & KPIs

### Product Launch (End of Phase 1)
- ✅ Portal deployed and accessible via custom domain (e.g., `investors.sparqgames.com`).
- ✅ 5 test investors successfully onboard and provide positive feedback.
- ✅ Amaya successfully answers 80% of test questions accurately.
- ✅ Zero critical security vulnerabilities.

### Post-Launch (30 Days)
- ✅ 15+ investors invited and onboarded.
- ✅ Average engagement score >60.
- ✅ 50+ Amaya questions asked with 85%+ answer accuracy.
- ✅ At least 5 meeting requests submitted.
- ✅ Jan/Tony report saving 10+ hours/week on repetitive investor Q&A.

### Fundraising Success (60 Days)
- ✅ 20+ investors onboarded.
- ✅ 8+ meeting requests from high-engagement investors.
- ✅ At least 3 term sheet discussions initiated with investors who heavily engaged with portal (especially financial models and spreadsheets).
- ✅ Positive investor testimonials about the portal experience.

---

## 12. Risks & Mitigation

| Risk | Impact | Probability | Mitigation |
|------|--------|-------------|------------|
| **Vertex AI fails to answer questions accurately** | High - undermines core value prop | Medium | - Extensive testing with real questions<br>- Fallback: "I'll escalate this to Jan"<br>- Continuous training data updates |
| **Investors uncomfortable with AI assistant** | Medium - some may prefer human interaction | Low | - Make Amaya optional, not mandatory<br>- Provide direct contact option<br>- Emphasize Amaya is augmenting, not replacing Jan |
| **Security breach / unauthorized access** | Critical - loss of investor trust | Low | - Robust auth with verification<br>- Rate limiting<br>- Regular security audits<br>- NDA enforcement |
| **Replit downtime during critical investor demo** | High - bad first impression | Low | - Monitor uptime<br>- Have backup plan (PDF deck)<br>- Consider redundant hosting in Phase 3 |
| **Spreadsheet parsing errors or slow rendering** | Medium - poor UX for financial docs | Medium | - Test with actual financial models early<br>- Optimize rendering (virtualization)<br>- Provide fallback download option if viewer fails |
| **Investors don't engage / prefer email attachments** | High - portal unused | Low | - Personal outreach from Jan explaining benefits<br>- Gamify with engagement scores visible to investor<br>- Showcase Amaya's value immediately in onboarding |
| **Data sync issues (Notion/Drive → Portal)** | Medium - stale content | Medium | - Automated monitoring and alerts<br>- Manual sync trigger in admin dashboard<br>- Clear "Last Updated" timestamps |

---

## 13. Appendix

### A. Competitor Analysis
Existing investor portal solutions (DocSend, Carta, PandaDoc):
- **Strengths**: Mature, feature-rich, strong analytics.
- **Weaknesses**: Generic, not AI-native, expensive, no contextual intelligence, poor spreadsheet support.
- **Sparq's Differentiation**: AI assistant trained on *our* materials, personalized recommendations, proactive engagement, superior spreadsheet viewing and referencing, built for our specific narrative (AI + sports + IP).

### B. Design Inspiration
- **Stripe Dashboard**: Clean, data-forward, professional.
- **Notion**: Familiar document browsing, seamless navigation.
- **Linear**: Modern, fast, great UX.
- **Google Sheets**: Inspiration for spreadsheet viewer UX.
- **ChatGPT Interface**: Conversational AI that feels helpful, not gimmicky.

### C. Sample Investor Email Invitation
```
Subject: Welcome to the Sparq Games Investor Portal

Hi [Investor Name],

Thanks for your interest in Sparq Games! We've prepared a personalized investor portal where you can explore our opportunity at your own pace.

Inside, you'll find:
✅ Comprehensive due diligence materials (pitch deck, financials, product roadmap, interactive spreadsheet models, and more)
✅ Amaya, your AI assistant trained on all our investor documents, ready to answer any questions
✅ Easy way to book time with our CEO, Jan Horsfall, when you're ready to dive deeper

Access the portal here: [Link]
Your temporary password: [Password]

(You'll be prompted to set a new password and verify your email on first login.)

Looking forward to exploring this opportunity with you!

— Tony Dye
Chief Innovation Officer, Sparq Games
```

---

## 14. Approval & Sign-Off

**Prepared By**: Tony Dye (CIO) + Perplexity AI
**Date**: December 6, 2025
**Version**: 1.0 (with In-App Spreadsheet Viewing)

**Approvals**:
- [ ] Jan Horsfall (CEO) - Product Vision & Business Requirements
- [ ] Tony Dye (CIO) - Technical Feasibility & AI Strategy  
- [ ] [Dev Lead TBD] - Implementation Feasibility

**Next Steps**:
1. ✅ Finalize PRD (this document)
2. ⏳ Create detailed implementation guide for Replit Agent v3
3. ⏳ Set up project in Replit with initial scaffolding
4. ⏳ Configure Notion databases for investor/meeting/document tracking
5. ⏳ Set up Google Vertex AI Agent Builder project
6. ⏳ Begin Phase 1 development

---

**End of PRD**