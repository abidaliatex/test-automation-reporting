# Build 169 Investigation

**Source report:** [build-169.md](../../../reports/build-failures/automationRunOrderReportVerification-trunk/build-169.md)

## Summary

- Build 169 was UNSTABLE: 100 passed, 8 failed and 24 were skipped; 92.6% of executed tests passed.

## Root Cause

- Four failures share net-value mismatches, two share filtered order-number mismatches, one has a database criteria mismatch, and one timed out waiting for the Net header.
- The log establishes these symptoms, not their underlying causes.

## Affected Components

- Stock of Orders report verification: generated net values, print order-number filtering, online line-item criteria, and correction-code report display.
- All eight affected scenarios and their test case names are listed in the [source report](../../../reports/build-failures/automationRunOrderReportVerification-trunk/build-169.md).

## Recommended Fix

- Compare the reported and expected values, filter inputs and database criteria; inspect the Net header rendering for the timed-out scenario before changing code or test data.

## Prevention

- Check report data and column visibility in targeted regression coverage.
