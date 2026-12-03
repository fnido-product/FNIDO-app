# FN-K2-DEL-001 — Ten-table deletion impact matrix (review proposal)

**Date:** 2026-12-04  
**Repository:** `allpasssy/FNIDO-app`  
**PR:** #7 — Draft only  
**Status:** review proposal; not an approved retention/deletion policy; not executable

## 1. Purpose and evidence boundary

This document turns the deletion sections and table definitions in the recovered `FN-SQL-001 V1.1` handoff into a field-level impact inventory. The handoff itself says it is awaiting review and leader approval and is unexecuted/untested. The original `FN-DATA-001 V1.1` data dictionary remains unrecovered in this review pass. Accordingly:

- **SQL_DERIVED** means the field/table is present in the recovered SQL handoff, not independently verified against the missing original data dictionary.
- **HANDOFF_POLICY** means the handoff explicitly proposes clearing or retaining the field.
- **REVIEW_PROPOSAL** means this document identifies a safety requirement or candidate handling that still needs product approval.
- **UNRESOLVED** means the handoff does not adequately define the behavior.
- This is an inventory and review aid, not SQL, migration code, or authorization to change application behavior.

## 2. Deletion operations must be treated separately

| Operation | Scope | Key risk |
|---|---|---|
| Delete one memory | One memory plus its revisions, evidence, references, and generated/logged copies | Leaving a recoverable copy in snapshots, evidence, logs, exports, or backups |
| Delete one decision | One decision plus outcomes, evidence, links, and logged copies | Erasing sources still used by other records; leaving decision text in logs |
| Delete one source | One source record and all references to it | Deleting a shared source still used by other memories/decisions |
| Delete account | All user-owned content and identifiers across all ten tables and external copies | Partial deletion, cross-user collateral damage, or recoverability from backups/caches/exports |

A single generic “delete row” operation is not sufficient. The exact scope, retention period, exceptions, and completion evidence must be defined for each operation.

## 3. Field-level impact matrix

### Table 1 — users

| Field | One memory | One decision | One source | Account deletion | Evidence / unresolved |
|---|---|---|---|---|---|
| user_id | Retain as owner key for surviving account | Same | Same | Remove or irreversibly pseudonymize only after all dependent rows are handled | REVIEW_PROPOSAL; identity-key treatment must be decided |
| email | No change | No change | No change | Clear/delete; uniqueness and account-recovery implications must be handled | HANDOFF_POLICY does not explicitly clear email; UNRESOLVED |
| password_hash | No change | No change | No change | Destroy | REVIEW_PROPOSAL; credential material must not remain usable |
| display_name | No change | No change | No change | Clear/delete | REVIEW_PROPOSAL |
| account_status | No change | No change | No change | Handoff sets to 'deleted' | HANDOFF_POLICY |
| created_at | No change | No change | No change | Retain only if justified as non-content audit metadata | REVIEW_PROPOSAL |
| updated_at | No change | No change | No change | Set to deletion event time if account tombstone retained | HANDOFF_POLICY implies update |
| deleted_at | No change | No change | No change | Set to deletion event time | HANDOFF_POLICY |

### Table 2 — sources

| Field | One memory | One decision | One source | Account deletion | Evidence / unresolved |
|---|---|---|---|---|---|
| source_id | Keep if source is shared; otherwise candidate orphan cleanup after reference scan | Same | Target identifier retained only as non-content tombstone or removed | Remove/pseudonymize after dependent cleanup | REVIEW_PROPOSAL |
| user_id | No change | No change | Verify owner; prevent cross-user deletion | Remove with account or retain pseudonymous audit owner | REVIEW_PROPOSAL |
| source_type | No change | No change | Clear if source content is being destroyed | Clear/delete | REVIEW_PROPOSAL; may reveal context |
| source_name | No change unless source itself is deleted | Same | Clear | Clear | REVIEW_PROPOSAL |
| source_reference | No change unless source itself is deleted | Same | Clear; may contain URL/path/account identifiers | Clear | REVIEW_PROPOSAL |
| source_excerpt | No change unless source itself is deleted | Same | Clear | Handoff clears | HANDOFF_POLICY for account deletion |
| author_type | No change | No change | Retain only if non-identifying and justified | Clear or retain only as approved aggregate metadata | UNRESOLVED |
| captured_at | No change | No change | Retain only if required for audit and non-identifying | Clear or minimize | UNRESOLVED |
| recorded_at | No change | No change | Retain as structural audit timestamp only if approved | Retain only under approved retention policy | REVIEW_PROPOSAL |
| verification_status | No change | No change | Retain only as non-content tombstone metadata | Clear/delete or approved aggregate | UNRESOLVED |
| notes | No change unless source itself is deleted | Same | Clear | Handoff clears | HANDOFF_POLICY for account deletion |

