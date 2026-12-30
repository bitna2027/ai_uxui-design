# 베비첵(Babycheck) 디자인 시스템 규칙

- 문서 버전: v0.1
- 작성일: 2026-12-23
- 적용 범위: 확정 디자인 방향 및 첨부 Low-fi Wireframe (S01–S08)
- 기준 화면: 375 × 812px (기존 작업 기준)
- 상태: 디자인 규칙 정의안 / 화면 미적용

## 0. 문서 사용 규칙

| 표기 | 의미 |
|---|---|
| **[확정]** | 사용자가 확정한 디자인 방향과 제외 요소 또는 첨부 와이어프레임에서 확인되는 기능·구조 |
| **[기존 제안]** | 앞선 디자인 방향 분석에서 제안했던 값으로, 최종 승인되지 않은 값 |
| **[신규 제안]** | 본 문서에서 새롭게 구체화하거나 조정한 디자인 토큰·수치·스타일. 승인 전 검토 대상 |

와이어프레임의 화면 순서, 기능, 문구, 정보 위계, 버튼 개수·배치·동작 및 상태 전환을 변경하지 않는다. 화면에서 확인할 수 없는 동작은 정의하지 않는다. 아래 크기 및 컬러는 원본 이미지의 실측값이 아니라 구현 후보값이다. 모든 토큰은 CSS custom property로 복사해 사용할 수 있다. 별도 표기가 없는 세부 컴포넌트 수치는 **[신규 제안]** 으로 간주한다.

---

## 1. Design Principles

### 1.1 디자인 콘셉트 [확정]

**Warm & Smart Care — 따뜻한 감성과 명확한 정보 전달이 공존하는 스마트 육아용품 관리 서비스.**

| 우선순위 | 원칙 | 적용 기준 |
|---|---|---|
| 1 | Trustworthy / 신뢰감 | 정확하고 명확한 상태 표현, 안정된 브랜드 컬러, 읽기 쉬운 정보 위계 |
| 2 | Warm / 따뜻함 | 저채도 뉴트럴 컬러, 친근하고 절제된 아이콘, 자연스러운 제품 이미지 |
| 3 | Intuitive / 직관성 | 현재 상태와 주요 행동의 시각적 구분, 일관된 선택·피드백 스타일 |
| 4 | Refined / 세련됨 | 최소한의 장식, 정제된 라운드, 일관된 여백, 낮은 시각적 밀도 |

### 1.2 레퍼런스 적용 [확정]

- Reference 01: 상태 강조 컬러, 개인화 메시지 및 타이포그래피 위계, 제품 카드와 상태 배지.
- Reference 02: 전체 톤앤매너, 브랜드 컬러, 타이포그래피, 레이아웃·여백, Border·Shadow, 제품 이미지.
- Reference 03: 기능 이해도와 정서적 친밀감을 위한 간결하고 친근한 아이콘.

### 1.3 제외 요소 [확정]

- 육아 앱이라는 이유로 과도하게 사용하는 파스텔 컬러와 캐릭터.
- 고채도 컬러가 화면 전체를 차지하는 구성.
- 핵심 정보를 가리는 대형 감성 이미지.
- 모든 콘텐츠를 그림자가 있는 카드로 처리하는 방식.
- 상태 구분과 주요 CTA에 동일한 강조색을 사용하는 방식.

---

## 2. Color

### 2.1 컬러 토큰 및 용도

[기존 제안] 컬러는 이전 제안의 값을 유지한다. [신규 제안]은 대비·의미 분리를 위해 보완한 값이다.

