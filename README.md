# Playwright Copilot Skills

> 7 GitHub Copilot Skills for building production-ready Playwright automation frameworks — from scaffolding to CI/CD.

## Skills Included

| # | Skill | Trigger Prompt | Purpose |
|---|---|---|---|
| 1 | `setup-playwright-automation` | *"Set up a Playwright framework with multi-browser support"* | BrowserFactory, BasePage, Fixtures, Trace, Network Mocking |
| 2 | `implement-page-object-model` | *"Implement Page Object Model for LoginPage using Playwright"* | Page classes, Selectors, Reusable actions |
| 3 | `implement-keyword-driven-testing` | *"Implement keyword-driven testing for Playwright UI flows"* | Business-readable keywords, Reusable test steps |
| 4 | `setup-pytest-automation` | *"Set up Pytest config for my Playwright project"* | pytest.ini, conftest.py, Fixtures, Hooks, Parallel execution |
| 5 | `playwright-reviewer` | *"Review this Playwright test file for best practices"* | Anti-pattern detection, Selector quality, Flakiness audit |
| 6 | `playwright-codegen-to-spec` | *"Convert this codegen output into Page Object Model"* | Raw recording → clean POM + test spec |
| 7 | `playwright-api-automation` | *"Add API automation using Playwright APIRequestContext"* | REST API testing, Auth, API+UI combined tests, Mocking |
| 8 | `playwright-visual-testing` | *"Set up visual regression testing with Playwright"* | Screenshot baselines, Component snapshots, Cross-browser visual |
| 9 | `playwright-accessibility-testing` | *"Add WCAG accessibility testing to my Playwright project"* | axe-core audits, Keyboard nav, ARIA checks, WCAG 2.1 AA |
| 10 | `playwright-ci-cd-pipeline` | *"Generate a CI/CD pipeline for my Playwright tests"* | GitHub Actions + Azure DevOps, Multi-stage, Cross-browser matrix |

## Folder Structure

```
skills/
├── setup-playwright-automation/        ← Skill 1: Core framework
│   └── SKILL.md
├── implement-page-object-model/        ← Skill 2: Page classes
│   └── SKILL.md
├── implement-keyword-driven-testing/   ← Skill 3: Business keywords
│   └── SKILL.md
├── setup-pytest-automation/            ← Skill 4: Pytest + conftest
│   └── SKILL.md
├── playwright-reviewer/                ← Skill 5: Code quality audit
│   └── SKILL.md
├── playwright-codegen-to-spec/         ← Skill 6: Recording → POM
│   └── SKILL.md
├── playwright-api-automation/          ← Skill 7: REST API testing
│   └── SKILL.md
├── playwright-visual-testing/          ← Skill 8: Visual regression
│   └── SKILL.md
├── playwright-accessibility-testing/   ← Skill 9: WCAG / a11y
│   └── SKILL.md
└── playwright-ci-cd-pipeline/          ← Skill 10: CI/CD pipelines
    └── SKILL.md
```

## How to Use with GitHub Copilot

1. Copy the `skills/` folder into your project under `.copilot/skills/`
2. Open GitHub Copilot Chat in VS Code
3. Use any of the trigger prompts from the table above
4. Copilot scaffolds the full feature for you instantly

## What Each Skill Generates

### Skill 1 — `setup-playwright-automation`
- `PlaywrightBrowserFactory` — Chromium / Firefox / WebKit
- `PlaywrightPage` wrapper — click, fill, screenshot, wait helpers
- Pytest fixtures — session, function, mobile, multi-browser
- Trace recording, network interception, performance metrics

### Skill 2 — `implement-page-object-model`
- `PlaywrightBasePage` — shared Playwright actions
- `LoginPage`, `DashboardPage` — selectors + business methods
- Tests using page objects — no raw locators in test files

### Skill 3 — `implement-keyword-driven-testing`
- `BaseKeyword` + domain keywords — `OpenPage`, `LoginAsUser`, `VerifyDashboardLoaded`
- Tests written in plain English — readable by non-technical team members

### Skill 4 — `setup-pytest-automation`
- `pytest.ini`, `conftest.py` — markers, reporters, strict mode
- Pytest hooks — auto-marking, logging, session reporting
- `.env` config — browser, headless, base URL

### Skill 5 — `playwright-reviewer`
- Selector quality checker — flags CSS/XPath, suggests role/label/testid
- Flakiness detector — flags `time.sleep()`, race conditions
- Assertion auditor — upgrades `is_visible()` to `expect().to_be_visible()`
- POM compliance checker — flags raw locators in test files

### Skill 6 — `playwright-codegen-to-spec`
- Converts raw `playwright codegen` output into clean POM
- Upgrades fragile selectors to role/label/testid automatically
- Generates proper test spec with fixtures

### Skill 7 — `playwright-api-automation`
- `PlaywrightAPIClient` — GET, POST, PUT, DELETE via `APIRequestContext`
- Authenticated API client — shares token across tests
- API + UI combined tests — seed data via API, verify in browser
- Network mocking — `page.route()` to intercept and mock responses

### Skill 8 — `playwright-visual-testing`
- Screenshot baseline creation and comparison
- Component-scoped snapshots (navbar, form, footer)
- Cross-browser visual comparison
- Responsive/mobile visual snapshots

### Skill 9 — `playwright-accessibility-testing`
- axe-core integration — WCAG 2.1 AA audits
- Keyboard navigation tests — Tab order, Enter, Escape
- Color contrast, alt text, ARIA attribute checks
- JSON accessibility reports per page

### Skill 10 — `playwright-ci-cd-pipeline`
- GitHub Actions — multi-job: smoke → regression → nightly
- Azure DevOps — multi-stage with cross-browser matrix
- Artifact publishing — HTML reports, visual diffs, a11y reports
- Scheduled nightly runs for visual and accessibility

## Quick Start

```bash
# Install dependencies
pip install playwright pytest pytest-playwright pytest-xdist pytest-html \
            python-dotenv allure-pytest axe-playwright-python

# Download browsers
playwright install

# Run smoke tests
pytest tests/ -m smoke

# Cross-browser regression
pytest tests/ -m regression -n 4

# API tests
pytest tests/api/ -m api

# Visual regression
pytest tests/visual/ -m visual

# Accessibility audit
pytest tests/accessibility/ -m accessibility

# All tests parallel
pytest tests/ -n 4
```

---

Built with GitHub Copilot Skills · Playwright · Pytest · axe-core
