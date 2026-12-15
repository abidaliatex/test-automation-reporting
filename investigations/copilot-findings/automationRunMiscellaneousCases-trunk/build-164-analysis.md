# Build 164 — Investigation

**Source report:** [build-164.md](../../../reports/build-failures/automationRunMiscellaneousCases-trunk/build-164.md)

## Summary

- Build 164 was **UNSTABLE**: 106 of 108 Jenkins-reported tests passed (98.1%).

## Root Cause

- `tc_subsord10`: EAN visibility wait timed out after saving the subscription order.
- `tc_subsord15`: OK button clickability wait timed out; an earlier attempt instead found `No discount` where `No Discount` was expected.
- The logs establish the failure symptoms, not why the elements were unavailable or why the text differed.

## Affected Components

- `subscriptionorder.feature`: User creating a subscription order (`tc_subsord10`, `tc_subsord15`).
- `SubscriptionOrderPage.verifyEANNumber`, `clickOk`, and `verifyLine`.

## Recommended Fix

- Investigate the EAN display, OK dialog state, and discount-label casing against the expected behavior.

## Prevention

- Check these subscription-order flows and expected labels in regression coverage.
