# Weekly Test Failure Summary

**Period:** 2026-12-11 → 2026-12-17 (UTC)<br>
**Generated:** 2026-12-18<br>
**Observed builds:** 5 | **Jobs with reports:** 5 | **Reported failures:** 66

The summary covers build failure reports dated within the period, not all Jenkins builds. The five reported builds are the latest builds of their respective jobs in Jenkins as checked on 2026-12-18. “Still Active” means present in that job's latest build; it does not establish a shared underlying cause.

---

## Root Cause Groups

The groups below describe reported causes or observed failure patterns. Confidence refers to the observed pattern where the underlying cause is unconfirmed. Similar timeouts and mismatches are kept separate where a common cause is not established.

| Root Cause / Failure Pattern | Affected Jobs | Total Failures | First Seen | Still Active | Confidence |
|---|---|---:|---|---|---|
| 1. Missing online job notes test data | automationRunOrderCreation-trunk | 6 | 2026-12-14 | Yes | High |
| 2. Print order edit control unavailable | automationRunOrderCreation-trunk | 5 | 2026-12-14 | Yes | High |
| 3. Job notes value mismatch | automationRunOrderCreation-trunk | 4 | 2026-12-14 | Yes | High |
| 4. Top order save clicks intercepted | automationRunOrderCreation-trunk | 5 | 2026-12-14 | Yes | High |
| 5. Undefined Cucumber steps | automationRunOrderCreation-trunk | 2 | 2026-12-14 | Yes | High |
| 6. Sales Forecast order not found | automationRunOrderCreation-trunk | 2 | 2026-12-14 | Yes | High |
| 7. Other order UI waits | automationRunOrderCreation-trunk | 6 | 2026-12-14 | Yes | Low |
| 8. Commission database result exhausted | automationRunOrderCreation-trunk | 1 | 2026-12-14 | Yes | High |
| 9. Net amount mismatch | automationRunOrderReportVerification-trunk | 4 | 2026-12-15 | Yes | High |
| 10. Filtered order number mismatch | automationRunOrderReportVerification-trunk | 2 | 2026-12-15 | Yes | High |
| 11. Online line-item criteria mismatch | automationRunOrderReportVerification-trunk | 1 | 2026-12-15 | Yes | High |
| 12. Net column visibility timeout | automationRunOrderReportVerification-trunk | 1 | 2026-12-15 | Yes | High |
| 13. Stock-of-orders filter confirmation timeout | automationRunReports-trunk | 1 | 2026-12-14 | Yes | High |
| 14. Offer report data mismatch | automationRunReports-trunk | 1 | 2026-12-14 | Yes | High |
| 15. Missing adspace for variant | automationrunCAI-trunk | 2 | 2026-12-15 | Yes | High |
| 16. Adapter mapped-order request rejected | automationrunCAI-trunk | 1 | 2026-12-15 | Yes | Low |
| 17. Adapter mapped-adspaces exception | automationrunCAI-trunk | 1 | 2026-12-15 | Yes | High |
| 18. Response data differs from expectations | automationrunCAI-trunk | 7 | 2026-12-15 | Yes | High |
| 19. MC order update has zero order number | automationrunCAI-trunk | 1 | 2026-12-15 | Yes | High |
| 20. Negative activity tests expect different statuses | automationrunCAI-trunk | 7 | 2026-12-15 | Yes | High |
| 21. Print order lazy-loading exception | automationrunCAI-trunk | 3 | 2026-12-15 | Yes | High |
| 22. Print order requires payer EAN | automationrunCAI-trunk | 1 | 2026-12-15 | Yes | High |
| 23. EAN value not visible | automationRunMiscellaneousCases-trunk | 1 | 2026-12-15 | Yes | High |
| 24. Subscription-order OK button not clickable | automationRunMiscellaneousCases-trunk | 1 | 2026-12-15 | Yes | High |

### 1. Missing online job notes test data

| Field | Detail |
|---|---|
| Affected Jobs | automationRunOrderCreation-trunk |
| Total Failures | 6 |
| First Seen | 2026-12-14 |
| Still Active | Yes |
| Confidence | High |

