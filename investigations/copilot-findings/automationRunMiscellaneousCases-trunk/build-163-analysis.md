# Build 163 — Investigation Analysis

**Source report:** [build-163.md](../../../reports/build-failures/automationRunMiscellaneousCases-trunk/build-163.md)

## Summary

- Build 163 was **UNSTABLE**: 104 of 108 tests passed (96.3%).
- All four failures were in `subscriptionorder.feature`.

## Root Cause

- Two scenarios timed out waiting for buttons to become clickable.
- One scenario could not find the Subscribe link in an order row.
- One scenario timed out waiting for an EAN value to become visible.
- Jenkins evidence establishes these failure symptoms but does not establish their underlying causes.

## Affected Components

- `subscriptionorder.feature` — `User Creates new order for connecting it with Subscription order` (`TC_SUB_PRINT_OR_01`).
- `subscriptionorder.feature` — `User creating a subscription order` (`tc_subsord03`, `tc_subsord10`, `tc_subsord15`).

## Recommended Fix

- Inspect the corresponding page states and test data for the date-selection, order-action, EAN, and add-line steps.

## Prevention

- Keep UI readiness checks and subscription-order test data deterministic.
