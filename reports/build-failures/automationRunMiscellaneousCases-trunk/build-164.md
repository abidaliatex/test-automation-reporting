# Build 164 — automationRunMiscellaneousCases-trunk

## Build Summary

Build: [164](https://crossadv.atex.com/jenkins/job/automationRunMiscellaneousCases-trunk/164/) | Date: 2026-12-15 03:33 UTC | Status: UNSTABLE  
Total Tests: 108 | Passed: 106 | Failed: 2 | Pass Rate: 98.1%

Counts are from the Jenkins test report; Maven logs 117 runs, including 9 skipped.

---

## Root Cause Groups

### EAN value not visible

**Affected Features:**
- `subscriptionorder.feature`

**Affected Scenarios:**
- User creating a subscription order (`tc_subsord10`)

**Failure Pattern:** Selenium timed out waiting for the expected EAN span to become visible.

**Evidence:**
- The wait expired after 10 seconds at `SubscriptionOrderPage.verifyEANNumber:985`, feature step line 342.
- The order had been saved before the EAN verification step.

**Impact:** 1 reported failure

**Confidence:** High for the observed timeout; underlying cause unknown.

### Subscription-order OK button not clickable

**Affected Features:**
- `subscriptionorder.feature`

**Affected Scenarios:**
- User creating a subscription order (`tc_subsord15`)

**Failure Pattern:** Selenium timed out waiting for the OK button to become clickable.

**Evidence:**
- The 10-second wait expired at `SubscriptionOrderPage.clickOk:240`, feature step line 467.
- An earlier attempt reached line verification and failed with expected `No Discount` but found `No discount`; later attempts timed out at OK.

**Impact:** 1 reported failure

**Confidence:** High for the observed timeout; underlying cause unknown.
