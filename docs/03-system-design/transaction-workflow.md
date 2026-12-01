# Transaction Workflow
## Academic Advising Request

Workflow models **actions, decisions, actors, and paths**.

It answers:

> **What happens next?**

---

## Main Workflow

```mermaid
flowchart TD
    A[Student starts advising request] --> B[Enter student and appointment information]
    B --> C[Submit request]
    C --> D{Required information complete and valid?}

    D -- No --> E[Show validation feedback]
    E --> B

    D -- Yes --> F{Business rules pass?}
    F -- No --> E
    F -- Yes --> G[API creates confirmation ID and submission timestamp]

    G --> H{Request saved successfully?}
    H -- No --> I[Show save error; request is not confirmed]
    I --> B
    H -- Yes --> J[Save request with Submitted status]
    J --> K[Show confirmation ID and Submitted status]
    K --> L[Student may retrieve request by confirmation ID]
    L --> M{Matching request found?}
    M -- Yes --> N[Display saved request details and current status]
    M -- No --> O[Show request not found]

    N --> Z[End]
    O --> Z
```

---

## Workflow Explanation

### Student submission

The student enters their name, Cougarnet email, PSID, major, graduation
information, preferred advisor, date and time, meeting format, and appointment
purpose. The student submits the form when ready.

### Input validation

The system checks that required fields are present and that the request values
are usable. Validation includes:

- PSID contains exactly seven digits.
- Email is a valid `@cougarnet.uh.edu` address.
- Requested date is valid and in the future.
- Requested time is between 9:00 AM and 4:45 PM, inclusive.
- Selected advisor supports the student's selected major.

If information is missing or a rule fails, the system shows an explanatory
message and the student can correct the form. A failed submission is not saved
and does not create a transaction ID or a persisted `Failed` transaction.

### Saving the request

After validation passes, the API assigns a unique confirmation ID and
submission timestamp, then saves the request with status `Submitted`. The
system shows the confirmation ID and status only after it confirms the save.
The confirmation ID identifies the request; it does not change when the
request is retrieved.

### Request retrieval

The student may enter the confirmation ID to retrieve the saved request. If a
matching record exists, the system displays its current status and request
details. If no record matches, the system reports that the request was not
found; no transaction state changes.

---

## Exception / Failure Examples

Important paths in this project's workflow include:

- Missing or invalid student or appointment information.
- Advisor does not support the selected major.
- Invalid, past, or out-of-hours appointment preference.
- Request cannot be saved; the system must not show a successful submission.
- Confirmation ID does not match a saved request.

The prototype does not check live advisor availability or appointment
conflicts. It also does not provide an advisor-facing review, approval or
rejection process.

---

## Workflow vs. State Reminder

Examples of workflow actions:

- Student submits an advising request.
- System validates the request.
- API saves the request.
- Student retrieves the request.

The current persisted transaction status is:

- **Submitted** — the valid request was received and saved. This does not mean
  the appointment is approved, confirmed, or scheduled.

Validation feedback and request retrieval are actions or outcomes, not
persistent saved statuses. A failed submission is an outcome and is not saved
as a transaction. The current prototype has no `Under Review`, `Approved`,
`Rejected`, `Scheduled`, or `Completed` saved status.
