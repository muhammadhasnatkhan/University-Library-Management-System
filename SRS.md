# Part A: Stakeholder Analysis, User Stories & AI Review

## 1. Stakeholder Identification & Needs Table

| Stakeholder | Role / Involvement | Primary Needs & Expectations |
| :--- | :--- | :--- |
| **Student** | Primary end-user who searches, borrows, renews, and reserves books. | Fast catalog search by title/author/ISBN, real-time copy availability, online reservations, borrowing history, and timely due-date/overdue alerts. |
| **Faculty Member** | Academic staff with extended borrowing limits and reference needs. | Higher borrowing quotas, longer loan periods, priority holds on academic titles, and easy access to course-related reference availability. |
| **Librarian** | Front-desk operator managing daily circulation and catalog records. | Quick barcode/ID-based check-out and check-in, effortless book catalog updates (add/edit/retire), fine calculation, and reservation queue handling. |
| **Library Administrator** | System manager overseeing policies, user roles, and reporting. | Configurable loan rules (quotas, loan days, fine rates), role-based access control, overdue/inventory analytics reports, and system audit logs. |
| **University IT Support** | Technical staff maintaining server uptime, backups, and university SSO. | Reliable web deployment, integration with existing university student/faculty ID databases, automated backups, and clear error logging. |

---

## 2. User Stories & Measurable Acceptance Criteria

| Story ID | User Story | Measurable Acceptance Criteria | Linked Req(s) |
| :--- | :--- | :--- | :--- |
| **US-01** | **As a** Student, **I want** to search the book catalog by title, author, subject, or ISBN, **so that** I can quickly see if a book is available before visiting the library. | • Search returns matching results within **2 seconds**.<br>• Each result clearly displays Title, Author, ISBN, Shelf Location, and status (*Available*, *Checked Out*, or *Reserved*).<br>• Partial keyword matches return relevant results without case sensitivity. | FR-01, NFR-01 |
| **US-02** | **As a** Librarian, **I want** to record a book issue using a member's university ID and book ISBN/barcode, **so that** check-outs are fast and accurate. | • System validates active membership, zero unpaid fines above threshold, and remaining borrowing quota before issuing.<br>• Due date is automatically calculated based on member type (e.g., 14 days for students, 30 days for faculty).<br>• Book copy status updates from *Available* to *Checked Out* immediately upon confirmation. | FR-02, FR-03 |
| **US-03** | **As a** Librarian, **I want** to process book returns and automatically calculate overdue fines, **so that** inventory updates immediately and late fees are consistent. | • Scanning/entering a returned book updates its status to *Available* (or *On Hold* if reserved) within **1 second**.<br>• If return date exceeds due date, fine is automatically calculated at the configured daily rate (e.g., PKR 20/day).<br>• A digital receipt/confirmation log is generated for the transaction. | FR-04, FR-05 |
| **US-04** | **As a** Student, **I want** to place a reservation on a currently checked-out book, **so that** I am next in line when it is returned. | • Reservation button is active only when all copies of a title are *Checked Out*.<br>• System places the user in a FIFO (First-In, First-Out) queue and displays their queue position.<br>• When returned, the book is held for **48 hours** and the user receives an automated notification. | FR-06, FR-08 |
| **US-05** | **As a** Student or Faculty Member, **I want** to renew a borrowed book online once if no one else has reserved it, **so that** I avoid unnecessary trips and late fees. | • Renewal succeeds only if the book is not overdue and has **0 active reservations**.<br>• Renewal extends the due date by one standard loan period and disables further renewals on that loan. | FR-07 |
| **US-06** | **As a** Member (Student/Faculty), **I want** to receive automated email/SMS notifications before my due date and when a book is overdue, **so that** I return books on time. | • Reminder alert is sent **2 days prior** to the due date.<br>• Overdue alert is triggered within **1 hour** after passing the due date, displaying accrued fine details. | FR-08 |
| **US-07** | **As a** Librarian, **I want** to add, update, or retire books in the catalog, **so that** the library inventory stays accurate. | • System prevents duplicate ISBN entries unless adding additional physical copy IDs.<br>• Retired/lost copies are marked *Inactive* and hidden from active student borrowing while preserving historical logs. | FR-09 |
| **US-08** | **As a** Library Administrator, **I want** to configure borrowing rules and generate monthly overdue and circulation reports, **so that** I can enforce policies and plan book acquisitions. | • Admin can modify loan duration, max book limits, and daily fine rates without code changes.<br>• System exports filtered circulation and overdue reports in **CSV and PDF** formats within **5 seconds**. | FR-10, FR-11 |