| CSS 변수 | HEX | 용도 | 구분 |
|---|---|---|---|
| --color-primary | #254E40 | 주요 CTA, 활성 탭·선택 컨트롤 | 기존 제안 |
| --color-primary-pressed | #1B3B31 | 주요 CTA 눌림 | 신규 제안 |
| --color-on-primary | #FFFFFF | 주요 CTA 텍스트·아이콘 | 신규 제안 |
| --color-selected-bg | #E8F1EC | 선택 배경 | 기존 제안 |
| --color-background | #FAF8F5 | 기본 웜 화이트 배경 | 기존 제안 |
| --color-surface | #FFFFFF | 콘텐츠 카드·헤더·하단 영역 | 기존 제안 |
| --color-neutral-bg | #F3F2EF | 빈 상태 및 중립적인 정보 안내 | 신규 제안 |
| --color-text-primary | #171C19 | 화면 제목·핵심 정보 | 기존 제안 |
| --color-text-secondary | #666B67 | 보조 문구·메타 정보 | 기존 제안 |
| --color-border | #E5E7E3 | 장식적 구분선·카드 경계 | 기존 제안 |
| --color-border-control | #89948E | 입력 필드·미선택 컨트롤의 식별 가능한 외곽선 | 신규 제안 |
| --color-attention | #AD4438 | 교체·점검 시점 텍스트·아이콘 | 신규 제안(이전 코랄 #D85C4C를 대비 보완) |
| --color-attention-bg | #FDF0EC | 교체·점검 안내 배경 | 기존 제안 |
| --color-success | #36745C | 등록·저장 완료 아이콘·완료 상태 | 신규 제안 |
| --color-success-bg | #E8F1EC | 완료 아이콘 배경 | 신규 제안 |
| --color-error | #9D3440 | 처리 실패·연결 실패 텍스트·아이콘 | 신규 제안 |
| --color-error-bg | #FBEDEF | 실패 안내 배경 | 신규 제안 |
| --color-disabled-bg | #EEF0EE | 비활성 버튼·컨트롤 | 신규 제안 |
| --color-disabled-text | #666B67 | 비활성 문구 | 신규 제안 |
| --color-disabled-border | #D7DBD7 | 비활성 외곽선 | 신규 제안 |
| --color-focus | #254E40 | 키보드 포커스 링 | 신규 제안 |

```css
:root {
  --color-primary: #254E40;
  --color-primary-pressed: #1B3B31;
  --color-on-primary: #FFFFFF;
  --color-selected-bg: #E8F1EC;
  --color-background: #FAF8F5;
  --color-surface: #FFFFFF;
  --color-neutral-bg: #F3F2EF;
  --color-text-primary: #171C19;
  --color-text-secondary: #666B67;
  --color-border: #E5E7E3;
  --color-border-control: #89948E;
  --color-attention: #AD4438;
  --color-attention-bg: #FDF0EC;
  --color-success: #36745C;
  --color-success-bg: #E8F1EC;
  --color-error: #9D3440;
  --color-error-bg: #FBEDEF;
  --color-disabled-bg: #EEF0EE;
  --color-disabled-text: #666B67;
  --color-disabled-border: #D7DBD7;
  --color-focus: #254E40;
}
```

### 2.2 상태 컬러 규칙 [신규 제안]

| 의미 | 배경 | 전경 | 사용 예 |
|---|---|---|---|
| 주요 행동 | primary | on-primary | 준비하기, 교체 준비하기, 선택한 제품 저장하기 |
| 선택 | selected-bg | primary | 선택된 카테고리·라디오 카드·보관함 탭 |
| 사용 중 | neutral-bg | text-primary | 현재 사용 상태 |
| 교체 예정·점검 | attention-bg | attention | 재확인 안내·교체 예정 배지 |
| 졸업 | neutral-bg | text-secondary | 완료된 제품 상태 |
| 처리 성공 | success-bg | success | 등록 완료·저장 완료 |
| 처리 실패 | error-bg | error | 구매 실패·자동 등록 실패·저장 실패·연결 실패 |
| 데이터 없음 | neutral-bg | text-primary | 검색 결과 없음·보관 제품 없음·추천 후보 없음 |
| 정보 부족 | neutral-bg | text-primary | 제품 사용 정보 부족·추천 근거 부족 |
| 비활성 | disabled-bg | disabled-text | 와이어프레임에서 비활성화된 CTA |

- 색만으로 의미를 전달하지 않는다. 기존 제목·레이블·체크·외곽선과 함께 표시한다.
- 교체 예정은 주의(코랄), 처리 실패는 오류(딥레드), CTA는 딥그린으로 의미를 분리한다.
- 등록 완료 아이콘은 success를 사용하며 primary와 구분한다.
- 화면 전체에 코랄·고채도 컬러를 깔지 않는다.
- 일반 텍스트 대비 4.5:1 이상, 핵심 컨트롤 경계 3:1 이상을 구현 목표로 검수한다. 제안 조합 계산값: primary/white 9.36:1, text-primary/background 16.28:1, text-secondary/white 5.43:1, attention/attention-bg 5.15:1, success/success-bg 4.78:1, error/error-bg 6.16:1, border-control/white 3.14:1. 전체 접근성 적합성은 실제 적용 후 별도 검증한다.

---

## 3. Typography

### 3.1 서체 및 스타일

