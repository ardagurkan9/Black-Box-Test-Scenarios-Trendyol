# Black-Box Test Scenarios – Trendyol (JUnit + Selenium)

This repository contains a black-box testing study for the Trendyol website.
Test scenarios were designed using common black-box techniques and a subset of them were automated with Selenium.

## Scope
- Target: Trendyol web application
- Approach: Black-box testing (no access to source code)
- Output: Test scenarios + test tables/documentation + automation code

## Techniques Used
- Equivalence Class Partitioning (ECP)
- Boundary Value Analysis (BVA)
- Use-Case Analysis
- Decision Table Testing

## Automation
Automated test cases were implemented using:
- Java
- Selenium WebDriver
- JUnit

## Repository Structure
- `/se2226/` → Project files (test scenarios, tables, documentation, and automation code)
- `README.md` → Project overview and instructions

> If you rename folders later, update this section to match the real structure.

## What I Learned
- Turning requirements/UI flows into test scenarios
- Designing black-box tests with ECP/BVA/Decision Tables
- Automating UI tests with Selenium + JUnit
- Documenting test plans and test cases clearly

## Future Improvements
- Add a test report output (HTML/Allure)
- Add Page Object Model (POM) structure
- Add CI pipeline (GitHub Actions) to run tests automatically
