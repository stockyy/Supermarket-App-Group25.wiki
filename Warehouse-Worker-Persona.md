# Aiden Tandy, The Night-Shift Warehouse Picker

## Demographics & Background

- **Age:** 21
- **Occupation:** Part-time University Student, Night-Shift Picker
- **Environment:** Works in a large, fast-paced warehouse where over 15,000 items need to be picked on busy nights.
- **Tech Comfort:** Very high. Relies entirely on the company-provided handheld device to do their job.
- **System Access:** Aiden does not create his own account; it is provisioned by a Warehouse Manager. For security reasons, his session is non-persistent and logs out the moment the app is closed.

## Primary Goals

- **Speed & Efficiency:** Wants to hit or exceed their target pick rate without backtracking across the warehouse.
- **Smooth Issue Resolution:** Wants a simple way to deal with missing items, log damaged/out-of-date wastage, or defer an item to the end of the pick list without slowing down their route.
- **Cold Chain Compliance:** Needs to pick temperature-sensitive items (like Frozen or Chilled goods) together so they don't melt while picking other ambient products.
- **Accuracy:** Needs to manage up to 6 different order crates simultaneously without accidentally putting the wrong item into the wrong customer's box.

## Frustrations & Pain Points

- **Spaghetti Routing:** Hates when a system makes them walk back and forth. They want lists generated section-by-section (FRV&B, Ambient, Chilled, Frozen).
- **Vulnerability to User Error:** Managing multiple customer orders in one trolley is stressful. A minor lapse in concentration can easily lead to a mispick. They want a system that actively ensures correct products are placed into the correct crates to minimize order errors.
- **Phantom Stock:** Gets frustrated when the system says an item is on the shelf, but the data is wrong. They want the ability to view and verify the live stock level of a product directly against what the database "thinks" it knows.
- **Complicated Substitutions:** Finding suitable replacements for an out-of-stock product can be time-consuming and stressful. They want clear visual cues and images of what specific substitute to grab.
- **Clunky Exception Handling:** Wants a frictionless way to waste unsellable products, log missing products as offsales, and manually adjust stock levels to accurately reflect the reality on the shop floor.
- **Lack of Performance Visibility:** Wants to be able to see their personal pick rate on a settings page so that picking can be gamified to some extent, giving them a real-time idea of how fast or slow they are performing against targets.

## How the App Solves Aiden's Problems

- **The "Not on Shelf" Flow:** When Aiden can't find an item to pick, they can click the "Not of shelf" button to resolve this. Here Aiden can choose between pre-determined substitutions, or offsale the product after asking for confirmation.
- **Quick Wastage:** If Aiden drops an item or finds a rotten product, he can quickly tap "Wastage", select a reason ("damaged", "expired"), enter the quantity, and the app dictates exactly which colored waste bag to use (e.g., BLUE for dairy). This instantly reduces the live stock level.
- **Live Database Updates:** To ensure the app always knows how much stock exists, when a picker scans an item into a crate, the central stock numbers are decremented immediately. This ensures the E-Commerce system doesn't sell "phantom stock" to a customer while Aiden is picking it.
- **Zone Routing:** Picklists are strictly split into four zones (Ambient, Chilled, Frozen, and FRV & Bread). This prevents Aiden from walking around for 30+ minutes with a frozen pizza while picking canned goods, enforcing Cold Chain Compliance.
- **Cluster Picking:** Instead of walking the entire warehouse to fulfill one order, Aiden takes a trolley with 6 crates. The system allows him to walk down an aisle once, picking items for up to 6 different orders simultaneously.
- **Hard Verification:** To completely eliminate crate confusion, the app utilizes a "Scan Item -> Scan Crate" workflow. Aiden scans the product, the app dictates which crate it goes into, and Aiden must scan that specific crate's barcode to confirm placement.
- **Frictionless Stock Adjustments (Offsales/Levels):** Aiden has direct dashboard access to log an "Offsale" if a shelf is empty, allowing him to bypass a missing item immediately while pinging a manager to investigate. He can also directly view and amend stock levels if he notices a discrepancy between the shelf and the system.
- **Gamified Metrics:** A dedicated "Settings" profile page tracks Aiden's live metrics, displaying his total completed picklists and calculating his average Pick Rate (items per hour) based on his previous completed picklists, satisfying his desire for performance visibility.

## References

This persona is based on the following articles, along with my professional experience as a supermarket warehouse picker and informal interviews with multiple supermarket colleagues. These sources illustrate the need for barcode scanning, efficient wastage/offsale logging to maintain high pick rates, and real-time stock deductions:

- [Forms2Mobile - Emphasizes the importance of a barcode scanning system to avoid mispicks & ensure live database updates.](https://forms2mobile.com/blog/stop-mispicks-warehouse-qr-code-management-low-no-code/)
- [SSE Technologies – Shows that barcode scanning improves picking speed, accuracy, and supports real-time stock updates.](https://ssetechnologies.com/barcode-warehouse-scanning/)
- [Supply Chain Brain – Highlights that “phantom inventory” is a known warehouse/retail problem where systems show stock that is not physically on shelves.](https://www.supplychainbrain.com/blogs/1-think-tank/post/39481-navigating-phantom-inventory-with-ai-powered-detection)

## Version History

- v1 (10/3/26) - Completed Initial Persona
- v2 (10/3/26) - Updated References
- v3 (4/5/26) - Updated formatting & added comprehensive system logic
