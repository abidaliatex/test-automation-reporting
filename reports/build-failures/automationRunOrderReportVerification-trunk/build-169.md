# Build 169 Failure Report

## Build Summary

Build ID: [169](https://crossadv.atex.com/jenkins/job/automationRunOrderReportVerification-trunk/169/) | Date: 2026-12-15 02:20:45 UTC | Status: UNSTABLE  
Total Tests: 132 | Passed: 100 | Failed: 8 | Skipped: 24 | Pass Rate: 92.6% of 108 executed

## Root Cause Groups

The groups describe observed failure patterns; the underlying causes are not established.

## Net amount mismatch

**Affected Features:** `createorder.feature`

**Affected Scenarios:**
- User verifying newly created order — combination order with 2 packets (`tc_vre13`)
- User verifying newly created order — automatic services, Auto Basic (`tc_vre46`)
- User verifying newly created order — Auto Tribute Cross, select from gallery (`tc_vre54`)
- User verifying newly created order — Auto Tribute Cross, choose file externally (`tc_vre56`)

**Failure Pattern:** Generated report net differs from expected net.

**Evidence:**
- `tc_vre13`: expected `7,905.60`, found `7,115.04`.
- `tc_vre46`: expected `73.00`, found `71.00`; `tc_vre54` and `tc_vre56`: expected `103.00`, found `102.00`.

**Impact:** 4 failures  
**Confidence:** High for the shared assertion pattern; low for the underlying cause.

## Filtered order number mismatch

**Affected Features:** `printstockoforders.feature`

**Affected Scenarios:**
- User verifying newly created order — print product (`tc_printvre08`)
- User verifying newly created order — Correction cause (`tc_printvre11`)

**Failure Pattern:** Filtered order number assertion expected an empty value but found an order number.

**Evidence:**
- `tc_printvre08`: expected `[]`, found `[926332]`.
- `tc_printvre11`: expected `[]`, found `[90000353]`.

**Impact:** 2 failures  
**Confidence:** High for the shared assertion pattern; low for the underlying cause.

## Online line-item criteria mismatch

**Affected Features:** `onlinestockoforders.feature`

**Affected Scenarios:**
- User verifying stock of orders print advance search — online stock of order with Lineitem (`tc_onlinevre07`)

**Failure Pattern:** Database criteria assertion expected `1` but found `2`.

**Evidence:** `verifycriteria` failed at the “User verify specific criteria through DB” step.

**Impact:** 1 failure  
**Confidence:** High for the assertion pattern; low for the underlying cause.

## Net column visibility timeout

**Affected Features:** `stockOfOrdersCorrCode.feature`

**Affected Scenarios:**
- User verifying newly created order with Correction Code (`tc_printver01`)

**Failure Pattern:** Selenium timed out waiting for the Net column header to become visible.

**Evidence:** The visibility wait for the `Net` header expired after 10 seconds.

**Impact:** 1 failure  
**Confidence:** High for the timeout; low for why the header was not visible.
