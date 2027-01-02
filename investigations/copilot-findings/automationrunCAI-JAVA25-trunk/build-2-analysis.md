# Build 2 investigation

[Source report](../../../reports/build-failures/automationrunCAI-JAVA25-trunk/build-2.md)

## Summary

Build: [automationrunCAI-JAVA25-trunk #2](https://crossadv.atex.com/jenkins/job/automationrunCAI-JAVA25-trunk/2/) (UNSTABLE, 2027-01-02 UTC)  
Total Tests: 260 | Passed: 215 | Failed: 45 | Pass Rate: 82.7%

## Root Cause Groups

Causes below are grouped by observed symptoms; a shared underlying cause is not established unless stated.

### Response data and environment differ from expectations

**Affected Features:** `base.feature`, `customerapi.feature`, `dwl.feature`, `print_orders.feature`

**Affected Scenarios:**
- get all non-expired production-flows for print - BASE - GET - success (`tc_getbase10`)
- get system information - BASE - GET - success (`tc_getbase19`)
- get system information pretty printed - BASE - GET - success (`tc_getbase20`)
- get information about database-version - BASE - GET - success (`tc_getbase22`)
- Get customer information objects - salesman and legal person combination - success (`tc_cust29`)
- Get customer activities - success (`tc_cust24`)
- Get salesman activities - success (`tc_cust25`)
- get Netsale rows - DWL - GET - success (`tc_getdwl01`)
- get Online rows - DWL - GET - success (`tc_getdwl02`)
- Get suggested services - PRINT - POST - success (`tc_print_ord_post_05`)

**Failure Pattern:** Expected configuration, counts, lists or records differ from returned values.
**Evidence:** Production flows include extra `PROD2`; customer count expected 2, found 4. Database identity differs from the expected test database.
**Impact:** 10 failures | **Confidence:** Medium; individual mismatches may have different causes.

### Activity assets missing or unreadable

**Affected Features:** `getcustomeractivitiesapi.feature`

**Affected Scenarios:**
- Get specific customer activity - success (`tc_cust_activity_get_01`)
- Get customer activities - success (`tc_cust_activitieswithcustno_get_01`)
- Get customer activity asset metadata - success (`tc_cust_activity_asset_get_01`)
- Get customer activity asset download - success (`tc_cust_activity_download_asset_get_01`)
- Get customer activity asset download - success text asset on shared activity (`tc_cust_activity_download_asset_get_02`)
- Get customer activity asset download - success image asset on shared activity (`tc_cust_activity_download_asset_get_03`)

**Failure Pattern:** Missing asset 1799 or failure to read shared asset files.
**Evidence:** Metadata and download return 404 `activity.asset.not.found`; two shared downloads return 500 `Failed to read asset file`.
**Impact:** 6 failures | **Confidence:** High for symptoms; missing records and unreadable files may be separate causes.

### Required custom-field value missing

**Affected Features:** `mc_orders.feature`, `print_orders.feature`

**Affected Scenarios:**
- get customfields for orderheader -- MC (`tc_getMCPrintOrder02`; `mc_orders.feature:52` and `:67`, two failures)
- Get customfields for orderheader (`tc_getPrintOrder07`)

**Failure Pattern:** JSON schema requires `value`, but response objects omit it.
**Evidence:** MC response item `/1` and print response item `/6` fail the required-property check.
**Impact:** 3 failures | **Confidence:** High.

### Missing adspace for order variant

**Affected Features:** `adapters.feature`, `mc_orders.feature`

**Affected Scenarios:**
- Create new order(for adapter) - ONLINE - MC - POST (`tc_mc_ord_post_05`)
- Create new order - ONLINE - MC - POST (`tc_mc_ord_post_03`)

**Failure Pattern:** Expected 200, received 400.
**Evidence:** Both report `non.existing.adspace.for.variant`: no adspace for variant `3`.
**Impact:** 2 failures | **Confidence:** High.

### NMI endpoints unavailable or reject PATCH

**Affected Features:** `nmi.feature`

**Affected Scenarios:**
- Create row in table INT_INVDET (iidId and iidTimestamp should be omitted - NMI - POST (`tc_nmi_post_01`)
- Create row in table INT_INVHEAD (iihId and iihTimestamp should be omitted) - NMI - POST (`tc_nmi_post_02`)
- Create row in table INT_CUSTOMER (icuId and icuTimestamp should be omitted) - NMI - POST (`tc_nmi_post_03`)
- Create row in table INT_INVBILAG (iivbId and iivbTimestamp should be omitted) - NMI - POST (`tc_nmi_post_04`)
- Update status job - MC - PATCH (`tc_nmi_patch_01`)
- Update row in table INT_INVHEAD (iihId is mandatory and iihTimestamp should be omitted) - NMI -PATCH (`tc_nmi_patch_02`)
- Update row in table INT_CUSTOMER (icuId is mandatory and icuTimestamp should be omitted) - NMI -PATCH (`tc_nmi_patch_03`)
- Update row in table INT_CUSTOMER (icuId is mandatory and icuTimestamp should be omitted) - NMI -PATCH (`tc_nmi_patch_04`)

**Failure Pattern:** POST returns 404; PATCH returns 405.
**Evidence:** The NMI `invdet` resource is unavailable; PATCH is reported unsupported by its URL.
**Impact:** 8 failures | **Confidence:** High for HTTP symptoms; deployment or routing cause unconfirmed.

### Negative activity tests expect different error statuses

**Affected Features:** `post_customer_activities_all.feature`

**Affected Scenarios:**
- [NEGATIVE] Get modified activities - invalid (non-parseable) date format (`tc_cust_activities_modified_04`)
- [NEGATIVE][BUG] Create activity - saplContid not matching saplCustno returns 500 instead of 400 (`tc_cust_activity_create_15`)
- [NEGATIVE][BUG] Create activity - non-existent campaignCode returns 500 instead of 400 (`tc_cust_activity_create_16`)
- [NEGATIVE][BUG] Add note - missing activityId returns 500 instead of 400 (`tc_cust_activity_addnote_03`)
- [NEGATIVE][BUG] Add note - unknown activityId returns 500 instead of 404 (`tc_cust_activity_addnote_04`)
- [NEGATIVE][BUG] Add asset - duplicate filename returns 500 instead of 409/400 (`tc_cust_activity_addasset_02`)
- [NEGATIVE][BUG] Add asset - missing file part returns 500 instead of 400 (`tc_cust_activity_addasset_08`)

**Failure Pattern:** Tests expect 500; API returns 400, 404 or 409.
**Evidence:** Unknown activity returns 404; duplicate filename returns 409.
**Impact:** 7 failures | **Confidence:** High for mismatch; intended API contract needs confirmation.

### Print material endpoints unavailable

**Affected Features:** `print_orders.feature`

**Affected Scenarios:**
- Get information about material for an order (`tc_getPrintOrder02`)
- Get order material (`tc_getPrintOrder11`)

**Failure Pattern:** Material GET requests return 404.
**Evidence:** Both responses say the requested production/material resource is not available.
**Impact:** 2 failures | **Confidence:** High for symptom; cause unconfirmed.

### Print order creation returns internal errors

**Affected Features:** `print_orders.feature`

**Affected Scenarios:**
- create new order - print - success (`tc_print_ord_post_01`)
- create new order with orTypeofsplit - print - success (`tc_print_ord_post_07`)
- create new order without orTypeofsplit - print - success (`tc_print_ord_post_08`)

**Failure Pattern:** Expected 200, received 500.
**Evidence:** All three responses report `Internal error`; the test output does not establish the server-side cause.
**Impact:** 3 failures | **Confidence:** High for symptom, low for underlying cause.

### Other adapter and order request errors

**Affected Features:** `adapters.feature`, `mc_orders.feature`, `print_orders.feature`

**Affected Scenarios:**
- get mapped data about an order-line - ADAPTER - GET - success (`tc_getadapters02`)
- get info about mapped adspaces - ADAPTER - GET - success (`tc_getadapters05`)
- Update order - ONLINE - MC - PATCH (`tc_mc_ord_patch_09`)
- Update order-detail material prodstatus - PRINT - PATCH - success - reset (`tc_print_patch_11`)

**Failure Pattern:** Expected 200; responses are 400 or 500.
**Evidence:** MC PATCH reports `ono` is zero; print PATCH reports a locked order. Adapter responses are 400 and 500 respectively.
**Impact:** 4 failures | **Confidence:** High for symptoms; no shared cause established.

## Affected Components

- CAI base, customer/activity, DWL, adapter, MC order, NMI and print order APIs.

## Recommended Fix

- Check the affected environment data, API contracts and server logs against the failures above.

## Prevention

- Validate test fixtures and endpoint availability before running the suite.
