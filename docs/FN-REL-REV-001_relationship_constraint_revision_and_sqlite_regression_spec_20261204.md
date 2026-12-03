# FN-REL-REV-001 — Relationship Constraint Revision Proposal and SQLite Isolation Regression Specification

**Date:** 2026-12-04  
**Status:** Draft proposal for review only  
**Repository:** allpasssy/FNIDO-app  
**Related PR:** #7 (draft, unmerged)  
**Authority:** This document is not an approved schema decision, executable SQL, migration, or test result.

## 1. Purpose and boundaries

This document turns the static relationship audit into a reviewable repair proposal and a reproducible SQLite regression-test specification.

It does not:
- approve FN-SQL-001 V1.1 or replace the missing original FN-DATA-001;
- settle K-1 relationship/evidence modeling, K-2 deletion/content-clearing policy, or K-3 enums/state machine;
- provide runnable DDL, migration scripts, or production instructions;
- claim that any test described below has been executed.

All proposed constraints must be checked against the authoritative data dictionary, actual application queries, and the final privacy/deletion policy before implementation.

## 2. Findings this proposal addresses

The preceding static audit identified these risks in the reviewed FN-SQL-001 V1.1 handoff:

1. Five relationship-isolation triggers are INSERT-only; corresponding UPDATE paths are not guarded.
2. Several relationships use single-column foreign keys and therefore do not, by themselves, prove same-user ownership:
   - memories.source_id → sources.source_id
   - memory_revisions.source_id → sources.source_id
   - evidence.source_id → sources.source_id
   - outcomes.source_id → sources.source_id
   - memories.superseded_by → memories.memory_id
3. memory_sources and decision_memories need ownership checks on both insert and update, and preferably declarative same-owner references where the final key design permits them.
4. Parent tables need suitable composite candidate keys before child tables can reference (entity_id, user_id) as a composite foreign key.
5. access_logs.retrieved_memory_ids and retrieved_decision_ids are serialized ID collections, not relational foreign keys; referential integrity and ownership are not guaranteed by their storage shape.
6. CASCADE behavior may conflict with audit preservation, soft deletion, or content-clearing requirements. This cannot be resolved solely as a SQL implementation detail.

These are static findings about the reviewed handoff, not proof about every branch or a running production database.

## 3. Proposed repair direction (not approved)

### 3.1 Establish owner-qualified candidate keys

For each parent entity that is referenced across users, evaluate a UNIQUE constraint on the pair (entity_id, user_id), for example:
- users: (user_id) is already the owner identity; no duplicate composite key is needed unless a concrete reference requires it.
- sources: (source_id, user_id)
- memories: (memory_id, user_id)
- decisions: (decision_id, user_id)

Do not add redundant keys mechanically. Confirm actual primary-key definitions, nullability, and SQLite parent-key requirements first. Any composite foreign key must reference an exact UNIQUE/PRIMARY KEY column set with compatible collation and compatible child columns.

### 3.2 Replace identity-only references with owner-qualified references where justified

Subject to schema and product review, evaluate:
- memories(source_id, user_id) → sources(source_id, user_id)
- memory_revisions(source_id, user_id) → sources(source_id, user_id)
- evidence(source_id, user_id) → sources(source_id, user_id)
- outcomes(source_id, user_id) → sources(source_id, user_id)
- memories(superseded_by, user_id) → memories(memory_id, user_id), while preserving the intended nullable semantics for superseded_by.
- memory_sources and decision_memories should reference both sides with owner-qualified keys, so a row cannot join entities owned by different users.

Do not apply this mechanically if a reviewed relationship is intentionally global, shared, or cross-owner. Such an exception must be explicit, narrowly scoped, documented, and tested.

### 3.3 Guard mutable relationship paths

For every relationship currently protected by an INSERT trigger, evaluate equivalent UPDATE protection whenever any referenced ID or owner key changes. Also evaluate owner-key immutability on parent records.

A robust design should use declarative composite foreign keys for structural integrity wherever possible, supplemented by triggers for invariants SQLite cannot express declaratively. Triggers must not be treated as a substitute for a correct parent candidate key.

