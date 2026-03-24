# Meeting Minutes: Group 25

**Date:** 24/03/2026  
**Time:** 7pm  
**Location:** Laidlaw group booth 9  
**Minute Taker:** Ned Stockford

## 1. Meeting Purpose & Agenda
**Purpose:** Talk about individual development progress since the last meeting, address our current pace of progress, and agree on future development.

**Agenda / Issues Covered:**
* Database/backend structure & logic.
* Frontend structure & logic.
* Routing file organisation.
* Current pace of progress.
* Immediate future development.

## 2. Attendance

| Name | Role / Status | Notes |
| :--- | :--- | :--- |
| Ned Stockford | Present | |
| Rafi Kyum | Present | |
| Yixuan Zhuo | Present | |
| Elchin [Last Name] | Absent | **Reason:** Abroad, back home |

## 3. Updates (From Previous Meetings)

| Issue / Task | Responsible Party | Progress to Date |
| :--- | :--- | :--- |
| Frontend Skeleton | Rafi | Completed frontend skeleton. *Next step: Marry up with backend.* |
| Database & Backend Logic | Ned | Completed database definition & interaction, & some core backend logic (offsales + wastage). *Next step: Seed database.* |
| CI Pipeline Setup | Yixuan | Did the basic setup of the GitHub Actions CI Pipeline. *Next step: Implement linter.* |
| User Hashing & SEO Tool | Elchin | Has done some work on hashing and started development on an SEO tool for Marketing Analysts. |

## 4. Decisions Made

| Issue | Decision (What) | Rationale (Why) |
| :--- | :--- | :--- |
| Blocking core e-commerce functionality | **Prioritise User Logon system** | So that we can implement specific user-bound functionality that we want (such as carts & orders). |
| Disconnected codebase | **Prioritise Frontend/Backend interaction** | So actual implementation can go ahead instead of programming isolated features (e.g., creating a DB function that only prints data instead of packaging it for the frontend). |
| Lack of structured development | **Establish a strong roadmap** | So everyone is aware of the states of all project parts, allowing us to take a more organised and structured approach. |
| Slow development | **Ramp up progress rate** | We are currently behind where we would like to be, and not everyone is contributing equally. |
| Messy routing files | **Modularise Backend Routing** | So that it doesn’t turn into a huge mess when more routes get added. |
| Accidental main merges | **Implement merge verification** | To stop accidental main merges, restrict conflicts, and protect working code. |

## 5. Responsibilities Taken

| Decision / Area | Responsible Party | Actions to be Taken | Reporting Timeframe |
| :--- | :--- | :--- | :--- |
| Security | Elchin | Develop user log on system. | TBC (Post-meeting w/ David) |
| Integration & Architecture | Rafi | Marry up frontend/backend, modularise backend routing. Review necessary functions, create GitHub issues for them. Fix old meeting notes. | TBC (Post-meeting w/ David) |
| Database & DevOps | Ned | Setup DB seeding with API & develop key backend functionality (pick lists/carts). Setup branch protection on main. | TBC (Post-meeting w/ David) |
| Feature Implementation | Yixuan | Review GitHub issues after Rafi’s work, and implement some of the functions outlined there. | TBC (Post-meeting w/ David) |

## 6. Unresolved Issues / Details to be Addressed

* **Documentation:** Improve the README file.
* **Requirements Traceability:** Make sure all user research is properly linked up (personas, user stories, job stories) and is genuinely backing the actual functionality we implement. *(Note: Critical for high marks in the UX/UI grading criteria).*
* **DevOps:** Complete linter implementation into GitHub Actions (CI pipeline).
* **Agile Processes:** Review sprints & retrospectives as they have been ignored thus far. *(Note: We must do a retrospective immediately to satisfy the marking).*

## 7. Date of Next Meeting
**Date & Time:** Wednesday 25th March, 12:00 PM  
**Location:** David's Bragg Office  
**Purpose:** Client meeting with David Ofili.