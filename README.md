# Login Automation Testing

A simple automated login testing project for the [SauceDemo](https://www.saucedemo.com/) website using Python, Selenium and Pytest.

## Technologies Used

- Python
- Selenium WebDriver
- Pytest
- Page Object Model (POM)

## Test Scenarios

- Verify successful login with valid credentials
- Verify an error message for invalid credentials

## How to Run

1. Clone the repository:

   ```bash
   git clone https://github.com/chiragshetty6/login-automation-testing.git
   cd login-automation-testing
   ```

2. Install the required packages (Python 3.14+ and Google Chrome must be installed):

   ```bash
   pip install selenium pytest
   ```

3. Run the tests:

   ```bash
   python -m pytest -v
   ```

## Project Structure

```text
login-automation-testing/
├── conftest.py                # Chrome WebDriver fixture
├── page_objects/
│   └── login_page.py         # Login page actions
├── tests/
│   └── test_login.py         # Automated login tests
├── pyproject.toml
└── README.md
```

The tests run in Chrome against the live SauceDemo website, so an internet connection is required.
