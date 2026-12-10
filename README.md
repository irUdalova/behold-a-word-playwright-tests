# Behold a Word: UI Test Automation

Automated UI testing project for the [Behold-a-Word](http://beholdaword.atwebpages.com) web application ([source code](https://github.com/irUdalova/behold-a-word)) using Playwright and Pytest.

![pytest-html report: 27 tests passed](docs/baw-tests-screen.webp)

The goal of this project was to practice QA automation fundamentals, including test structure, Page Object Model, reusable components, parametrized testing, and working with dynamic test data.

The project focuses on core user flows rather than full application coverage.

## What's covered

- **Home page:** loading, navigation to Explore, random and popular words
- **Header:** guest and logged-in states, logout
- **Login:** successful login and negative cases (wrong password, unknown email, empty fields)
- **Sign up:** successful sign up, required fields, password rules, existing email

## Tech Stack

- Python
- Playwright
- Pytest

## How to run

1. Install dependencies:

```bash
pip install -r requirements.txt
```

2. Install Playwright browsers:

```bash
playwright install
```

3. Run tests:

```bash
pytest
```
