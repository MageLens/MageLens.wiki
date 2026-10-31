**Status:** Planned  
**Format:** SQLite

## Motivation

The HTML reports are designed for humans. AI agents need direct access to precise coverage evidence without parsing HTML or loading entire reports into context. Selective queries should reduce token consumption, repeated discovery, and interpretation errors.

## Goals

- Generate one portable SQLite report per run.
- Let agents investigate coverage gaps, inspect files and modules, and review changed code through deterministic queries.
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
- MCP integration, historical analytics, and migrating the HTML renderer to SQLite are follow-ups.