- [기존 제안] Pretendard, 산세리프 기반.
- [신규 제안] 가변 폰트 또는 400·500·600·700 굵기 적용. 설치 여부에 따라 시스템 산세리프 fallback 사용.
- 굵기·크기만으로 표현된 역할을 화면마다 달리 적용하지 않는다.

| 스타일 | Size | Line height | Weight | 적용 예 | 구분 |
|---|---:|---:|---:|---|---|
| Headline | 28px | 38px | 700 | 개인화 메시지·추천 시작 문구 | 크기·굵기 기존 제안, 행간 신규 |
| Screen title | 22px | 30px | 700 | 내 제품 보관함·화면 내 타이틀 | 크기·굵기 기존 제안, 행간 신규 |
| Section title | 18px | 26px | 600 | 추천 섹션, 상태 확인 제목 | 크기·굵기 기존 제안, 행간 신규 |
| Body | 16px | 24px | 400 | 안내 및 설명 | 크기·굵기 기존 제안, 행간 신규 |
| Body medium | 14px | 20px | 500 | 카드 제품명·정보 행·탭 | 신규 제안 |
| Caption | 14px | 20px | 400 | 사용 기간·보조 설명 | 크기·굵기 기존 제안, 행간 신규 |
| Label | 12px | 18px | 500 | 상태 배지·내비게이션 라벨 | 크기·굵기 기존 제안, 행간 신규 |
| Button | 16px | 24px | 600 | 주요 및 보조 버튼 | 신규 제안 |
| Header title | 18px | 26px | 600 | 상단 앱바 제목 | 신규 제안 |

```css
:root {
  --font-family-base: Pretendard, -apple-system, BlinkMacSystemFont, "Noto Sans KR", sans-serif;
  --font-weight-regular: 400;
  --font-weight-medium: 500;
  --font-weight-semibold: 600;
  --font-weight-bold: 700;
  --font-size-headline: 28px;
  --line-height-headline: 38px;
  --font-size-screen-title: 22px;
  --line-height-screen-title: 30px;
  --font-size-section-title: 18px;
  --line-height-section-title: 26px;
  --font-size-body: 16px;
  --line-height-body: 24px;
  --font-size-caption: 14px;
  --line-height-caption: 20px;
  --font-size-label: 12px;
  --line-height-label: 18px;
  --font-size-button: var(--font-size-body);
  --line-height-button: var(--line-height-body);
  --font-size-header: var(--font-size-section-title);
  --line-height-header: var(--line-height-section-title);
  --letter-spacing-default: 0px;
  --letter-spacing-title: -0.3px;
}
```

- 가격 및 날짜·월령·용량은 tabular-nums를 사용해 비교 시 읽기 흐름을 유지한다.
- 제목은 긴 이름과 메시지에 맞춰 줄바꿈을 허용한다. 폰트 크기 축소나 고정 높이로 의미 있는 정보를 잘라내지 않는다.
- 제품명은 2줄 이상이 필요한 경우 카드 높이를 확장한다. 제품 상태, 안내, 오류 문구를 말줄임표로 숨기지 않는다.

---

## 4. Layout & Grid

[확정] 첨부 화면의 헤더 → 기존 본문 구성 → 기존 하단 CTA 또는 내비게이션 순서를 유지한다. 알림 화면은 운영체제 잠금 화면을 표현한 것이며 앱 자체 레이아웃과 구별한다.

| 항목 | 기준 | 구분 |
|---|---|---|
| 기준 아트보드 | 375 × 812px | 기존 작업 기준 |
| 좌·우 페이지 마진 | 20px | 기존 제안 |
| 본문 가용 너비 | 335px (375 - 40) | 신규 산출 |
| 컬럼 | 4개, 균등 | 신규 제안 |
| Gutter | 12px | 신규 제안 |
| 컬럼 너비 | 74.75px (375px 기준) | 신규 산출 |
| 헤더 콘텐츠 높이 | 최소 56px, safe area 제외 | 신규 제안 |
| 하단 내비게이션 콘텐츠 높이 | 최소 60px, safe area 제외 | 신규 제안 |
| 하단 CTA 영역 패딩 | 좌우 20px, 상하 12px + 하단 safe area | 신규 제안 |

```css
:root {
  --layout-reference-width: 375px;
  --layout-reference-height: 812px;
  --layout-page-padding: 20px;
  --grid-columns: 4;
  --grid-gutter: 12px;
  --grid-column-reference-width: 74.75px;
  --header-min-height: 56px;
  --nav-min-height: 60px;
  --action-area-padding-y: 12px;
  --safe-top: env(safe-area-inset-top, 0px);
  --safe-bottom: env(safe-area-inset-bottom, 0px);
}
```

