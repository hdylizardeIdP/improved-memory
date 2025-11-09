# improved-memory
Basic Playwright init repo

## Overview
This repository provides a basic Playwright installation and configuration for automated browser testing.

## Prerequisites
- Node.js (version 16 or higher)
- npm (comes with Node.js)

## Installation

1. Clone the repository:
```bash
git clone https://github.com/hdylizardeIdP/improved-memory.git
cd improved-memory
```

2. Install dependencies:
```bash
npm install
```

3. Install Playwright browsers:
```bash
npx playwright install
```

## Running Tests

### Run all tests
```bash
npm test
```

### Run tests in headed mode (see the browser)
```bash
npm run test:headed
```

### Run tests in UI mode (interactive)
```bash
npm run test:ui
```

### Run tests in debug mode
```bash
npm run test:debug
```

### View test report
```bash
npm run test:report
```

## Project Structure

```
improved-memory/
├── tests/                  # Test files
│   └── example.spec.js    # Example test file
├── playwright.config.js   # Playwright configuration
├── package.json           # Project dependencies and scripts
└── README.md             # This file
```

## Writing Tests

Tests are located in the `tests/` directory. Here's a simple example:

```javascript
const { test, expect } = require('@playwright/test');

test('example test', async ({ page }) => {
  await page.goto('https://example.com');
  await expect(page).toHaveTitle(/Example/);
});
```

## Configuration

The Playwright configuration is defined in `playwright.config.js`. You can customize:
- Test directory
- Browser projects (Chromium, Firefox, WebKit)
- Test timeout
- Retries
- Reporters
- And more...

## Documentation

For more information about Playwright, visit the [official documentation](https://playwright.dev/).

## License

ISC

