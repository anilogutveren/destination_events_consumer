<!--
Sync Impact Report
- Version change: 0.0.0 → 1.0.0
- Modified principles: N/A (initial creation)
- Added sections: Core Principles (5), Performance Standards, Development Workflow, Governance
- Removed sections: None
- Templates requiring updates:
  - .specify/templates/plan-template.md ✅ (Constitution Check section already references constitution)
  - .specify/templates/spec-template.md ✅ (Success Criteria aligns with performance/UX principles)
  - .specify/templates/tasks-template.md ✅ (Test phases align with testing standards principle)
- Follow-up TODOs: None
-->

# Destination Events Consumer Constitution

## Core Principles

### I. Code Quality First

All code MUST be clean, readable, and maintainable above all other concerns. Concrete rules:

- Functions MUST have a single responsibility and be no longer than 40 lines (excluding data declarations)
- Cyclomatic complexity per function MUST NOT exceed 10
- All public interfaces MUST have type annotations (or equivalent static typing)
- Dead code, commented-out code, and unused imports MUST be removed before merge
- Code duplication (3+ identical blocks) MUST be refactored into shared abstractions
- Naming MUST be descriptive and domain-aligned; no abbreviations unless universally understood (e.g., `id`, `url`)

### II. Testing Standards (NON-NEGOTIABLE)

Every feature and bug fix MUST include tests that prove correctness. Testing is a gate, not an afterthought.

- Unit tests MUST cover all business logic with ≥80% branch coverage
- Integration tests MUST verify all external service boundaries (databases, APIs, message queues)
- Contract tests MUST exist for every public API and event schema
- Tests MUST be deterministic: no flaky tests permitted in the main branch
- Test names MUST describe the scenario and expected outcome (e.g., `test_expired_event_is_rejected_with_error`)
- Red-Green-Refactor: tests MUST fail before implementation passes them

### III. User Experience Consistency

All consumer-facing behavior MUST be predictable, documented, and uniform across the system.

- Error responses MUST follow a single, documented schema with actionable messages
- Event processing MUST be idempotent: reprocessing the same event MUST produce the same outcome
- Behavioral changes MUST NOT break existing consumers without a versioned migration path
- Logging and observability MUST provide enough context to diagnose issues without accessing source code
- All user-facing configuration MUST have sensible defaults and validation with clear error messages on misconfiguration

### IV. Performance Requirements

The system MUST meet defined performance targets under expected and peak load conditions.

- Event processing latency MUST remain below 200ms at p95 under normal load
- Throughput MUST sustain at least 1,000 events/second per consumer instance
- Memory usage per instance MUST NOT exceed 512MB under steady-state operation
- No unbounded growth: all buffers, caches, and queues MUST have defined size limits
- Database queries MUST complete within 50ms at p95; queries exceeding this MUST be optimized or cached
- Graceful degradation: under backpressure, the system MUST shed load predictably (e.g., backoff, circuit-break) rather than crash

### V. Simplicity and Maintainability

Complexity MUST be justified. The simplest solution that meets requirements is the correct one.

- YAGNI: features MUST NOT be built speculatively; implement only what is needed now
- Dependencies MUST be evaluated for maintenance burden; prefer standard library solutions when equivalent
- Architectural decisions MUST be documented with rationale (ADRs or inline) when non-obvious
- Configuration MUST NOT replace code logic; feature flags are acceptable only for rollout, not permanent branching

## Performance Standards

| Metric | Target | Measurement Point |
|--------|--------|-------------------|
| Event processing latency (p95) | < 200ms | End-to-end from receipt to acknowledgment |
| Event processing latency (p99) | < 500ms | End-to-end from receipt to acknowledgment |
| Throughput per instance | ≥ 1,000 events/sec | Sustained over 5-minute window |
| Memory (steady-state) | ≤ 512MB | RSS after 1 hour of sustained load |
| Startup time | < 5s | Cold start to accepting events |
| Recovery time | < 30s | From failure detection to resumed processing |

Performance benchmarks MUST be run as part of CI on changes to critical paths. Regressions that breach targets MUST block merge.

## Development Workflow

### Quality Gates (in order)

1. **Static Analysis**: Linting, type checking, and formatting MUST pass with zero warnings
2. **Unit Tests**: All unit tests MUST pass
3. **Integration Tests**: All integration tests MUST pass against real (or containerized) dependencies
4. **Contract Tests**: Schema compatibility MUST be verified for event contracts
5. **Performance Check**: Benchmarks MUST not regress beyond 10% of baseline on critical paths
6. **Code Review**: At least one approving review from a team member with domain context

### Merge Requirements

- All quality gates MUST pass before merge to main
- PRs MUST be scoped to a single logical change (one feature, one fix, one refactor)
- Commit messages MUST follow conventional commits format
- No force-pushes to main; history MUST be preserved

## Governance

This constitution supersedes all ad-hoc practices and individual preferences. It defines the non-negotiable standards for this project.

- **Amendments** require: (1) a documented proposal with rationale, (2) team review, (3) updated version number following semver
- **Compliance**: all PRs and code reviews MUST verify adherence to these principles
- **Violations**: justified violations MUST be documented inline with rationale and tracked for future resolution
- **Precedence**: when principles conflict, priority order is: Correctness > Performance > Simplicity > Convenience

**Version**: 1.0.0 | **Ratified**: 2026-06-05 | **Last Amended**: 2026-06-05
