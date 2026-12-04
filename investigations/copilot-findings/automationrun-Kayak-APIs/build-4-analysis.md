# Build 4 — Investigation Analysis

**Source report:** [build-4.md](../../../reports/build-failures/automationrun-Kayak-APIs/build-4.md)

## Summary

- Build 4 finished **UNSTABLE**.
- Jenkins' JUnit report records 8 passed tests and no failures; all six `newCustomers.feature` API scenarios passed.

## Root Cause

- No scenario-level test failure explains the unstable result.
- The Maven console reports 0 tests, conflicting with Jenkins' eight reported passes. The log also warns of duplicate TestNG dependencies (7.5 and 7.7.1), but does not link that warning to the build status.
- The reason Jenkins marked the build unstable cannot be determined from the available evidence.

## Affected Components

- `newCustomers.feature` — all six API scenarios passed.
- Jenkins/Maven test-result reporting — the reported test counts and final build status do not align.

## Recommended Fix

- Check the Jenkins post-build status and test-report publishing steps to identify the source of the UNSTABLE result and reconcile the test counts.

## Prevention

- Keep Maven and Jenkins test-result reporting consistent, and resolve the duplicate TestNG declaration after confirming the intended dependency version.
