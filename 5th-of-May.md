# Meeting Minutes: Group 25

**Date:** 05/05/2026  
**Time:** 11am
**Location:** Online (Teams)  
**Minute Taker:** Ned Stockford

---

## 1. Meeting Purpose & Agenda

**Purpose:** Pre-presentation meeting to outline expectations for the final pitch, poster design, and comprehensive testing, alongside addressing critical system adjustments required before submission.

**Agenda / Issues Covered:**

- Final Presentation formatting, speaking expectations, and booking.
- Poster design requirements (A3, visual-heavy, method flow).
- Testing requirements (5 distinct types required for full marks).
- Required UI and functional tweaks (Guest checkout, unified staff management, removing `db-admin`, removing potential offsales).
- Final task allocation for the last stretch of the project.

---

## 2. Attendance

| Name          | Role / Status | Notes                                   |
| :------------ | :------------ | :-------------------------------------- |
| Ned Stockford | Present       | Minute Taker.                           |
| Rafi Kyum     | Present       |                                         |
| Yixuan Zhuo   | Present       |                                         |
| Elchin        | Absent        | **Reason:** Not responding to messages" |

---

## 3. Updates (From Previous Meetings)

| Issue / Task       | Responsible Party | Progress to Date                                                                                                                 |
| :----------------- | :---------------- | :------------------------------------------------------------------------------------------------------------------------------- |
| Core Functionality | Team              | **Completed:** Majority of core systems functional. Focus is now strictly on testing, documentation flow, and presentation prep. |

---

## 4. Decisions Made

| Issue                     | Decision (What)                              | Rationale (Why)                                                                                                                                                                                                                                    |
| :------------------------ | :------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Presentation Strategy** | **Pitch features, not code.**                | The presentation must showcase the value of the system. Start with personas -> job stories -> features. **Everyone must speak and be familiar with the whole system.**                                                                             |
| **Poster Design**         | **Visual-heavy, A3 format.**                 | Must clearly communicate the system's value without being text-heavy. Needs background, our method pipeline (persona -> wireframe), features, conclusion, and next steps.                                                                          |
| **Testing Strategy**      | **Implement 5 specific testing types.**      | To get full marks, we must explicitly demonstrate Security, Code, Accessibility, Usability (3-5 user interviews), and Responsiveness testing.                                                                                                      |
| **Guest Access**          | **Allow Guest Browsing & Checkout**          | Customers must be able to view items and checkout without an account to remove friction. Back buttons must also be added to login pages.                                                                                                           |
| **System Cleanup**        | **Remove `db-admin` & "Potential Offsales"** | The `db-admin` page will be deleted. Its features (wipe/reseed DB, view/delete accounts) will be moved to the main manager interface. "Potential Offsales" logic is being scrapped; products are either offsale or not (no manager review needed). |
| **Staff Management**      | **Consolidate to a single Staff Page**       | Combine staff creation, list viewing (seeing details of all workers), role editing, and account deletion into one consistent manager page.                                                                                                         |

---

## 5. Responsibilities Taken

| Area / Module                    | Responsible Party | Actions to be Taken                                                                                                                        |
| :------------------------------- | :---------------- | :----------------------------------------------------------------------------------------------------------------------------------------- |
| **Frontend/Backend Bridging**    | Yixuan            | **Priority 1:** Finish linking up customer frontend and backend.                                                                           |
| **Manager Features**             | Yixuan            | **Priority 2:** Build proper worker account creation screen and the ability to view/delete worker accounts. Then assist with docs/testing. |
| **UX & UI Polish**               | Rafi              | Fix formatting and maintain consistent styling across the app.                                                                             |
| **Chain of Evidence Docs**       | Rafi              | Fix the documentation flow showing evidence translating into wireframes and then into features.                                            |
| **Accessibility Testing**        | Rafi              | Conduct and document accessibility testing using Axe dev tools.                                                                            |
| **Backend/Logic Cleanup**        | Ned               | Remove the logic for "potential offsales" existing on the backend.                                                                         |
| **Security & Usability Testing** | Ned               | Conduct security testing (passwords, DB protection) and usability testing specifically for the picker side of the app.                     |
| **Deployment Docs**              | Ned               | Improve the README to include clear project setup instructions for VSCode & Codespaces.                                                    |

---

## 6. Unresolved Issues / Details to be Addressed

- **Elchin's Integration:** We must ensure Elchin is fully brought up to speed on the entire system prior to the presentation so he can confidently answer questions.
- **Live Metrics:** Need to ensure the gradient on the manager progress bar has a distinct meaning, and all dashboard metrics (e.g., total revenue) update accurately and live.

---

## 7. Date of Next Meeting

**Date & Time:** Thursday, 7th May, 10:00 AM - 10:30 AM  
**Location:** Bragg Building (David's Clinic)  
**Purpose:** Final client feedback session and troubleshooting before the deadline.