### Table 3 — memories

| Field | One memory | One decision | One source | Account deletion | Evidence / unresolved |
|---|---|---|---|---|---|
| memory_id | Retain only as non-content tombstone if audit requires; otherwise remove | No change | No change | Remove or pseudonymize after dependents are handled | HANDOFF_POLICY retains ID; REVIEW_PROPOSAL |
| user_id | Retain for surviving account | No change | No change | Remove/pseudonymize after dependent cleanup | REVIEW_PROPOSAL |
| title | Clear | No change | No change | Handoff clears | HANDOFF_POLICY |
| content | Clear | No change | No change | Handoff clears | HANDOFF_POLICY |
| category | Handoff single-memory template does not clear; assess whether identifying/content-bearing | No change | No change | Handoff account template does not clear | UNRESOLVED; likely clear if user-derived |
| tags_json | Clear | No change | No change | Handoff clears | HANDOFF_POLICY |
| memory_type | Retain only if non-content audit metadata is approved; otherwise clear | No change | No change | Handoff does not clear | UNRESOLVED |
| status | Set to 'deleted' | No change | No change | Handoff sets to 'deleted' | HANDOFF_POLICY |
| confidence | Retain only if approved non-content metadata; otherwise clear | No change | No change | Handoff does not clear | UNRESOLVED |
| valid_from | Review for personal timeline data; clear unless justified | No change | No change | Handoff does not clear | UNRESOLVED |
| valid_until | Same | No change | No change | Handoff does not clear | UNRESOLVED |
| source_id | Detach from deleted memory; do not delete shared source | No change | Set NULL / detach all references | Clear/detach | REVIEW_PROPOSAL; current handoff FK is SET NULL |
| version | Retain only as structural audit metadata | No change | No change | Retain only if approved | HANDOFF_POLICY says retain structural metadata |
| last_confirmed_at | Retain only if justified; may reveal activity timeline | No change | No change | Clear/minimize | UNRESOLVED |
| superseded_by | Clear if pointer could preserve relationship to a deleted record; verify reverse references | No change | No change | Clear | UNRESOLVED |
| created_at | Retain only as structural audit metadata | No change | No change | Retain only if approved | HANDOFF_POLICY says retain timestamps |
| updated_at | Set to deletion event time | No change | No change | Set to deletion event time | HANDOFF_POLICY |
| deleted_at | Set to deletion event time | No change | No change | Set to deletion event time | HANDOFF_POLICY |

### Table 4 — memory_revisions

| Field | One memory | One decision | One source | Account deletion | Evidence / unresolved |
|---|---|---|---|---|---|
| revision_id | Retain only as tombstone ID or remove under approved policy | No change | No change | Remove/pseudonymize | HANDOFF_POLICY retains structure |
| memory_id | Retain only if parent tombstone retained; otherwise remove | No change | No change | Remove/pseudonymize | REVIEW_PROPOSAL |
| user_id | Retain for surviving account | No change | No change | Remove/pseudonymize | REVIEW_PROPOSAL |
| version | Retain only as structural audit metadata | No change | No change | Retain only if approved | HANDOFF_POLICY |
| title_snapshot | Clear | No change | No change | Handoff clears | HANDOFF_POLICY |
| content_snapshot | Clear | No change | No change | Handoff clears | HANDOFF_POLICY |
| category_snapshot | Clear | No change | No change | Handoff clears | HANDOFF_POLICY |
| type_snapshot | Clear | No change | No change | Handoff clears | HANDOFF_POLICY |
| status_snapshot | Clear | No change | No change | Handoff clears | HANDOFF_POLICY |
| source_id | Detach; do not delete shared source | No change | Detach | Clear/detach | REVIEW_PROPOSAL |
| change_reason | Clear if it can contain personal text | No change | No change | Handoff does not clear | UNRESOLVED |
| changed_by | Retain only if approved non-content audit metadata | No change | No change | Clear/minimize | UNRESOLVED |
| content_hash | Clear; hash may permit confirmation/linkage of deleted content | No change | No change | Handoff clears | HANDOFF_POLICY |
| created_at | Retain only as structural audit metadata | No change | No change | Retain only if approved | HANDOFF_POLICY says retain timestamps |

