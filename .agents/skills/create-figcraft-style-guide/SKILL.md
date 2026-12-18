---
name: create-figcraft-style-guide
description: 로컬 FigCraft 파일에서 스타일 가이드와 샘플 UI 제작과 검증을 수행한다.
---

# FigCraft 스타일 가이드와 샘플 UI

[역할·이름·구조 기준](../design-pipeline/references/catalog.md)을 읽고 적용한다. components/index.json과 화면별 원본을 기준으로 모든 섹션을 편집 가능한 레이어로 조립한다. style-guide-map.json에 화면별 대응 관계와 누락 검증 결과를 저장한다.


docs/design-system/ 기준으로 아래 파일을 사용한다. 디자인 파일은 ../design-pipeline/SKILL.md의
로컬 디자인 파일 검증 규칙에 따라 FigCraft CLI로 제작하고 다시 조회한다. 실제 수집값만 사용한다.
도구, 입력, 권한이 없거나 검증에 실패하면 중단하고 원인을 보고한다.

## 입력

- components/index.json

foundation.json, tokens.json, components/, dom-structure.json, computed-css.json, figcraft/variables-map.json, figcraft/styles-map.json, figcraft/components-map.json, figcraft/library-guide.md

## 제작 및 검증

1. 기존 라이브러리에서 표지, 색상, 타이포그래피, 크기, 간격, Radius, Shadow, Motion 및 변수 참조를 시각화한다.
2. 실제 인스턴스로 Variant Matrix, 상태, 속성과 패턴 예제를 구성한다. 인스턴스를 분리하지 않는다.
3. 수집된 DOM과 CSS를 바탕으로 대상별 Desktop 및 Mobile 샘플을 구성한다. 토큰과 Auto Layout을 확인한다.
4. 최종 화면의 잘림과 겹침, 누락된 연결을 검토한다. 실제 가이드와 샘플의 화면을 각각 캡처하고
   화면별 로컬 참조와 검증 결과를 매핑 및 문서에 남긴다.

## 실제 디자인 파일과 함께 저장할 산출물

figcraft/style-guide-map.json, figcraft/style-guide.md, screenshots/style-guide/, screenshots/sample-ui/