---

## 3. AI-Assisted Requirements Review Log

| # | Issue Type | AI Review Suggestion | Decision | Justification |
| :--- | :--- | :--- | :--- | :--- |
| **1** | **Ambiguity** | *"The system should search books quickly"* is untestable. Replace with a measurable threshold: *"Search queries shall return results in under 2 seconds for a catalog of up to 100,000 records."* | **Accepted** | Quantifiable response times make NFR-01 objectively verifiable during QA testing. |
| **2** | **Conflict** | Allowing unlimited online renewals (early draft) conflicts with the reservation queue system, as a borrower could indefinitely block a reserved book. Restrict renewals to 1 time and block renewal if a reservation exists. | **Accepted** | Prevents starvation of waiting members and ensures fair circulation across the university. |
| **3** | **Omission** | No rule defines what happens if a reserved book is not picked up by the member after return. Add a **48-hour hold expiration** rule that automatically passes the hold to the next person in queue. | **Accepted** | Without an expiration window, returned books would sit idle indefinitely on the hold shelf. |
| **4** | **Omission** | Missing edge case for lost or damaged books. Add a workflow for Librarians to mark a copy as *Lost/Damaged* and assess replacement charges. | **Accepted** | Essential for real-world inventory reconciliation and closing stuck borrowing records. |
| **5** | **Scope Creep / Over-engineering** | Suggestion to add an AI-powered book recommendation chatbot and biometric fingerprint scanners at library gates. | **Rejected** | Exceeds core assignment scope and hardware budget; standard university ID/barcode lookup fulfills current operational needs cleanly. |
Wait # Part B: Software Requirements Specification (SRS)
**Project:** University Library Management System (LMS)  
**Version:** 1.0 (Draft)  
*Note: Structured using IEEE 830 / ISO/IEC/IEEE 29148 principles as educational guidance.*

---

## 1. Introduction, Purpose, Scope, and Definitions

| Section / Item | Details |
| :--- | :--- |
| **1.1 Purpose** | Define functional and non-functional requirements for the University Library Management System (LMS) to guide system modeling, UI prototyping, development, and QA testing. |
| **1.2 Scope** | Web-based system replacing manual/legacy records to manage book catalogs, physical copies, member accounts, check-outs, returns, renewals, reservations, overdue fines, notifications, and reporting. |
| **1.3 LMS** | Library Management System — the target software application. |
| **1.4 ISBN** | International Standard Book Number — unique identifier (10- or 13-digit) for a book title/edition. |
| **1.5 Copy ID** | Unique barcode or accession ID assigned to each individual physical copy of a book. |
| **1.6 FIFO** | First-In, First-Out — queue ordering where the earliest reservation gets first priority when a book is returned. |
| **1.7 RBAC** | Role-Based Access Control — restricting features/actions based on assigned user roles. |
| **1.8 SSO** | Single Sign-On — authenticating users via existing university credentials/directory. |

---

## 2. Overall System Description and Stakeholder Characteristics

| Stakeholder / Aspect | Role & Characteristics | System Interaction & Needs |
| :--- | :--- | :--- |
| **Product Perspective** | Client-server web application accessible via desktop and mobile browsers, integrated with university member records and email/SMS notification services. | Centralizes circulation, catalog inventory, fine tracking, and reporting in one system. |
| **Student** | End-user with moderate-to-high digital literacy; searches on mobile/laptop and borrows within standard student limits. | Fast catalog search, real-time availability, online reservations/renewals, borrowing history, and due/overdue alerts. |
| **Faculty Member** | Academic staff needing higher borrowing limits, longer loan durations, and priority course/reference access. | Extended loan quotas/periods, hold queue visibility, and timely notifications. |
| **Librarian** | Front-desk operator requiring fast, barcode/keyboard-friendly workflows for daily circulation and catalog updates. | Rapid check-out/check-in, fine calculation, reservation hold handling, and adding/updating/retiring books. |
| **Library Administrator** | System manager overseeing rules, access control, and institutional reporting. | Configurable loan/fine policies, role permissions, circulation/overdue reports, and audit logs. |
| **University IT Support** | Technical maintainer of hosting, backups, security, and directory integration. | Reliable uptime, automated backups, HTTPS/RBAC security, and clear error/audit logs. |

