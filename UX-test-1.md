# UX Usability Testing: Worker Picking Flow

**Date:** 06/05/2026  
**Focus:** Warehouse Worker Picking Flow & Inventory Exceptions  
**Participants:** 2 Independent Users (Peers not taking Computer Science simulating warehouse staff)  
**Device:** Tablet Emulation (via Chrome DevTools)

## Test Objective

To validate that the core picking workflow and exception handling are intuitive for warehouse staff, directly addressing the "Vulnerability to User Error" (**JB-W-02** / **US-W-02**) and "Phantom Stock" (**JB-W-06** / **US-W-06**) pain points identified in our Warehouse Worker persona. Furthermore, it tests the zone-based selection requirement (**JB-W-01**).

## The Scenario

Users were placed on the Warehouse Worker Dashboard and given the following prompt:

> _"You are a warehouse picker. Please claim an 'Ambient' picklist, enter the Ids for the number of crates asked for (the crate IDs are formatted as such: CRATE-001, CRATE-002, ..., CRATE-006) to bind your trolley, and confirm the pick for the first item. For the second item, pretend it is missing from the physical shelf and report it as an 'offsale'."_

## Observations

### User 1 (Participant A)

- **Navigation & Flow:** The user successfully navigated from the Dashboard to the "Select Picks" screen, selected an Ambient pick, and understood the crate binding requirement without prompting.
- **Task Completion:** Successfully picked the first item and logged the second item as an offsale.
- **Friction Point:** When the user clicked "Not on Shelf," and was taken to the "Not on Shelf" page, The user hesitated because the red "Report Item as Offsale" button looked like a destructive warning. They hovered over it for a few (3-5) seconds before clicking, unsure if it would cancel their entire picking list or otherwise affect the system.

### User 2 (Participant B)

- **Navigation & Flow:** Smooth navigation through the standard picking path. The "Quantity Picked" modal[cite: 6] made perfect sense to them.
- **Task Completion:** Completed all tasks in under 2 minutes.
- **Friction Point:** After logging the offsale, the system automatically routed them to the next item on the list. The user looked confused and asked, _"Did that work? Where did the offsale item go?"_ The lack of a "Success" notification left them unsure if the system actually registered the missing item.

## Actionable Takeaways (Future Work)

_Note: Due to the impending project deadline, UI changes discovered during this late-stage testing have been noted, but likely won't be implemented as we are very time constrained at the moment._

1. **Clarify 'Offsale' Terminology:** User 1's hesitation indicates the button copy feels too destructive. We need to change the button text from "Report Item as Offsale" to "Item Missing - Continue Picklist" to reassure the worker that their route will not be cancelled.
2. **Add Success Feedback:** To address User 2's confusion highlights, we need to implement a 2-second green toast notification (e.g., _"Stock zeroed. Moving to next item."_) when returning to the picking screen after an offsale is logged.
