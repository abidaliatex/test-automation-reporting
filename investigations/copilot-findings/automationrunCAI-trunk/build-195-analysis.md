# Build 195 investigation

**Source report:** [build-195.md](../../../reports/build-failures/automationrunCAI-trunk/build-195.md)

## Summary

- Build 195 was UNSTABLE: 237 of 260 tests passed; 23 failed.

## Root Cause

- Two online order requests reported missing adspace for variant `3`; another update supplied order number `0`. A mapped-order GET separately returned HTTP 400 without a reported reason.
- Adapter mapped-adspace lookup raised a `NullPointerException`; three print-order requests failed to initialize a service-fee collection without a session.
- Seven activity negative tests expected HTTP 500 but received 400, 404, or 409. Seven other tests had response-data mismatches; their individual causes are unconfirmed.
- One print-order request was rejected because a payer EAN was required.

## Affected Components

- Adapter, MC order, print order, customer activity, base, customer, and DWL APIs; all affected scenarios are listed in the source report.

## Recommended Fix

- Check variant/adspace and payer EAN configuration, the zero order number, and the two server exceptions.
- Confirm activity status contracts and reconcile response expectations with the intended data and version.

## Prevention

- Validate test prerequisites and keep API contract and reference-data assertions aligned with the test environment.
