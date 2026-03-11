---
title: Spec Rules
impact: CRITICAL
impactDescription: Locks the behavior contract before planning or implementation starts.
tags: spec, acceptance-criteria, contract, lightweight
---

## Spec Rules

Use this rule when the task is clear enough to define behavior but not yet ready for implementation planning.

The goal of this stage is to produce a concise `spec.md` that locks the contract for correctness.
`spec.md` should describe what must be true, not how the code should be written.

## Purpose

`spec.md` exists to remove ambiguity before planning and coding.

A good spec:

- defines the user-visible goal
- states acceptance criteria that can later be tested
- stays short enough to write and review quickly

## Default Shape

By default, `spec.md` should contain only:

- `Goal`
- `Acceptance Criteria`

That is the preferred shape.

## Optional Expansion

Add more sections only when they materially reduce ambiguity:

- `Non-Goals` when scope is likely to expand
- `Scenarios` when the main flow is easy to misunderstand
- `Edge Cases` when failure modes or special conditions materially affect the contract

Do not add long architecture notes, file-by-file plans, or implementation details.

## Output Language

`spec.md` must be written in Korean unless the user explicitly requests another language.

Section headings, explanations, and acceptance criteria should be in Korean.
Code symbols, file paths, API names, and identifiers may remain unchanged when needed for accuracy.

## Writing Rules

### 1. Write Behavior, Not Design

Describe observable outcomes, user-visible changes, system responses, or externally verifiable behavior.

Avoid implementation-first language such as:

- refactor the handler
- add a helper
- change the hook structure
- move logic into a service

Prefer behavior-first language such as:

- users can archive a completed item
- invalid input shows an error and blocks submission
- duplicate requests return a stable conflict response

### 2. Keep It Short

The spec should be just detailed enough to judge correctness and write a plan.

If a section does not change the contract, cut it.

### 3. Make Acceptance Criteria Testable

Each acceptance criterion should be specific enough that it can later map to one or more tests.

Good acceptance criteria describe:

- inputs or preconditions
- observable outputs or behavior
- errors or blocked states when relevant

Bad acceptance criteria are vague:

- improve usability
- make it cleaner
- support edge cases better

### 4. Do Not Over-Specify The Plan

`spec.md` should not prescribe the implementation order.
That belongs in `plan.md`.

The spec can imply testing needs, but it should not become a task list.

## Recommended Shape

Use this structure by default:

```markdown
# 스펙

## 목표
[짧은 문단 하나]

## 완료 기준
- ...
- ...
- ...
```

Expand only if needed:

```markdown
# 스펙

## 목표
[짧은 문단 하나]

## 비목표
- ...

## 완료 기준
- ...
- ...

## 엣지 케이스
- ...
```

## Quality Checks

Before considering `spec.md` complete, verify:

- the goal is understandable without implementation details
- acceptance criteria are testable
- the document is concise enough to read quickly
- any optional sections directly reduce ambiguity

## What To Avoid

Do not:

- turn `spec.md` into a design doc
- include implementation steps or file lists
- add extra sections by habit
- include optional future ideas as if they are in scope
- write acceptance criteria that cannot be verified

## Output Contract

When this stage is done, the result should be a `spec.md` that is stable enough to convert into `plan.md` without guessing.

If `plan.md` would still require major behavioral assumptions, return to interview mode or refine the spec first.
