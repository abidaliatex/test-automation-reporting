## Build Summary

Build: [3](https://crossadv.atex.com/jenkins/job/automationrun-Kayak-APIs/3/)  
Date: 2026-12-03  
Status: UNSTABLE  
Total Tests: 8  
Passed: 8  
Failed: 0  
Pass Rate: 100%

---

## Root Cause Groups

## Cucumber report output missing

**Affected Features:**
- None identified; Jenkins did not process any Cucumber JSON reports.

**Affected Scenarios:**
- No failing scenarios were reported. The six API test cases in the Jenkins test report passed:
  - `tc_getnewcustomers01` — get new customers registered within a valid date range - success
  - `tc_getnewcustomers02` — get new customers for a date range with no registrations - not found
  - `tc_getnewcustomers03` — get new customers with invalid date format - not found
  - `tc_getnewcustomers04` — get new customers with startdate after enddate - not found
  - `tc_getnewcustomers05` — get new customers without bearer token - failure
  - `tc_getnewcustomers06` — get new customers with invalid bearer token - failure

**Failure Pattern:** Build status changed to UNSTABLE during Cucumber report publishing despite successful test execution.

**Evidence:**
- Jenkins test report: 8 passed, 0 failed.
- Maven completed with `BUILD SUCCESS`.
- Cucumber Reports processed 0 JSON files and reported `Missing report result - report was not successfully completed`.

**Impact:** 0 test failures; build marked UNSTABLE.

**Confidence:** High
