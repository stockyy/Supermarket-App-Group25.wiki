## Kotlin Server (Ktor)

- Contains all core business logic for the application.
- Built using the Kotlin 2.3 and Ktor 3.4 framework running on JDK 21.
- Acts as a REST API that processes requests and serves HTML, CSS, and vanilla JavaScript directly to the frontend.

## Database (SQLite & Exposed)

- Stores all persistent data, including user accounts, product details, live stock levels, and order history.
- Connected to the Kotlin Server using the JetBrains Exposed ORM Library.
- To ensure consistent testing, the database is wiped and completely re-seeded using `DataFaker` and parsed JSON data upon every application restart.

## Web Frontend (initial UI)

- Serves as the primary interface for Customers, Warehouse pickers, Managers, and Marketing Analysts.
- Basic website made using Javascript, HTML, & CSS.
- Does very little computation, dynamically updates the UI by querying the Kotlin Ktor API for data & sends user inputs back to the server.

## Web Frontend (Unified UI)

- Serves as the primary, unified interface for Customers, Warehouse Pickers, & Managers/Analysts.
- Built using Vanilla JavaScript, HTML, and CSS without the need for a heavy frontend framework.
- Dynamically updates the UI by querying the Kotlin Ktor API for data and sending user inputs back to the server.

## Management & Analytics

- Integrated directly into the Ktor backend and accessed via the main web frontend.
- Generates live dashboard statistics, sales reports, and low-stock alerts by querying the SQLite database.
- Calculates real-time worker performance metrics, such as average pick rates and completed lists.

## CI/CD & Security

- Utilizes GitHub Actions to enforce code quality, automatically running the Kotlin test suite and Ktlint formatting checks on pull requests.
- Employs BCrypt to securely hash and salt all user passwords.
