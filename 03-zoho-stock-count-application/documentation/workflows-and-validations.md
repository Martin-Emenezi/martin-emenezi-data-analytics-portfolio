# Workflows and Validations
## Zoho Creator Stock Count Management Application

## 1. Overview

The Stock Count Management Application uses Zoho Creator workflows and Deluge scripting to enforce data-entry rules, automate calculations, manage audit decisions and support the correction of rejected stock-count records.

The workflow design combines form-level validations with report-level actions.

A key design decision was the use of **custom Report Workflows for approval and rejection**, rather than Zoho Creator's built-in Approval functionality.

This approach allows authorised auditors to review individual SKU records directly from the configured reports and update their Count Status through predefined report actions.

The principal workflow areas are:

- Form-level validation.
- Dynamic field behaviour.
- Inventory quantity aggregation.
- Submission and email receipts.
- Regional and Head Office audit actions.
- Rejection notifications and recount.
- Historical record preservation.

## 2. Form-Level Workflows and Validations

### 2.1 Dynamic Form Behaviour

The stock-count form uses conditional field behaviour based on the selected Business, Product and Stock Type.

For Tobacco stock counts, the form displays the Cigarette Code field and quantity fields for Cases, Rolls and Packs.

For non-Tobacco (BA) stock counts, the form displays the Lot Number field and quantity fields for Cartons and Bottles or Packs.

Additional fields are displayed when required. For example, selecting Customer Stock reveals the Customer Number field.

This ensures that counters are presented with the fields relevant to the stock-count category being submitted.

### 2.2 Tobacco Cigarette Code Validation

The application applies format validation to fresh Tobacco stock-count codes.

The validation rules include:

- The code must contain exactly eight characters.
- The fifth character must correspond to the last digit of the current or previous year.
- The sixth character must be an alphabetic character.
- The letters I and N–Z are not permitted.
- Only one alphabetic character is allowed in the code.

Additional positional checks include:

- The first two characters must be 10.
- The third and fourth characters must be a number between 01 and 30.
- The seventh character must be a number between 1 and 7.
- The eighth character must be a number between 0 and 9.

The application validates the code during entry and performs validation again at submission.

Non-fresh Tobacco stock, including Crushed and Damaged / Quarantined stock, is exempt from the fresh-stock code-format checks.

### 2.3 BA Lot Number Validation

For BA products, the counter enters the Lot Number as printed on the carton, bottle or pack.

The application requires the Lot Number to be provided for the applicable stock-count line.

### 2.4 Counter Email Validation

The Counter Email field captures the email address or addresses that should receive the stock-count submission receipt.

The application validates the email addresses against the approved company domains:

- badistribution.com
- greatbrandsng.com
- oda.com.ng
- maontech.com
- bat.com

Multiple email addresses can be entered using a semicolon as the separator.

Each address is checked individually. The validation is applied during entry and again when the form is submitted.

If an address does not meet the required format or approved-domain rule, the application displays an error message and prevents submission until the address is corrected.

### 2.5 Quantity Validation

The application requires the applicable quantity fields to be completed for each SKU line.

For Tobacco, the required units are Cases, Rolls and Packs.

For BA products, the required units are Cartons and Bottles or Packs.

Where a quantity is genuinely zero, the counter must enter 0 rather than leave the field blank.

At submission, the application checks for incomplete quantity entries and identifies the affected rows for correction.

### 2.6 Digital Signature Validation

The application requires three digital signatures before submission:

- Audit Monitor (AM).
- Sales Keeper (SK).
- BAT Representative.

The submission cannot be completed until all required signatures have been provided.

## 3. Automated Quantity Calculations

The application automates the consolidation of stock-count quantities to reduce manual calculations and improve consistency.

### 3.1 SKU Summary

The SKU Summary section consolidates the Item Count entries by SKU.

When multiple rows relate to the same SKU, their quantities are aggregated into the corresponding summary.

For Tobacco, the application also calculates Total SKU (Cases), converting Rolls and Packs into case-equivalent quantities.

### 3.2 Grand Total

The Grand Total section consolidates the SKU Summary into an overall stock-count figure.

The application automatically calculates the relevant quantity totals and the overall case-equivalent Grand Total.

These calculations allow counters to review the consolidated quantities before completing the submission.

## 4. Submission and Email Receipt Workflow

The application uses the Counter Email field to distribute a receipt of the submitted stock-count form.

Upon successful submission:

1. The application completes the submission process.
2. A stock-count receipt is generated.
3. The receipt is sent to the email address or addresses captured in the Counter Email field.
4. The receipt contains the stock-count details and the submitted SKU information.

Where multiple email addresses are supplied, each listed recipient receives a copy of the receipt.

This provides the counter and other designated recipients with a record of the submitted count.

## 5. Custom Report Workflows for Audit Approval and Rejection

### 5.1 Why Report Workflows Were Used

The application does not use Zoho Creator's built-in Approval functionality.

Instead, custom Report Workflows were configured to allow authorised auditors to approve or reject individual SKU records directly from the stock-count reports.

The report interface is configured with backend regional restrictions. Users do not perform their own filtering to locate records. They are presented with records within their assigned region of responsibility.

The auditor uses the Count Status action to change an individual record from Pending to either Approved or Rejected.

### 5.2 Approval Workflow

When an authorised auditor selects the approval action:

1. The record's Count Status is updated to Approved.
2. The application identifies the applicable reviewer through the Regional Auditors Master.
3. The Reviewer's name is recorded in the Reviewed By field.
4. The review timestamp is captured.
5. The record remains available in the stock-count report.

