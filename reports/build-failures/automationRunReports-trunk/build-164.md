# Build Failure Report

## Build Summary

Build: [164](https://crossadv.atex.com/jenkins/job/automationRunReports-trunk/164/) | Date: 2026-12-02 19:04:33 UTC | Status: UNSTABLE  
Total Tests: 53 | Passed: 51 | Failed: 2 | Pass Rate: 96.2%

---

## Root Cause Groups

## Stock Orders filter-save dialog timeout

**Affected Features:**
- `reports_stockoforders.feature`

**Affected Scenarios:**
- Scenario at feature line 23 — failing step: `User Save created filter as "Filter Name"` (test case ID unavailable in Jenkins results)

**Failure Pattern:** Selenium timed out after 10 seconds waiting for the dialog's OK button to become clickable.

**Evidence:**
- The wait failed in `Reports_Orders_StockOfOrdersPage.setFiltername`.

**Impact:** 1 failure

**Confidence:** Medium

## Offer report data mismatch

**Affected Features:**
- `report_offer.feature`

**Affected Scenarios:**
- User verifying offer reports (`tc_offer01`)

**Failure Pattern:** The generated report's user value differed from the expected value.

**Evidence:**
- Assertion failed in `Reports_OffersPage.verifyData`; user values are omitted to protect personal information.

**Impact:** 1 failure

**Confidence:** Medium
