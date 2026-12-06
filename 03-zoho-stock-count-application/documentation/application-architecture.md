# Application Architecture
## Zoho Creator Stock Count Management Application

## 1. Architecture Overview

The Stock Count Management Application is developed on Zoho Creator using a form-based architecture supported by master data forms, subforms, reports and Deluge-powered workflows.

The application is structured to support the complete stock-count lifecycle:

1. Master data management.
2. Stock-count data capture.
3. SKU-level inventory recording.
4. Automated quantity aggregation.
5. Digital sign-off and submission.
6. Regional audit review.
7. Approval, rejection and recount management.
8. Historical record preservation.

The architecture separates stock-count data entry from audit review and provides structured reporting for operational monitoring.

## 2. Application Components

The application consists of the following major components.

### 2.1 Master Data Forms

Master data forms provide the reference information used by the stock-count form and its associated workflows.

The identified master data components include:

| Master Data Form | Business Purpose |
|---|---|
| Regions | Maintains the regions used for stock-count classification. |
| Depots | Maintains depot information. |
| Products | Maintains the available product records. |
| Names / SKU Name | Provides the SKU and product-name reference information. |
| Depot Types | Maintains depot classifications such as C&C, C&C2, Depot and Warehouse. |
| Stock Types | Maintains stock classifications such as Fresh, Crushed, Damaged / Quarantined and Customer Stock. |
| Stock Count Users | Maintains the stock-count user reference records. |
| Business | Maintains business classifications, including Tobacco and BA businesses. |
| Regional Auditors Master | Maintains auditor information used in regional and Head Office review workflows. |
| Approval Status | Supports approval-status records used by the application. |
| Approval Status Master | Maintains approval-status reference information. |

These forms provide the reference data required to standardise stock-count submissions and support the application’s audit processes.

### 2.2 Main Stock Count Form

The main form, **Stock Count Application_V3**, is the primary data-entry interface.

It captures the stock-count header information, SKU-level quantities, calculated summaries and required digital signatures.

The form is organised into the following sections.

#### A. Header and Depot Information

Captures the information identifying the stock-count exercise:

- Stock Count User / Count Purpose.
- Date.
- Region.
- Location.
- Business.
- Product.
- Depot Type.
- Stock Type.
- Customer Number, where applicable.
- Counter Email.

The Location field is dependent on the selected Region.

The form also captures the user's location information as part of the submission process, subject to the device and browser granting location permission.

#### B. Item Count Subform

The Item Count subform captures individual SKU-level stock-count entries.

Each row represents a SKU being counted.

For Tobacco products, the subform captures:

- Counting Product.
- SKU Name.
- Cigarette Code.
- Quantity in Cases.
- Quantity in Rolls.
- Quantity in Packs.

For non-Tobacco (BA) products, the subform captures:

- Counting Product.
- SKU Name.
- Lot Number.
- Quantity in Cartons.
- Quantity in Bottles or Packs.

The fields displayed depend on the selected Business and Product.

The subform supports multiple SKU entries within one stock-count submission.

#### C. SKU Summary Subform

The SKU Summary section consolidates the quantities captured in the Item Count subform.

It groups entries by SKU and calculates the corresponding quantity totals.

For Tobacco, it includes:

- Total Cases.
- Total Rolls.
- Total Packs.
- Total SKU (Cases), expressed as a case-equivalent quantity.

For BA products, the applicable carton and bottle or pack quantities are summarised.

The summary is automatically populated and is not intended for manual counter entry.

#### D. Grand Total Section

The Grand Total section consolidates the overall stock-count quantities.

It provides the combined totals for the applicable quantity units and calculates the overall Grand Total in case-equivalent terms.

This provides a final summary of the stock-count submission before sign-off.

#### E. Digital Signature Section

The form captures three required digital signatures:

- AM Signature.
- SK Signature.
- BAT Rep Signature.

All three signatures are required before submission.

### 2.3 Stock Count Reporting Components

The application includes reports for operational review and audit processing.

The identified reporting components include:

- Stock Count Form Report.
- Stock Count Report.
- Stock Count Report-BA.
- Stock_Count_Report_Data and associated reporting views.

The reporting layer provides access to submitted stock-count records and the information required for audit review.

The stock-count report includes fields such as:

- Stock Count ID.
- Counter Email.
- Count Date.
- Stock Count User.
- Business.
- Region.
- Location.
- Depot Type.
- Stock Type.
- Customer Number, where applicable.
- Product.
- SKU Name.
- Cigarette Code or Lot Number.
- Quantity fields.
- Calculated totals.
- Captured Location.
- Device IP Address.
- Approval Remark.
- Reviewed By.
- Reviewed Date.
- Reviewed Time.
- Count Status.

The reports support the review of individual SKU records rather than treating an entire submission as one indivisible approval item.

## 3. Logical Data Flow

