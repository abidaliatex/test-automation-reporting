# Build 164 — Investigation Analysis

**Source report:** [build-164.md](../../../reports/build-failures/automationRunReports-trunk/build-164.md)

## Summary

- Build 164 was **UNSTABLE**: 51 of 53 tests passed (96.2%).
- Two scenarios failed, with distinct symptoms.

## Root Cause

- **Stock Orders filter save:** The test timed out waiting for the OK button to become clickable. Jenkins identifies the failed wait and page-object method, but not why the button was unavailable.
- **Offer report:** The generated user value differed from the expected value. The log confirms a data mismatch, but not its underlying cause.

## Affected Components

- `reports_stockoforders.feature` — filter-save flow (scenario at line 23; test case ID unavailable in Jenkins results).
- `report_offer.feature` — offer report verification (`tc_offer01`).

## Recommended Fix

- Check the dialog state when saving the stock-orders filter.
- Verify the offer report's expected and generated test data.

## Prevention

- Keep the filter-save dialog state deterministic and verify report data against stable test data.
