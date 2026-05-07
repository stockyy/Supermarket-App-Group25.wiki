# Testing Strategy

Our team prioritizes software reliability and user experience. We aim for wide-ranging test coverage and well-designed integration tests using a combination of automated CI/CD pipelines and manual user journey testing.

## Automated Testing Pipeline

We utilize GitHub Actions to enforce code quality and prevent regressions.

- **Continuous Integration:** Every pull request to the `main` or `integration` branches triggers our automated test suite via GitHub Actions. If any of these tests fail on a PR to main, the PR will be blocked.
- **Build Tests:** On each PR to `implementation` or `main`, a `./gradlew build` test is run to ensure that the program actually runs before merging, running all of the test that we have written.
- **Linter Checks:** GitHub Actions automatically runs Ktlint on PRs to `main` and `implementation` to ensure our Kotlin code adheres strictly to industry formatting standards.

## Test Data Fabrication & Execution

To ensure our automated tests run in a predictable and realistic environment, we integrated our database seeding strategy directly into our testing lifecycle.

- **Automated Data Mocking:** Our Ktor `testApplication` instances load our primary `Application.module()`, which automatically triggers our `refreshDatabase()` function upon startup.
- **Realistic Fabrication:** Every test execution drops and recreates the SQLite tables, generating realistic user data via `DataFaker` and parsing our `productData.json` file to populate 200 items. It also generates active carts, past picklists, and 50 unpicked orders.
- **Execution Strategy:** Tests are executed headlessly via the Gradle wrapper (`./gradlew build`) within our CI/CD pipeline.

## Comprehensive Testing Scope
To ensure all aspects of the application are robust, we divided our testing into backend automation and frontend user-centric testing. 

**Frontend & User Testing Modules:**
* [Responsiveness Testing](Responsiveness-Testing)
* [Accessibility Testing](Accessibility-Testing)
* Usability Testing:
  * [Warehouse Worker UX Test](UX-Test-1)

---

## Security Testing (`Security Test`)

To ensure the integrity of our system and protect sensitive operational data, we implemented a rigorous automated security testing suite using Ktor's `testApplication` engine and JUnit. Our testing protocol validates the following core protections:

* **Authentication & RBAC:** We verified that unauthenticated requests to protected routes (e.g., `/warehouse/dashboard` and `/management/dashboard`) are successfully intercepted and redirected to the login portal. Furthermore, we enforce strict Role-Based Access Control (RBAC); the `worker-auth` session explicitly blocks access to the `manager-auth` group, ensuring warehouse pickers cannot access management metrics.
* **Session Integrity:** We confirmed that `user_session` and `staff_session` cookies are securely managed and cryptographically signed using a secret hex key to prevent tampering.
* **Injection Prevention:** We tested our login controllers against malicious input strings (e.g., `' OR 1=1; DELETE FROM Users; --`) to ensure the JetBrains Exposed ORM correctly parameterises and sanitises inputs, preventing SQL injection attacks. 
* **Input Validation:** Unit tests targeting our `ManagementAuthController` guarantee that our regex validation strictly rejects any passwords failing to meet our required complexity standards.

## End-to-End (E2E) Code Testing (Automated)

To validate the core operational loop of our modules, we implemented full controller-level E2E tests simulating real user actions.

### Warehouse Worker E2E (`WorkerPickingE2ETest.kt`)
- **The Picking Flow:** We tested the entire lifecycle of a picklist. The test authenticates a worker, claims an available 'AMBIENT' list, successfully binds specific database-seeded crates (e.g., `CRATE-001`), fetches the next required item, and confirms the pick. The test ultimately asserts that stock levels mathematically decrement by the exact amount picked.
- **Exception Handling & Inventory Control:** To ensure our system is robust against warehouse realities, we added dedicated integration tests for inventory management:
  - **Offsales:** Verified that logging a missing item during a pick correctly zeroes the product's global stock and completes the active picklist item.
  - **Wastage:** Verified that submitting a wastage report (e.g., DAMAGED goods) mathematically decrements the exact reported quantity from the database.
  - **Stock Amendments:** Verified that manual stock overrides performed by staff accurately overwrite existing database levels.