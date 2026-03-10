# # Kotlin Server (Ktor)
* * Contains all of the core business logic for the application.
* * Built using Ktor framework.
* * Acts purely as a REST APU that processes requests and serves JSON data to the frontends.

# # Database (SQLite)
* * Stores all persistent data, including user accounts, product details, live stock levels, and order history.
* * Connected to the Kotlin Server using the Jetbrains Exposed ORM Library.

## Web Frontend (initial UI)
* * Serves as the primary interface for Customers, Warehouse pickers, Managers, and Marketing Analysts.
* * Basic website made using Javascript, HTML, & CSS.
* * Does very little computation, dynamically updates the UI by querying the Kotlin Ktor API for data & sends user inputs back to the server.

## Analytics
* * Coded using Python and Django for generating analytics.
* * For Elchin to edit: Why specifically python for this and not just Kotlin? Need to justify on here.

# # Mobile App (Extension)
* * Development starts when main site & backend functionality is finalised & stable.
* * Operates identiacally to the web sitewebsite, querying the Kotlin server for its data.
* * Programmed in Kotlin, using the Jetpack Compose toolkit.


