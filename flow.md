# 디자인 시스템 실행 흐름

기본 실행(`full`)은 웹사이트를 수집해 **로컬 FigCraft 스타일 가이드와 데스크톱·모바일 화면**을 만든다. HTML은 명시적으로 요청할 때만 제작한다. 외부 디자인 서비스에 연결하거나 게시하지 않는다.

## 1. 요청과 실행 범위

```mermaid
flowchart TD
    U["사용자 요청"] --> M["메인 에이전트가 design_agent에 위임"]
    M --> A["design_agent가 파이프라인과 분류 기준 확인"]
    A --> Q{"실행 모드"}
    Q -->|full| F["1~9단계 기본 실행<br/>HTML 요청 시 10단계 추가"]
    Q -->|single| S["지정한 한 단계<br/>HTML 단독은 10단계"]
    Q -->|range| R["시작부터 종료 ID까지 포함"]
    Q -->|resume| P["기존 상태와 출처 재검증<br/>유효한 완료 단계 다음부터 재개"]
    Q -->|validate| V["기존 결과만 읽고 검증<br/>파일과 실행 기록 유지"]
    F --> E["선택한 단계를 번호순으로 실행"]
    S --> E
    R --> E
    P --> E
    E --> B["완료 또는 중단 결과 반환"]
    V --> B
    B --> Z["메인 에이전트가 결과를 확인하고 사용자에게 보고"]
```

범위 밖의 선행 단계는 기존 산출물을 검증해 사용한다. 필요한 입력이 없으면 해당 단계를 임의로 추가 실행하지 않고 중단한다.

## 2. 전체 실행 순서

아래 화살표는 `full`에서 각 단계가 검증을 통과한 뒤의 실행 순서를 나타낸다. 다음 스킬을 호출하는 주체는 `design_agent`다.

```mermaid
flowchart TD
    Start["URL · 수집 범위 · 화면 크기 확인"] --> A
    subgraph data["웹사이트 수집과 설계"]
        A["01 Playwright로 화면과 섹션 수집"] --> B["02 DOM과 CSS 추출 · 역할 확정"]
        B --> C["03 기초 값 정리"]
        C --> D["04 디자인 토큰 생성"]
        D --> E["05 컴포넌트 명세와 색인 작성"]
    end
    E --> F
    subgraph local["FigCraft CLI로 로컬 파일 제작"]
        F["06 변수와 스타일 생성"] --> G["07 마스터와 변형 제작"]
        G --> H["08 라이브러리 구성"]
        H --> I["09 스타일 가이드와 전체 화면 조립"]
    end
    I --> J{"HTML도 요청했는가?"}
    J -->|예| K["10 HTML 가이드와 샘플 화면 제작"]
    K --> L["브라우저 검증 · FigCraft와 토큰 및 속성 대조"]
    J -->|아니요| N["최종 파일과 화면 검증"]
    L --> N
    N -->|통과| O["완료 보고"]
```

### 단계별 의존성과 주요 산출물

선행 ID는 [파이프라인 v3.0.0](.codex/pipeline.toml)의 `depends_on` 값이다. 예를 들어 HTML만 만들 때는 2~5단계의 유효한 결과를 사용하며 FigCraft 제작 단계는 생략한다. 경로는 `docs/design-system/` 기준이다.

| ID | 스킬 | 선행 ID | 주요 산출물 |
|---|---|---|---|
| 1 | [collect-reference](.agents/skills/collect-reference/SKILL.md) | 없음 | `references.md`, `screenshots/` |
| 2 | [extract-css](.agents/skills/extract-css/SKILL.md) | 1 | `computed-css.json`, `dom-structure.json` |
| 3 | [create-foundation](.agents/skills/create-foundation/SKILL.md) | 2 | `foundation.md`, `foundation.json` |
| 4 | [create-design-token](.agents/skills/create-design-token/SKILL.md) | 3 | `tokens.json`, `tokens.css` |
| 5 | [create-component-spec](.agents/skills/create-component-spec/SKILL.md) | 2, 4 | `components/`의 유형별 명세와 `index.json` |
| 6 | [create-figcraft-variables](.agents/skills/create-figcraft-variables/SKILL.md) | 3, 4 | `figcraft/variables-map.json`, `figcraft/styles-map.json` |
| 7 | [create-figcraft-component](.agents/skills/create-figcraft-component/SKILL.md) | 5, 6 | `figcraft/components-map.json` |
| 8 | [create-figcraft-library](.agents/skills/create-figcraft-library/SKILL.md) | 5, 6, 7 | `figcraft/library-guide.md` |
| 9 | [create-figcraft-style-guide](.agents/skills/create-figcraft-style-guide/SKILL.md) | 2~8 | `figcraft/style-guide.md`, `figcraft/style-guide-map.json`, 가이드와 샘플 화면 캡처 |
| 10 | [create-html-style-guide](.agents/skills/create-html-style-guide/SKILL.md) | 2~5 | `html/style-guide.html`, 공통 CSS·JS, 데스크톱·모바일 HTML, `screenshots/html/` |

6~9단계에서는 `figcraft/`에 실제 디자인 파일을 저장하고 다시 열어 이전 단계의 참조가 유지되는지 확인한다. 매핑 파일과 가이드만 있으면 검증을 통과하지 못한다.

## 3. 단계별 검증과 중단

```mermaid
flowchart TD
    A["pending · 다음 단계의 SKILL.md 확인"] --> B{"필수 입력과 도구 및 권한이 있는가?"}
    B -->|아니요| C["blocked · 부족한 조건 기록"]
    B -->|예| D["running · 스킬 실행"]
    D -->|실행 오류| E["failed · 오류 기록"]
    D -->|실행 성공| F{"산출물과 참조 검증 통과?"}
    F -->|아니요| E
    F -->|예| G["completed · 단계 결과와 경로 기록"]
    G --> H{"선택한 단계가 남았는가?"}
    H -->|예| A
    H -->|아니요| I{"선택 범위의 최종 검증 통과?"}
    I -->|아니요| E
    I -->|예| J["완료 보고서 저장"]
    C --> K["즉시 중단 · 원인과 진행 범위 보고"]
    E --> K
```

- **화면 검증** — 원본 요소의 `sourceId`와 역할별 `canonicalName`을 명세 색인과 최종 레이어에 연결한다. 섹션 순서, 반복 수, 이름, 편집 가능한 자식 구조를 대조한다. 화면 캡처는 비교에만 쓴다. 미검증 영역, 누락, 이름 불일치 또는 화면 이미지 대체가 남으면 중단한다.
- **재개** — 입력이 바뀌면 영향을 받는 후속 단계를 `stale`로 표시한다. v3 이전 또는 버전 미상 자료는 이력으로 보존하고 1단계부터 다시 수집한다. 재개 범위에 1단계가 없으면 중단한다. 현행 자료는 URL, 범위, 화면 크기와 역할·섹션 연결을 재검증한다. 5단계의 색인이 없으면 해당 단계부터 재검증한다.
- **기록** — `pipeline-state.json`은 진행 상태와 실제 경로를, `pipeline-report.md`는 완료 또는 중단 결과를 담는다. CLI 명령과 결과는 `figcraft/cli-execution-log.md`에 남긴다. 읽기 전용 `validate`에서는 기록을 변경하지 않는다.

## 설정과 규칙

[위임 규칙](AGENTS.md) · [에이전트 지침](.codex/agents/design-agent.toml) · [도구 설정](.codex/config.toml) · [실행 제어](.agents/skills/design-pipeline/SKILL.md) · [컴포넌트 명명 및 섹션 검증](.agents/skills/design-pipeline/references/catalog.md)
