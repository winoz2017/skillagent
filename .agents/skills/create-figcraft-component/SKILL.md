---
name: create-figcraft-component
description: 로컬 FigCraft 파일에서 컴포넌트와 Variant 제작과 검증을 수행한다.
---

# FigCraft 컴포넌트와 Variant

[역할·이름·구조 기준](../design-pipeline/references/catalog.md)을 읽고 적용한다. components/index.json과 실제 마스터의 이름 및 편집 가능한 자식 구조를 대조한다. 원본 화면 잘라내기를 금지한다.


docs/design-system/ 기준으로 아래 파일을 사용한다. 디자인 파일은 ../design-pipeline/SKILL.md의
로컬 디자인 파일 검증 규칙에 따라 FigCraft CLI로 제작하고 다시 조회한다. 실제 수집값만 사용한다.
도구, 입력, 권한이 없거나 검증에 실패하면 중단하고 원인을 보고한다.

## 입력

- components/index.json

components/, figcraft/variables-map.json, figcraft/styles-map.json

## 제작 및 검증

1. 명세별로 확인된 Anatomy와 Variant 조합만 구성하고 레이아웃, 간격, 변수 및 스타일을 연결한다.
2. Main Component와 지원되는 Component Set, Text, Boolean, Instance Swap 속성을 설정한다.
3. 실제 관측한 인터랙션을 지원 범위에서 반영한다. 인스턴스 연결과 속성을 검증하고 명세별 참조를 저장한다.

## 실제 디자인 파일과 함께 저장할 산출물

figcraft/components-map.json