---

## 3. Functional Requirements

| Req ID | Requirement Title | Specification ("The system shall...") | Priority |
| :--- | :--- | :--- | :--- |
| **FR-01** | Catalog Search & Filtering | The system shall allow users to search books by title, author, ISBN, subject, or year and filter results by availability status. | Must Have |
| **FR-02** | Member Registration & Verification | The system shall allow Librarians to register and update member profiles linked to a unique University ID with role-based borrowing limits. | Must Have |
| **FR-03** | Book Check-Out | The system shall allow Librarians to issue an available Copy ID to an active member after verifying borrowing quota and overdue/fine eligibility. | Must Have |
| **FR-04** | Book Check-In | The system shall allow Librarians to process returned books by Copy ID, updating status to *Available* or *Reserved* (if a hold queue exists). | Must Have |
| **FR-05** | Automated Fine Calculation | The system shall calculate overdue fines automatically as `(Return Date - Due Date) × Daily Fine Rate` for late returns. | Must Have |
| **FR-06** | Book Reservation Queue | The system shall allow members to reserve titles with zero available copies using a FIFO queue and hold returned items for 48 hours. | Should Have |
| **FR-07** | Online Loan Renewal | The system shall allow members to renew a loan once online if the item is not overdue and has no active reservations. | Should Have |
| **FR-08** | Automated Notifications | The system shall send automated notifications 48 hours before due date, upon becoming overdue, and when a reserved copy is ready for pickup. | Should Have |
| **FR-09** | Catalog & Inventory CRUD | The system shall allow Librarians to add titles, register multiple Copy IDs per ISBN, update records, and mark lost/damaged copies as *Inactive*. | Must Have |
| **FR-10** | Policy Configuration | The system shall allow Administrators to configure loan duration, max borrowing quota, hold window, and daily fine rates. | Could Have |
| **FR-11** | Circulation & Overdue Reporting | The system shall generate exportable (CSV/PDF) reports for overdue books, fine totals, active loans, and circulation trends. | Could Have |
| **FR-12** | Audit Logging | The system shall record immutable logs with user ID and timestamp for circulation actions, catalog retirements, and policy changes. | Should Have |

---

## 4. Non-Functional Requirements

| Req ID | Category | Measurable Specification | Priority |
| :--- | :--- | :--- | :--- |
| **NFR-01** | Performance | Search queries and check-out/check-in transactions shall complete in **under 2 seconds** for up to 200 concurrent users and 100,000 book records. | Must Have |
| **NFR-02** | Security | The system shall enforce RBAC per role, hash passwords with strong algorithms (bcrypt/Argon2), and encrypt traffic with HTTPS (TLS 1.2+). | Must Have |
| **NFR-03** | Availability & Reliability | The system shall maintain **99.5% uptime** during library hours (8:00 AM – 8:00 PM) with automated daily backups and a 24-hour RPO. | Should Have |
| **NFR-04** | Usability | Librarians shall complete a standard check-out or return in **3 or fewer clicks/scans**, and the portal shall be responsive on desktop and mobile. | Should Have |
| **NFR-05** | Maintainability | Borrowing quotas, loan periods, and fine rates shall be stored in configuration/database settings rather than hardcoded application logic. | Could Have |

---

## 5. External Interface Requirements

| Interface Type | Interface Name | Description & Expected Behavior |
| :--- | :--- | :--- |
| **User Interface (UI)** | Member Web Portal | Mobile-responsive web pages for searching books, checking due dates/fines, reserving titles, and renewing loans. |
| **User Interface (UI)** | Librarian Desk UI | Keyboard- and barcode-friendly interface for fast check-out, check-in, fine settlement, and catalog updates. |
| **Hardware Interface** | Barcode Scanners | Standard USB/wireless 1D/2D barcode scanners reading book Copy IDs and member ID cards with auto-enter input. |
| **Software / API Interface** | University Directory / SSO | Read-only integration/lookup to verify student/faculty IDs, enrollment/employment status, and contact details. |
| **Software / API Interface** | Email / Notification Service | SMTP/API gateway to send due-date reminders, overdue notices, and reservation pickup alerts. |

