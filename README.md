# prd-intern-traversia
# PRD: Bulk Catalog Import (v1)

Author: Aarnav Behl  
Date: June 2026  
Status: Draft for Review

---

# 4.1 One-line Summary

Allow vendors to upload a CSV file to create catalog items in bulk instead of manually entering items one at a time.

---

# 4.2 Problem and Who Has It

The primary user for this feature is a new vendor, typically a founder, operations manager, or catalog administrator at a supplier business.

After signing a contract and gaining access to the platform, vendors must manually enter every catalog item through a web form. Each item requires information such as title, description, price, currency, availability dates, images, and tags.

Based on current onboarding workflows, manual entry takes approximately three minutes per item. For a vendor with 80–200 items, onboarding can require several hours of repetitive work before their catalog is visible to resellers.

Three signals indicate this is a significant problem:

### 1. Onboarding Delays

The onboarding operations team reports that vendors typically take 4–8 weeks to move from contract-signed to fully live. The most common bottleneck is manual catalog entry.

### 2. Lost Revenue Opportunities

The sales team recently lost a prospective vendor who declined to re-enter approximately 180 inventory records manually. The absence of a bulk import capability directly impacted vendor acquisition.

### 3. Support Demand

Vendor Support has received more than 40 catalog-related tickets in the last 90 days from vendors asking how to import or synchronize spreadsheet data with the platform.

These signals suggest that vendors already maintain inventory information in spreadsheets and require a faster path to onboarding.

---

# 4.3 Success — How We'll Know v1 Worked

## Primary Metric

Median Time-to-Live Catalog

Measured from contract signing to the point where at least 80% of expected catalog items have been successfully imported and are available in Draft status.

### Target

Reduce median time-to-live catalog from 4–8 weeks to 5 business days or less within 90 days of launch.

This metric directly measures whether the feature solves the onboarding bottleneck.

---

## Secondary Metric

### Import Completion Rate

Formula:

Number of vendors who successfully complete an import

----------------------------------------------------

Number of vendors who start an import

### Target

At least 80% completion rate within 90 days of launch.

This metric helps identify whether vendors are successfully using the feature or abandoning the workflow.

---

## Guardrail Metric

Catalog setup-related support ticket volume should not increase after launch.

Ideally, support requests related to onboarding and catalog creation should decrease.

---

# 4.3.1 Assumptions

The following assumptions inform the v1 scope:

- Most vendors already maintain inventory data in spreadsheets.
- Typical vendor catalog size ranges from 20–200 items.
- Vendors can export CSV files from their current tools.
- Every item contains at least a title and price.
- Publicly accessible image URLs are available for many vendors.
- Existing item-creation APIs can be reused for bulk imports.

These assumptions should be validated through vendor interviews and monitored after launch.

---

# 4.4 Scope of v1

The objective of v1 is to deliver the smallest solution capable of significantly reducing onboarding effort.

Included functionality:

### Import from CSV Button

A new "Import from CSV" button appears on the vendor Items page next to the existing "Add Item" button.

---

### Downloadable CSV Template

Vendors can download a template containing supported columns:

- title
- description
- price
- currency
- inventory_window_start
- inventory_window_end
- tags
- image_url

Providing a template reduces formatting errors and support requests.

---

### Column Mapping

After upload, the platform reads the CSV header row and attempts to map vendor columns to platform fields.

- Exact matches are auto-mapped.
- Unrecognized fields can be mapped manually.
- Unused fields can be ignored.

---

### Row-Level Validation

Before import begins, every row is validated.

Checks include:

- Required fields present
- Valid price format
- Valid date format
- Supported currency values

The vendor receives a summary of valid and invalid rows.

---

### Partial Imports

Valid rows are imported even if some rows contain errors.

Invalid rows are skipped and included in an error report.

This approach avoids blocking large imports because of a small number of mistakes.

---

### Additive Imports Only

v1 only creates new catalog items.

Updating or overwriting existing items is not supported.

---

### Basic Duplicate Protection

The platform identifies potential duplicates using:

- Item Title
- Item Price

If both values match an existing item, the row is flagged and skipped.

The vendor receives a warning in the error report.

---

### Image URL Support

Vendors may provide publicly accessible image URLs.

If an image cannot be retrieved:

- The item is still imported.
- The image is omitted.
- A warning is recorded.

---

### Async Import Processing

- Imports containing 50 rows or fewer are processed synchronously.
- Larger imports are processed in the background.

Upon completion, vendors receive:

- In-app notification
- Email notification

---

### Analytics Instrumentation

The following events will be tracked:

| Event | Purpose |
|---------|----------|
| import_started | Measure adoption |
| mapping_completed | Measure progress |
| validation_completed | Measure validation success |
| validation_failed | Identify friction |
| import_submitted | Track intent |
| import_completed | Measure success |
| import_failed | Measure failures |
| error_report_downloaded | Understand issue resolution behavior |

