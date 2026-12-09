## ADDED Requirements


### Requirement: Opt-in quota failover preserves retained desktop context
The default-off HTTP bridge setting `quota_failover_retained_context_enabled` MAY move a complete, verified resend after confirmed owner quota exhaustion. Recovery MUST verify the stored prefix and retained output or pending-call manifest, exclude the old owner, and use fenced alias publication. It MUST preserve input, IDs, annotations and ciphertext. File pins, unrecognized context, mismatched anchors and unconfirmed quota MUST prevent replay. A rejected replay MUST preserve the transcript.

#### Scenario: Exhausted owner with complete desktop history
- **GIVEN** opt-in is enabled, the stored prefix and output manifest match, and the owner is rate-limited
- **WHEN** a full resend includes recognized encrypted compaction, reasoning and agent messages
- **THEN** a replacement account receives the complete input without the previous-response anchor
- **AND** the old account and its session headers are excluded from recovery

#### Scenario: Missing history or non-quota owner failure
- **GIVEN** a resend omits prior output, references account-bound files, or the owner is paused or deactivated
- **WHEN** owner selection fails
- **THEN** retained-context quota failover is refused

#### Scenario: Existing default remains strict
- **GIVEN** the setting is disabled
- **WHEN** an encrypted full resend's owner is unavailable
- **THEN** the existing account-neutral proof still governs whether recovery is allowed


### Requirement: Compaction follows a completed recovery alias
A compaction request with a proxy-synthesized turn-state MUST retain its resolved required account while omitting a stale sticky hint only when the exact API-key-scoped durable alias resolves to that account in the reserved account-neutral recovery namespace and records a completed response anchor. The proxy MUST preserve file and previous-response owner consistency checks and MUST NOT fall back to another account or rewrite conversation history.

#### Scenario: Old sticky mapping remains after successful quota handoff
- **GIVEN** a synthetic turn-state alias resolves to a completed recovery bridge on account B
- **AND** its raw sticky row still names account A
- **WHEN** compaction resolves account B without conflicting file or response ownership
- **THEN** compaction runs on B and does not rewrite the raw sticky row

#### Scenario: Recovery is unproven or another ownership source conflicts
- **GIVEN** the alias is missing, is not a recovery bridge, has no completed response, or resolves to a different required owner
- **WHEN** compaction is attempted
- **THEN** existing ownership conflict checks remain effective


### Requirement: Quota recovery handles catalog policy conflicts
After 503 `continuity_owner_policy_conflict`, the HTTP bridge SHALL allow opt-in retained-context quota recovery only with a matching durable full-resend proof, persisted quota exhaustion, no input-file pin, and valid retained context. Replacement selection MUST enforce account eligibility and preserve complete input. Other policy failures MUST remain failures.

#### Scenario: Exhausted owner omitted from the catalog
- **GIVEN** a verified full-history resend and a quota-exhausted durable owner
- **WHEN** admission rejects that owner with 503 `continuity_owner_policy_conflict` and retained-context quota recovery is enabled
- **THEN** the bridge retries the intact history without the old anchor through eligible replacement selection

#### Scenario: Policy rejection without quota evidence
- **GIVEN** a policy-conflict rejection without persisted quota exhaustion
- **WHEN** recovery is evaluated
- **THEN** the bridge preserves the failure and does not switch accounts
