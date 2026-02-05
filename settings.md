# TESTING & DEVELOPMENT STRATEGY — Universal Standards

> **Append to CLAUDE.md or place in .claude/settings.md**
> Applies to ALL projects unless explicitly overridden by project-specific config.
> Final target: **≥98% coverage across every test category.**
> Mandatory methodology: **TDD (Test-Driven Development) + Agile (Scrum/Kanban)**

---

## Core Principles

1. **TDD is non-negotiable.** Every unit of production code is born from a failing test. The Red-Green-Refactor cycle is the atomic unit of work, not a suggestion.
2. **Agile structures the rhythm.** Sprints, standups, retrospectives, and backlog grooming are the delivery framework. Testing obligations map directly to Agile ceremonies.
3. **Coverage is per-category.** A module at 99% unit coverage but 40% integration coverage is a failure. Claude Code must refuse to mark a task as complete if the relevant coverage gates are not met.
4. **No merge without gates.** Every merge request must meet the stage-appropriate thresholds below.
5. **Atomic commits tell the story.** Every file is committed separately or in logical chunks. The git history is a readable narrative of decisions, not a monolithic dump. Git-Guardian hooks enforce this discipline automatically.

---

## TDD — Mandatory Workflow

### The Red-Green-Refactor Cycle

Every piece of functionality follows this sequence. No exceptions.

```
┌─────────────────────────────────────────────────────────┐
│                                                         │
│   ① RED         Write a failing test that defines       │
│                 the expected behavior.                   │
│                 The test MUST fail. If it passes,        │
│                 either the test is wrong or the          │
│                 feature already exists.                  │
│                          │                              │
│                          ▼                              │
│   ② GREEN       Write the MINIMUM code to make          │
│                 the test pass. No optimization,          │
│                 no elegance, no future-proofing.         │
│                 Just make it green.                      │
│                          │                              │
│                          ▼                              │
│   ③ REFACTOR    Clean up implementation AND test.        │
│                 Extract abstractions, remove             │
│                 duplication, improve naming.             │
│                 All tests must stay green.               │
│                          │                              │
│                          ▼                              │
│                 Loop back to ① for next behavior.       │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

### TDD Granularity Rules

| Scope | TDD Applies? | How |
|---|---|---|
| New function/method | **Yes — always** | Write test for expected behavior → implement → refactor |
| New class/module | **Yes — always** | Start with the public interface test, build inward |
| Bugfix | **Yes — always** | Write a test that reproduces the bug FIRST, then fix. The test must fail before the fix and pass after. |
| Refactoring | **Partial** | Existing tests must pass before AND after. Add tests if refactoring reveals untested paths. |
| Spike / prototype | **No** | Spikes are throwaway. But spike code NEVER enters main — it must be rewritten via TDD. |
| Configuration / infra | **No** | But smoke tests must verify infra changes post-deploy. |

### TDD Anti-Patterns — Claude Code Must Reject These

- **Writing implementation first, then tests.** This is test-after, not TDD. The test must exist and fail before any production code.
- **Writing a test that passes immediately.** Either the test is wrong or you're testing existing code. Verify the RED phase.
- **Gold-plating in GREEN.** The GREEN phase writes minimal code. Elegance comes in REFACTOR.
- **Skipping REFACTOR.** Accumulated technical debt from skipping refactoring makes later TDD cycles painful. Refactor every cycle.
- **Testing private internals.** Test behavior through the public interface. Private methods are tested indirectly. If a private method is complex enough to need direct tests, it should be extracted into its own unit.
- **Giant test-then-giant-implementation.** TDD cycles should be small — minutes, not hours. If a test requires >50 lines of setup, the design needs decomposition.

---

## Commit Strategy — Atomic Commits & Git-Guardian

### Why Atomic Commits Matter for TDD + Agile

The Red-Green-Refactor cycle produces a natural commit rhythm. Each phase is a meaningful, self-contained change. Committing everything as a single blob destroys that traceability and makes bisecting, reverting, and reviewing exponentially harder.

Atomic commits are not just good hygiene — they are a **TDD requirement**. The git history must prove that:
1. The failing test was committed (RED)
2. The minimal implementation was committed (GREEN)
3. The cleanup was committed (REFACTOR)

If these three steps live in one commit, the TDD discipline is unverifiable.

### Commit Granularity Rules

| Change Type | Commit Strategy | Example Message |
|---|---|---|
| New test (RED phase) | **One commit per test file** or per logical test group | `test: add failing tests for UserService.validate()` |
| Implementation (GREEN phase) | **One commit per source file** modified to pass the test | `feat: implement UserService.validate() — passes validation tests` |
| Refactoring (REFACTOR phase) | **One commit per refactoring concern** (rename, extract, restructure) | `refactor: extract validation logic into ValidationRule base class` |
| Bugfix test + fix | **Two commits minimum**: test that reproduces, then the fix | `test: reproduce #142 — null input crashes validate()` then `fix(#142): handle null input in UserService.validate()` |
| Configuration / infra | **One commit per config file** or per logical config change | `chore: add pytest-cov to dev dependencies` |
| Documentation | **Separate commit**, never bundled with code changes | `docs: update API reference for validate() error codes` |
| Multi-file refactoring | **Chunk by logical unit** — files that must change together go in one commit, unrelated files get separate commits | `refactor: rename User → Account across model + repository + tests` |

### Chunking Heuristic

When deciding whether multiple files belong in one commit or separate commits, apply this decision tree:

```
Would File B break if committed without File A?
│
├── YES → Same commit (they are a logical unit)
│         Example: renaming a class across its definition + all imports
│
└── NO  → Separate commits (they are independent changes)
          Example: fixing a bug in module A and adding a feature to module B
```

**Maximum files per commit:** Aim for ≤5 files. If a commit touches >5 files, ask whether it can be decomposed. Exceptions: large renames, auto-formatted changes, dependency lock files.

### Commit Message Convention