- 375 × 812px는 설계 기준이지 모든 화면을 고정하는 CSS width/height가 아니다. 본문은 실제 뷰포트 너비에 맞춘다.
- Safe area와 OS 상태바·홈 인디케이터 영역은 기기에서 제공하는 값을 사용한다.
- 하단 CTA가 있는 화면에서는 스크롤 콘텐츠의 끝이 CTA 및 내비게이션 영역에 가려지지 않도록 실제 액션 영역 높이만큼 공간을 확보한다.
- 앱바·내비게이션·CTA의 존재 여부와 고정 배치는 첨부 와이어프레임을 따른다. S02 및 S04는 기존 3개 탭(홈·탐색·내 제품)을 유지한다.

---

## 5. Spacing

4px 기반 spacing scale. [기존 제안] 4·8·12·16·20·24·32·40px. 아래 세부 매핑은 [신규 제안]이다.

| CSS 변수 | 값 | 용도 |
|---|---:|---|
| --space-0 | 0px | 추가 간격 없음 |
| --space-4 | 4px | 제품명·보조 정보, 배지 내부 세로 |
| --space-8 | 8px | 아이콘과 라벨, 버튼 간격 |
| --space-12 | 12px | 카드 사이, 입력창과 카테고리, 정보 행 |
| --space-16 | 16px | 카드 내부 패딩, 섹션 내 그룹 |
| --space-20 | 20px | 화면 좌우 마진 |
| --space-24 | 24px | 섹션 간 기본 간격 |
| --space-32 | 32px | 메시지와 핵심 콘텐츠 사이 |
| --space-40 | 40px | 완료 화면 큰 영역 간 여백 |

```css
:root {
  --space-0: 0px;
  --space-4: 4px;
  --space-8: 8px;
  --space-12: 12px;
  --space-16: 16px;
  --space-20: 20px;
  --space-24: 24px;
  --space-32: 32px;
  --space-40: 40px;
  --gap-inline: var(--space-8);
  --gap-card: var(--space-12);
  --padding-card: var(--space-16);
  --gap-section: var(--space-24);
}
```

---

## 6. Border & Radius

| CSS 변수 | 값 | 역할 | 구분 |
|---|---:|---|---|
| --border-width-default | 1px | 일반 카드, 입력, 구분선 | 기존 제안 |
| --border-width-selected | 2px | 선택 컨트롤, 키보드 포커스 | 신규 제안 |
| --radius-sm | 8px | 배지·상태 안내 | 기존 제안 |
| --radius-md | 12px | 이미지·입력창·버튼 | 기존 제안 |
| --radius-lg | 16px | 제품 카드·결과 정보 카드 | 기존 제안 |
| --radius-xl | 24px | 이미 존재하는 큰 강조 영역에만 사용 | 기존 제안 |
| --radius-pill | 999px | 원형 완료 아이콘·라디오·기존 필 형태 요소 | 신규 제안 |

```css
:root {
  --border-width-default: 1px;
  --border-width-selected: 2px;
  --radius-sm: 8px;
  --radius-md: 12px;
  --radius-lg: 16px;
  --radius-xl: 24px;
  --radius-pill: 999px;
  --border-default: var(--border-width-default) solid var(--color-border);
  --border-control: var(--border-width-default) solid var(--color-border-control);
  --border-selected: var(--border-width-selected) solid var(--color-primary);
}
```

단순 구분선은 color-border, 상호작용 여부를 식별해야 하는 테두리는 color-border-control을 사용한다. 선택 시에도 전체 크기가 변하지 않도록 border-box를 적용하고 필요한 경우 내부 outline 효과로 표현한다.

---

## 7. Shadow

[확정] 대부분의 카드에서는 그림자를 사용하지 않는다. [기존 제안] 아래 shadow depth 후보를 유지하되 현재 와이어프레임에는 Level 0을 기본으로 한다.

| CSS 변수 | 값 | 사용 원칙 |
|---|---|---|
| --shadow-none | none | 기본 화면·일반 제품 카드·탭·안내 박스 |
| --shadow-low | 0px 2px 8px #0000000A | 강조 카드에 필요한 경우만 |
| --shadow-mid | 0px 4px 16px #00000014 | 고정 영역과 본문 분리가 필요한 경우만 |
| --shadow-high | 0px 8px 24px #0000001F | 향후 검토용 예비 토큰이며 현재 화면에서는 미사용 |

