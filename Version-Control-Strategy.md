# Version Control Strategy

Our team follows a structured Git workflow to ensure that our codebase remains stable, conflicts are minimized, and all code is thoroughly tested before being deployed.

---

## Branching Strategy

We have three primary types of branches to manage our development:

### 1. Main Branch (`main`)

- **Purpose:** This branch is strictly for absolutely finalized code and will always be in a working, deployable state. It receives non-volatile updates, meaning logic merged here is complete and fully tested.
- **Protection:** Direct commits to `main` are blocked. Code can only enter `main` via a reviewed (by at least one other person) and tested Pull Request from the `integration` branch.
- **Formatting:** Code must also pass Ktlint linter checks before being pulled onto `main`.

### 2. Integration Branch (`integration`)

- **Purpose:** Acts as our staging environment. Completed features are pushed here to be merged with existing code first.
- **Conflict Resolution:** All merge conflicts between different team members' features are resolved here before anything is pushed to `main`.

### 3. Task Branches (Development)

We use a strict prefix-based naming convention that includes the task type, the developer's name, and the specific feature being worked on. This ensures accountability and easy tracking.

- **`feature/[name]/[task]`**: For new functionality (e.g., `feature/ned/live-stock-updates`, `feature/rafi/frontend/basket`).
- **`fix/[name]/[bug]`**: For resolving bugs or errors (e.g., `fix/ned/scan-crate-false-error`).
- **`bridging/[name]/[task]`**: Specifically used for integration tasks where frontend and backend logic are being connected (e.g., `bridging/ned/worker-picking`).

---

## Standard Workflow

Our development loop follows this strict path:

1.  **Develop:** Build individual features on a dedicated feature branch.
2.  **Merge & Resolve:** Open a Pull Request to the `integration` branch. Resolve any conflicts here.
3.  **Deploy:** Once the `integration` branch is stable and tested, push the working code to `main`.

---

## CI/CD Pipeline (GitHub Actions)

To maintain high code quality and prevent broken code from being merged, we utilize GitHub Actions for Continuous Integration.

- **Automated Testing:** Whenever a Pull Request is opened against `integration` or `main`, GitHub Actions automatically runs our full Kotlin test suite. If tests fail, the merge is blocked.
- **Pipeline Checks:** During the automated testing, a Gradle Build is run alongside linter checks and source branch tests.
- **Code Linting:** Actions runs Ktlint to ensure all Kotlin code strictly adheres to formatting standards before it can be merged.
