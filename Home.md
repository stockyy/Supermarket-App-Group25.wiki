# Welcome to the Supermarket App (Group 25) Wiki

Welcome to the documentation hub for Group 25's Supermarket Application. This platform is designed to support the entire lifecycle of a modern online supermarket. It integrates customer-facing shopping, warehouse logistics, and management analytics into a single cohesive system, allowing for highly efficient inventory management and order fulfillment.

Use the links below to explore the different phases of our development lifecycle.

---

## Core System Features

Our application goes beyond basic operations by implementing robust, real-world logistics:

* **Customers**: Browse products, manage baskets, place orders, and handle substitutions for out-of-stock items.
* **Warehouse Staff**: Pick orders into physical crates using a strict "Scan Item -> Scan Crate" workflow, maintain cold-chain compliance, and record live wastage/offsales.
* **Managers & Analysts**: View real-time sales dashboards, track worker performance metrics, manage staff accounts, and access system audit logs.

*(Read more about our advanced logic on the **[Our Specialised Features](Our-Specialised-Features)** page).*

---

## Tech Stack Overview

| Layer | Technology |
| :--- | :--- |
| **Server** | Kotlin 2.3 · Ktor 3.4 · JDK 21 |
| **Database** | SQLite · Exposed ORM |
| **Frontend** | Vanilla JS / HTML / CSS (Served via Ktor) |
| **CI/CD** | GitHub Actions · Gradle 9.3 |
| **Utilities** | BCrypt (Security) · DataFaker (Seeding) |

*(For full setup instructions, local deployment, and our database seeding strategy, please view the **[Deployment & Setup Guide (ReadMe)](https://github.com/stockyy/Supermarket-App-Group25/blob/main/README.md)**.)*

---

## Wiki Directory 

## Project Management & Agile Tracking
We operate using an Agile methodology, ensuring continuous iteration, regular team synchronization, and reflection.
* **Meetings & Retrospectives:** [View all Meeting Notes and Sprint Retrospectives](https://github.com/stockyy/Supermarket-App-Group25/wiki/Meetings-and-Retrospectives)
* **Task Tracking:** View our live [GitHub Project Board](https://github.com/users/stockyy/projects/3/views/1) for current issues and milestones.

### User Research & Requirements
Our system is fundamentally driven by user needs. Features we develop are grounded in real-world observations and mapped to these profiles.
* **Personas:**
    * [Aiden Tandy (Warehouse Worker)](Warehouse-Worker-Persona)
    * [Roofus Patel (Warehouse Manager)](Warehouse-Manager-Persona)
    * [Sarah Jenkins (Customer)](Customer-Persona)
    * [Oliver Smith (Marketing Analyst)](Marketing-Persona)
* **Requirements:** [Job Stories](Job-Stories) & [User Stories](User-Stories)

### System Design & Architecture
Visual breakdowns of our backend architecture, frontend flow, and "Chain of Evidence."
* [System Flow & Chain of Evidence](Design-and-Planning)
* [Database Design & Implementation (ERD)](Database-Design-&-Implementation)
* [Class Diagrams](Class-Diagrams)
* [Wireframes](Wireframes)

### Engineering & Technical Documentation
Guidelines and overviews of our engineering standards, infrastructure, and quality assurance pipelines.
* [Tech Stack & General Project Structure](Tech-Stack-&-General-Project-Structure)
* [Version Control Strategy](Version-Control-Strategy)
* [Testing Strategy & Implementation (Automated, E2E & Security)](Testing-Strategy)
* [Academic Integrity: Generative AI Usage](Gen‐AI-Usage)

### UX & Usability Testing
Evidence of our continuous design improvement based on real user feedback and system audits.
* [Accessibility Testing (WCAG & Wave)](Accessibility-Testing)
* [Responsiveness Testing](Responsiveness-Testing)
* [Usability Test #1 (Warehouse Worker Flow)](UX-Test-1)