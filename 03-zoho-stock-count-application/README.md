# Zoho Creator Stock Count Management Application

## Project Overview

The Stock Count Management Application is a low-code business process automation solution developed using **Zoho Creator** to digitise and standardise stock-count operations.

The application replaces manual, paper-based stock counting with a structured digital process for capturing inventory quantities, validating stock identification details, calculating SKU-level and overall totals, collecting digital sign-offs, and managing audit reviews.

It supports stock-count operations across different regions, depot types, businesses and product categories, with regional access controls and automated email notifications.

## Business Problem

Manual stock-count processes can create challenges around data accuracy, standardisation, accountability, record tracking and timely correction of identified errors.

The application was designed to address these challenges by providing a centralised digital platform that:

- Standardises stock-count data capture.
- Applies validation rules during data entry and submission.
- Automates inventory quantity calculations.
- Captures digital signatures from responsible parties.
- Supports regional audit review and approval.
- Notifies counters when submitted stock-count lines require recounting.
- Preserves rejected records alongside their corrected resubmissions.

## Key Application Features

### 1. Digital Stock Count Capture

- Structured capture of region, depot, business, product and stock type.
- Dynamic form fields based on selected business and product.
- Multiple SKU entries through a subform.
- Separate quantity units for Tobacco and non-Tobacco (BA) products.
- Customer stock identification through a Customer No. field.

### 2. Automated Validation

- Tobacco cigarette-code validation using defined eight-character format rules.
- Barcode scanning support on compatible mobile devices.
- Counter Email format and approved-domain validation.
- Mandatory quantity-field checks before submission.
- Conditional visibility of fields based on business and stock-type selections.

### 3. Automated Inventory Calculations

- Automatic aggregation of quantities by SKU.
- Calculation of SKU case-equivalent quantities.
- Automatic consolidation of stock quantities.
- Grand Total calculation across the submitted stock count.

### 4. Digital Sign-off

The application captures three required signatures:

- Audit Monitor (AM).
- Sales Keeper (SK).
- BAT Representative.

### 5. Custom Audit Approval and Rejection

The application uses custom Zoho Creator Report Workflows and Deluge scripts rather than the built-in Zoho Creator Approval functionality.

The custom approval process supports regional and Head Office audit responsibilities, with different auditor-selection rules for Tobacco and non-Tobacco stock counts.

### 6. Recount and Historical Record Preservation

When an auditor identifies an error in a submitted SKU line, the affected record is rejected and a notification is sent to the counter requesting a recount.

The counter reopens the application, enters the corrected SKU information and submits a new record.

Both records are preserved:

- The original rejected record retains its Record ID and Lot Number.
- The corrected submission receives a new Record ID but retains the same Lot Number.

This provides historical traceability between the original rejected count and its subsequent recount.

### 7. Automated Email Notifications

- Submission receipts are sent to the email addresses supplied in the Counter Email field.
- Rejection notifications are generated for individual rejected SKU lines.
- Counters receive recount instructions for affected records.

### 8. Regional Reporting and Access

- Stock-count reports are separated by region through backend configuration.
- Users have access only to records within their assigned region.
- Auditors review submitted records and update their Count Status to Approved or Rejected.
- Review information includes reviewer details and timestamps.

## Business Process

1. Counter opens the Stock Count Application.
2. Counter provides stock-count details and enters SKU quantities.
3. The application validates entries and calculates inventory totals.
4. Required parties provide digital signatures.
5. Counter submits the stock count and receives an email receipt.
6. Authorised auditors review the submitted records.
7. Auditors approve valid records or reject incorrect SKU lines.
8. Rejected lines generate recount notifications.
9. Counter resubmits corrected SKU records.
10. Original rejected records and corrected submissions remain available for historical reference.

## Downstream Data Integration

The Stock Count Application forms part of a broader business data ecosystem.

- **Microsoft Dynamics:** Approved stock-count records are replicated into Dynamics to support downstream business operations.
- **Zoho Analytics:** Stock-count data is integrated into Zoho Analytics for dashboard development, data visualisation and business intelligence reporting.

The technical implementation of these integrations, including data pipelines, transformation logic and dashboard development, falls outside the scope of this project and will be documented separately where applicable.

## Technology Stack

| Technology | Application |
|---|---|
| Zoho Creator | Low-code application development |
| Deluge | Business logic and workflow automation |
| Zoho Creator Forms | Stock-count data capture and master data management |
| Zoho Creator Reports | Stock-count reporting and custom audit actions |
| Email Notifications | Submission receipts and recount notifications |
| Zoho Analytics | Downstream data analysis and dashboarding |
| Microsoft Dynamics | Downstream business data integration |

## Business Value

The application provides a structured approach to stock-count management by improving:

- Consistency in inventory data capture.
- Accuracy through automated validation and calculations.
- Accountability through digital sign-offs.
- Audit control through regional access and review processes.
- Responsiveness through automated rejection notifications.
- Historical traceability through preservation of rejected and corrected records.
- Availability of stock-count information for downstream business operations and analytics.

## Project Documentation

Further technical and functional details are organised into the following documents:

- [Business Requirements](documentation/business-requirements.md)
- [Application Architecture](documentation/application-architecture.md)
- [Workflows and Validations](documentation/workflows-and-validations.md)
- [Reporting and Automation](documentation/reporting-and-automation.md)

## Project Status

**Application:** Developed and operationally documented.

**Documentation:** Portfolio documentation in progress.