---

# 4.4.1 Non-Functional Requirements

## Performance

- Validation of 500-row files should complete within 10 seconds.
- Synchronous imports should complete within 30 seconds.
- Async completion notifications should be sent within 2 minutes.

## Reliability

- Import operations should be idempotent where possible.
- Import history and error reports should remain available for 30 days.

## Security

- Uploaded files must be validated before processing.
- Imported text fields must be sanitized.
- Only authenticated vendors may access import history and error reports.

---

# 4.5 Explicitly Out of Scope for v1

The following capabilities are intentionally excluded:

### Updating Existing Items

Requires preview, conflict resolution, and rollback functionality.

Deferred to v2.

---

### Excel (.xlsx) Support

CSV export is available in all major spreadsheet tools.

Deferred until demand is validated.

---

### Google Sheets or Dropbox Synchronization

Requires OAuth integrations, scheduling infrastructure, and ongoing maintenance.

Deferred to future versions.

---

### Image File Uploads

ZIP uploads and bulk image processing introduce significant infrastructure complexity.

Deferred.

---

### Auto-Publish on Import

Imported items will default to Draft status.

Deferred until vendor demand is understood.

---

### Import Rollback

Bulk undo functionality is not included.

Imported items can be deleted manually through existing catalog management tools.

---

# 4.6 User Flow

### Step 1

Vendor navigates to the Items page.

They see a new Import from CSV button.

---

### Step 2

Vendor opens the import modal.

A downloadable CSV template is available.

---

### Step 3

Vendor uploads a CSV file.

v1 limits:

- Maximum file size: 5 MB
- Maximum row count: 500

---

### Step 4

Column Mapping Screen

The platform displays:

Your Column → Platform Field

The vendor reviews mappings and continues.

---

### Step 5

Validation Preview

Example:

"142 rows are ready to import. 3 rows contain errors."

The vendor may:

- Import valid rows immediately
- Download an error report and fix the file first

---

### Step 6

Import Execution

For small imports:

- Import completes immediately.

For larger imports:

- Processing occurs in the background.
- Vendor receives notification when complete.

---

### Step 7

Imported items appear as Drafts.

Vendors must explicitly review and publish them.

The cost of accidentally publishing hundreds of incorrect items is significantly higher than requiring one additional review step.

---

# 4.7 Edge Cases and Failure Modes

## 1. Duplicate Upload

A vendor uploads the same file multiple times.

Potential duplicates are detected using Title + Price matching.

Duplicate rows are skipped and reported.

---

## 2. Malformed CSV

Examples:

- Missing header row
- Invalid encoding
- Corrupted file

Upload is rejected before processing.

Error:

"We couldn't read this file. Please upload a valid UTF-8 CSV with a header row."

---

## 3. Async Job Failure

A background import may fail midway through processing.

Behavior:

- Successfully imported rows remain.
- Unprocessed rows are reported.
- Vendor receives an email summary.
- Vendor can re-upload remaining rows.

No rollback occurs.

---

## 4. File Exceeds Limits

Files larger than:

- 5 MB
- 500 rows

are rejected before processing.

Error:

"This file exceeds the current import limit. Please split the file and try again."

---

# 4.8 Open Questions

### Engineering

What is the maximum row count that can be processed synchronously while maintaining response times below 30 seconds?

---

### Vendor Research

When correcting import errors, do vendors prefer:

- Re-uploading the entire file
- Uploading only corrected rows

---

### Design

Should unrecognized columns be automatically ignored or explicitly reviewed by the vendor?

Current recommendation:

Auto-ignore with a summary notification.

---

### Product Leadership

Should auto-publish become an optional vendor setting in future releases?

---

### Onboarding Operations

How is Time-to-Live Catalog currently measured, and can it be tracked automatically after launch?

---

# 4.9 If We Need to Cut Scope Further

The first feature removed would be asynchronous processing.

v1 would:

- Support imports up to 50 rows
- Process all imports synchronously
- Require larger catalogs to be split into multiple uploads

This removes queueing infrastructure while still delivering significant onboarding value.

---

# 4.10 Launch Readiness Checklist

Before release:

- CSV template finalized
- Analytics events implemented
- Error report format reviewed by Vendor Support
- Success metric dashboard created
- End-to-end testing completed with files ranging from 20–500 rows
- Pilot conducted with 3–5 vendors
- Documentation and help-center content published

---

# Summary

Bulk Catalog Import (v1) enables vendors to upload inventory data through CSV files, reducing onboarding effort from weeks to days. The solution prioritizes ease of use, safe imports, partial failure handling, and measurable business impact while deliberately excluding higher-risk capabilities such as catalog updates, synchronization, and automatic publishing.