- `NoSuchFileException: onlinejobNotes.csv` prevents source-file selection.

**Affected Feature Files & Scenarios:**
- `onlineJobNotes.feature`
  - `tc_jobNotes01`, `tc_jobNotes02`, `tc_jobNotes03`, `tc_jobNotes04`, `tc_jobNotes05`, `tc_jobNotes06` — User Testing Online Job Notes

### 2. Print order edit control unavailable

| Field | Detail |
|---|---|
| Affected Jobs | automationRunOrderCreation-trunk |
| Total Failures | 5 |
| First Seen | 2026-12-14 |
| Still Active | Yes |
| Confidence | High for the observed wait |

- The edit button did not become visible; the reason is unconfirmed.

**Affected Feature Files & Scenarios:**
- `jobNotes.feature`
  - `tc_jobNotes01`, `tc_jobNotes03`, `tc_jobNotes04`, `tc_jobNotes05`, `tc_jobNotes06` — User Testing Job Notes

### 3. Job notes value mismatch

| Field | Detail |
|---|---|
| Affected Jobs | automationRunOrderCreation-trunk |
| Total Failures | 4 |
| First Seen | 2026-12-14 |
| Still Active | Yes |
| Confidence | High for the mismatch |

- The expected `Automation` value was empty; the underlying cause is unconfirmed.

**Affected Feature Files & Scenarios:**
- `jobNotes.feature`
  - `tc_jobNotes02`, `tc_jobNotes07`, `tc_jobNotes08`, `tc_jobNotes09` — User Testing Job Notes

### 4. Top order save clicks intercepted

| Field | Detail |
|---|---|
| Affected Jobs | automationRunOrderCreation-trunk |
| Total Failures | 5 |
| First Seen | 2026-12-14 |
| Still Active | Yes |
| Confidence | High |

- A select-list element intercepted clicks on the save button.

**Affected Feature Files & Scenarios:**
- `toporder.feature`
  - `tc_topord02`, `tc_topord03`, `tc_topord04`, `tc_topord05`, `tc_topord06` — User Creates new order

### 5. Undefined Cucumber steps

| Field | Detail |
|---|---|
| Affected Jobs | automationRunOrderCreation-trunk |
| Total Failures | 2 |
| First Seen | 2026-12-14 |
| Still Active | Yes |
| Confidence | High |

- Steps for setting the column maximum and opening a Sales Forecast are undefined.

**Affected Feature Files & Scenarios:**
- `minmaxplacementcol.feature`
  - `tc_minplacol01` — User updated placement codes for automation execution
- `salesForecast.feature`
  - `tc_sf_clean` — Delete Sales Forecast created for automation testing

### 6. Sales Forecast order not found

| Field | Detail |
|---|---|
| Affected Jobs | automationRunOrderCreation-trunk |
| Total Failures | 2 |
| First Seen | 2026-12-14 |
| Still Active | Yes |
| Confidence | High for the missing order |

- The expected order was absent from Recent Orders; the reason is unconfirmed.

**Affected Feature Files & Scenarios:**
- `salesForecast.feature`
  - `tc_sf03` — Verify order within forecast amount links and saves normally
  - `tc_sf04` — Verify cumulative order amounts trigger info message on Sales Forecast

### 7. Other order UI waits

| Field | Detail |
|---|---|
| Affected Jobs | automationRunOrderCreation-trunk |
| Total Failures | 6 |
| First Seen | 2026-12-14 |
| Still Active | Yes |
| Confidence | Low for a common cause; high for the timeouts |

- Save, edit, or search control waits timed out; these symptoms may have different causes.

**Affected Feature Files & Scenarios:**
- `commissionorders.feature`
  - `tc_commord02` — User creates new online order for verifying commision
- `createorder.feature`
  - `tc_cno66` — User Creates new print order
  - `tc_cno01` — User Creates Module
- `duplicateOrders.feature`
  - `tc_lineitem02`, `tc_lineitem03` — User Creates new order
