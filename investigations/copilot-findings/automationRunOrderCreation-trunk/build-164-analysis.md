# Build 164 — Investigation Analysis

**Source report:** [build-164.md](../../../reports/build-failures/automationRunOrderCreation-trunk/build-164.md)

## Summary

- Build 164 was **UNSTABLE**: 239 of 282 JUnit tests passed; 43 failed (84.8% pass rate).
- The JUnit failures span UI readiness/click interception, missing test data, empty result assertions, undefined steps, and a database query returning no rows.
- The console also contains three failed scenarios that are not reconciled to the JUnit failure entries.

## Root Cause

- Jenkins directly reports the failed selector waits, intercepted clicks, missing `onlinejobNotes.csv`, empty assertions/results, and undefined steps.
- The underlying application or environment cause for the UI and empty-data failures is not established by these logs.
- Console-only failures were not included in the JUnit total; the discrepancy needs reconciliation before treating them as additional test failures.

## Affected Components

- Order creation and material editing: `createorder.feature`, `duplicateOrders.feature`, `toporder.feature`, `wordcount.feature`, `EditorAdsClass.feature`
- Job Notes and online jobs: `jobNotes.feature`, `onlineJobNotes.feature`, `onlineJob.feature`, `onlineorder.feature`
- Revised orders, Sales Forecast, commission orders, and placement codes.

## Recommended Fix

- Confirm the test-data file and the two undefined Cucumber steps are available to the job.
- Inspect the reported UI controls and empty query/assertion inputs; do not infer an application defect from the waits alone.
- Reconcile the three console-only failed scenarios with the JUnit report before updating the failure total.

## Prevention

- Validate required test data and step definitions before execution.
- Keep UI readiness checks aligned with scenario controls and ensure build summaries reconcile console outcomes with JUnit results.
