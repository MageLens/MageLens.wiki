[← Roadmap](Roadmap)

**Status:** Planned  
**Priority:** High  
**Initiative:** OSS-02

## Motivation

Developers need to understand what tests exercised in a particular change without manually inspecting entire reports.

## Goals

- Compare a Git diff with source-validated coverage evidence.
- Identify changed eligible points that executed, remained uncovered or could not be measured.
- Link changed points to observed covering tests when attribution exists.
- Provide bounded SQLite/CLI queries for humans and agents.

## Acceptance criteria

- Identify the tested revision, comparison base, source identity and coverage scope.
- Preserve each collector's measurement semantics, including distinct PHP, JavaScript, template and DOM evidence.
- Do not interpret unsupported syntax, absent collectors or non-executable changes as successfully covered.
- Explain limitations for configuration, dependency and other changes without reliable execution mappings.
- Distinguish selected-suite evidence from full-suite evidence, and expose collection completeness.
- Return observed covering tests only where test/attempt attribution was actually collected.

## Dependencies and related work

This extends the changed-code queries already specified in [Machine readable reports](Machine-readable-reports); use that versioned schema and bounded CLI rather than defining a competing export or query interface. [Per-test full-stack coverage](https://github.com/MageLens/MageLens/wiki/Per%E2%80%90Test-Full%E2%80%90Stack-Coverage) enables test links, while [failed-run diagnostics](Coverage-Diagnostics-for-Failed-Runs) supplies explicit partial-evidence states.

## Nuances

Diff reporting is factual execution evidence, not an automatic safety guarantee or risk-ranking engine. An executed changed point does not establish that its result was asserted. Unmeasured changes must remain visible even when no reliable executable-point mapping exists.

Git diff coverage and direct factual lookups remain OSS. MageLens Commerce may add managed analysis, historical selection and PR policies through separately validated integrations.
