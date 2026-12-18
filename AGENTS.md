# Project Instructions

## Design Agent

디자인 시스템 관련 작업은
design_agent 서브에이전트에 위임한다.

## Agent 실행 규칙

1. design_agent를 생성한다.
2. 사용자 입력을 전달한다.
3. Agent의 작업 완료를 기다린다.
4. 실행 결과를 확인한다.
5. 최종 결과를 사용자에게 보고한다.

## Pipeline

.codex/pipeline.toml

## Skills

.agents/skills/

[컴포넌트 명명 및 섹션 검증 기준](.agents/skills/design-pipeline/references/catalog.md)을 수집부터 최종 검증까지 적용한다.

## Output

docs/design-system/

## 공통 규칙

- 실제 수집값만 사용한다.
- 임의 데이터를 생성하지 않는다.
- 테스트 코드를 작성하지 않는다.
- 실패 시 중단하고 원인을 보고한다.
- Figma 게시 전 승인을 받는다.
