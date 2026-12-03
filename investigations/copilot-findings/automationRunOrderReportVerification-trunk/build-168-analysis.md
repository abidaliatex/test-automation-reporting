## Summary

- Build 168 was **UNSTABLE**: 100 of 108 tests passed; 8 failed (92.59%).
- Jenkins reported generated-order data mismatches, unexpected filtered order numbers, an online-stock criteria count mismatch, and a Net-header timeout.
- See the [build report](../../../reports/build-failures/automationRunOrderReportVerification-trunk/build-168.md) for all failure evidence and scenario-step locations.

## Root Cause

- Jenkins confirms four generated-order data verification failures, two filtered-order mismatches, one criteria count mismatch, and one header-visibility timeout.
- The available Jenkins output does not establish underlying causes or expose test-case IDs.

## Affected Components

- `createorder.feature` — `User verify generated report data "Order Data"` (`:2537`)
- `printstockoforders.feature` — `User verify filtered order no "OnlyOrder"` (`:51`)
- `onlinestockoforders.feature` — `User verify specific criteria "query" "ExpectedValue" through DB` (`:24`)
- `stockOfOrdersCorrCode.feature` — `User verify generated report data "Order Data"` (`:24`)

## Recommended Fix

- Compare the reported order values, filtered results, and criteria count with their expected test data; inspect the column data shape for the invoice index error.

## Prevention

- Preserve expected-versus-actual values and column counts in report-verification failures.
