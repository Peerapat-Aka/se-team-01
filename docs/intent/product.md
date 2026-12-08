# Intent: Lab Equipment Borrowing System for Students and Lab Staff
Author: Panussu and Peerapat-Aka (Team 01), for the customer proxy (lab coordinator and student representatives). Status: confirmed.

## Customer proxy interview
| Question | Customer proxy answer |
|---|---|
| Who uses the system? | Students borrow equipment; lab staff review requests, manage returns, and check overdue items. |
| What is the main bottleneck today? | Students message staff or walk to the lab just to ask whether equipment is available, and paper logs make overdue checks slow. |
| What rules govern borrowing? | A student can borrow available equipment for up to 7 days and needs staff approval before pickup. |
| Are notifications needed? | Yes, send email notifications when a request is approved/rejected and remind students before or after the due date. |
| What personal data must NOT be stored? | No national ID card numbers or phone numbers; only student/staff role and campus email. |

## Problem
Students cannot see real-time lab equipment availability without asking staff in person or by chat, and lab staff track borrow requests and returns manually on paper, causing delays and missed due dates.

## Proposed outcome
Students search available lab equipment and submit borrow requests online, while lab staff approve or reject requests, record equipment returns, and monitor overdue items with automated campus email notifications.

## Affected users and systems
Primary users are Students and Lab Staff (2 roles). Core domain entities are `User`, `Equipment`, and `BorrowRequest` (3 entities). External integration is the campus Email / SMTP notification service.

## Constraints
Maximum borrow duration is 7 days per request. Store only campus email and role (no national ID card numbers or personal phone numbers). Built with Java and Spring Boot on the Rotten Potatoes template.

## Open questions
- Should students be allowed to submit multiple pending requests for the same equipment at once?
- How many days before the due date should the reminder email be sent?
