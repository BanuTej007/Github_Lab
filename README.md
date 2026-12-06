# GitHub Lab 1 – Testing and CI with GitHub Actions

This project is based on [GitHub Lab 1](https://github.com/raminmohammadi/MLOps/tree/main/Labs/Github_Labs/Lab1) from Ramin Mohammadi's MLOps repository. The calculator code is deliberately small. The point of the lab is everything around it: an isolated virtual environment, tests written with two different frameworks, and GitHub Actions running those tests automatically so that broken code can't reach `main`.

## Project structure

```
.
├── .github/
│   └── workflows/
│       ├── pytest_action.yml     # runs the pytest suite
│       └── unittest_action.yml   # runs the unittest suite
├── data/                         # placeholder for datasets 
├── src/
│   ├── __init__.py
│   └── calculator.py             # functions under test
├── test/
│   ├── __init__.py
│   ├── test_pytest.py            # tests written with pytest
│   └── test_unittest.py          # the same tests written with unittest
├── .gitignore
├── requirements.txt
└── README.md
```

## The calculator

| Function | What it does | Input checks |
|---|---|---|
| `fun1(x, y)` | `x + y` | Raises `ValueError` if either input isn't a number |
| `fun2(x, y)` | `x - y` | Raises `ValueError` if either input isn't a number |
| `fun3(x, y)` | `x * y` | Raises `ValueError` if either input isn't a number |
| `fun4(x, y, z)` | `x + y + z` | Raises `ValueError` if any input isn't a number |
| `fun5(x, y)` | `x / y` (added by me) | Raises `ValueError` for non-numbers, `ZeroDivisionError` if `y` is 0 |

## Running it locally

```bash
# create and activate a virtual environment
python -m venv lab_01
lab_01\Scripts\activate          # Windows
source lab_01/bin/activate       # macOS / Linux

pip install -r requirements.txt

# run the tests (from the repo root)
pytest -v
python -m unittest test.test_unittest -v
```

`pytest -v` reports 10 tests, while unittest reports 5. That's expected: pytest also discovers and runs the unittest test class, so it runs both files.

## Continuous integration

Two workflows in `.github/workflows/` run on every push to `main` and on every pull request targeting `main`:

- **Testing with Pytest** (job `pytest`): installs dependencies, runs pytest, and uploads a JUnit XML report as a build artifact, even if the tests fail.
- **Python Unittests** (job `unittest`): installs dependencies and runs the unittest suite.

`main` is protected by a branch rule:

- changes must go through a pull request; direct pushes to `main` are rejected
- both the `pytest` and `unittest` checks must pass before a pull request can be merged
- the rule applies to administrators too, so nobody can bypass it

Together, these mean a change that breaks a test can't be merged. Workflows alone only report failures; the branch rule is what actually blocks them.

## What I changed from the original lab

**Code and tests**

1. Added `fun5` (division), with input validation and a `ZeroDivisionError` for division by zero.
2. Added input validation to `fun4`, which was the only original function without it, so non-numeric input now raises `ValueError` instead of a confusing `TypeError`.
3. Added tests to both test files for `fun5` (normal division, a fractional result, zero as the numerator, division by zero, non-numeric input) and for `fun4`'s new input check.

**Workflows**

4. Moved the workflow files from `workflows/` to `.github/workflows/`. GitHub only runs workflows from that folder at the repo root.
5. Upgraded Python from 3.8 (end of life) to 3.12.
6. Added the `pull_request` trigger so tests run before merging, not just after pushing.

**Repository setup**

7. Protected `main` with a branch rule that blocks direct pushes and requires both test workflows to pass before merging (details in [Continuous integration](#continuous-integration)).