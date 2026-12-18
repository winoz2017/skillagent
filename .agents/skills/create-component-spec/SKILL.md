---
name: create-component-spec
description: 수집된 디자인 토큰, DOM, CSS를 기반으로 컴포넌트 제작 명세를 작성한다.
---

# create-component-spec

[역할·이름·구조 기준](../design-pipeline/references/catalog.md)을 읽고 적용한다. 유형별 명세와 components/index.json을 함께 만든다. 각 섹션과 하위 요소를 빠짐없이 연결하고 토큰 키와 이름을 대조한다.


## 1. 입력

- tokens.json
- DOM 수집 데이터
- CSS 수집 데이터

## 2. 실행 순서

1. 입력 파일의 존재 여부와 유효성을 확인한다.
2. DOM과 CSS에서 컴포넌트를 식별한다.
3. 컴포넌트의 Anatomy를 분석한다.
4. 디자인 토큰과 컴포넌트 속성을 연결한다.
5. 다음 항목을 정의한다.
   - Anatomy
   - Size
   - Spacing
   - Color
   - Typography
   - Border
   - Radius
   - Shadow
   - Layout
   - Variant
   - State
   - Default
   - Properties
   - Event
   - Motion
   - Responsive
   - Accessibility
6. 컴포넌트별 Variant 조합을 정의한다.
7. 기본값과 사용 가능한 조합을 명시한다.
8. FigCraft Component Properties와의 연결 관계를 정의한다.
9. 컴포넌트별 명세 파일을 생성한다.

## 3. 역할별 구성

공통 분류표의 모든 유형과 추가 발견 유형을 조사한다. 실제 관측한 상태, 역할별 Label과 Icon,
Size, Style 등 독립적인 차이만 속성으로 정의한다. 지원하지 않는 조합과 미확인 항목을 구분한다.
자식별 Text, Boolean, Instance Swap 가능 여부는 관측 내용과 실제 지원 기능으로 판단한다.

## 4. 산출물

components/index.json

docs/design-system/components/에 실제 식별한 컴포넌트별 명세를 Markdown으로 저장한다.
발견되지 않은 유형은 생성하지 않는다. 기존 미수집 명세는 제작 대상에서 제외한다.

## 5. 결과 확인

- 산출물 생성 여부를 확인한다.
- 디자인 토큰 참조 관계를 확인한다.
- Variant 조합의 중복과 누락을 확인한다.
- Component Properties의 연결 관계를 확인한다.
- 미확인 속성과 누락 사항을 기록한다.
- 다음 스킬인 create-figcraft-component에서 사용할 수 있는 구조인지 확인한다.

## 6. 공통 규칙

- 실제 수집값을 사용하고 임의 생성하지 않는다.
- 디자인 토큰이 존재하면 해당 토큰을 참조한다.
- 수집되지 않은 값을 추측하지 않는다.
- 테스트 코드는 작성하지 않는다.
- 도구 및 권한 부족 시 중단하고 보고한다.
- 필수 입력 파일이 없으면 누락된 파일을 보고한다.