```css
:root {
  --shadow-none: none;
  --shadow-low: 0px 2px 8px #0000000A;
  --shadow-mid: 0px 4px 16px #00000014;
  --shadow-high: 0px 8px 24px #0000001F;
}
```

8자리 HEX의 마지막 두 자리는 불투명도를 나타낸다. S01/S05 운영체제 알림의 시스템 그림자와 재질은 시스템 표현을 존중하며 앱 카드 shadow를 강제하지 않는다.

---

## 8. Components

첨부한 S01–S08에 필요한 컴포넌트만 정의한다. 아래 치수와 상태별 스타일은 [신규 제안] (기존 제안 재사용: 44px 최소 터치 영역, 52–56px 주요 버튼, 12~16px 라운드, 16px 카드 패딩).

### 8.1 컴포넌트 크기 토큰

```css
:root {
  --touch-min: 44px;
  --button-height: 52px;
  --button-compact-height: 44px;
  --button-padding-x: 16px;
  --button-radius: var(--radius-md);
  --button-gap: var(--space-8);
  --input-height: 48px;
  --input-padding-x: 12px;
  --category-min-height: 72px;
  --category-icon-size: 28px;
  --tab-height: 44px;
  --tab-padding-x: 8px;
  --card-min-height: 96px;
  --card-thumb-size: 64px;
  --card-padding: var(--padding-card);
  --card-gap: var(--space-12);
  --badge-min-height: 24px;
  --badge-padding-x: 8px;
  --badge-padding-y: 4px;
  --notice-min-height: 56px;
  --notice-padding: 12px;
  --info-row-min-height: 44px;
  --control-size: 20px;
  --check-row-min-height: 44px;
  --result-icon-container: 64px;
  --result-icon-size: 32px;
  --notification-thumb-size: 48px;
  --notification-padding: 12px;
  --icon-size-sm: 16px;
  --icon-size-md: 20px;
  --icon-size-lg: 24px;
  --icon-stroke: 1.75px;
  --focus-offset: 2px;
}
```

### 8.2 App bar & Bottom navigation

| 요소 | 치수·레이아웃 | 시각 규칙 | 기존 상태 |
|---|---|---|---|
| 상단 앱바 | 최소 56px, 좌우 20px, 뒤로가기 터치 44 × 44px, 아이콘 24px | surface 배경, header title, text-primary, 하단 1px border | 기존 로고·화면명·뒤로가기 유지 |
| 하단 내비게이션 | 최소 60px + safe area, 3개 균등 폭, 각 최소 터치 높이 44px, 아이콘 24px, 라벨 12px, 아이콘-라벨 4px | 활성 primary 및 600 굵기, 비활성 text-secondary, surface 배경, 상단 1px border | 홈·탐색·내 제품 활성 상태는 와이어프레임 기준 |
| 하단 CTA 영역 | 좌우 20px, 상하 12px, 여러 버튼 간 8px, 안전 영역 고려 | surface 배경, 필요 시 상단 border | 각 화면의 CTA 개수·배치·활성 여부 유지 |

### 8.3 Button

| 유형 | 높이·내부 여백 | 기본 스타일 | 상태 스타일 |
|---|---|---|---|
| Primary | 최소 52px, 좌우 16px, radius 12px | primary 배경, on-primary 글자, 16px/600, 그림자 없음 | 눌림: primary-pressed / 비활성: disabled-bg 및 disabled-text |
| Secondary | 최소 44px, 좌우 12px, radius 12px | surface 배경, primary 텍스트, border-control 1px, 14px/600 | 눌림: selected-bg / 비활성: disabled-bg + disabled-border |
| 나란히 배치된 보조 버튼 | 각각 최소 44px, 동일 폭, 간격 8px | Secondary 공통 | 기존 S06의 두 보조 행동에 적용 |
| Disabled | 기본 버튼 높이 유지 | disabled-bg, disabled-text, 1px disabled-border | 포커스·눌림 동작 없음. 화면에 따라 비활성 스타일만 표현 |

기존 액션이 실행되는 조건은 변경하지 않는다. 버튼 텍스트가 긴 경우 줄을 허용하고 최소 높이보다 더 큰 높이를 사용한다. 버튼의 전체 너비는 기존 단일/병렬 배치에 따른다.

### 8.4 Search field (S02)

