# Sparq Investor Portal - Technical Documentation

Complete technical documentation for building the Sparq Games Investor Portal with **in-app spreadsheet viewing support**.

## 📋 Overview

This repository contains all specifications needed to build a secure, AI-native investor data room for Sparq Games. The portal enables investors to explore due diligence materials through an intuitive interface with AI assistance (Amaya) and **native spreadsheet viewing capabilities** - no downloads required.

## 🗂️ Documentation Structure

### Core Documents

1. **[01_PRD.md](01_PRD.md)** - Product Requirements Document
   - Complete product vision and requirements
   - **In-app spreadsheet viewing** specifications
   - User flows and success metrics
   - **Start here** for product understanding

2. **[02_Implementation_Guide_Part1.md](02_Implementation_Guide_Part1.md)** - Backend & Data Model
   - Database schema (Postgres via Drizzle)
   - Authentication system
   - **Spreadsheet metadata handling**
   - Session management

3. **[03_Implementation_Guide_Part2.md](03_Implementation_Guide_Part2.md)** - APIs & Integrations
   - REST API specifications
   - Notion, Drive, Sheets integrations
   - **Amaya backend with spreadsheet intelligence**
   - Meeting request flows

4. **[04_Implementation_Guide_Part3.md](04_Implementation_Guide_Part3.md)** - Frontend & Sync
   - UI components and layout
   - **SpreadsheetViewer component** specifications
   - Content sync automation
   - View tracking

### Setup & Configuration

5. **[05_Replit_Agent_Prompt.md](05_Replit_Agent_Prompt.md)** - Replit Agent Instructions
   - **Use this to prompt Replit Agent v3** to build the portal
   - References all other documentation
   - Build order and priorities

6. **[06_Vertex_AI_Setup_Walkthrough.md](06_Vertex_AI_Setup_Walkthrough.md)** - AI Setup Guide
   - Step-by-step Vertex AI Agent Builder configuration
   - Service account setup
   - Data source connections (including spreadsheets)
   - Manual walkthrough for Tony/team

7. **[07_Notion_Database_Schema.md](07_Notion_Database_Schema.md)** - Notion Configuration
   - Investor Directory database
   - Meeting Requests database
   - Documents catalog database
   - Property definitions and usage

8. **[12_Environment_Setup.md](12_Environment_Setup.md)** - Environment Variables
   - Required environment variables
   - API keys and secrets
   - Configuration checklist

### Design & UX

9. **[08_UX_UI_Specification.md](08_UX_UI_Specification.md)** - Design Specifications
   - Layout patterns (Option C: left nav + center + right Amaya)
   - Component specifications
   - **Spreadsheet viewer UX guidelines**
   - Color, typography, brand

10. **[09_Wireframes.md](09_Wireframes.md)** - Text Wireframes
    - ASCII wireframes for all key screens
    - Layout references
    - Component positioning

### Feature Specifications

11. **[10_Amaya_Specification.md](10_Amaya_Specification.md)** - AI Assistant Details
    - Amaya personality and behavior
    - **Spreadsheet-aware Q&A capabilities**
    - System prompts
    - Integration patterns

12. **[11_API_Reference.md](11_API_Reference.md)** - API Documentation
    - Complete API endpoint reference
    - Request/response formats
    - **Spreadsheet-specific API responses**
    - Error handling

## 🚀 Quick Start

### For Building with Replit Agent v3

1. **Read**: [01_PRD.md](01_PRD.md) to understand what you're building
2. **Copy**: The entire content of [05_Replit_Agent_Prompt.md](05_Replit_Agent_Prompt.md)
3. **Paste**: Into Replit Agent v3 chat as your initial instruction
4. **Upload**: All 12 documentation files to your Replit project
5. **Configure**: Follow [12_Environment_Setup.md](12_Environment_Setup.md) for secrets/env vars

Replit Agent will reference these docs automatically during the build.

### For Manual Development

