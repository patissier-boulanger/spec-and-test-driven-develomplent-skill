---
name: spec-and-test-driven-development
description: Defines behavior before code, writes a focused failing test before implementation, and verifies the smallest passing change. Use when building features or fixing bugs with a spec-first or test-driven workflow, or when the user asks for acceptance criteria, regression tests, red-green-refactor, or executable specs.
license: MIT
metadata:
  author: patissier-boulanger
  version: "0.1.0"
---

# Spec And Test Driven Development

## Use This Skill When

- the user wants specification-first implementation
- the request should start from acceptance criteria
- a bug fix needs a regression test first
- the safest path is red-green-refactor
- behavior is unclear and needs explicit scope before coding

## Core Workflow

1. If the request is ambiguous, clarify it through structured interview questions.
2. Write a concise `spec.md` that locks the behavior contract.
3. Convert the spec into a checklist-style `plan.md` with small TDD steps.
4. Complete each plan step through Red, Green, Refactor, and Verify.
5. Before checking a step complete, apply the step close checklist.
6. After all relevant plan steps are checked, write the completion summary.

## Output Language

All user-visible outputs must be written in Korean unless the user explicitly requests another language.

This includes:

- interview questions, options, recommendations, and summaries
- `spec.md`
- `plan.md`
- step notes and checklist status updates
- completion summaries

Code, file paths, API names, and identifiers may remain in their original language when needed for accuracy.

## Response Contract

Use this structure when the skill is active:

```markdown
## 스펙

- 목표: ...
- 완료 기준: ...

## 계획

- 현재 단계: ...
- 테스트 수준: unit | integration | e2e
- 먼저 실패해야 하는 테스트: ...

## 구현

- 통과시키는 최소 구현: ...

## 검증

- 실행한 검증: ...
- 남은 공백 또는 가정: ...
```

## Rule Files

Read the relevant rule files before acting:

- `rules/interview-workflow.md`
- `rules/spec-rules.md`
- `rules/plan-rules.md`
- `rules/step-close-checklist.md`
- `rules/completion-summary.md`

Use them in this order:

1. `rules/interview-workflow.md` when the request is still ambiguous
2. `rules/spec-rules.md` when writing or refining `spec.md`
3. `rules/plan-rules.md` when converting the spec into `plan.md`
4. `rules/step-close-checklist.md` before changing a plan step from `- [ ]` to `- [x]`
5. `rules/completion-summary.md` after all relevant plan steps are checked and the current scope is ready for handoff

## Working Defaults

- Prefer behavior over implementation detail.
- Prefer one small iteration over a broad rewrite.
- Prefer tests that would have failed before the change.
- Prefer explicit assumptions over silent guessing.
- Prefer Korean for every user-visible artifact.
