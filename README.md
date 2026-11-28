<div align="center">

# 🧾 Invoice & Document Extraction Pipeline

### AI-Powered Invoice Intelligence · Structured Financial Data · Duplicate Detection · Anomaly Monitoring

<p>
  <img src="https://img.shields.io/badge/n8n-Workflow%20Automation-EA4B71?style=for-the-badge&logo=n8n&logoColor=white" alt="n8n" />
  <img src="https://img.shields.io/badge/Google%20Gemini-AI%20Extraction-4285F4?style=for-the-badge&logo=google&logoColor=white" alt="Google Gemini" />
  <img src="https://img.shields.io/badge/Google%20Sheets-Financial%20Ledger-34A853?style=for-the-badge&logo=googlesheets&logoColor=white" alt="Google Sheets" />
  <img src="https://img.shields.io/badge/Slack-Real--Time%20Alerts-4A154B?style=for-the-badge&logo=slack&logoColor=white" alt="Slack" />
  <img src="https://img.shields.io/badge/JavaScript-Data%20Logic-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript" />
</p>

**An n8n-based document intelligence workflow that transforms invoice and receipt text into structured financial records, evaluates duplicate and unusual transactions, and routes useful updates to Google Sheets and Slack.**

</div>

---

## 📌 Project Overview

The **Invoice & Document Extraction Pipeline** demonstrates an AI-assisted accounts-payable workflow built with n8n. It takes invoice or receipt content, validates the supplied document metadata, uses an AI extraction step to produce structured JSON, parses the response, and evaluates the resulting financial record before routing it to the appropriate destination.

Instead of treating every document as an unstructured block of text, the workflow converts its key information into a consistent record containing vendor details, invoice identifiers, dates, purchase-order information, line items, tax, currency, totals, and payment terms.

The workflow then applies two important finance-oriented checks:

- **Duplicate detection** compares the vendor, invoice number, and total against a configured reference ledger.
- **Anomaly detection** compares the document total with a configured vendor baseline and marks amounts that exceed the baseline threshold.

Each outcome follows a dedicated route, creating an auditable record in Google Sheets and sending a context-rich Slack notification where configured.

## 🖼️ Workflow Canvas

The following screenshot shows the exported n8n workflow and its connected decision paths.

<p align="center">
  <img src="workflow-overview.png" alt="Invoice and Document Extraction Pipeline n8n workflow overview" width="100%" />
</p>

---

## 🧭 End-to-End Architecture

The main execution path is designed left-to-right, from document intake through extraction, decision-making, persistence, and notification. Invalid inputs and unsuccessful extractions are routed into their own logging paths.

```mermaid
flowchart LR
    A([Manual Trigger]) --> B[Sample Invoices<br/>Demo Input]
    B --> C[Validate Input]
    C --> D{Input valid?}

    D -->|Yes| E[Gemini: Extract Fields]
    E --> F[Parse Extraction]
    F --> G{Extraction OK?}
    G -->|Yes| H[Detect Duplicates<br/>& Anomalies]
    H --> I{Duplicate?}

    I -->|No| J[Prepare Ledger Row]
    J --> K[(Google Sheets<br/>Invoice Ledger)]
    K --> L[Slack Finance Alert]

    I -->|Yes| M[Prepare Duplicate Row]
    M --> N[(Google Sheets<br/>Duplicate Invoices)]
    N --> O[Slack Duplicate Alert]

    D -->|No| P[Prepare Invalid Row]
    P --> Q[(Google Sheets<br/>Invalid Invoices)]

    G -->|No| R[Prepare Failure Row]
    R --> S[(Google Sheets<br/>Failed Extractions)]

    classDef intake fill:#1d4ed8,stroke:#60a5fa,color:#fff
    classDef ai fill:#6d28d9,stroke:#a78bfa,color:#fff
    classDef decision fill:#92400e,stroke:#fbbf24,color:#fff
    classDef store fill:#065f46,stroke:#34d399,color:#fff
    classDef alert fill:#7f1d1d,stroke:#f87171,color:#fff
    class A,B,C intake
    class E,F ai
    class D,G,I decision
    class K,N,Q,S store
    class L,O alert
```

### Workflow stages

