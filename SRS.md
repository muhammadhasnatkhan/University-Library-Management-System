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
