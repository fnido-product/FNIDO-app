# FN-SQL-001 V1.1 vs SEC-002 Regression Model — Static Alignment Audit

Date: 2026-12-03  
Status: **Static source comparison completed; no SQL executed; no schema approved; no migration authorized.**

## 1. Sources inspected

1. Library original: `FN-SQL-001_V1.1_龙虾返工实施稿_原文.txt` (the full 1,062-line handoff, including B: DDL, C: initialization/deletion procedures, D: checks, E–I: SQL examples/tests, J: execution instructions, K: approval gates).
2. Library harness: `FN-SEC-002_V1.1_independent_regression.py` (self-contained temporary SQLite model; its own `DDL`, `TRIGGERS`, seed data and deletion functions).
3. Related evidence: `FN-SEC-002_V1.1_完整修订设计与最终审查.md`, `FN-SEC-002_V1.2.1_focused_regression.py`, and `FN-SEC-002_V1.2.1_P1修复与独立回归报告.md`.

The original FN-SQL handoff states that it is awaiting review and leader approval and is unexecuted/untested. The regression harness explicitly says it validates its proposed control model, not the actual application/database.

## 2. Executive finding

**The 72/72 regression result is not a test run of the original FN-SQL-001 V1.1 DDL.** It is a test run of a separately authored, materially strengthened SQLite model. The model is useful evidence for the control design, but it cannot be used as proof that the handoff DDL itself passes those controls.

## 3. Structural differences confirmed

| Area | FN-SQL-001 V1.1 handoff | SEC-002 V1.1 harness | Consequence |
|---|---|---|---|
| Composite parent keys | Several parent tables expose only single-column primary keys; the handoff does not declare `UNIQUE(source_id,user_id)`, `UNIQUE(memory_id,user_id)`, or `UNIQUE(decision_id,user_id)` | Harness adds composite UNIQUE keys to `sources`, `memories`, and `decisions` | Not the same relational schema. Harness-only composite uniqueness must not be attributed to the handoff. |
| Owner-key immutability | Handoff lists five INSERT-only relationship triggers; no ten-table `user_id` immutability trigger set appears in B | Harness adds ten owner-key immutability triggers, one for every table carrying `user_id` | The 72-case model tests a control absent from the original B-section trigger set. |
| Relationship validation | Five INSERT-only triggers cover revisions→memory, evidence→target, outcomes→decision, and both junction tables | Harness adds INSERT and UPDATE guards for memory source/supersession, revision memory/source, evidence target/source, outcomes decision/source, both junction tables, and access-log IDs | Harness coverage is substantially broader than the original five triggers. |
| Source ownership | Original foreign keys verify source ID existence, but the handoff does not consistently enforce same-user ownership for each direct `source_id` relationship | Harness checks same-user ownership for memory, revision, evidence, outcome and junction source references | The model closes gaps not closed by the original DDL. |
| Access-log JSON | Original DDL stores retrieved IDs as JSON text; no JSON shape or same-user validation trigger is in its five-trigger list | Harness validates JSON syntax and same-user memory/decision references on INSERT and UPDATE | Harness tests protections not present in the handoff. |
| Deletion semantics | Original C/I procedure uses content clearing and preserves memory/revision structural rows and deletion timestamp | Harness `delete_one_memory` physically deletes evidence, junction rows, revisions and the memory row; account deletion physically deletes all ten-table rows | These are different deletion policies. Harness deletion tests do not prove the original content-destruction procedure. |
| Evidence shape | Handoff has K-1 proposal to split polymorphic ID into two nullable IDs with CHECK; approval pending | Harness uses the split shape in its model | This confirms the harness assumes the proposed change, not an independently approved baseline. |

## 4. Specific consequences

### 4.1 The harness is not a faithful executable copy

The harness DDL is independently written and omits or changes some original DDL details (for example, default/check expressions and timestamp definitions), while adding composite uniqueness and a separate trigger set. Therefore the test outcome is evidence for that harness schema only.

### 4.2 The 72/72 label needs a narrow interpretation

It means the 72 assertions in the harness passed against the harness's temporary SQLite model, under the recorded test environment. It does **not** mean:
- the full original FN-SQL-001 V1.1 script was executed;
- the original B-section DDL was accepted by SQLite as a complete deployment script;
- the original C-section deletion transaction was tested end-to-end;
- the real FNIDO application/API or local database passed isolation tests;
- backups, exports, WAL files, caches or external AI copies were erased.

### 4.3 The deletion-policy mismatch is a release blocker

The original handoff's K-2 asks for approval of “content destruction + audit retention”. The harness's single-memory deletion path physically deletes revision/evidence/junction records and deletes the parent memory. The account-deletion path removes all account-linked rows. Neither behavior should silently become the accepted FNIDO deletion policy. The V1.2.1 focused regression separately tests a conservative policy that clears free-text logs, but explicitly says it is only a candidate policy and has not been approved.