| Stage | Processing layer | What happens | Result |
|---|---|---|---|
| **01 · Intake** | Manual trigger + sample data | Starts the workflow and supplies invoice/receipt records with extracted text and source metadata. | Individual document items |
| **02 · Input validation** | JavaScript + IF | Checks extracted-text length, file extension, file-size metadata, and sender email format. | Valid or rejected input |
| **03 · AI extraction** | Google Gemini node | Requests a structured JSON object for invoice and receipt fields. | AI-generated extraction response |
| **04 · Parsing** | JavaScript | Removes code fences, parses a JSON object, normalizes monetary values, and ensures `lineItems` is an array. | Structured document record |
| **05 · Financial checks** | JavaScript | Compares invoice identity and total with the configured duplicate reference; evaluates the amount against a vendor baseline. | Duplicate and anomaly flags |
| **06 · Outcome routing** | IF nodes | Separates normal records, duplicate records, invalid inputs, and extraction failures. | Dedicated processing paths |
| **07 · Persistence** | Google Sheets | Writes the corresponding row to the invoice ledger or an operational log. | Searchable spreadsheet records |
| **08 · Notifications** | Slack | Sends a finance summary or duplicate warning to the configured channel. | Operational visibility |

---

## ✨ Core Capabilities

<table>
  <tr>
    <td width="50%">
      <h3>🧠 AI-Powered Field Extraction</h3>
      Converts invoice and receipt text into structured JSON with vendor, invoice number, dates, purchase order, currency, line items, taxes, totals, and payment terms.
    </td>
    <td width="50%">
      <h3>🧾 Financial Record Normalization</h3>
      Parses the AI response, converts monetary strings into numeric values, and maintains a consistent line-item array for downstream processing.
    </td>
  </tr>
  <tr>
    <td>
      <h3>🔁 Duplicate Invoice Detection</h3>
      Evaluates vendor, invoice number, and total together, using a small monetary tolerance when comparing totals.
    </td>
    <td>
      <h3>📊 Vendor-Based Anomaly Signals</h3>
      Compares a document total with a configured vendor reference amount and calculates an anomaly ratio.
    </td>
  </tr>
  <tr>
    <td>
      <h3>📚 Google Sheets Persistence</h3>
      Separates normal ledger entries, duplicate records, invalid inputs, and failed extractions into purpose-specific worksheets.
    </td>
    <td>
      <h3>🔔 Slack Finance Notifications</h3>
      Delivers invoice summaries, totals, dates, line counts, AI confidence metadata, anomaly context, and duplicate warnings.
    </td>
  </tr>
</table>

## 🔬 Structured Extraction Schema

The AI extraction prompt requests a predictable JSON structure, making the extracted information suitable for validation, comparison, storage, and notification.

| Field | Description |
|---|---|
| `vendor` | Supplier or vendor name |
| `invoiceNumber` | Invoice or receipt identifier |
| `invoiceDate` / `dueDate` | Document date and payment due date |
| `billTo` | Customer or billed organization |
| `poNumber` | Purchase-order reference, when present |
| `currency` | Currency code requested by the extraction prompt |
| `lineItems` | Array of descriptions, quantities, unit prices, and totals |
| `subtotal` | Pre-tax subtotal |
| `tax` / `taxRate` | Tax amount and stated rate |
| `total` | Final document amount |
| `paymentTerms` | Terms such as Net 30, when present |
| `documentType` | `invoice` or `receipt` |

### Example output shape

```json
{
  "vendor": "Example Supplier",
  "invoiceNumber": "INV-2026-001",
  "invoiceDate": "2026-07-01",
  "dueDate": "2026-07-31",
  "billTo": "Example Company",
  "poNumber": "PO-1001",
  "currency": "USD",
  "lineItems": [
    {
      "description": "Service or product",
      "quantity": 1,
      "unitPrice": 420.00,
      "total": 420.00
    }
  ],
  "subtotal": 420.00,
  "tax": 34.65,
  "taxRate": "8.25%",
  "total": 454.65,
  "paymentTerms": "Net 30",
  "documentType": "invoice"
}
```

*The example above illustrates the requested data structure; it is not presented as a recorded production result.*

---

## 🧮 Decision Logic: Duplicate & Anomaly Evaluation

After successful extraction, the workflow evaluates the parsed record before choosing its destination.