- `onlineorder.feature`
  - `tc_onlinecashorder01` — User Creates new online order

### 8. Commission database result exhausted

| Field | Detail |
|---|---|
| Affected Jobs | automationRunOrderCreation-trunk |
| Total Failures | 1 |
| First Seen | 2026-12-14 |
| Still Active | Yes |
| Confidence | High for the exception |

- A JDBC result set was read after its last row; the reason is unconfirmed.

**Affected Feature Files & Scenarios:**
- `commissionorders.feature`
  - `tc_commord01` — User creates new online order for verifying commision

### 9. Net amount mismatch

| Field | Detail |
|---|---|
| Affected Jobs | automationRunOrderReportVerification-trunk |
| Total Failures | 4 |
| First Seen | 2026-12-15 |
| Still Active | Yes |
| Confidence | High for the assertion pattern |

- Generated report net amounts differed from expected values; the underlying cause is unconfirmed.

**Affected Feature Files & Scenarios:**
- `createorder.feature`
  - `tc_vre13` — Combination order with two packets
  - `tc_vre46` — Automatic services, Auto Basic
  - `tc_vre54` — Auto Tribute Cross, select from gallery
  - `tc_vre56` — Auto Tribute Cross, choose file externally

### 10. Filtered order number mismatch

| Field | Detail |
|---|---|
| Affected Jobs | automationRunOrderReportVerification-trunk |
| Total Failures | 2 |
| First Seen | 2026-12-15 |
| Still Active | Yes |
| Confidence | High for the assertion pattern |

- An order number was returned where an empty value was expected; the underlying cause is unconfirmed.

**Affected Feature Files & Scenarios:**
- `printstockoforders.feature`
  - `tc_printvre08` — Verify newly created print product order
  - `tc_printvre11` — Verify newly created order with Correction cause

### 11. Online line-item criteria mismatch

| Field | Detail |
|---|---|
| Affected Jobs | automationRunOrderReportVerification-trunk |
| Total Failures | 1 |
| First Seen | 2026-12-15 |
| Still Active | Yes |
| Confidence | High for the assertion |

- Database criteria expected `1` but returned `2`; the underlying cause is unconfirmed.

**Affected Feature Files & Scenarios:**
- `onlinestockoforders.feature`
  - `tc_onlinevre07` — Verify online stock of order with line item

### 12. Net column visibility timeout

| Field | Detail |
|---|---|
| Affected Jobs | automationRunOrderReportVerification-trunk |
| Total Failures | 1 |
| First Seen | 2026-12-15 |
| Still Active | Yes |
| Confidence | High for the timeout |

- The Net column header did not become visible; the reason is unconfirmed.

**Affected Feature Files & Scenarios:**
- `stockOfOrdersCorrCode.feature`
  - `tc_printver01` — Verify newly created order with Correction Code

### 13. Stock-of-orders filter confirmation timeout

| Field | Detail |
|---|---|
| Affected Jobs | automationRunReports-trunk |
| Total Failures | 1 |
| First Seen | 2026-12-14 |
| Still Active | Yes |
| Confidence | High for the timeout |

- The filter's OK button did not become clickable; the underlying cause is unconfirmed.

**Affected Feature Files & Scenarios:**
- `reports_stockoforders.feature`
  - `tc_pfa01` — Perform Filter Actions for Stock of Order

### 14. Offer report data mismatch

| Field | Detail |
|---|---|
| Affected Jobs | automationRunReports-trunk |
| Total Failures | 1 |
| First Seen | 2026-12-14 |
| Still Active | Yes |
| Confidence | High for the mismatch |

- Expected and actual person values differed; both are redacted in the source report.

**Affected Feature Files & Scenarios:**
- `report_offer.feature`
  - `tc_offer01` — User verifying offer reports

### 15. Missing adspace for variant

| Field | Detail |
|---|---|
| Affected Jobs | automationrunCAI-trunk |
| Total Failures | 2 |
| First Seen | 2026-12-15 |
| Still Active | Yes |
| Confidence | High for the validation failure |

