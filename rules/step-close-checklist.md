---
title: Step Close Checklist
impact: CRITICAL
impactDescription: Defines the minimum gate for marking a plan step complete.
tags: verification, checklist, review, step-close
---

## Step Close Checklist

Use this rule before marking any `plan.md` step as complete.

This is not a broad code review.
This is the minimum close gate for changing a step from unchecked to checked.

## Purpose

A plan step should be checked only when its contract is actually closed.

That means:

- the intended test contract is satisfied
- the current step still matches `spec.md`
- the change fits the existing codebase conventions
- any remaining gaps are made explicit

## Close Rule

Do not mark a step as complete just because code was written.

Mark a step complete only when the verification gate has passed.

If a step is partially done, leave it unchecked and update the notes in `plan.md`.

## Output Language

All user-visible closeout output must be written in Korean unless the user explicitly requests another language.

This includes:

- checklist status updates
- notes in `plan.md`
- explanations for blocked or incomplete steps

## Required Checklist

Before changing `- [ ]` to `- [x]`, confirm:

- [ ] the target test for this step now passes
- [ ] the implementation satisfies the current step contract from `plan.md`
- [ ] the result still matches the intended behavior in `spec.md`
- [ ] nearby relevant checks were run when needed
- [ ] the code follows existing project conventions and patterns
- [ ] any remaining risk, assumption, or missing verification is recorded in notes

## Conventions Check

When checking conventions, prefer consistency with the existing codebase over introducing a new pattern.

Look for:

- naming consistent with nearby code
- file placement consistent with the current structure
- test style consistent with nearby tests
- reuse of existing patterns before introducing new abstractions
- no unnecessary refactor bundled into the step

## Conditional Checks

Apply these only when relevant to the current step.

### UI Step

If the step changes user-facing UI behavior, also confirm:

- [ ] the test checks user-observable behavior, not internal implementation details
- [ ] accessible queries such as role, label, text, or accessible name are preferred
- [ ] `data-testid` is used only when simpler user-facing queries are not practical

### Shared Infrastructure Step

If the step changes reusable infrastructure or library code, also confirm:

- [ ] the public contract is verified clearly
- [ ] the test does not overfit incidental internal details

### High-Risk Step

If the step affects a core user journey or risky boundary, also confirm:

- [ ] broader validation was run at the appropriate level
- [ ] the remaining risk is acceptable before moving on

## Failure Rule

If any required item fails:

- keep the step unchecked
- update the notes with the current blocker or gap
- fix the issue or narrow the step before continuing

Do not move to the next step while the current one is still open.

## Recommended Notes Format

When a step cannot be closed yet, update notes in this style:

```markdown
메모:
- integration 테스트 실패로 보류
- 주변 모듈과 맞추기 위해 네이밍 조정
- 더 넓은 회귀 검증은 아직 남아 있음
```

## Completion Meaning

`- [x]` means:

- the step contract is closed
- the current change is verified enough to continue
- the next step can start without hidden ambiguity from this one
