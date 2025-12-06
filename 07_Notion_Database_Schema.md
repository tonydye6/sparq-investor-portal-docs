# Notion Database Schema for Sparq Investor Portal

## Purpose

Define how to use your **existing Notion workspace** to store:
- Investor meta-info (for internal IR).
- Meeting requests.
- Document catalog used for content sync.

Notion is **not** used for auth; that lives in Postgres. Notion is a **CRM/IR layer** and a source of truth for document organization.

---

## 1. Databases Overview

Create or confirm these Notion databases in your existing workspace:

1. **Investor Directory** (for internal view)
2. **Meeting Requests** (from portal)
3. **Data Room Documents** (master catalog mirrored into Postgres)

Each should be a **Notion Database** (table view is easiest).

---

## 2. Investor Directory Database

**Name:** `Investor Directory`
**Purpose:** Track investors who have access to the portal and their engagement (mirrored periodically from Postgres).

**Properties:**

| Property Name       | Type        | Description                                  |
|---------------------|------------|----------------------------------------------|
| Full Name           | Title      | Investor full name                           |
| Email               | Email      | Email address                                |
| Organization        | Rich text  | Firm / company                               |
| Investment Focus    | Multi-select | Tags: AI/ML, Gaming, Sports/Entertainment, Web3/Blockchain, Licensing/IP, Fintech, Other |
| Access Status       | Select     | `Active`, `Expired`, `Invited`               |
| Last Login          | Date       | Last login timestamp                         |
| Engagement Score    | Number     | 0–100 scalar from portal                     |
| Documents Viewed    | Number     | Count of docs viewed                         |
| Amaya Questions     | Number     | Count of Amaya questions asked               |
| Notes               | Rich text  | Manual notes from Sparq team                 |

**Usage:**
- The Replit backend may periodically sync:
  - `Last Login`, `Engagement Score`, `Documents Viewed`, `Amaya Questions`.
- This DB is primarily for you and Jan to see IR info in Notion.

---

## 3. Meeting Requests Database

**Name:** `Meeting Requests`
**Purpose:** Receive meeting requests initiated in the portal via Amaya or UI.

**Properties:**

| Property Name         | Type        | Description                                       |
|-----------------------|------------|---------------------------------------------------|
| Title                 | Title      | Auto: "Meeting – [Investor Name] – [Topic]"      |
| Investor Name         | Rich text  | Investor full name                                |
| Email                 | Email      | Investor email                                    |
| Organization          | Rich text  | Investor organization                             |
| Topic                 | Rich text  | Meeting topic                                     |
| Preferred Format      | Select     | `Video 30min`, `Phone 15min`, `In-person`        |
| Urgency               | Select     | `This Week`, `Next 2 Weeks`, `Flexible`          |
| Specific Questions    | Rich text  | Raw text from investor                            |
| Engagement Score      | Number     | From portal                                       |
| Documents Viewed      | Number     | Count at request time                             |
| Top Interests         | Multi-select | Tags used by portal (AI, Licensing, etc.)      |
| Status                | Select     | `Pending`, `Scheduled`, `Completed`, `Declined`  |
| Meeting Date          | Date       | Scheduled date/time                               |
| Meeting Link          | URL        | Zoom/Meet link                                    |
| Created               | Created time | Auto                                            |
| Notes                 | Rich text  | Internal notes (Jan or team)                     |

**Usage:**
- Portal:
  - Creates a page for each new request.
  - Sets initial `Status = Pending`.
- Jan/team:
  - Updates `Status`, `Meeting Date`, `Meeting Link`, `Notes`.

---

## 4. Data Room Documents Database

**Name:** `Investor Data Room – Documents`
**Purpose:** Master listing of all documents that should appear in the portal.

**Properties:**