```mermaid
flowchart LR
    A[Parsed invoice record] --> B[Detect Duplicates & Anomalies]
    B --> C[Calculate duplicate match and vendor anomaly ratio]
    C --> D{Duplicate match?}
    D -->|Yes| E[Prepare duplicate record]
    E --> F[(Duplicate Invoices sheet)]
    F --> G[Slack duplicate alert]
    D -->|No| H[Prepare ledger row with anomaly flag]
    H --> I[(Invoice Ledger sheet)]
    I --> J[Slack finance alert with normal/anomaly status]
```

### Rules encoded in the current workflow

| Check | Current implementation |
|---|---|
| Input text | `extractedText` must contain more than 50 characters. |
| File extension | The input metadata validator accepts `.pdf`, `.png`, `.jpg`, and `.jpeg`. |
| File-size metadata | `fileSizeKB` must be no greater than 10,240 KB. |
| Sender format | The `from` field must match the workflow's email-format check. |
| Extraction acceptance | The parser requires a usable JSON object with a vendor and a `total` field. |
| Numeric normalization | String values for `subtotal`, `tax`, and `total` are parsed into numbers. |
| Duplicate identity | Vendor + invoice number + total difference below `0.01`. |
| Anomaly threshold | A document total greater than 2× the configured vendor average is marked as an anomaly. |
| AI confidence metadata | The current code assigns `0.93` when vendor, invoice number, and a positive total are present; otherwise it assigns `0.60`. This is a workflow heuristic, not a calibrated probability. |

The duplicate reference records and vendor averages are currently defined inside the demo Code node. The code comments describe replacing these values with a Google Sheets ledger lookup and a rolling vendor average for a connected deployment.

---

## 📊 Google Sheets Data Architecture

The workflow separates finance records from processing outcomes. Each route prepares a purpose-specific row before writing it to the corresponding worksheet.

| Worksheet | Purpose | Typical information |
|---|---|---|
| **Invoice Ledger** | Store non-duplicate extracted documents | Vendor, invoice number, dates, currency, line-item count, subtotal, tax, total, PO, terms, confidence metadata, anomaly flag, and source details |
| **Duplicate Invoices** | Record duplicate matches | Vendor, invoice number, total, source email, source file, event key, and processing status |
| **Failed Extractions** | Record unsuccessful AI extraction/parsing | Source email, source file, error description, confidence metadata, timestamp, and event key |
| **Invalid Invoices** | Record input-validation rejections | File name, rejection reason, timestamp, workflow, and event key |

### Ledger and event identity

Each sample record receives an `EventKey` in the format `invoice:<emailId>`. This gives each supplied demo item a traceable workflow identifier that is carried into its processing and logging path.

---

## 🔔 Slack Notification Design

### Finance alert

The normal ledger route sends a message to the configured finance Slack channel. The message includes:

- Vendor and invoice number
- Currency and extracted total
- Invoice date, due date, and purchase-order number
- Number of extracted line items
- AI confidence metadata
- Normal/anomaly status and the anomaly ratio when applicable

### Duplicate alert

The duplicate route sends a dedicated warning containing the vendor, invoice number, amount, source email, and source file. It directs the finance team to review the matching entry in the **Duplicate Invoices** worksheet.

---

## 🧩 n8n Node Inventory

The exported workflow contains **19 nodes** connected across the intake, validation, AI extraction, financial decision, logging, and notification stages.

| # | Node | Responsibility |
|---:|---|---|
| 01 | `Manual Trigger` | Starts a manual execution. |
| 02 | `Sample Invoices (Demo)` | Supplies three illustrative invoice/receipt records with pre-extracted text. |
| 03 | `Validate Input` | Validates document text and source metadata. |
| 04 | `Input Valid?` | Routes valid and rejected inputs. |
| 05 | `Gemini: Extract Fields` | Requests structured invoice/receipt fields from the configured AI model. |
| 06 | `Parse Extraction` | Parses and normalizes the model output. |
| 07 | `Extraction OK?` | Routes successfully parsed and failed extractions. |
| 08 | `Detect Duplicates & Anomalies` | Evaluates duplicate and vendor-baseline conditions. |
| 09 | `Duplicate?` | Selects duplicate or standard ledger processing. |
| 10 | `Prepare Ledger Row` | Maps a standard financial record into ledger columns. |
| 11 | `Sheets: Append Ledger` | Appends the record to `Invoice Ledger`. |
| 12 | `Slack: #finance Alert` | Sends the invoice summary to Slack. |
| 13 | `Prepare Dup Row` | Prepares a duplicate-event record. |
| 14 | `Sheets: Log Duplicate` | Appends the record to `Duplicate Invoices`. |
| 15 | `Slack: Duplicate Alert` | Sends a duplicate warning to Slack. |
| 16 | `Prepare Fail Row` | Prepares an extraction-failure record. |
| 17 | `Sheets: Log Failed` | Appends the record to `Failed Extractions`. |
| 18 | `Prepare Invalid Row` | Prepares an invalid-input record. |
| 19 | `Sheets: Log Invalid` | Appends the record to `Invalid Invoices`. |

