# Vertex AI Agent Builder Setup – Amaya

## Goal

Set up **Amaya**, Sparq's AI assistant, using **Google Vertex AI Agent Builder**, so the Replit app can call a single backend function (e.g. `queryAmaya()`) and get grounded answers based on your investor documents, including spreadsheet content.

This doc is a **manual checklist/walkthrough** for you (Tony) outside Replit.

---

## 1. Prerequisites

- Google Workspace admin for `sparqgames.com`.
- A Google Cloud account (GCP) linked to your email.
- Billing enabled on the GCP project.

---

## 2. Create/Configure Google Cloud Project

1. Go to Google Cloud Console.
2. Create a new project, e.g. `sparq-investor-portal`.
3. Make sure billing is enabled for this project.
4. Note the **Project ID** (e.g. `sparq-investor-portal-123456`).

---

## 3. Enable Required APIs

In Cloud Console, for your project:

- Vertex AI API
- Vertex AI Search / Agent Builder
- Cloud Storage
- Google Drive API
- Google Sheets API (if using live Sheets)
- Secret Manager (optional, but recommended)

Steps:
1. In the left menu, click "APIs & Services" → "Library".
2. Search for each API and click "Enable".

---

## 4. Service Account for Replit

You need a service account key to allow the Replit backend to talk to Vertex AI and, optionally, Drive/Sheets.

1. In Cloud Console, go to "IAM & Admin" → "Service Accounts".
2. Create a new service account:
   - Name: `sparq-investor-portal-sa`
3. Grant roles:
   - `Vertex AI User`
   - `Storage Object Viewer` (for GCS, if you store docs there)
   - `Drive Reader` or `Drive API` appropriate scopes (if needed)
4. After creation, click the service account → "Keys" → "Add key" → JSON.
5. Download the JSON file.
6. In Replit:
   - Open your project.
   - Go to "Secrets" or environment settings.
   - Add a secret like `GOOGLE_APPLICATION_CREDENTIALS_JSON` and paste the entire JSON content as a single string.
   - Also set `GOOGLE_CLOUD_PROJECT_ID` equal to your project ID.

---

## 5. Agent Builder – Create Amaya

1. In Cloud Console, go to "Vertex AI" → "Agent Builder".
2. Click "Create Agent".
3. Name it: `Amaya – Sparq Investor Assistant`.
4. Description: "Answers investor questions about Sparq Games, its AI strategy, financials, licensing, and documents."
5. Choose "Chat" experience.
6. Configure:
   - Default language: English.
   - Safety settings: allow business/finance content.

---

## 6. Connect Data Sources

You want Amaya to be grounded in:
- Notion-exported content (PDF/HTML)
- Google Drive docs (PDFs, slides)
- Spreadsheets (Excel/Sheets)

### 6.1 Option A – Drive as Primary Source

Upload documents into a dedicated Drive folder like:
- `/Sparq Investor Data Room/`

Ensure documents are:
- Shared in a way the service account can read (or in a shared drive)

In Agent Builder:
1. Add a "Data Store".
2. Choose "Enterprise data" or similar.
3. Connect to Google Drive and select the folder.
4. Let Agent Builder index the documents.

### 6.2 Option B – GCS + Static Exports (Advanced)

Alternatively, you can export from Notion and Drive to Google Cloud Storage (GCS bucket) and have Agent Builder index from there. Only do this if you already use GCS heavily.

---

## 7. Configure Grounding Behavior

In Agent Builder:
- Enable "Use documents as grounding".
- Configure:
  - "Cite sources" / "Show references".
  - Response style: professional, concise, always cite specific docs.
- Optionally, fine-tune instructions:
  - "You are Amaya, AI assistant for Sparq Games…"
  - "You must not fabricate company financials; if unknown, say you'll defer to Jan."

---

## 8. Get Agent Endpoint Details

You need:
- Agent ID
- Region (e.g. `us-central1`)

From Agent Builder:
- Find your agent's deployment and note:
  - Agent resource name or ID.
  - REST endpoint.

In Replit environment, set:
- `VERTEX_AI_AGENT_ID`
- `VERTEX_AI_LOCATION` (e.g. `us-central1`)

---

## 9. Test Interactively in Console

Before wiring to Replit:
1. Test Amaya inside Agent Builder.
2. Ask questions like:
   - "What is Sparq Games?"
   - "Explain the CLC partnership."
   - "What is Year 3 revenue in the financial model?"
3. Confirm:
   - Answers reference your docs.
   - Spreadsheet-related questions work (even if just citing the model generally).

---

## 10. Connect Replit Backend to Agent

In the Replit code (per implementation guides), ensure:
- `lib/integrations/vertex-ai.ts` uses the Vertex client with:
  - `projectId`
  - `location`
  - `agentId`
- The `queryAmaya()` function calls the Agent Builder chat API, passing:
  - User query
  - (Optionally) some context in the prompt (investor profile, etc.)

You will need to:
- Install `@google-cloud/vertexai` SDK (or use REST).
- Use the service account JSON from environment.

---

## 11. Security & Costs

- Monitor usage via Google Cloud Billing.
- Consider per-request caps.
- Restrict agent to your project.
- Ensure service account key is **never committed to Git** (Replit secrets only).

---

## 12. Iteration Loop

1. Ship MVP with basic Amaya.
2. Observe:
   - Common questions.
   - Failures.
3. Improve:
   - Add more documents or FAQs to data store.
   - Refine Amaya system prompt in Agent Builder.
4. Then move to more advanced behavior (structured tools, spreadsheets with explicit cell references, etc.).

---