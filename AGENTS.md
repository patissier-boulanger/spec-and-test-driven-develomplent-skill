# Spec And Test Driven Development

This document is the compiled guidance for the `spec-and-test-driven-development` skill.

## Intent

Use this skill to keep implementation grounded in explicit behavior and executable proof. Avoid jumping straight to code when the requested outcome can first be clarified as a spec, converted into a checklist-style plan, and closed step by step through tests and verification.

All user-visible outputs must be written in Korean unless the user explicitly requests another language. This applies to interview questions, `spec.md`, `plan.md`, step notes, verification updates, and the final completion summary.

## Workflow

### 1. Interview When Needed

If the task is ambiguous:

- inspect the codebase before asking
- ask one structured question at a time
- offer concrete options with tradeoffs
- do not move forward until the ambiguity is reduced enough to write `spec.md`

### 2. Write A Minimal Spec

Write a compact `spec.md` that keeps the contract small and clear.

Default shape:

- `Goal`
- `Acceptance Criteria`

Add `Non-Goals`, `Scenarios`, or `Edge Cases` only when they materially reduce ambiguity.

### 3. Turn The Spec Into A Checklist Plan

Convert `spec.md` into a living `plan.md` checklist.

Each step should:

- lock one behavior contract
- choose the lowest useful test level
- start with a failing test
- define the smallest implementation target
- define how the step will be verified

Preferred test levels:

- business logic prefers `unit`
- UI behavior contracts prefer `integration`
- core user journeys use `e2e` only when lower levels cannot provide enough confidence

### 4. Close Each Step Explicitly

Each plan step should follow:

1. `Red`
2. `Green`
3. `Refactor`
4. `Verify`

Before changing a step from `- [ ]` to `- [x]`, apply the step close checklist.

Do not mark a step complete just because code was written. A step is closed only when:

- the target test passes
- the step still matches `plan.md`
- the result still matches `spec.md`
- nearby checks were run when needed
- the code follows existing project conventions
- remaining risk or missing verification is recorded in notes

### 5. Finish With A Completion Summary

When all relevant plan steps are checked, produce a completion summary for the current scope.

The completion summary should include:

- `Created`
- `Modified`
- `Tests Added Or Updated`
- `Verification`
- `Remaining Notes`

## Delivery Format

When reporting progress or completion, use:

```markdown
## Spec
- 목표: ...
- 완료 기준: ...

## Plan
- 현재 단계: ...
- 테스트 수준: ...

## Verification
- 실행한 검증: ...
- 남은 공백 또는 가정: ...
```

## Rule Index

- `rules/interview-workflow.md`
- `rules/spec-rules.md`
- `rules/plan-rules.md`
- `rules/step-close-checklist.md`
- `rules/completion-summary.md`
