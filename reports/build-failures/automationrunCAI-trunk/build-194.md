## Build Summary

- Build: [194](https://crossadv.atex.com/jenkins/job/automationrunCAI-trunk/194/)
- Date: 2026-12-03 03:04:12 UTC
- Status: UNSTABLE
- Total Tests: 260
- Passed: 245
- Failed: 15
- Pass Rate: 94.2%

---

## Root Cause Groups

## Missing ad space for variant 3

**Affected Features:**
- `adapters.feature`
- `mc_orders.feature`

**Affected Scenarios:**
- User perform MC ORDER POST API - #1.1 (`tc_mc_ord_post_05`, FAILED)
- User perform MC ORDER POST API - #1.1 (`tc_mc_ord_post_03`, REGRESSION)

**Failure Pattern:** Expected HTTP 200; received HTTP 400.

**Evidence:**
- Both responses report no ad space found for variant ID `3`.

**Impact:** 2 failures · **Confidence:** High

## Adapters GET returns unexpected HTTP errors

**Affected Features:**
- `adapters.feature`

**Affected Scenarios:**
- User perform ADAPTERS GET API - #1.1 (`tc_getadapters02`, REGRESSION)
- User perform ADAPTERS GET API - #1.1 (`tc_getadapters05`, REGRESSION)

**Failure Pattern:** Expected HTTP 200; received HTTP 400 and HTTP 500, respectively.

**Evidence:**
- Jenkins reports status-code assertion failures; the underlying causes are not established by the test output.

**Impact:** 2 failures · **Confidence:** Low

## Base GET responses differ from expected data

**Affected Features:**
- `base.feature`

**Affected Scenarios:**
- User perform BASE GET API - #1.1 (`tc_getbase10`, REGRESSION)
- User perform BASE GET API - #1.1 (`tc_getbase22`, REGRESSION)

**Failure Pattern:** Returned values differ from the expected response; one case includes an unexpected `PROD2` value.

**Evidence:**
- Both failures are response-field assertions in `base.feature`.

**Impact:** 2 failures · **Confidence:** Medium

## Customer GET responses differ from expected data

**Affected Features:**
- `customerapi.feature`

**Affected Scenarios:**
- User perform CUSTOMER GET API - #1.20 (`tc_cust29`, FAILED)
- User perform CUSTOMER GET API - #1.1 (`tc_cust24`, REGRESSION)
- User perform CUSTOMER GET API - #1.1 (`tc_cust25`, REGRESSION)

**Failure Pattern:** Returned fields or collections differ from the expected values.

**Evidence:**
- `tc_cust29` expected 2 values but received 4; the other two cases failed response-field comparisons.

**Impact:** 3 failures · **Confidence:** Medium

## DWL GET responses differ from expected data

**Affected Features:**
- `dwl.feature`

**Affected Scenarios:**
- User perform DWL GET API - #1.1 (`tc_getdwl01`, FAILED)
- User perform DWL GET API - #1.2 (`tc_getdwl02`, FAILED)

**Failure Pattern:** The response body differs from its fixture; one expected five IDs but received four.

**Evidence:**
- Jenkins reports a body comparison failure and a collection-size mismatch.

**Impact:** 2 failures · **Confidence:** Medium

## MC order PATCH uses a zero order number

**Affected Features:**
- `mc_orders.feature`

**Affected Scenarios:**
- User perform MC ORDER PATCH API - #1.1 (`tc_mc_ord_patch_09`, FAILED)

**Failure Pattern:** Expected HTTP 200; received HTTP 400 because `ono` was `0`.

**Evidence:**
- API validation reports that `ono` must not be null or zero.

**Impact:** 1 failure · **Confidence:** High

## Print order POST fails during service-fee loading

**Affected Features:**
- `print_orders.feature`

**Affected Scenarios:**
- User perform PRINT ORDER POST API - #1.1 (`tc_print_ord_post_01`, REGRESSION)
- User perform PRINT ORDER POST API - #1.2 (`tc_print_ord_post_07`, FAILED)
- User perform PRINT ORDER POST API - #1.3 (`tc_print_ord_post_08`, FAILED)

**Failure Pattern:** Expected HTTP 200; received HTTP 500.

**Evidence:**
- All three failures report `FServprices` could not be lazily initialized because there was no active session.

**Impact:** 3 failures · **Confidence:** High