### Table 5 — decisions

| Field | One memory | One decision | One source | Account deletion | Evidence / unresolved |
|---|---|---|---|---|---|
| decision_id | No change | Retain only as non-content tombstone or remove | No change | Remove/pseudonymize | REVIEW_PROPOSAL |
| user_id | No change | Retain for surviving account | No change | Remove/pseudonymize | REVIEW_PROPOSAL |
| title | No change | Clear | No change | Handoff does not clear | UNRESOLVED; personal decision title |
| problem | No change | Clear | No change | Handoff clears | HANDOFF_POLICY |
| context | No change | Clear | No change | Handoff clears | HANDOFF_POLICY |
| options_json | No change | Clear | No change | Handoff clears | HANDOFF_POLICY |
| chosen_option | No change | Clear | No change | Handoff clears | HANDOFF_POLICY |
| reasons | No change | Clear | No change | Handoff clears | HANDOFF_POLICY |
| risks_json | No change | Clear | No change | Handoff clears | HANDOFF_POLICY |
| assumptions_json | No change | Clear | No change | Handoff clears | HANDOFF_POLICY |
| expected_outcome | No change | Clear | No change | Handoff clears | HANDOFF_POLICY |
| decision_date | No change | Clear/minimize if personal timeline | No change | Handoff does not clear | UNRESOLVED |
| review_date | No change | Clear/minimize | No change | Handoff does not clear | UNRESOLVED |
| status | No change | Retain only if tombstone/audit state is approved | No change | Handoff does not clear | UNRESOLVED |
| created_at | No change | Retain only as structural audit metadata | No change | Retain only if approved | REVIEW_PROPOSAL |
| updated_at | No change | Set to deletion event time | No change | Handoff sets to deletion event time | HANDOFF_POLICY |

### Table 6 — evidence

| Field | One memory | One decision | One source | Account deletion | Evidence / unresolved |
|---|---|---|---|---|---|
| evidence_id | Retain only as tombstone ID or remove | Retain only as tombstone ID or remove | No change | Remove/pseudonymize | REVIEW_PROPOSAL |
| user_id | Retain for surviving account | Retain for surviving account | No change | Remove/pseudonymize | REVIEW_PROPOSAL |
| related_type | Clear or retain only as tombstone metadata | Same | No change | Clear/remove | UNRESOLVED |
| related_memory_id | Detach/NULL when memory is deleted | No change | No change | Clear/remove | REVIEW_PROPOSAL; proposed split-FK is not approved |
| related_decision_id | No change | Detach/NULL when decision is deleted | No change | Clear/remove | REVIEW_PROPOSAL; proposed split-FK is not approved |
| source_id | Detach; preserve shared source if still referenced | Same | Detach | Clear/detach | REVIEW_PROPOSAL |
| evidence_type | Clear if descriptive or sensitive | Clear if descriptive or sensitive | No change | Clear | REVIEW_PROPOSAL |
| description | Clear if evidence points to deleted memory/decision or account | Clear | No change | Handoff clears | HANDOFF_POLICY for account deletion |
| observed_at | Retain only if approved and non-identifying | Same | No change | Clear/minimize | UNRESOLVED |
| recorded_at | Retain only as approved audit metadata | Same | No change | Retain only if approved | REVIEW_PROPOSAL |
| verification_status | Retain only if approved tombstone metadata | Same | No change | Clear/minimize | UNRESOLVED |
| notes | Clear if linked to deleted object or account | Clear | No change | Handoff clears | HANDOFF_POLICY for account deletion |

