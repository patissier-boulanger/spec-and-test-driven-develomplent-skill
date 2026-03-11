# Spec And Test Driven Development

A distributable Agent Skill repository for spec-first, test-driven implementation work.

The structure follows the style of shareable skill repos such as Vercel's `agent-skills` packages, with a root `SKILL.md`, supporting rule files, and repository metadata.

## Repository Structure

- `SKILL.md` - entry point for Agent Skills compatible clients
- `AGENTS.md` - compiled human-readable guidance for agents and maintainers
- `metadata.json` - package metadata for distribution
- `rules/` - modular rule files for the workflow

## Skill Focus

This skill helps an agent:

- clarify ambiguous requests before planning
- write a minimal `spec.md` that locks the behavior contract
- convert the spec into a checklist-style `plan.md`
- execute each step through Red, Green, Refactor, and Verify
- close each step with an explicit verification checklist
- finish with a completion summary that reports created files, modified files, tests, verification, and remaining notes

All user-visible outputs are intended to be written in Korean by default unless the user explicitly requests another language.

## Included Rule Areas

- `interview-workflow` - clarify ambiguous requirements through structured questions
- `spec-rules` - keep `spec.md` minimal, behavior-first, and testable
- `plan-rules` - turn the spec into a checklist of small executable TDD steps
- `step-close-checklist` - decide when a plan step can be marked complete
- `completion-summary` - report the final delivered outcome for the current scope

## Publishing Notes

This repo intentionally keeps the skill source in plain Markdown and JSON so it can be copied into another skill registry, published as a GitHub repository, or consumed directly by tools that support Agent Skills.

---

# Spec And Test Driven Development (한국어)

명세 우선, 테스트 주도 구현을 위한 배포형 Agent Skill 저장소입니다.

루트 `SKILL.md`, 보조 규칙 파일, 메타데이터 파일을 두는 공유형 스킬 저장소 구조를 따릅니다.

## 저장소 구조

- `SKILL.md` - Agent Skills 호환 클라이언트가 읽는 진입점
- `AGENTS.md` - 에이전트와 유지보수자를 위한 컴파일된 가이드
- `metadata.json` - 배포용 메타데이터
- `rules/` - 워크플로우를 구성하는 단계별 규칙 파일

## 스킬 목적

이 스킬은 에이전트가 다음 흐름으로 작업하도록 유도합니다.

- 모호한 요청은 먼저 인터뷰로 명확화
- 최소한의 `spec.md` 로 행동 계약 고정
- `spec.md` 를 체크리스트형 `plan.md` 로 변환
- 각 단계를 `Red -> Green -> Refactor -> Verify` 순서로 수행
- 각 step 을 별도 close checklist 로 닫기
- 마지막에 completion summary 로 결과 보고

또한 사용자에게 보여지는 출력은, 사용자가 다른 언어를 명시적으로 요청하지 않는 한 기본적으로 한국어로 작성되도록 설계되어 있습니다.

## 포함된 규칙 파일

- `interview-workflow` - 구조화된 질문으로 요구사항을 명확히 함
- `spec-rules` - `spec.md` 를 짧고 테스트 가능한 행동 계약으로 유지함
- `plan-rules` - 스펙을 작은 실행 가능한 TDD 단계 체크리스트로 변환함
- `step-close-checklist` - 각 plan step 을 완료 처리할 수 있는지 판정함
- `completion-summary` - 현재 범위의 최종 산출물과 검증 결과를 요약함

## 배포 메모

이 저장소는 스킬 소스를 Markdown 과 JSON 중심으로 유지하여, 다른 스킬 레지스트리로 복사하거나 GitHub 저장소로 배포하거나 Agent Skills 를 지원하는 도구에서 직접 사용할 수 있도록 구성되어 있습니다.
