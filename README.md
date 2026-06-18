# Playwright Copilot Skills

> GitHub Copilot Skills for building production-ready Playwright automation frameworks.

## Skills Included

| Skill | Trigger Prompt | Purpose |
|---|---|---|
| `setup-playwright-automation` | *"Set up a Playwright framework with multi-browser support"* | BrowserFactory, BasePage, Fixtures, Trace, Network Mocking |
| `implement-page-object-model` | *"Implement Page Object Model for LoginPage using Playwright"* | Page classes, Selectors, Reusable actions |
| `implement-keyword-driven-testing` | *"Implement keyword-driven testing for Playwright UI flows"* | Business-readable keywords, Reusable test steps |
| `setup-pytest-automation` | *"Set up Pytest config for my Playwright project"* | pytest.ini, conftest.py, Fixtures, Hooks, Parallel execution |

## Folder Structure

```
skills/
├── setup-playwright-automation/
│   └── SKILL.md
├── implement-page-object-model/
│   └── SKILL.md
├── implement-keyword-driven-testing/
│   └── SKILL.md
└── setup-pytest-automation/
    └── SKILL.md
```

## How to Use with GitHub Copilot

1. Copy the `skills/` folder into your project under `.copilot/skills/`
2. Open GitHub Copilot Chat in VS Code
3. Use any of the trigger prompts from the table above
4. Copilot will scaffold the full framework for you

## What Each Skill Generates

### `setup-playwright-automation`
- `PlaywrightBrowserFactory` — Chromium / Firefox / WebKit support
- `PlaywrightPage` wrapper — click, fill, screenshot, wait helpers
- Pytest fixtures — session, function, mobile, multi-browser
- Trace recording — auto-capture for CI/CD debugging
- Network interception — mock any API route

### `implement-page-object-model`
- `PlaywrightBasePage` — shared Playwright actions
- `LoginPage` — selectors + login/error methods
- `DashboardPage` — navigation + session check
- Tests using page objects — clean, maintainable

### `implement-keyword-driven-testing`
- `BaseKeyword` — reusable keyword base class
- `OpenPage`, `LoginAsUser`, `VerifyDashboardLoaded` — UI keywords
- `TakeScreenshot`, `WaitForElement`, `FillField` — utility keywords
- Tests written in plain English business language

### `setup-pytest-automation`
- `pytest.ini` — markers, reporters, strict mode
- `conftest.py` — session, function, mobile, cross-browser fixtures
- Pytest hooks — auto-marking, logging, session reporting
- `.env` config — browser, headless, base URL

## Quick Start

```bash
# Install dependencies
pip install playwright pytest pytest-playwright pytest-xdist pytest-html python-dotenv allure-pytest

# Download browsers
playwright install

# Run all tests
pytest tests/ -m playwright

# Cross-browser
pytest tests/ -m multi_browser

# Mobile
pytest tests/ -m mobile

# Parallel
pytest tests/ -n 4
```

---

Built with GitHub Copilot Skills · Playwright · Pytest
