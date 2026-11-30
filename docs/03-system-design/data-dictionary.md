# Data Dictionary

This dictionary describes the request record written to DynamoDB by
`server/index.js`. Field names match the stored JavaScript object.

| Field | Meaning | Type | Req? | Source | Rule/Constraint | Example |
|-------|---------|------|------|--------|-----------------|---------|
| `transactionId` | Unique confirmation ID for the request; DynamoDB partition key | String (PK) | Yes | System | Generated as a UUID when the request is submitted. | `8a3d8e13-0d8c-4c45-9f7a-7ac1ef11a92d` |
| `status` | Current request status | String | Yes | System | Currently set to `Submitted`; this API does not implement later status changes. | `Submitted` |
| `submittedAt` | Date and time the request was saved | String (ISO 8601 timestamp) | Yes | System | Generated on submission in UTC. | `2026-11-30T16:00:00.000Z` |
| `studentName` | Student's full name | String | Yes | Student input | Required by the form; trimmed before submission. | `Alex Rivera` |
| `studentEmail` | Student's Cougarnet email address | String | Yes | Student input | Required by the form; expected to end in `@cougarnet.uh.edu`. | `arivera@cougarnet.uh.edu` |
| `email` | Student's email address used by backend validation; same value as `studentEmail` | String | Yes | Student input | Must be a valid `@cougarnet.uh.edu` address. | `arivera@cougarnet.uh.edu` |
| `psid` | Student's PSID | String | Yes | Student input | Exactly 7 digits. Stored as text to preserve any leading zero. | `0123456` |
| `studentMajor` | Student's selected major | String | Yes | Student selection | One of `accounting`, `finance`, `management`, `marketing`, `entrepreneurship`, `managementInformationSystems`, or `supplyChainManagement`. Also determines which advisors are valid. | `managementInformationSystems` |
| `graduationTerm` | Student's expected graduation term | String | Yes | Student selection | One of `spring`, `summer`, or `fall`. | `spring` |
| `graduationYear` | Student's expected graduation year | Number | Yes | Student selection | One of 2026, 2027, 2028, 2029, or 2030. | `2027` |
| `advisingDate` | Student's preferred appointment date | String (`YYYY-MM-DD`) | Yes | Student input | Must be a valid date after today. Same value as `date`. | `2027-01-15` |
| `date` | Student's appointment date used by backend validation; same value as `advisingDate` | String (`YYYY-MM-DD`) | Yes | Student input | Must be a valid date after today. | `2027-01-15` |
| `advisingTime` | Student's preferred appointment time | String (`HH:mm`, 24-hour) | Yes | Student input | Must be between `09:00` and `16:45` inclusive; the form offers 15-minute increments. | `14:00` |
| `advisorName` | Identifier for the selected advisor | String | Yes | Student selection | Must be a configured advisor identifier compatible with the selected major (`advisor1` through `advisor11`). | `advisor9` |
| `appointmentType` | How the student prefers to meet | String | Yes | Student selection | One of `virtual` or `in-person`. | `virtual` |
| `appointmentPurpose` | Student's description of what they want to discuss | String | Yes | Student input | Required by the form and trimmed before submission. No maximum length is currently enforced. | `Help planning next semester` |
