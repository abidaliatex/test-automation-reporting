# Weekly Test Failure Summary

**Period:** 2026-12-18 → 2026-12-24 (UTC)<br>
**Generated:** 2026-12-25<br>
**Observed builds:** 0 | **Jobs with reports:** 0 | **Reported failures:** 0

The summary covers build failure reports dated within the period, not all Jenkins builds. No reports in the repository are dated within this period. Zero reported failures does not mean that no builds ran or failed.

---

## Root Cause Groups

No root cause groups were reported for this period. Their absence does not establish that earlier failures were resolved.

| Root Cause | Affected Jobs | Total Failures | First Seen | Still Active | Confidence |
|---|---|---:|---|---|---|
| None reported | — | — | — | — | — |

## Key Observations

- The most recent reports for the five jobs below are dated 2026-12-14 or 2026-12-15, outside this period.
- Jenkins confirmed on 2026-12-25 that those reports correspond to the latest build of each listed job. All five builds remain UNSTABLE; this does not establish the status of other jobs.
- No current-period reports are available to assess new failure patterns or whether earlier root causes are still active.

## Recommended Actions

1. Check Jenkins for builds and failures across all relevant jobs during the reporting period, and ensure their reports are available.
2. Triage the latest unstable builds below and verify whether their failures persist in subsequent builds.

## Latest Build Triage Snapshot

These are older builds, not builds observed during this reporting period.

| Build ID | Date (UTC) | Status | Failing Tests / Steps |
|---|---|---|---|
| [automationRunOrderCreation-trunk #165](../reports/build-failures/automationRunOrderCreation-trunk/build-165.md) | 2026-12-14 20:18 | UNSTABLE | 31 failures; missing CSV, UI waits, mismatches, undefined steps, and database exception |
| [automationRunOrderReportVerification-trunk #169](../reports/build-failures/automationRunOrderReportVerification-trunk/build-169.md) | 2026-12-15 02:20 | UNSTABLE | 8 failures; net, order number, and criteria mismatches; Net column wait |
| [automationRunReports-trunk #165](../reports/build-failures/automationRunReports-trunk/build-165.md) | 2026-12-14 20:06 | UNSTABLE | 2 failures; filter confirmation timeout and offer data mismatch |
| [automationrunCAI-trunk #195](../reports/build-failures/automationrunCAI-trunk/build-195.md) | 2026-12-15 04:37 | UNSTABLE | 23 failures; API validation, status and data mismatches, and exceptions |
| [automationRunMiscellaneousCases-trunk #164](../reports/build-failures/automationRunMiscellaneousCases-trunk/build-164.md) | 2026-12-15 03:33 | UNSTABLE | 2 failures; EAN visibility and OK button timeouts |

---

*This dashboard is regenerated weekly from the build reports in `reports/build-failures/`.*
