# Weekly Test Failure Summary

**Period:** 2026-11-27 → 2026-12-03<br>
**Generated:** 2026-12-04<br>
**Observed builds:** 9 | **Failed/Unstable builds:** 9 | **Jobs affected:** 6 | **JUnit failures:** 73 | **Console-only failures:** 3

---

## Root Cause Groups

The failure totals below include the three console-only scenarios from Order Creation, which are not included in the Jenkins JUnit totals. The 73 JUnit failures reconcile to the build summaries.

| Root Cause | Affected Jobs | Total Failures | First Seen | Still Active | Confidence |
|---|---|---:|---|---|---|
| Subscription-order controls did not become clickable | `automationRunMiscellaneousCases-trunk` | 2 | 2026-12-03 | Yes | Medium |
| Subscription action missing from order row | `automationRunMiscellaneousCases-trunk` | 1 | 2026-12-03 | Yes | High |
| EAN value was not visible | `automationRunMiscellaneousCases-trunk` | 1 | 2026-12-03 | Yes | High |
| UI controls unavailable to automation | `automationRunOrderCreation-trunk` | 23 | 2026-12-02 | Yes | High |
| Job Notes values missing from search results | `automationRunOrderCreation-trunk` | 4 | 2026-12-02 | Yes | High |
| Online Job Notes input file unavailable | `automationRunOrderCreation-trunk` | 6 | 2026-12-02 | Yes | High |
| UI clicks intercepted | `automationRunOrderCreation-trunk` | 7 | 2026-12-02 | Yes | High |
| Sales Forecast orders not found | `automationRunOrderCreation-trunk` | 2 | 2026-12-02 | Yes | High |
| Undefined Cucumber steps | `automationRunOrderCreation-trunk` | 2 | 2026-12-02 | Yes | High |
| Commission-order customer query returned no rows | `automationRunOrderCreation-trunk` | 1 | 2026-12-02 | Yes | High |
| Console-only customer-agreement mismatch | `automationRunOrderCreation-trunk` | 1 | 2026-12-02 | Yes | High |
| Generated Order Report Data Verification | `automationRunOrderReportVerification-trunk` | 4 | 2026-12-03 | Yes | Medium |
| Filtered Order Number Mismatch | `automationRunOrderReportVerification-trunk` | 2 | 2026-12-03 | Yes | Medium |
| Online Stock Criteria Count Mismatch | `automationRunOrderReportVerification-trunk` | 1 | 2026-12-03 | Yes | Medium |
| Net Column Visibility Timeout | `automationRunOrderReportVerification-trunk` | 1 | 2026-12-03 | Yes | Medium |
| Stock Orders filter-save dialog timeout | `automationRunReports-trunk` | 1 | 2026-12-02 | Yes | Medium |
| Offer report data mismatch | `automationRunReports-trunk` | 1 | 2026-12-02 | Yes | Medium |
| Missing ad space for variant 3 | `automationrunCAI-trunk` | 2 | 2026-12-03 | Yes | High |
| Adapters GET returns unexpected HTTP errors | `automationrunCAI-trunk` | 2 | 2026-12-03 | Yes | Low |
| Base GET responses differ from expected data | `automationrunCAI-trunk` | 2 | 2026-12-03 | Yes | Medium |
| Customer GET responses differ from expected data | `automationrunCAI-trunk` | 3 | 2026-12-03 | Yes | Medium |
| DWL GET responses differ from expected data | `automationrunCAI-trunk` | 2 | 2026-12-03 | Yes | Medium |
| MC order PATCH uses a zero order number | `automationrunCAI-trunk` | 1 | 2026-12-03 | Yes | High |
| Print order POST fails during service-fee loading | `automationrunCAI-trunk` | 3 | 2026-12-03 | Yes | High |
| Empty Cucumber JUnit report | `automationrun-Kayak-APIs` | 1 | 2026-12-03 | No | High |
| Kayak builds unstable despite passing JUnit tests | `automationrun-Kayak-APIs` | 0 | 2026-12-03 | Yes | Low |

---

## Root Cause Group Details