| Property Name   | Type         | Description                                           |
|-----------------|-------------|-------------------------------------------------------|
| Title           | Title       | Document title                                        |
| Category        | Select      | 1 of 16 categories (Start Here, Financial Info, etc.)|
| Importance      | Select      | `Critical`, `Important`, `Optional`                  |
| File Type       | Select      | `PDF`, `Notion`, `Video`, `GDoc`, `Image`, `Spreadsheet` |
| Source URL      | URL         | Link to Notion page, Drive file, etc.                |
| Drive File ID   | Rich text   | For Google Drive/Sheets files                        |
| Last Updated    | Last edited time | Auto from Notion                                |
| Notes           | Rich text   | Optional notes                                       |
| Visible in VDR  | Checkbox    | If unchecked, do not show in portal                  |

**Category Options:**

- Start Here
- Corporate Overview & Deck
- Corporate Formation & Governance
- Financial Information & Cap Table
- Legal, Contracts & Compliance
- Product & Technology
- Market, Industry & Go-to-Market
- Traction & Customer Evidence
- Team & Human Resources
- College Sports IP & Licensing
- Web3 & Tokenomics
- AI Strategy & Capabilities
- Investor Documents
- Investor Relations & Communications
- Reference Library
- Concept Media

**File Type Options:**

- PDF
- Notion
- Video
- GDoc
- Image
- Spreadsheet

**Usage:**
- Sync script reads from this DB:
  - `Title`, `Category`, `Importance`, `File Type`, `Source URL`, `Drive File ID`.
- Mirrors it into Postgres `documents` table.

---

## 5. Prompt for Notion AI to Help Build Schema

You can use this as a prompt inside Notion AI on a blank page:

> You are helping me design three Notion databases for an investor data room:
>
> 1. A database called "Investor Directory" that tracks each investor with fields:
>    - Full Name (Title)
>    - Email (Email)
>    - Organization (Rich text)
>    - Investment Focus (Multi-select: AI/ML, Gaming, Sports/Entertainment, Web3/Blockchain, Licensing/IP, Fintech, Other)
>    - Access Status (Select: Active, Expired, Invited)
>    - Last Login (Date)
>    - Engagement Score (Number)
>    - Documents Viewed (Number)
>    - Amaya Questions (Number)
>    - Notes (Rich text)
>
> 2. A database called "Meeting Requests" that will receive meeting requests from an external app:
>    - Title (Title) – e.g., "Meeting – [Investor Name] – [Topic]"
>    - Investor Name (Rich text)
>    - Email (Email)
>    - Organization (Rich text)
>    - Topic (Rich text)
>    - Preferred Format (Select: Video 30min, Phone 15min, In-person)
>    - Urgency (Select: This Week, Next 2 Weeks, Flexible)
>    - Specific Questions (Rich text)
>    - Engagement Score (Number)
>    - Documents Viewed (Number)
>    - Top Interests (Multi-select)
>    - Status (Select: Pending, Scheduled, Completed, Declined)
>    - Meeting Date (Date)
>    - Meeting Link (URL)
>    - Created (Created time)
>    - Notes (Rich text)
>
> 3. A database called "Investor Data Room – Documents":
>    - Title (Title)
>    - Category (Select with 16 values: Start Here; Corporate Overview & Deck; Corporate Formation & Governance; Financial Information & Cap Table; Legal, Contracts & Compliance; Product & Technology; Market, Industry & Go-to-Market; Traction & Customer Evidence; Team & Human Resources; College Sports IP & Licensing; Web3 & Tokenomics; AI Strategy & Capabilities; Investor Documents; Investor Relations & Communications; Reference Library; Concept Media)
>    - Importance (Select: Critical, Important, Optional)
>    - File Type (Select: PDF, Notion, Video, GDoc, Image, Spreadsheet)
>    - Source URL (URL)
>    - Drive File ID (Rich text)
>    - Visible in VDR (Checkbox)
>    - Last Updated (Last edited time)
>    - Notes (Rich text)
>
> Please:
> - Create these 3 databases in this workspace.
> - Set the property types exactly as specified.
> - Do not add extra properties.
> - Present each database as a table in this page so I can verify the fields.

---

## 6. Notes

- We are using Notion for **internal-facing** views and as a content catalog, not as an auth store.
- The Replit backend is the source of truth for:
  - Passwords
  - Sessions
  - Investor behavioral analytics

---