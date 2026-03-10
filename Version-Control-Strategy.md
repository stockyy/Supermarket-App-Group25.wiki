Our team follows a structured Git workflow to ensure that our codebase remains stable, conflicts are minimized, and all code is thoroughly tested before being deployed. 

# Branching Strategy
We have three primary types of branches to manage our development:

### 1. Main Branch (`main`)
* This branch is strictly for absolutely finalized code and will always be in a working, deployable state.
  * It receives non-volatile updates, meaning logic merged here is complete and fully tested. 
* **Protection:** Direct commits to `main` are blocked. Code can only enter `main` via a reviewed and tested Pull Request from the `integration` branch.

### 2. Integration Branch (`integration`)
* Acts as our staging environment. 
* Completed features are pushed here to be merged with existing code first.
* All merge conflicts between different team members' features are resolved here before anything is pushed to `main`.

### 3. Feature Branches (Development)
* These are for tracking specific tasks. 
* We use these for ourselves whilst developing individual features.
* **Naming Convention:** Branches should be named logically based on the task (e.g., `feature/login-page`, `bugfix/cart-error`).

# Standard Workflow
Our development loop follows this strict path:
1. **Develop:** Build individual features on a dedicated feature branch.
2. **Merge & Resolve:** Open a Pull Request to the `integration` branch. Resolve any conflicts here.
3. **Deploy:** Once the `integration` branch is stable and tested, push the working code to `main`.

# CI/CD Pipeline (GitHub Actions)
To maintain high code quality and prevent broken code from being merged, we utilize GitHub Actions for Continuous Integration.
* **Automated Testing:** Whenever a Pull Request is opened against `integration` or `main`, GitHub Actions automatically runs our full Kotlin test suite. If tests fail, the merge is blocked.
* **Code Linting:** Actions runs Detekt/Ktlint to ensure all Kotlin code strictly adheres to formatting standards before it can be merged.