# Weekly Test Failure Summary

**Period:** 2026-12-25 → 2026-12-31 (UTC)<br>
**Generated:** 2027-01-01<br>
**Observed builds:** 0 | **Jobs with reports:** 0 | **Reported failures:** 0

The summary covers build failure reports dated within the period, not all Jenkins builds. No reports in the repository are dated within this period. Zero reported failures does not mean that no builds ran or failed.

---

## Root Cause Groups

No root cause groups were reported for this period. Their absence does not establish that earlier failures were resolved.

| Root Cause | Affected Jobs | Total Failures | First Seen | Still Active | Confidence |
|---|---|---:|---|---|---|
| None reported | — | — | — | — | — |

## Key Observations

- The latest report is for `automationrunCAI-JAVA25-trunk` #1 on 2027-01-01, after this period. Its 45 reported failures comprise 44 scenario failures and one empty JUnit report.
- The other five reports in the snapshot are dated 2026-12-14 or 2026-12-15, before this period.
- Jenkins confirmed on 2027-01-01 that these are the latest builds of the six listed jobs, all UNSTABLE. This does not establish the status of other jobs.
- No current-period reports are available to assess new failure patterns or whether earlier root causes are still active.

## Recommended Actions

1. Check Jenkins for builds and failures across all relevant jobs during the reporting period, and ensure their reports are available.
2. Triage the post-period API and JUnit failures below, then verify whether they persist in subsequent builds.
3. Review the older unstable builds and verify their current status after subsequent runs.

## Post-period Failure Breakdown

[automationrunCAI-JAVA25-trunk #1](../reports/build-failures/automationrunCAI-JAVA25-trunk/build-1.md) reports these symptom groups on 2027-01-01; they are excluded from the weekly totals. Shared underlying causes are not proven.

| Reported symptom | Failures |
|---|---:|
| NMI endpoint or method unavailable | 8 |
| Activity negative-test status expectations | 6 |
| Duplicate asset accepted | 1 |
| Activity asset data or storage unavailable | 6 |
| Custom-field schema mismatch | 3 |
| Expected data or configuration differs | 9 |
| No adspace for order variant | 2 |
| Other API failures | 9 |
| Empty JUnit report | 1 |

## Latest Build Triage Snapshot

These builds are outside the reporting period; the first is newer and the others are older.

| Build ID | Date (UTC) | Status | Failing Tests / Steps |
|---|---|---|---|
| [automationrunCAI-JAVA25-trunk #1](../reports/build-failures/automationrunCAI-JAVA25-trunk/build-1.md) | 2027-01-01 13:15 | UNSTABLE | 44 scenario failures across API tests and one empty JUnit report |
| [automationRunOrderCreation-trunk #165](../reports/build-failures/automationRunOrderCreation-trunk/build-165.md) | 2026-12-14 20:18 | UNSTABLE | 31 failures; missing CSV, UI waits, mismatches, undefined steps, and database exception |
| [automationRunOrderReportVerification-trunk #169](../reports/build-failures/automationRunOrderReportVerification-trunk/build-169.md) | 2026-12-15 02:20 | UNSTABLE | 8 failures; net, order number, and criteria mismatches; Net column wait |
| [automationRunReports-trunk #165](../reports/build-failures/automationRunReports-trunk/build-165.md) | 2026-12-14 20:06 | UNSTABLE | 2 failures; filter confirmation timeout and offer data mismatch |
| [automationrunCAI-trunk #195](../reports/build-failures/automationrunCAI-trunk/build-195.md) | 2026-12-15 04:37 | UNSTABLE | 23 failures; API validation, status and data mismatches, and exceptions |
| [automationRunMiscellaneousCases-trunk #164](../reports/build-failures/automationRunMiscellaneousCases-trunk/build-164.md) | 2026-12-15 03:33 | UNSTABLE | 2 failures; EAN visibility and OK button timeouts |

---

*This dashboard is regenerated weekly from the build reports in `reports/build-failures/`.*
