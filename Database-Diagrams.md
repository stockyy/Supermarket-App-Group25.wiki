# Database Architecture

Below is the Entity-Relationship Diagram (ERD) defining the architecture for the Supermarket application. 

For an interactive, high-resolution view, please explore the **[live ERD on dbdiagram.io](https://dbdiagram.io/d/Supermarket-69b14ebe77d079431b5b09b3)**.

## Visual Diagram
![Entity-Relationship Diagram showing Customers, Orders, Logistics, and Products tables](https://github.com/user-attachments/assets/5542a88b-5742-4ab4-8f34-1c8d56b3ddb4)

---

## Table Definitions & Business Logic

### Users Table
* Contains key information about the user (login info, role, etc.).
* Stores contact details (email, phone) for delivery driver communication.

### Products table
* Contains the item details, price, current warehouse stock levels, and barcode for the picker’s scanner.
* **Promos:** Discounts every two weeks with a section changing each week.
    * Research into industry standard.
* Tracks if an item is sold by weight (kg) or quantity.
* Say which waste bag it goes in?

### Section & Category
* Defines the physical and digital layout of the supermarket.
* **Section:** Broad warehouse zones (e.g., Frozen, Chilled, Ambient, FRV&B).
* **Category:** Specific product groupings within a section (e.g., Oils, Salad Veg, Milk).

### Cart & Cart Item Tables
* **Cart:** The temporary active shopping session for a customer.
* **Cart Item:** The individual items currently sitting in that user’s basket. Once the user checks out, this data is cleared and converted into an Order.

### Order Table
* The receipt for a completed checkout.
* Stores the final total cost (including VAT), the chose delivery address, and the customer’s booked delivery time window.

### Order Item Table
* The permanent record of exactly what was purchased.
* Captures a snapshot of the price at the exact moment the purchase was made so that the receipt doesn’t change if the product price changes in future.

### Substitute item Table
* Provides and audit trail and a record of substitutes/swapped items.
* Records the old price of the products and the new price.

### Wastage log
* A log is created each time an item is wasted.
* Can be used by managers to identify patterns in stock loss.
    * Can see if a certain product is being reported damaged due to poor packaging, or an employee is wasting more than others.
    * This can be displayed to the manager on the stock screens where they deal with orders, offsales, audits, etc.
* **Damaged product:**
    * Arrived damaged, broke on arrival, poor packaging, dropped(?).

### Offsale log
* Potential offsale for if the product is not in its normal place but not all areas of backstock have been checked.
    * Full offsale if location checked
* Manager reviews offsales every so often (tbd) to confirm the change to the database.

### Picklist & Pick item Tables
* The overarching task assigned to a warehouse worker.
    * Needs to be all be refreshed at a certain time of day/night.
* Calculations are done to determine when each pick needs to be completed by and therefore set expected pick rates for workers.
    * Take the overall quantity of the orders for the next 24 hours and calculate based on when each delivery is due.

### Pick item
* The specific individual item the worker is currently scanning, linking it directly to the customer’s order.

### Crate Table
* Represents the physical plastic crates in each picker’s trolley.
    * 8-12 per trolley, one set of crates used for each pick list.
* Maps exactly which customer’s order is sitting inside which physical box.
* Associated with a specific route, put in the location that that route is currently being stored in.
    * This location is a plastic base setup by employees, the base is just labelled by the route and stop.

### Route Table
* The logistics schedule.
* Groups delivery crates together, assigns them to a specic driver, and sets the date for the van's journey

## Version Control
* ***v1 (11/3/26)***: 
  * Inital database design upload
* ***v2 (12/3/26)***:
  * Added wasteBag as a 'Product' attribute instead of it being a 'Wastage Log' Attribute.
  * Added orderId attribute to substituteItem
  * Specified logic for 'quantity' on 'Picklist'.
    * (Instances of items priced by weight count as 1)
  * Future work needed:
    * Need to setup default substitutions for each product.
    * Need to properly research define waste locations & reasons



