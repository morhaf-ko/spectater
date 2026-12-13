## MODIFIED Requirements

### Requirement: Structured agent results

The system SHALL print exactly one JSON object on stdout for each agent command, with a `status` from a fixed set and a `next_step` sentence. Distinct non-success outcomes MUST use distinct documented exit codes.

#### Scenario: Ended review

- **WHEN** wait returns because the reviewer ended the review
- **THEN** stdout holds `status` ended with a next step to stop waiting and not reopen uninvited

#### Scenario: Approved review

- **WHEN** wait returns because the reviewer approved the review
- **THEN** stdout holds `status` approved, exit code 0, and a next step that accepts the artifacts as written without authorizing merge or deployment

#### Scenario: Failed command

- **WHEN** an agent command that prints JSON fails, for example on an invalid option value
- **THEN** stdout holds `status` error, the `error` message and a next step to fix the error and check whether the command already took effect before retrying, with exit code 1
