## Build Summary

- **Build ID:** [automationRunReports-trunk #165](https://crossadv.atex.com/jenkins/job/automationRunReports-trunk/165/)
- **Date:** 2026-12-14 20:06 UTC
- **Status:** UNSTABLE
- **Total Tests:** 53
- **Passed:** 51
- **Failed:** 2
- **Pass Rate:** 96.23%

## Failing Tests / Steps

- `tc_pfa01`: saving a stock-of-orders filter timed out waiting for an OK button.
- `tc_offer01`: verifying generated offer data failed because the expected and actual person values differed; both are redacted.

## Root Cause Groups

## Stock-of-orders filter confirmation timeout

**Affected Features:**
- `reports_stockoforders.feature`

**Affected Scenarios:**
- Perform Filter Actions for Stock of Order (`tc_pfa01`)

**Failure Pattern:** The OK button did not become clickable within 10 seconds.

**Evidence:**
- `User Save created filter as "Filter Name"` failed at `reports_stockoforders.feature:23`.
- `Reports_Orders_StockOfOrdersPage.setFiltername:656` called `Action.click:387`.

**Impact:** 1 failure

**Confidence:** High for the timeout; the underlying cause is unconfirmed.

## Offer report data mismatch

**Affected Features:**
- `report_offer.feature`

**Affected Scenarios:**
- User verifying offer reports (`tc_offer01`)

**Failure Pattern:** Expected person value differed from the actual person value (both redacted).

**Evidence:**
- `User verify generated data for offer "verify Data"` failed at `report_offer.feature:70`.
- The assertion originated in `Reports_OffersPage.verifyData:91`.

**Impact:** 1 failure

**Confidence:** High for the mismatch; the underlying cause is unconfirmed.
