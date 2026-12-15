# Build 165 — Investigation

**Source report:** [build-165.md](../../../reports/build-failures/automationRunOrderCreation-trunk/build-165.md)

## Summary

- UNSTABLE: 31 of 282 published test cases failed; 251 passed.

## Root Cause

- Missing `onlinejobNotes.csv` caused six failures; undefined steps caused two.
- Five top-order saves were intercepted by a selection element.
- The remaining failures include unavailable UI controls, empty job notes, a missing forecast order, and an exhausted database result set. Their underlying causes are not established.

## Affected Components

- Online and print job notes, order creation and saving, commission orders, placement configuration, and Sales Forecast. All affected scenarios and test case IDs are in the source report.

## Recommended Fix

- Restore the missing test data and implement or correct the undefined steps; investigate the remaining failures using the reported UI and data symptoms.

## Prevention

- Validate test data and Cucumber step definitions before execution; check UI readiness and required order data in test setup.
