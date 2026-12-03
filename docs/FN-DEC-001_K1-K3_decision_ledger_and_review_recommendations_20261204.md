# FN-DEC-001 — K-1 / K-2 / K-3 Decision Ledger and Review Recommendations

**Date:** 2026-12-04  
**Status:** Review recommendations only — no leader approval recorded  
**Related:** FN-SQL-001 V1.1 handoff; FNIDO four-table → ten-table read-only design review (2026-11-30); PR #7 draft  
**Scope:** Product/schema decision preparation. No executable SQL, migration, production operation, or approval is contained in this document.

## 0. Executive disposition

| Decision | Current handoff proposal | Review disposition | Blocking reason |
|---|---|---|---|
| K-1 — Evidence polymorphic relationship | Replace `related_id` with `related_memory_id` and `related_decision_id`, plus a type CHECK | Keep as candidate; revise before approval | Must enforce owner isolation on INSERT and UPDATE and preserve valid relationship semantics |
| K-2 — Deletion and audit | Destroy personal content while retaining structural audit metadata | Do not approve current implementation as-is | Current clearing scope is incomplete; single-memory deletion and account deletion need separate policies |
| K-3 — Enumerations | Add technical CHECK value lists | Approve neither lists nor CHECKs yet | Need one API/data dictionary and explicit state-transition rules |

**Important:** The original FN-DATA-001 V1.1 source has not been independently recovered in the current retrieval pass. The SQL handoff and the 2026-11-30 review contain references to its definitions, but must not be represented as a substitute for the original authoritative data dictionary.

## 1. K-1 — Evidence relationship model

### 1.1 Existing handoff proposal

The SQL handoff describes a polymorphic relationship using `related_type` plus `related_id`. Since SQLite cannot route a native foreign key based on a type value, the handoff proposes:
- retain `related_type` with values `memory` or `decision`;
- replace `related_id` with nullable `related_memory_id` and `related_decision_id`;
- use a CHECK so exactly one target ID is present;
- add an ownership trigger.

This is a reasonable direction, but the reviewed V1.1 trigger is INSERT-only. It does not secure later changes to the target ID or owner key.

### 1.2 Recommended candidate design

1. Retain the two explicit nullable target columns and the exactly-one-target CHECK, subject to confirmation against the original data dictionary.
2. Evaluate owner-qualified composite references:
   - `(related_memory_id, user_id) → memories(memory_id, user_id)`
   - `(related_decision_id, user_id) → decisions(decision_id, user_id)`
3. Add suitable parent UNIQUE candidate keys before introducing those composite foreign keys.
4. Cover INSERT and UPDATE. Prefer composite foreign keys for structural integrity, with triggers only for rules that cannot be expressed declaratively.
5. Make parent owner-key mutation impossible unless a separately approved atomic re-parenting operation exists.
6. Use RESTRICT for deletion of a referenced memory/decision until the evidence retention policy is approved. Do not silently cascade-delete evidence.

### 1.3 Acceptance evidence required

- valid memory-target evidence for the same user is accepted;
- valid decision-target evidence for the same user is accepted;
- both target IDs set, neither target ID set, or a type/ID mismatch are rejected;
- cross-user target INSERT and UPDATE are rejected;
- same-user target UPDATE remains possible if product rules allow it;
- deletion of a referenced target follows the approved retention rule;
- `PRAGMA foreign_key_check` is clean on the candidate database.

**Disposition:** candidate direction retained; no approval; no implementation.

## 2. K-2 — Deletion, content destruction, and audit preservation

### 2.1 Why the current handoff is insufficient

The handoff proposes clearing content in `memories` and `memory_revisions` while retaining IDs, timestamps, and structural metadata. The read-only review found that this does not yet cover all likely copies of personal content.

Potential content-bearing locations include:

