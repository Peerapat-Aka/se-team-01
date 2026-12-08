Tool: Gemini
Date: 2026-12-09
Prompt: docs/ai/backlog-prompt.txt

# Draft Product Backlog — Lab Equipment Borrowing System

## User Stories

### Story 1 · Search and view available lab equipment
- As a Student
- So that I can check whether needed lab gear is free without asking staff
- I want to search and view available lab equipment and quantities
- **Happy path:** Searching "Oscilloscope" shows matching items and available quantity.
- **Sad path:** Searching a non-existent name shows an empty list with "No matching equipment found".

### Story 2 · Submit a lab equipment borrow request
- As a Student
- So that I can reserve lab equipment before coming to the lab
- I want to submit a borrow request with quantity and return date up to 7 days
- **Happy path:** Requesting 1 available item within 7 days creates a `Pending` `BorrowRequest`.
- **Sad path:** Requesting more than available stock or a duration over 7 days blocks submission with a clear validation message.

### Story 3 · Approve or reject pending borrow requests
- As a Lab Staff
- So that I can control equipment allocation fairly before pickup
- I want to approve or reject pending borrow requests
- **Happy path:** Approving reduces available stock by the requested quantity and sets status to `Approved`.
- **Sad path:** Trying to approve when available stock is 0 or rejecting without a reason blocks the action and keeps the request `Pending`.

### Story 4 · Record equipment return and condition check
- As a Lab Staff
- So that returned equipment becomes available for other students immediately
- I want to record when borrowed equipment is returned and note its condition
- **Happy path:** Marking an `Approved` request as returned updates status to `Returned` and restores available quantity.
- **Sad path:** Attempting to return an already-returned or unapproved request is rejected without changing stock.

### Story 5 · Receive email notifications for approval and due reminders
- As a Student
- So that I know when to pick up equipment and never miss a return deadline
- I want to receive campus email notifications on approval, rejection, and due reminders
- **Happy path:** Approval or rejection sends an email via campus SMTP to the student's campus email.
- **Sad path:** If the SMTP service fails, the request status update still succeeds and the failed delivery is logged for retry.

### Story 6 · View overdue equipment list and send reminder
- As a Lab Staff
- So that late returns are followed up quickly without checking paper logs
- I want to view overdue borrow requests and trigger reminder emails
- **Happy path:** Overdue items past their return date appear in the overdue list and send a reminder email when triggered.
- **Sad path:** When no items are overdue, the list shows "No overdue items" and disables bulk reminder sending.

### Story 7 · Scan equipment QR code via mobile app *(Not asked in intent)*
- As a Student
- So that I can borrow items directly at the lab shelf
- I want to scan a QR code on the equipment using a mobile app
- **Happy path:** Scanning a valid QR code opens the borrow form for that item.
- **Sad path:** Scanning an unrecognized code shows an invalid-tag alert.

### Story 8 · Calculate and pay late return fines online *(Not asked in intent)*
- As a Lab Staff
- So that students pay late penalties automatically
- I want to charge daily late fees through an online payment gateway
- **Happy path:** Overdue returns calculate a fee and generate a payment link.
- **Sad path:** Failed payment keeps the fine unpaid.

## Assumptions & Areas of Concern
- Assumed 1 day before the due date for reminder emails (needs customer proxy confirmation from Open Question #2).
- Assumed duplicate pending requests for the same equipment by the same student are prevented (needs confirmation from Open Question #1).
- Assumed Story 6 covers both viewing overdue items and sending reminders (5 story points — may need splitting later in week 5).
