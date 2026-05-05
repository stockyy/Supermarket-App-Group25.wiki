# Testing Strategy

Our team prioritizes software reliability and user experience. We aim for near-perfect test coverage and well-designed integration tests using a combination of automated CI/CD pipelines and manual user journey testing.

## Core Philosophy

- **Separation of Concerns:** To ensure objective testing, the team member who writes a specific piece of code will generally not be the person who writes the tests for it.

## Automated Testing Pipeline

We utilize GitHub Actions to enforce code quality and prevent regressions.

- **Continuous Integration:** Every pull request to the `main` or `integration` branches triggers our automated test suite via GitHub Actions.
  - **Build Tests:** On each PR to `implementation` or `main`, a `./gradlew build` test is run to ensure that the program actually runs before merging, running all of the test that we have written.
- **Linter Checks:** GitHub Actions automatically runs Ktlint on PRs to `main` and `implementation` to ensure our Kotlin code adheres strictly to industry formatting standards, blocking any code with linter issues.

## Test Data Fabrication & Execution

To ensure our automated tests run in a predictable and realistic environment, we integrated our database seeding strategy directly into our testing lifecycle.

- **Automated Data Mocking:** Our Ktor `testApplication` instances load our primary `Application.module()`, which automatically triggers our `refreshDatabase()` function upon startup.
- **Realistic Fabrication:** Every test execution drops and recreates the SQLite tables, generating realistic user data via `DataFaker` and parsing our `productData.json` file to populate 200 items. It also generates active carts, past picklists, and 50 unpicked orders.
- **Execution Strategy:** Tests are executed headlessly via the Gradle wrapper (`./gradlew build`) within our CI/CD pipeline.

---

## Stage 1: Completed Testing (Implemented)

### 1. Security Testing (Automated)

To ensure the integrity of our system and protect sensitive operational data, we implemented a rigorous automated security testing protocol using Ktor's `testApplication` engine alongside JUnit[cite: 8]:

- **Authentication Bypassing:** We verified that unauthenticated requests to protected endpoints (e.g., `/warehouse/dashboard` and `/management/dashboard`) are successfully intercepted and return a `302 Found` redirect to `/management/login`[cite: 8].
- **Password Complexity Validation:** We unit-tested our `ManagementAuthController` to ensure that regex validation strictly rejects passwords that fail to meet our complexity requirements[cite: 8].
- **SQL Injection (SQLi) Prevention:** We tested our login controllers against malicious string inputs (e.g., `' OR 1=1; DELETE FROM Users; --`) and verified that the JetBrains Exposed ORM sanitises these inputs[cite: 8].
- **Session & Role-Based Access Control (RBAC):** We enforce strict separation of concerns. `user_session` and `staff_session` cookies are cryptographically signed using a secret hex key. The `worker-auth` session blocks access to the `manager-auth` group, ensuring pickers cannot access management metrics.

### 2. Responsiveness Testing (Manual) - Warehouse Worker & Management

Our user research and persona documentation highlight that warehouse pickers do not use desktop computers; they rely entirely on company-provided handheld devices to do their jobs. Similarly, warehouse managers split their time between a desktop workstation and a work tablet on the warehouse floor.

- **Device Emulation:** We conducted rigorous responsiveness testing using Chrome Developer Tools, simulating tablet and mobile viewports.
- **UI Scaling Validation:** We verified that critical UI components scale dynamically using CSS flexbox and grid layouts without horizontal scrolling or overlapping text on smaller devices. Specifically, we have tested and validated:
  - **The Warehouse Worker Picking Flow:** Ensuring the scan crates screen, active picking interfaces, and "Not on Shelf" workflows are perfectly usable on mobile and tablet dimensions.
  - **The Management Dashboard:** Ensuring the analytics, KPI trackers, and low-stock alerts reflow correctly when viewed on a manager's tablet.

### 3. End-to-End (E2E) Code Testing (Automated) - Warehouse Worker Functionality

To validate the core operational loop of our warehouse module, we implemented full controller-level E2E tests simulating our worker persona in `WorkerPickingE2ETest.kt`:

- **The Picking Flow:** We programmatically tested the entire lifecycle of a picklist. The test authenticates a worker, claims an available 'AMBIENT' list, successfully binds specific database-seeded crates (e.g., `CRATE-001`), fetches the next required item, and confirms the pick. The test ultimately asserts that stock levels mathematically decrement by the exact amount picked.
- **Exception Handling & Inventory Control:** To ensure our system is robust against warehouse realities, we added dedicated integration tests for inventory management:
  - **Offsales:** Verified that logging a missing item during a pick correctly zeroes the product's global stock and completes the active picklist item.
  - **Wastage:** Verified that submitting a wastage report (e.g., DAMAGED goods) mathematically decrements the exact reported quantity from the database.
  - **Stock Amendments:** Verified that manual stock overrides performed by staff accurately overwrite existing database levels.

### 4. Usability Testing (Manual User Interviews) - Warehouse Worker Pages

To ensure our interfaces are intuitive, we conducted task-based usability testing with 2 independent users (non-CS peers) simulating warehouse staff.

- **Methodology:** We focused on the core picking workflow and exception handling to directly address the "Vulnerability to User Error" and "Phantom Stock" pain points identified in our Aiden Tandy persona.
- **Actionable Takeaways:** Observations revealed two key friction points. First, the "Report Item as Offsale" button wording felt too destructive, causing hesitation. Second, users requested a "Success" toast notification after logging an exception to improve system visibility. Due to the impending project deadline, these critical UI changes have been logged in our Agile backlog for the next development sprint rather than risking build stability.

---

---

## Stage 2: Pending Testing (To Be Completed)

The following tests are currently assigned and in progress to complete our 5-test strategy:

- **Accessibility Testing (Assigned to Rafi):** Utilizing Axe DevTools to scan for WCAG compliance and ensuring proper color contrast ratios (critical for warehouse workers operating under bright warehouse lighting).
- **Usability Testing (Assigned to Team):** Everyone must conduct user interviews focusing on the the part of the project that they developed (e.g. the worker picking system for Ned).
- **Code / End-to-End Testing (Assigned to Team):** Automated and manual verification of the core program flow.
- **Customer-Side Responsiveness Testing (Assigned to Team):** Extending our device emulation testing to the customer-facing e-commerce frontend to ensure the shopping basket, product discovery, and checkout flows work seamlessly on mobile devices.
