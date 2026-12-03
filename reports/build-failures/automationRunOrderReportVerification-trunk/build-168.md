## Build Summary

Build: [168](https://crossadv.atex.com/jenkins/job/automationRunOrderReportVerification-trunk/168/)<br>
Date: 2026-12-03<br>
Status: UNSTABLE<br>
Total Tests: 108<br>
Passed: 100<br>
Failed: 8<br>
Pass Rate: 92.59%

---

## Root Cause Groups

Jenkins exposes failing scenario steps and feature locations, but not test-case IDs. The exact test-case names/IDs are therefore unavailable; affected scenario steps are listed below.

## Generated Order Report Data Verification

**Affected Features:**
- `createorder.feature`

**Affected Scenarios:**
- `User verify generated report data "Order Data"` (`createorder.feature:2537`; test-case ID not exposed)

**Failure Pattern:** Report data assertions returned mismatched Net values; invoice-column verification also accessed an index outside the available columns.

**Evidence:**
- Expected `103.00`, found `102.00` (2 failures).
- Expected `7,905.60`, found `7,115.04`.
- Invoice verification raised `ArrayIndexOutOfBoundsException: Index 5 out of bounds for length 5`.

**Impact:** 4 failures

**Confidence:** Medium

## Filtered Order Number Mismatch

**Affected Features:**
- `printstockoforders.feature`

**Affected Scenarios:**
- `User verify filtered order no "OnlyOrder"` (`printstockoforders.feature:51`; test-case ID not exposed)

**Failure Pattern:** The check expected an empty order number but found a value.

**Evidence:**
- Expected `[]`, found `926332`.
- Expected `[]`, found `90000353`.

**Impact:** 2 failures

**Confidence:** Medium

## Online Stock Criteria Count Mismatch

**Affected Features:**
- `onlinestockoforders.feature`

**Affected Scenarios:**
- `User verify specific criteria "query" "ExpectedValue" through DB` (`onlinestockoforders.feature:24`; test-case ID not exposed)

**Failure Pattern:** Database criteria verification returned two results instead of one.

**Evidence:**
- Expected `1`, found `2`.

**Impact:** 1 failure

**Confidence:** Medium

## Net Column Visibility Timeout

**Affected Features:**
- `stockOfOrdersCorrCode.feature`

**Affected Scenarios:**
- `User verify generated report data "Order Data"` (`stockOfOrdersCorrCode.feature:24`; test-case ID not exposed)

**Failure Pattern:** Selenium timed out waiting for the Net column header to become visible.

**Evidence:**
- Visibility wait for `//span[contains(text(),'Net')]//parent::div//parent::th` timed out after 10 seconds.

**Impact:** 1 failure

**Confidence:** Medium
