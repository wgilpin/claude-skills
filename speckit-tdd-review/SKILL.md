---
name: speckit-tdd-review
description: Audit a spec-kit feature's test coverage against its requirements and tighten the plan. Reads spec.md and plan.md for the current branch's spec folder (or a path passed as an argument), maps each requirement and acceptance scenario to a test in the plan, flags coverage gaps with regression risk in mind, and — after confirmation — updates plan.md. Focuses on requirements coverage, not unit-test minutiae; treats UI as manual-walkthrough territory when no headless test exists. Trigger after `/speckit-plan` and before `/speckit-tasks`, or whenever the user says "speckit tdd review", "tdd review", "check test coverage in the plan", "audit the plan's tests", or similar.
argument-hint: "Optional path to a spec folder, e.g. specs/004-tagged-sources/"
---

# Spec-Kit TDD Review — Plan Coverage Audit

## Purpose

Spec-kit's `/speckit-plan` produces a `Testing` paragraph and a list of test files, but it does not cross-check that every functional requirement and acceptance scenario in `spec.md` is actually exercised by a test in `plan.md`. This skill closes that loop **before** `/speckit-tasks` runs — so the tightened coverage propagates into `tasks.md` automatically.

## What this skill is, and is not

- **It is** a requirements-coverage audit. One requirement → one test (or one acceptance scenario → one test). Regression-prevention focus.
- **It is not** a unit-test generator. Don't propose unit tests for trivial plumbing, view-model glue, or anything whose failure would be caught by a higher-level test.
- **It is not** a test-detail spec. Don't write Given/When/Then bodies. Output is "test X must exist and cover Y", not "here is the test code".
- **It is not** a UI test framework. When automation isn't feasible (SwiftUI render checks, drag-reorder, modal flows), accept the project's existing convention — usually a manual walkthrough in `quickstart.md` — and only flag a gap if no such walkthrough item exists.

## Workflow

### 1. Locate the spec folder

- **If the user passed a path argument** (e.g. `specs/004-tagged-sources/` or `specs/004-tagged-sources`), use that folder directly. Accept it with or without a trailing slash; resolve it relative to the repo root if it isn't absolute. Do not require the current branch to match.
- **Otherwise**, read the current git branch (`git branch --show-current`) and use `specs/<branch>/`.
- If the chosen folder does not exist, stop and tell the user — do not guess at the most-recently-modified folder unless they explicitly ask.
- Required files: `spec.md` AND `plan.md`. If either is missing, stop and explain.

### 2. Extract requirements

From `spec.md`, harvest:

- **Functional Requirements** — typically `FR-001`, `FR-002`, … in a Requirements section.
- **Success Criteria** — typically `SC-001`, … (measurable outcomes).
- **Acceptance Scenarios** — the Given/When/Then bullets under each User Story.
- **Edge Cases** — the bulleted section that often follows.
- **Clarifications** — Q/A pairs that pinned down behaviour.

Build an in-memory checklist keyed by requirement ID and acceptance-scenario number. Skip requirements explicitly marked deferred or out of scope.

### 3. Extract testing intent from the plan

From `plan.md`, harvest:

- The **Testing** line in Technical Context (framework, scope, manual-walkthrough boundary).
- The **test files** listed under the source-tree block (`+ new` and `~ extend` entries in `Tests/`).
- Any explicit per-test purpose annotations (e.g. `+ new — trim, empty-after-trim, casing preservation`).
- Any Constitution-Check entry that justifies the testing approach.

Build a parallel list of tests with their stated coverage.

### 4. Cross-reference

For each requirement / acceptance scenario, identify the test(s) that exercise it. Use these rules:

- **Direct coverage** — a listed test's purpose mentions the requirement's behaviour. Mark COVERED.
- **Implicit coverage** — a listed test exercises the codepath the requirement runs through but doesn't name it. Mark COVERED-IMPLICITLY (worth a one-line note to the user — usually fine, sometimes a sign the test should be renamed or annotated).
- **Manual-walkthrough coverage** — `quickstart.md` step covers it AND the plan flags this requirement as UI-only. Mark COVERED-MANUAL.
- **No coverage** — Mark GAP. Note the regression risk: what silently breaks if this isn't tested?

### 5. Filter gaps with judgement

Before reporting, drop gaps that don't justify a test:

- Trivial type-system invariants the compiler already enforces.
- One-line glue functions whose failure mode is "feature obviously doesn't work, would be caught by integration test".
- Anything explicitly marked deferred in the spec.
- UI render details a human will see immediately during a manual walkthrough.

Keep gaps for:

- Anything with a silent failure mode (data corruption, wrong row returned, leaked state across projects/scopes, persistence drift, migration not idempotent).
- Anything a future refactor could break invisibly (case-insensitivity rules, normalisation, ordering, sentinel-vs-NULL handling).
- Anything where the test is the only specification of the contract (boundary behaviour, no-match paths, empty inputs).
- Anything called out in Clarifications — those Q/As exist precisely because the behaviour was ambiguous.

### 6. Report

Present a single coherent report with these sections, in order:

1. **Summary** — counts: N requirements, M covered, K gaps, J manual-walkthrough items.
2. **Coverage map** — a short table: requirement ID → test file (or `quickstart.md` step, or `GAP`). Group COVERED and COVERED-MANUAL together at the top, GAPs at the bottom. Skip COVERED-IMPLICITLY unless renaming would help.
3. **Recommendations** — for each gap, one line: *what test to add, which file (existing or new), what behaviour it pins down, why it matters for regression*. Do **not** write Given/When/Then bodies.
4. **Out-of-scope filtered** — a short list of things you considered and chose not to flag, with one-word reasons. This makes the user's confirmation informed.

Keep the report terse. Tables are fine. No filler.

### 7. Confirm before editing

Ask the user explicitly: "Apply these changes to `plan.md`?" — and accept partial answers ("apply the first two", "skip the migration test"). Do not edit before approval.

### 8. Update plan.md

When approved, make minimal, surgical edits to `plan.md`:

- **Add entries to the test file list** under `Tests/DocumentLMCoreTests/` (or the project's equivalent path) for each new test file. Match the existing `+ new — <purpose>` annotation style.
- **Extend existing test entries** if a gap belongs in a file already listed — append to its purpose annotation rather than creating a new file.
- **Update the Testing line** in Technical Context only if the scope materially changed (e.g. a new manual-walkthrough item was added, or a previously manual area now has automated coverage).
- **Do not** touch the Constitution Check table unless a verdict genuinely changes.
- **Do not** rewrite paragraphs for style. This is an audit pass, not a rewrite.

Show the user the edits made and stop. Do not run `/speckit-tasks` or commit anything — the user drives the next step.

## Output style

- Terse. No preamble, no "I will now…", no end-of-turn summaries beyond one sentence.
- Use the requirement IDs verbatim from `spec.md` (FR-001, SC-001, US1-AS3 for "User Story 1, Acceptance Scenario 3").
- Reference file paths as markdown links so the user can click them.
- If `spec.md` and `plan.md` disagree on scope (a requirement exists that the plan doesn't address at all, not just untested), flag it under a separate **Scope drift** section — do not paper over it with a new test recommendation.

## Boundaries

- Do not run tests. Do not write test code. Do not modify source files.
- Do not invent requirements that aren't in `spec.md`.
- Do not recommend coverage tooling, code-coverage thresholds, or CI changes — out of scope.
- If the project's plan structure deviates from the spec-kit shape (no `Testing` line, no test file list under a source tree), say so and ask the user how they want to proceed rather than improvising a new shape.