- 최소 높이 48px, radius 12px, 좌우 패딩 12px, 아이콘 20px, 텍스트와 아이콘 간격 8px.
- surface 배경, border-control 1px, 입력 16px/400, placeholder 14px/400·text-secondary.
- 입력 포커스: primary 외곽선 2px 및 focus-visible 2px 링(오프셋 2px).
- 검색 결과 없음은 입력창을 오류로 처리하지 않고 기존 결과 안내 박스에 표시한다. 기존 와이어프레임에 없는 삭제·필터·자동완성 기능을 추가하지 않는다.

### 8.5 카테고리 선택 (S02)

- 기존 4개 카테고리 배치 유지. 335px 본문 폭, 간격 8px 기준 항목 폭 77.75px.
- 최소 높이 72px, 각 항목 패딩 8px, 아이콘/이미지 28px, 라벨 12px/500, 내부 간격 4px, radius 12px.
- 기본: surface + border 1px, text-primary. 선택: selected-bg + primary 테두리 2px + primary 라벨 600.
- 아이콘의 의미와 라벨은 함께 유지하며 카테고리 변경 시 결과 영역의 기존 상태 규칙만 적용한다.

### 8.6 Product card (S02·S03·S04·S06·S07)

| 요소 | 공통 규칙 |
|---|---|
| 카드 컨테이너 | 최소 높이 96px, 16px 패딩, radius 16px, 배경 surface, 1px border, shadow-none |
| 제품 이미지 | 64 × 64px, radius 12px, 텍스트와 12px 간격, contain 정렬 |
| 제품 정보 | 제품명 14px/600·20px 행간, 상세 14px/400, 이름·정보 간격 4px |
| 가격 | 기존 화면에 있는 경우 16px/600, tabular-nums |
| 상태 배지 | 기존 상태 표기에만 사용, 세부 규칙 8.8 |
| 카드 목록 | 카드 간 12px. 제품 정보가 길 경우 높이 확장 |
| 일반 카드 | surface + border. 선택 UI가 없는 제품 카드에는 라디오·체크·새 클릭 동작을 추가하지 않음 |
| 선택 카드 | S07의 기존 라디오 카드에 적용. 선택: selected-bg + primary 테두리 2px + 라디오 체크. 미선택: surface + border-control 1px + 빈 라디오 |
| 실패 카드 | 제품 정보는 동일하게 유지하고 이미 존재하는 실패 배지를 error 계열로 표시 |

### 8.7 Segmented tabs (S04)

- 기존 사용 중 / 교체 예정 / 졸업 탭 3분할 유지. 최소 높이 44px, 외곽 radius 12px, 좌우 패딩 8px, 14px/500 라벨.
- 기본 탭: surface 배경, text-secondary. 선택 탭: selected-bg + primary 텍스트·600 굵기, primary의 2px 선택 표시.
- 수량은 기존 위치 및 라벨을 유지한다. 탭의 선택 컬러와 제품의 상태 의미 컬러를 구분한다.
- 0건 탭은 기존 동작을 유지하고 빈 상태 안내를 표시한다. 탭 비활성화는 새로 정의하지 않는다.

### 8.8 Status badge

- 최소 높이 24px, 좌우 8px, 상하 4px, radius 8px, 12px/500·18px 행간. 텍스트가 길면 높이/폭 유연 확장(18 + 8 = 최소 실제 26px).
- 사용 중/졸업: neutral-bg + 각각 text-primary/text-secondary.
- 교체 예정/확인 필요: attention-bg + attention.
- 등록·저장 완료(기존 표시가 있을 때): success-bg + success.
- 등록 미완료 등 실패: error-bg + error.
- 상태 배지는 정보 표식이며 버튼처럼 보이거나 새로운 클릭 동작을 가져서는 안 된다.

### 8.9 Inline notice & Empty state (S02·S04·S06·S07·S08)

- 최소 높이 56px, 패딩 12px, radius 8px, 내부 간격 4px.
- 안내 제목: 14px/600·20px 행간. 설명: 14px/400·20px 행간. 길어지면 높이를 확장한다.
- 교체·재확인 안내: attention-bg + attention 제목, 설명 text-primary.
- 처리 실패: error-bg + error 제목, 설명 text-primary.
- 검색·목록·추천 없음, 사용 정보 부족, 추천 근거 부족: neutral-bg + text-primary 제목, text-secondary 설명.
- 기존 아이콘이 없는 박스에는 새로운 아이콘이나 복구 행동을 붙이지 않는다. 실패 메시지는 첨부 화면의 기존 위치에 유지한다.