---

## 🛠️ Technology Stack

| Technology | Role in the workflow |
|---|---|
| **n8n** | Workflow orchestration, node connections, conditional routing, and execution control |
| **Google Gemini integration** | AI-assisted invoice and receipt field extraction |
| **Gemma 4 31B IT model ID** | Model ID configured in the exported AI node: `models/gemma-4-31b-it` |
| **JavaScript** | Input validation, JSON parsing, numeric normalization, duplicate comparison, anomaly calculation, and row preparation |
| **Google Sheets** | Financial ledger and operational event logs |
| **Slack** | Finance summaries and duplicate notifications |
| **JSON** | Portable n8n workflow export format |

---

## ⚙️ Setup & Configuration

### 1 · Import the workflow

1. Download the n8n workflow JSON from this repository.
2. Open your n8n workspace.
3. Import the JSON workflow into n8n.
4. Review the imported nodes and reconnect the service credentials in your own workspace.

### 2 · Configure Google Sheets

Connect a Google Sheets account with edit access and prepare a spreadsheet with these worksheet names:

```text
Invoice Ledger
Duplicate Invoices
Failed Extractions
Invalid Invoices
```

The Google Sheets nodes use these destinations for the corresponding processing outcomes. Confirm that the spreadsheet document reference and worksheet names point to your own finance workspace.

### 3 · Configure Slack

Connect a Slack OAuth credential and select the intended finance channel for both notification nodes. The standard finance alert and duplicate warning are configured as separate messages, so they can be reviewed independently.

### 4 · Review the AI extraction node

The exported AI node is configured with the model ID `models/gemma-4-31b-it`. Select or reconnect an available model through your n8n AI provider credentials, then verify that the model returns the JSON structure expected by `Parse Extraction`.

### 5 · Review the sample input

The `Sample Invoices (Demo)` Code node contains three illustrative records: two distinct documents and a repeated hosting invoice example. It supplies `extractedText` directly, representing text that would have been obtained from a document extraction stage.

### 6 · Execute and activate

The exported workflow is saved with `active: false`. Run it manually in n8n after configuring your own credentials and destinations. Activate it only when the connected services and workflow behavior have been reviewed in your environment.

---

## 🔄 Document Intake Integration Path

The current exported canvas begins with a manual trigger and a sample-data Code node. Its comments outline a natural connected-ingestion path for a deployment that receives real attachments:

```mermaid
flowchart LR
    A[Incoming invoice email] --> B[Gmail Trigger]
    B --> C[Download PDF attachment]
    C --> D[PDF text extraction or Gemini Vision]
    D --> E[Populate extractedText + source metadata]
    E --> F[Existing n8n validation and extraction pipeline]
```

This diagram describes the integration path noted in the workflow's sample-input code comments. The Gmail Trigger, attachment download, and PDF/OCR extraction steps are not nodes in the current 19-node export; the existing pipeline starts from sample text supplied by `Sample Invoices (Demo)`.

---

## 🔐 Operational & Data Handling Notes

- Store API credentials and OAuth connections in n8n credentials; do not commit tokens or secrets to the repository.
- Use a finance Google Sheet with access limited to the people who need invoice information.
- Treat extracted invoice fields as data to be reviewed in context, especially before making payment or accounting decisions.
- The workflow records and notifies; no payment execution node is part of this exported workflow.
- The sample invoice and receipt text is illustrative demonstration data, not a live company finance feed.

---

## 📁 Repository Structure

```text
.
├── README.md
├── workflow-overview.png
└── Invoice & Document Extraction Pipeline.json
```

---

## 🚀 Project Focus

**AI Automation** · **Invoice Processing** · **Document Intelligence** · **Financial Data Extraction** · **Duplicate Detection** · **Anomaly Monitoring** · **n8n Workflow Engineering**

<div align="center">

**Built with n8n to demonstrate practical AI-powered document processing and finance workflow automation.**

</div>
