# Build 3 — Investigation Analysis

**Source report:** [build-3.md](../../../reports/build-failures/automationrun-Kayak-APIs/build-3.md)

## Summary

- Build 3 was **UNSTABLE** although the Jenkins test report recorded 8 passed and 0 failed.

## Root Cause

- The Cucumber Reports post-build step found no JSON report files to process and changed the build result to UNSTABLE.
- Maven itself completed successfully. Jenkins evidence does not indicate scenario failures.

## Affected Components

- Cucumber report generation/publication for `automationrun-Kayak-APIs`.
- No failed test feature or scenario was identified.

## Recommended Fix

- Check why the run produced no Cucumber JSON files and confirm the report step's configured input location matches the generated output.

## Prevention

- Verify report output exists at the configured location before publishing; alert separately on missing reports and failed tests.
