# Testing Strategy

Our team prioritizes software reliability and user experience. We aim for near-perfect test coverage and well-designed integration tests using a combination of automated CI/CD pipelines and manual user journey testing.

## Core Philosophy
* **Test-Driven Development (TDD):** We will strive to write our tests before writing the corresponding feature code to guide our development.
* **Separation of Concerns:** To ensure objective testing, the team member who writes a specific piece of code will generally not be the person who writes the tests for it.

## Automated Testing Pipeline
We utilize GitHub Actions to enforce code quality and prevent regressions.
* **Continuous Integration:** Every pull request to the `main` or `integration` branches triggers our automated test suite via GitHub Actions. 
* **Linter Checks:** GitHub Actions automatically runs Detekt/Ktlint to ensure our Kotlin code adheres strictly to industry formatting standards, blocking any code with linter issues.

## Types of Tests
To ensure there is no unknown behavior in our system, we will implement several layers of testing:

* **Unit Tests:** Testing individual functions and business logic in isolation.
* **Integration Tests:** Verifying that different parts of our system (e.g., Ktor routes and the SQLite database) communicate correctly.
* **Security & Edge Case Testing:** Deliberately testing for vulnerabilities and unexpected inputs, such as empty user inputs, special characters, or missing database files. We ensure all exceptions are handled gracefully without crashing the app.

## Manual & UX Testing
Automated tests cannot catch everything, especially regarding the user interface.
* **End-to-End User Journeys:** We will perform manual testing of full user journeys to ensure the system works logically for the Customer, Picker, and Manager.
* **UX Testing:** We will conduct multiple UX tests with real users throughout the project. Feedback from these sessions will be documented and directly linked to UI improvements and refactoring.