### Table 7 — outcomes

| Field | One memory | One decision | One source | Account deletion | Evidence / unresolved |
|---|---|---|---|---|---|
| outcome_id | No change | Retain only as tombstone ID or remove | No change | Remove/pseudonymize | REVIEW_PROPOSAL |
| decision_id | No change | Detach/remove with decision | No change | Remove/pseudonymize | REVIEW_PROPOSAL |
| user_id | No change | Retain for surviving account | No change | Remove/pseudonymize | REVIEW_PROPOSAL |
| actual_result | No change | Clear | No change | Handoff clears | HANDOFF_POLICY |
| expected_vs_actual | No change | Clear | No change | Handoff clears | HANDOFF_POLICY |
| contributing_factors | No change | Clear | No change | Handoff clears | HANDOFF_POLICY |
| unexpected_events | No change | Clear | No change | Handoff clears | HANDOFF_POLICY |
| user_assessment | No change | Clear | No change | Handoff clears | HANDOFF_POLICY |
| recorded_at | No change | Retain only as approved audit metadata | No change | Retain only if approved | REVIEW_PROPOSAL |
| source_id | No change | Detach; preserve shared source if still referenced | Detach | Clear/detach | REVIEW_PROPOSAL |

### Table 8 — access_logs

| Field | One memory | One decision | One source | Account deletion | Evidence / unresolved |
|---|---|---|---|---|---|
| access_id | Retain only as audit event ID | Same | Same | Remove/pseudonymize | REVIEW_PROPOSAL |
| user_id | No change | No change | No change | Remove/pseudonymize | REVIEW_PROPOSAL |
| requesting_app | Retain only if audit need and non-identifying | Same | Same | Clear/minimize | UNRESOLVED |
| purpose | Review for user-entered text; clear if content-bearing | Same | Same | Clear/minimize | UNRESOLVED |
| authorization_scope | Retain only if necessary and non-sensitive | Same | Same | Clear/minimize | UNRESOLVED |
| query_text | Clear if it contains the deleted memory/decision/source or user content | Same | Same | Clear | REVIEW_PROPOSAL; handoff does not define log cleanup |
| retrieved_memory_ids | Remove deleted memory ID; validate/redact serialized list | No change unless linked content | No change | Clear | REVIEW_PROPOSAL; text JSON is not FK-enforced |
| retrieved_decision_ids | No change unless linked content | Remove deleted decision ID | No change | Clear | REVIEW_PROPOSAL; text JSON is not FK-enforced |
| version_snapshot | Clear if it embeds content or identifiers for deleted object | Same | Same | Clear | UNRESOLVED; format/content unspecified |
| result_status | Retain only if approved audit metadata | Same | Same | Clear/minimize | UNRESOLVED |
| created_at | Retain only under approved audit retention | Same | Same | Retain only under approved retention | REVIEW_PROPOSAL |

### Table 9 — memory_sources

| Field | One memory | One decision | One source | Account deletion | Evidence / unresolved |
|---|---|---|---|---|---|
| memory_id | Remove link row for deleted memory | No change | Remove link rows for deleted source | Remove all user's rows | SQL_DERIVED: FK says CASCADE on either parent |
| source_id | Remove link row; source itself may remain shared | No change | Remove link rows | Remove/pseudonymize | SQL_DERIVED |
| user_id | Remove with link row | No change | Remove with link row | Remove/pseudonymize | Technical-added field per handoff; not original business field |

### Table 10 — decision_memories

| Field | One memory | One decision | One source | Account deletion | Evidence / unresolved |
|---|---|---|---|---|---|
| decision_id | Remove link rows referencing deleted memory | Remove link rows for deleted decision | No change | Remove all user's rows | SQL_DERIVED: FK says CASCADE on either parent |
| memory_id | Remove link rows for deleted memory | Remove link rows referencing deleted decision | No change | Remove all user's rows | SQL_DERIVED |
| user_id | Remove with link row | Remove with link row | No change | Remove/pseudonymize | Technical-added field per handoff; not original business field |

## 4. Critical gaps found in the handoff

