# 06 — Business Rules + States

## Rules

- The PSID must be 7 digits.
- The email must be a student email ending in @cougarnet.uh.edu.
- The student's major must match the advisor's college/major.
- The requested date must be after today (the day student fills out request).
- The selected time must be within 15 minutes before college closing.
- The selected time must be during the college’s business hours (9am to 5pm).

## States

- **Draft:** Student is preparing or correcting an unsaved request in the form.
- **Submitted:** A valid request for an available advisor has been saved.
- **Failed:** Processing determined that the request did not meet a business rule, so it was not saved.

Form-validation errors keep the request in `Draft` so the student can correct
it. The loading screen during validation is not a state. Appointment
verification and scheduling are not implemented as a `Completed` state.