### 3.4 Treat serialized access-log IDs as a separate design decision

Do not assume JSON text provides referential integrity. Compare two options:
- normalized child rows for retrieved memory/decision references, with owner-qualified foreign keys; or
- immutable snapshots with explicit JSON validity checks and application-level existence/ownership validation at write time.

The choice must preserve the audit purpose and comply with the approved deletion/privacy policy. No option is selected here.

### 3.5 Deletion policy is a blocking product decision

Before choosing CASCADE, RESTRICT, SET NULL, or content clearing, document:
- which records are user-visible and restorable;
- which audit evidence must remain;
- what account deletion means;
- how source deletion affects memories, revisions, evidence, and outcomes;
- how nullable columns interact with composite foreign keys.

Do not use composite ON DELETE SET NULL on a child key that includes a NOT NULL owner column unless the complete behavior is intentionally designed and validated. Avoid accidental nulling of user_id.

## 4. Required review gates

| Gate | Required evidence | Current status |
|---|---|---|
| G1 — Authoritative schema | Original FN-DATA-001 plus exact approved SQL/data dictionary | Not satisfied; original not recovered |
| G2 — Relationship semantics | K-1 decisions and documented owner/global relationship rules | Pending |
| G3 — Deletion semantics | K-2 approved retention, soft-delete, content-clearing, and account deletion policy | Pending |
| G4 — State/value semantics | K-3 approved enums and state transitions | Pending |
| G5 — Application compatibility | Read/write query inventory and compatibility review | Not performed |
| G6 — Test implementation | Isolated SQLite harness based on the approved final schema | Specification only |
| G7 — Independent evidence | Raw test output, SQLite version, schema hash, test count, exit code, reviewer | Not available |

No implementation or migration should begin until the relevant gates are satisfied.

## 5. SQLite regression test specification

### 5.1 Test harness requirements

- Use a disposable in-memory database or a newly created temporary database; never point tests at user or production data.
- Record SQLite version, foreign_keys pragma state, schema source revision/hash, and test-run timestamp.
- Enable foreign-key enforcement on every test connection.
- Build fixtures with at least two distinct users (U1 and U2), plus owned source, memory, decision, revision, evidence, outcome, and junction records as required.
- Each negative test must attempt one cross-owner or invalid mutation and assert the exact expected SQLite failure class or application rejection.
- Each positive control must show that a valid same-owner operation still succeeds.
- Run tests inside transactions and roll back, or recreate the database per case, so one test cannot contaminate another.
- Capture raw stdout/stderr, individual case results, total pass/fail counts, and process exit code.
- A test specification is not evidence of execution. Only a captured run against the approved schema can establish a result.

### 5.2 Cases A–N

| Case | Setup / operation | Expected result |
|---|---|---|
| A — Valid same-owner source link | U1 memory references U1 source | Accept |
| B — Cross-owner memory source insert | U1 memory references U2 source | Reject |
| C — Cross-owner revision source insert | U1 revision references U2 source | Reject |
| D — Cross-owner evidence source insert | U1 evidence references U2 source | Reject |
| E — Cross-owner outcome source insert | U1 outcome references U2 source | Reject |
| F — Cross-owner supersession | U1 memory points to U2 memory as superseded_by | Reject |
| G — Cross-owner memory_sources insert | U1 junction row attempts to join U1 memory to U2 source | Reject |
| H — Cross-owner decision_memories insert | U1 junction row attempts to join U1 decision to U2 memory | Reject |
| I — UPDATE bypass attempt | Insert a valid U1 relationship, then update its referenced ID to a U2 entity | Reject; original valid row remains intact |
| J — Owner-key mutation | Change the user_id of a parent entity already referenced by child rows | Reject, or follow an explicitly approved atomic re-parenting policy |
| K — Valid same-owner UPDATE | Change a relationship from one U1 entity to another valid U1 entity | Accept |
| L — Access-log invalid IDs | Write malformed JSON, nonexistent IDs, or IDs belonging to U2 into U1 retrieval records | Reject according to the selected normalized-row or validated-snapshot design |
| M — Source deletion behavior | Delete/archive a source that is referenced by memory, revision, evidence, and outcome rows | Match the approved K-2 policy exactly; no accidental orphaning or audit loss |
| N — Account deletion behavior | Delete/archive U1 while dependent records and audit data exist | Match the approved K-2 policy exactly; no cross-user exposure and no unreviewed cascade |

