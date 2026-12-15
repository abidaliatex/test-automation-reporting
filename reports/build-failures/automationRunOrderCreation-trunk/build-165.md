# Build 165 — automationRunOrderCreation-trunk

## Build Summary

Build: [165](https://crossadv.atex.com/jenkins/job/automationRunOrderCreation-trunk/165/) | Date: 2026-12-14 20:18 UTC | Status: UNSTABLE  
Total Tests: 282 | Passed: 251 | Failed: 31 | Pass Rate: 89.0%

Jenkins' published test report has no skipped cases; the Maven console separately reports 354 runs, including 72 skipped.

## Root Cause Groups

## Missing online job notes test data

**Affected Features:** `onlineJobNotes.feature`

**Affected Scenarios:**
- User Testing Online Job Notes (`tc_jobNotes01`, `tc_jobNotes02`, `tc_jobNotes03`, `tc_jobNotes04`, `tc_jobNotes05`, `tc_jobNotes06`)

**Failure Pattern:** `NoSuchFileException: onlinejobNotes.csv`.

**Evidence:** The source-file selection step fails before the scenarios can run.

**Impact:** 6 failures  
**Confidence:** High

## Print order edit control unavailable

**Affected Features:** `jobNotes.feature`

**Affected Scenarios:**
- User Testing Job Notes (`tc_jobNotes01`, `tc_jobNotes03`, `tc_jobNotes04`, `tc_jobNotes05`, `tc_jobNotes06`)

**Failure Pattern:** The print order edit button does not become visible.

**Evidence:** Selenium waits 10 seconds for `js-sc-editOrder`; the reason it is unavailable is not established.

**Impact:** 5 failures  
**Confidence:** High for the observed failure pattern

## Job notes value mismatch

**Affected Features:** `jobNotes.feature`

**Affected Scenarios:**
- User Testing Job Notes (`tc_jobNotes02`, `tc_jobNotes07`, `tc_jobNotes08`, `tc_jobNotes09`)

**Failure Pattern:** `expected [Automation] but found []`.

**Evidence:** Four job notes assertions return an empty value; the underlying cause is not established.

**Impact:** 4 failures  
**Confidence:** High for the observed mismatch

## Top order save clicks intercepted

**Affected Features:** `toporder.feature`

**Affected Scenarios:**
- User Creates new order (`tc_topord02`, `tc_topord03`, `tc_topord04`, `tc_topord05`, `tc_topord06`)

**Failure Pattern:** `ElementClickInterceptedException` on the save button.

**Evidence:** Selenium reports a `ui-select-choices-row-inner` element would receive the click instead.

**Impact:** 5 failures  
**Confidence:** High

## Undefined Cucumber steps

**Affected Features:** `minmaxplacementcol.feature`, `salesForecast.feature`

**Affected Scenarios:**
- User updated placement codes for automation execution (`tc_minplacol01`)
- Delete Sales Forecast created for automation testing (`tc_sf_clean`)

**Failure Pattern:** `UndefinedStepException`.

**Evidence:** Steps to set the column maximum through the database and open a Sales Forecast are undefined.

**Impact:** 2 failures  
**Confidence:** High

## Sales Forecast order not found

**Affected Features:** `salesForecast.feature`

**Affected Scenarios:**
- Verify order within forecast amount links and saves normally (`tc_sf03`)
- Verify cumulative order amounts trigger info message on Sales Forecast (`tc_sf04`)

**Failure Pattern:** Order with invoice text `SF_LessAmount` not found in Recent Orders.

**Evidence:** Both assertions report `expected [true] but found [false]`; why the order is absent is not established.

**Impact:** 2 failures  
**Confidence:** High for the observed missing order

## Other order UI waits

**Affected Features:** `commissionorders.feature`, `createorder.feature`, `duplicateOrders.feature`, `onlineorder.feature`

**Affected Scenarios:**
- User creates new online order for verifying commision (`tc_commord02`)
- User Creates new print order (`tc_cno66`)
- User Creates Module (`tc_cno01`)
- User Creates new order (`tc_lineitem02`, `tc_lineitem03`)
- User Creates new online order (`tc_onlinecashorder01`)

**Failure Pattern:** Selenium times out waiting for save, edit, or search controls.

**Evidence:** The save button remained visible for `tc_commord02`; the edit control was not visible for `tc_lineitem02` and `tc_lineitem03`. These symptoms may have different causes.

**Impact:** 6 failures  
**Confidence:** High for the observed timeouts; low for a shared cause

## Commission database result exhausted

**Affected Features:** `commissionorders.feature`

**Affected Scenarios:**
- User creates new online order for verifying commision (`tc_commord01`)

**Failure Pattern:** `SQLException: Result set after last row`.

**Evidence:** The JDBC result set was read after its last row; the reason is not established.

**Impact:** 1 failure  
**Confidence:** High for the observed exception
