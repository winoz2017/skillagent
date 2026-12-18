# 컴포넌트와 페이지 분류 기준

## 이름과 역할

실제 동작, 접근성 트리와 문맥, role·aria 상태, 네이티브 의미를 함께 확인한다. 태그명, CSS 클래스, 모양만으로 분류하지 않는다. 근거가 충돌하면 원본과 이유를 남겨 재확인한다. 문구는 Label 값으로 관리한다.

표의 영문 경로를 canonicalName으로 사용한다. 명세 제목, FigCraft 세트(단독은 마스터), 가이드와 매핑에서 대소문자까지 유지한다. 경로의 각 단어를 소문자로 바꾸고 /를 -로 바꾼 키를 명세 파일명과 토큰 접두사에 쓴다. 예를 들어 Navigation/Tab은 navigation-tab.md와 navigation-tab에 대응한다. 키 충돌 시 부모 역할이나 용도를 명시한다. 기존 이름은 legacyName에만 기록한다. Variant에는 실제 차이가 있는 State, Size, Presentation 등만 명시하고 기기명이나 표본 번호를 타입으로 쓰지 않는다. 인스턴스는 원본 마스터 경로와 실제 로컬 참조를 유지한다.

## 탐색 목록과 내부 구조

모든 유형을 화면별로 조사한다. 아래 자식은 관측 여부를 확인할 후보이며 누락된 속성을 추론해 만들지 않는다. 새로운 역할도 같은 규칙으로 확장한다.

| 역할 | 표준 경로 | 확인할 자식과 판별 근거 |
|---|---|---|
| 버튼 | Action/Button | LeadingIcon, Label, TrailingIcon, Loading. 명령 수행 여부 |
| 내비게이션 | Navigation/Menu, Navigation/Link | Group, Item, Icon, Label, Submenu. 이동 대상과 현재 위치 |
| 탭 | Navigation/Tabs, Navigation/Tab, Navigation/Panel | TabList, Tab, Indicator, Panel. 선택과 패널 연결. button 요소도 role=tab이면 탭 후보 |
| 입력 | Form/Input | Label, Field, Prefix, Value 또는 Placeholder, Suffix, Help, Error. 검색·읽기 전용 여부 |
| 체크박스 | Form/Checkbox | Box, Checkmark, Label. 다중 선택과 중간 상태 |
| 라디오 | Form/RadioGroup, Form/Radio | GroupLabel, Option, Dot, Label. 그룹 내 단일 선택 |
| 토글 | Form/Switch, Action/Toggle | Track, Thumb 또는 Icon, Label. 설정 전환과 눌림 버튼 구분 |
| 셀렉트 | Form/Select | Label, Trigger, Value, Chevron, Listbox, Option. 선택값과 펼침 상태 |
| 상품 카드 | Card/Product | Media, Badge, ProductName, Model, Description, Price, Action |
| 콘텐츠·뉴스 카드 | Card/Content, Card/News | Thumbnail, Category, Title, Summary, Date |
| 프로모션·배너 | Card/Promotion, Content/Banner | Artwork, Title, Copy, Action. 독립 배너와 반복 카드 구분 |
| 서비스·카테고리 카드 | Card/Service, Card/Category | Icon, Title, Description, Link |
| 리뷰·프로필 카드 | Card/Review, Card/Profile | Avatar, Name, Rating, Body, Meta |
| 배지 | Data/Badge | Indicator, Count, Label. 대상에 부속된 상태·수량 |
| 태그 | Data/Tag | Icon, Label, Remove. 분류·필터 여부 |
| 리스트 | Data/List, Data/Item | Items, Leading, Body, Trailing. 반복 순서와 중첩 |
| 테이블 | Data/Table | Caption, Header, Row, HeaderCell, Cell, Sort. 행·열 관계 |
| 모달·다이얼로그 | Overlay/Modal, Overlay/Dialog | Backdrop, Surface, Title, Body, Actions, Close. 모달은 배경 차단 구조, 다이얼로그는 대화 내용. 동일 노드를 중복 생성하지 않고 모달 대화상자는 Dialog의 Modal 속성과 Presentation으로 표현 |
| 토스트 | Feedback/Toast | Icon, Message, Action, Close. 일시 노출 근거 |
| 알림 | Feedback/Alert, Feedback/Notification | Severity, Title, Message, Timestamp, Action. 지속 경고와 알림 항목 구분 |
| 스켈레톤 | Feedback/Skeleton | Placeholder, Line, Block. 로딩 중 대체 관계 |
| 페이지 헤더 | Layout/Header | Logo, Navigation, Search, Utilities. 섹션 내부 제목과 구분 |
| 본문·섹션 | Layout/Main, Section/실제역할 | Heading, Controls, Content, Items, More. 섹션별 목적을 식별해 실제역할 자리를 고유 영문 이름으로 바꾼다 |
| 푸터 | Layout/Footer | LinkGroups, Contact, Legal, Copyright |

## 수집부터 완료까지

1. 화면별로 처음부터 끝까지 스크롤하며 지연 로딩과 반복 항목을 확인한다. references.md에 URL, viewport, 상태, 헤더·본문의 각 섹션·푸터 및 오버레이의 순서, 경계와 선택자를 기록한다. 가려진 영역은 안전하게 확인하고 기본 화면과 열린 상태를 분리한다.
2. dom-structure.json에 화면별 실제 노드의 sourceId, parentId, 순서, sectionId, selector, role, 상태, 텍스트, 원본 자산 URL, 경계, canonicalName과 분류 근거를 기록한다. computed-css.json과 sourceId로 연결한다. 장식과 단순 래퍼는 부모의 레이어나 스타일에 연결한다. 반복 항목과 상태별 출현을 모두 보존한다.
3. components/index.json에 유형별 canonicalName, 토큰 키, 명세 경로, 자식 역할과 순서, 상태, 모든 sourceId와 섹션을 연결한다. 탐색 결과를 관측·범위 내 미발견·확인 불가로 구분한다. 미발견은 생성하지 않는다. 확인 불가 사유와 영향을 기록한다. 동일 구조는 한 마스터와 여러 인스턴스로, 서로 다른 카드 용도와 구조는 별도 유형으로 분리한다.
4. 텍스트는 Text, 레이아웃은 편집 가능한 Frame과 가능한 Auto Layout, 아이콘은 원본 벡터, 사진·일러스트는 원본 자산으로 구성한다. 스크린샷과 잘라낸 화면은 비교 검수에만 쓴다. 카드·메뉴·모달·섹션·페이지를 한 장의 이미지로 대체하지 않는다. 반복 콘텐츠는 실제 인스턴스별 값으로 바꾸고 한 번만 등장하는 영역도 편집 가능한 계층으로 유지한다.
5. components-map.json에 마스터와 자식 참조를, style-guide-map.json에 화면·섹션별 모든 sourceId와 최종 레이어 또는 인스턴스 경로, 상태별 원본 대비 누락과 차이를 남긴다. 단순 래퍼 통합은 연결된 부모와 이유를 기록한다. 가이드용 인스턴스는 샘플 수에 포함하지 않는다. 파일을 다시 열어 이름, 자식 구조, 편집 가능 여부, 토큰과 인스턴스 연결, 섹션 순서 및 반복 수를 비교한다. 화면별 기대·일치·누락 수를 보고한다. 범위 내 미검증 영역, 이름 불일치, 누락, 이미지 대체가 남으면 해당 단계에서 중단하고 전체 완료로 기록하지 않는다.
