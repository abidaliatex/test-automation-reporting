# Build 1 — Investigation Analysis

**Source report:** [build-1.md](../../../reports/build-failures/automationrun-Kayak-APIs/build-1.md)

## Summary

- Build 1 was **UNSTABLE**. Jenkins records 12 passed tests and one failed JUnit report entry.
- The failed entry is a zero-length `Cucumber.xml`; the console reports zero tests run.

## Root Cause

- The Cucumber JUnit report was empty. Available Jenkins output does not establish why it was empty.

## Affected Components

- Cucumber/JUnit report generation.
- No affected feature or scenario name was reported; Jenkins labels the failed entry `[empty]`.

## Recommended Fix

- Check why the test run produced an empty `Cucumber.xml` despite the pass entries in Jenkins.

## Prevention

- Ensure the generated Cucumber JUnit report is non-empty before Jenkins publishes it.
