## Sanctuary Nature Foundation — Donate Form QA Automation Framework

**Project:** Selenium + Pytest automation suite for the SNF Donate Form module
**Target URL:** `https://sfdev.4review.info/magazine` → DONATE
**Constraint:** Tests stop before payment processing.

---

## Project Structure

```
sanctuary_qa/
├── conftest.py
├── pytest.ini
├── requirements.txt
├── README.md
│
├── pages/
│   ├── __init__.py
│   ├── base_page.py
│   └── donate_page.py
│
├── tests/
│   ├── __init__.py
│   └── test_donate.py
│
├── reports/
│   └── report.html
│
└── SNF_Donate_QA_Report.xlsx
```

---

## Architecture: Page Object Model (POM)

```
test_donate.py
      ↓
donate_page.py
      ↓
base_page.py
```

**Key Principles**

* Uses explicit waits (`WebDriverWait`)
* Test layer contains no direct Selenium code
* Reusable composite methods
* Parametrized test data
* Stable locators (IDs preferred)

---

## Quick Start (Windows Only)

### 1. Prerequisites

* Python 3.9+
* Google Chrome (latest)
* pip

---

### 2. Unzip the Project

```bash
unzip sanctuary_qa.zip -d sanctuary_qa
cd sanctuary_qa
```

---

### 3. Create Virtual Environment

```bash
python -m venv venv
venv\Scripts\activate
```

---

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

ChromeDriver is managed automatically via `webdriver-manager`.

---

## Running the Tests

### Run All Tests

```bash
pytest
```

---

### Run in Headless Mode

```bash
pytest --headless
```

---

### Run Specific Test Class

```bash
pytest tests/test_donate.py::TestHappyPath -v
```

---

### Run by Keyword

```bash
pytest -k "xss" -v
pytest -k "pan" -v
pytest -k "boundary" -v
```

---

### Run with Custom Base URL

```bash
pytest --base-url="https://sfdev.4review.info/magazine"
```

---

### Run in Parallel (4 workers)

```bash
pytest -n 4
```

---

## HTML Report

Report is generated automatically at:

```
reports/report.html
```

Open on Windows:

```bash
start reports/report.html
```

---

## Test Scope

**In Scope**

* Form UI and validation
* Field-level validation
* Boundary value analysis
* Security checks (XSS, SQLi, CSRF awareness)
* Donation selection
* End-to-end flow up to “Proceed To Pay”

**Out of Scope**

* Payment gateway processing
* Razorpay internals
* Admin portal
* Performance testing
* Post-payment emails
* Foreign donation flow

---

## Test Categories

| Category       | Count |
| -------------- | ----- |
| Smoke          | 5     |
| Functional     | 15    |
| BVA            | 8     |
| Negative       | 10    |
| Security       | 7     |
| E2E Happy Path | 8     |
| UI/Responsive  | 2     |

---

## Defect Summary

| Severity | Count |
| -------- | ----- |
| High     | 7     |
| Medium   | 3     |
| Low      | 2     |

---

## Pytest Configuration

**pytest.ini**

```ini
[pytest]
addopts = --html=reports/report.html --self-contained-html -v --tb=short
testpaths = tests
```

---

## Custom CLI Options

| Option       | Default                                                                    |
| ------------ | -------------------------------------------------------------------------- |
| `--headless` | False                                                                      |
| `--base-url` | [https://sfdev.4review.info/magazine](https://sfdev.4review.info/magazine) |

---

## Contribution Guidelines

* Add new locators only in `donate_page.py`
* Use explicit waits only
* Include descriptive test docstrings
* Run `pytest --headless` before submitting changes