---

## 6. System Constraints, Assumptions, and Dependencies

| Type | ID | Statement |
| :--- | :--- | :--- |
| **Assumption** | ASM-01 | Every physical book copy is labeled with a unique barcode/Copy ID before going live in the system. |
| **Assumption** | ASM-02 | Students and faculty have active university email addresses capable of receiving automated notifications. |
| **Assumption** | ASM-03 | Library workstations have reliable internet/intranet access and modern web browsers (Chrome, Edge, Firefox). |
| **Constraint** | CON-01 | Budget and hardware constraint: must run on existing PCs and standard USB barcode scanners without requiring RFID gates. |
| **Dependency** | DEP-01 | Member verification and role status depend on availability of the university's student/faculty identity data source. |

---

## 7. Acceptance Criteria and Requirement Priorities

| Priority Tier | Included Requirements | Summary of Acceptance Criteria |
| :--- | :--- | :--- |
| **Must Have (MVP)** | FR-01, FR-02, FR-03, FR-04, FR-05, FR-09, NFR-01, NFR-02 | Search returns accurate availability < 2s; role quotas enforced; check-out/check-in update copy status immediately; overdue fine = days late × daily rate; duplicate ISBN adds copy ID; RBAC & HTTPS active. |
| **Should Have** | FR-06, FR-07, FR-08, FR-12, NFR-03, NFR-04 | FIFO reservation queue holds returned books 48h; 1 online renewal allowed when unreserved & not overdue; alerts sent at T-48h/overdue/hold-ready; audit logs saved; ≥ 99.5% uptime; ≤ 3 clicks/scans per loan action. |
| **Could Have** | FR-10, FR-11, NFR-05 | Admins update loan/fine rules without code edits; CSV/PDF reports export < 5s; policy parameters remain configurable in data/config tables. |

---

## 8. Requirements Traceability Matrix (RTM)

| Req ID | Requirement Summary | Linked User Story | Acceptance Criteria / Test Verification | Priority |
| :--- | :--- | :--- | :--- | :--- |
| **FR-01** | Catalog Search & Filtering | US-01 | Search by title/author/ISBN/filter shows accurate status (*Available*, *Checked Out*, *Reserved*) in < 2s. | Must Have |
| **FR-02** | Member Registration & Verification | US-02 | Registering Student vs. Faculty assigns distinct borrowing quotas and validates active ID. | Must Have |
| **FR-03** | Book Check-Out | US-02 | Issuing updates copy status to *Checked Out* and sets due date; blocks if quota exceeded or ineligible. | Must Have |
| **FR-04** | Book Check-In | US-03 | Returning updates copy status to *Available* (or *Reserved* if queued) within 1s. | Must Have |
| **FR-05** | Automated Fine Calculation | US-03 | Returning a book past due date calculates exact fine (`overdue days × daily rate`). | Must Have |
| **FR-06** | Book Reservation Queue | US-04 | Reserving an unavailable title adds member to FIFO queue and holds item for 48 hours on return. | Should Have |
| **FR-07** | Online Loan Renewal | US-05 | Renewal extends due date once when not overdue and no reservation exists; blocked otherwise. | Should Have |
| **FR-08** | Automated Notifications | US-04, US-06 | Notifications trigger 48h before due date, upon overdue status, and when a hold becomes ready. | Should Have |
| **FR-09** | Catalog & Inventory CRUD | US-07 | Adding duplicate ISBN creates a new Copy ID; retiring/marking lost hides copy from new loans. | Must Have |
| **FR-10** | Policy Configuration | US-08 | Admin changes to loan days, quotas, hold hours, or fine rates take effect for new transactions. | Could Have |
| **FR-11** | Circulation & Overdue Reporting | US-08 | Overdue and circulation reports export cleanly to CSV and PDF in < 5s. | Could Have |
| **FR-12** | Audit Logging | US-07, US-08 | Circulation, catalog retirement, and policy updates create timestamped audit records. | Should Have |
