# Responsiveness Testing (Manual)

Responsiveness testing ensures our web application is fully functional and visually coherent across all device sizes. As our system spans customer e-commerce, warehouse operations, and management dashboards, it is critical that the UI adapts to mobile, tablet, and desktop viewports.

## Testing Methodology
We conducted manual responsiveness testing across the entire platform using **Chrome Developer Tools**. We utilized device emulation to simulate various mobile and tablet viewports (e.g., iPhone SE, iPad Mini) to observe how our CSS flexbox, grid layouts, and absolute positioning behave under constrained dimensions.

Visual evidence was captured via screenshots for our testing records.

## Key Findings & Identified Issues

During our mobile emulation testing, we discovered several areas where the UI degrades on smaller screens. 

### 1. Global Navigation (Headers)
* **Observation:** The global site header does not collapse properly on mobile viewports.
* **Impact:** Users are forced to scroll horizontally to see all navigation links. Furthermore, the header lacks a solid background color on mobile, causing the white text to bleed into the page content below, making it unreadable.
* **Evidence:**
  * <img width="375" height="667" alt="header-issue" src="https://github.com/user-attachments/assets/55885470-7e65-4053-93e0-3d626e2b6981" />

### 2. Global UI Components (Pop-ups)

* **Observation:** Modal pop-ups and dialogue boxes are not dynamically centering on mobile screens.
* **Impact:** The pop-ups render off-center, requiring the user to scroll to the right just to view action buttons or close the modal.
* **Evidence:** 
  * <img width="375" height="667" alt="modal-popups" src="https://github.com/user-attachments/assets/8fa1aa42-9330-4f3b-913b-eaf102af39f6" />

### 3. Management Dashboard (Staff Viewer)
* **Observation:** The "Current Staff" table on the management portal completely breaks the viewport width on mobile. 
* **Impact:** The table data spills off the right side of the screen, and action buttons overlap with the text, making it highly difficult for a manager to manage staff via a phone.
* **Evidence:** 
  * <img width="375" height="667" alt="staff-viewing-screen" src="https://github.com/user-attachments/assets/80fa1ae5-4ae7-4dff-a17f-ed53583b30f6" />)`

### 4. Warehouse Worker Dashboard
* **Observation:** The worker dashboard fails to scale down the primary navigation grid.
* **Impact:** The 4 main operational buttons do not wrap or resize correctly.
* **Evidence:**
  * <img width="375" height="667" alt="worker-dashboard" src="https://github.com/user-attachments/assets/5f92549c-f3a8-46dc-9604-92b9b2e19b13" />


### 5. Customer E-Commerce (Shopping Basket)
* **Observation:** When opening the shopping basket on a mobile device, the container sizing breaks. The "Checkout" button is pushed down below the initial viewport, often leaving a large blank space.
* **Impact:** This introduces severe friction to the core customer journey. Users might assume the basket is empty or broken because the primary call-to-action (Checkout) is entirely hidden until they scroll down.
* **Evidence:** 
  * <img width="375" height="667" alt="no-checkout-in-basket" src="https://github.com/user-attachments/assets/e291a948-c680-45e5-8e9b-412b7647a025" />

---

## Actionable Takeaways & Triage Resolution

Because these issues were discovered late in the development cycle, we prioritized system stability over sweeping UI redesigns. We adopted the following triage strategy:

1. **Critical Hotfixes:** We applied targeted CSS patches to unblock core workflows. For example, ensuring the header has a solid background for readability and adding `overflow-x: auto` to management tables so they can be swiped horizontally without breaking the page layout.
2. **Agile Backlog:** Non-critical scaling issues (such as implementing a proper mobile hamburger menu for the header, fixing the basket layout spacing, and perfectly centering dynamic modals) have been logged in our backlog.