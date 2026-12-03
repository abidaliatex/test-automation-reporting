## Build Summary

Build: [164](https://crossadv.atex.com/jenkins/job/automationRunOrderCreation-trunk/164/)
Date: 2026-12-02 19:17:23 UTC
Status: UNSTABLE
Total Tests: 282
Passed: 239
Failed: 43
Pass Rate: 84.8%

The Jenkins JUnit report records 43 failures. The console also shows three failed scenarios not reconciled to those JUnit failure entries; these are listed separately below and are not included in the summary totals.

---

## Root Cause Groups

## UI controls unavailable to automation

**Affected Features:** `createorder.feature`, `jobNotes.feature`, `revisedOrder.feature`, `duplicateOrders.feature`, `onlineorder.feature`, `onlineJob.feature`

**Affected Scenarios:**
- User Creates new print order (`tc_cno50`, `tc_cno52`, `tc_cno53`, `tc_cno54`, `tc_cno56`, `tc_cno58`, `tc_cno60`, `tc_cno66`, `tc_cno69`, `tc_cno70`, `tc_cno72`, `tc_cno74`): material accordion invisible.
- User Testing Job Notes (`tc_jobNotes01`, `tc_jobNotes03`, `tc_jobNotes04`, `tc_jobNotes05`, `tc_jobNotes06`): edit button invisible.
- User Creates new online order (`tc_revonline02`, `tc_revonline03`): “Revise” control invisible.
- User Creates Module (`tc_cno01`): save button not clickable.
- User Creates new order (`tc_lineitem02`, `tc_lineitem03`): edit control invisible.
- User verify online jobs (`tc_onlinejobtype01`): job-type control invisible.

**Failure Pattern:** Selenium visibility/clickability waits timed out on the named controls.
**Evidence:** Repeated selector waits failed across these six features; the logs do not establish why the controls were unavailable.
**Impact:** 23 failures
**Confidence:** High for the wait failures; low for a shared underlying cause.

## Job Notes values missing from search results

**Affected Features:** `jobNotes.feature`
**Affected Scenarios:** User Testing Job Notes (`tc_jobNotes02`, `tc_jobNotes07`, `tc_jobNotes08`, `tc_jobNotes09`)
**Failure Pattern:** Expected `Automation` but found an empty value.
**Evidence:** Four assertions report `expected [Automation] but found []`.
**Impact:** 4 failures
**Confidence:** High

## Online Job Notes input file unavailable

**Affected Features:** `onlineJobNotes.feature`
**Affected Scenarios:** User Testing Online Job Notes (`tc_jobNotes01`–`tc_jobNotes06`)
**Failure Pattern:** `onlinejobNotes.csv` was not found.
**Evidence:** All six tests report the same missing file.
**Impact:** 6 failures
**Confidence:** High

## UI clicks intercepted

**Affected Features:** `toporder.feature`, `EditorAdsClass.feature`, `wordcount.feature`
**Affected Scenarios:** User Creates new order (`tc_topord02`, `tc_topord03`, `tc_topord04`, `tc_topord05`, `tc_topord06`); User creates new print order - Editor (`tc_editor07`); User Creates new print order (`tc_wordcount03`).
**Failure Pattern:** Another element intercepted clicks on the top-order save button and the two gallery scenarios.
**Evidence:** Five JUnit failures report intercepted save clicks; the two gallery failures appear only in console output.
**Impact:** 5 JUnit failures; 2 console-only scenarios excluded from totals
**Confidence:** High for the intercepted clicks

## Sales Forecast orders not found

**Affected Features:** `salesForecast.feature`
**Affected Scenarios:** Create order for -Order with amount less than Sales Forecast (`tc_sf_order01`); Verify order within forecast amount links and saves normally (`tc_sf03`).
**Failure Pattern:** `SF_LessAmount` was not found in Recent Orders.
**Evidence:** Two assertions report the missing order.
**Impact:** 2 failures
**Confidence:** High

## Undefined Cucumber steps

**Affected Features:** `minmaxplacementcol.feature`, `salesForecast.feature`
**Affected Scenarios:** User updated data for automation execution (`tc_minplacol01`); Verify cumulative order amounts trigger info message on Sales Forecast (`tc_sf04`).
**Failure Pattern:** The database max-value update and opening a Sales Forecast steps are undefined.
**Evidence:** Jenkins raises `UndefinedStepException` for both steps.
**Impact:** 2 failures
**Confidence:** High

## Commission-order customer query returned no rows

**Affected Features:** `commissionorders.feature`
**Affected Scenarios:** User creates new online order for verifying commision (`tc_commord01`).
**Failure Pattern:** “Result set after last row.”
**Evidence:** Jenkins reports an empty result set in `Customer.getCustomerID2`.
**Impact:** 1 failure
**Confidence:** High

## Console-only customer-agreement mismatch

**Affected Features:** `createorder.feature`
**Affected Scenarios:** User Creates new order (`tc_cno82`).
**Failure Pattern:** Expected `Studio production` but found `In house production`.
**Evidence:** The failed assertion appears in the console but not in the JUnit report’s 43 failure entries.
**Impact:** 1 console-only scenario; excluded from JUnit totals
**Confidence:** High for the console/JUnit discrepancy