## 5. Findings that remain open

1. **Authoritative FN-DATA-001 V1.1 source dictionary:** not independently located in this retrieval pass. The FN-SQL handoff references it and claims the field lists were received, but that is not a substitute for the original dictionary itself.
2. K-1 evidence relationship shape: approval status must be checked; no approval is inferred.
3. K-2 deletion and audit policy: requires an explicit product decision, including treatment of sources, logs, snapshots, backups, exports and external AI copies.
4. K-3 enums: the handoff itself identifies several CHECK enum values as implementation suggestions rather than values fully specified by FN-DATA-001 V1.1.
5. Formal schema alignment: compare the authoritative data dictionary against every column, nullability, default, CHECK, FK action, index and trigger before producing a replacement DDL.
6. The 66-case V1.2 test map remains a specification; it is not evidence of 66 passing tests.

## 6. Recommended next sequence

1. Recover the authoritative FN-DATA-001 V1.1 original (not a later SQL handoff or summary).
2. Freeze the intended deletion policy and K-1/K-3 decisions before generating schema changes.
3. Build a column-by-column and constraint-by-constraint diff between the dictionary, original handoff, and current candidate model.
4. Generate a new V1.2 DDL only after the source-of-truth comparison and decisions are complete.
5. Execute that exact DDL in a disposable database and run tests against the resulting schema—not a parallel hand-written model.
6. Only then consider a migration rehearsal on a copy of the actual app database. No production operation without a separate approval.

## 7. Safety and delivery status

- No database file was opened or changed.
- No DDL/DML or migration was executed in this audit.
- No K-1/K-2/K-3 decision was made on the leader's behalf.
- No PR was merged; no main-branch or deployment change is authorized by this document.

**Audit disposition: original V1.1 DDL remains not approved for implementation. SEC-002 model evidence remains useful but must not be represented as full-schema acceptance.**


## 8. Follow-up search: authoritative data dictionary and migration design review

Additional sources checked after the initial static audit:

- Library search for `FN-DATA-001 V1.1`, `FN-DATA-001` with the ten table names, and the exact expected identifier/field terms.
- Gmail search for exact `"FN-DATA-001"`, `"数据字典" FNIDO`, `"十表" "字段" FNIDO`, and `filename:FN-DATA-001`.
- Retrieved the 2026-11-30 file `FNIDO_四表到十表_只读兼容迁移设计审查_20261130.docx`.

### Result

**The authoritative FN-DATA-001 V1.1 original data dictionary remains NOT FOUND in the searched Library and connected Gmail results.** The search did find the 2026-11-30 migration design review, which is a derivative design review—not the original dictionary. It explicitly describes itself as a draft, unapproved and unexecuted, and states that it is based on the 2026-11-28 candidate `backend/db.py`, `SCHEMA_GAP_MATRIX.md`, FN-SQL-001 V1.1 and SEC-002 V1.2.1.

The design review provides a useful proposed mapping (e.g. old INTEGER IDs to stable TEXT IDs, old confidence percentage to 0–1 after range confirmation, source free text to candidate sources, memory_versions to memory_revisions, and context_generations to only the fields that can be evidenced). It also explicitly forbids inventing user identity, decision/evidence/outcome records, missing version metadata, or splitting free-text source strings into guessed sources.

It reiterates the open K decisions:
- K-1: retain the split evidence target as a candidate, but add UPDATE protection and assess composite foreign keys before approval.
- K-2: current content-clearing scope is incomplete; define single-memory and account deletion separately, including evidence/source/log/context-generation/export/cache copies and shared-source reference behavior.
- K-3: proposed enum values are implementation suggestions, not values proven to be prescribed by FN-DATA-001; define a state machine before CHECK constraints.
- Release boundary: absent authentication/multi-tenancy, the current four-table app is only a local single-user prototype, not a multi-user product data boundary.

### Evidence boundary

The 2026-11-30 review is evidence of a design proposal and of the sources its author says were reviewed. It does not supply the original FN-DATA-001 data dictionary, and it does not independently prove the full ten-table DDL conforms to that dictionary. No missing field definition, enum, relationship, or business rule has been reconstructed from inference.

### Updated disposition

1. Keep the authoritative data dictionary marked **NOT FOUND** (within the Library and connected Gmail search scope above).
2. Treat the 2026-11-30 migration review as a derivative design document only.
3. Do not approve K-1/K-2/K-3 by implication.
4. Continue migration freeze; no schema generation or migration execution until the original source dictionary is recovered or the leader explicitly authorizes a new, versioned replacement specification.