The approval logic distinguishes between Tobacco and non-Tobacco stock-count records and applies the configured regional and Head Office auditor responsibilities.

Approved stock-count records are eligible for downstream replication into Microsoft Dynamics.

### 5.3 Rejection Workflow

When an authorised auditor selects the rejection action:

1. The record's Count Status is updated to Rejected.
2. The application identifies the applicable auditor through the configured auditor master.
3. The reviewer is recorded in the Reviewed By field.
4. The review date and time are captured.
5. An Approval Remark is provided to explain the reason for rejection.
6. The rejection process triggers an email notification to the counter.

The Approval Remark provides the counter with the information required to identify and correct the rejected SKU entry.

### 5.4 Head Office Approval and Rejection Logic

The application includes specific Head Office audit logic.

For Tobacco stock counts, the configured GBNL Head Office audit responsibility covers records across regions.

For non-Tobacco stock counts, the configured BA Head Office Audit Manager handles the relevant records across regions.

The Deluge scripts use the Regional Auditors Master to identify the applicable reviewer and update the record's review information.

The rejection logic also includes a fallback mechanism for identifying the appropriate regional auditor where the preferred Head Office auditor record is not found.

### 5.5 Regional Audit Access

The stock-count reports are configured to separate records by region through backend filtering.

Auditors do not have to apply report filters manually.

Each user has access to records within their assigned regional responsibility, while the designated Head Office audit roles have the broader review responsibilities configured for their respective stock-count categories.

This arrangement supports controlled access and reduces the risk of unauthorised review or modification of records outside an auditor's responsibility.

## 6. Rejection, Recount and Resubmission Process

The rejection and recount mechanism is designed around individual SKU records rather than rejecting an entire stock-count submission whenever one line contains an error.

### 6.1 Error Identified After Submission

After submission, the counter receives the stock-count receipt by email.

If the counter identifies an input error when reviewing the receipt, the counter can email the Regional Audit Team and Head Office Audit Team to request a recount of the affected line.

The auditor then reviews the affected record and uses the report's rejection action where a recount is required.

### 6.2 Auditor Rejects an Individual SKU Record

When the auditor rejects the affected line:

- The original record is retained.
- Its Count Status changes to Rejected.
- The reviewer details and review timestamp are recorded.
- The Approval Remark provides the reason for rejection.
- A rejection email is generated for the counter.

The rejection notification provides the counter with the information needed to correct the affected SKU entry.

### 6.3 Counter Recounts and Resubmits

The counter opens the Stock Count Application link again and submits the corrected SKU information as a new record.

The new submission is assigned its own Record ID.

The original rejected record is not overwritten or deleted.

The corrected record retains the same Lot Number as the original rejected record, allowing both records to be associated with the same stock lot.

### 6.4 Multiple Rejected SKU Lines

Where multiple SKU lines contain errors, each affected line is rejected individually.

Each rejected line generates its own rejection notification, enabling the counter to identify and recount the affected SKU records.

This avoids the need to discard an entire stock-count submission because of errors in selected lines.

## 7. Historical Record Preservation and Audit Traceability

A key feature of the workflow design is the preservation of rejected records.

The application retains both the original rejected record and the subsequent corrected submission.

For example:

| Record ID | Lot Number | Count Status | Description |
|---|---|---|---|
| Original Record ID | Same Lot Number | Rejected | Original SKU entry containing an error |
| New Record ID | Same Lot Number | Pending / Approved | Corrected SKU entry submitted for review |

The Record ID distinguishes the original entry from the corrected submission, while the shared Lot Number provides a reference linking the two records to the same stock lot.

This approach provides:

- Historical visibility of rejected entries.
- Traceability of corrected submissions.
- Evidence of audit intervention.
- A record of reviewer actions.
- A basis for investigating recurring data-entry errors.

The application therefore preserves the audit trail instead of replacing the original information with corrected values.

## 8. Count Status Management

The application uses three principal Count Status values:

| Status | Meaning |
|---|---|
| Pending | The record has been submitted and is awaiting audit review. |
| Approved | The auditor has accepted the individual SKU record. |
| Rejected | The auditor has returned the individual SKU record for recount. |

The Count Status field provides a simple way to monitor the audit position of each stock-count line.

## 9. Workflow Design Summary

The workflow architecture combines automated data-entry controls with report-based audit actions.

| Workflow Area | Main Function |
|---|---|
| Dynamic Form Behaviour | Displays relevant fields based on Business, Product and Stock Type. |
| Lot / Cigarette Code Validation | Checks applicable stock identification codes. |
| Counter Email Validation | Restricts receipt recipients to approved company email domains. |
| Quantity Validation | Ensures applicable quantity fields are completed. |
| Digital Signature Validation | Requires the three designated sign-offs. |
| Quantity Aggregation | Consolidates SKU quantities and calculates totals. |
| Submission Receipt | Sends the stock-count receipt to the listed Counter Email addresses. |
| Report Approval Workflow | Updates individual records to Approved and captures reviewer details. |
| Report Rejection Workflow | Updates individual records to Rejected and captures the rejection details. |
| Recount Notification | Notifies counters of rejected SKU lines requiring correction. |
| Record Preservation | Retains rejected and corrected submissions as separate records. |

## 10. Conclusion

The workflow design transforms the Stock Count Management Application from a basic digital data-entry form into a controlled stock-count and audit-management process.

Through Deluge scripting, custom Report Workflows, automated notifications and record-level rejection handling, the application supports accurate stock capture, controlled regional review, correction of erroneous SKU entries and preservation of historical records.

The decision to retain rejected records and accept corrected submissions as new records is particularly important for audit traceability and downstream data integrity.
