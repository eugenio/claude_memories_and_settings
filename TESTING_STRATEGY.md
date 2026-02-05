# TESTING STRATEGY — Universal Development Standards

> **Append to CLAUDE.md or place in .claude/settings.md**
> Applies to ALL projects unless explicitly overridden by project-specific config.
> Final target: **≥98% coverage across every test category.**

---

## Core Principle

Every code change MUST include corresponding tests. No merge is accepted without meeting the stage-appropriate coverage gates below. Coverage is tracked **per-category** — a module at 99% unit coverage but 40% integration coverage is a failure. Claude Code must refuse to mark a task as complete if the relevant coverage gates are not met.

---

## Test Categories

### Category Definitions

| ID | Category | What It Validates | Isolation Level |
|---|---|---|---|
| UT | **Unit** | Single function/class logic, edge cases, error paths | Full isolation — all external deps mocked |
| IT | **Integration** | Module interactions, I/O boundaries, API contracts | Partial — real adapters, test databases/fixtures |
| E2E | **End-to-End** | Complete user workflows through the full stack | None — production-like environment |
| RT | **Regression** | No existing behavior broken by new changes | Full suite re-run (UT + IT + E2E) |
| PT | **Property-Based** | Invariants hold across randomized input spaces | Same as UT but with generated inputs |
| MT | **Mutation** | Test suite actually catches real bugs (test quality) | Synthetic faults injected into source |
| PF | **Performance** | Latency, throughput, memory within acceptable bounds | Benchmarked against baselines |
| ST | **Security** | No known vulnerabilities, injection paths, auth bypasses | SAST + DAST + dependency audit |
| CT | **Contract** | API producers and consumers agree on interface shape | Pact/schema validation between services |
| SM | **Smoke** | Critical paths alive after deployment | Minimal post-deploy health checks |

### Tooling Reference (adapt per language)

| Category | Python | JavaScript/TypeScript | General |
|---|---|---|---|
| UT | `pytest` + `pytest-cov` + `unittest.mock` | `vitest` / `jest` | Any xUnit framework |
| IT | `pytest` + real fixtures / `testcontainers` | `supertest` + `testcontainers` | Docker-based fixtures |
| E2E | `playwright` / `selenium` | `playwright` / `cypress` | Browser or API-level |
| PT | `hypothesis` | `fast-check` | QuickCheck-family |
| MT | `mutmut` / `cosmic-ray` | `stryker` | — |
| PF | `pytest-benchmark` / `locust` | `k6` / `autocannon` | `wrk`, `hey` |
| ST | `bandit` + `safety` + `pip-audit` | `npm audit` + `eslint-plugin-security` | `trivy`, `semgrep`, `OWASP ZAP` |
| CT | `pact-python` / JSON Schema | `pact-js` | OpenAPI / AsyncAPI validation |
| SM | `pytest -m smoke` | tagged test subset | curl / httpie health scripts |

---

## Development Stages & Coverage Gates

### Stage 0 — Project Bootstrap

**Trigger:** Repository initialization, scaffolding, CI skeleton.

| Obligation | Detail |
|---|---|
| CI pipeline | Configure test runner, coverage reporter, linter in CI. All three must pass on every push. |
| Coverage tooling | Install and configure per-category coverage measurement. Coverage reports must be generated automatically. |
| Directory structure | Create `tests/unit/`, `tests/integration/`, `tests/e2e/`, `tests/property/`, `tests/performance/`, `tests/smoke/` (or language-idiomatic equivalent). |
| Baseline config | Create `pytest.ini` / `vitest.config.ts` / equivalent with strict settings: warnings as errors, no unhandled exceptions silently passing. |
| Pre-commit hooks | Linting + formatting + unit test subset on every commit. |

**Gate:** CI green with skeleton test. No coverage threshold yet — but infrastructure must be proven working.

---

### Stage 1 — Core Development (MVP / Feature Build)

**Trigger:** Active feature development, new modules being written.

