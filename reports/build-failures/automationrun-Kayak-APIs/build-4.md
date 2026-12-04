# Build 4 — automationrun-Kayak-APIs

## Build Summary

Build: [4](https://crossadv.atex.com/jenkins/job/automationrun-Kayak-APIs/4/)  
Date: 2026-12-03 14:32:35 UTC  
Status: UNSTABLE  
Total Tests: 8  
Passed: 8  
Failed: 0  
Pass Rate: 100%

---

## Root Cause Groups

## Unstable build status with no reported test failures

**Affected Features:**
- `newCustomers.feature`

**Affected Scenarios:**
- None failed. Jenkins reports all six API scenarios passed:
  - `get new customers registered within a valid date range - success` (`tc_getnewcustomers01`)
  - `get new customers for a date range with no registrations - not found` (`tc_getnewcustomers02`)
  - `get new customers with invalid date format - not found` (`tc_getnewcustomers03`)
  - `get new customers with startdate after enddate - not found` (`tc_getnewcustomers04`)
  - `get new customers without bearer token - failure` (`tc_getnewcustomers05`)
  - `get new customers with invalid bearer token - failure` (`tc_getnewcustomers06`)

**Failure Pattern:** Jenkins marked the build UNSTABLE although its JUnit report records 8 passed and 0 failed tests. The Maven console summary reports 0 tests, so the status discrepancy is unresolved.

**Evidence:**
- Jenkins build 4 result: `UNSTABLE`.
- Jenkins JUnit report: 8 passed, 0 failed, 0 skipped; all six API scenarios passed.
- Maven console summary: `Tests run: 0, Failures: 0, Errors: 0, Skipped: 0`.
- Maven warned that `org.testng:testng` is declared twice at versions 7.5 and 7.7.1; the log does not establish this as the cause of the unstable result.

**Impact:** 0 reported test failures; build status is unstable.

**Confidence:** Low — Jenkins evidence does not identify what marked the build unstable.
