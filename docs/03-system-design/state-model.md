# Transaction State Model
## Academic Advising Request

A state describes a **persistent condition of the transaction**.

It answers:

> **What is true about this request now?**

---

## State Diagram

```mermaid
stateDiagram-v2
    state "Rejected / Failed" as RejectedFailed
    [*] --> Draft: Begin request
    Draft --> Submitted: Valid request saved
    Draft --> RejectedFailed: Business rules fail
```

In this prototype, `Draft` describes the student's unsaved form preparation;
it exists only in the browser and is not a persisted transaction. `Submitted`
is the persisted status for a valid advising request. `Rejected / Failed` is
the outcome when processing finds that the request does not meet the business
rules. A form-validation failure does not change state; the student corrects
the form while it remains in `Draft`.

---

## State Definitions

| State | Meaning | Typical entry event | Valid next state(s) |
|---|---|---|---|
| Draft | Student is preparing or correcting an unsaved advising request in the form. This is not a persisted transaction status. | Student begins the form. | Submitted when the request passes validation and is saved; Rejected / Failed when processing fails the business rules. |
| Submitted | Valid advising request has been saved with a confirmation ID and submission timestamp. | API saves the valid request. | Terminal in the current prototype. |
| Rejected / Failed | The submitted request failed the business rules during processing and was not saved. | Processing rejects the request. | Terminal in the current prototype. |

A successful `Submitted` request is not necessarily an approved or scheduled
appointment.

---

## Important Design Rules

### Confirmation ID is not a state

The confirmation ID identifies a request. It does not change when the request
is retrieved, and it is separate from the request's `Submitted` status.

### Workflow action is not a state

“Student submits the form,” “the API validates the request,” and “student
retrieves the request” are actions. `Submitted` is the persistent condition
that remains true after the valid request is saved.

### Status changes must be controlled

The browser does not choose the official request status. The API sets the
status to `Submitted` after validation and successful persistence. The current
prototype has no endpoint or workflow for changing it to another status.

If future functionality adds advisor review or appointment scheduling, the
server must validate those transitions; the browser must not freely change
official status.

---

