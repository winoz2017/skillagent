---
name: create-design-token
description: Foundation을 디자인 토큰으로 변환한다.
---
# create-design-token

[역할·이름·구조 기준](../design-pipeline/references/catalog.md)을 읽고 적용한다. Foundation의 역할 경로를 표준 키로 변환한다. 요소 태그명으로 이름을 다시 정하지 않는다. 원본 키와 역할 추적 정보를 유지한다.


## 입력
foundation.json

## 실행 순서
1. Primitive 생성
2. Semantic 생성
3. Component 생성
4. 참조 관계 연결
5. CSS Variables 변환

## 산출물
tokens.json, tokens.css

## 실행 세부 규칙
토큰 참조의 누락 및 순환 여부를 확인한다. 의미를 확인할 수 없는 토큰은 미확정으로 표시한다.

## 결과 확인
산출물 및 연결 관계를 확인하고 누락 사항을 기록한다. 실제 생성 여부와 저장 경로를 보고한다.

## 공통 규칙
- 기본 산출물 경로: 프로젝트 루트의 `docs/design-system/`.
- 실행 전 필수 입력 파일과 도구 및 권한을 확인한다.
- 실제 수집값을 사용하고 임의 생성하지 않는다.
- 테스트 코드는 작성하지 않는다.
- 도구 및 권한 부족 또는 필수 입력 누락 시 중단하고 보고한다.
- 다음 스킬은 자동 실행하지 않는다.
