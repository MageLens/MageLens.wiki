[← Roadmap](Roadmap)

**Status: Discovery completed. Support for [tester-army/e2e](https://github.com/tester-army/e2e) is not planned.**

## Decision

MageLens will not weaken tests by adopting non-deterministic approaches. For this reason, a dedicated tester-army/e2e integration, including its associated compatibility and telemetry investigation and implementation, is not planned.

Traditional linear E2E tests remain the intended approach for release testing.

## Scope

This decision closes this discovery item; it does not mean tester-army/e2e integration has been implemented or qualified. MageLens can continue its independent [telemetry and performance auditing](Telemetry-and-Performance) work without adopting approaches that weaken test reliability.
