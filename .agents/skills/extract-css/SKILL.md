---
name: extract-css
description: 실제 적용된 CSS 및 DOM을 추출한다.
---
# extract-css

[역할·이름·구조 기준](../design-pipeline/references/catalog.md)을 읽고 적용한다. 하위 요소와 반복 항목 전체를 sourceId로 연결한다. 역할과 원본 근거로 canonicalName을 결정하고 CSS에도 전달한다. 미확정 역할은 추측해 토큰 이름으로 고정하지 않는다.


## 입력
references.md, URL

## 실행 순서
1. Size, Spacing, Color, Typography, Border, Radius, Shadow, Layout, Alignment, Position, State, Motion, Visibility, Interaction, Responsive 수집
2. 상태별 값과 미수집 항목 기록

## 산출물
computed-css.json, dom-structure.json

## 실행 세부 규칙
getComputedStyle을 사용하고 실제 관측한 상태와 viewport를 기록한다. 확인 불가능한 값은 미수집으로 표시한다.

## 결과 확인
산출물 및 연결 관계를 확인하고 누락 사항을 기록한다. 실제 생성 여부와 저장 경로를 보고한다.

## 공통 규칙
- 기본 산출물 경로: 프로젝트 루트의 `docs/design-system/`.
- 실행 전 필수 입력 파일과 도구 및 권한을 확인한다.
- 실제 수집값을 사용하고 임의 생성하지 않는다.
- 테스트 코드는 작성하지 않는다.
- 도구 및 권한 부족 또는 필수 입력 누락 시 중단하고 보고한다.
- 다음 스킬은 자동 실행하지 않는다.