| Location | Potential content | Required policy question |
|---|---|---|
| `memories` | title, content, tags, category and other descriptive fields | Which fields are user-authored or reconstructive? |
| `memory_revisions` | historical title/content/category/type snapshots, change reason, content hash | Which snapshots or hashes can reconstruct or identify deleted content? |
| `evidence` | description, notes | Can evidence text repeat the memory or decision content? |
| `sources` | source_excerpt, notes, source_reference | Is the source shared by other memories? When may source text be cleared? |
| `outcomes` | actual_result, contributing_factors, unexpected_events, assessment | Can outcome narratives contain personal content? |
| `decisions` | title, problem, context, options, reasons, risks, assumptions, expected outcome | What is the deletion behavior for a decision and its related evidence/outcomes? |
| `access_logs` | query_text, version_snapshot, retrieved ID lists | Which fields are required for audit, and which can reveal content? |
| `context_generations` (legacy MVP) | task_text and generated_context | These are not automatically equivalent to access_logs; define their retention separately |
| Exports, backups, caches | copied content outside the primary database | How is deletion propagated, and what backup expiry is promised? |

A source may be referenced by several memories. Deleting one memory must not automatically destroy a source still needed by another valid same-user reference. Conversely, account deletion must not leave recoverable content in logs, exports, caches, or backups without an explicit policy.

### 2.2 Separate the two deletion operations

Do not use one generic delete procedure for both operations.

**A. Delete one memory**
- identify every content-bearing copy related to that memory;
- clear or detach only the memory-specific content that the approved policy requires;
- preserve shared source content if another valid same-user reference still depends on it, unless the user explicitly deletes the source too;
- scrub related log snapshots/queries to the extent required by the policy;
- preserve only the minimum structural audit metadata approved for retention;
- execute atomically so partial deletion cannot leave inconsistent content copies.

**B. Delete an account**
- enumerate all content-bearing rows owned by that account, including evidence, sources, decisions, outcomes, revisions, access logs and junctions;
- define whether any non-content audit metadata may survive account deletion and on what lawful/product basis;
- include exports, generated-context records, caches, backup expiry, and recovery procedures;
- make the operation atomic or provide a provable resumable workflow with no user-visible partial state;
- verify that another user's records remain unchanged.

### 2.3 Recommended policy direction (not a final decision)

Adopt a two-stage policy definition before implementation:
1. A data inventory mapping every field to one of: user content, derived content, identifying metadata, operational metadata, or non-personal structural metadata.
2. A deletion matrix for single-memory, single-decision, source, and whole-account deletion, with exact treatment of each field and external copy.

Do not promise “irreversible deletion” until the system can demonstrate that retained hashes, snippets, logs, exports, and backups do not preserve reconstructive personal content. A hash is not automatically harmless.

The 2026-11-30 review noted a conservative test strategy that clears all free-text log content for the user. That may protect privacy but can erase unrelated audit context. Treat it as an option requiring an explicit product trade-off, not as an automatically correct implementation.

### 2.4 Acceptance evidence required

- a field-by-field content inventory covering all ten tables and legacy context-generation data;
- single-memory deletion test with a shared source still referenced by another memory;
- single-memory deletion test with no remaining source references;
- decision deletion test including evidence and outcomes;
- account deletion test with two users, proving no remaining content for the deleted account and no change to the other account;
- injected-failure tests proving rollback or safe resumability;
- export/cache/backup retention behavior documented and tested;
- independent scan of the resulting disposable database for known test strings and content hashes/snippets.

**Disposition:** current K-2 implementation not approved; product policy work required.

## 3. K-3 — Enumerations and state machines

### 3.1 Distinguish baseline-defined values from implementation suggestions

The SQL handoff explicitly says some CHECK lists are technical implementation suggestions, not individually specified by FN-DATA-001 V1.1. The 2026-11-30 review also recommends defining API/data dictionary semantics and legal state transitions before hardening CHECK constraints.

The handoff and review identify these candidate lists:

