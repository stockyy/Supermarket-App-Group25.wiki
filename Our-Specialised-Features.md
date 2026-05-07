## System Extensions & Unique Features

Our application goes beyond basic CRUD operations by implementing robust, real-world warehouse logistics designed to minimize worker error and ensure data integrity between the physical warehouse and the digital storefront. These extensions are directly driven by our persona research and industry analysis.

### 1. Cold-Chain Compliant Zone Picking.
* **The Problem:** Industry research and our worker persona (Aiden Tandy) highlight that "spaghetti routing" (walking randomly across a warehouse) lowers pick rates and risks temperature-sensitive goods spoiling.
* **Our Implementation:** Our `PicklistController.generatePicklists` algorithm automatically categorizes waiting orders by physical warehouse zones (Ambient, Chilled, Frozen, FRV & Bread) rather than just chronological order. The backend mathematically restricts trolleys to physical constraints (max 20 items per crate, 6 crates per trolley). Before picking, workers must actively scan and bind physical crate IDs (e.g., `CRATE-001`) to specific orders.
* **The Value:** This enforces cold-chain compliance, ensuring that workers pick temperature-sensitive items in safe, isolated batches that are packed and stored appropriately before moving to different climate zones.

### 2. Error Mitigation & Hardware-Constrained Fulfillment
* **The Problem:** Managing up to six different customer orders in one trolley leads to mispicks and cross-contamination. Furthermore, automated "one-click" picking interfaces make workers vulnerable to blind confirmation errors.
* **Our Implementation:** The backend mathematically restricts trolleys to physical constraints (max 20 items per crate, 6 crates per trolley). Before picking, workers must actively scan and bind physical crate IDs (e.g., `CRATE-001`) to specific orders. We utilise a strict "Scan Item -> Scan Crate" workflow combined with mandatory manual quantity entry for every pick. Upon clearing a picklist, the system generates location-specific putaway directives (e.g., `FREEZER-ORD123`) to stage the crates.
* **The Value:** This workflow mathematically eliminates cross-contamination between customer orders, forces hard verification to prevent accidental mispicks, and ensures accurate staging for delivery drivers.

### 3. Real-Time Exception Handling & Eliminating "Phantom Stock"
* **The Problem:** "Phantom Inventory" is a major retail issue where e-commerce frontends sell stock that is physically missing from the warehouse, frustrating customers like Sarah Jenkins. 
* **Our Implementation:** We built a dynamic exception-handling engine. If a picker cannot find an item, they can log an Offsale directly from their picking interface to bypass the item and instantly zero out the product's global stock. Alternatively, the system can query the `ProductSubstituteMap` to offer pre-approved visual substitutions to save the order. Wastage (e.g., dropped items) operates similarly to Offsales, automatically assigning the correct colored waste bag (e.g., BLUE for dairy) based on database rules. For larger discrepancies, staff can perform direct manual stock level amendments on the floor to correct database drift. 
* **The Value:** By amending stock levels on the database as soon as an exception is logged or an item is placed in a crate, we ensure the Ktor API serves perfectly accurate inventory to the customer frontend, solving the phantom stock dilemma.

### 4. Data-Driven Management Analytics & Worker Gamification
* **The Problem:** Warehouse managers (Roofus Patel) suffer from low stock visibility and rely on manual auditing, while workers suffer from a lack of performance visibility.
* **Our Implementation:** The management interface features a complex aggregation engine that processes live data across the `Order`, `PickItem`, `WastageLog`, and `OffsaleLog` tables. It generates real-time KPIs, live category revenue tracking, and automated low-stock alerts. For workers, the backend calculates the difference between `timeStart` and `timeEnd` on completed picklists to generate a live "Items Per Hour" metric.
* **The Value:** Management is transitioned from reactive auditing to proactive data-driven optimization. Simultaneously, the worker experience is gamified, allowing them to track their live performance against warehouse targets.

### 5. Dynamic "Golden JSON" Data Seeding & CI/CD Pipeline
* **The Problem:** Testing and demonstrating e-commerce platforms is historically difficult without realistic, interconnected data. Relying on external APIs for this data caused CI/CD pipeline instability.
* **Our Implementation:** On every application startup, our system completely wipes the SQLite database and executes a robust seeding engine. It parses a local "Golden JSON" file to build 200 realistic products with dynamic warehouse sections. It then uses `DataFaker` to generate 50 customer accounts (with hashed Bcrypt passwords), 50 active shopping carts, 1,000 historical delivered orders, and 50 pending "waiting" orders heavily loaded with items.
* **The Value:** This instantly creates a robust, highly realistic testing environment. Reviewers and markers can immediately test complex algorithms (like picklist generation and dashboard analytics) without having to manually populate the system.