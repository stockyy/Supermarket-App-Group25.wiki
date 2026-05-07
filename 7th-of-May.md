# Meeting Minutes: Group 25

**Date:** 07/05/2026  
**Time:** 10:30 AM  
**Location:** Bragg 2.03
**Minute Taker:** Ned Stockford  

---

## 1. Meeting Purpose & Agenda
**Purpose:** Final meeting to address remaining technical fixes, documentation requirements, and prepare for the final presentation.

**Agenda / Issues Covered:**
* Refining the customer landing page and navigation flow.
* Guest cart functionality and login barriers.
* Secure data handling (Payment and Address management).
* Finalizing testing (Accessibility, Responsiveness, and Usability).
* Wiki restructuring and README enhancements.
* Presentation and Poster strategy.

---

## 2. Attendance

| Name | Role / Status | Notes |
| :--- | :--- | :--- |
| Ned Stockford | Present | Minute Taker |
| Yixuan Zhuo | Present | |
| Rafi Kyum | Absent | |
| Elchin | Absent | |

---

## 3. Updates (From Previous Meetings)
* **Core Systems:** Majority of functionality is complete; focus has shifted to "Polish and Proof" to ensure high marks in UX/UI and Documentation categories.
* **Database:** Seeding and schema are stable; final tweaks required for payment/address multi-binding.

---

## 4. Decisions Made

| Issue | Decision (What) | Rationale (Why) |
| :--- | :--- | :--- |
| **Default Route** | **Customer Landing Page** | Replaces the current dev-page as the initial entry point to improve professional presentation. |
| **Guest Policy** | **Browsing allowed; Cart requires account** | If guest checkout isn't fully implemented, we will provide a popup informing users that an account is needed to save baskets. |
| **Data Security** | **Bcrypt for Card Info** | Card numbers and CVVs will be hashed to meet security testing requirements outlined in the spec. |
| **Documentation** | **Unified Design/Planning** | Combined database and class diagrams to show how the system flows together. |
| **Presentation** | **Pre-Logged In State** | To save time and focus on features/personas rather than login mechanics during the pitch. |

---

## 5. Responsibilities Taken

| Area / Module | Responsible Party | Actions to be Taken |
| :--- | :--- | :--- |
| **Programming** | Yixuan | Update default landing page; add back buttons to login; implement secure payment hashing; fix manager DB wipe refresh. |
| **Documentation** | Yixuan | Create "Manager Side" usage guide with screenshots for the README. |
| **Testing & UX Docs** | Rafi | Update all non-worker personas and job stories; perform Accessibility testing using Axe Dev Tools (with screenshots). |
| **Customer Guide** | Rafi | Draft the customer-facing website guide including screenshots. |
| **Wiki Refactoring** | Ned | Reorganize wiki based on client feedback; combine diagrams; move Accessibility/Responsiveness under UX heading. |
| **Responsiveness** | Ned | Complete responsiveness testing for the full site; add evidence screenshots to wiki and README. |
| **Extension Features** | Ned | Add extension feature details to wiki; draft "Unique Selling Points" section based on project spec. |

---

## 6. Unresolved Issues / Details to be Addressed
* **Poster Design:** Scheduled to begin tomorrow. We will repurpose content from the README and Wiki to ensure consistency between the technical documentation and the visual pitch.
* **Design & Planning:** Finalize the document explaining the "Chain of Evidence" (how everything flows from personas to features).

---

## 7. Date of Next Meeting
**Date & Time:** 8/5/26
**Location:** In person 
**Purpose:** Poster creation.