| Root Cause | Affected Feature Files & Scenarios |
|---|---|
| Subscription-order controls did not become clickable | `subscriptionorder.feature` — `TC_SUB_PRINT_OR_01` (issue-date selection) and `tc_subsord15` (add-line confirmation); Selenium timed out waiting for buttons. |
| Subscription action missing from order row | `subscriptionorder.feature` — `tc_subsord03`; the Subscribe action was not found in the matching order row. |
| EAN value was not visible | `subscriptionorder.feature` — `tc_subsord10`; timed out waiting for the expected EAN. |
| UI controls unavailable to automation | `createorder.feature` — `tc_cno50`, `tc_cno52`, `tc_cno53`, `tc_cno54`, `tc_cno56`, `tc_cno58`, `tc_cno60`, `tc_cno66`, `tc_cno69`, `tc_cno70`, `tc_cno72`, `tc_cno74` (material accordion); `jobNotes.feature` — `tc_jobNotes01`, `tc_jobNotes03`–`tc_jobNotes06` (edit button); `revisedOrder.feature` — `tc_revonline02`, `tc_revonline03` (Revise control); `duplicateOrders.feature` — `tc_cno01` (save button); `onlineorder.feature` — `tc_lineitem02`, `tc_lineitem03` (edit control); `onlineJob.feature` — `tc_onlinejobtype01` (job-type control). |
| Job Notes values missing from search results | `jobNotes.feature` — `tc_jobNotes02`, `tc_jobNotes07`, `tc_jobNotes08`, `tc_jobNotes09`; expected `Automation`, but search returned an empty value. |
| Online Job Notes input file unavailable | `onlineJobNotes.feature` — `tc_jobNotes01`–`tc_jobNotes06`; `onlinejobNotes.csv` was not found. |
| UI clicks intercepted | `toporder.feature` — `tc_topord02`–`tc_topord06` (5 JUnit failures); `EditorAdsClass.feature` — `tc_editor07`, and `wordcount.feature` — `tc_wordcount03` (2 console-only scenarios excluded from JUnit totals); another element intercepted the clicks. |
| Sales Forecast orders not found | `salesForecast.feature` — `tc_sf_order01`, `tc_sf03`; `SF_LessAmount` was not found in Recent Orders. |
| Undefined Cucumber steps | `minmaxplacementcol.feature` — `tc_minplacol01`; `salesForecast.feature` — `tc_sf04`; the database max-value update and opening-a-forecast steps were undefined. |
| Commission-order customer query returned no rows | `commissionorders.feature` — `tc_commord01`; the query returned “Result set after last row.” |
| Console-only customer-agreement mismatch | `createorder.feature` — `tc_cno82`; expected `Studio production` but found `In house production`. This console-only scenario is excluded from JUnit totals. |
| Generated Order Report Data Verification | `createorder.feature` — “User verify generated report data ‘Order Data’” (test-case ID not exposed); expected Net values differed, and invoice-column verification accessed an out-of-range index (4 failures). |
| Filtered Order Number Mismatch | `printstockoforders.feature` — “User verify filtered order no ‘OnlyOrder’” (test-case ID not exposed); found order numbers when none were expected (2 failures). |
| Online Stock Criteria Count Mismatch | `onlinestockoforders.feature` — database criteria check (test-case ID not exposed); expected 1 result, found 2. |
| Net Column Visibility Timeout | `stockOfOrdersCorrCode.feature` — generated report data check (test-case ID not exposed); timed out waiting for the Net column header. |
| Stock Orders filter-save dialog timeout | `reports_stockoforders.feature` — “User Save created filter as ‘Filter Name’” (test-case ID unavailable); the dialog OK button did not become clickable. |
| Offer report data mismatch | `report_offer.feature` — `tc_offer01`; generated report user value differed from the expected value. |
| Missing ad space for variant 3 | `adapters.feature`, `mc_orders.feature` — `tc_mc_ord_post_03`, `tc_mc_ord_post_05`; both POSTs expected HTTP 200 but received HTTP 400 because no ad space was found for variant 3. |
| Adapters GET returns unexpected HTTP errors | `adapters.feature` — `tc_getadapters02`, `tc_getadapters05`; expected HTTP 200 but received HTTP 400 and HTTP 500. |
| Base GET responses differ from expected data | `base.feature` — `tc_getbase10`, `tc_getbase22`; response fields differed from expectations, including an unexpected `PROD2` value. |
| Customer GET responses differ from expected data | `customerapi.feature` — `tc_cust24`, `tc_cust25`, `tc_cust29`; returned fields or collections differed (one response contained 4 values instead of 2). |
| DWL GET responses differ from expected data | `dwl.feature` — `tc_getdwl01`, `tc_getdwl02`; response body and collection size differed from the expected fixture. |
| MC order PATCH uses a zero order number | `mc_orders.feature` — `tc_mc_ord_patch_09`; request was rejected because `ono` was 0. |
| Print order POST fails during service-fee loading | `print_orders.feature` — `tc_print_ord_post_01`, `tc_print_ord_post_07`, `tc_print_ord_post_08`; lazy initialization of `FServprices` failed without an active session. |
| Empty Cucumber JUnit report | `automationrun-Kayak-APIs`, build 1 — Jenkins recorded a zero-byte `Cucumber.xml` report (1 failed report entry; scenario unknown). Later builds 2–4 did not report this failure. |
| Kayak builds unstable despite passing JUnit tests | `automationrun-Kayak-APIs`, builds 2–4 — each was UNSTABLE with 8 passed and 0 failed tests. Build 3 processed no Cucumber JSON reports; build 4's Maven summary showed 0 tests while JUnit recorded 8 passed. The underlying reason remains unestablished. |

