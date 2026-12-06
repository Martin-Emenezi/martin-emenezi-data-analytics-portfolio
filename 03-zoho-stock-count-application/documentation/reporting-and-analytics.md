# Reporting and Analytics
## Zoho Creator Stock Count Management Application

## 1. Overview

The reporting layer of the Zoho Creator Stock Count Management Application provides the operational interface for reviewing submitted stock-count records, managing audit decisions and preserving the history of stock-count activities.

The application uses configured reports and report-triggered workflows to support regional audit responsibilities and Head Office oversight.

Unlike a conventional reporting interface where users independently filter records, this application uses backend-configured regional access restrictions. Users are presented with records relevant to their assigned responsibilities.

The reporting layer therefore serves two purposes:

1. Operational visibility of submitted stock-count records.
2. Controlled audit review and status management.

## 2. Stock Count Reports

The application includes dedicated reports for stock-count monitoring and audit review.

The identified reporting components include:

- Stock Count Form Report.
- Stock Count Report.
- Stock Count Report-BA.
- Stock_Count_Report_Data and its associated reporting views.

These reports provide access to submitted stock-count information, including individual SKU records and their associated stock-count details.

### 2.1 Stock Count Report Information

The reporting layer captures and displays relevant information from the submitted forms.

The available fields include:

| Information Category | Representative Fields |
|---|---|
| Record identification | Stock Count ID / Record ID |
| Counter information | Counter Email, Stock Count User |
| Count details | Count Date, Business, Region, Location |
| Depot classification | Depot Type, Stock Type |
| Product identification | Product, SKU Name |
| Stock identification | Cigarette Code, Lot Number |
| Inventory quantities | Cases, Rolls, Packs, Cartons, Bottles or Packs |
| Calculated values | SKU totals and Grand Total |
| Submission information | Captured Location, Device IP Address |
| Audit information | Approval Remark, Reviewed By, Reviewed Date, Reviewed Time |
| Workflow status | Count Status |

The fields available for each record depend on the applicable stock-count category.

## 3. Regional Reporting and Access Control

A key feature of the reporting design is the separation of stock-count records by region.

The application uses backend-configured report restrictions to determine which records are presented to each user.

Users do not manually filter the report to select their region.

Instead:

- Regional users access records within their assigned region.
- Regional auditors review the records under their responsibility.
- Designated Head Office auditors have broader review responsibilities according to the configured business rules.
- Audit actions are available through the report interface based on the user's assigned access.

This approach supports regional accountability and provides a controlled environment for stock-count review.

## 4. Audit Status Monitoring

The reporting layer uses the Count Status field to monitor the review position of individual SKU records.

The three principal statuses are:

| Count Status | Reporting Interpretation |
|---|---|
| Pending | Submitted record awaiting audit review |
| Approved | Record accepted by the authorised auditor |
| Rejected | Record returned to the counter for recount |

The auditor changes the Count Status directly through the report action.

The report workflow then updates the corresponding review information.

This makes it possible to distinguish records awaiting review from those that have been accepted or returned for correction.

## 5. Record-Level Approval and Rejection

The reporting design supports decisions at individual SKU-record level.

A stock-count submission may contain several SKU lines. Where an error is identified in one or more lines, the auditor can reject the affected records individually without discarding the entire submission.

The report retains:

- Original rejected records.
- Corrected records submitted after recount.
- The Record ID associated with each submission.
- The Lot Number linking the original and corrected records.
- The reviewer information and audit status.

This design provides historical visibility of the correction process.

It also ensures that the audit team can distinguish the original count from the subsequent recount submission.

## 6. Recount and Historical Reporting

When an SKU record is rejected, the counter receives an email notification and submits the corrected SKU information through the stock-count application.

The corrected record is stored as a new record rather than replacing the rejected one.

The reporting layer therefore preserves both entries.

| Reporting Element | Original Submission | Recount Submission |
|---|---|---|
| Record ID | Original ID | New ID |
| Lot Number | Original Lot Number | Same Lot Number |
| Count Status | Rejected | Pending until reviewed |
| Historical visibility | Retained | Retained |
| Purpose | Records the original count and rejection | Records the corrected count |

This arrangement supports audit traceability and historical review.

## 7. Operational Reporting Benefits

The reporting design provides several operational benefits:

- Visibility of submitted stock-count records.
- Regional separation of stock-count information.
- Controlled access to audit actions.
- Monitoring of Pending, Approved and Rejected records.
- Identification of individual SKU lines requiring recount.
- Preservation of original and corrected submissions.
- Access to reviewer information and review timestamps.
- Improved accountability throughout the stock-count process.

## 8. Downstream Data Integration and Analytics

The Stock Count Management Application supports downstream use of approved stock-count information.

### 8.1 Microsoft Dynamics Integration

Approved stock-count records are replicated into Microsoft Dynamics to support downstream business operations.

This provides a pathway for approved inventory-count information captured in Zoho Creator to become available within the wider business data environment.

The detailed integration architecture, field mapping, transformation logic and implementation are outside the scope of this project documentation.

### 8.2 Zoho Analytics Integration

Stock-count data is also integrated into Zoho Analytics for business intelligence and dashboard development.

The integration provides a reporting foundation for analysing stock-count information beyond the operational reports available within Zoho Creator.

A live Zoho Analytics dashboard has been developed using the stock-count data. However, dashboard design, KPI definitions, analytical insights and dashboard implementation will be documented separately as a dedicated portfolio project.

## 9. Reporting Scope Boundaries

This document covers the reporting and audit-monitoring capabilities available within the Zoho Creator Stock Count Management Application.

The following areas are excluded:

- Detailed Microsoft Dynamics integration implementation.
- Detailed Zoho Analytics data integration.
- Zoho Analytics dashboard design and development.
- Advanced stock-count KPI analysis.
- Management dashboard interpretation and business recommendations.

These areas are treated as separate downstream data integration and business intelligence activities.

## 10. Conclusion

The reporting layer provides the operational control and audit visibility required to manage the stock-count process.

Through backend-configured regional access, record-level approval and rejection actions, and preservation of original and corrected SKU submissions, the application supports a structured and traceable audit process.

The availability of approved stock-count information for Microsoft Dynamics and Zoho Analytics further extends the business value of the application beyond data capture and audit management.
