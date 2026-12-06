# Business Requirements
## Zoho Creator Stock Count Management Application

## 1. Business Background

The Stock Count Management Application was developed to replace manual, paper-based stock-counting activities with a centralised digital process for capturing, validating, reviewing and maintaining inventory count records.

The application provides a standardised approach to stock-count operations across different regions, depots, business categories and product types.

It ensures that stock-count information is captured with the necessary operational details, product identification, quantity breakdowns and digital sign-offs. It also incorporates validation rules and automated calculations to reduce data-entry errors and improve the reliability of submitted inventory records.

Beyond data capture, the application supports an audit review process through which authorised regional and Head Office auditors can approve or reject submitted stock-count records. Rejected SKU lines are returned to counters for recounting, while both the original and corrected records are retained for historical traceability.

## 2. Business Problem

The manual stock-count process presented several operational challenges:

- Dependence on paper-based stock-count records.
- Inconsistent approaches to recording inventory quantities.
- Risk of incorrect SKU identification and lot-number entry.
- Manual calculation and consolidation of inventory quantities.
- Limited standardisation of stock-count submissions.
- Difficulty tracking submitted records through the audit review process.
- Delays in communicating identified counting errors to counters.
- Risk of losing the history of original counts when corrections are made.

The application was designed to address these challenges through structured digital data capture, automated validation, quantity calculations, email notifications and controlled audit review.

## 3. Business Objectives

The primary objectives of the application are to:

1. Digitise the stock-count process through a standardised online form.
2. Improve the accuracy and completeness of stock-count submissions.
3. Enforce product-specific data-entry and lot-number validation rules.
4. Automate SKU-level quantity aggregation and overall stock calculations.
5. Capture the identities and digital sign-offs of responsible personnel.
6. Provide controlled regional access to submitted stock-count records.
7. Establish a structured audit approval and rejection process.
8. Automate submission receipts and rejection notifications.
9. Enable counters to correct rejected SKU lines through recount and resubmission.
10. Preserve original and corrected stock-count records for historical reference.
11. Make approved stock-count information available for downstream business operations and analytics.

## 4. Stakeholders and User Roles

The application supports the following operational roles.

### 4.1 Stock Count User / Audit Monitor

Responsible for conducting or overseeing the stock-count exercise.

Key responsibilities include:
- Selecting the purpose of the stock count.
- Identifying the region, location, depot and business.
- Selecting the applicable product and stock type.
- Recording individual SKU quantities.
- Providing the required digital signature.
- Submitting the completed stock count.
- Responding to rejection notifications by recounting affected SKU lines and resubmitting corrected records.

### 4.2 Sales Keeper (SK)

Responsible for confirming the depot-side stock figures and providing the required digital sign-off.

### 4.3 BAT Representative

Provides the third independent sign-off on the stock-count submission.

### 4.4 Regional Auditor

Responsible for reviewing stock-count records within the assigned region.

Key responsibilities include:
- Reviewing submitted stock-count records.
- Identifying incorrect or inconsistent SKU entries.
- Approving valid records.
- Rejecting incorrect records and initiating the recount process.

### 4.5 Head Office Audit Manager

Provides central audit oversight and can review and approve or reject stock-count records across regions, subject to the business-specific approval arrangements.

The application uses different auditor-selection rules for Tobacco and non-Tobacco (BA) stock counts.

## 5. Functional Business Requirements

### 5.1 Stock Count Identification and Header Information

The application must capture the information required to identify each stock-count exercise.

Required information includes:

- Stock Count User / Count Purpose.
- Count Date.
- Region.
- Location.
- Business.
- Product.
- Depot Type.
- Stock Type.
- Customer Number, where applicable.
- Counter Email address or addresses.

The available locations must be dependent on the selected region.

The application must support the applicable business and product combinations, including Tobacco and non-Tobacco business categories such as GALLO, SAHARAN and YEAST.

### 5.2 Stock Count Classification

Each submission must represent one defined stock-count combination.

The business rules require separate submissions for:

- Different business or product categories.
- Different depot types.
- Different stock types.

The supported stock types include:

- Fresh.
- Crushed.
- Damaged / Quarantined.
- Customer Stock.

Customer Number must be captured when Customer Stock is selected.

### 5.3 SKU-Level Inventory Capture

The application must allow counters to record multiple SKU lines within one stock-count submission.

Each line must capture the relevant product identification and quantity information.

For Tobacco:
- SKU Name.
- Cigarette Code.
- Quantity in Cases.
- Quantity in Rolls.
- Quantity in Packs.

For non-Tobacco (BA):
- SKU Name.
- Lot Number.
- Quantity in Cartons.
- Quantity in Bottles or Packs.

Every SKU line must contain the required product identification and quantity information.

Where a quantity unit has no stock, the counter must enter zero rather than leave the field blank.

### 5.4 Product and Lot Identification Validation

The application must validate product identification information according to the applicable business rules.

For fresh Tobacco stock, the cigarette code must satisfy the defined eight-character format and associated character-position rules.

The application must also support barcode scanning on compatible mobile devices.

For non-Tobacco products, the lot number must be recorded exactly as printed on the carton, bottle or pack.

Non-fresh Tobacco stock, including Crushed and Damaged / Quarantined stock, is exempt from the fresh-stock lot-number format checks.