---

## Key Observations

- The nine builds cover 848 tests: 775 passed and 73 failed in JUnit, for a weighted pass rate of 91.4%.
- All nine builds were UNSTABLE. Six builds reported JUnit failures; the other three were Kayak API builds with 0 JUnit failures.
- Order Creation had 43 JUnit failures across seven groups. Three additional console-only scenarios are listed separately and are excluded from the JUnit total.
- CAI contributed 15 failures across seven groups; Order Report Verification contributed 8 failures across four groups.
- The empty Cucumber JUnit report was seen in Kayak build 1 but not builds 2–4; unstable status despite passing tests remained present in builds 2–4.

---

## Recommended Actions

1. **Stabilize Order Creation UI interactions** — investigate unavailable controls and intercepted clicks; repair the missing Online Job Notes input file.
2. **Reconcile order/report data** — review generated Net values, invoice columns, filtered-order results, online-stock counts, and the Stock Orders filter dialog.
3. **Verify subscription workflows** — investigate issue-date/add-line controls, the missing Subscribe action, and EAN visibility.
4. **Fix CAI API and persistence failures** — check ad-space fixtures, adapter responses, expected response data, order-number validation, and service-fee loading within an active session.
5. **Resolve Kayak report publishing and unstable statuses** — investigate the empty JUnit/Cucumber reports and explain why builds remain UNSTABLE despite passing JUnit tests.

---

## Latest Build Triage Snapshot

| Build | Date | Status | Pass Rate |
|---|---|---|---:|
| [automationRunMiscellaneousCases-trunk #163](../reports/build-failures/automationRunMiscellaneousCases-trunk/build-163.md) | 2026-12-03 | UNSTABLE | 96.3% |
| [automationRunOrderCreation-trunk #164](../reports/build-failures/automationRunOrderCreation-trunk/build-164.md) | 2026-12-02 | UNSTABLE | 84.8% |
| [automationRunOrderReportVerification-trunk #168](../reports/build-failures/automationRunOrderReportVerification-trunk/build-168.md) | 2026-12-03 | UNSTABLE | 92.59% |
| [automationRunReports-trunk #164](../reports/build-failures/automationRunReports-trunk/build-164.md) | 2026-12-02 | UNSTABLE | 96.2% |
| [automationrunCAI-trunk #194](../reports/build-failures/automationrunCAI-trunk/build-194.md) | 2026-12-03 | UNSTABLE | 94.2% |
| [automationrun-Kayak-APIs #1](../reports/build-failures/automationrun-Kayak-APIs/build-1.md) | 2026-12-03 | UNSTABLE | 92.3% |
| [automationrun-Kayak-APIs #2](../reports/build-failures/automationrun-Kayak-APIs/build-2.md) | 2026-12-03 | UNSTABLE | 100% |
| [automationrun-Kayak-APIs #3](../reports/build-failures/automationrun-Kayak-APIs/build-3.md) | 2026-12-03 | UNSTABLE | 100% |
| [automationrun-Kayak-APIs #4](../reports/build-failures/automationrun-Kayak-APIs/build-4.md) | 2026-12-03 | UNSTABLE | 100% |

---

*This dashboard is regenerated weekly from the build reports in `reports/build-failures/`.*