| Table.field | Candidate values | Provenance in handoff/review | Review status |
|---|---|---|---|
| `memories.memory_type` | `fact`, `inference`, `unverified` | Reported as defined in FN-DATA-001 V1.1 | Reconfirm against original source |
| `memories.status` | `active`, `pending`, `superseded`, `expired`, `deleted` | Reported as defined in FN-DATA-001 V1.1 | Reconfirm against original source |
| `users.account_status` | `active`, `suspended`, `deleted` | Technical suggestion | Not approved |
| `sources.author_type` | `user`, `ai`, `third_party`, `unknown` | Technical suggestion | Not approved |
| `sources.verification_status` | `verified`, `unverified`, `disputed` | Technical suggestion | Not approved |
| `memory_revisions.changed_by` | `user`, `system` | Technical suggestion | Not approved |
| `decisions.status` | `open`, `decided`, `completed`, `cancelled` | Technical suggestion | Not approved |
| `evidence.verification_status` | `verified`, `unverified`, `disputed` | Technical suggestion | Not approved |
| `access_logs.result_status` | `success`, `partial`, `failed`, `empty` | Technical suggestion | Not approved |

Do not treat the above as a complete enumeration inventory. Other status/type fields and nullable semantics must be checked against the authoritative data dictionary and API behavior.

### 3.2 Define transitions, not only allowed strings

For each state-bearing field, document:
- initial/default state;
- allowed next states;
- prohibited transitions;
- whether restoration is possible;
- actor permissions (user/system);
- whether transition requires a timestamp or reason;
- whether historical state is immutable in revisions/audit logs.

Examples requiring explicit product decisions:
- Can a `deleted` account ever return to `active`, or must a new account be created?
- Can an `expired` memory be reactivated?
- Can a `superseded` memory be edited, or is it immutable history?
- Can a `completed` decision return to `open`?
- Can a disputed source/evidence item become verified, and who can perform that action?

The examples are questions, not proposed answers.

### 3.3 Recommended sequence

1. Recover and verify the original FN-DATA-001 V1.1.
2. Produce one canonical data dictionary shared by DB schema and API validation.
3. Add a transition matrix with actor and timestamp requirements.
4. Review compatibility with current application code and UI.
5. Only then encode stable value constraints in SQLite CHECKs and/or controlled transition triggers.

**Disposition:** no CHECK enum list is approved by this document.

## 4. Cross-decision dependencies

| Dependency | Why it matters |
|---|---|
| Original FN-DATA-001 | Determines which fields and values are baseline requirements rather than later implementation choices |
| Owner-qualified relationship constraints | K-1 evidence links depend on same-user references and UPDATE protection |
| K-2 deletion policy | Determines FK actions, evidence retention, log snapshots, and source cleanup |
| K-3 state machine | Determines whether deleted/expired/superseded states are reversible and how deletion is represented |
| MVP release boundary | Current four-table candidate has no demonstrated authentication/multi-user isolation; it must not be presented as a multi-user production service |

## 5. Approval checklist (for a later leader decision)

No checkbox below is checked. This is a decision-preparation record, not an approval request that silently authorizes execution.

- [ ] K-1 relationship structure approved after owner-qualified INSERT/UPDATE protection is specified.
- [ ] K-2 single-memory deletion policy approved.
- [ ] K-2 single-decision deletion policy approved.
- [ ] K-2 source deletion and shared-source retention policy approved.
- [ ] K-2 account deletion, audit retention, exports, caches, and backups policy approved.
- [ ] K-3 canonical enum dictionary approved.
- [ ] K-3 state-transition matrix approved.
- [ ] Original FN-DATA-001 baseline recovered or formally superseded.
- [ ] Candidate DDL and isolated tests independently reviewed.

## 6. Current status and safety boundary

- K-1: candidate repair direction only; not approved.
- K-2: current handoff implementation not approved; policy incomplete.
- K-3: candidate lists only; state transitions undefined.
- Original FN-DATA-001: not independently recovered in this retrieval pass.
- No SQL or migration was executed for this document.
- No database, app source, production data, or deployed service was modified.
- No test is claimed as passed.
- PR #7 must remain Draft until the authoritative baseline, product decisions, and independent test evidence are resolved.