Follow [Conventional Commits](https://www.conventionalcommits.org/) strictly:

```
<type>(<scope>): <short description>

[optional body — explain WHY, not WHAT]

[optional footer — references, breaking changes]
```

| Type | When | TDD Phase |
|---|---|---|
| `test:` | Adding or modifying tests | RED |
| `feat:` | New functionality that passes tests | GREEN |
| `fix:` | Bug fix that passes regression test | GREEN |
| `refactor:` | Code restructuring, no behavior change | REFACTOR |
| `chore:` | Build, CI, dependencies, config | — |
| `docs:` | Documentation only | — |
| `perf:` | Performance improvement (with benchmark proof) | REFACTOR |
| `style:` | Formatting, whitespace (no logic change) | REFACTOR |

### TDD Commit Sequence Example

A complete TDD cycle for a single feature produces this commit history (read bottom-to-top):

```
refactor(auth): extract token expiry check into dedicated method
feat(auth): implement JWT refresh token rotation
test(auth): add failing tests for JWT refresh token rotation
```

For a bugfix:

```
fix(auth#203): prevent token reuse after refresh
test(auth): reproduce #203 — reused refresh token accepted
```

### Git-Guardian Agent & Hooks

**All projects MUST install and use the Git-Guardian hooks** from the canonical hooks repository:

```
Repository: https://gitlab-runner.tail301d0a.ts.net/uge/claude-code-hooks
```

#### Installation

At project bootstrap (Stage 0), clone and configure the hooks:

```bash
# Clone hooks into project (as submodule or direct copy)
git submodule add https://gitlab-runner.tail301d0a.ts.net/uge/claude-code-hooks .githooks

# Configure git to use the hooks directory
git config core.hooksPath .githooks

# Verify hooks are active
ls -la .githooks/
```

If submodules are not viable (e.g., CI constraints), copy the hooks directly:

```bash
# Alternative: direct copy
git clone https://gitlab-runner.tail301d0a.ts.net/uge/claude-code-hooks /tmp/hooks
cp -r /tmp/hooks/hooks/* .git/hooks/
chmod +x .git/hooks/*
```

#### Hook Enforcement Points

The Git-Guardian hooks operate at these git lifecycle stages:

| Hook | Enforcement | Purpose |
|---|---|---|
| `pre-commit` | Before commit is created | Lint, format, type-check staged files. Reject commits with syntax errors or formatting violations. Verify commit is not a monolithic dump (file count check). |
| `commit-msg` | After message is written | Enforce Conventional Commits format. Reject malformed messages. Validate scope and type against project config. |
| `prepare-commit-msg` | Before editor opens | Auto-populate commit template with type/scope hints based on staged files. |
| `pre-push` | Before push to remote | Run unit test suite on changed files. Verify coverage gates. Reject push if tests fail or coverage decreases beyond threshold. |
| `post-commit` | After commit is created | Log commit metadata for TDD compliance tracking (test file timestamps vs. implementation file timestamps). |
| `post-merge` | After merge completes | Trigger full regression suite. Alert if dependency lock files changed (prompt `npm install` / `pip install`). |

#### Hook Priority vs. Other Rules

The Git-Guardian hooks are **complementary** to all other rules in this document. In case of conflict:

1. **Safety rules always win.** If a hook would block a critical security fix from being committed, the hook can be bypassed with `--no-verify` BUT the bypass must be documented in the commit message body: `[hook-bypass: reason]`.
2. **TDD rules take precedence over hook strictness.** If the RED phase requires committing a test that doesn't yet have an implementation (and a pre-push hook runs tests), the test commit should be pushed to a feature branch where the failing test is expected.
3. **Hook failures are bugs, not inconveniences.** If a hook produces false positives, fix the hook — do not habitually bypass it. File an issue on the hooks repo.
4. **CI is the final authority.** Hooks are a local safety net. CI pipeline gates are the authoritative enforcement. Hooks and CI must agree — if they diverge, align them.

#### Git-Guardian + Claude Code Integration

When Claude Code executes git operations, it MUST:

- **Respect all active hooks.** Do not use `--no-verify` unless explicitly requested by the user with a documented reason.
- **Stage and commit files individually or in logical chunks** following the granularity rules above.
- **Use Conventional Commits** for all commit messages.
- **After committing, verify hook output.** If a hook rejects the commit, diagnose and fix the issue — do not bypass.
- **On new project setup (Stage 0)**, automatically check for and install hooks from the canonical repository if the network allows.

### Anti-Patterns — Claude Code Must Reject These

- **`git add . && git commit -m "updates"`** — Never. Every file is staged deliberately. Every message follows convention.
- **`git commit --no-verify`** — Only with explicit user approval and `[hook-bypass: reason]` in the message body.
- **Mixing test and implementation in one commit** — Violates TDD traceability. Separate them.
- **Squashing TDD history on merge** — The RED → GREEN → REFACTOR sequence must remain visible. Use merge commits or rebase-preserve on the feature branch. Squash only if the team explicitly decides to (and documents why in the MR).
- **Committing generated files alongside source** — Lock files, build outputs, and generated code get their own commits (type: `chore:`).
- **Giant "WIP" commits** — If work is incomplete, use `git stash` or a WIP branch. Do not commit half-done code to a shared branch.

---

## Agile Framework — Mandatory Structure

### Supported Agile Variants

| Variant | When to Use | Sprint Length | Key Artifacts |
|---|---|---|---|
| **Scrum** | Teams ≥3 people, clear product backlog, predictable cadence needed | 1–4 weeks (2 weeks default) | Product Backlog, Sprint Backlog, Increment |
| **Kanban** | Solo dev / small teams, continuous flow, unpredictable work intake | No sprints — continuous | Board (To Do → In Progress → Review → Done), WIP limits |
| **Scrumban** | Hybrid — sprint structure with Kanban flow control | 1–2 weeks | Sprint Backlog + WIP limits + continuous prioritization |

Claude Code defaults to **Kanban** for solo projects and **Scrum** for team projects. Override explicitly if needed.

### Agile Ceremonies & Testing Integration

| Ceremony | Frequency | Testing Obligation |
|---|---|---|
| **Sprint Planning** / Backlog Grooming | Start of sprint | Every user story MUST have acceptance criteria written as testable statements BEFORE work begins. Estimate includes test writing time — not as separate task but as part of the story. |
| **Daily Standup** | Daily | Report blocked tests, flaky test count, coverage delta since yesterday. |
| **Sprint Review / Demo** | End of sprint | Demo includes test results dashboard. Coverage gates for current stage must be met for the sprint to be accepted. |
| **Retrospective** | End of sprint | Review: test quality (mutation score trends), flaky test budget, coverage debt, TDD discipline adherence. |
| **Backlog Refinement** | Mid-sprint | Write acceptance criteria for upcoming stories. Identify integration/E2E test needs early. |

### User Story → Test Mapping

Every user story follows this decomposition before any code is written:

```
User Story (Backlog Item)
│
├── Acceptance Criteria (written in Given-When-Then)
│   ├── AC1: Given X, When Y, Then Z        →  E2E test
│   ├── AC2: Given A, When B, Then C        →  E2E test
│   └── AC3: Edge case / error handling      →  E2E test
│
├── Technical Tasks (decomposed by developer)
│   ├── Task 1: Implement service method     →  Unit tests (TDD)
│   ├── Task 2: Add repository layer         →  Unit + Integration tests (TDD)
│   ├── Task 3: Wire API endpoint            →  Contract + Integration tests (TDD)
│   └── Task 4: Update UI component          →  Unit + E2E tests (TDD)
│
└── Definition of Done
    ├── All acceptance criteria have passing E2E tests
    ├── All technical tasks completed via TDD
    ├── Coverage gates for current stage met
    ├── Code reviewed
    ├── No new security findings
    └── Documentation updated if public API changed
```

### Definition of Done (Universal)

A story/task is DONE only when ALL of the following are true:

- [ ] All acceptance criteria have corresponding automated tests that pass
- [ ] Code was written via TDD (test committed before implementation in git history)
- [ ] **All commits are atomic** — one file or logical chunk per commit, Conventional Commits format, Git-Guardian hooks passed
- [ ] Coverage gates for current development stage are met (see below)
- [ ] No new `HIGH`/`CRITICAL` security findings introduced
- [ ] Code reviewed and approved (or self-reviewed with documented rationale for solo projects)
- [ ] Regression suite passes (no existing tests broken)
- [ ] Refactoring phase completed (no TODO-debt introduced without a tracked ticket)

### Agile Metrics to Track

| Metric | Purpose | Target |
|---|---|---|
| Velocity (story points / sprint) | Capacity planning | Stable ±15% across sprints |
| Escaped defects (bugs found post-sprint) | Quality signal | ≤1 per sprint at Stage 3+ |
| Flaky test rate | CI reliability | ≤2% of E2E suite |
| TDD compliance | Discipline | 100% for new code (verified via commit history) |
| Coverage delta per sprint | Progress tracking | Non-negative every sprint |
| Cycle time (Kanban) | Flow efficiency | Decreasing or stable |
| Lead time (idea → production) | End-to-end speed | Tracked, not targeted — used for forecasting |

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

**Agile:** Create product backlog. Define initial epics. Choose Scrum or Kanban. Set up board.

| Obligation | Detail |
|---|---|
| CI pipeline | Configure test runner, coverage reporter, linter in CI. All three must pass on every push. |
| Coverage tooling | Install and configure per-category coverage measurement. Coverage reports must be generated automatically. |
| Directory structure | Create `tests/unit/`, `tests/integration/`, `tests/e2e/`, `tests/property/`, `tests/performance/`, `tests/smoke/` (or language-idiomatic equivalent). |
| Baseline config | Create `pytest.ini` / `vitest.config.ts` / equivalent with strict settings: warnings as errors, no unhandled exceptions silently passing. |
| **Git-Guardian hooks** | **Install hooks from `https://gitlab-runner.tail301d0a.ts.net/uge/claude-code-hooks`.** Configure `git config core.hooksPath`. Verify all hooks are executable and active. This is a mandatory first step — no code is committed without hooks in place. |
| Pre-commit hooks | Linting + formatting + unit test subset on every commit (enforced by Git-Guardian). |
| Commit convention | Configure Conventional Commits enforcement via `commit-msg` hook. Verify rejection of malformed messages. |
| TDD verification | Configure CI to check that test files have commits timestamped before or simultaneous with their corresponding implementation files (optional but recommended). |
| Agile board | Board created with columns: Backlog → Ready (acceptance criteria written) → In Progress → In Review → Done. |
| Definition of Done | DoD documented and agreed upon by team. |

**Gate:** CI green with skeleton test. Board operational. Git-Guardian hooks verified active. No coverage threshold yet — but infrastructure must be proven working.

---

### Stage 1 — Core Development (MVP / Feature Build)

**Trigger:** Active feature development, new modules being written.

**Agile cadence:** Sprints running (or Kanban flow established). Stories have acceptance criteria before entering "In Progress".

**TDD mandate:** ALL new code follows Red-Green-Refactor. No exceptions.

| Category | Minimum Coverage | Obligation |
|---|---|---|
| UT | **80%** | Every public function/method has at least: 1 happy path, 1 edge case, 1 error path test — all written BEFORE implementation (TDD). |
| IT | **60%** | Every I/O boundary (DB, filesystem, network, external API) has at least one integration test with real fixtures. |
| RT | **Pass** | Full `UT + IT` suite must pass before any merge to main/develop. |
| SM | **Critical paths** | Identify and test top 3-5 critical user paths as smoke tests. |
| ST | **Audit clean** | Zero known HIGH/CRITICAL vulnerabilities in dependencies. SAST scan enabled. |

**Sprint-level obligations:**
- Every story entering the sprint has testable acceptance criteria (Given-When-Then).
- Sprint velocity includes test writing effort — tests are NOT separate stories or tasks.
- Sprint review demos include test dashboard showing coverage by category.
- At least one story per sprint addresses test infrastructure or tech debt if coverage debt exists.

**Forbidden:**
- Merging code with `# pragma: no cover` on non-trivial logic.
- Skipping tests with `@pytest.mark.skip` without a linked issue/ticket.
- Mocking the unit under test itself.
- Writing implementation before the failing test (TDD violation).
- Stories without acceptance criteria entering "In Progress".
- Estimating tests as separate tasks — they are part of the story estimate.

**Gate:** CI enforces UT ≥80%, IT ≥60%, zero HIGH/CRITICAL security findings. Merge blocked otherwise. Sprint accepted only if DoD met for all completed stories.

---

### Stage 2 — Feature Complete / Pre-Release Hardening

**Trigger:** All planned features implemented, entering stabilization.

**Agile cadence:** Shorter sprints (1 week) focused on hardening. Bug-focused backlog. Acceptance criteria become stricter (include error cases, boundary conditions).

**TDD mandate:** All bugfixes follow TDD — failing test first, then fix. All refactoring verified against existing tests before and after.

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

**Sprint-level obligations:**
- Dedicated hardening stories: "Increase UT coverage for module X from 87% to 92%".
- Mutation testing results reviewed in retrospective.
- Flaky tests tracked on the board as bugs with SLA (fix within 1 sprint or quarantine).
- Performance baselines documented and committed as test fixtures.

**Forbidden:**
- E2E tests that depend on sleep/timers instead of proper waits/assertions.
- Performance tests without defined acceptance thresholds.
- Ignoring surviving mutants without documented justification.

**Gate:** CI enforces all minimums. Release candidate blocked if any category below threshold. Sprint retrospective must address any coverage regression.

---

### Stage 3 — Production Release

**Trigger:** Release candidate approved, deploying to production.

**Agile cadence:** Release sprint. Only critical bugfixes and release tasks. Feature freeze.

**TDD mandate:** Even hotfixes follow TDD. "Emergency" is not an excuse to skip the failing test.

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

**Release checklist (Agile):**
- [ ] All sprint stories meet DoD
- [ ] Coverage gates for Stage 3 met across all categories
- [ ] SBOM and test reports archived as release artifacts
- [ ] Smoke suite verified in staging environment
- [ ] Rollback plan documented and tested
- [ ] Release notes include test summary (total tests, coverage, mutation score)

**Gate:** All thresholds met. SBOM and test reports archived as release artifacts.

---

### Stage 4 — Maintenance & Evolution (Ongoing)

**Trigger:** Post-release, continuous development.

**Agile cadence:** Regular sprints resume. New features go through full TDD cycle. Maintenance work (dependency updates, tech debt) gets backlog priority.

**TDD mandate:** Maintained at 100% for new code. Bugfix TDD compliance is audited in retrospectives.

| Category | Target | Obligation |
|---|---|---|
| UT | **≥98%** | Every bugfix includes a regression test that fails before the fix and passes after (TDD). |
| IT | **≥95%** | New integrations tested before merge. Deprecated integrations have removal tests. |
| E2E | **≥90%** | Flaky test budget: max 2% of E2E suite. Flaky tests fixed within 1 sprint or quarantined. |
| PT | **Expanding** | New properties added for every new pure function or data transformation. |
| MT | **≥85% mutation score** | Quarterly mutation testing runs. Score must not decrease between runs. |
| PF | **Monitored** | Performance benchmarks run weekly in CI. Alerts on >5% regression. |
| ST | **Continuous** | Dependency audit on every CI run. Monthly DAST scan. |
| CT | **Maintained** | Contract tests updated with every API change. Backward compatibility verified. |

**Ongoing Agile obligations:**
- Technical debt stories occupy ≥15% of sprint capacity.
- Coverage trend reviewed in every retrospective.
- Quarterly: full mutation testing run + coverage audit across all categories.
- Annual: review and update this testing strategy document.

**Forbidden:**
- "We'll add tests later" — every PR must maintain or improve coverage.
- Disabling coverage enforcement in CI, even temporarily.
- Removing tests to make the build pass.
- Hotfixes that skip TDD — emergency is not an exemption.

---

## TDD + Agile Workflow Summary

```
Product Backlog
│
├── Story: "As a user, I want to..."
│   │
│   ├── Acceptance Criteria (Given-When-Then)  ← Written in Backlog Refinement
│   │
│   ├── Sprint Planning: Story pulled into sprint
│   │   └── Developer decomposes into technical tasks
│   │
│   ├── Development (per task):
│   │   │
│   │   ├── ① RED:     Write failing test
│   │   │              └── COMMIT: "test(scope): add failing test for ..."
│   │   │                         [Git-Guardian: pre-commit ✓, commit-msg ✓]
│   │   │
│   │   ├── ② GREEN:   Minimal implementation to pass
│   │   │              └── COMMIT per file: "feat(scope): implement ..."
│   │   │                         [Git-Guardian: pre-commit ✓, commit-msg ✓]
│   │   │
│   │   ├── ③ REFACTOR: Clean up, all tests green
│   │   │              └── COMMIT per concern: "refactor(scope): extract ..."
│   │   │                         [Git-Guardian: pre-commit ✓, commit-msg ✓]
│   │   │
│   │   └── Loop ①→②→③ until task complete
│   │
│   ├── Integration tests added for I/O boundaries
│   │   └── COMMIT: "test(scope): add integration test for ..."
│   │
│   ├── E2E test added matching acceptance criteria
│   │   └── COMMIT: "test(e2e): add workflow test for AC1 ..."
│   │
│   ├── PUSH to remote
│   │   └── [Git-Guardian: pre-push ✓ — unit tests pass, coverage gate met]
│   │
│   ├── Merge Request:
│   │   ├── CI: coverage gates checked
│   │   ├── CI: regression suite passes
│   │   ├── CI: security scan clean
│   │   ├── CI: commit history verified (RED before GREEN)
│   │   └── Code review approved
│   │
│   └── Story → DONE (meets DoD)
│
├── Sprint Review: Demo + test dashboard
├── Retrospective: Coverage trends, TDD discipline, flaky tests, hook bypass audit
└── Next sprint planning...
```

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
  - lint              # Static analysis, formatting, type checking
  - test-unit         # UT + PT — fast, runs on every push (TDD verification)
  - test-integration  # IT — runs on every push to main/develop, optional on feature branches
  - test-e2e          # E2E — runs on merge requests and nightly
  - test-mutation     # MT — runs nightly or weekly
  - test-security     # ST — runs on every push (audit) + weekly (DAST)
  - test-performance  # PF — runs nightly against baselines
  - smoke             # SM — runs post-deploy
  - report            # Aggregate coverage, archive artifacts, update Agile dashboard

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

# TDD enforcement (optional but recommended)
tdd-check:
  # Verify test files committed before or with implementation files
  # Can be implemented as a pre-merge hook or CI step
  enabled: true
  mode: warn  # or "block" to hard-enforce
```

---

## Claude Code Behavioral Rules

When writing or modifying code, Claude Code MUST:

### TDD Rules
1. **Always write the failing test FIRST.** Before any implementation code, write and present the test. Confirm it would fail against the current codebase.
2. **Implement minimally in GREEN.** Do not over-engineer during the GREEN phase. Only write enough to make the test pass.
3. **Refactor every cycle.** After GREEN, review both test and implementation for improvement opportunities. Apply them.
4. **For bugfixes, reproduce first.** Write a test that demonstrates the bug. Show it fails. Then fix. Show it passes.
5. **Never present implementation without its test.** If asked to "write a function that does X", the response includes the test first, then the implementation.

### Testing Rules
6. **Run the relevant test suite** before declaring a task complete.
7. **Report coverage delta** — state what changed and whether gates are still met.
8. **Refuse to skip tests** unless the user explicitly overrides with a documented reason.
9. **Flag coverage debt** — if a change introduces uncovered code that cannot be immediately tested (e.g., hardware-dependent path), log it as a TODO with category tag: `# TODO(testing/IT): add integration test when hardware fixture available`.
10. **Prefer deterministic tests** — no random seeds without fixing, no time-dependent assertions without mocking clocks, no network calls without fixtures or mocks.
11. **Structure tests with Arrange-Act-Assert** (or Given-When-Then) — every test must have a clear setup, invocation, and verification phase.
12. **Name tests descriptively** — `test_returns_capped_value_when_boost_exceeds_threshold` not `test_func_3`.
13. **One assertion per logical concept** — multiple asserts are fine if they verify one behavior. Multiple unrelated behaviors in one test are not.
14. **Test failure messages must be diagnostic** — a failing test should tell you what went wrong without reading the source.

### Agile Rules
15. **Require acceptance criteria before implementation.** If a task description lacks testable acceptance criteria, ask for them before writing code.
16. **Estimate with tests included.** Never estimate implementation time separately from testing time — they are one activity.
17. **Report in Agile terms.** When completing work, report: story/task status, tests added, coverage impact, and any blockers.
18. **Respect WIP limits.** Do not start new stories if current ones are incomplete (tests not passing, coverage not met).

### Commit & Git-Guardian Rules
19. **Commit each file separately** or in minimal logical chunks. Never `git add .` — stage files deliberately.
20. **Follow Conventional Commits strictly.** Every commit message uses `type(scope): description`. The `commit-msg` hook enforces this.
21. **Commit at each TDD phase.** RED gets a `test:` commit. GREEN gets a `feat:` or `fix:` commit (per file). REFACTOR gets a `refactor:` commit.
22. **Never use `--no-verify`** unless the user explicitly approves with a documented reason. If used, include `[hook-bypass: reason]` in the commit body.
23. **On project setup, install Git-Guardian hooks first.** Before any code is written, clone and configure hooks from `https://gitlab-runner.tail301d0a.ts.net/uge/claude-code-hooks`. If the network is unreachable, warn the user and proceed without — but log it as a Stage 0 blocker.
24. **Verify hook output after every commit.** If a hook rejects, diagnose and fix — do not bypass.
25. **Never squash TDD history without team agreement.** The RED → GREEN → REFACTOR sequence must remain visible in the merge history unless the team explicitly opts for squash-merge (documented in project config).

---

## Claude Code Hooks — Tool-Specific Testing

The hooks repository (`claude-code-hooks`) contains several discrete subsystems, each requiring targeted testing that maps to the categories defined above. This section defines the testing obligations per tool.

### Hook Scripts (pre_tool_use, post_tool_use, user_prompt_submit)

These are the core entry points invoked by Claude Code at runtime. They receive JSON context from `cchooks` and must return structured responses (approve, reject, modify).

| Category | Scope | Key Tests |
|---|---|---|
| UT | Each hook script in isolation | Parse valid/malformed JSON input from `cchooks`. Return correct action (`approve`, `reject`, `modify`) for known tool names. Handle missing fields gracefully (no crash on partial context). Validate `--log-only` flag disables enforcement. |
| IT | Hook ↔ `cchooks` package | End-to-end parsing: pipe realistic Claude Code JSON payloads through `cchooks` into each hook. Verify hook receives correctly-typed `ToolUseContext` / `PromptContext` objects. Test with pixi-managed environment (not system Python). |
| PT | Input fuzzing | Use `hypothesis` to generate random JSON payloads and verify hooks never raise unhandled exceptions. Property: for any input, hook returns one of the valid response types or a structured error. |
| ST | Secret detection, unsafe ops | `pre_tool_use`: confirm rejection of commands containing known secret patterns (`AWS_SECRET`, API keys, tokens in env vars). Confirm rejection of destructive operations (`rm -rf /`, `DROP TABLE`, force-push to protected branches). Test bypass attempts: obfuscated secrets (base64-encoded, split across arguments). |
| SM | Post-install verification | After `pixi run install`, invoke each hook with a minimal valid payload and verify non-zero exit or correct stdout. |

**TDD sequence for a new hook rule:**
1. RED: Write test that feeds a payload triggering the new rule → expects rejection/modification.
2. GREEN: Implement rule in the hook script.
3. REFACTOR: Extract rule logic into `utils/` if reusable across hooks.

### Security Guardian

The security guardian subsystem intercepts tool operations and blocks dangerous patterns. This is safety-critical code — mutation testing is mandatory from Stage 1.

| Category | Scope | Key Tests |
|---|---|---|
| UT | Pattern matching engine | Each deny-pattern (regex or AST-based) has a dedicated test: true positives (blocked), true negatives (allowed), and boundary cases. Test pattern ordering and short-circuit behavior. |
| IT | Guardian ↔ hook pipeline | Guardian integrated into `pre_tool_use`: verify blocked operations produce correct rejection JSON. Verify allowed operations pass through unmodified. |
| PT | Adversarial input generation | Property: no secret string (generated from a dictionary of secret formats) passes through undetected. Property: no benign command from a known-safe list is falsely blocked. |
| MT | Mutation score ≥90% | Mutant survival in security code = potential vulnerability. Surviving mutants must be triaged as critical. |
| E2E | Full Claude Code simulation | Simulate a Claude Code session that attempts to write a file containing an API key → guardian blocks → user sees rejection message. |

### LLM Integrations (utils/llm/)

Handles Anthropic API calls (e.g., for commit message generation, code review augmentation). Network-dependent code requires careful isolation.

| Category | Scope | Key Tests |
|---|---|---|
| UT | Request construction, response parsing | Verify correct API payload assembly (model, max_tokens, messages). Test response parsing for all `content` block types (`text`, `tool_use`). Test error handling: malformed JSON, empty response, rate limit (429), auth failure (401), server error (5xx). |
| IT | API contract (mocked endpoint) | Use `responses` or `respx` to mock the Anthropic `/v1/messages` endpoint. Verify retry logic on transient failures. Verify timeout behavior. Test with and without `ANTHROPIC_API_KEY` set. |
| CT | API schema validation | Contract test against the Anthropic API schema: validate request payload matches expected schema. Validate response parsing handles all documented response shapes. |
| PT | Prompt injection resilience | Property: for any generated commit message content, the LLM prompt template produces a valid API request (no injection into system prompt). |
| SM | API connectivity | Smoke test: single API call with minimal payload → verify 200 response (requires live key, gated behind `ANTHROPIC_API_KEY` presence). |

### Adaptive Commit Message Length

The complexity scoring engine and tier selection logic are pure functions — ideal for property-based testing.

| Category | Scope | Key Tests |
|---|---|---|
| UT | Complexity scorer | Test each scoring factor independently: file count → 0-2 pts, line changes → 0-3 pts, structural changes → 0-3 pts, semantic weight → 0-2 pts. Verify total score is clamped to 1-10. Verify tier boundaries: score 1-2 → MINIMAL, 3-4 → COMPACT, 5-6 → STANDARD, 7-8 → DETAILED, 9-10 → COMPREHENSIVE. |
| UT | Tier formatter | Each tier produces a message matching its format constraints: MINIMAL ≤50 chars, COMPACT ≤72 chars with `type(scope):` prefix, STANDARD has subject + 3-line body, DETAILED has subject + 8-line body + footer, COMPREHENSIVE has full conventional commit sections. |
| UT | Configuration handling | `prefer_concise: true` reduces tier by 1. `min_tier` / `max_tier` clamp correctly. `enabled: false` bypasses the system entirely. Missing/malformed config falls back to defaults. |
| PT | Score → tier mapping | Property: for any combination of (file_count, lines_changed, structural_changes, semantic_flags), the computed score is in [1, 10] and the selected tier is valid. Property: `prefer_concise` never produces a tier below `min_tier`. |
| MT | Scoring logic | Mutation testing on the scorer: every arithmetic operation and comparison must be covered. Target ≥90% mutation score — a surviving mutant here means wrong tier selection in production. |
| IT | Git diff parsing | Feed real `git diff` outputs (from fixture files) through the analyzer → verify correct file count, line delta, structural change detection. Test with binary files, renames, mode changes, submodule updates. |

### Install / Uninstall Scripts

These modify `~/.claude/settings.json` and copy files to `~/.claude/hooks/`. Filesystem-mutating code requires integration tests with temp directories.

| Category | Scope | Key Tests |
|---|---|---|
| UT | JSON settings manipulation | Merge logic: verify hook entries are added without clobbering existing settings. Backup creation: verify timestamped backup is created before modification. Uninstall: verify hook entries are removed cleanly, non-hook settings preserved. |
| IT | Full install → verify → uninstall cycle | Run in a temp `$HOME`: `pixi run install` → verify files copied to `~/.claude/hooks/` → verify `settings.json` updated → `pixi run uninstall` → verify cleanup. Test idempotency: running install twice does not duplicate entries. Test `--force` flag skips prompts. |
| IT | Backup and restore | Install → modify settings manually → uninstall → restore from backup → verify original settings recovered. |
| E2E | Install + hook execution | In a temp environment: install → configure a test git repo → make a commit → verify hooks fire and produce expected output. |
| SM | Post-install health check | After install: verify all `.py` files in `~/.claude/hooks/` are importable (no syntax errors, missing deps). Verify `settings.json` is valid JSON. |

### Enhanced File Handling (Chunked Operations)

Chunked file operations with context preservation require tests for boundary conditions and data integrity.

| Category | Scope | Key Tests |
|---|---|---|
| UT | Chunk splitting | Verify correct splitting at configurable chunk size. Verify context overlap between adjacent chunks. Verify single-chunk files are handled without splitting. Empty file → no chunks (not an error). |
| UT | Context preservation | Metadata (filename, line numbers, total chunks) is correct per chunk. Reassembled chunks produce the original content. |
| PT | Round-trip integrity | Property: for any file content and any chunk size > 0, split → reassemble == original. Property: chunk count == ceil(content_length / chunk_size) (adjusted for overlap). |
| IT | Large file handling | Test with files exceeding memory-friendly thresholds (e.g., 10MB+). Verify streaming/lazy evaluation if implemented. |

### Issue Detection & Classification

Automatic code issue detection must be tested for precision (no false positives blocking work) and recall (no real issues missed).

| Category | Scope | Key Tests |
|---|---|---|
| UT | Individual detectors | Each issue detector (e.g., unused imports, unreachable code, type mismatches) has positive and negative test cases. Classification labels match the expected severity and category. |
| PT | False positive rate | Property: for any syntactically valid Python file from a known-clean corpus, zero issues are flagged. |
| IT | Detector pipeline | Multiple detectors run in sequence on a single file. Verify deduplication (same issue not reported twice). Verify output format is parseable by downstream hooks. |
| MT | Detection sensitivity | Mutation testing on detector logic: a surviving mutant means a real issue pattern could go undetected. Target ≥85% mutation score. |

### cchooks Package Integration

The `cchooks` package is a critical external dependency for context parsing. Pin version and test the interface boundary.

| Category | Scope | Key Tests |
|---|---|---|
| UT | Context object construction | Verify `cchooks` produces typed context objects from raw Claude Code JSON. Test all tool types: `bash`, `file_write`, `file_read`, `str_replace`, etc. |
| CT | Package API contract | Pin `cchooks` version in `pixi.toml`. Write contract tests that verify the expected public API surface (`ToolUseContext`, `PromptContext`, field names, types). If a `cchooks` update breaks these, the CI catches it before hooks fail silently. |
| SM | Import health | Smoke test: `python -c "import cchooks; print(cchooks.__version__)"` succeeds in the pixi environment. |

### claude-ralph — Autonomous Agent Loop

[claude-ralph](https://github.com/RobinOppenstam/claude-ralph) is an autonomous agent that loops Claude Code against a PRD until all user stories pass. It has critical subsystems: the main loop, PRD state management, multi-instance concurrency with locking, completion verification, and cross-platform parity (Bash + PowerShell). Testing must cover both shell implementations.

#### Main Loop (`ralph.sh` / `ralph.ps1`)

The loop picks the next incomplete story, spawns `claude -p`, runs quality checks, commits, and updates state. This is the orchestrator — failures here mean lost iterations.

| Category | Scope | Key Tests |
|---|---|---|
| UT | Iteration logic (mocked `claude -p`) | Story selection: picks highest-priority story where `passes: false`. Skips locked stories. Exits cleanly when all stories pass. Respects `max_iterations` limit. Creates correct feature branch from `branchName`. |
| IT | Loop + real filesystem | Single iteration (`ralph-once.sh`): given a PRD with one incomplete story and a mock `claude -p` that creates a file, verify: file committed, `prd.json` updated (`passes: true`), `progress.txt` appended, `ralph.log` updated. |
| E2E | Full loop (mock Claude) | Multi-iteration: PRD with 3 stories → loop runs 3 iterations → all stories `passes: true` → loop exits with `COMPLETE`. |
| SM | Post-install health | `ralph-status.sh` / `ralph-status.ps1` runs without error and reports correct story counts from a valid `prd.json`. |

#### Completion Verification (Dual Verification)

The v1.1.0+ dual verification prevents premature exits when Claude mentions the `<promise>COMPLETE</promise>` tag in reasoning. This is a correctness-critical gate.

| Category | Scope | Key Tests |
|---|---|---|
| UT | Tag detection | Verify `COMPLETE` tag is detected in Claude output. Verify tag mentioned in reasoning/explanation (e.g., "I should NOT output `<promise>COMPLETE</promise>`") is NOT treated as completion. |
| UT | PRD verification | After tag detected: verify all `userStories[].passes == true` before exiting. If any story has `passes: false`, loop continues despite tag. Log warning: "Claude output COMPLETE signal but PRD still has incomplete stories". |
| PT | Adversarial output | Property: for any Claude output string containing the tag in a non-terminal position (quoted, escaped, in markdown code blocks), the dual verifier does NOT exit. Property: output with tag at terminal position + all stories passing → exit. |
| RT | Regression for v1.1.0 bug | Explicit regression test: PRD with 11 stories, only 2 complete, Claude output contains the tag in a reasoning sentence → verify loop does NOT exit. |

#### PRD State Management (`prd.json`)

JSON file tracking user stories, branch name, and pass/fail state. Concurrent writes from multi-instance mode make this a consistency-critical component.

| Category | Scope | Key Tests |
|---|---|---|
| UT | JSON read/write | Parse valid `prd.json`: extract `branchName`, iterate `userStories`, read/write `passes` flag. Handle malformed JSON gracefully (no crash, log error). Handle empty `userStories` array. |
| IT | Concurrent PRD updates | Two processes write `passes: true` for different stories simultaneously (using `flock` on Bash, Mutex on PowerShell). Verify no data loss — both updates persisted. Verify backup (`prd.json.bak`) created before each write. |
| PT | State consistency | Property: for any sequence of `passes: false → true` transitions on distinct stories, the final `prd.json` has exactly the right set of stories marked true. No story reverts. No extra fields lost. |
| ST | PRD corruption recovery | Corrupt `prd.json` mid-write (simulate kill -9). Verify `prd.json.bak` is valid and can be restored. |

#### Multi-Instance Concurrency (`ralph-parallel.sh` / `ralph-parallel.ps1`)

Parallel instances with atomic locking. Race conditions here cause duplicate work or deadlocks.

| Category | Scope | Key Tests |
|---|---|---|
| UT | Instance ID generation | Format: `{username}-{hostname}-{pid}-{timestamp}`. Verify uniqueness across rapid successive calls. |
| UT | Lock acquisition | `mkdir`-based atomic lock: verify success returns true, existing lock returns false. Verify lock metadata files (`owner`, `timestamp`) are written correctly. |
| UT | Lock release | Verify lock directory removed. Verify release of non-existent lock is a no-op (no error). |
| IT | Lock contention | 5 processes attempt to lock the same story simultaneously. Exactly 1 succeeds. Others proceed to next available story. No deadlock (timeout after `RALPH_LOCK_TIMEOUT`). |
| IT | Stale lock detection | Lock with timestamp older than `RALPH_LOCK_TIMEOUT` (default 7200s). Verify `ralph-locks.sh cleanup` / `ralph-locks.ps1 Cleanup` removes it. Verify live locks are not removed. |
| IT | Dead instance detection | Instance with no heartbeat for >5 minutes. Verify `ralph-cleanup.sh --dead` / `ralph-cleanup.ps1 -Dead` identifies and removes it. Verify active instances are not touched. |
| IT | Branch isolation | Two instances working simultaneously. Verify each works on `ralph/{short-id}/{story-id}` branches. No cross-contamination of changes. |
| E2E | Parallel execution | Launch 3 instances on a PRD with 6 stories (mock `claude -p`). Verify: no story worked twice, all 6 complete, no lock leaks, logs per-instance in `instances/{id}/ralph.log`. |
| PF | Lock throughput | Benchmark: 100 lock acquire/release cycles. Verify no degradation under rapid cycling. Verify `mkdir` atomicity under load. |

#### Management Scripts

| Script | Category | Key Tests |
|---|---|---|
| `ralph-dashboard.sh/.ps1` | IT | Verify correct rendering of instance count, story progress (X/Y complete), lock status. Handle zero instances gracefully. Handle empty PRD (PowerShell: 0% progress; Bash: verify no division-by-zero crash). |
| `ralph-locks.sh/.ps1` | UT | `status`: lists all active locks with owner and age. `release <story-id>`: removes specific lock. `cleanup`: removes stale locks only. `release-all` / `ReleaseAll`: clears all locks. |
| `ralph-cleanup.sh/.ps1` | UT | `--dead` / `-Dead`: identifies instances with stale heartbeat. `--old` / `-Old`: identifies instances older than `RALPH_CLEANUP_TTL` days. `--dry-run` / `-WhatIf`: reports without deleting. |
| `ralph-status.sh/.ps1` | SM | Returns correct counts: total stories, passed, failed, locked. Non-zero exit on missing `prd.json`. |

#### Cross-Platform Parity (Bash ↔ PowerShell)

Both implementations must produce identical outcomes. Parity tests are mandatory from Stage 1.

| Category | Scope | Key Tests |
|---|---|---|
| CT | Data format contract | Both implementations read/write identical `status.json`, lock directory structure (`owner`, `timestamp`), and `prd.json` format. Contract test: Bash writes state → PowerShell reads it → values match. And vice versa. |
| IT | Mixed-mode operation | Start a Bash instance and a PowerShell instance on the same PRD. Verify: both respect each other's locks, no data corruption, stories don't overlap. |
| PT | Flag equivalence | Property: for every Bash flag (`--dead`, `--old`, `--dry-run`, `release <id>`), the PowerShell equivalent (`-Dead`, `-Old`, `-WhatIf`, `Release -StoryId <id>`) produces functionally identical output and state changes. |
| RT | Known divergences | Regression test: empty PRD → Bash must not crash on division-by-zero (known issue). PowerShell must display 0% progress. Both must handle `userStories: []` without error. |

#### Skills Testing (`prd`, `ralph`, `dev-browser`)

Skills are prompt templates loaded by Claude Code. They need validation for correctness and install hygiene.

| Category | Scope | Key Tests |
|---|---|---|
| SM | Skill file integrity | After `install-skills.sh` / `install-skills.ps1`: verify `~/.claude/skills/prd/`, `~/.claude/skills/ralph/`, `~/.claude/skills/dev-browser/` exist with expected files. |
| UT | PRD skill output | Given a feature description, the PRD skill produces a markdown file in `tasks/prd-[name].md` with required sections (user stories, acceptance criteria). Verify file path convention. |
| UT | Ralph skill conversion | Given a PRD markdown, the ralph skill produces `scripts/ralph/prd.json` with valid schema: `branchName` (string), `userStories` (array of `{id, title, description, passes}`). |
| IT | Skill → Ralph pipeline | PRD skill generates markdown → ralph skill converts to JSON → `ralph-once.sh` picks up first story. Full pipeline without manual intervention. |

#### Archive & State Persistence

Ralph archives previous runs when switching features. Data loss here means lost context.

| Category | Scope | Key Tests |
|---|---|---|
| UT | Archive trigger | New run with different `branchName` than previous → archive created at `scripts/ralph/archive/YYYY-MM-DD-feature-name/`. Same `branchName` → no archive (continuation). |
| UT | Archive contents | Archive includes `prd.json`, `progress.txt`, `ralph.log` from previous run. Original files replaced with new run's state. |
| IT | Archive + restore | Archive a run → start new run → manually restore from archive → verify state matches original. |

#### Environment Variables & Configuration

| Category | Scope | Key Tests |
|---|---|---|
| UT | Defaults | Each env var (`RALPH_DEBUG`, `RALPH_LOCK_TIMEOUT`, `RALPH_CLEANUP_TTL`, `RALPH_MAX_INSTANCES`, `RALPH_ITERATIONS`) has correct default when unset: 0, 7200, 7, 8, 10 respectively. |
| UT | Overrides | Set each env var to non-default value → verify behavior changes accordingly. `RALPH_MAX_INSTANCES=2` → `ralph-parallel.sh 5` launches only 2. `RALPH_LOCK_TIMEOUT=10` → lock older than 10s is stale. |
| UT | Validation | Invalid values (negative, non-numeric, zero where disallowed) → graceful error message, not a crash. |

#### Test Directory Structure for claude-ralph

```
tests/
├── unit/
│   ├── test_story_selection.sh        # Bash loop logic
│   ├── test_story_selection.ps1       # PowerShell loop logic
│   ├── test_completion_verifier.sh
│   ├── test_completion_verifier.ps1
│   ├── test_prd_parser.sh
│   ├── test_prd_parser.ps1
│   ├── test_lock_operations.sh
│   ├── test_lock_operations.ps1
│   ├── test_instance_id.sh
│   ├── test_cleanup_logic.sh
│   ├── test_archive_trigger.sh
│   └── test_env_defaults.sh
├── integration/
│   ├── test_single_iteration.sh       # ralph-once.sh with mock claude
│   ├── test_concurrent_prd_write.sh
│   ├── test_lock_contention.sh
│   ├── test_dead_instance_cleanup.sh
│   ├── test_branch_isolation.sh
│   ├── test_cross_platform_state.sh   # Bash writes → PS reads, and vice versa
│   ├── test_mixed_mode_instances.sh
│   ├── test_skill_pipeline.sh
│   └── test_archive_restore.sh
├── e2e/
│   ├── test_full_loop_mock_claude.sh
│   ├── test_parallel_6_stories.sh
│   └── test_skill_to_ralph_pipeline.sh
├── property/
│   ├── test_prd_state_consistency.sh
│   ├── test_adversarial_completion.sh
│   └── test_flag_equivalence.sh       # Bash ↔ PowerShell parity
├── regression/
│   ├── test_v110_premature_exit.sh    # Dual verification regression
│   └── test_empty_prd_division.sh     # Bash division-by-zero
├── smoke/
│   ├── test_ralph_status.sh
│   ├── test_skill_install.sh
│   └── test_ralph_status.ps1
├── contract/
│   └── test_cross_platform_format.sh  # status.json, lock dirs, prd.json
└── fixtures/
    ├── sample_prd_3_stories.json
    ├── sample_prd_empty.json
    ├── sample_prd_all_complete.json
    ├── sample_prd_partial.json
    ├── mock_claude_output_clean.txt
    ├── mock_claude_output_with_tag_in_reasoning.txt
    └── corrupt_prd.json
```

> **Shell test framework recommendation:** Use [bats-core](https://github.com/bats-core/bats-core) for Bash tests and [Pester](https://pester.dev/) for PowerShell tests. Both integrate with CI and produce TAP/JUnit output for coverage gates.

### Cross-Cutting: pixi Environment Constraint

All hook tests **must** run inside the pixi environment, never with system Python. The CI pipeline must enforce this:

```yaml
# All test stages use pixi
test-hooks:
  script:
    - pixi run -e default --manifest-path pixi.toml pytest tests/ -v --cov=hooks --cov=utils --cov-report=term-missing
  rules:
    - never run with system python
    - PEP 668 compliance: no pip install without --break-system-packages (and avoid it entirely)
```

Test directory structure for the hooks project:

```
tests/
├── unit/
│   ├── test_pre_tool_use.py
│   ├── test_post_tool_use.py
│   ├── test_user_prompt_submit.py
│   ├── test_security_guardian.py
│   ├── test_complexity_scorer.py
│   ├── test_tier_formatter.py
│   ├── test_config_handler.py
│   ├── test_chunk_splitter.py
│   ├── test_issue_detectors.py
│   └── test_llm_client.py
├── integration/
│   ├── test_hook_pipeline.py
│   ├── test_install_uninstall.py
│   ├── test_git_diff_parsing.py
│   ├── test_llm_api_mock.py
│   ├── test_cchooks_integration.py
│   └── test_large_file_handling.py
├── e2e/
│   ├── test_full_commit_workflow.py
│   ├── test_security_block_flow.py
│   └── test_install_and_hook_fire.py
├── property/
│   ├── test_hook_input_fuzzing.py
│   ├── test_score_tier_mapping.py
│   ├── test_chunk_roundtrip.py
│   └── test_secret_detection.py
├── contract/
│   ├── test_cchooks_api.py
│   └── test_anthropic_api_schema.py
├── smoke/
│   ├── test_post_install_health.py
│   └── test_api_connectivity.py
└── fixtures/
    ├── sample_payloads/          # Realistic Claude Code JSON inputs
    ├── git_diffs/                # Real git diff outputs for parsing tests
    ├── secret_patterns/          # Known secret formats for guardian tests
    └── clean_python_corpus/      # Known-clean files for false positive checks
```

---

## Stage Progression Checklist

Use this to determine current project stage and applicable gates:

```
[ ] Stage 0: CI runs, coverage tooling configured, test dirs exist,
             Git-Guardian hooks installed and verified,
             Agile board set up, DoD defined,
             Hook test infrastructure: pixi env verified, cchooks importable,
             tests/fixtures/ populated with sample payloads,
             Ralph: bats-core (Bash) and Pester (PowerShell) installed,
             sample PRD fixtures committed, mock claude -p script available

[ ] Stage 1: UT ≥80%, IT ≥60%, SAST clean, smoke on critical paths,
             TDD enforced on all new code, atomic commits via hooks,
             sprints running, ACs on all stories,
             Hook-specific: all hook scripts have UT for valid/invalid payloads,
             security guardian has UT + PT for all deny-patterns,
             adaptive commit scorer has UT for all tier boundaries,
             install/uninstall has IT in temp $HOME,
             Ralph: main loop UT (story selection, branch creation, iteration limit),
             completion dual verifier UT + regression test for v1.1.0 bug,
             lock acquire/release UT, PRD parser UT,
             cross-platform parity CT for data formats,
             ralph-status smoke test passes on both Bash and PowerShell

[ ] Stage 2: UT ≥90%, IT ≥80%, E2E ≥70%, MT ≥70%, PT on key modules, PF baselined,
             hardening sprints, mutation review in retros,
             zero hook bypasses without justification,
             Hook-specific: security guardian MT ≥90%, scorer MT ≥90%,
             LLM integration has CT against Anthropic API schema,
             cchooks API contract tests in CI,
             E2E for full commit workflow with hooks firing,
             Ralph: concurrent PRD write IT passing (flock + Mutex),
             lock contention IT (5 processes, no deadlock),
             dead instance cleanup IT, stale lock detection IT,
             mixed-mode IT (Bash + PowerShell on same PRD),
             adversarial completion PT, PRD state consistency PT,
             E2E for full loop with mock claude (3+ stories),
             E2E for parallel execution (3 instances, 6 stories),
             empty PRD regression test on both platforms

[ ] Stage 3: UT ≥98%, IT ≥95%, E2E ≥90%, MT ≥80%, ST full, CT 100%, SM post-deploy,
             release sprint, SBOM archived, full DoD compliance,
             commit history auditable (RED before GREEN verifiable),
             Hook-specific: all issue detectors have PT (false positive rate verified),
             chunked file ops have PT (round-trip integrity),
             post-install smoke suite automated in CI,
             Ralph: skill pipeline E2E (PRD skill → ralph skill → ralph-once),
             archive/restore IT verified,
             flag equivalence PT (all Bash flags ↔ PowerShell equivalents),
             lock throughput PF baselined,
             env var validation UT (all 5 vars: defaults, overrides, invalid),
             dashboard handles zero instances and empty PRD on both platforms

[ ] Stage 4: All Stage 3 gates maintained, ratchet enforced, quarterly MT runs,
             ≥15% sprint capacity on tech debt, annual strategy review,
             hook bypass audit in every retrospective,
             Hook-specific: cchooks version pinned and contract-tested on every update,
             quarterly adversarial testing on security guardian patterns,
             adaptive commit tier accuracy reviewed in retrospectives,
             Ralph: cross-platform parity CT re-verified on every release,
             lock contention IT re-run after any concurrency changes,
             completion verifier PT expanded with new adversarial patterns quarterly,
             ralph-parallel PF benchmark tracked (no regression >10%)
```

When unsure of current stage, ask. When a task would cause a gate violation, warn before proceeding.

# Clean Code Principles (Robert C. Martin)

## Core Philosophy

Clean code reads like well-written prose. Every function, every class, every module tells a story. Optimize for **readability and maintainability** over cleverness. Code is read 10x more than it is written — write for the reader.

---

## Naming

- Names must reveal intent. If a name requires a comment, it doesn't reveal its intent. Prefer `elapsedTimeInDays` over `d` or `elapsed`.
- Use pronounceable, searchable names. Avoid encodings, prefixes (`m_`, `str_`), and Hungarian notation.
- Class names are nouns/noun phrases (`Account`, `AddressParser`). Method names are verbs/verb phrases (`postPayment`, `deletePage`).
- One word per concept, used consistently. Don't use `fetch`, `retrieve`, and `get` for the same semantic operation across classes.
- Use solution-domain names (patterns, algorithms) when the audience is programmers; use problem-domain names when closer to business logic.

## Functions

- **Small.** Functions should be 5–20 lines. Extract relentlessly.
- **Do one thing.** A function does one thing if you cannot meaningfully extract another function from it with a name that isn't a restatement of its implementation.
- **One level of abstraction per function.** Don't mix high-level orchestration with low-level detail. Apply the **Stepdown Rule**: code reads top-to-bottom, each function calling the next level of abstraction down.
- **Arguments: fewer is better.** Zero (niladic) > one (monadic) > two (dyadic). Three+ (polyadic) requires strong justification. Use argument objects to group related params.
- **No side effects.** A function named `checkPassword` must not initialize a session. Do what the name promises, nothing more.
- **Command-Query Separation.** Functions either *do something* (command) or *answer something* (query), never both.
- **Prefer exceptions to error codes.** Extract try/catch bodies into their own functions. Error handling *is* one thing.
- **DRY (Don't Repeat Yourself).** Duplication is the root of all evil in software. Every piece of knowledge should have a single, authoritative representation.

## Comments

- Comments are a failure to express intent in code. The best comment is the one you found a way not to write.
- **Acceptable:** legal headers, explanation of intent when code *cannot* be clearer, clarification of obscure API returns, `TODO` markers, warnings of consequences, Javadoc for public APIs.
- **Unacceptable:** redundant comments restating code, journal/changelog comments, closing brace comments, commented-out code (delete it — VCS remembers), noise comments (`/** Default constructor */`), position markers (`// ======= SECTION =======`).
- If you must comment, comment the *why*, never the *what*.

## Formatting

- **Vertical:** Files should typically be 200–500 lines. Related concepts stay vertically close (vertical density). Separate unrelated concepts with blank lines (vertical openness). Variables declared close to their usage. Instance variables at the top of the class.
- **Horizontal:** Lines should rarely exceed 120 characters. Use horizontal whitespace to associate related things and dissociate weakly related things. Never scroll right.
- **Team rules win.** Consistency across a codebase beats individual preference.

## Objects and Data Structures

- **Objects** hide data behind abstractions and expose behavior (methods). **Data structures** expose data and have no significant behavior. These are opposites — don't create hybrids.
- **Law of Demeter:** A method `f` of class `C` should only call methods on: `C` itself, objects created by `f`, objects passed as arguments to `f`, objects held as instance variables of `C`. No train wrecks: `a.getB().getC().doSomething()` violates this — refactor by telling, not asking.
- **DTOs** (Data Transfer Objects) are pure data structures with public variables and no functions. They're legitimate at boundaries.

## Error Handling

- Use exceptions, not return codes.
- Write the `try-catch-finally` first when writing code that could throw. It defines a transaction/scope.
- Use unchecked exceptions. Checked exceptions violate OCP — a low-level change forces signature changes up the entire call chain.
- Provide context with exceptions: operation attempted, type of failure.
- Define exception classes by how they are **caught**, not by their source.
- **Never return `null`.** Throw an exception or return a Special Case object. **Never pass `null`** as an argument.

## Boundaries

- Wrap third-party APIs in your own thin classes/interfaces. This limits the blast radius of external changes and makes testing easier.
- Write **learning tests** to explore third-party behavior. They serve as documentation and regression nets when the library updates.
- Use the **Adapter pattern** at boundaries where code doesn't yet exist or is unstable.

## Unit Tests

- **Three Laws of TDD:**
  1. Write no production code until you have a failing unit test.
  2. Write only enough of a test to demonstrate a failure.
  3. Write only enough production code to pass the test.
- **F.I.R.S.T.:** tests are **Fast**, **Independent** (no inter-test dependencies), **Repeatable** (any environment), **Self-Validating** (boolean outcome, no manual log reading), **Timely** (written just before the production code).
- **One assert per test** (conceptually). One concept per test.
- Test code is as important as production code. Keep it clean — it enables fearless refactoring.
- Test readability matters: follow the **Build-Operate-Check** (Arrange-Act-Assert) pattern.

## Classes

- **Small.** Measured not in lines but in **responsibilities**. If you can't name a class without "And", "Or", "If", or a vague word like "Manager"/"Processor", it has too many responsibilities.
- **Single Responsibility Principle (SRP):** A class should have one, and only one, reason to change.
- **Cohesion:** A class where each method uses each instance variable is maximally cohesive. When cohesion drops, split the class.
- **Open-Closed Principle (OCP):** Classes should be open for extension, closed for modification. Achieve through abstraction and polymorphism.
- **Dependency Inversion Principle (DIP):** Depend on abstractions, not concretions. High-level modules should not depend on low-level modules.
- Organize for change: isolate the parts that change from the parts that don't using interfaces and abstract classes.

## Emergence (Kent Beck's 4 Rules of Simple Design)

In priority order:

1. **Runs all the tests.** A system that can't be verified can't be trusted.
2. **Contains no duplication.** Including subtle/structural duplication.
3. **Expresses the intent of the programmer.** Good names, small functions/classes, standard patterns, well-written tests as documentation.
4. **Minimizes the number of classes and methods.** Don't over-engineer. This is lowest priority — don't create abstractions you don't need yet.

## Concurrency

- Keep concurrency-related code separate from non-concurrent code.
- Limit the scope of shared data. Use encapsulation rigorously.
- Use copies of data or thread-local storage when possible to avoid sharing.
- Know your library's thread-safe collections and concurrency primitives.
- Keep synchronized sections **as small as possible**.
- Think about shut-down early — it's harder than startup.
- Write tests that expose concurrency bugs: run with more threads than processors, run on different platforms, instrument code to force different orderings.

## Successive Refinement (The Boy Scout Rule)

- **Leave the code cleaner than you found it.** Every commit should improve the codebase incrementally.
- First make it work, then make it clean. Draft code is acceptable as long as you immediately refactor before committing.
- Refactoring is continuous, not a scheduled event. Small, disciplined improvements compound.

## Smells and Heuristics (Quick Reference)

| Smell | Remedy |
|---|---|
| Rigidity (one change cascades) | Apply OCP, DIP; introduce interfaces |
| Fragility (unrelated breakages) | Reduce coupling, increase cohesion |
| Needless complexity (YAGNI) | Remove speculative generality |
| Needless repetition | Extract method/class, use polymorphism |
| Opacity (hard to understand) | Rename, extract, simplify |
| Feature Envy (method uses another class's data) | Move method to the class it envies |
| Data Clumps (params always together) | Extract into a parameter object or class |
| Long Parameter List | Introduce parameter object |
| Dead Code | Delete it |
| Inconsistency | If you do it one way, do it that way everywhere |