| Category | Minimum Coverage | Obligation |
|---|---|---|
| UT | **80%** | Every public function/method has at least: 1 happy path, 1 edge case, 1 error path test. |
| IT | **60%** | Every I/O boundary (DB, filesystem, network, external API) has at least one integration test with real fixtures. |
| RT | **Pass** | Full `UT + IT` suite must pass before any merge to main/develop. |
| SM | **Critical paths** | Identify and test top 3-5 critical user paths as smoke tests. |
| ST | **Audit clean** | Zero known HIGH/CRITICAL vulnerabilities in dependencies. SAST scan enabled. |

**Forbidden:**
- Merging code with `# pragma: no cover` on non-trivial logic.
- Skipping tests with `@pytest.mark.skip` without a linked issue/ticket.
- Mocking the unit under test itself.

**Gate:** CI enforces UT ≥80%, IT ≥60%, zero HIGH/CRITICAL security findings. Merge blocked otherwise.

---

### Stage 2 — Feature Complete / Pre-Release Hardening

**Trigger:** All planned features implemented, entering stabilization.

| Category | Minimum Coverage | Obligation |
|---|---|---|
| UT | **90%** | All branches covered. Missing coverage must be justified in code review. |
| IT | **80%** | All module boundaries tested. Error propagation across boundaries verified. |
| E2E | **70%** | All primary user workflows automated. Flaky tests quarantined and tracked. |
| PT | **Key modules** | Property tests on all pure functions, parsers, serializers, validators, and data transformations. Minimum 100 examples per property. |
| MT | **≥70% mutation score** | Run mutation testing on core business logic modules. Surviving mutants must be triaged: kill or justify. |
| PF | **Baselined** | Performance benchmarks established for critical paths. No regression >10% from baseline tolerated. |
| ST | **Full scan** | SAST + dependency audit + secrets scanning. DAST on exposed endpoints if applicable. |
| CT | **All APIs** | Contract tests for every inter-service or public API boundary. Schema validation on all request/response pairs. |
| SM | **All critical + secondary** | Smoke suite expanded to cover all critical and secondary user paths. |

**Forbidden:**
- E2E tests that depend on sleep/timers instead of proper waits/assertions.
- Performance tests without defined acceptance thresholds.
- Ignoring surviving mutants without documented justification.

**Gate:** CI enforces all minimums. Release candidate blocked if any category below threshold.

---

### Stage 3 — Production Release

**Trigger:** Release candidate approved, deploying to production.

| Category | Minimum Coverage | Obligation |
|---|---|---|
| UT | **≥98%** | Residual uncovered lines require written justification (platform-specific, unreachable defensive code, etc.). |
| IT | **≥95%** | All error/retry/timeout paths at I/O boundaries covered. |
| E2E | **≥90%** | Full workflow coverage including error states, edge cases, concurrent usage scenarios. |
| PT | **All transformations** | Every data transformation, parser, codec, serializer covered by property tests. |
| MT | **≥80% mutation score** | Surviving mutants documented. False positives from equivalent mutants excluded. |
| PF | **No regressions** | All benchmarks within ±5% of baseline. Load test at 2× expected peak. |
| ST | **Zero HIGH/CRITICAL** | Full SAST + DAST + dependency audit + SBOM generated. Penetration test on exposed surfaces if applicable. |
| CT | **100% API surface** | All public contracts tested and versioned. Breaking change detection automated. |
| SM | **Post-deploy gate** | Smoke suite runs automatically post-deploy. Rollback triggered on failure. |
| RT | **Full pass** | Complete UT + IT + E2E + PT suite green. Zero skipped tests without linked justification. |

**Gate:** All thresholds met. SBOM and test reports archived as release artifacts.

---

### Stage 4 — Maintenance & Evolution (Ongoing)

**Trigger:** Post-release, continuous development.

| Category | Target | Obligation |
|---|---|---|
| UT | **≥98%** | Every bugfix includes a regression test that fails before the fix and passes after. |
| IT | **≥95%** | New integrations tested before merge. Deprecated integrations have removal tests. |
| E2E | **≥90%** | Flaky test budget: max 2% of E2E suite. Flaky tests fixed within 1 sprint or quarantined. |
| PT | **Expanding** | New properties added for every new pure function or data transformation. |
| MT | **≥85% mutation score** | Quarterly mutation testing runs. Score must not decrease between runs. |
| PF | **Monitored** | Performance benchmarks run weekly in CI. Alerts on >5% regression. |
| ST | **Continuous** | Dependency audit on every CI run. Monthly DAST scan. |
| CT | **Maintained** | Contract tests updated with every API change. Backward compatibility verified. |

