# Database Architecture

Below is the Entity-Relationship Diagram (ERD) defining the architecture for the Supermarket application. We utilize SQLite with the JetBrains Exposed ORM for robust data management.

For an interactive, high-resolution view, please explore the **[live ERD on dbdiagram.io](https://dbdiagram.io/d/Supermarket-69b14ebe77d079431b5b09b3)**.

## Visual Diagram

<img src="https://github.com/user-attachments/assets/aa61ede5-273e-43ac-8db6-24c8408dd01e" alt="Current Entity-Relationship Diagram">

<details>
  <summary><b>Click to view legacy v2 ERD</b></summary>
  <img src="https://github.com/user-attachments/assets/5542a88b-5742-4ab4-8f34-1c8d56b3ddb4" alt="Legacy Entity-Relationship Diagram">
</details>

---

## Database Seeding Strategy

To ensure consistent testing and robust CI/CD pipelines, our database is wiped and completely refreshed with static data upon every application restart.

- **The "Golden JSON":** We identified that relying on a rate-limited external API for product population introduced severe latency and instability to our CI/CD pipeline. We successfully pivoted to parsing a local `productData.json` file generated using Google Gemini. This drastically improves offline development speed and application reliability.
- **Secure Seeding:** All seeded users automatically have their default passwords safely hashed and salted using `Bcrypt` during generation.
- **Data Generation:** We utilize the `DataFaker` library to generate realistic test data, automatically populating the database with 50 customers, a full roster of warehouse staff, past/present orders, and comprehensive wastage/offsale logs to ensure the system is fully verifiable upon launch.
  - **200 distinct products** (parsed directly from the Golden JSON), which dynamically generate our categories and warehouse sections.
  - **62 registered users** (50 Customers, 5 Workers, 3 Managers, 2 Analysts, 2 Drivers).
  - **999 physical warehouse crates** (barcodes `CRATE-001` through `CRATE-999`).
  - **50 active shopping carts** attached to each customer, pre-filled with 3-40 randomized items.
  - **1,000 historical delivered orders** (20 past orders per customer, each containing 3-40 items placed within the last 60 days).
  - **50 active, waiting orders** (1 upcoming order per customer, heavily loaded with 20-50 items each to thoroughly test our picklist generation and routing algorithms).
  - **50 Wastage Logs & 50 Offsale Logs** generated with random dates over the last 30 days to instantly populate the management analytics dashboards.
  - **Dynamic Past Picklists**, generated automatically from the 1,000 historical orders, ensuring our worker performance metrics (like average pick rate) have immediate, realistic historical data to calculate from.

---

## Table Definitions & Business Logic

### Users Table

- Contains key information about the user (login info, hashed passwords, DOB).
- **Role-Based:** Stores a defined `UserRole` enum (CUSTOMER, WORKER, MANAGER, DRIVER, ANALYST).
- **Staff ID:** Internal staff members are assigned a unique 8-digit `staffId`.

### Address Table

- A dedicated table storing `line1`, `line2`, `city`, and `postcode` linked directly to a specific user. This allows users to store standard addresses securely.

### Products Table

- Contains the item details, price, current stock levels, and barcode for the picker’s scanner.
- **Location & Images:** Explicitly stores the warehouse `location` (e.g., A01-A-01) for route pathing. Product images are served locally from the Ktor server so they can be accessed without internet (critical for warehouse dead-zones).
- **Waste Bags:** Dictates exactly which colored waste bag (GREEN, BLUE, CLEAR, RED) the item belongs in if damaged.

### Section & Category

- Defines the physical and digital layout of the supermarket.
- **Section:** Broad warehouse zones (e.g., Frozen, Chilled, Ambient, FRV&B) driven dynamically by our JSON seeding data rather than strict enums.
- **Category:** Specific product groupings (e.g., Oils, Salad Veg, Milk) - once again driven dynamically by our JSON seeding data.

### Cart & Cart Item Tables

- **Cart:** The temporary active shopping session for a customer. Every customer is assigned a cart.
- **Cart Item:** The individual items currently sitting in that user’s basket.

### Order & Order Item Tables

- **Order:** The receipt for a completed checkout, storing total costs, `deliveryAddressId`, and delivery time windows.
- **Order Item:** Captures a permanent snapshot of the `priceAtOrder` at the exact moment the purchase was made, ensuring receipts don't dynamically change if future product prices fluctuate.

### Substitute Item & ProductSubstituteMap

- **ProductSubstituteMap:** A composite table mapping which products are allowed to be substituted for others.
- **Substitute Item:** An audit trail recording swapped items, capturing both the original and new price/quantity to ensure legally accurate customer billing.

### Wastage & Offsale Logs

- **Wastage Log:** Created each time an item is dropped or expired, tracking the `WasteReason`, `dateTime`, and `quantity`/`weight`. Used by managers to spot stock loss patterns.
- **Offsale Log:** Flags missing products. Pickers log `potential_offsale` true items; managers later review these to forcefully update the database and set `manager_reviewed` to true.
  - There exists logic for this, however potential offsales and manager reviews of them have not been implemented as usable features on the final build.

### Picklist & Pick Item Tables

- **Picklist:** The overarching task assigned to a warehouse worker, featuring a total quantity where weight-priced items are counted simply as "1 instance" (Instead of a float, like "1.4", being added onto the quantity).
- **Pick Item:** The specific individual item linking to a customer's order. Tracks `qtyPicked` to measure exact fulfillment progress against the requested quantity.

### Crate Table

- Represents physical plastic crates.
- Features nullable `order_id` and `route_id` fields, allowing the crates to exist in the database even when resting empty in the warehouse.

---

## Version Control

- **_v1 (11/3/26)_**:
  - Initial database design upload.
- **_v2 (12/3/26)_**:
  - Added `wasteBag` as a `Product` attribute instead of a `WastageLog` attribute.
  - Added `orderId` attribute to `SubstituteItem`.
  - Specified logic for `quantity` on `Picklist` (Instances of items priced by weight count as 1).
- **_v3 (5/5/26)_**:
  - Created standalone `Address` table and updated `Order` table to reference `delivery_address_id`.
  - Introduced `ProductSubstituteMap` to handle predetermined substitute logic.
  - Updated `WastageLog` and `OffsaleLog` to include explicit `dateTime` tracking. Added `quantity` tracking to Wastage.
  - Added Ktor local-serving architecture for `imageUrl` and added physical `location` strings to `Product`.
  - Updated `Users` to include a unique 8-digit `staffId` and migrated `surname` to `lastName`.
  - Adjusted `Crate` relationships to allow `order_id` and `route_id` to be nullable when resting.
  - Refactored `Section` names to be driven dynamically by JSON seeding data rather than rigid Enum classes.
