[← Roadmap](Roadmap)

**Status:** Planned  
**Format:** SQLite

## Motivation

The HTML reports are designed for humans. Developers and AI agents need direct access to precise coverage evidence without parsing HTML or loading entire reports into context. Selective queries should reduce token consumption, repeated discovery, and interpretation errors.

## Goals

- Generate one portable SQLite report per run.
- Let developers and agents investigate coverage gaps, inspect files and modules, and review changed code through deterministic queries.
- Provide documented SQL views and a small CLI returning concise text or TSV. No separate AI JSON export is required.

## Acceptance criteria

- Export a self-contained `coverage/report.sqlite` from merged coverage evidence for Cypress and Playwright.
- Use a documented, versioned schema recording run identity, source revision and hashes, scope, exclusions, test outcome, and collector completeness.
- Expose file totals and exact eligible coverage points, including unexecuted files, mapped to original source locations.
- Provide views for run summary, file coverage, uncovered points, and measurement limitations.
- Support changed-code queries when a matching Git diff is supplied.
- Provide read-only SQL access and CLI commands for common investigations, with bounded results, stable ordering, pagination, and explicit truncation.
- Verify consistency with existing coverage evidence, including zero-hit files, unsupported constructs, incomplete collection, and source mismatches.
- Document example queries and measure export overhead, query latency, and agent efficiency through correctness, total tokens, and retrieval calls.

## Nuances

- Keep PHP lines, JavaScript statements and branches, template execution, and DOM presence distinct.
- Distinguish **uncovered**, **unsupported**, **excluded**, and **unknown**. Missing or incomplete evidence must never become zero coverage.
- Execution does not prove assertions or correctness. Expose hit counts and test-to-code relationships only where actually collected.
- Validate source identity before interpreting locations or comparing runs; regression claims require compatible scope and measurements.
- Build and finalize the database after collection and merging. Avoid database writes during PHP requests or concurrent shards writing to one report.
- MCP integration and migrating the HTML renderer to SQLite are follow-ups. Managed historical analytics belongs to MageLens Commerce; deterministic inspection and comparison of retained evidence remain available in OSS.

## Dependencies and related work

- [Per-test full-stack coverage](https://github.com/MageLens/MageLens/wiki/Per%E2%80%90Test-Full%E2%80%90Stack-Coverage) supplies collected test, attempt, request and browser-context relationships. Aggregate data stored in SQLite cannot reconstruct ownership; expose factual lookups only where attribution exists.
- [Change-aware coverage](https://github.com/MageLens/MageLens/wiki/Change%E2%80%90Aware-Coverage) extends the changed-code query requirement above, reusing this schema and CLI. Record comparison base and tested revision, and distinguish selected-suite from full-suite evidence.
- [Coverage diagnostics for failed runs](Coverage-Diagnostics-for-Failed-Runs) extends export to available observations from unsuccessful runs. Keep test outcomes independent from complete, partial, invalid or unavailable collector evidence. Diagnostic export must not bypass successful report or badge publication gates.
- [CLI/background collection](CLI-and-Background-Process-Coverage), [validated shard merging](Parallel-Coverage-Collection-and-Merging) and [optional PHP branch coverage](Advanced-PHP-Branch-Coverage) contribute explicit provenance, scope and capability metadata through versioned contracts.
- [XML configuration](XML-Configuration-Coverage) and [EAV usage](EAV-Attribute-Usage-Coverage) remain distinct evidence dimensions; retain test and attempt identity when supported.

Portable SQLite export, raw evidence, ordinary deterministic queries and direct factual test-to-code lookups remain OSS for developers and external agents. MageLens Commerce adds managed workflows and optimization, without restricting that evidence access. Integration requires versioned contracts and separate validation; a planned OSS collector does not establish an available Commerce feature.

