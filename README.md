# Automated-Three-Way-Invoice-Matching

An n8n-based financial control automation that performs automated Three-Way Invoice Matching across **Purchase Orders**, **Goods Receipts**, and **Incoming Invoices** stored in Google Sheets, detects discrepancies (duplicate invoices, missing POs, vendor mismatches, over-billed quantities, unit price variances, and total/tax mismatches), updates invoice statuses, writes an audit trail, and alerts the finance team via Gmail.

## Repository Structure

- `workflows/03_Three_Way_Invoice_Matching_Public.json` — Sanitized n8n workflow export ready for import.
- `screenshots/01_Three_Way_Invoice_Matching_Workflow.png` — End-to-end workflow execution overview.
- `screenshots/02_Invoice_Quantity_Discrepancy_INV9002.png` — Finance alert email for quantity variance (`INV-9002` / `PO-1002`).
- `screenshots/03_Invoice_Price_Discrepancy_INV9003.png` — Finance alert email for unit price and total variance (`INV-9003` / `PO-1003`).
- `screenshots/04_Invoice_Quantity_Discrepancy_INV9004.png` — Finance alert email for quantity variance (`INV-9004` / `PO-1001`).

## Google Sheets Schema

Configure a Google Sheets spreadsheet with the following four tabs:

| Sheet Name | Key Columns | Purpose |
| :--- | :--- | :--- |
| `Purchase_Orders` | `po_number`, `vendor_name`, `unit_price`, `tax_rate` | Authorized purchase order terms |
| `Goods_Receipts` | `po_number`, `received_qty` | Verified warehouse receipts |
| `Incoming_Invoices` | `invoice_number`, `po_number`, `vendor_name`, `billed_qty`, `billed_unit_price`, `billed_total_with_tax`, `finance_email`, `match_status`, `discrepancy_reason` | Invoices evaluated and updated by the batch |
| `Matching_Logs` | `timestamp`, `invoice_number`, `po_number`, `result`, `details` | Immutable matching audit log |

## Matching Logic Summary

- Processes invoices with `match_status === 'Pending'`.
- Flags duplicate invoice numbers already processed with a non-pending status.
- Verifies PO existence, vendor name alignment, cumulative billed quantity vs. received quantity, unit price equality, and total with tax (within a `0.5` tolerance).
- Sets `match_status` to `Matched - Ready for Payment` when all checks pass, or `On Hold - Discrepancy` when any rule fails.
- Triggers `Alert Finance Team` (Gmail) only when `is_matched` is `false`.

## Setup & Import in n8n

1. Import `workflows/03_Three_Way_Invoice_Matching_Public.json` into n8n.
2. Replace `YOUR_GOOGLE_SHEET_ID` in all Google Sheets nodes with your spreadsheet ID.
3. Attach your own **Google Sheets OAuth2** and **Gmail OAuth2** credentials to the corresponding nodes.
4. Run **Run Matching Batch** manually to verify results before scheduling if desired.

## Screenshots (Sanitized)

### Workflow Execution
![Three-Way Invoice Matching Workflow](screenshots/01_Three_Way_Invoice_Matching_Workflow.png)

### Discrepancy Alerts
![Quantity Discrepancy INV-9002](screenshots/02_Invoice_Quantity_Discrepancy_INV9002.png)
![Price Discrepancy INV-9003](screenshots/03_Invoice_Price_Discrepancy_INV9003.png)
![Quantity Discrepancy INV-9004](screenshots/04_Invoice_Quantity_Discrepancy_INV9004.png)
