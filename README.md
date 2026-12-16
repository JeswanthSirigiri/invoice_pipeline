# Automated Invoice Ingestion Pipeline (n8n + Gemini + MySQL)

An automated, self-hosted **n8n** workflow that ingests PDF invoices via a web form, prevents duplicate processing using SHA-256 cryptographic hashing, extracts structured vendor and line-item data using **Google Gemini**, validates invoice totals, and stores records in **MySQL**.

---

## Tech Stack

- **Orchestration:** n8n (Self-Hosted via Docker)
- **AI Extraction:** Google Gemini (`gemini-3-flash-preview`) with Structured Output Parser
- **Database:** MySQL (`n8n_automation.processed_invoices`)
- **Trigger:** n8n Form Trigger (PDF upload)

---

## Repository Structure

```text
├── workflow/
│   └── hf_invoice_pipeline.json
├── database/
│   └── schema.sql
├── .gitignore
└── README.md



Form Trigger (Invoice_PDF)
  └─► If (application/pdf Check)
        ├─► Extract from File (PDF Text) ──┐
        └─► Crypto (SHA-256 File Hash) ────┼─► Merge ─► MySQL (Duplicate Check)
                                                           └─► If (duplicate_count == 0)
                                                                 └─► Basic LLM Chain (Gemini + JSON Schema)
                                                                       └─► MySQL Insert (VERIFIED / NEEDS_REVIEW)
