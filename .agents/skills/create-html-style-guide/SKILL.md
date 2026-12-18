---
name: create-html-style-guide
description: 디자인 토큰과 컴포넌트 명세를 기반으로
  인터랙티브 HTML 스타일 가이드와 샘플 UI를 제작한다.
---

# create-html-style-guide

[역할·이름·구조 기준](../design-pipeline/references/catalog.md)을 읽고 적용한다. components/index.json의 유형명, 역할, 섹션 순서와 하위 구조를 유지한다.


명시적으로 요청한 경우에만 수행한다. docs/design-system/을 기준으로 html/에서 ../tokens.css를 연결한다.

## 입력

- components/index.json

- foundation.json
- tokens.json
- tokens.css
- components/ 명세
- dom-structure.json
- computed-css.json

## 실행 순서

1. Foundation 및 Token 확인
2. CSS Variables 연결
3. 스타일 가이드 Navigation 제작
4. Color Palette 제작
5. Typography Scale 제작
6. Size 및 Spacing 가이드 제작
7. Radius 및 Shadow 가이드 제작
8. Motion 가이드 제작
9. Component Variant Matrix 제작
10. Component State 예제 제작
11. Component Playground 제작
12. HTML 및 CSS 코드 복사 기능 제작
13. Desktop Sample UI 제작
14. Mobile Sample UI 제작
15. 반응형 레이아웃 확인
16. Playwright 화면 검토
17. 최종 스크린샷 저장

## 기술 스택

- HTML5
- CSS3
- CSS Variables
- Vanilla JavaScript

## 산출물

- html/style-guide.html
- html/components.css
- html/components.js
- html/sample-desktop.html
- html/sample-mobile.html
- screenshots/html/

## 결과 확인

- 디자인 토큰 연결 확인
- 컴포넌트 명세 일치 확인
- Variant 및 State 확인
- Playground 동작과 코드 복사 확인
- Desktop 및 Mobile 화면 확인
- 화면 잘림 및 겹침 확인

## 공통 규칙

- 실제 수집값만 사용한다.
- 임의 디자인 토큰을 생성하지 않는다.
- tokens.css를 공통으로 사용한다.
- 컴포넌트 스타일을 중복 정의하지 않는다.
- 테스트 코드를 작성하지 않는다.
- 도구 및 권한 부족 시 중단하고 보고한다.
