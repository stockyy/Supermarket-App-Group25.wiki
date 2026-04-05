# Roofus Patel - The Warehouse Shift Supervisor

## Demographics & Background

- **Age:** 32
- **Occupation:** Full-time Warehouse Shift Supervisor
- **Environment:** Manages a team of 8-12 warehouse pickers across both day and night shifts. His time is split between a desktop workstation in the warehouse and the warehouse floor with a work tablet. He handles responsibilities for goods-in, stock accuracy, warehouse layout and picker coordination.
- **Technical Ability:** Moderate, he's able to handle data-heavy screens due to his profession though he's not a complete technical user. Prefers clear, structured interfaces that present information in an intuitive manner which requires little technical training.

---

## Primary Goals

- **Stock Accuracy:** Roofus runs weekly cycle counts on products and needs to quickly be able to identify discrepancies, understand their cause and adjust records. Research by ECR Retail Loss Group shows that approximately 60% of SKUs are affected by inventory record inaccuracies and that a correction of these can lift sales by 4-8%¹
- **Efficient & Accurate Product Handling:** When deliveries arrive, Roofus needs to log product quantities efficiently and have stock updated consistently and quickly across systems. Industry guidance also shows that the point in which an order is received is the point in which accuracy is established or lost.²
- **Warehouse Organisation:** Needs to assign and update the physical aisle and shelf location of each product so workers can navigate through the warehouse efficiently. Studies show how optimised warehouse layout and accurate location can improve picking efficiency by 20-32%³ and reduce aisle visits per task by up to 47%⁴ which in turn leads to more sales.
- **Operational Oversight:** Needs a single view of stock levels across the warehouse to spot items running low before they become out of stock problems affecting customer orders.

---

## Frustration & Pain Points

- **Manual Auditing:** The average retailer has an inventory accuracy of just 65% when relying on manual process⁵ and Rufus can attest to this himself. Hence, he'd like for some automated stock tracking system.
- **Delayed Delivery Logging:** When deliveries arrive, there's often a gap between physical receipt and the system being updated. During this window, customer orders may be placed against inaccurate stock figures, and pickers go to pick products that haven't been stocked yet.
- **Outdated Location Data:** Products often move between aisles. When the system doesn't reflect these changes, then pickers inevitably waste their time searching for something in a redundant section or picking lists end up routing them inefficiently. Warehouse, research shows pickers can spend up to 70% of their working time simply walking between locations⁶
- **Low Stock Visibility:** Roofus finds out too late when a product is low on stock, often leaving matters too late.

---

## Key Tasks

- Receive a delivery at the loading bay, enter product ID's and quantities received then confirm a receipt and have the stock levels update automaticallly.
- View a history of past deliveries with filter options
- Running stock audits
- View a full warehouse inventory showing stock levels alongside physical aisle and shelf locations
- Update the aisle and shelf location of a product when it moves
- View all stock levels across the warehouse at a glance
- Check a low-stock alert screen showing product details below their reorder threshold
- Increase stock levels manually after a correction or ad-hoc restock
- View the stock movement history for a specific product
- Create an initial stock record when a new product is introduced to the warehouse

---

## How We Address Roofus' Pain Points

- **Delayed Delivery Logging:** receiveDelivery() endpoint accepts a list of product ID's, quantities, automatically increments stock for each item and writes a stock movement log entry.
- **Manual Auditing:** performStockAudit() endpoint accepts counted quantities, computes the variance against the database figure for each product and then adjusts stock records automatically. What used to take
- **Location Management:** updateAisleLocation() allows Roofus to update where product sits in the warehouse, which also updates relevant parts of the system keeping internal consistency.
- **Low Stock Visibility:** getLowStockLevels endpoint gives Roofus a single screen showing every product below its reorder threshold, so he can flag items for replenishment before it's too late.
- **Movement History:** getStockMovementHIstory() endpoint provides a full audit trail for any product allowing Roofus to trace exactly what happened and when.

---

## Accessibility & Design Considerations

Roofus views the system, at times, on a busy and noisy warehouse office and on a table while walking the floor. The interface must present data tables that are readable at arm's length, with clear column headers and sufficient row spacing. Contrast levels must be appropriate such that bright warehouse lights don't block his view. Tablets don't have an option for hover, hence increased contrast on hover can not be a solution for lack of visibility. Stock alerts and or audit variances should use both colour and iconography to convey status to accommodate for colour-blind users. Lastly, key screens and low stock alerts should be printable for shift handover briefings.

---

## References

1. Glock, C., Rekik, Y. and Syntetos, A. (2019) *Measuring the sales impact of improving inventory records: How improving the accuracy of inventory records can grow sales by 4–8%.* ECR Retail Loss Group. Available at: https://www.ecrloss.com/research/grow-sales-by-improving-inventory-records/
2. ASC Software (2024) *Warehouse Receiving Guide for Efficient Inventory Management.* Available at: https://ascsoftware.com/blog/warehouse-receiving-guide/
3. Karakatsanis, I. et al. (2024) 'The Optimization of Picking in Logistics Warehouses in the Event of Sudden Picking Order Changes and Picking Route Blockages', *Mathematics*, 12(16), p. 2580. Available at: https://www.mdpi.com/2227-7390/12/16/2580
4. GEODIS (2025) *Modern Warehouse Challenges and Optimization.* Available at: https://geodis.com/us-en/blog/modern-warehouse-challenges-and-optimization
5. Shopify (2022) *Inventory Accuracy: How to Accurately Record Stock Levels.* Available at: https://www.shopify.com/retail/inventory-accuracy
6. GEODIS (2025) *Modern Warehouse Challenges and Optimization.* Available at: https://geodis.com/us-en/blog/modern-warehouse-challenges-and-optimization

---

## Version History

- **V1** (8/3/26): Initial persona as a warehouse manager
- **V2** (5/4/26): A more fleshed out persona, with referenced evidence.