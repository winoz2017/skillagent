---
name: create-figcraft-variables
description: 로컬 FigCraft 파일에서 변수와 스타일 제작과 검증을 수행한다.
---

# FigCraft 변수와 스타일

[역할·이름·구조 기준](../design-pipeline/references/catalog.md)을 읽고 적용한다. 실제 역할별 토큰 키를 보존한다. 단위가 있는 숫자와 auto, none 등 키워드를 분리하고 변환 근거를 기록한다.


docs/design-system/ 기준으로 아래 파일을 사용한다. 디자인 파일은 ../design-pipeline/SKILL.md의
로컬 디자인 파일 검증 규칙에 따라 FigCraft CLI로 제작하고 다시 조회한다. 실제 수집값만 사용한다.
도구, 입력, 권한이 없거나 검증에 실패하면 중단하고 원인을 보고한다.

## 입력

tokens.json, foundation.json

## 제작 및 검증

1. Foundation과 토큰의 실제 참조를 확인하고 관측된 Primitive, Semantic, Component 컬렉션과 모드를 구성한다.
2. 지원하는 Alias, Text Style, Effect Style을 연결한다. 참조 누락과 순환을 확인한다.
3. 토큰별 변수 및 스타일의 로컬 참조를 각각의 매핑에 저장하고 원본 값과 대조한다.

## 실제 디자인 파일과 함께 저장할 산출물

figcraft/variables-map.json, figcraft/styles-map.json
