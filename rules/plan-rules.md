---
title: Plan Rules
impact: CRITICAL
impactDescription: Converts the spec into a small-step TDD plan that locks behavior through tests before implementation.
tags: plan, tdd, red-green-refactor, testing
---

## Plan Rules

Use this rule when `spec.md` is stable enough to turn into `plan.md`.

The goal of this stage is not to produce a broad implementation checklist.
The goal is to turn the spec into small executable contracts that can be locked one step at a time.

## Purpose

`plan.md` should translate the spec into a sequence of small TDD steps.
`plan.md` is not just a plan document. It is a living checklist that should be updated as work progresses.

A good plan:

- breaks the spec into small behavior slices
- chooses the right test level for each slice
- starts each slice with a failing test
- makes the smallest change needed to pass
- verifies the step before moving on

## Checklist Rule

`plan.md` must be written as a checklist.

Each step should start unchecked.
Mark a step as checked only after its verification gate passes.
Before marking a step complete, read `rules/step-close-checklist.md`.

Do not mark a step complete just because implementation code was written.
A step is complete only when the contract is locked by tests and verification.

If a step is started but not finished, keep it unchecked and update its notes instead of pretending it is done.

## Output Language

`plan.md` and all step status updates must be written in Korean unless the user explicitly requests another language.

This includes:

- step titles
- contract descriptions
- red, green, refactor, and verify lines
- notes
- completion status updates

## Testing Level Philosophy

Choose the lowest test level that can reliably lock the contract.

- business logic prefers `unit`
- UI behavior contracts prefer `integration`
- core user journeys use `e2e` only when lower levels cannot provide enough confidence

Do not force every change through all three levels.
Pick the cheapest level that gives strong confidence for that contract.

## Core Workflow

Each plan step should follow:

1. `Red` - write or update the smallest failing test for one behavior contract
2. `Green` - make the smallest implementation change that makes the test pass
3. `Refactor` - clean up only while keeping the contract protected
4. `Verify` - run the checks needed to close the step safely

Do not combine multiple unrelated contracts into one step.
If a step feels large, split it again.

## What A Step Must Contain

Each step in `plan.md` should clearly state:

- a checkbox item for the step
- the contract being locked
- the chosen test level: `unit`, `integration`, or `e2e`
- the red test to add or update
- the smallest implementation target
- the verification gate before the next step

## Step Design Rules

### 1. One Contract Per Step

Each step should lock one clear behavior.

Good:

- submitting invalid input shows an error
- archiving a completed item removes it from the default list

Avoid:

- implement the whole archive feature
- finish all validation behavior

### 2. Start From The Test

The first meaningful action in the step should be the failing test.

Do not write a step that starts with implementation and adds tests later.

### 3. Prefer User-Observable Tests

When the contract is user-facing, prefer tests that verify what a user or consuming system can observe.

For UI work:

- prefer role, label, text, and accessible-name queries
- prefer user interactions over internal method calls
- use `data-testid` only as an escape hatch
- avoid testing internal state, child component structure, or incidental implementation details

For reusable infrastructure or library code:

- public API contract tests are allowed
- internal implementation details are still not the target

### 4. Keep The Green Step Small

The implementation part of the step should be just large enough to satisfy the failing test.

If the change requires broad refactoring, separate the refactor into its own protected step or defer it until behavior is already locked.

### 5. Close The Step Before Advancing

Do not proceed to the next step until the current step has a passing test and has gone through verification.

If verification fails, stay on the current step.
Leave the checkbox unchecked until the step is actually closed.

## Recommended Shape

Use this structure in `plan.md`:

```markdown
# 계획

- [ ] 단계 1: [짧은 단계 제목]
  계약: ...
  테스트 수준: unit | integration | e2e
  레드: ...에 대한 실패 테스트를 추가하거나 수정
  그린: 통과를 위한 최소 구현
  리팩터: 테스트를 유지한 채 필요한 정리만 수행
  검증: 실행할 검증 ...
  메모: ...
```

Repeat with one small contract per step.

When a step passes verification, update it like this:

```markdown
- [x] 단계 1: [짧은 단계 제목]
  계약: ...
  테스트 수준: ...
  레드: ...
  그린: ...
  리팩터: ...
  검증: 통과
  메모: [선택적으로 결과 또는 남은 주의사항]
```

## Verification Gate

A step is ready to close only when:

- the targeted test now passes
- the step still matches `spec.md`
- nearby relevant checks have been run when needed
- assumptions or remaining gaps are explicit

## What To Avoid

Do not:

- write plan steps as broad feature phases
- start with implementation and bolt tests on later
- test implementation details when the contract is user-visible
- require `e2e` by default
- merge multiple contracts into one step just to go faster

## Output Contract

When this stage is done, `plan.md` should read like a checklist of executable contracts.

Each step should be small enough that someone can:

- write the failing test
- implement the change
- verify the result

without guessing what "done" means.

As execution progresses, the checklist should reflect real status:

- unchecked means not yet closed
- checked means verified and complete

When all relevant plan steps are checked, read `rules/completion-summary.md` and produce the final delivery summary for the current scope.
