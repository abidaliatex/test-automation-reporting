# Build 194 — Investigation Analysis

**Source report:** [build-194.md](../../../reports/build-failures/automationrunCAI-trunk/build-194.md)

## Summary

- Build 194 was **UNSTABLE**: 245 of 260 tests passed (94.2%); 15 were classified as failed or regression.
- Failures span seven groups across adapters, base, customer, DWL, MC order, and print order APIs.

## Root Cause

- **Missing ad space:** `tc_mc_ord_post_05` (`adapters.feature`) and `tc_mc_ord_post_03` (`mc_orders.feature`) received HTTP 400 instead of 200. Both report no ad space for variant ID `3`.
- **Adapters GET errors:** `tc_getadapters02` and `tc_getadapters05` received HTTP 400 and 500 instead of 200. Available test output does not establish why.
- **Base GET response mismatches:** `tc_getbase10` and `tc_getbase22` returned values that differed from their expected fixtures; `tc_getbase10` included an unexpected `PROD2` value.
- **Customer GET response mismatches:** `tc_cust29`, `tc_cust24`, and `tc_cust25` failed field or collection assertions. `tc_cust29` expected 2 values but received 4.
- **DWL GET response mismatches:** `tc_getdwl01` differed from its expected response body; `tc_getdwl02` expected five IDs but received four.
- **Invalid MC order PATCH input:** `tc_mc_ord_patch_09` received HTTP 400 because `ono` was `0`, which the API rejects.
- **Print order service-fee loading:** `tc_print_ord_post_01`, `tc_print_ord_post_07`, and `tc_print_ord_post_08` all received HTTP 500 with the same `FServprices` lazy-initialization error (no active session).

## Affected Components

- Features: `adapters.feature`, `base.feature`, `customerapi.feature`, `dwl.feature`, `mc_orders.feature`, and `print_orders.feature`.
- Impact: all 15 failed or regression scenarios listed in the source report.

## Recommended Fix

- Investigate the repeated service-fee session error and missing variant ad-space configuration.
- Check API test data and expected fixtures for the response mismatches; correct the PATCH input if the test is intended to exercise a successful update.

## Prevention

- Validate required API data and request fields before asserting successful responses.
- Keep response fixtures aligned with the test environment and monitor recurring backend exceptions.
