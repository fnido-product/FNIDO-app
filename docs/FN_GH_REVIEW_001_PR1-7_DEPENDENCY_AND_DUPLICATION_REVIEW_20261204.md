# FNIDO PR #1–#7 Dependency and Duplication Review

- Document ID: FN-GH-REVIEW-001
- Review date: 2026-12-04
- Status: read-only review; recommendations only
- Repository: allpasssy/FNIDO-app
- Review branch base: `feature/mvp-t0` at `c7d05a24c5b0cd19b4dee698079d6e8f29e5b7db`
- No PR was merged, closed, edited, or approved during this review.

## 1. Executive result

The seven open PRs are not seven independent merge candidates. They form two dependency layers:

1. PR #1 proposes the repository skeleton and V1 product boundary on top of `main`.
2. PRs #2–#7 all target `feature/mvp-t0`, whose recorded base SHA is PR #1's head commit `c7d05a24c5b0cd19b4dee698079d6e8f29e5b7db`.

Therefore PR #2–#7 should not be merged directly into `main` ahead of the repository-skeleton decision. First review and decide PR #1; then review the feature-branch documentation as a coherent stack.

## 2. Verified PR inventory

| PR | Target | Changed files | Review finding | Recommendation |
|---|---|---:|---|---|
| #1 Repository skeleton | `main` | 7 | Establishes the product repository boundary, single-user MVP scope, and directory/security conventions. It explicitly says no runnable product code exists yet. | First in dependency order; review README and placeholder/data rules before any merge decision. |
| #2 MVP baseline and schema safety audit | `feature/mvp-t0` | 3 | High-value baseline audit. Records ten-table DDL isolation defects and accurately limits the 31/31 four-table candidate result to that isolated candidate. | Keep as a core audit record; cross-link later audits rather than duplicate conclusions. |
| #3 H1 user validation plan | `feature/mvp-t0` | 1 | Independent research plan; explicitly NOT TESTED and does not claim user research or H1 validation has occurred. | Keep as a separate product-validation workstream. Do not call it validation results. |
| #4 SEC-002 evidence boundary | `feature/mvp-t0` | 1 | Its sole file is byte-identical to the same file in PR #5 (same blob SHA: `dd06893ecc3c3ca2d5cf412e22794fb2a4e28e3f`). | Duplicate delivery. Prefer retaining the copy delivered by #5 if #5 is accepted; only then consider closing #4. No automatic close. |
| #5 V1.2 66-case coverage spec | `feature/mvp-t0` | 2 | Includes the same SEC-002 evidence-boundary document as #4 plus the distinct 66-case coverage specification. The coverage document is a test specification, not executed test evidence. | Retain as the canonical package for evidence-boundary + coverage specification, subject to content review. |
| #6 SQL V1.1 vs SEC-002 model alignment audit | `feature/mvp-t0` | 1 | Adds an important static comparison: 72/72 was run against a separately authored, strengthened harness, not the original handoff DDL. | Keep; link it from #2 and #5 as the detailed source-to-harness comparison. |
| #7 Ten-table reconstruction and relationship review | `feature/mvp-t0` | 5 | New reconstruction proposal, relationship audit, K-1/K-2/K-3 ledger, deletion matrix, and SQLite regression specification. Clearly states original FN-DATA-001 V1.1 is not recovered and decisions are unapproved. | Keep Draft for review; do not treat as approved schema or executable SQL. |

## 3. Dependency and overlap findings

### 3.1 PR #1 is the base decision

The current `main` README is only a two-line placeholder. PR #1's README supplies the actual V1 product boundary:

- Personal context manager for individuals and small AI users.
- MVP: manual memory entry, user-confirmed save, view/edit/delete, task recall with sources, explicit Not Found, copyable context, Markdown/JSON export.
- Explicitly excludes enterprise permissions, multi-tenant security commitments, MCP, cloud vector databases, and complex connectors.
- States the repository is a skeleton and contains no runnable product code.

PR #1 body records leader approval for the repository skeleton task, but the PR itself remains open and unmerged. The README scope is a planning boundary, not implemented functionality.

### 3.2 PR #4 is duplicated inside PR #5

The evidence-boundary file has identical blob SHA in both PRs. This is a confirmed exact duplicate, not merely similar subject matter. PR #5 also carries a separate 66-case test-spec document. Avoid accepting two copies of the same evidence-boundary document into the branch history.

### 3.3 PR #2 and PR #6 are complementary, not exact duplicates

- #2 is the broad MVP baseline/schema safety audit and includes application-level readiness gaps.
- #6 specifically compares the original SQL handoff with the independently authored SEC-002 harness and explains why the 72/72 result cannot be attributed to the original DDL.

Keep both if their scope remains clear; cross-reference rather than repeat long findings.

### 3.4 PR #5 and PR #7 are sequential review material

- #5 maps the 66 proposed acceptance cases to existing evidence and missing tests.
- #7 adds field reconstruction, relationship constraints, deletion impact, and decision preparation.
- Neither proves the 66 cases have been executed. Neither approves the ten-table design.

## 4. Recommended review sequence

1. **PR #1:** Review and decide the repository skeleton and V1 boundary first.
2. **PR #2:** Establish the current product/schema readiness baseline.
3. **PR #6:** Confirm the exact difference between the original SQL handoff and the regression harness.
4. **PR #5:** Review coverage mapping and missing acceptance tests; treat all unexecuted cases as specifications only.
5. **PR #7:** Review reconstruction labels, relationship proposal, deletion matrix, and K-1/K-2/K-3 decision requirements.
6. **PR #3:** Run H1 research independently; keep status NOT TESTED until real participant evidence exists.
7. **PR #4:** Resolve as duplicate only after PR #5's corresponding file is accepted.

This is a review order, not a merge authorization. PRs may remain open until their evidence and scope are accepted.

## 5. Product and technical release gates

The following remain blockers for any real-user release:

- No runnable product code is currently established in the repository skeleton.
- The historical four-table candidate is not the same thing as code currently present on the GitHub product branch.
- The 31/31 four-table result applies only to the recovered isolated candidate and synthetic checks.
- The original ten-table handoff has demonstrated relationship-isolation defects in static/adversarial review.
- SEC-002 72/72 is evidence for its separate temporary test model, not proof that the original DDL or application is secure.
- Original FN-DATA-001 V1.1 remains NOT FOUND; reconstruction is not an authoritative replacement.
- K-1, K-2, K-3 remain unapproved.
- Delete semantics, source retention, logs, exports, backups, and external copies need an approved policy.
- User-confirmed write, actual application behavior, authentication boundary, and API/UI tests must be verified in committed source before release claims.

## 6. Actions intentionally not taken

- No PR was merged or closed.
- No review approval was submitted.
- No branch was pushed to `main`.
- No product source, schema, database, or user data was changed.
- No migration, deployment, or production operation was performed.

## 7. Next action

After leader review, the safest next repository action is to resolve PR #1's base/scope decision, then consolidate the duplicate evidence-boundary document so only one canonical copy remains in the feature stack. Keep all schema and migration decisions blocked until the authoritative baseline and K-1/K-2/K-3 approvals are resolved.
