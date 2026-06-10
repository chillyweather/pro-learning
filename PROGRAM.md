# One-Year Learning Program: Practical Architecture for AI-Augmented Applications

## Operating rhythm

- One tiny lesson at a time: one concept, one real skill, one artifact.
- Prefer video first, then concise reading, then practice.
- Every lesson should produce something reusable: a map, checklist, runbook, review rubric, schema note, or agent-facing doc.
- The program is not linear schoolwork. If a real project exposes a need, jump to the matching module and return later.

## Phase 1: See the Shape of an App

Goal: look at an unfamiliar repo and explain what the main parts are, what owns what, and how work flows through it.

Lessons:
- 0002: Draw a repo map from files, scripts, and entrypoints.
- 0003: Identify runtime components: web app, API, worker, database, queue, browser/plugin, external service.
- 0004: Trace one user action through code.
- 0005: Explain "component", "module", "process", "service", and "adapter" using one real codebase.

Checkpoint artifact:
- `architecture-map.md`: a one-page map of a real app with entrypoints, runtime pieces, data stores, and main flows.

## Phase 2: Boundaries and Dependency Direction

Goal: understand why code is split or kept together, and spot where new work will fight the current design.

Lessons:
- 0006: Find module boundaries by ownership, vocabulary, imports, and tests.
- 0007: Spot dependency direction: who is allowed to know about whom.
- 0008: Recognize boundary smells: shared utility dumping grounds, circular imports, fake layers, and feature tearing.
- 0009: Decide whether a new feature belongs inside an existing module or deserves a new boundary.

Checkpoint artifact:
- `boundary-review.md`: a review of one feature area with current boundaries, pressure points, and one conservative improvement.

## Phase 3: Contracts Between Parts

Goal: treat APIs, schemas, files, generated artifacts, and agent handoff formats as explicit contracts.

Lessons:
- 0010: Contract inventory: HTTP APIs, DB schemas, file formats, events, generated outputs.
- 0011: Stable vs unstable contract fields.
- 0012: Versioning and migration without breaking callers.
- 0013: Types and schemas as documentation for humans and agents.

Checkpoint artifact:
- `contract-ledger.md`: a table of contracts in a real repo, with owners, consumers, compatibility risks, and test coverage.

## Phase 4: State, Async, and Failure Modes

Goal: explain where state lives, when async helps, and what happens when things fail halfway.

Lessons:
- 0014: State inventory: client state, server state, database state, generated artifacts, cache, job state.
- 0015: Sync first: when a request/response flow is simpler and better.
- 0016: When to introduce a queue or worker.
- 0017: Retries, idempotency, partial failure, and worker crashes.
- 0018: Timeouts, circuit breakers, and backpressure at app scale.

Checkpoint artifact:
- `failure-mode-table.md`: for one workflow, list steps, state changes, failure points, retries, and recovery behavior.

## Phase 5: Evolution Without Rot

Goal: plan non-trivial changes without rewriting the world.

Lessons:
- 0019: Evolutionary change: make the smallest useful vertical slice.
- 0020: Strangler-style replacement inside a small app.
- 0021: Feature flags and compatibility windows.
- 0022: Testability as a boundary signal.
- 0023: Observability as a design decision: logs, metrics, traces, and alerts.

Checkpoint artifact:
- `change-plan.md`: a tracer-bullet implementation plan with migration, rollback, tests, and observability.

## Phase 6: AI-Legible Codebases

Goal: structure code and docs so fresh agents can work without inventing the architecture.

Lessons:
- 0024: How an agent reads a repo and what it misses.
- 0025: Write a useful `AGENTS.md` or `CLAUDE.md`.
- 0026: Module docs: "how to add a feature here".
- 0027: Runbooks and verification commands.
- 0028: Cold-test an agent handoff.
- 0029: Critique an agent architecture plan.

Checkpoint artifact:
- `agent-readiness-pack/`: repo guide, module map, feature recipe, test commands, and review rubric.

## Phase 7: Minimum Viable Distributed Systems

Goal: know enough vocabulary to understand senior tradeoff discussions without over-designing small apps.

Lessons:
- 0030: Caching and invalidation.
- 0031: Replication and read/write tradeoffs.
- 0032: Sharding and partitioning as last-resort scaling tools.
- 0033: CAP, consistency, and availability in practical terms.
- 0034: Common scaling/failure patterns for web apps.

Checkpoint artifact:
- `distributed-systems-cheatsheet.html`: practical vocabulary with "use this when..." and "avoid this when..." notes.

## Recurring review loop

Every 4-6 lessons:
- Pick one real repo or feature.
- Produce a one-page architectural explanation.
- Ask an agent to propose a change.
- Critique the proposal using boundaries, contracts, state, failure modes, and verification.
- Record any real understanding shift in `learning-records/`.

## Current next step

The next lesson should be `0002-draw-a-repo-map.html`: a tiny workflow for turning an unfamiliar repo into an architecture map in 20 minutes.
