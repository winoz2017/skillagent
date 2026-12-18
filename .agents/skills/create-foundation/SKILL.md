---
name: create-foundation
description: CSS를 공통 디자인 요소로 분류한다.
---
# create-foundation

[역할·이름·구조 기준](../design-pipeline/references/catalog.md)을 읽고 적용한다. 값을 통합해도 출처별 sourceId, canonicalName 및 자식 역할의 대응 관계를 보존한다.


## 입력
computed-css.json

## 실행 순서
1. 색상
2. 타이포그래피
3. 크기와 여백
4. 테두리와 Radius
5. Shadow
6. Layout
7. Motion 분류
8. 중복값 통합 및 정규화

## 산출물
foundation.md, foundation.json

## 실행 세부 규칙
원본 값과 출처를 보존하고 정규화 과정에서 새로운 수치를 임의로 만들지 않는다.

## 결과 확인
산출물 및 연결 관계를 확인하고 누락 사항을 기록한다. 실제 생성 여부와 저장 경로를 보고한다.

## 공통 규칙
- 기본 산출물 경로: 프로젝트 루트의 `docs/design-system/`.
- 실행 전 필수 입력 파일과 도구 및 권한을 확인한다.
- 실제 수집값을 사용하고 임의 생성하지 않는다.
- 테스트 코드는 작성하지 않는다.
- 도구 및 권한 부족 또는 필수 입력 누락 시 중단하고 보고한다.
- 다음 스킬은 자동 실행하지 않는다.