### 5.5 Automated Quantity Calculation

The application must automatically calculate inventory totals from the SKU-level entries.

Requirements include:

- Aggregation of multiple rows belonging to the same SKU.
- Automatic calculation of SKU-level totals.
- Conversion of Tobacco Rolls and Packs into case-equivalent quantities.
- Consolidation of total Cases, Rolls and Packs.
- Calculation of the overall Grand Total in case-equivalent terms.

The SKU Summary and Grand Total sections must be automatically generated and read-only to the counter.

### 5.6 Digital Sign-off

The application must collect three digital signatures before a stock-count submission can be completed:

1. Audit Monitor (AM).
2. Sales Keeper (SK).
3. BAT Representative.

All three signatures are required for successful submission.

### 5.7 Submission Validation

Before accepting a stock-count submission, the application must check that:

- Required header information is completed.
- Required SKU identification fields are populated.
- Applicable quantity fields contain values.
- Required lot-number or cigarette-code rules are satisfied.
- Counter Email addresses comply with the approved email-domain rules.
- All three required digital signatures are provided.

Where validation fails, the application must display an appropriate message and prevent submission until the identified issues are corrected.

The validation process should identify the affected rows and fields so the counter can correct the errors without losing the other information already entered.

### 5.8 Email Receipt and Notification

The application must send a submission receipt after a stock-count form is successfully submitted.

The Counter Email field must support multiple email addresses separated by semicolons. Each valid address must receive a copy of the submission receipt.

The receipt must provide a PDF representation of the submitted stock-count information, including the count details, SKU entries, quantity totals, signatures and submission timestamp.

### 5.9 Regional Access and Audit Review

The application must provide regional separation of stock-count reports through backend configuration.

Users must only have access to records within their assigned region, according to their authorised responsibilities.

The audit process must support the following stock-count statuses:

- **Pending:** The record has not yet been reviewed.
- **Approved:** The record has been accepted by audit.
- **Rejected:** The record has been returned for recount.

Authorised auditors must be able to change the Count Status through the report interface.

The review process must capture:
- Reviewer name.
- Review date and time.
- Approval or rejection remark, where applicable.
- Current Count Status.

### 5.10 Custom Approval and Rejection Process

The application must support regional and Head Office approval responsibilities through custom report-triggered workflows.

The approval rules must distinguish between Tobacco and non-Tobacco (BA) stock counts.

For Tobacco, the approval and rejection process uses GBNL auditor records and applicable regional or Head Office responsibilities.

For non-Tobacco stock counts, the Head Office Audit Manager is identified through the BA company and Audit Manager role criteria.

The rejection process must support the applicable auditor-selection and fallback rules configured for Tobacco records.

### 5.11 Line-Level Rejection and Recount

The application must allow individual SKU lines to be rejected when an auditor identifies an input error.

When a line is rejected:

1. The affected record must be marked Rejected.
2. The rejection information must be made available to the counter through an email notification.
3. The rejection email must identify the affected stock-count record and provide the information required for correction.
4. The counter must reopen the Stock Count Application and submit the corrected SKU as a new record.
5. The corrected record must go through the applicable review process.

Where multiple SKU lines contain errors, each affected line must be rejected individually and generate its own rejection notification.

### 5.12 Historical Record Preservation and Traceability

The application must preserve the original rejected stock-count record and the subsequent corrected submission.

The record-retention requirements are:

- The original rejected line retains its original Record ID and Lot Number.
- The recounted submission receives a new Record ID.
- The recounted submission retains the same Lot Number as the original rejected line.
- Both records remain available in the report.

This approach ensures that the original submission is not overwritten or lost when a recount is performed. It also provides a practical means of tracing the original rejected count and its corrected resubmission through the shared Lot Number.

## 6. Downstream Business Data Requirements

Approved stock-count information is made available for downstream business use.

The application supports the broader business data ecosystem through:

- Replication of approved stock-count records into Microsoft Dynamics.
- Integration of stock-count data into Zoho Analytics for dashboard development and business intelligence reporting.

The technical design, data transformation, integration mechanisms and dashboard implementation are outside the scope of this document and are addressed separately.

## 7. Expected Business Outcomes

The application is intended to deliver the following operational benefits:

| Business Area | Expected Outcome |
|---|---|
| Data capture | Standardised digital stock-count submissions |
| Data quality | Reduced input errors through validation |
| Inventory calculation | Consistent automated quantity aggregation |
| Accountability | Digital sign-offs from responsible personnel |
| Regional control | Access to records according to assigned regional responsibilities |
| Audit management | Structured approval and rejection process |
| Error correction | Faster communication and handling of rejected SKU lines |
| Historical traceability | Preservation of original and corrected records |
| Business integration | Availability of approved stock-count data for downstream operations and analytics |

## 8. Project Scope Boundaries

This document covers the business requirements and operational processes supported by the Zoho Creator Stock Count Management Application.

The following areas are outside the scope of this project documentation:

- Technical implementation of Microsoft Dynamics integration.
- Technical implementation of Zoho Analytics data integration.
- Zoho Analytics dashboard design and development.
- Detailed downstream data transformation and reporting processes.

These areas may be documented as separate projects within the broader data analytics portfolio.