### 5.3 Additional required checks

After A–N, the final harness should also verify:
- foreign_key_check reports no violations;
- integrity_check reports ok;
- NULL behavior for optional source_id and superseded_by matches the approved semantics;
- duplicate owner-qualified parent keys are rejected;
- deleting a parent with each configured FK action behaves exactly as documented;
- all application-supported create/update/archive/restore paths preserve ownership;
- an ordinary same-user update that does not change user_id remains permitted;
- a rejected update leaves the prior row unchanged.

## 6. Acceptance criteria for a future implementation

A future implementation is eligible for review only when:
1. The original authoritative schema and unresolved product decisions have been recovered or explicitly superseded by an approved replacement.
2. Every cross-user relationship is either prevented by composite FK/constraint, or documented as an intentional exception with compensating controls.
3. INSERT and UPDATE paths are both covered.
4. Owner-key mutation behavior is explicit and tested.
5. Access-log reference integrity has an approved representation and test strategy.
6. Deletion behavior is specified per relationship and proven by tests.
7. The complete regression suite runs against the exact candidate schema and application code, with raw evidence retained.
8. Independent review confirms no test harness-only substitute is being mistaken for the production schema.

## 7. Explicit non-decisions

This document does not decide:
- whether evidence is attached to a memory, decision, or both (K-1);
- whether deletion is soft archive, content clearing, physical deletion, or a mixed lifecycle (K-2);
- the allowed enums, status values, or state machine (K-3);
- whether access logs store normalized references or immutable snapshots;
- whether any cross-user/global reference is a supported product feature.

## 8. Current disposition

**Recommendation:** Do not approve FN-SQL-001 V1.1 as a verified multi-user isolation schema on the evidence currently available. Keep the work in draft until G1–G5 are resolved and a test harness is run against the approved candidate.

**Execution status:** No SQL was executed for this document. No database, application source, migration, or production data was modified. Cases A–N are specified only; none is reported as passed.


## 9. K-1 evidence-target regression supplement

A review pass against the explicit K-1 polymorphic-evidence proposal found that the A–N matrix should name the evidence target relationship itself, not only evidence.source_id. Add these cases to the future harness; they are specification additions, not executed tests.

| Case | Setup / operation | Expected result |
|---|---|---|
| K1-A — Valid memory evidence | U1 evidence has related_type='memory' and references U1 memory only | Accept |
| K1-B — Valid decision evidence | U1 evidence has related_type='decision' and references U1 decision only | Accept |
| K1-C — Cross-owner memory evidence INSERT | U1 evidence references U2 memory | Reject |
| K1-D — Cross-owner decision evidence INSERT | U1 evidence references U2 decision | Reject |
| K1-E — Cross-owner memory evidence UPDATE | Valid U1 evidence target is changed to U2 memory | Reject; original row remains intact |
| K1-F — Cross-owner decision evidence UPDATE | Valid U1 evidence target is changed to U2 decision | Reject; original row remains intact |
| K1-G — Type/target mismatch | related_type='memory' while only related_decision_id is populated, or vice versa | Reject |
| K1-H — Both/neither targets | Both target IDs populated, or both NULL | Reject |
| K1-I — Referenced target deletion | Attempt to delete/archive a memory or decision referenced by evidence | Follow approved retention rule; no silent evidence loss |
| K1-J — Same-owner target reassignment | Reassign evidence from one U1 memory/decision to another valid U1 target | Accept only if product rules permit |

These cases are required because the K-1 candidate changes the evidence schema and the integrity of its two target columns must be proven independently from source_id integrity.

The final implementation must also confirm that nullable composite foreign keys behave as intended for the inactive target column and that the exactly-one-target CHECK is enforced on both INSERT and UPDATE.
