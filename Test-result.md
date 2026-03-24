# Test Results

## Automated Execution Summary

**Date:** March 2026  
**Environment:** Staging — https://atlas.atlasdevel5.com  
**Browser:** WebKit + Chromium  
**Tool:** Playwright + TypeScript  

---

## Authentication

| TC ID | Title | Status | Notes |
|---|---|---|---|
| TC-AUTH-001 | Successful login with valid credentials | ✅ Pass | OAuth2 redirect handled |
| TC-AUTH-002 | Login with invalid password | ✅ Pass | Serial mode required to avoid rate limiting |
| TC-AUTH-003 | Login with empty fields | ✅ Pass | |

---

## Appointments

| TC ID | Title | Status | Notes |
|---|---|---|---|
| TC-APPT-001 | View appointments section | ✅ Pass | |
| TC-APPT-002 | Schedule section is visible | ✅ Pass | |
| TC-APPT-003 | Doctor selector works | ✅ Pass | Fixed strict mode violation with `.select-list-option` |
| TC-APPT-004 | Schedule full appointment flow | ✅ Pass | |

---

## Billing & Payments

| TC ID | Title | Status | Notes |
|---|---|---|---|
| TC-BILL-001 | View billing section with invoices | ✅ Pass | |
| TC-BILL-002 | View invoice amount and details | ✅ Pass | |
| TC-BILL-003 | Send payment without method shows error | ✅ Pass | |
| TC-BILL-004 | Add invalid card shows error | ✅ Pass | Stripe iframe handled via contentFrame() |
| TC-BILL-005 | Cancel add card returns to billing | ✅ Pass | |
| TC-BILL-006 | View invoice PDF link exists | ✅ Pass | |

---

## Profile

| TC ID | Title | Status | Notes |
|---|---|---|---|
| TC-PROF-001 | View profile information | ✅ Pass | |
| TC-PROF-002 | Profile shows correct patient name | ✅ Pass | |
| TC-PROF-003 | Profile shows primary doctor | ✅ Pass | |
| TC-PROF-004 | Close profile returns to dashboard | ✅ Pass | |

---

## Manual Test Cases (Not Automated)

| TC ID | Title | Status | Notes |
|---|---|---|---|
| TC-AUTH-004 | Login with unregistered email | ✅ Pass | Verified manually |
| TC-AUTH-005 | Successful logout | ✅ Pass | Verified manually |
| TC-AUTH-006 | Session persistence after refresh | ✅ Pass | Verified manually |
| TC-AUTH-007 | Forgot password flow | ⚠️ Not Tested | Email verification required |
| TC-APPT-005 | View past appointments | ⚠️ Not Tested | No past data in staging |
| TC-PAY-001 | Add new credit card | ⚠️ Blocked | Stripe rejects test cards in staging |
| TC-PAY-002 | Add card with invalid details | ✅ Pass | Error message shown correctly |
| TC-PAY-003 | Delete saved payment method | ⚠️ Not Tested | No saved methods in staging |
| TC-PAY-004 | Set default payment method | ⚠️ Not Tested | No saved methods in staging |