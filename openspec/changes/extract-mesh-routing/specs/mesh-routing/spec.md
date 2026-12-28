## ADDED Requirements

### Requirement: Match declared requests
The router SHALL accept only one versioned inventory request for the
authenticated caller, permitted operation and current subject revision.

#### Scenario: Scheduled request
- **WHEN** a scheduler sends its declared job with a current revision
- **THEN** the receiver sees the bound command and its correlation

#### Scenario: Substituted path
- **WHEN** a client borrows the scheduler's path or sends stale input
- **THEN** no receiver is invoked

### Requirement: Communicate without transferring authority
The router SHALL translate known outcomes, limit returned evidence
to authorized fields for one subject and leave decision delivery parked.

#### Scenario: Evidence read
- **WHEN** the receiver returns evidence for multiple subjects
- **THEN** only permitted fields for the addressed subject can be returned

#### Scenario: Silence
- **WHEN** the recipient takes no action on a decision packet
- **THEN** the packet remains parked without approval or execution

### Requirement: Bound local redelivery
One instance SHALL reserve a correlation before delivery and prevent
a repeated or conflicting message from invoking the receiver again.

#### Scenario: Lost response
- **WHEN** a receiver fails after accepting a message and the caller retries
- **THEN** the second attempt reports an unresolved delivery without sending again