- HTTP 400 responses reported no adspace for variant `3`; the configuration cause is unconfirmed.

**Affected Feature Files & Scenarios:**
- `adapters.feature`
  - `tc_mc_ord_post_05` — Create new order for adapter, online
- `mc_orders.feature`
  - `tc_mc_ord_post_03` — Create new order, online

### 16. Adapter mapped-order request rejected

| Field | Detail |
|---|---|
| Affected Jobs | automationrunCAI-trunk |
| Total Failures | 1 |
| First Seen | 2026-12-15 |
| Still Active | Yes |
| Confidence | Low |

- HTTP 400 was returned instead of 200; no response error message was reported.

**Affected Feature Files & Scenarios:**
- `adapters.feature`
  - `tc_getadapters02` — Get mapped data about an order-line

### 17. Adapter mapped-adspaces exception

| Field | Detail |
|---|---|
| Affected Jobs | automationrunCAI-trunk |
| Total Failures | 1 |
| First Seen | 2026-12-15 |
| Still Active | Yes |
| Confidence | High for the exception |

- A `NullPointerException` produced HTTP 500; its trigger is unconfirmed.

**Affected Feature Files & Scenarios:**
- `adapters.feature`
  - `tc_getadapters05` — Get info about mapped adspaces

### 18. Response data differs from expectations

| Field | Detail |
|---|---|
| Affected Jobs | automationrunCAI-trunk |
| Total Failures | 7 |
| First Seen | 2026-12-15 |
| Still Active | Yes |
| Confidence | High for the mismatches |

- Response values or collections differed from expectations; a common cause is not established.

**Affected Feature Files & Scenarios:**
- `base.feature`
  - `tc_getbase10` — Get all non-expired production flows for print
  - `tc_getbase22` — Get information about database version
- `customerapi.feature`
  - `tc_cust29` — Get customer information objects, salesman and legal person combination
  - `tc_cust24` — Get customer activities
  - `tc_cust25` — Get salesman activities
- `dwl.feature`
  - `tc_getdwl01` — Get Netsale rows
  - `tc_getdwl02` — Get Online rows

### 19. MC order update has zero order number

| Field | Detail |
|---|---|
| Affected Jobs | automationrunCAI-trunk |
| Total Failures | 1 |
| First Seen | 2026-12-15 |
| Still Active | Yes |
| Confidence | High for the validation failure |

- The API rejected order number `0`; its source is unconfirmed.

**Affected Feature Files & Scenarios:**
- `mc_orders.feature`
  - `tc_mc_ord_patch_09` — Update order, online

### 20. Negative activity tests expect different statuses

| Field | Detail |
|---|---|
| Affected Jobs | automationrunCAI-trunk |
| Total Failures | 7 |
| First Seen | 2026-12-15 |
| Still Active | Yes |
| Confidence | High for the status mismatches |

- Tests expected HTTP 500 but received 400, 404, or 409; the intended API contract needs confirmation.

**Affected Feature Files & Scenarios:**
- `post_customer_activities_all.feature`
  - `tc_cust_activities_modified_04` — Get modified activities, invalid date
  - `tc_cust_activity_create_15` — Create activity, contact does not match customer
  - `tc_cust_activity_create_16` — Create activity, nonexistent campaign
  - `tc_cust_activity_addnote_03` — Add note, missing activity ID
  - `tc_cust_activity_addnote_04` — Add note, unknown activity ID
  - `tc_cust_activity_addasset_02` — Add asset, duplicate filename
  - `tc_cust_activity_addasset_08` — Add asset, missing file part

### 21. Print order lazy-loading exception

| Field | Detail |
|---|---|
| Affected Jobs | automationrunCAI-trunk |
| Total Failures | 3 |
| First Seen | 2026-12-15 |
| Still Active | Yes |
| Confidence | High for the exception |

- `FServicefee.FServprices` could not be lazily initialized because no session was available; the session-handling cause is unconfirmed.

