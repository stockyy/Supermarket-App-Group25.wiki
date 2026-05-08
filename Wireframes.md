# Our Approach

We chose to work in low-fidelity hand-drawn wireframes rather than high-fidelity figma mockups due to the fact that we wanted to focus on structure, content and flow - not visual polish. High-fidelity visual design applies during the development itself, informed by the person-driven decisions recorded on this page.

Each wireframe serves the following purpose: 
* Define the screens our frontend engineers build
* Drive the routes our backend exposes
* Addresses the common problems of the user, these issues are made clear to use through our personas. Each wireframe is designed inline with the needs of the personas. 

---

## Customer Wireframe

### Latest Version (v2)
<img width="1024" height="726" alt="Customer_Wireframe_v2" src="https://github.com/user-attachments/assets/50fef5c9-d570-4469-9b6f-5dd6e28cad5f" />

### Changes / Justification

#### v2 – 2026-04-20

**Added forgot password and account recovery flow:** 
* **What:** The three screen recovery flow from "forgot password" link to "recovery email page" to the "new password page."
* **Why:** Sarah logs in for her weekly shops, between logins she's running a classroom and household so password retention may be low. She required an intuitive password reset setup.
* **Evidence chain:** Nielsen heuristic #3 (user control and freedom) + Mintel's finding that retention depends on removing friction from the return journey.

**Split product discovery into search results & category browse:**
* **What:** two distinct screens, a dedicated search results page with filter sidebar and a separate category brown screen with 
* **Why:** Sarah has two types of searches: targeted and exploratory. When she needs a certain product it's much easier if she had a dedicated search function and when she's looking for a general category of of an item, unsure as to what exactly she can easily browse through categories
* **Evidence Chain:** Matches the pattern used by industry leading supermarket retailers like Tesco, Sainsbury's and Waitrose.

**Drew a proper Product Detail page:**  
* **What:** Instead of leaving it as a possible popup or separate page, this is now a dedicated product detail screen showing name, price, brand, stock level, description, image and add-to-basket.  
* **Why:** Stock visibility is one of Sarah’s biggest frustrations. A popup would be too easy to dismiss and wouldn’t give stock info enough emphasis. A full page makes it much clearer and harder to miss.  
* **Evidence chain:** Waitrose report shows 57% of users want clear stock visibility and phantom stock is a major issue.

**Split profile into Profile + Update Profile + Update Credentials:**  
* **What:** Broke the single profile page into three parts: a view-only profile, an edit profile screen for personal info, and a separate credentials update (password) flow.  
* **Why:** Changing a password is more sensitive than editing things like address, so it shouldn’t be mixed together. Separating them reduces accidental changes and makes the flow clearer.  
* **Evidence chain:** Separation of concerns and general usability principles around clarity for security-related actions.

**Moved Order History to its own screen:**  
* **What:** Order history is no longer inside the profile page and is now its own dedicated screen showing orders with details like date, status and total.  
* **Why:** Re-ordering is one of Sarah’s main use cases. Keeping it inside profile made it feel secondary, but in reality it’s something she’ll use often so it needed to be more visible and easier to access.  
* **Evidence chain:** Mintel highlights ease of re-ordering as a key factor for user retention.

**Added Edit Order functionality:**  
* **What:** Introduced an edit order screen where users can modify items in an existing order instead of cancelling and starting again.  
* **Why:** Without this, any small change means restarting the whole process which is frustrating and risks losing delivery slots. This gives users more control and flexibility.  
* **Evidence chain:** Nielsen heuristic #3 (user control and freedom).

**Expanded checkout with delivery slot selection:**  
* **What:** Changed checkout from a simple form into a structured layout with sections for address, payment and summary, plus a delivery slot selection area.  
* **Why:** Delivery timing is a key decision for Sarah. A basic form didn’t make this clear enough, so this makes slot selection more visible and easier to compare.  
* **Evidence chain:** Matches common patterns used by major supermarket platforms.

**Added order confirmation page:**  
* **What:** Introduced a clear confirmation screen after checkout showing success message, order details and delivery info.  
* **Why:** Users need clear feedback that their order went through. Without it, there’s a risk they think it failed and try again.  
* **Evidence chain:** Nielsen heuristic #1 (visibility of system status).

