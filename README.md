# GitHub Assessment Showcase

[![CI](https://github.com)](https://github.com)
[![License: MIT](https://shields.io)](LICENSE)

A structured reference repository demonstrating end-to-end GitHub engineering workflows, automated CI testing, repository governance, and release management.

## Key GitHub Features Demonstrated
- **Automated CI Pipeline (`.github/workflows/ci.yml`):** Runs `pytest` automatically on every push and pull request targeting `main`.
- **Branch Protection Ruleset (`protect-main`):** Enforces pull request workflows, blocks force pushes/deletions, and requires the `test` CI status check to pass before merging.
- **Code Governance & Automation:** Includes `CODEOWNERS`, Dependabot configuration (`.github/dependabot.yml`), and standardized Issue & Pull Request templates.
- **Issue-to-Release Traceability:** Issues linked via closing keywords (`Closes #1`), merged through reviewed PRs, and packaged into semantic releases.

## Project Structure
```text
├── .github/
│   ├── ISSUE_TEMPLATE/bug_report.md
│   ├── workflows/ci.yml
│   ├── CODEOWNERS
│   ├── dependabot.yml
│   └── pull_request_template.md
├── src/
│   └── calculator.py
├── tests/
│   └── test_calculator.py
├── LICENSE
└── README.md
```

## Local Setup & Testing
```bash
git clone https://github.com
cd github-assessment-showcase
pip install pytest
python -m pytest
```
