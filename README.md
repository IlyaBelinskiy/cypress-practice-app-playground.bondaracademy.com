# Cypress UI Test Automation Playground (`cypress_playground`)

End-to-end UI test automation suite built with **Cypress** and **JavaScript** targeting the Bondar Academy (`bondaracademy.com`) practice web application. Demonstrates core Cypress UI automation patterns, custom commands, iframe handling, and cross-browser smoke execution scripts across **Chrome** and **Firefox**.

---

## Tech Stack
* **Language:** JavaScript
* **Test Framework:** Cypress (`cypress` v15.3)
* **Plugins & Utilities:** `cypress-iframe`, `npm-run-all`
* **Runtime:** Node.js

---

## Key Framework Features
* **Cross-Browser Smoke Suites:** Pre-configured npm scripts to execute smoke tests across **Chrome** and **Firefox** both sequentially and in parallel (supporting Windows, Linux, and macOS environments).
* **Comprehensive Web Component Coverage:** Automates interactions across forms, radio buttons, checkboxes, dropdowns, datepickers, smart tables, modals, tooltips, sliders, and drag-and-drop components.
* **Iframe Automation (`cypress-iframe`):** Handles embedded iframe elements and nested DOM contexts cleanly.
* **Page Object & Custom Command Architecture:** Organizes reusable UI flows, locators, and custom assertions under `cypress/` for clean test readability.

---

## Project Structure
```text
├── cypress/
│   ├── e2e/                  # End-to-end UI test specs (including firstTest.cy.js)
│   ├── fixtures/             # Static test data files
│   └── support/              # Custom Cypress commands, Page Objects & global hooks
├── cypress.config.js         # Cypress runner configuration & base URLs
├── package.json              # Dependencies & cross-browser npm test scripts
└── .gitignore                # Ignored artifacts (videos, screenshots, node_modules)
```

---

## Getting Started

### 1. Prerequisites
* **Node.js** (v18 or higher)
* **npm**
* **Chrome** and/or **Firefox** browsers installed locally

### 2. Installation
```bash
git clone https://github.com/IlyaBelinskiy/cypress-practice-app-playground.bondaracademy.com.git
cd cypress-practice-app-playground.bondaracademy.com
npm install
```

### 3. Running Tests
```bash
# Open interactive Cypress Test Runner
npx cypress open

# Run all tests in headless mode
npx cypress run

# Run smoke suite on Chrome or Firefox
npm run cypress:smoke-chrome
npm run cypress:smoke-firefox

# Run smoke suite across both browsers sequentially
npm run cypress:smoke-all:sequentially

# Run smoke suite in parallel (Windows)
npm run cypress:smoke-all:windows_parallel
```
