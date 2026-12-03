# FNIDO MVP Candidate Source Re-audit — 2026-12-03

**Purpose:** distinguish the archived runnable prototype from the current GitHub repository, and record a fresh execution of the isolated candidate tests.

## 1. Source provenance and repository boundary

The runnable four-table candidate is present in the Library as an archived package, not yet in the GitHub repository.

- Original candidate: `FNIDO_MVP_P1-6_独立验收候选_20261128.zip`
- Original package SHA-256: `d873aed0d3a7080bf03cfc0cf9250f8aacff1984d2766662bfd60a0c5b0b1ac6`
- Isolated patch package: `FNIDO_P1-6_FN-FIX-001_隔离修复候选_20261130.zip`
- Isolated patch package SHA-256: `795968699d06e3d29cb298748d57dfe86ff8342aff22ebfe4f1e0df4fa176527`

The patch package contains the application source and a synthetic-database acceptance script. Its bundled operational logs and runtime result files are deliberately not treated as source files for import.

A direct GitHub contents check on `feature/mvp-t0` found the README skeleton but returned 404 for `backend/db.py`, `backend/main.py`, `backend/models.py`, `backend/context.py`, `requirements.txt`, and `tests/test_db.py`. Therefore, the app source is not present in the current product repository branch. PR #2's audit report describes the archived candidate, not code already committed to GitHub.

## 2. Fresh isolated test run

The patched archive was extracted to a temporary workspace. The committed-in-archive script was executed directly:

```text
python tests/test_isolated_acceptance.py
```

Environment:
- Python 3.13.5
- SQLite 3.46.1
- FastAPI 0.128.2
- Starlette 0.50.0
- httpx 0.28.1

Result:
- **31/31 PASS**
- **Exit code 0**
- Database: fresh synthetic temporary SQLite file
- Test keys: `FAKE_TEST_KEY_*` only

The checks cover settings response redaction, health-path redaction, page/static routes, basic memory create/read/list/search, context assembly, Markdown/JSON export, versioned update, stale-version rejection, and archive behavior.

Runner note: this script is a direct-execution acceptance script that raises `SystemExit` at module end. Running it through pytest causes pytest collection to report an internal error after the script itself prints 31/31; the supported and successful invocation for this artifact is the direct Python command above. This re-audit does not relabel it as a pytest suite.

## 3. Confirmed remaining product gaps

| Area | Current candidate behavior | Release implication |
|---|---|---|
| Data model | 4 tables: memories, memory_versions, context_generations, settings | Not the 10-table FN-DATA-001 model |
| Identity | No account/authentication or user_id isolation | Local single-user prototype only |
| Save sovereignty | API writes immediately; no explicit user-confirmation step before save | Does not yet meet the FNIDO write-after-confirmation principle |
| Delete | DELETE changes status to `archived` | Not permanent content erasure |
| API key | GET response no longer returns key; key remains stored in local SQLite settings | Response-leak fix does not provide encryption-at-rest |
| AI call | Context builder uses template assembly; `used_llm=false` | Configured endpoint does not mean model integration is implemented |
| GUI | HTTP/TestClient route checks only | No browser click-through acceptance |
| Test coverage | 31 synthetic checks rerun here | Does not prove ten-table isolation, real DB migration, or full P1-6 suite |

## 4. Safe next step

Import the curated application source to a dedicated feature branch only, excluding:
- `__pycache__` and compiled bytecode;
- `data/`, SQLite files and sidecars;
- operational logs and runtime result dumps;
- real-user exports, secrets, and credentials.

The import must be labelled **local-only prototype / not release-ready**. Keep the ten-table schema, permanent deletion, and account isolation as separate gated work. Do not migrate or overwrite any database. Do not merge to `main` or deploy publicly on the strength of this 31/31 result.

**Status:** archived source recovered; isolated acceptance rerun PASS; source not yet imported to GitHub; product release remains BLOCKED.
