# Build 2 — Investigation Analysis

**Source report:** [build-2.md](../../../reports/build-failures/automationrun-Kayak-APIs/build-2.md)

## Summary

- Build 2 was **UNSTABLE**; its Jenkins JUnit report records 8 passed and 0 failed tests.
- No affected test scenario is identified by the test results.

## Root Cause

- The available JUnit results do not explain why Jenkins marked the build UNSTABLE. The cause remains undetermined.

## Affected Components

- `Kayak Customers - New Customers API` test suite; all 8 recorded tests passed.

## Recommended Fix

- Inspect the Jenkins post-build status and test-result publisher configuration to identify the source of the UNSTABLE status. The available evidence does not support a test-level fix.

## Prevention

- Retain diagnostic output from post-test and result-publishing steps so future unstable builds can be traced to the step that set their status.
