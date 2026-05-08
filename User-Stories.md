# User Stories

Our system architecture and feature prioritization are driven by user needs. Below are our core user stories, translating our Persona research and Job Stories into actionable development tasks.

### Story Format & Metrics

To ensure Agile compliance and organized sprints, every story is broken down using the following metrics:

- **Traceability:** A direct link back to a specific Persona pain point and Job Story, ensuring we only build features that provide genuine user value.
- **Priority (MoSCoW):** Categorized as _Must Have_, _Should Have_, _Could Have_, or _Won't Have_.
- **Estimation (T-Shirt Sizing):** We estimate the relative complexity and effort of each task using T-shirt sizes to help us manage sprint workloads:
  - **S (Small):** Straightforward logic, low complexity (e.g., simple database inserts or UI tweaks).
  - **M (Medium):** Standard feature requiring standard frontend-to-backend integration.
  - **L (Large):** Complex feature involving multi-table database updates, algorithmic logic, or extensive UI state management.
- **Acceptance Criteria:** The definitive technical checklist required to mark a feature as "Done."

---

## Aiden Tandy (Night-Shift Warehouse Picker)

**US-W-01: Zone-Based Picklist Selection**
As a Warehouse Picker, I want to view and select picklists separated by physical warehouse zones (Ambient, Chilled, Frozen, FRV & Bread), so that I can pick efficiently without breaking cold chain compliance.

- **Traceability:** Maps to Aiden's "Spaghetti Routing" pain point and Job Story **JB-W-01**.
- **Priority:** Must Have
- **Estimation:** Large
- **Acceptance Criteria:**
  - The system generates picklists grouped by `SectionName`.
  - The worker dashboard displays available picklist counts for each specific zone.
  - The worker can successfully claim a picklist for their chosen zone.

**US-W-02: Hard Verification Crate Routing**
As a Warehouse Picker, I want the system to force me to verify a specific crate ID when picking an item, so that I do not accidentally mix up items between the 6 different orders in my trolley.

- **Traceability:** Maps to Aiden's "Vulnerability to User Error" pain point and Job Story **JB-W-02**.
- **Priority:** Must Have
- **Estimation:** Large
- **Acceptance Criteria:**
  - Before picking, the worker must scan/input up to 6 valid crate IDs to bind them to the picklist.
  - Upon picking an item, the UI explicitly directs the worker to a specific crate.
  - The worker must confirm the crate ID matches before the system allows the next item to be picked.

**US-W-03: Frictionless Substitution Flow**
As a Warehouse Picker, I want to easily view and select pre-approved substitutes with reference images when an item is missing, so that I can quickly resolve out-of-stock issues.

- **Traceability:** Maps to Aiden's "Complicated Substitutions" pain point and Job Story **JB-W-03**.
- **Priority:** Should Have
- **Estimation:** Large
- **Acceptance Criteria:**
  - The worker can click a "Not on Shelf" button for a missing item.
  - The system queries the `ProductSubstituteMap` and displays valid substitutes with its relevant information.
  - Selecting a substitute updates the `PickItem` record and original order receipt accurately.

**US-W-04: Live Wastage Logging**
As a Warehouse Picker, I want to quickly log damaged products as wastage and see instructions on how to dispose of them, so that the live stock database is instantly corrected.

- **Traceability:** Maps to Aiden's "Clunky Exception Handling" pain point and Job Story **JB-W-04**.
- **Priority:** Should Have
- **Estimation:** Small
- **Acceptance Criteria:**
  - The worker can access a Wastage form to input the product ID, quantity, and select a `WasteReason` (e.g., "damaged", "expired").
  - The system displays the correct `WasteBags` color (e.g., BLUE) based on the product.
  - The product's `stockLevel` is immediately decremented in the database upon submission.

**US-W-05: Gamified Metrics Dashboard**
As a Warehouse Picker, I want to view my historical pick rate and total completed lists on a settings page, so that I can track my performance against warehouse targets.

- **Traceability:** Maps to Aiden's "Lack of Performance Visibility" pain point and Job Story **JB-W-05**.
- **Priority:** Could Have
- **Estimation:** Small
- **Acceptance Criteria:**
  - The system calculates the worker's average items picked per hour based on previous `timeStart` and `timeEnd` data.
  - The metrics are displayed dynamically on the worker's "Settings" profile page.

**US-W-06: Flagging Offsales**
As a Warehouse Picker, I want to flag missing items as "offsales" during my picking route, so that I can record the missing product on the system and notify management without halting my workflow.

- **Traceability:** Maps to Aiden's "Phantom Stock" pain point and Job Story **JB-W-06**.
- **Priority:** Must Have
- **Estimation:** Small
- **Acceptance Criteria:**
  - The worker can click a "Not on Shelf" button and select the Offsale option.
  - The system creates an `OffsaleLog` database entry with `potential_offsale = true` and `manager_reviewed = false`.
  - The active `PickItem` is marked as complete at its currently picked quantity, and the UI automatically routes the picker to the next item on the list.

**US-W-07: Full List Visibility (Forward Planning)**
As a Warehouse Picker, I want the ability to view all remaining unpicked items on my current picklist, so that I can anticipate upcoming picks and group my actions efficiently.

- **Traceability:** Maps to Aiden's "Tunnel Vision" pain point and Job Story **JB-W-07**.
- **Priority:** Should Have
- **Estimation:** Medium
- **Acceptance Criteria:**
  - The active picking screen includes a prominent "See Full List" button.
  - Clicking the button triggers a query to `getRemainingItems(picklistId)` to fetch all incomplete items.
  - The UI displays a modal or secondary screen listing the remaining products, their required quantities, and their `location` codes.
  - The worker can easily return to the active picking screen without losing their current place.

**US-W-08: Distraction-Free Active Picking Interface**
As a Warehouse Picker, I want the active picking screen to hide the global navigation header and non-essential buttons, so that I am not distracted and can focus solely on picking efficiency.
- **Traceability:** Maps to Aiden's "Vulnerability to User Error" pain point (specifically his note that a minor lapse in concentration leads to mispicks) and Job Story **JB-W-08**.
- **Priority:** Should Have
- **Estimation:** Small
- **Acceptance Criteria:**
  - When a picker begins an active picklist, the global site header is hidden.
  - The screen only displays the current item, quantity, crate destination, and related picking controls.

## Marketing Analyst

**User Story:**

- As a marketing analyst, I want to be able to access key metrics such as the most sold items quickly, so that I can track them daily and use them to analyse trends.

**Acceptance Criteria:**

- Panel enables access to key metrics quickly.
- Panel can visualise metrics in the form of a graph or chart.
- Data could be downloaded as a CSV or an Excel file.

## Version Hist

v2 (4/5/26) - Added in WareHouse Worker User Stories and setup IDs