The application follows a structured flow from reference data selection through to stock-count submission and audit review.

### 3.1 Master Data to Stock Count Capture

The counter selects the applicable reference information from the master data components.

The selected Region determines the available Locations, while Business, Product and Stock Type selections determine the relevant SKU and quantity fields.

This ensures that the form presents the appropriate data-entry structure for the stock being counted.

### 3.2 Stock Count Capture to SKU Summary

The counter enters the individual SKU quantities in the Item Count subform.

The application uses the entered SKU information to populate the SKU Summary section.

Quantities are aggregated by SKU, and applicable case-equivalent calculations are performed automatically.

### 3.3 SKU Summary to Grand Total

The SKU Summary feeds the Grand Total section.

The application consolidates the stock quantities into an overall count summary for the submission.

### 3.4 Submission to Reporting

After the required fields, validations and digital signatures are completed, the counter submits the stock-count form.

The submitted information becomes available through the reporting components for subsequent audit review.

A submission receipt is also generated and sent to the Counter Email addresses supplied in the form.

### 3.5 Reporting to Audit Review

The audit team accesses stock-count records through the configured reports.

Regional report access is controlled through backend configuration so that users can access records within their assigned region.

Authorised auditors use report actions to update the Count Status of individual records.

The available statuses are:

- Pending.
- Approved.
- Rejected.

The approval and rejection actions trigger the corresponding Deluge workflows.

### 3.6 Rejection to Recount

When an individual SKU record is rejected, the application generates a rejection notification to the counter.

The counter uses the application link to submit the corrected SKU information as a new record.

The original rejected record remains in the report, while the corrected submission is stored separately with a new Record ID and the same Lot Number.

This preserves the history of the original count and the subsequent recount.

## 4. Workflow and Automation Layer

The application uses Zoho Creator Deluge scripts to implement business rules and automate activities across the stock-count process.

The identified workflow categories include:

### 4.1 Form Workflows

These are triggered by events such as:

- Form load.
- User input into selected fields.
- Addition or deletion of subform rows.
- Form submission.
- Successful form submission.

They support field behaviour, data validation, quantity aggregation and other form-level business rules.

### 4.2 Report Workflows

Report workflows are used to manage audit actions on submitted stock-count records.

The configured actions include approval and rejection operations.

The associated Deluge scripts update the Count Status, reviewer information and review timestamps, and apply the auditor-selection rules.

### 4.3 Email Automation

Email automation supports:

- Stock-count submission receipts.
- Rejection notifications.
- Recount instructions.

The notification process is linked to the submission and audit-review lifecycle.

## 5. Regional and Head Office Audit Structure

The application uses the Regional Auditors Master to support the identification of auditors for stock-count review.

The audit structure distinguishes between Tobacco and non-Tobacco (BA) records.

For Tobacco stock counts, the configured logic uses GBNL auditor records and regional or Head Office responsibilities.

For non-Tobacco stock counts, the configured logic identifies the BA Head Office Audit Manager.

The report interface is configured to provide regional separation of records. Auditors can review and update the records available to them according to their assigned responsibilities.

The application uses custom Report Workflows rather than the built-in Zoho Creator Approval feature.

## 6. Data Integrity and Historical Traceability

The architecture supports record-level correction without overwriting the original submission.

When an auditor rejects an SKU line:

1. The original record remains in the reporting table.
2. Its Count Status is updated to Rejected.
3. A rejection notification is sent to the counter.
4. The counter submits the corrected SKU as a new record.
5. The new record receives a different Record ID.
6. The original and corrected records retain the same Lot Number.

This approach preserves the historical sequence of the count and its correction.

It also enables audit reviewers to distinguish the original rejected entry from the subsequently submitted record.

## 7. Downstream Data Ecosystem

Approved stock-count records are replicated into Microsoft Dynamics to support downstream business operations.

Stock-count data is also integrated into Zoho Analytics for dashboard development and business intelligence reporting.

The technical architecture of these integrations and the associated dashboard development are outside the scope of this application architecture document.

## 8. Architecture Summary

The application can be viewed as five interconnected layers:

| Layer | Main Components | Responsibility |
|---|---|---|
| Reference Data | Regions, Depots, Products, SKU Name, Business, Stock Types and other master forms | Provides standardised reference information. |
| Data Capture | Main Stock Count Form and Item Count subform | Captures stock-count details and individual SKU quantities. |
| Calculation | SKU Summary and Grand Total | Aggregates and calculates inventory quantities. |
| Workflow and Control | Deluge form workflows, report workflows and email automation | Applies validations, calculations, audit actions and notifications. |
| Reporting and Audit | Stock Count Reports and regional reporting views | Supports operational review, approval, rejection and historical traceability. |

The architecture provides a structured digital stock-count process, connecting reference data, inventory capture, automated calculations, audit review and downstream business data usage.
