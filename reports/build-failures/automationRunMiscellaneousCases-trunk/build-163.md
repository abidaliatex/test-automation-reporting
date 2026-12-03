# Build 163 — automationRunMiscellaneousCases-trunk

## Build Summary

Build: [163](https://crossadv.atex.com/jenkins/job/automationRunMiscellaneousCases-trunk/163/) | Date: 2026-12-03 | Status: UNSTABLE  
Total Tests: 108 | Passed: 104 | Failed: 4 | Pass Rate: 96.3%

---

## Root Cause Groups

## Subscription-order controls did not become clickable

**Affected Features:**
- `subscriptionorder.feature`

**Affected Scenarios:**
- User Creates new order for connecting it with Subscription order (TC_SUB_PRINT_OR_01)
- User creating a subscription order (tc_subsord15)

**Failure Pattern:** Selenium timed out waiting for buttons to become clickable during issue-date selection and add-line confirmation.

**Evidence:**
- Issue-date selection timed out waiting for `//button[@class='btn btn-primary ng-binding']`.
- Add-line confirmation timed out waiting for `//*[@id='ok']`.

**Impact:** 2 failures

**Confidence:** Medium

## Subscription action missing from order row

**Affected Features:**
- `subscriptionorder.feature`

**Affected Scenarios:**
- User creating a subscription order (tc_subsord03)

**Failure Pattern:** Selenium could not locate the Subscribe action in the matching order row.

**Evidence:**
- The subscription-link XPath returned `no such element`.

**Impact:** 1 failure

**Confidence:** High

## EAN value was not visible

**Affected Features:**
- `subscriptionorder.feature`

**Affected Scenarios:**
- User creating a subscription order (tc_subsord10)

**Failure Pattern:** Selenium timed out waiting for the expected EAN value to become visible.

**Evidence:**
- The expected EAN span was not visible within the 10-second wait.

**Impact:** 1 failure

**Confidence:** High