1. **Architecture**: Read Implementation Guides (02, 03, 04) in order
2. **Design**: Review UX/UI Spec (08) and Wireframes (09)
3. **Integrations**: 
   - Set up Notion databases per [07_Notion_Database_Schema.md](07_Notion_Database_Schema.md)
   - Configure Vertex AI per [06_Vertex_AI_Setup_Walkthrough.md](06_Vertex_AI_Setup_Walkthrough.md)
4. **Development**: Reference [11_API_Reference.md](11_API_Reference.md) for endpoints
5. **AI Features**: Implement per [10_Amaya_Specification.md](10_Amaya_Specification.md)

## 🔑 Key Features

### In-App Spreadsheet Viewing
The portal includes **native spreadsheet viewing** capabilities:
- ✅ View Excel (.xlsx), CSV, and Google Sheets without downloads
- ✅ Sheet tab navigation for multi-sheet workbooks
- ✅ Cell selection and formula bar display
- ✅ Zoom controls and responsive scrolling
- ✅ Amaya can reference specific sheets and cells in answers

### AI Assistant (Amaya)
- Answers questions about Sparq's documents
- **Understands spreadsheet data** (financial models, cap tables)
- Recommends relevant documents based on investor profile
- Facilitates meeting requests with context

### Engagement Analytics
- Track document views (including spreadsheet interactions)
- Compute engagement scores (0-100)
- Identify hot/warm/cold investor leads
- Admin dashboard for IR team

## 📚 Technical Stack

- **Frontend**: Next.js 14+ (App Router), React, TypeScript, Tailwind CSS
- **Backend**: Next.js API routes (serverless)
- **Database**: PostgreSQL (Replit Postgres) + Drizzle ORM
- **Auth**: JWT sessions, bcrypt, email verification
- **AI**: Google Vertex AI Agent Builder
- **Integrations**: Notion API, Google Drive API, Google Sheets API, Slack, SendGrid
- **Hosting**: Replit

## 🗄️ Database Schema Highlights

Key tables:
- `investors` - User accounts with profiles
- `documents` - All data room docs (includes `file_type='spreadsheet'`)
- `document_views` - Engagement tracking
- `conversations` - Amaya chat history
- `meeting_requests` - Investor → CEO meeting queue
- `sessions` - Auth sessions

See [02_Implementation_Guide_Part1.md](02_Implementation_Guide_Part1.md) for complete schema.

## 🔐 Security Features

- Email + password authentication with verification
- Rate limiting (5 failed attempts/hour)
- JWT sessions with HTTP-only cookies
- Time-limited access (30-day rolling window)
- Bcrypt password hashing (cost factor 12)
- HTTPS enforcement
- Secrets management via environment variables

## 📊 Engagement Scoring Algorithm

```
Base Score = 0
+ 5 points per critical document viewed
+ 3 points per important document viewed
+ 1 point per optional document viewed
+ 10 points for viewing spreadsheet models (>5 minutes)
+ 2 points per Amaya question (max 20)
+ 15 points for meeting request
+ 10 points for 3+ return visits
Cap at 100
```

## 🎯 MVP Scope (Phase 1)

**Week 1-3 deliverables**:
- ✅ Auth (login, verification)
- ✅ Document browsing (16 categories)
- ✅ In-app viewers: PDF, Notion, Video, **Spreadsheet**
- ✅ Amaya Q&A (basic)
- ✅ Meeting request form
- ✅ Basic engagement tracking
- ✅ Admin dashboard

See [01_PRD.md](01_PRD.md) Section 8 for full phasing plan.

## 📖 Document Categories (16 Total)

1. Start Here
2. Corporate Overview & Deck
3. Corporate Formation & Governance
4. **Financial Information & Cap Table** (spreadsheets)
5. Legal, Contracts & Compliance
6. Product & Technology
7. Market, Industry & Go-to-Market
8. Traction & Customer Evidence
9. Team & Human Resources
10. College Sports IP & Licensing
11. Web3 & Tokenomics
12. AI Strategy & Capabilities
13. Investor Documents
14. Investor Relations & Communications
15. Reference Library
16. Concept Media

## 🤖 Amaya (AI Assistant) Capabilities

