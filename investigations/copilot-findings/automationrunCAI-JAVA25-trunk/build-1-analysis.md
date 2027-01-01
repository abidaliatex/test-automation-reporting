# Build 1 investigation

**Source report:** [Build 1](../../../reports/build-failures/automationrunCAI-JAVA25-trunk/build-1.md)

## Summary

- Jenkins marked build 1 **UNSTABLE**: 220 passed and 45 failed records (83.0%); one failure is an empty JUnit file, not a scenario.

## Root Cause

- NMI returned 404 for four POSTs and 405 for four PATCHes; the endpoint or method configuration may be unavailable.
- Six activity negative tests expected 500 but received 400/404; confirm the intended contract before changing expectations. Another expected 500 but received 201 for an alleged duplicate asset.
- Missing activity assets and file-read errors affected six records; the data and storage causes may differ.
- Three custom-field schema checks found a missing required `value`. Two order creations reported no adspace for variant 3.
- Nine data/configuration assertions and nine other API errors have distinct symptoms; a shared root cause is not established.
- Jenkins also recorded a zero-length `Cucumber.xml`.

## Affected Components

- NMI, customer activities, adapters, base, customer, DWL, MC and print-order APIs; JUnit reporting. The source report lists every affected scenario.

## Recommended Fix

- Check NMI routing, activity fixtures/storage, custom-field contract and adspace configuration against the failing responses; investigate remaining API errors individually.
- Repair or exclude the empty JUnit report only after identifying why it is produced.

## Prevention

- Validate test fixtures and API contracts before the run, and verify generated JUnit reports are non-empty.
