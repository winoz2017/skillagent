---
name: create-figcraft-library
description: 로컬 FigCraft 파일에서 디자인 라이브러리 제작과 검증을 수행한다.
---

# FigCraft 디자인 라이브러리

[역할·이름·구조 기준](../design-pipeline/references/catalog.md)을 읽고 적용한다. components/index.json의 표준 경로로 분류한다. 메뉴와 탭, 카드 유형별 구조와 섹션 구성을 각각 문서화한다.


docs/design-system/ 기준으로 아래 파일을 사용한다. 디자인 파일은 ../design-pipeline/SKILL.md의
로컬 디자인 파일 검증 규칙에 따라 FigCraft CLI로 제작하고 다시 조회한다. 실제 수집값만 사용한다.
도구, 입력, 권한이 없거나 검증에 실패하면 중단하고 원인을 보고한다.

## 입력

- components/index.json

figcraft/variables-map.json, figcraft/styles-map.json, figcraft/components-map.json

## 제작 및 검증

1. 기존 문서에서 Cover, Foundations, Variables, Components, Patterns, Style Guide, Sample UI 영역을 수집 범위에 맞춰 정리한다.
2. 중복 컴포넌트를 만들지 않고 기존 인스턴스를 유지한다. 이름, Variant, 변수와 스타일 연결을 검증한다.
3. 실제 라이브러리 구조와 인스턴스 사용 방법을 가이드에 기록한다. 외부 게시 절차를 수행하지 않는다.

## 실제 디자인 파일과 함께 저장할 산출물

figcraft/library-guide.md
