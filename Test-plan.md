objectives, scope, goals.

# Test Plan — Atlas Patient Hub

## 1. Objectives
Validate that the Atlas Patient Hub allows patients to:
- Authenticate securely (login/logout/registration)
- Schedule and manage appointments
- View and pay billing invoices
- Manage payment methods and profile

## 2. Scope

### In Scope
- Web app: https://atlas.atlasdevel5.com/hub/
- Functional testing (happy path + negative cases)
- UI/UX consistency
- End-to-end automation with Playwright

### Out of Scope
- Mobile app (iOS/Android)
- Backend/API performance testing
- Load testing

## 3. Test Approach
- **Manual testing**: exploratory + scripted test cases
- **Automated testing**: Playwright + TypeScript (E2E)
- **Environments**: Staging only

## 4. Modules Under Test
| Module | Priority |
|---|---|
| Authentication (Login/Logout/Register) | High |
| Appointments (Schedule/View/Cancel) | High |
| Billing & Payments | High |
| Payment Methods | Medium |
| Profile & Settings | Medium |

## 5. Entry/Exit Criteria
**Entry**: Staging environment is accessible and stable  
**Exit**: All High priority test cases executed, no critical bugs open

## 6. Tools
- **Test Management**: GitHub Wiki + Issues
- **Automation**: Playwright + TypeScript
- **Bug Tracking**: GitHub Issues

## 7. Risks
- Staging data may be reset at any time
- Payment flows may require mock/test card data
- Email verification flows may block registration testing