**Affected Feature Files & Scenarios:**
- `print_orders.feature`
  - `tc_print_ord_post_01` — Create new print order
  - `tc_print_ord_post_07` — Create print order with orTypeofsplit
  - `tc_print_ord_post_08` — Create print order without orTypeofsplit

### 22. Print order requires payer EAN

| Field | Detail |
|---|---|
| Affected Jobs | automationrunCAI-trunk |
| Total Failures | 1 |
| First Seen | 2026-12-15 |
| Still Active | Yes |
| Confidence | High for the validation failure |

- The API required a payer EAN; the data or configuration cause is unconfirmed.

**Affected Feature Files & Scenarios:**
- `print_orders.feature`
  - `tc_print_ord_post_09` — Create new module order, split

### 23. EAN value not visible

| Field | Detail |
|---|---|
| Affected Jobs | automationRunMiscellaneousCases-trunk |
| Total Failures | 1 |
| First Seen | 2026-12-15 |
| Still Active | Yes |
| Confidence | High for the timeout |

- The expected EAN span did not become visible after saving; the cause is unknown.

**Affected Feature Files & Scenarios:**
- `subscriptionorder.feature`
  - `tc_subsord10` — User creating a subscription order

### 24. Subscription-order OK button not clickable

| Field | Detail |
|---|---|
| Affected Jobs | automationRunMiscellaneousCases-trunk |
| Total Failures | 1 |
| First Seen | 2026-12-15 |
| Still Active | Yes |
| Confidence | High for the timeout |

- Later attempts timed out at OK; an earlier attempt reported a `No Discount` / `No discount` mismatch.

**Affected Feature Files & Scenarios:**
- `subscriptionorder.feature`
  - `tc_subsord15` — User creating a subscription order

---

## Key Observations

- All five reported builds are UNSTABLE: 31 order-creation, 23 CAI, 8 order-report-verification, 2 reports, and 2 miscellaneous failures.
- The 66 failures are reported test results, not necessarily 66 independent underlying causes. Several groups combine symptoms without an established common cause.
- First Seen is the earliest date in this week's reports, not necessarily the first occurrence historically. Absence of other reports does not establish a pass rate or resolution for other jobs.

## Recommended Actions

1. Restore the missing online job notes CSV and implement or correct the undefined Cucumber steps.
2. Investigate order UI waits and intercepted clicks, then check the missing order and mismatched report data against test fixtures.
3. Investigate the CAI lazy-loading exception and validation failures; confirm the intended HTTP status contract and expected response data.
4. Check Jenkins for other builds in the period and review their results before drawing conclusions about unreported jobs.

## Latest Build Triage Snapshot

| Build ID | Date (UTC) | Status | Failing Tests / Steps |
|---|---|---|---|
| [automationRunOrderCreation-trunk #165](../reports/build-failures/automationRunOrderCreation-trunk/build-165.md) | 2026-12-14 20:18 | UNSTABLE | 31 failures; missing CSV, UI waits, mismatches, undefined steps, and database exception |
| [automationRunOrderReportVerification-trunk #169](../reports/build-failures/automationRunOrderReportVerification-trunk/build-169.md) | 2026-12-15 02:20 | UNSTABLE | 8 failures; net, order number, and criteria mismatches; Net column wait |
| [automationRunReports-trunk #165](../reports/build-failures/automationRunReports-trunk/build-165.md) | 2026-12-14 20:06 | UNSTABLE | 2 failures; filter confirmation timeout and offer data mismatch |
| [automationrunCAI-trunk #195](../reports/build-failures/automationrunCAI-trunk/build-195.md) | 2026-12-15 04:37 | UNSTABLE | 23 failures; API validation, status and data mismatches, and exceptions |
| [automationRunMiscellaneousCases-trunk #164](../reports/build-failures/automationRunMiscellaneousCases-trunk/build-164.md) | 2026-12-15 03:33 | UNSTABLE | 2 failures; EAN visibility and OK button timeouts |

---

*This dashboard is regenerated weekly from the build reports in `reports/build-failures/`.*
