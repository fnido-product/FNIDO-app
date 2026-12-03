# FNIDO MVP Baseline Audit — 2026-12-03

**Task:** FNIDO-MVP-001 / baseline and schema safety audit  
**Prepared by:** 查特  
**Target branch:** `chatter/mvp-baseline-audit-20261203`  
**Base snapshot:** `c7d05a24c5b0cd19b4dee698079d6e8f29e5b7db` (`feature/mvp-t0`)  
**Scope:** Read-only repository inspection; isolated in-memory SQLite execution using the archived FN-SQL-001 V1.1 SQL block. No production database, real user data, deployment, or `main` branch was touched.

## 1. Executive result

**Decision: FN-SQL-001 V1.1 must not be used as-is for a real MVP database.**

The DDL executes successfully in the isolated environment and creates the expected ten tables, five triggers, and seventeen explicit indexes. However, adversarial checks demonstrate that the current SQL does not enforce several essential same-user relationships on INSERT/UPDATE, permits changing a memory's `user_id`, and cannot delete a memory with a revision row using a simple DELETE because the revision FK is RESTRICT.

This is a schema-model audit, not an application security certification. The existing MVP candidate also has known product-level blockers: no authentication/multi-user boundary, missing pre-save user confirmation, deletion that only archives, and an API that exposes the stored API key. It must remain a local-only prototype until these are addressed and independently tested.

## 2. Repository state verified

- Repository: `allpasssy/FNIDO-app` (private), default branch `main`.
- Branches observed: `main`, `docs/init-skeleton`, `feature/mvp-t0`, `chatter/mvp-baseline-audit-20261203`.
- `feature/mvp-t0` and the audit branch initially pointed to the same commit: `c7d05a24c5b0cd19b4dee698079d6e8f29e5b7db`; compare reported `identical`, zero commits ahead/behind.
- The audit branch had no audit document before this commit.
- PR #1 remains a separate, previously reported open proposal. This task does not merge it or change `main`.

## 3. Reproducible isolated DDL check

**Source:** Library file `FN-SQL-001_V1.1_龙虾返工实施稿_原文.txt`, section B, complete SQL DDL block.  
**Execution:** Python 3.13.5; SQLite 3.46.1; `:memory:` database; `PRAGMA foreign_keys=ON`.

Results:

| Check | Result |
|---|---:|
| DDL executes | PASS |
| Tables created | 10 |
| Triggers created | 5 |
| Explicit indexes created | 17 |
| `PRAGMA foreign_keys` readback | 1 |
| `PRAGMA foreign_key_check` after empty-schema creation | 0 rows |

This only proves that this DDL block parses and creates its schema in this specific isolated runtime. It does not prove data isolation or deletion safety.

## 4. Adversarial results against the DDL as written

Two synthetic users (A and B), their sources, and their memories were created in fresh in-memory databases. The following operations were attempted independently:

| Test | Actual result | Expected security behavior |
|---|---|---|
| Insert User A memory referencing User B source | **ACCEPTED** | Reject |
| Set User A memory `superseded_by` to User B memory | **ACCEPTED** | Reject |
| Change a memory's `user_id` from A to B | **ACCEPTED** | Reject / immutable owner |
| Change a revision's `user_id` from A to B | **ACCEPTED** | Reject |
| Update a memory's `source_id` to User B source | **ACCEPTED** | Reject |
| Delete a memory while a revision references it | **REJECTED** by FK constraint | Must use a fully specified, atomic deletion workflow |

The five isolation triggers in this SQL are all `BEFORE INSERT` triggers. They do not cover UPDATE paths. There are no corresponding immutable-`user_id` triggers in this DDL block. Source ownership and `superseded_by` ownership are not checked by the memory table's foreign keys.

The failed direct DELETE is not itself proof that deletion is impossible; it proves that the schema requires a carefully ordered multi-table deletion workflow. No production deletion workflow has been implemented or verified here.

## 5. Approval and baseline gaps

The archived implementation document explicitly marks these as awaiting leader approval:

- **K-1:** Replace polymorphic evidence reference with `related_memory_id` / `related_decision_id` and a CHECK constraint.
- **K-2:** Content destruction plus retained audit metadata. The proposed implementation and the privacy-safe deletion design are not identical; the latter needs a complete dependency, log, backup, and receipt policy.
- **K-3:** Technical CHECK enumerations not explicitly fixed by the business baseline.

These are not approved by this audit. No schema choice is silently promoted to an approved product rule.

The original complete **FN-DATA-001 V1.1** authoritative specification was not located in the accessible Library during this pass. The implementation draft is not a substitute for the original business schema specification. Therefore field-by-field authoritative mapping remains **BLOCKED**.

## 6. Required blockers before any real-user MVP

1. Recover or re-approve the authoritative ten-table business schema and complete field mapping.
2. Produce a revised schema with same-user checks on every relevant INSERT and UPDATE path, including source ownership and supersession relationships; protect ownership keys from mutation.
3. Specify and test single-memory, single-decision, and account deletion as atomic workflows, including revisions, evidence, outcomes, junctions, access-log JSON/text, shared sources, rollback, and backups.
4. Resolve K-1/K-2/K-3 through explicit product approval before adopting those changes.
5. Fix the candidate app's save-confirmation, deletion, API-key exposure, and authentication/local-only boundaries.
6. Add automated tests from the actual source tree; independently execute them from a clean checkout. Historical test reports are not substitutes for current reproducible runs.
7. Do not deploy publicly or store real user data until these gates pass.

## 7. Work not performed

- No production database read or write.
- No schema migration or destructive SQL.
- No change to `main`; no merge of PR #1.
- No public deployment, purchase, paid API, or credential use.
- No claim that the local Windows environment or candidate application passed this schema test.

## 8. Next execution sequence

1. Keep the audit and implementation work on isolated feature branches.
2. Recover/confirm the business schema baseline and resolve the three approval items.
3. Design the corrected schema and deletion contract.
4. Implement the local single-user prototype with explicit confirmation and privacy controls.
5. Add reproducible tests and run them from the committed source.
6. Request independent review; only then present a merge/release decision to leader.

**Current status:** schema execution PASS; adversarial isolation audit FAIL; authoritative schema mapping BLOCKED; real-user MVP NOT READY.
