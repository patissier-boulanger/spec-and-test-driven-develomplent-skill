---
title: Completion Summary
impact: HIGH
impactDescription: Defines the final delivery report shown after all plan steps are complete.
tags: completion, summary, delivery, reporting
---

## Completion Summary

Use this rule after all relevant `plan.md` steps have been completed and checked.

This summary is the final delivery report for the current scope.
Its job is to show what was created, what was changed, what was tested, and what still remains.

## Purpose

The plan checklist shows whether each step is closed.
The completion summary shows the final outcome of the whole task.

Use it to make the finished work easy to review without rereading the entire plan.

## When To Use

Use this rule only when:

- the relevant plan steps are checked
- the current scope is complete enough to hand off
- the remaining notes no longer block delivery for the current spec

Do not write the completion summary in the middle of unfinished work.

## Required Sections

The final summary should include:

- `Created`
- `Modified`
- `Tests Added Or Updated`
- `Verification`
- `Remaining Notes`

Always include file paths for created and modified files.

## Output Language

The completion summary must be written in Korean unless the user explicitly requests another language.

Use Korean section headings and explanations.
File paths, code symbols, test names, and identifiers may remain unchanged when needed for accuracy.

## Section Rules

### Created

List every newly created file relevant to the current scope.

Use full repo-relative paths.

### Modified

List every modified file relevant to the current scope.

Use full repo-relative paths.

### Tests Added Or Updated

For each new or updated test, include:

- the test file path
- the behavior or contract it now covers

Prefer behavior descriptions over test implementation details.

### Verification

Record what was actually run.

Use clear status labels such as:

- `통과`
- `미실행`
- `보류`

Do not imply checks were run if they were not actually executed.

### Remaining Notes

List anything that is still true after completion, such as:

- intentionally deferred work
- remaining risks
- assumptions still in force
- checks not run

If nothing remains, say `None`.

## Output Rules

- Keep the summary concise and scannable.
- Prefer repo-relative file paths in backticks.
- Do not repeat the whole plan.
- Do not claim completion beyond the current spec scope.
- Do not hide unverified areas.

## Recommended Shape

Use this format:

```markdown
## 완료 요약

### 생성

- `path/to/file`

### 수정

- `path/to/file`

### 추가 또는 수정한 테스트

- `path/to/test-file`: ... 계약을 커버

### 검증

- 통과: ...
- 미실행: ...

### 남은 메모

- 없음
```

## Completion Meaning

A good completion summary makes it easy to answer:

- what changed
- where it changed
- what behavior is now covered by tests
- what was actually verified
- what still needs awareness after handoff
