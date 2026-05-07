# Meetings & Retrospectives

This page serves as the central directory for our team's weekly synchronization meetings and Agile sprint retrospectives. 

Keeping detailed records ensures everyone is aligned on responsibilities, decisions, and action items.

## Meeting Notes
- [6th of March](6th-of-March)
- [9th of March](9th-of-March)
- [24th of March](24th-of-March)
- [25th of March (Client meeting)](<25th-of-March-(Client-meeting)>)
- [14th of April](14th-of-April)
- [19th of April](19th-April)
- [28th of April](28th-April)
- [3rd of May](3rd-of-May)
- [5th of May](5th-of-May)
- [7th of May](7th-of-May)

## Sprint Retrospectives
### Sprint 1 Retrospective
**Date:** 14th April 2026  
**Focus:** Database Architecture, Seeding, and Module Allocation

#### 1. What went well?
* **Seeding Strategy:** Successfully moved from seeding via the tempremental Open Food Facts API to a "Golden JSON" approach. We now have 200+ products and 1,000+ historical orders, which is vital for the Marketing/Management metrics.
* **Infrastructure:** The Kotlin Exposed/SQLite foundation is stable, and the project structure is now modularized into Customer, Product, and Warehouse sections.

#### 2. What could be improved?
* **Communication Lag:** Yixuan’s connectivity issues (VPN/WhatsApp/GitHub access from China) & Elchin's lack of contact slowed down the synchronization of the Management & Customer modules.
* **Documentation Gap:** While the database is seeded, some team members weren't clear on the schema relations, leading to some confusion during initial module development.

#### 3. Action Items (Stop, Start, Continue)
* **START:** Using email and ZIP transfers for repository updates to bypass regional firewall issues for remote team members.
* **STOP:** Developing features in isolation without checking the "Function List" compiled by Rafi in today's meeting.
* **CONTINUE:** Using the WhatsApp group for quick updates, while mirroring key decisions in the GitHub Wiki.

---

### Sprint 2 Retrospective
**Date:** 7th May 2026  
**Focus:** Extensions, Final Integration, and Polishing

#### 1. What went well?
* **Extension Completion:** We successfully implemented high-level features, including the "Scan Item -> Scan Crate" workflow for Warehouse Workers and Cold-Chain zone logic.
* **Cross-Browser Testing:** The UI was audited for responsiveness across mobile and tablet views, which is essential for the warehouse tablet requirement in the spec.
* **Security & Accessibility:** Integrated Bcrypt for password & payment hashing and conducted an Axe DevTools audit to meet professional standards.

#### 2. What could be improved?
* **Workload Imbalance:** Due to an unresponsive team member in the final weeks, the remaining team had to take on the Analytics and Management portal tasks to meet the deadline.
* **Last-Minute CSS Conflicts:** Merging the different modules caused several "z-index" and "header-overlap" issues that took longer than expected to debug.

#### 3. Action Items (Stop, Start, Continue)
* **START:** Constructing the poster for the deadline & presentation.
* **STOP:** Adding any new "Management" filters; the current set (Sales per category, Trending items) meets the spec and is stable.
* **CONTINUE:** Maintaining the "Chain of Evidence" in the wiki, as it’s a high-marking criteria for the final submission.
