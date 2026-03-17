# Fashion Stack - BrowserStack SDK Cross-Browser Automation Agent

This repo is a minimal scaffold for the mission:
- login scenario on https://ecommercebs.vercel.app
- cross platform: Windows, macOS, iOS, Android

## Files to add

### package.json
```json
{
  "name": "bs-crossbrowser-login",
  "version": "1.0.0",
  "private": true,
  "type": "module",
  "scripts": {
    "test:bs": "browserstack-sdk --sync --config browserstack.yml"
  },
  "devDependencies": {
    "@playwright/test": "^1.43.0",
    "@browserstack/browserstack-sdk": "^1.0.0"
  }
}
```

### browserstack.yml
```yaml
browserstack:
  userName: ${BROWSERSTACK_USERNAME}
  accessKey: ${BROWSERSTACK_ACCESS_KEY}
  buildName: ${BUILD_NAME:-bs-crossbrowser-login}
  projectName: Cross-Browser Automation Agent Demo
  source: "browserstack-sdk"

framework: playwright
testDirectory: "./tests"

platforms:
  - os: Windows
    osVersion: 11
    browserName: chrome
    browserVersion: latest
  - os: OS X
    osVersion: Sonoma
    browserName: safari
    browserVersion: latest
  - os: iOS
    osVersion: 17
    deviceName: iPhone 15
    browserName: safari
    realMobile: true
  - os: Android
    osVersion: 14
    deviceName: Samsung Galaxy S23
    browserName: chrome
    realMobile: true

parallelsPerPlatform: 1
retryCount: 0
```

### playwright.config.ts
```ts
import { defineConfig } from '@playwright/test';
export default defineConfig({
  timeout: 120000,
  use: {
    trace: 'on-first-retry'
  }
});
```

### tests/login.spec.ts
```ts
import { test, expect } from '@playwright/test';
const BASE_URL = 'https://ecommercebs.vercel.app';
const LOGIN_EMAIL = process.env.LOGIN_EMAIL || 'invalid@example.com';
const LOGIN_PASSWORD = process.env.LOGIN_PASSWORD || 'invalid-password';

test.describe('Login Scenario', () => {
  test('invalid login shows an error message', async ({ page }) => {
    await page.goto(BASE_URL, { waitUntil: 'networkidle' });
    const loginTriggers = [
      page.getByRole('link', { name: /login/i }),
      page.getByRole('button', { name: /login/i }),
      page.getByText(/login/i)
    ];
    for (const trigger of loginTriggers) {
      try { await trigger.click({ timeout: 2000 }); break; } catch {}
    }
    await page.getByRole('textbox', { name: /email/i }).fill(LOGIN_EMAIL);
    await page.getByLabel(/password/i).fill(LOGIN_PASSWORD);
    await page.getByRole('button', { name: /login/i }).click();
    await expect(page.getByText(/invalid|incorrect|failed|try again/i)).toBeVisible({ timeout: 10000 });
  });
});
```

## Run
```bash
npm install
BROWSERSTACK_USERNAME=your_user BROWSERSTACK_ACCESS_KEY=your_key npm run test:bs
```
