# Build 1 failure report

## Build Summary

Build: [automationrunCAI-JAVA25-trunk #1](https://crossadv.atex.com/jenkins/job/automationrunCAI-JAVA25-trunk/1/) | Date: 2027-01-01 13:15 UTC | Status: UNSTABLE  
Total Tests: 265 | Passed: 220 | Failed: 45 | Pass Rate: 83.0%

Jenkins counts 44 scenario failures and one additional failure for a zero-length JUnit report. Groups below describe observed symptoms; common underlying causes are not proven.

## Root Cause Groups

### NMI endpoint or method unavailable

**Affected Features:** `nmi.feature`

**Affected Scenarios:**
- Create row in table INT_INVDET (iidId and iidTimestamp should be omitted - NMI - POST (`tc_nmi_post_01`)
- Create row in table INT_INVHEAD (iihId and iihTimestamp should be omitted) - NMI - POST (`tc_nmi_post_02`)
- Create row in table INT_CUSTOMER (icuId and icuTimestamp should be omitted) - NMI - POST (`tc_nmi_post_03`)
- Create row in table INT_INVBILAG (iivbId and iivbTimestamp should be omitted) - NMI - POST (`tc_nmi_post_04`)
- Update status job - MC - PATCH (`tc_nmi_patch_01`)
- Update row in table INT_INVHEAD (iihId is mandatory and iihTimestamp should be omitted) - NMI -PATCH (`tc_nmi_patch_02`)
- Update row in table INT_CUSTOMER (icuId is mandatory and icuTimestamp should be omitted) - NMI -PATCH (`tc_nmi_patch_03`, `tc_nmi_patch_04`)

**Failure Pattern:** Expected HTTP 200; POST returned 404 and PATCH returned 405.  
**Evidence:** All four POST and all four PATCH records show the respective status mismatch.  
**Impact:** 8 failures. **Confidence:** High for the response pattern; endpoint configuration cause unconfirmed.

### Activity negative-test status expectations

**Affected Features:** `post_customer_activities_all.feature`

**Affected Scenarios:**
- [NEGATIVE] Get modified activities - invalid (non-parseable) date format (`tc_cust_activities_modified_04`)
- [NEGATIVE][BUG] Create activity - saplContid not matching saplCustno returns 500 instead of 400 (`tc_cust_activity_create_15`)
- [NEGATIVE][BUG] Create activity - non-existent campaignCode returns 500 instead of 400 (`tc_cust_activity_create_16`)
- [NEGATIVE][BUG] Add note - missing activityId returns 500 instead of 400 (`tc_cust_activity_addnote_03`)
- [NEGATIVE][BUG] Add note - unknown activityId returns 500 instead of 404 (`tc_cust_activity_addnote_04`)
- [NEGATIVE][BUG] Add asset - missing file part returns 500 instead of 400 (`tc_cust_activity_addasset_08`)

**Failure Pattern:** Tests expected HTTP 500 but received 400 or 404.  
**Evidence:** Missing `activityId` returned 400; unknown activity returned 404.  
**Impact:** 6 failures. **Confidence:** High for the mismatch; intended API contract needs confirmation.

### Duplicate asset accepted

**Affected Features:** `post_customer_activities_all.feature`

**Affected Scenarios:**
- [NEGATIVE][BUG] Add asset - duplicate filename returns 500 instead of 409/400 (`tc_cust_activity_addasset_02`)

**Failure Pattern:** Expected HTTP 500, received 201.  
**Evidence:** The response contained a created asset. Whether this was a true duplicate requires checking the fixture.  
**Impact:** 1 failure. **Confidence:** High for the status mismatch; low for the underlying cause.

### Activity asset data or storage unavailable

**Affected Features:** `getcustomeractivitiesapi.feature`

**Affected Scenarios:**
- Get specific customer activity - success (`tc_cust_activity_get_01`)
- Get customer activities - success (`tc_cust_activitieswithcustno_get_01`)
- Get customer activity asset metadata - success (`tc_cust_activity_asset_get_01`)
- Get customer activity asset download - success (`tc_cust_activity_download_asset_get_01`)
- Get customer activity asset download - success text asset on shared activity (`tc_cust_activity_download_asset_get_02`)
- Get customer activity asset download - success image asset on shared activity (`tc_cust_activity_download_asset_get_03`)

**Failure Pattern:** Missing asset fields, 404 lookups, and 500 file-read errors.  
**Evidence:** Asset 1799 was missing from activity responses; two shared-asset downloads reported “Failed to read asset file”.  
**Impact:** 6 failures. **Confidence:** Medium; data and storage may be separate issues.

### Custom-field schema mismatch

**Affected Features:** `mc_orders.feature`, `print_orders.feature`

**Affected Scenarios:**
- get customfields for orderheader -- MC (`tc_getMCPrintOrder02`; two separate schema checks)
- Get customfields for orderheader (`tc_getPrintOrder07`)

**Failure Pattern:** Required property `value` missing from custom-field response.  
**Evidence:** Both MC schema checks and the print-order schema check failed on missing `value`.  
**Impact:** 3 failures. **Confidence:** High for the schema mismatch; intended contract unconfirmed.

### Expected data or configuration differs

**Affected Features:** `base.feature`, `customerapi.feature`, `dwl.feature`, `print_orders.feature`

**Affected Scenarios:**
- get all non-expired production-flows for print - BASE - GET - success (`tc_getbase10`)
- get system information - BASE - GET - success (`tc_getbase19`)
- get system information pretty printed - BASE - GET - success (`tc_getbase20`)
- get information about database-version - BASE - GET - success (`tc_getbase22`)
- Get customer information objects - salesman and legal person combination - success (`tc_cust29`)
- Get salesman activities - success (`tc_cust25`)
- get Netsale rows - DWL - GET - success (`tc_getdwl01`)
- get Online rows - DWL - GET - success (`tc_getdwl02`)
- Get suggested services - PRINT - POST - success (`tc_print_ord_post_05`)

**Failure Pattern:** Actual database, lists, counts or timestamps differ from expectations.  
**Evidence:** Production flows included an extra `PROD2`; customer count was 4 rather than 2. Database assertions also referenced different environments.  
**Impact:** 9 failures. **Confidence:** Medium; fixture drift is possible, not established for every case.

### No adspace for order variant

**Affected Features:** `adapters.feature`, `mc_orders.feature`

**Affected Scenarios:**
- Create new order(for adapter) - ONLINE - MC - POST (`tc_mc_ord_post_05`)
- Create new order - ONLINE - MC - POST (`tc_mc_ord_post_03`)

**Failure Pattern:** Expected HTTP 200; received 400, with no adspace found for variant 3.  
**Evidence:** Both order-creation responses reported the same missing adspace.  
**Impact:** 2 failures. **Confidence:** High for the reported cause.

### Other API failures

**Affected Features:** `adapters.feature`, `mc_orders.feature`, `print_orders.feature`

**Affected Scenarios:**
- get mapped data about an order-line - ADAPTER - GET - success (`tc_getadapters02`)
- get info about mapped adspaces - ADAPTER - GET - success (`tc_getadapters05`)
- Update order - ONLINE - MC - PATCH (`tc_mc_ord_patch_09`)
- Get information about material for an order (`tc_getPrintOrder02`)
- Get order material (`tc_getPrintOrder11`)
- create new order - print - success (`tc_print_ord_post_01`)
- create new order with orTypeofsplit - print - success (`tc_print_ord_post_07`)
- create new order without orTypeofsplit - print - success (`tc_print_ord_post_08`)
- Update order-detail material prodstatus - PRINT - PATCH - success - reset (`tc_print_patch_11`)

**Failure Pattern:** Expected HTTP 200; received 400, 404 or 500. These are grouped by symptom, not a proven common cause.  
**Evidence:** MC PATCH rejected `ono` 0; print PATCH reported a locked entity; three print POSTs returned internal errors.  
**Impact:** 9 failures. **Confidence:** High for observed statuses; low for a shared cause.

### Empty JUnit report

**Affected Features:** None identified.  
**Affected Scenarios:** None; Jenkins generated an `[empty]` test record.  
**Failure Pattern:** `Cucumber.xml` had length 0.  
**Evidence:** Jenkins test results report a zero-length report file.  
**Impact:** 1 synthetic failure. **Confidence:** High.
