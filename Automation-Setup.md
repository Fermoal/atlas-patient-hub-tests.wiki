My guide on automation.

# Automation Setup

## Tech Stack
- **Framework:** Playwright
- **Language:** TypeScript
- **Pattern:** Page Object Model (POM)
- **CI:** GitHub Actions (manual trigger)
- **Browser:** Chromium (WebKit for local runs)

## Prerequisites
- Node.js 18+
- npm

## Installation
```bash
git clone <your-repo-url>
cd atlas-patient-hub-tests
npm install
npx playwright install
```

## Running Tests

### All tests
```bash
npx playwright test
```

### Single module
```bash
npx playwright test tests/login.spec.ts
npx playwright test tests/appointments.spec.ts
npx playwright test tests/billing.spec.ts
npx playwright test tests/profile.spec.ts
```

### Single test case
```bash
npx playwright test --grep "TC-AUTH-001"
```

### With browser visible
```bash
npx playwright test --headed
```

### HTML Report
```bash
npx playwright show-report
```

## Project Structure
```
tests/
├── auth/
│   └── login.page.ts
├── appointments/
│   └── appointments.page.ts
├── billing/
│   └── billing.page.ts
├── profile/
│   └── profile.page.ts
├── fixtures/
│   └── credentials.ts       ← excluded from git
└── utils/
    └── auth.helper.ts
```

## Important Notes
- Tests run in **serial mode** to avoid rate limiting on staging
- Credentials are stored locally in `tests/fixtures/credentials.ts` 
  and excluded from git via `.gitignore`
- GitHub Actions uses repository **Secrets** for credentials in CI