**What Amaya can do**:
- Answer questions about Sparq's business, technology, market
- **Reference specific spreadsheet cells** (e.g., "Sheet: P&L, Cell E15")
- Recommend documents based on investor interests
- Collect meeting request details conversationally
- Provide contextual summaries of complex documents

**Example interaction**:
> Investor: "What's your Year 3 revenue projection?"
> 
> Amaya: "According to our 5-Year Financial Model (Sheet: P&L, Cell F12), Year 3 revenue is projected at $47.2M, driven primarily by Crown U (68% of revenue). [View in spreadsheet →]"

See [10_Amaya_Specification.md](10_Amaya_Specification.md) for complete behavior spec.

## 🔄 Content Sync Process

Automated sync from Notion → Postgres:
- Daily scheduled job (or manual trigger)
- Fetches from "Investor Data Room - Documents" Notion database
- **Extracts spreadsheet metadata** (sheet names, row/column counts)
- Updates document list and metadata

See [04_Implementation_Guide_Part3.md](04_Implementation_Guide_Part3.md) for implementation details.

## 📈 Admin Dashboard Features

**Investor Overview**:
- List with engagement scores and Hot/Warm/Cold tiers
- Last activity timestamps
- Document view counts
- Amaya interaction stats

**Document Analytics**:
- Most/least viewed documents
- **Spreadsheet engagement metrics**
- Average time per doc type

**Meeting Queue**:
- All meeting requests with status
- Sort by urgency or engagement score

## 🛠️ Development Workflow

### Using Replit Agent v3

```bash
# 1. Create new Replit project
# 2. Enable Postgres add-on
# 3. Upload all .md files from this repo
# 4. Copy content of 05_Replit_Agent_Prompt.md
# 5. Paste into Replit Agent chat
# 6. Agent will build following the specs
```

### Manual Development

```bash
# 1. Set up Next.js project
npx create-next-app@latest sparq-investor-portal --typescript --tailwind --app

# 2. Install dependencies
npm install drizzle-orm postgres bcrypt jsonwebtoken
npm install -D drizzle-kit

# 3. Configure environment variables (see 12_Environment_Setup.md)

# 4. Initialize database
npx drizzle-kit generate
npx drizzle-kit migrate

# 5. Build following implementation guides
```

## 🧪 Testing Checklist

### Authentication
- [ ] Email/password login works
- [ ] Email verification code sent and validated
- [ ] Rate limiting prevents brute force
- [ ] Sessions expire after 24 hours
- [ ] Access expires after 30 days

### Document Viewing
- [ ] PDFs render correctly
- [ ] Notion pages embed properly
- [ ] Videos play inline
- [ ] **Spreadsheets display with sheet tabs**
- [ ] **Cell selection works in spreadsheet viewer**
- [ ] View tracking records duration and completion

### Amaya
- [ ] Responds to basic questions
- [ ] **References spreadsheet data with sheet/cell citations**
- [ ] Recommends relevant documents
- [ ] Meeting request flow works end-to-end

### Admin Dashboard
- [ ] Investor list displays with engagement scores
- [ ] Document analytics show view counts
- [ ] Meeting requests table functional

## 🐛 Troubleshooting

### Spreadsheet viewer not loading
- Check Google Sheets API is enabled
- Verify Drive API permissions
- Ensure source_url is publicly accessible or authenticated

### Amaya not answering spreadsheet questions
- Confirm spreadsheet metadata is indexed in Vertex AI
- Check data source sync in Agent Builder
- Review system prompt includes spreadsheet instructions

### Content sync failing
- Verify Notion API key in environment
- Check "Documents" database exists with correct schema
- Review sync_logs table for error details

## 📞 Support & Contact

**Product Owner**: Tony Dye (CIO, Sparq Games)
**Documentation Version**: 1.0 (with In-App Spreadsheet Viewing)
**Last Updated**: December 6, 2025

## 📝 License

Proprietary - Sparq Games Inc.
All rights reserved.

---

**Ready to build?** Start with [05_Replit_Agent_Prompt.md](05_Replit_Agent_Prompt.md) 🚀