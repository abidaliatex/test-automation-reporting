## Build Summary

- **Build:** [automationRunReports-trunk #165](https://crossadv.atex.com/jenkins/job/automationRunReports-trunk/165/) (UNSTABLE, 2026-12-14 20:06 UTC)
- **Total Tests:** 53
- **Passed:** 51
- **Failed:** 2
- **Pass Rate:** 96.23%

### Summary

- Two distinct failure patterns; [source report](../../../reports/build-failures/automationRunReports-trunk/build-165.md).

## Root Cause Groups

## Stock-of-orders filter confirmation timeout

**Affected Features:**
- `reports_stockoforders.feature`

**Affected Scenarios:**
- Perform Filter Actions for Stock of Order (`tc_pfa01`)

**Failure Pattern:** The OK button did not become clickable within 10 seconds.

**Evidence:**
- Save-filter step: `reports_stockoforders.feature:23`.
- `Reports_Orders_StockOfOrdersPage.setFiltername:656` → `Action.click:387`.

**Impact:** 1 failure

**Confidence:** High for the timeout; the underlying cause is unconfirmed.

## Offer report data mismatch

**Affected Features:**
- `report_offer.feature`

**Affected Scenarios:**
- User verifying offer reports (`tc_offer01`)

**Failure Pattern:** Expected person value differed from the actual person value (both redacted).

**Evidence:**
- Offer-data verification: `report_offer.feature:70`.
- Assertion: `Reports_OffersPage.verifyData:91`.

**Impact:** 1 failure

**Confidence:** High for the mismatch; the underlying cause is unconfirmed.

### Root Cause

- The timeout may reflect dialog timing or locator behavior; the mismatch may reflect report data or test expectations. Neither is established by the logs.

### Affected Components

- Stock-of-orders filter saving and offer report data verification.

### Recommended Fix

- Inspect the confirmation dialog and compare the offer report with its test fixture.

### Prevention

- Check dialog readiness and keep report fixtures consistent with test data.
