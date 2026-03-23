covering test cases of the project.

# Test Cases — Atlas Patient Hub

## Module 1: Authentication

| TC ID | Title | Preconditions | Steps | Expected Result | Priority |
|---|---|---|---|---|---|
| TC-AUTH-001 | Successful login with valid credentials | User has a registered account | 1. Go to /hub/ 2. Enter valid email & password 3. Click Login | User is redirected to dashboard | High |
| TC-AUTH-002 | Login with invalid password | User has a registered account | 1. Go to /hub/ 2. Enter valid email + wrong password 3. Click Login | Error message shown, user stays on login page | High |
| TC-AUTH-003 | Login with unregistered email | None | 1. Go to /hub/ 2. Enter unknown email + any password 3. Click Login | Error message shown | High |
| TC-AUTH-004 | Login with empty fields | None | 1. Go to /hub/ 2. Leave fields empty 3. Click Login | Validation errors shown on required fields | Medium |
| TC-AUTH-005 | Successful logout | User is logged in | 1. Click logout/profile menu 2. Confirm logout | User is redirected to login page, session cleared | High |
| TC-AUTH-006 | Session persistence after page refresh | User is logged in | 1. Log in 2. Refresh the page | User remains logged in | Medium |
| TC-AUTH-007 | Forgot password flow | User has registered email | 1. Click "Forgot password" 2. Enter email 3. Submit | Confirmation message shown, email received | Medium |

## Module 2: Appointments

| TC ID | Title | Preconditions | Steps | Expected Result | Priority |
|---|---|---|---|---|---|
| TC-APPT-001 | View upcoming appointments | User is logged in, has appointments | 1. Navigate to Appointments section | List of upcoming appointments displayed with date/time | High |
| TC-APPT-002 | Schedule a new appointment | User is logged in, slots available | 1. Go to Schedule 2. Select available date 3. Select time slot 4. Confirm | Appointment created and shown in upcoming list | High |
| TC-APPT-003 | Attempt to schedule with no available slots | User is logged in | 1. Go to Schedule 2. Browse dates with no availability | No slots shown, appropriate message displayed | Medium |
| TC-APPT-004 | Cancel an existing appointment | User has an upcoming appointment | 1. Go to upcoming appointments 2. Select appointment 3. Cancel | Appointment removed from list, confirmation shown | High |
| TC-APPT-005 | View past appointments | User is logged in | 1. Navigate to appointment history | Past appointments listed with correct info | Medium |


## Module 3: Billing & Payments

| TC ID | Title | Preconditions | Steps | Expected Result | Priority |
|---|---|---|---|---|---|
| TC-BILL-001 | View billing invoices | User is logged in, has invoices | 1. Navigate to Billing section | List of invoices shown with amount and due date | High |
| TC-BILL-002 | View invoice detail | User has at least one invoice | 1. Click on an invoice | Invoice detail shown (items, amounts, dates) | High |
| TC-BILL-003 | Pay an invoice with saved payment method | User has unpaid invoice + saved payment method | 1. Open unpaid invoice 2. Select saved method 3. Confirm payment | Payment processed, invoice marked as paid | High |
| TC-BILL-004 | Pay an invoice with a new card | User has unpaid invoice | 1. Open invoice 2. Select "New card" 3. Enter test card details 4. Confirm | Payment processed successfully | High |
| TC-BILL-005 | Pay with invalid card number | User has unpaid invoice | 1. Open invoice 2. Enter invalid card number 3. Submit | Error message shown, payment not processed | High |
| TC-BILL-006 | View payment history | User is logged in | 1. Navigate to payment history | Past payments listed with date and amount | Medium |

## Module 4: Payment Methods

| TC ID | Title | Preconditions | Steps | Expected Result | Priority |
|---|---|---|---|---|---|
| TC-PAY-001 | Add a new credit/debit card | User is logged in | 1. Go to Payment Methods 2. Click Add 3. Enter valid card details 4. Save | Card added and listed in payment methods | Medium |
| TC-PAY-002 | Add card with invalid details | User is logged in | 1. Go to Payment Methods 2. Enter invalid card number 3. Save | Validation error shown, card not saved | Medium |
| TC-PAY-003 | Delete a saved payment method | User has at least one saved method | 1. Go to Payment Methods 2. Select method 3. Delete | Method removed from list | Medium |
| TC-PAY-004 | Set default payment method | User has 2+ saved methods | 1. Go to Payment Methods 2. Select a non-default method 3. Set as default | Selected method marked as default | Medium |

## Module 5: Profile & Settings

| TC ID | Title | Preconditions | Steps | Expected Result | Priority |
|---|---|---|---|---|---|
| TC-PROF-001 | View profile information | User is logged in | 1. Navigate to Profile | User's name, email, and info displayed correctly | Medium |
| TC-PROF-002 | Update profile information | User is logged in | 1. Go to Profile 2. Edit a field 3. Save | Changes saved and reflected on screen | Medium |
| TC-PROF-003 | Change password successfully | User is logged in | 1. Go to Settings 2. Enter current + new password 3. Save | Password changed, confirmation shown | Medium |
| TC-PROF-004 | Change password with wrong current password | User is logged in | 1. Go to Settings 2. Enter wrong current password 3. Save | Error message shown, password not changed | Medium |