### 8.10 Key-value row & Checklist (S06)

| 요소 | 규칙 |
|---|---|
| 정보 행 | 최소 높이 44px, 좌우 간격 12px, 상하 8px, 14px/400 라벨·14px/600 값, 하단 1px border (기존 경계만) |
| 누락 값 | 와이어프레임에 표시된 '—' 사용, text-secondary, 허위값 표시 금지 |
| 체크 항목 | 전체 행 최소 터치 높이 44px, 체크박스 20 × 20px, radius 4px, 레이블 14px/400, 간격 8px |
| 미선택 | surface + border-control 1px |
| 선택 | primary 배경 + on-primary 체크 |
| 포커스 | 2px focus 링, offset 2px |
| 라디오 (S07) | 20 × 20px, 원형, 기본 border-control 1px, 선택 primary 외곽선 2px 및 내부 점. 행 전체를 기존 선택 영역으로 표현 |

체크리스트의 항목, 라벨, 선택 방식 및 교체 판단 로직은 변경하지 않는다.

### 8.11 Completion & Failure result (S03·S08)

- 기존 중앙 결과 블록 유지. 부모 컨테이너의 가용 공간에서 중앙 정렬하며 콘텐츠가 길어지면 스크롤 가능하도록 구현한다.
- 아이콘 컨테이너 64 × 64px, 원형, 아이콘 32px.
- 성공: success-bg + success 체크. 실패: error-bg + error 느낌표/기존 오류 기호.
- 아이콘 → 제목 간격 16px, 제목 → 설명 간격 8px, 결과 → 기존 제품 카드 간격 24px.
- 제목 22px/700·30px 행간, 본문 14px/400·20px 행간, 중앙 정렬.
- 완료/실패 화면의 문구와 후속 버튼 유무는 와이어프레임 그대로 유지. S08 연결 또는 알림 설정 실패는 저장 완료 결과를 실패로 바꾸지 않고 기존 하단 안내만 오류 스타일로 표현한다.

### 8.12 System notification (S01·S05)

- 잠금 화면 시간·날짜·상태바·시스템 알림 배경은 OS 스타일 영역으로 간주한다. 시스템의 실제 색상·모서리·위치·폰트를 앱 토큰으로 강제하지 않는다.
- 프로토타입의 서비스 알림 표현 후보: 제목 16px/600, 본문 14px/400, 기존 제품 썸네일 48 × 48px, 카드 내부 12px, 정보 간격 8px, 기존 액션 최소 44px.
- S01 필요 제품 알림: 브랜드 톤 기반.
- S05 교체 시점 선제 알림: 기존 점검 메시지에서 attention의 의미를 활용할 수 있되 시스템 구현이 허용하는 범위 내로 한정한다.
- 알림 미수신 상태에는 새로운 알림 카드나 버튼을 추가하지 않는다.

---

## 9. Image & Icon

### 9.1 Image

[확정] 레퍼런스 02의 자연광·뉴트럴톤 제품 이미지 스타일을 참고하고, 핵심 정보보다 큰 감성 이미지는 사용하지 않는다.

| 항목 | 값/규칙 | 구분 |
|---|---|---|
| 제품 카드 | 64 × 64px, 1:1, radius 12px | 신규 제안 |
| 알림 이미지 | 48 × 48px, 1:1, radius 8px | 신규 제안 |
| 카테고리 이미지 | 28 × 28px, 1:1 | 신규 제안 |
| 배경 | #F3F2EF 또는 #FFFFFF | 신규 제안 |
| 크롭 | object-fit: contain, 중앙 정렬, 제품 비율 보존 | 신규 제안 |
| 이미지 미확보 | 같은 크기·비율의 중립 배경과 기존 텍스트 유지. 실제 제품을 추측해 대체하지 않음 | 신규 제안 |
| 촬영 스타일 | 부드러운 자연광, 저채도 뉴트럴 배경, 제품 형태·색상 왜곡 최소화 | 확정 방향 |

제품 카드 내 정보 영역을 이미지가 침범하지 않도록 하며 제품 사진의 원본 비율을 유지한다. 히어로 이미지나 별도의 대형 사진 영역을 신규 추가하지 않는다.

### 9.2 Icon

[확정] 레퍼런스 03의 친근함을 참고하되 과도한 캐릭터 및 장식을 제외한다.

