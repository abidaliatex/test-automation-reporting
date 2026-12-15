# Build 195 failure report

## Build Summary

- Build: [automationrunCAI-trunk #195](https://crossadv.atex.com/jenkins/job/automationrunCAI-trunk/195/)
- Date: 2026-12-15 04:37:25 UTC | Status: UNSTABLE
- Total Tests: 260 | Passed: 237 | Failed: 23 | Pass Rate: 91.2%

## Root Cause Groups

### Missing adspace for variant

**Affected Features:** `adapters.feature`, `mc_orders.feature`

**Affected Scenarios:**
- Create new order for adapter, online (tc_mc_ord_post_05)
- Create new order, online (tc_mc_ord_post_03)

**Failure Pattern:** HTTP 200 expected, HTTP 400 returned.

**Evidence:** Both responses report `error.ws.caivalidation.non.existing.adspace.for.variant`: no adspace for variant `3`.

**Impact:** 2 failures | **Confidence:** High for the validation failure; underlying configuration cause unconfirmed.

### Adapter mapped-order request rejected

**Affected Features:** `adapters.feature`

**Affected Scenarios:**
- Get mapped data about an order-line (tc_getadapters02)

**Failure Pattern:** HTTP 200 expected, HTTP 400 returned.

**Evidence:** The status assertion at `adapters.feature:46` failed; the test result does not provide a response error message.

**Impact:** 1 failure | **Confidence:** Low; cause unconfirmed.

### Adapter mapped-adspaces exception

**Affected Features:** `adapters.feature`

**Affected Scenarios:**
- Get info about mapped adspaces (tc_getadapters05)

**Failure Pattern:** HTTP 200 expected, HTTP 500 returned.

**Evidence:** `NullPointerException` in `WSAdaptersServiceImpl.getInfoAboutMappedAdspaces` at line 255.

**Impact:** 1 failure | **Confidence:** High for the exception; trigger unconfirmed.

### Response data differs from expectations

**Affected Features:** `base.feature`, `customerapi.feature`, `dwl.feature`

**Affected Scenarios:**
- Get all non-expired production flows for print (tc_getbase10)
- Get information about database version (tc_getbase22)
- Get customer information objects, salesman and legal person combination (tc_cust29)
- Get customer activities (tc_cust24)
- Get salesman activities (tc_cust25)
- Get Netsale rows (tc_getdwl01)
- Get Online rows (tc_getdwl02)

**Failure Pattern:** Response values or collections differ from the expected results.

**Evidence:**
- Production flows include extra `PROD2`; database version expected `8.8`, found `8.9`.
- Customer count expected `2`, found `4`; Netsale timestamp expected `2023-08-29T12:30:19`, found `2026-06-23T14:06:28`.

**Impact:** 7 failures | **Confidence:** High for mismatches; a common cause is not established.

### MC order update has zero order number

**Affected Features:** `mc_orders.feature`

**Affected Scenarios:**
- Update order, online (tc_mc_ord_patch_09)

**Failure Pattern:** HTTP 200 expected, HTTP 400 returned.

**Evidence:** Validation reports `ono` must not be null or zero but was `0`.

**Impact:** 1 failure | **Confidence:** High for the validation failure; source of the zero value unconfirmed.

### Negative activity tests expect different statuses

**Affected Features:** `post_customer_activities_all.feature`

**Affected Scenarios:**
- Get modified activities, invalid date (tc_cust_activities_modified_04)
- Create activity, contact does not match customer (tc_cust_activity_create_15)
- Create activity, nonexistent campaign (tc_cust_activity_create_16)
- Add note, missing activity ID (tc_cust_activity_addnote_03)
- Add note, unknown activity ID (tc_cust_activity_addnote_04)
- Add asset, duplicate filename (tc_cust_activity_addasset_02)
- Add asset, missing file part (tc_cust_activity_addasset_08)

**Failure Pattern:** Each test expected HTTP 500; the API returned HTTP 400, 404, or 409.

**Evidence:** Missing activity ID returned 400; unknown activity ID returned 404; duplicate asset returned 409.

**Impact:** 7 failures | **Confidence:** High for status mismatches; intended contract requires confirmation.

### Print order lazy-loading exception

**Affected Features:** `print_orders.feature`

**Affected Scenarios:**
- Create new print order (tc_print_ord_post_01)
- Create print order with orTypeofsplit (tc_print_ord_post_07)
- Create print order without orTypeofsplit (tc_print_ord_post_08)

**Failure Pattern:** HTTP 200 expected, HTTP 500 returned.

**Evidence:** All three report `FServicefee.FServprices` could not be lazily initialized: no Session.

**Impact:** 3 failures | **Confidence:** High for the exception; underlying session handling unconfirmed.

### Print order requires payer EAN

**Affected Features:** `print_orders.feature`

**Affected Scenarios:**
- Create new module order, split (tc_print_ord_post_09)

**Failure Pattern:** HTTP 200 expected, HTTP 400 returned.

**Evidence:** `error.printordervalidation.customer.eanid.required`: payer EAN must be selected.

**Impact:** 1 failure | **Confidence:** High for the validation failure; underlying data or configuration cause unconfirmed.
