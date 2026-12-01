# Transaction Workflow — Advising Request

## Purpose

This workflow describes how a student's academic advising request is created,
validated, saved, and retrieved in the current prototype. A submitted request
records a preferred appointment time; it does not confirm or schedule an
appointment.

## State Model

```mermaid
stateDiagram-v2
    [*] --> Draft: Student begins the form
    Draft --> Draft: Validation fails; show errors and allow edits
    Draft --> Submitted: Valid request is saved
    Submitted --> Submitted: Student retrieves request
```

`Submitted` is the only persisted transaction status implemented by the
prototype. `Draft` exists only while the student is filling out the browser
form; it is not saved as a transaction. Validation and retrieval are actions,
not persistent states. A validation failure does not create a `Rejected`
transaction.

## State Definitions

| State | Meaning | Entry event | Valid next state(s) |
|---|---|---|---|
| Draft | The student is preparing an editable request in the form. | Student begins entering request details. | Submitted, or remain Draft after correcting validation errors. |
| Submitted | The request passed validation, was saved, and has a confirmation ID. | The API accepts and persists a valid request. | Submitted in the current prototype; retrieval does not change status. |

In the current implementation, `Submitted` is the end of the status lifecycle.
There is no advisor review, approval or rejection, appointment scheduling, or
completion transition.

## Transaction Flow

```mermaid
flowchart TD
    A[Student enters advising details] --> B[Student submits request]
    B --> C{Form and business rules pass?}
    C -- No --> D[Show validation error; do not save a transaction]
    D --> A
    C -- Yes --> E[API assigns confirmation ID and submission time]
    E --> F[Save request with Submitted status]
    F --> G[Return confirmation ID and Submitted status]
    G --> H[Student may retrieve request by confirmation ID]
    H --> I[Return saved status and request details]
```

### Submission rules

The request must include the form's required student and appointment details.
The project validates that:

- The PSID contains exactly seven digits.
- The email is a valid address in the `@cougarnet.uh.edu` domain.
- The requested date is valid and in the future.
- The requested time is between 9:00 AM and 4:45 PM, inclusive.
- The selected advisor supports the selected major.

If validation fails, the student receives an explanatory error and can edit
the form. The request is not persisted and receives no transaction ID.

If validation succeeds, the API generates a unique confirmation ID, records
the submission timestamp, saves the request with status `Submitted`, and
returns the ID and status. The ID identifies the request and remains unchanged
when the request is retrieved.

## Workflow Actions and State Changes

| State before | Action | Condition/result | State after |
|---|---|---|---|
| Draft | Submit request | One or more validation rules fail; show the relevant error and do not save. | Draft |
| Draft | Submit request | All rules pass and the record is saved. | Submitted |
| Submitted | Retrieve by confirmation ID | A matching saved request is found; return its details. | Submitted |

An unknown confirmation ID returns a not-found response and does not change any
transaction state.

## Scope Boundary

The prototype does not check live advisor availability or appointment
conflicts, and it does not provide an advisor-facing review or decision
workflow. Therefore, `Approved`, `Rejected`, `Scheduled`, and `Completed` are
not current request states. In particular, `Submitted` means received and
saved, not approved or confirmed as an appointment.