| 유형 | 크기 | 적용 |
|---|---:|---|
| Small | 16 × 16px | 배지 또는 기존 보조 아이콘 |
| Medium | 20 × 20px | 검색·체크·라디오 |
| Large | 24 × 24px | 헤더·내비게이션 |
| Category | 28 × 28px | 기존 카테고리 |
| Result | 32 × 32px | 성공·실패 아이콘 |

- [신규 제안] Stroke 1.75px, round cap/round join, 단일 계열의 Outline 아이콘 사용.
- 기본은 text-secondary 또는 text-primary, 활성은 primary, 완료는 success, 점검은 attention, 오류는 error를 사용한다.
- 아이콘 계열·활성 여부 판단 기준을 화면별로 바꾸지 않는다. 선택·상태는 레이블 또는 기존 체크 기호를 함께 사용한다.
- 상호작용 아이콘 시각 크기와 무관하게 최소 44 × 44px 터치 영역을 확보한다.

---

## 10. Wireframe coverage & State mapping

아래는 첨부 자료에서 확인되는 화면과 기존 상태에 대한 스타일 매핑이다. 화면 추가 및 동작 확정이 아니다.

| ID | 화면 | 기존 상태 | 적용 컴포넌트 / 시각 규칙 |
|---|---|---|---|
| S01 | 필요한 제품 알림 | 신규 알림 수신 | OS 알림, 개인화 제목, 썸네일, 기존 알림 액션 |
| S02 | 필요 제품 탐색 | 젖병 선택 / 카테고리 변경 / 검색 결과 없음 / 구매 취소 또는 실패 | 앱바, 검색창, 카테고리 선택, 제품 카드, 안내 박스, CTA, 3탭 내비게이션. 선택·비활성·빈 상태·실패를 구분 |
| S03 | 제품 자동 등록 완료 | 구매 및 자동 등록 성공 / 자동 등록 실패 | 결과 블록, 제품 카드, 등록 상태 배지, 기존 CTA 유무 유지 |
| S04 | 사용 현황 관리 | 사용 중 / 교체 예정 / 졸업 탭 / 등록 제품 없음 | 앱바, 개인화 제목, 3분할 탭, 제품 카드·상태 배지·빈 상태, 내비게이션 |
| S05 | 교체 시점 선제 알림 | 재확인 알림 수신 / 알림 미수신 | OS 알림, 교체·점검 안내 색상. 미수신 시 기존 잠금 화면 유지 |
| S06 | 제품 상태 확인 및 교체 판단 | 체크리스트 미선택 / 선택 / 사용 정보 부족 | 제품 카드, 재확인 안내, 정보 행, 체크박스, 주요 CTA 및 보조 버튼 2개. 정보 부족 및 기존 CTA 비활성 유지 |
| S07 | 다음 단계 제품 추천 및 비교 | A브랜드 선택 / B브랜드 선택 / 추천 후보 없음 / 추천 근거 부족 / 제품 저장 실패 | 개인화 제목, 라디오 제품 카드, 빈 상태·정보 부족·오류 박스, 기존 저장 버튼 상태 |
| S08 | 다음 단계 제품 준비 완료 | 다음 제품 저장 완료 / 구매 연결 실패 / 알림 설정 실패 | 완료 결과, 기존 구매 및 알림 버튼, 실패 안내. 저장 완료 결과 자체를 오류로 변경하지 않음 |

## 11. 구현 시 확인 목록

- [ ] 승인되지 않은 신규 제안 토큰 및 수치 확인
- [ ] 버튼·탭·입력·선택·포커스·비활성 상태의 대비와 터치 영역 확인
- [ ] 교체 및 점검 강조색과 주요 CTA 컬러를 의미에 맞게 분리
- [ ] 기존 화면의 제목, 배치, 버튼 수, 문구, 기능 및 상태 흐름 일치
- [ ] 텍스트 줄바꿈과 긴 제품명, 하단 안전 영역, 스크롤 시 콘텐츠 가림 검증
- [ ] 이미지 비율·색상 보존 및 아이콘 계열 일관성 검증
- [ ] S01–S08의 정상·빈·정보 부족·실패 상태에 동일한 규칙이 적용되는지 확인
- [ ] 잠금 화면 알림의 실제 플랫폼 지원 범위 별도 확인

**본 문서는 디자인 시스템 정의안이다. 실제 UI에는 아직 적용하지 않았으며, 새 기능·화면·상태 전환을 확정하지 않는다.**