1. **Single-memory deletion is incomplete.** The template clears selected memory fields and revision snapshots, but does not define what happens to `category`, `memory_type`, `confidence`, validity dates, `last_confirmed_at`, `superseded_by`, `change_reason`, `changed_by`, evidence descriptions, log copies, or exports/backups.
2. **Single-decision deletion is not specified.** The handoff gives an account-wide clear-down but no isolated decision deletion workflow for `decisions`, `evidence`, `outcomes`, `decision_memories`, and `access_logs`.
3. **Source deletion is not specified.** The schema allows direct `source_id` references from memories, revisions, evidence, and outcomes plus `memory_sources`; shared-source reference counting and detachment are not part of the handoff's deletion template.
4. **Account deletion leaves several fields untouched.** The proposed account flow does not clear `users.email`, `password_hash`, `display_name`; decision `title`, dates/status; memory metadata fields beyond title/content/tags/status; revision `change_reason` and `changed_by`; or access-log content and IDs.
5. **Relationship cleanup and source retention conflict with naive cascades.** `memory_sources` and `decision_memories` use CASCADE in the DDL, while other source references use SET NULL and other relationships use RESTRICT. A single blanket deletion strategy would not preserve the intended audit model.
6. **External copies are outside the ten-table schema.** Exports, generated context, caches, application logs, object storage, email attachments, replicas, snapshots, and backups need an explicit inventory and expiry/deletion process. Their presence is not established by this SQL file; they are system-boundary checks.
7. **Atomicity and retries are undefined.** The account template is a commented transaction sketch, but no defined idempotency, partial-failure recovery, audit receipt, or completion criterion is supplied.
8. **No deletion test evidence is supplied here.** The handoff contains test instructions and expected results; those are not execution records.

## 5. Candidate acceptance requirements for later review

These are proposed requirements, not approved behavior:

- Each delete operation must be scoped to one authenticated owner and must fail closed on owner mismatch.
- Memory, decision, and source deletion must enumerate all direct, indirect, serialized, and external references before destructive action.
- Shared sources must not be destroyed while any retained record still depends on them; deletion must either detach references or require an explicit source-deletion operation.
- Content-bearing snapshots and hashes must be included in the privacy review; retaining a hash is not automatically harmless.
- Serialized ID lists and snapshots in access logs must be parsed/validated and redacted without deleting unrelated audit events.
- Account deletion must cover all ten tables plus application-level and external storage copies, with a verifiable completion receipt and an approved backup-expiry policy.
- The operation must be transactional where possible and resumable/idempotent where external systems prevent one atomic transaction.
- Retained tombstone fields must be minimized and justified individually; “audit” is not a blanket reason to retain personal data.

## 6. Decisions required before implementation

| Decision ID | Required leader/product decision | Why no safe default is assumed |
|---|---|---|
| DEL-01 | For one-memory deletion, retain a minimal tombstone or physically remove row and revisions? | Auditability and irrecoverability trade off |
| DEL-02 | Which memory metadata fields count as personal/content-bearing? | Category, confidence, dates, status and hashes can reveal information |
| DEL-03 | What is the single-decision deletion policy, including evidence/outcomes? | No isolated decision workflow in handoff |
| DEL-04 | What is source deletion behavior when references remain? | Shared source may support multiple records |
| DEL-05 | Which access-log fields are retained, redacted, or expired, and for how long? | Logs may contain prompts, snapshots, identifiers and sensitive text |
| DEL-06 | What is account deletion behavior for email, credentials, display name, IDs and audit records? | Current template leaves several identifiers/fields untouched |
| DEL-07 | What is the export/cache/replica/backup deletion and expiry policy? | Outside schema and not specified |
| DEL-08 | What constitutes deletion completion and what receipt can be shown to user? | No completion criterion supplied |

## 7. Status and non-authorization

- This document is a review proposal derived from the recovered SQL handoff, not a reconstruction of the missing original FN-DATA-001.
- No deletion policy is approved by this document.
- No SQL, migration, database, application code, or production data was changed.
- No test was run or claimed as passed.
- PR #7 must remain Draft and unmerged pending recovery/verification of the original baseline and leader decisions.
