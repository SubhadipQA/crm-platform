# Reporting and Export Requirements

Status: DRAFT  
Owner: TBD  
Version: 0.1  
Last reviewed: 2026-12-04

## Purpose

Define the common filtering, sorting, date-range, and download behavior for reports, dashboards, and module list views. Module specifications may add fields, but must reuse these rules.

## Functional Requirements

- `REPORT-FR-001`: Authorized users shall be able to download the data represented by an eligible report or list view.
- `REPORT-FR-002`: Downloads shall support CSV and Excel `.xlsx` formats.
- `REPORT-FR-003`: Users shall be able to request at least daily, calendar-month, and six-month date ranges.
- `REPORT-FR-004`: Users shall be able to sort by every documented sortable column, choose ascending or descending order, and export the selected sort order.
- `REPORT-FR-005`: Exports shall respect the active filters, date range, sort order, column visibility, and permission scope of the requesting user.
- `REPORT-FR-006`: The export shall identify the report, applied date range, timezone, generated-at timestamp, and selected filters in its metadata or header.
- `REPORT-FR-007`: Exported values shall use the same definitions, currency, rounding, and timezone as the on-screen report.
- `REPORT-FR-008`: The system shall prevent unauthorized fields, records, CVs, billing details, and other restricted data from appearing in an export.
- `REPORT-FR-009`: The system shall provide a clear result when an export has no matching records or cannot be generated.
- `REPORT-FR-010`: Export generation, download, failure, requesting user, report, format, date range, and applied scope shall be auditable.

## Date Ranges

The interface shall provide these presets:

- **Daily:** one selected calendar day in the reporting timezone.
- **Monthly:** one selected calendar month.
- **Six months:** six consecutive calendar months ending in the selected month, unless the approved product decision defines this as a rolling period.

The module specification must state whether future dates, partial current periods, and custom ranges are supported. Date boundaries must be explicit and consistent with the system timezone.

## Sorting and Filters

Each report or list view must document:

- Available filters and their permitted values.
- Default sort column and direction.
- Sortable columns and tie-breaking behavior.
- Whether sorting is applied before aggregation or only to displayed result rows.
- Whether null, blank, cancelled, deleted, or archived records are included.
- Whether the export contains all matching rows or only the current page.

## File and Delivery Rules

The approved implementation design must define maximum export size, large-export processing, expiry of generated files, filename conventions, encoding, Excel sheet structure, CSV delimiter and escaping, and whether downloads are immediate or delivered through a secure link.

Exports must not expose secrets or place sensitive files in public or guessable URLs. Access must be rechecked when a download is requested.

## Acceptance Criteria

- A permitted user can download the same filtered result in CSV and `.xlsx` format.
- Daily, monthly, and six-month selections produce the documented inclusive date boundaries.
- Ascending and descending sorting is reflected in the downloaded rows.
- A user cannot export records or fields outside their role and module scope.
- Empty results, invalid ranges, oversized exports, and generation failures produce actionable messages.
- Audit records are created for successful and failed export attempts.

## Open Decisions

The product owner must approve custom date ranges, rolling versus calendar six-month periods, export row limits, asynchronous processing, CSV locale/encoding, Excel formatting, file expiry, and whether exports are available for every module or only approved reports.