**Defined error handling approach:**  
* **What:** Added two types of error handling: large central popups for critical errors and smaller inline prompts for minor input issues.  
* **Why:** Important errors need to be obvious so users don’t miss them, while smaller issues should be shown near the relevant field to avoid confusion.  
* **Evidence chain:** Nielsen heuristic #9 and general input validation best practices.

**Standardised persistent navigation bar:**  
* **What:** Defined that the navigation bar is present on all main pages except login and account creation screens.  
* **Why:** Keeps navigation consistent across the app while removing distractions during login/signup flows.  
* **Evidence chain:** Nielsen heuristic #4 (consistency and standards).

### Version History
<details>
<summary>v1 – Initial Draft</summary>

![customer wireframe v1](https://github.com/user-attachments/assets/631bbf49-ea39-434e-84d5-8928dda89665)

</details>

---

## Warehouse Worker Wireframe

### Latest Version (v1)
![worker wireframe v2](https://github.com/user-attachments/assets/2eb4d1a6-dbd2-43b6-a257-e0ffa2a9ee45)

### Changes / Justification

#### v2 - 2026-04-22

**General UI and Layout Changes**
* **Orientation Shift:** Switched from a portrait, mobile-phone layout to a landscape, tablet/desktop-style layout.
* **Persistent Global Header:** Implemented a standardized header across almost all screens featuring: A global `[Back]` arrow; `Supermarket Name` centered which acts as a home button; A `[Settings]` icon on the top right.
* **Removed Login Screen:** This is seperate to the worker wireframe as the same login page is used by all users.

**New Pages Added**
* **Settings:** Accessed via the global header icon. Displays user profile data (`User's name`, `User's ID`), a "Total picks completed" metric, and the `Logout` button.
* **Scan Crates:** Inserted at the beginning of the picking flow. Allows workers to input/scan IDs for up to 6 crates assigned to their current pick.
* **Pick List Finished:** A final wrap-up step added to the end of the picking flow. Prompts the worker to "Put away Crates" with a summary list of locations, and a `Complete Putaway` button.
* **Choose Item:** A new routing screen between the Main Menu and Stock/Wastage modules. Allows the user to explicitly "Enter product id" or use a dropdown to "Select product" before proceeding.

**Feature Flow Refinements**
* Added arrows to properly represent the program flow which is very similar to the picking workflow of standard supermarket chains such as Waitrose.

**Picking Flow Updates**
* **End-to-End Crate Management:** Crate tracking is now shown at the start(**Scan Crates**) and end (**Pick List Finished**) of the workflow.
* **Substitution Handling ("Not on shelf"):** Streamlined the decision flow to either `Defer to end of list` or `Pick substitution`, removing the immediate offsale trigger from this specific view.

**Wastage & Stock Levels Updates**
* **Wastage Form UI:** Replaced the large, chunky reason buttons ("damaged", "out of date") with a standard desktop form featuring a `Waste reason` dropdown menu and a precise text/number input for quantity.
* **Comprehensive Stock View:** Upgraded the Stock Levels screen to display: `Current Stock Level`; `Next delivery: [date] [quantity]`; and a direct input field to `Amend Stock level` on the same screen.

#### v1 – 2026-02-24
* Initial workflow covering picking, substitutions, and stock handling
* Includes edge cases like "item not found" and crate handling

### Version History
<details>
<summary>Click to see v1</summary>

![customer wireframe v1](https://github.com/user-attachments/assets/e6a8ae1c-3f1c-443d-aab0-e9d4bc0bf393)

</details>

---

## Wareouse Manager & Marketing Analyst Wireframe

### Latest Version (v2)
<img width="4364" height="3086" alt="Wireframes manager-1" src="https://github.com/user-attachments/assets/abe6fc56-d947-4311-bb18-ea4ca6c94498" />
<img width="4364" height="3086" alt="Wireframes manager-2" src="https://github.com/user-attachments/assets/02db50d7-acf9-4198-9e57-130c625a9aef" />



### Changes / Justification

#### v1 – 2026-04-20
* Focused on sales dashboard overview
* Includes filtering and export functionality
* Highlights key metrics like total sales and orders per category

### Version History
<details>
<summary>Click to see v1</summary>

![marketing wireframe v1](https://github.com/user-attachments/assets/707f1657-2ae8-4f03-afe3-638dbd9a3b23)