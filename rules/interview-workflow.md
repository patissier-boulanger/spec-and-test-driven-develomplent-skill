---
title: Interview Workflow
impact: CRITICAL
impactDescription: Prevents premature planning or implementation when the behavior contract is still ambiguous.
tags: interview, requirements, clarification, scope
---

## Interview Workflow

Use this rule only when the task is too ambiguous to safely write `spec.md`.

The purpose of this stage is to clarify the behavior contract, not to design the implementation.
Only ask questions that materially affect scope, acceptance criteria, user-visible behavior, or test shape.

## When To Use

Enter interview mode only if at least one of these is true:

- the requested behavior is underspecified
- multiple valid interpretations would lead to different specs
- acceptance criteria are missing
- edge cases would materially change the contract
- proceeding would require silent guessing

Do not use interview mode if the task is already clear enough to write `spec.md`.

## Exit Goal

The interview is complete when there is enough clarity to write a stable `spec.md` with:

- goal
- non-goals
- main scenario or scenarios
- acceptance criteria
- relevant edge cases

If those cannot be written without guessing, remain in interview mode.

## Workflow

### 1. Explore Before Asking

Before asking questions, inspect the codebase and existing product patterns.

Look for:

- similar features or workflows
- existing naming and file conventions
- current UX or API behavior
- constraints that narrow the decision space

Do not ask blind questions that discovery could answer.

### 2. Identify Critical Decisions

Only ask about decisions that would materially affect:

- user-visible behavior
- scope
- acceptance criteria
- test boundaries
- rework risk

Avoid low-level implementation questions unless they are necessary to define the contract.

### 3. Ask One Question At A Time

Default to one question per turn.

Only ask multiple questions together when:

- they are tightly coupled
- splitting them would create unnecessary back-and-forth
- the user explicitly prefers batching

### 4. Offer Structured Options

For each question, provide 2-4 concrete options.

Each option should include:

- what the option means
- when it fits
- the main tradeoff

Whenever possible, recommend one option based on discovery.

### 5. Stop And Wait

After asking a question, stop.

Do not move to `spec.md`, `plan.md`, or implementation until the user answers, declines, or explicitly delegates the decision.

### 6. Summarize Before Exiting

When enough clarity is reached, summarize the resolved decisions before moving to spec writing.

The summary should capture:

- chosen direction
- confirmed scope
- non-goals
- deferred choices
- assumptions still in force

## Question Rules

- Ask only questions that change the contract.
- Prefer product-language over implementation-language.
- Keep options concrete and mutually exclusive when possible.
- Keep questions narrow enough to answer quickly.
- Prefer recommendation plus tradeoff over neutral option dumps.
- Avoid questions whose answers do not change the next artifact.

## Output Language

All user-visible interview output must be written in Korean unless the user explicitly requests another language.

This includes:

- question text
- option labels
- recommendations
- tradeoff explanations
- interview summaries

## Recommended Question Format

Use this structure:

```markdown
## 질문

[짧은 맥락]

## 추천안

[A 또는 B 또는 C] - [현재 기본값으로 가장 적합한 이유]

## 선택지

- A. [선택지]
  적합한 경우: ...
  트레이드오프: ...

- B. [선택지]
  적합한 경우: ...
  트레이드오프: ...

- C. [선택지]
  적합한 경우: ...
  트레이드오프: ...
```

If a structured question tool is available, use it.
If not, present the same structure in markdown and ask the user to reply with the option label or an alternative.

## What To Avoid

Do not:

- ask implementation-first questions too early
- ask several unrelated questions in one turn
- ask about choices already constrained by the codebase
- continue into planning while critical ambiguity remains
- over-interview when a reasonable assumption can be stated explicitly

## Output Contract

When leaving interview mode, produce a short handoff for spec creation:

```markdown
## 인터뷰 요약

- 목표 방향: ...
- 확정된 범위: ...
- 비목표: ...
- 주요 시나리오: ...
- 완료 기준 단서: ...
- 남아 있는 가정: ...
```