**Forbidden:**
- "We'll add tests later" — every PR must maintain or improve coverage.
- Disabling coverage enforcement in CI, even temporarily.
- Removing tests to make the build pass.

---

## Coverage Measurement Rules

1. **Coverage means branch coverage**, not just line coverage. A file with all lines hit but half the branches missed is not fully covered.
2. **Exclude only generated code** (protobuf stubs, ORM migrations, auto-generated bindings) from coverage metrics. Everything else counts.
3. **Test code itself is not counted** toward coverage percentages.
4. **Coverage ratchet:** Coverage can only go up. CI must fail if a commit decreases any category's coverage by more than 0.5% without explicit justification.
5. **Dead code is not an excuse.** If code is unreachable, delete it. Don't use it to inflate coverage.

---

## CI Pipeline Integration

```yaml
# Conceptual pipeline stages — adapt to your CI system (GitHub Actions, GitLab CI, Jenkins, etc.)

stages:
  - lint          # Static analysis, formatting, type checking
  - test-unit     # UT + PT — fast, runs on every push
  - test-integration  # IT — runs on every push to main/develop, optional on feature branches
  - test-e2e      # E2E — runs on merge requests and nightly
  - test-mutation  # MT — runs nightly or weekly
  - test-security  # ST — runs on every push (audit) + weekly (DAST)
  - test-performance  # PF — runs nightly against baselines
  - smoke         # SM — runs post-deploy
  - report        # Aggregate coverage, archive artifacts

# Coverage enforcement (conceptual)
coverage-gate:
  unit:
    stage-1: 80
    stage-2: 90
    stage-3: 98
  integration:
    stage-1: 60
    stage-2: 80
    stage-3: 95
  e2e:
    stage-2: 70
    stage-3: 90
  mutation:
    stage-2: 70
    stage-3: 80
```

---

## Claude Code Behavioral Rules

When writing or modifying code, Claude Code MUST:

1. **Write tests alongside implementation** — never defer test writing to a separate step.
2. **Run the relevant test suite** before declaring a task complete.
3. **Report coverage delta** — state what changed and whether gates are still met.
4. **Refuse to skip tests** unless the user explicitly overrides with a documented reason.
5. **Flag coverage debt** — if a change introduces uncovered code that cannot be immediately tested (e.g., hardware-dependent path), log it as a TODO with category tag: `# TODO(testing/IT): add integration test when hardware fixture available`.
6. **Prefer deterministic tests** — no random seeds without fixing, no time-dependent assertions without mocking clocks, no network calls without fixtures or mocks.
7. **Structure tests with Arrange-Act-Assert** (or Given-When-Then) — every test must have a clear setup, invocation, and verification phase.
8. **Name tests descriptively** — `test_calibrate_returns_capped_value_when_dicom_boost_exceeds_threshold` not `test_calibrate_3`.
9. **One assertion per logical concept** — multiple asserts are fine if they verify one behavior. Multiple unrelated behaviors in one test are not.
10. **Test failure messages must be diagnostic** — a failing test should tell you what went wrong without reading the source.

---

## Stage Progression Checklist

Use this to determine current project stage and applicable gates:

```
[ ] Stage 0: CI runs, coverage tooling configured, test dirs exist
[ ] Stage 1: UT ≥80%, IT ≥60%, SAST clean, smoke tests on critical paths
[ ] Stage 2: UT ≥90%, IT ≥80%, E2E ≥70%, MT ≥70%, PT on key modules, PF baselined
[ ] Stage 3: UT ≥98%, IT ≥95%, E2E ≥90%, MT ≥80%, ST full, CT 100%, SM post-deploy
[ ] Stage 4: All Stage 3 gates maintained, ratchet enforced, quarterly MT runs
```

When unsure of current stage, ask. When a task would cause a gate violation, warn before proceeding.
