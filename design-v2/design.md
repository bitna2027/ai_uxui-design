# 베비첵 Babycheck — Design System
## v0.2 · Mobile UI Guidelines

| 문서 정보 | 내용 |
|---|---|
| 작성일 | 2026-12-23 |
| 적용 범위 | 최신 첨부 와이어프레임 S01–S08 (기본 사용자 흐름) |
| 설계 기준 | 모바일 375 × 812px |
| 문서 상태 | 디자인 규칙 재정의안 · 화면 미적용 |
| 참고 자료 | 최신 첨부 와이어프레임, PRD.md, structure.md, 기존 design.md v0.1 및 최종 디자인 방향 |

### 문서 사용 원칙

- **[확정 방향]** : 사용자가 결정한 비주얼 방향, 제외 요소, 최신 와이어프레임의 화면 구조와 기능.
- **[유지 제안]** : v0.1에서 제안했고 최종 디자인 시안에서도 사용한 규칙을 계승한 값. 개별 숫자까지 사용자가 승인했다는 의미는 아니다.
- **[신규 제안]** : 이번 재정의에서 새로 추가·조정한 값 및 컴포넌트 변형. 검토 후 확정할 수 있다.
- **[산출]** : 지정한 토큰으로 계산한 값. 화면 폭이 달라지면 유동적으로 변경된다.

모든 색상·크기·간격은 구현을 위한 제안값이다. 레퍼런스 이미지의 정확한 실측값이나 실제 사용성 검증 결과가 아니다. 별도 표기가 없는 신규 세부 규칙은 **[신규 제안]**으로 분류한다.

**최신 와이어프레임이 정보 구조와 기능의 기준이며, 최종 디자인 방향은 그 구조의 시각적 표현 기준이다.** 문구·정보·CTA·탭·카테고리의 개수와 순서, 선택 방식, 화면 전환은 기존 기획을 유지한다. 별도의 홈, 찜, 장바구니, 평점, 새로운 필터, 팝업 또는 모달 바텀시트는 추가하지 않는다. 이전 시안에서 나온 문구 통합은 적용 검토 사항으로만 두고, 이번 문서에서는 최신 와이어프레임의 정보를 임의로 삭제하지 않는다.

---

## 1. Design Principles

### 1.1 디자인 콘셉트 [확정 방향]

**Warm & Smart Care — 따뜻한 감성과 명확한 정보 전달이 공존하는 스마트 육아용품 관리 서비스.**

| 우선순위 | 원칙 | 디자인 규칙 |
|---|---|---|
| 1 | Trustworthy · 신뢰감 | 제품명·사용 기간·상태·결과를 선명하게 표현한다. 행동을 유도하는 색과 점검·오류 상태 색을 분리한다. 실제 정보와 예시 정보를 혼동시키지 않는다. |
| 2 | Warm · 따뜻함 | 웜 화이트, 자연광의 뉴트럴 제품 사진, 부드러운 라운드와 친근한 라인 아이콘을 활용한다. |
| 3 | Intuitive · 직관성 | 아이 이름을 중심으로 상황을 짧게 안내하고 가장 중요한 행동을 하단에 명확히 드러낸다. 선택과 비선택은 색뿐 아니라 테두리·체크·문구로 구분한다. |
| 4 | Refined · 세련됨 | 불필요한 장식을 줄인다. 제품 사진·텍스트·여백 자체로 정보 위계를 만든다. 라운드와 그림자의 종류를 최소화한다. |

### 1.2 최종 레퍼런스 반영 [확정 방향]

| 참고 요소 | 디자인 시스템 적용 |
|---|---|
| 상태 강조 컬러 및 정보 위계 | 점검·교체 시점은 코랄 계열, 처리 실패는 별도 오류 컬러. 개인화 제목과 제품 라이프사이클 상태를 분명히 구분한다. |
| 프리미엄 브랜드 톤 | 웜 뉴트럴 바탕에 딥그린 주요 액션, 실제 제품을 식별할 수 있는 사진 중심의 정제된 UI. |
| 짧고 간결한 개인화 문구 | 제목은 핵심 의미를 1~2줄로 전달하고 보조 문구는 다음 행동의 맥락을 설명한다. 중복 설명·장식 문구를 새로 추가하지 않는다. |
| 카테고리 아이콘 및 기본 UI | 검색창, 젖병·이유식·기저귀·카시트 아이콘, 설정된 하단 CTA 및 내비게이션을 유지한다. |
| 제품 사진 활용 | 제품 탐색에는 사진 중심 카드, 등록·보관·판단·비교에는 빠르게 읽히는 썸네일 카드. |
| 하단 액션 영역 | 이전 시안에서 요청한 바텀시트 느낌은 기존 하단 고정형 액션 패널로 표현한다. 와이어프레임에 없는 모달 UI나 기능은 정의하지 않는다. |

### 1.3 제외 규칙 [확정 방향]

- 육아 앱이라는 이유만으로 사용하는 과도한 파스텔, 캐릭터, 고채도 전면 배경.
- 핵심 정보·검색·판단 요소를 가리는 대형 감성 이미지.
- 모든 콘텐츠를 그림자 있는 카드로 처리하는 방식.
- 교체 경고, 오류, 주요 CTA가 동일한 강조색으로 보이는 방식.
- 와이어프레임에 없는 쇼핑 기능·장식용 배지·캐러셀 인디케이터·평점·임의 데이터.

---

## 2. Color

### 2.1 Semantic color tokens

| CSS 변수 | HEX | 역할 | 구분 |
|---|---|---|---|
| --color-primary | #254E40 | 딥그린 브랜드, 주요 CTA, 활성 선택·탐색 | 유지 제안 |
| --color-primary-pressed | #1B3B31 | 주요 버튼 눌림 | 유지 제안 |
| --color-on-primary | #FFFFFF | 주요 버튼 위 글자·아이콘 | 유지 제안 |
| --color-background | #FAF8F5 | 웜 화이트 기본 앱 배경 | 유지 제안 |
| --color-surface | #FFFFFF | 제품 카드 및 하단 영역 | 유지 제안 |
| --color-neutral-bg | #F3F2EF | 중립 안내·보조 배경·이미지 미등록 | 유지 제안 |
| --color-selected-bg | #E8F1EC | 카테고리·탭·후보 카드 선택 배경 | 유지 제안 |
| --color-text-primary | #171C19 | 제목·제품명·가격·핵심 정보 | 유지 제안 |
| --color-text-secondary | #666B67 | 보조 문구·날짜·사용 기간·비활성 탭 | 유지 제안 |
| --color-border | #E5E7E3 | 일반 카드 경계와 구분선 | 유지 제안 |
| --color-border-control | #818D86 | 입력·라디오·체크박스와 선택 가능한 카드의 식별 가능한 경계 | **신규 제안** (기존 #89948E 대비 향상) |
| --color-attention | #AD4438 | 교체·점검·재확인 시점 | 유지 제안 |
| --color-attention-bg | #FDF0EC | 점검 안내 및 배지 배경 | 유지 제안 |
| --color-success | #36745C | 등록·저장 완료 표시 | 유지 제안 |
| --color-success-bg | #E8F1EC | 완료 표시 배경 | 유지 제안 |
| --color-error | #9D3440 | 처리 실패·오류 | 유지 제안 |
| --color-error-bg | #FBEDEF | 실패 안내 배경 | 유지 제안 |
| --color-disabled-bg | #EEF0EE | 비활성 버튼·컨트롤 배경 | 유지 제안 |
| --color-disabled-text | #666B67 | 비활성 문구 | 유지 제안 |
| --color-disabled-border | #D7DBD7 | 비활성 컨트롤 경계 | 유지 제안 |
| --color-focus | #254E40 | 포커스 외곽선 | 유지 제안 |
| --color-photo-bg | #EBE3D8 | 이미지 배경용 따뜻한 베이지 | **신규 제안** (사진 영역 전용) |

### 2.2 컬러 적용 규칙

1. 화면의 기본 배경은 background, 카드·하단 액션 패널은 surface를 사용한다. 사용 중인 제품명이나 날짜는 기본 텍스트 색을 사용한다.
2. 주요 CTA는 항상 primary. 선택된 항목은 selected-bg + primary 테두리 또는 활성 표시 + 명시적 레이블을 사용한다.
3. 강한 컬러가 넓은 영역을 차지하지 않도록 한다. 점검·실패의 배경은 필요한 안내 영역에만 사용한다.
4. 브랜드 딥그린과 성공 표시는 역할이 다르다. 등록·저장 완료 아이콘은 success, 구매로 연결하는 버튼은 primary를 사용한다.
5. 사진의 배경색은 보조적인 시각 요소이며 상태 의미를 부여하지 않는다.

| 상태·의미 | 배경 토큰 | 전경 토큰 | 보조 표시 |
|---|---|---|---|
| 선택 및 활성 | selected-bg | primary | 2px 테두리, 선택 레이블/기존 체크 또는 점 |
| 사용 중 | neutral-bg | text-primary | 사용 중·기간 문구 |
| 교체 예정 / 상태 재확인 | attention-bg | attention | 기존 안내 제목과 기간·사유 |
| 졸업 | neutral-bg | text-secondary | 졸업 문구 |
| 자동 등록 / 다음 제품 저장 완료 | success-bg | success | 체크와 완료 문구 |
| 처리 실패 | error-bg | error | 오류 안내 문구 |
| 검색·추천·등록 제품 없음 / 정보 부족 | neutral-bg | text-primary, text-secondary | 기존 안내 및 설명 |
| 비활성 | disabled-bg | disabled-text | disabled-border / 행동 불가 상태 |

마지막 세 가지 상태는 이전 기획에서 확인된 보조 스타일 규칙이며, 최신 첨부 8개 기본 화면에 새로운 예외 화면을 추가한다는 의미가 아니다.

**대비 계산 [산출]** — 일반 텍스트 목표 4.5:1 이상, 의미 있는 컨트롤 경계 목표 3:1 이상. 지정한 HEX 조합의 계산값:

| 조합 | 대비 |
|---|---:|
| #FFFFFF / #254E40 | 9.36:1 |
| #171C19 / #FAF8F5 | 16.28:1 |
| #666B67 / #FAF8F5 | 5.13:1 |
| #254E40 / #E8F1EC | 8.13:1 |
| #AD4438 / #FDF0EC | 5.15:1 |
| #36745C / #E8F1EC | 4.78:1 |
| #9D3440 / #FBEDEF | 6.16:1 |
| #818D86 / #FFFFFF | 3.45:1 |
| #818D86 / #FAF8F5 | 3.25:1 |

실제 사진 위의 텍스트, 시스템 알림, 비활성 컨트롤 등은 별도로 검수한다. 대비 계산은 전체 UI의 접근성 인증을 의미하지 않는다.

---

## 3. Typography

### 3.1 서체

- **[유지 제안]** Pretendard, 한글·영문·숫자 공통. 대체 서체는 Noto Sans KR, 맑은 고딕 및 시스템 산세리프.
- **[유지 제안]** Weight 400 / 500 / 600 / 700 중심으로 운영하며 과도한 굵기 단계는 사용하지 않는다.
- 제품명·가격·사용 기간을 선명하게 보이도록 색과 굵기로 정보 위계를 만든다.
- 긴 한국어 제품명과 문구는 줄바꿈을 허용한다. 잘리지 않도록 최소 높이를 사용한다.

### 3.2 Type scale

| Style | Font size | Line height | Weight | Letter spacing | 적용 | 구분 |
|---|---:|---:|---:|---:|---|---|---|
| Headline | 28px | 38px | 700 | -0.3px | S02, S07 등 개인화 핵심 제목 | 유지 제안 |
| Screen title | 22px | 30px | 700 | -0.3px | S04 보관함, S03/S08 완료 제목 | 유지 제안 |
| Section title | 18px | 26px | 600 | -0.3px | 추천 목록·상태 확인 섹션명 | 유지 제안 |
| Product feature | 18px | 26px | 600 | -0.3px | S02 사진형 제품 카드 제목 | **신규 제안** (탐색 카드 강조) |
| Price feature | 20px | 28px | 700 | -0.3px | S02 제품 가격 | **신규 제안** (가격 위계 강화) |
| Body | 16px | 24px | 400 | 0px | 메시지 및 일반 설명 | 유지 제안 |
| Product compact | 16px | 24px | 600 | 0px | S03/04/06/07 제품명 | **신규 제안** (기존 14px 대비 가독성 강화) |
| Caption | 14px | 20px | 400 | 0px | 날짜·용량·제품군·보조 설명 | 유지 제안 |
| Caption strong | 14px | 20px | 600 | 0px | 사용 기간 값·상태 안내 제목 | 유지 제안 |
| Label | 12px | 18px | 500 | 0px | 배지·하단 내비게이션 | 유지 제안 |
| Button | 16px | 24px | 600 | 0px | 주요 CTA | 유지 제안 |
| Button secondary | 14px | 20px | 600 | 0px | 좁은 보조 버튼 | 유지 제안 |
| App bar | 18px | 26px | 600 | -0.3px | 베비첵 로고 텍스트·앱바 제목 | 유지 제안 |

- 헤드라인·제품명: text-primary. 보조 문구: text-secondary. 상태 안내 제목: 해당 semantic color.
- CTA 레이블은 세로·가로 중앙 정렬, 추천/정보는 왼쪽 정렬, 완료 결과 블록만 중앙 정렬한다.
- 숫자 스타일: 가격·날짜·월령·용량·사용 기간에는 tabular-nums 적용. 단위 및 기존 예시 데이터 변경 금지.
- 개인화 메시지는 자연스러운 어절에서 줄바꿈하며 2줄을 목표로 하되 긴 이름을 위해 줄 수를 강제로 제한하지 않는다.
- 같은 역할의 글자에 화면마다 다른 글자 크기·폰트 굵기를 임의 적용하지 않는다.

---

## 4. Layout & Grid

### 4.1 Mobile reference

| 토큰/항목 | 값 | 구분 |
|---|---:|---|
| 기준 모바일 너비 | 375px | 기존 작업 기준 |
| 기준 모바일 높이 | 812px | 기존 작업 기준 |
| 좌·우 페이지 마진 | 20px | 유지 제안 |
| 콘텐츠 폭 | 335px | 산출 (375 - 20 × 2) |
| 일반 그리드 | 4열 | 유지 제안 |
| 일반 컬럼 간격 | 12px | 유지 제안 |
| 일반 컬럼 폭 | 74.75px | 산출 |
| 카테고리 전용 그리드 | 4열, 간격 8px | 유지 제안 |
| 카테고리 1개 폭 | 77.75px | 산출 |
| 앱바 높이 | 최소 56px | 유지 제안 |
| 하단 내비게이션 높이 | 최소 60px | 유지 제안 |
| 고정 CTA 상·하 여백 | 12px | 유지 제안 |
| 완료 화면 중앙 영역 최소 위·아래 여백 | 24px | 신규 제안 |

### 4.2 공통 레이아웃 규칙

- 기기 safe area → 기존 앱바 → 본문 → 기존 고정 CTA → 기존 하단 내비게이션 → 기기 safe area 순서. CTA·내비게이션이 없는 화면에는 해당 요소를 추가하지 않는다.
- 기준 아트보드는 설계 기준이며 실제 앱은 가변 화면 너비와 높이를 지원한다. 고정 375px 너비를 강제하지 않는다.
- 본문은 flex: 1, min-height: 0, overflow-y: auto 개념으로 구성. 액션 영역은 본문과 분리해 하단에 고정하고 스크롤 시 마지막 콘텐츠가 가려지지 않게 한다.
- 본문 시작 패딩 20px, 하단 20px, 일반 섹션 사이 24px, 연속 탐색 컨트롤 간 12px를 사용한다.
- S02의 제품 사진은 기존 카드의 이미지 영역을 확대하는 컴포넌트 변형이다. 375 × 812px에서 화면 아래 내용은 스크롤될 수 있으며, 가격을 숨기거나 글자를 축소해 모든 정보를 억지로 한 화면에 맞추지 않는다.
- S03·S08: 와이어프레임의 중앙 완료 블록 유지. 화면 높이가 부족하거나 텍스트가 길어지면 위·아래 여백을 유지하며 본문 스크롤을 허용한다.
- S01·S05: OS 잠금 화면은 앱의 헤더·탭·액션 패널 구조를 강제하지 않는다.
- 하단 내비게이션은 S02·S04의 기존 3개(홈, 탐색, 내 제품)만 사용한다.
- OS 상태바 높이와 하단 제스처 영역은 플랫폼의 실제 safe-area 값을 사용한다. Figma 375 × 812px 프레임에서의 44px / 34px 표기는 iPhone형 미리보기 예시일 뿐 고정 앱 높이가 아니다.

### 4.3 [반응형] — 현재 구현 기준 [실제 적용]

- 확인 대상: `outputs/all-screens/index.html` 및 `outputs/all-screens/style.css` (현재 S01~S08 전체 보기 및 개별 보기).
- 아래 값은 현재 CSS에 정의된 값과 기존 수치에서 계산·브라우저에서 확인한 전환점이다. 새로운 Breakpoint나 디자인 토큰을 제안하지 않는다.
- Media Query는 모바일 프레임 자체의 너비가 아니라 브라우저 뷰포트 너비를 기준으로 작동한다.

#### 적용 중인 Media Query

| CSS 조건 | 현재 적용 내용 | 적용 이유 |
|---|---|---|
| `max-width: 359px` (360px부터 기본 규칙) | S02·S07 제목 28px/38px → 22px/30px(폰트 크기/행간), S02 상품 이미지 높이 208px → 184px, S02 캐릭터 영역 너비 124px → 92px 및 높이 118px → 110px, S07 캐릭터 영역 100×116px → 80×96px, 제목 줄바꿈 허용, S06 보조 CTA 2열 → 1열 | 좁은 뷰포트에서 제목·캐릭터 및 버튼에 필요한 가로 공간을 확보하고 콘텐츠가 겹치지 않도록 한다. |
| `max-width: 430px` (431px부터 기본 규칙) | 전체 보기 페이지 좌우 여백 24px → 12px, 상단 32px → 24px, 하단 48px → 40px, 1열 유지, 프레임 설명 영역 최소 높이 110px → 0, 개별 보기의 헤더·선택 메뉴·프레임 설명 좌우 여백 24px → 12px, 화면 선택 메뉴 너비 100% | 모바일에서 검토용 영역의 여백을 줄여 실제 프레임과 선택 메뉴의 가용 너비를 확보한다. |

#### 전체 보기의 자동 그리드 전환점 (기존 CSS 산출값)

현재 `.flow-grid`는 `repeat(auto-fit, minmax(min(100%, var(--layout-reference-width)), var(--layout-reference-width)))`를 사용한다. 기존 기준 프레임 폭은 375px, 열 간격은 24px, 430px 초과 페이지 좌우 패딩은 각각 24px, 최대 컨테이너 폭은 1600px이다.

| 현재 실제 전환점 | 배치 | 이유 |
|---|---|---|
| 822px 미만 | 1열 | 375px 프레임 2개와 24px 간격, 좌우 패딩 48px를 동시에 수용할 수 없으면 1열을 유지한다. 430px 이하에서는 모바일 전용 1열 규칙이 적용된다. |
| 822px 이상 ~ 1220px | 2열 | 375 × 2 + 24 + 24 × 2 = 822px에서 두 프레임을 배치할 수 있다. |
| 1221px 이상 | 3열 | 375 × 3 + 24 × 2 + 24 × 2 = 1221px에서 세 프레임을 배치할 수 있다. 최대 컨테이너 폭 1600px 때문에 4열은 형성되지 않는다. |

- 822px과 1221px은 별도로 선언한 Media Query가 아니라 기존 CSS Grid의 자동 전환점이다. Chrome에서 821/822/823px 및 1220/1221/1222px을 확인한 기준이다. 스크롤바 등 가용 영역 차이에 따라 실제 전환 폭은 달라질 수 있다.
- CSS에 남은 `max-width: 830px`, `max-width: 1200px`는 이전 시안의 `.review-grid` 및 `.review-header` 대상 규칙으로, 현재 `.flow-grid`의 열 수 변화에는 직접 적용되지 않는다. 현재 화면의 활성 Breakpoint로 취급하지 않는다.

#### 개별 보기 및 유지 조건

- 개별 보기에서는 `.flow-review[data-view="single"]`에 따라 프레임 너비가 브라우저 가용 폭의 100%로 변경되며, 1열을 유지한다. 별도 너비 구간을 추가하지 않는다.
- 현재 검토용 프레임 높이는 `--layout-reference-height: 812px`로 고정되어 있고, `.appbody`의 세로 스크롤과 하단 CTA 영역은 분리되어 있다. 이는 현재 프로토타입의 검토 방식이며 실제 앱의 가변 높이 지원 목표를 바꾸는 규칙이 아니다.
- 375px은 모바일 디자인 기준이고, 768px·1024px·1280px·1440px·1920px 등은 검증용 너비이지 별도로 선언한 Breakpoint가 아니다.
- 기존 문구, 이미지, 컬러, 컴포넌트 및 상태 전환을 유지한다. 본 항목은 현행 구현 기록이며, 반응형 오류나 스크롤 로직의 수정은 포함하지 않는다.


---

## 5. Spacing

4px 기반 간격 스케일. 0~40px는 **[유지 제안]**, 48px/64px는 큰 여백·표시 그룹을 위한 **[신규 제안]**.

| Token | Value | 대표 용도 |
|---|---:|---|
| --space-0 | 0px | 요소 사이 별도 여백 없음 |
| --space-4 | 4px | 이름·메타 정보, 배지의 상하 |
| --space-8 | 8px | 아이콘·텍스트, 카테고리 간, 보조 버튼 간 |
| --space-12 | 12px | 목록 카드 사이, 썸네일과 정보 |
| --space-16 | 16px | 카드 내부 패딩, 결과 아이콘과 제목 |
| --space-20 | 20px | 좌우 페이지 마진, 본문 위·아래 |
| --space-24 | 24px | 독립된 섹션, 완료 블록과 카드 사이 |
| --space-32 | 32px | 완료 화면 주요 그룹 사이 |
| --space-40 | 40px | 큰 완료 화면 여백 |
| --space-48 | 48px | OS 미리보기 등 큰 그룹 간격(필요 시) |
| --space-64 | 64px | 넓은 화면의 완료 그룹 여백(필요 시) |

요소별 임의 간격을 만들지 않고 아래 공통 별칭 사용: inline-gap 8px, card-gap 12px, card-padding 16px, section-gap 24px, page-padding 20px. 아이콘과 라벨은 4px, 제목과 설명은 8px를 기본으로 한다.

---

## 6. Border & Radius

| 토큰 | 값 | 적용 | 구분 |
|---|---:|---|---|
| --border-width-default | 1px | 일반 외곽선 및 구분선 | 유지 제안 |
| --border-width-selected | 2px | 선택·포커스 | 유지 제안 |
| --radius-xs | 4px | 체크박스 | 신규 제안 |
| --radius-sm | 8px | 배지, 안내, 작은 이미지 | 유지 제안 |
| --radius-md | 12px | 검색창, 카테고리, 기본 버튼, 썸네일 | 유지 제안 |
| --radius-lg | 16px | 제품 및 결과 카드, 고정 액션 패널 상단 | 유지 제안 |
| --radius-xl | 24px | 기존 강조 영역·프로토타입 알림 카드에 필요한 경우 | 유지 제안 |
| --radius-pill | 999px | 원형 체크·라디오·완료 아이콘 | 유지 제안 |

- 일반 카드·divider는 border-default; 입력, 선택 가능한 컨트롤은 border-control을 사용한다.
- 선택 시 2px 테두리와 연한 선택 배경 사용. box-sizing: border-box 및 내부 outline을 활용해 선택 전후 레이아웃이 움직이지 않도록 한다.
- S02 사진형 카드는 외곽 radius-lg, 상단 사진은 카드의 라운드를 따라 함께 클리핑한다. 별도의 이중 라운드·과도한 테두리를 피한다.

---

## 7. Shadow

| Token | Value | 적용 | 구분 |
|---|---|---|---|
| --shadow-none | none | 기본 콘텐츠, 버튼, 입력·카테고리·관리 카드 | 유지 제안 |
| --shadow-low | 0px 2px 8px #0000000A | S02 사진형 강조 카드 또는 하단 고정 영역을 구분할 필요가 있을 때만 | 유지 제안 |
| --shadow-mid | 0px 4px 16px #00000014 | 필요할 때만 고정 영역의 레이어 분리; 기본 적용 X | 유지 제안 |

8자리 HEX 마지막 두 자리는 알파값이다. 일반 관리 화면은 border와 여백만으로 구분한다. 한 화면의 모든 카드에 그림자를 중복 적용하거나 강한 부유 효과를 사용하지 않는다. OS 알림의 실제 그림자·재질은 시스템에 위임한다.

---

## 8. Components

아래 규칙은 **기존 와이어프레임에 있는 컴포넌트의 시각적 명세**이다. 크기는 최소 높이이며 콘텐츠가 늘어나면 증가한다. 상태의 존재 여부와 동작 조건은 기획을 따른다.

### 8.1 App bar

| 속성 | 값 |
|---|---|
| 높이 | 최소 56px (safe area 제외) |
| 좌우 패딩 | 20px |
| 제목 | 18px / 26px / 600 |
| 뒤로가기 아이콘 | 24 × 24px, 터치 영역 최소 44 × 44px |
| 제목과 뒤로가기 시각 간격 | 8px |
| 배경 | background 또는 surface, 같은 앱바 유형에 일관되게 사용 |
| 경계 | 기본 없음; 스크롤 콘텐츠 경계 구분이 필요한 경우 1px border-default |

**[신규 제안]** 웜 화이트 기본 배경을 앱바까지 자연스럽게 연결해 프리미엄한 연속감을 만든다. 기존 로고·화면명·뒤로가기만 배치하며 검색·장바구니 아이콘을 앱바에 추가하지 않는다.

### 8.2 Button

| 속성 | Primary | Secondary |
|---|---|---|
| 최소 높이 | 52px | 44px |
| 좌우 패딩 | 16px | 12px |
| 상하 패딩 | 12px | 10px |
| Radius | 12px | 12px |
| 텍스트 | 16px/24px/600 | 14px/20px/600 |
| 배경 | #254E40 | #FFFFFF |
| 전경 | #FFFFFF | #254E40 |
| 외곽선 | 없음 (1px 투명 예약 가능) | 1px #818D86 |
| 그림자 | none | none |
| 눌림 | #1B3B31 | #E8F1EC |
| 비활성 | #EEF0EE, 글자 #666B67, 경계 #D7DBD7 | 동일 |
| 포커스 | 2px #254E40, offset 2px | 동일 |

모든 버튼 최소 터치 영역 44 × 44px. 기본은 가용 폭 전체, 기존 S06의 보조 버튼 2개는 같은 폭·8px 간격. S08의 보조 버튼은 기존처럼 주요 버튼 아래에 세로로 8px 간격으로 배치한다. 기존 유효/비활성 상태와 버튼 텍스트를 유지한다.

### 8.3 Bottom action panel (하단 고정 영역)

**[신규 제안]** 직전 디자인에서 원한 바텀시트의 정제된 표현을 기존 하단 CTA 영역의 시각 스타일로 표준화한다. 팝업·모달·드래그 핸들·새 동작을 의미하지 않는다.

| 속성 | 값 |
|---|---|
| 가용 폭 | 화면 전체 |
| 좌우 패딩 | 20px |
| 상하 패딩 | 12px |
| 버튼 간격 | 8px |
| 기본 높이 (주요 버튼 1개) | 76px (12 + 52 + 12, 구분선·safe area·내비 제외) [산출] |
| 주요 버튼 + 보조 버튼 행 | 최소 128px (12 + 52 + 8 + 44 + 12, 구분선·safe area 제외) [산출] |
| 배경 | #FFFFFF |
| Radius | 상단 좌우 16px, 하단 0px |
| 경계·그림자 | 상단 1px #E5E7E3 또는 필요한 경우 shadow-low |
| Safe area | 내비게이션이 있는 경우 내비게이션 아래에서 한 번만 적용 |

S02, S03, S06, S07, S08의 기존 CTA 이용. S04에 독립 CTA를 새로 추가하지 않는다. S01·S05는 알림 카드 내부의 원래 행동을 유지한다.

### 8.4 Bottom navigation (S02·S04)

- 3개 균등 폭, 전체 콘텐츠 영역 최소 높이 60px, 내부 패딩 상하 4px(신규 제안), 아이콘-라벨 간격 4px. 60px 최소 높이 안에서 세로 중앙 정렬.
- 아이콘 24 × 24px, 라벨 12px / 18px / 500. 메뉴 터치 영역 최소 44 × 44px.
- 기본 text-secondary, 활성 primary + 600 굵기 및 일관된 활성 아이콘 표현. 기존 활성 메뉴는 S02 탐색, S04 내 제품.
- 배경 #FFFFFF, 상단 1px border-default; 하단 safe area 별도.
- 아이콘의 의미: 홈(집), 탐색(나침반), 내 제품(보관함). 신규 메뉴 금지.

### 8.5 Search field (S02)

| 속성 | 값 |
|---|---|
| 크기 | 본문 폭 전체, 최소 높이 48px |
| 내부 여백 | 좌우 12px, 상하 10px (신규 제안: 기본 높이 48px 확보) |
| 검색 아이콘 | 20 × 20px, 텍스트 간격 8px |
| 입력 텍스트 | 16px / 24px / 400 |
| Placeholder | 14px / 20px / 400, text-secondary |
| 배경 / 외곽선 | #FFFFFF / 1px #818D86 |
| Radius | 12px |
| 포커스 | 2px primary, offset 2px focus 표시 |

제품·브랜드 검색이라는 기존 목적 유지. 아이콘은 장식이 아닌 검색을 전달한다. 와이어프레임에 없는 필터·지우기·자동완성·검색창 이동 기능 미추가.

### 8.6 Category tile (S02)

| 속성 | 값 |
|---|---|
| 레이아웃 | 젖병 · 이유식 · 기저귀 · 카시트 4열, gap 8px |
| 크기 | 375px 기준 각 77.75px × 최소 72px |
| 내부 여백 | 8px |
| 아이콘 | 28 × 28px |
| 아이콘과 라벨 간격 | 4px |
| 라벨 | 12px / 18px / 500 |
| Radius | 12px |
| 기본 | #FFFFFF, 1px #E5E7E3 경계, 아이콘 text-secondary 및 레이블 text-primary |
| 선택 | #E8F1EC, 2px #254E40 경계, 아이콘·라벨 #254E40 / 600 |
| 포커스 | 2px #254E40, offset 2px |

선택된 젖병으로 화면이 시작하는 기존 구조를 유지한다. 각각 젖병, 그릇+스푼, 기저귀, 카시트 형태의 단순 아이콘을 사용하며 라벨을 함께 표시한다. 터치 타깃 전체에 선택 상태가 적용될 수 있게 한다.

### 8.7 Product card — 두 가지 재사용 변형

#### A. Featured photo card (S02) [신규 제안]

제품 탐색의 감성적인 상품 가치 전달을 위해, 기존 S02 제품 카드의 이미지 칸을 확대한다. 별도 히어로 이미지나 새로운 쇼핑 UI가 아니다.

| 요소 | 값 / 스타일 |
|---|---|
| 카드 외곽 | 본문 폭 전체(375px 기준 335px), radius 16px, 1px #E5E7E3, surface, 기본 shadow-none |
| 사진 영역 | 카드 내부 가용 너비 전체(335px 외곽 기준 약 333px) × 높이 208px, 작은 폭(360px 미만)은 184px 제안 |
| 사진 배경 | #EBE3D8, 자연광의 베이지·웜 그레이 중립 배경 |
| 사진 처리 | 제품 전체 윤곽 유지, 중앙 정렬, object-fit: contain 기본. 연출된 가로형 원본은 배경만 크롭 가능 |
| 사진 모서리 | 카드 상단 radius 16px로 클리핑, 사진-본문 사이 간격 0px |
| 정보 영역 | 좌우·상하 16px |
| 제품명 | 18px / 26px / 600, text-primary |
| 제품군 | 14px / 20px / 400, text-secondary |
| 가격 | 20px / 28px / 700, text-primary |
| 정보 사이 간격 | 4px, 제품군과 가격의 가로 간격 최소 12px |

제품명→제품군→가격의 정보 순서를 유지한다. 제품군과 가격은 동일 행에 배치 가능하되 폭이 부족하면 세로로 줄바꿈한다. 이전 64px 썸네일 모양과 달리 사진이 상품의 가치를 전달하도록 하되, 제품명 및 가격과 기존 검색·카테고리·CTA를 가리지 않는다. 좋아요·장바구니·리뷰·추천 캐러셀은 추가하지 않는다.

#### B. Compact product card (S03, S04, S06, S07)

| 요소 | 값 / 스타일 |
|---|---|
| 카드 외곽 | 최소 높이 96px, 본문 폭 전체, radius 16px, surface, 1px border-default |
| 내부 패딩 | 16px |
| 레이아웃 | 이미지 좌측, 정보 우측. 기존 제품 정보 순서 유지 |
| 썸네일 | 64 × 64px, radius 12px, neutral-bg 또는 photo-bg, contain |
| 이미지-텍스트 간격 | 12px |
| 제품명 | 16px / 24px / 600 (신규 제안) |
| 메타 데이터 | 14px / 20px / 400, text-secondary |
| 가격 | 기존 정보에 있는 경우 16px / 24px / 600 |
| 라벨/메타 간격 | 4px |
| 카드 사이 간격 | 12px |
| 그림자 | none |

- 등록·보관·상태 확인 카드에는 기존 등록 배지/사용 기간만 표시한다.
- S07의 추천 및 비교 카드에는 기존 제품명·용량·권장 월령·특징 등 와이어프레임에 있는 비교 항목을 동일한 순서로 표시한다.
- 정보가 길면 카드 높이가 96px보다 늘어나야 한다. 기준 데이터의 길이를 벗어난 정보를 임의 추가하지 않는다.

#### C. Selectable variation (S07)

- B 공통 규칙을 계승. 라디오 오른쪽 상단, 크기 20 × 20px, 정보와 간격 12px.
- 미선택：surface + 1px border-control + 빈 라디오.
- 선택：selected-bg + 2px primary + radio 내부 primary 점. 텍스트 읽기 위계 동일.
- 카드 전체는 기존 단일 후보 선택의 시각 타깃. 선택 상태 전후 카드 크기·정보 순서 유지. 추가 선택 기능 없음.

### 8.8 Segmented tab (S04)

| 속성 | 값 |
|---|---|
| 구성 | 사용 중 / 교체 예정 / 졸업, 기존 건수 표기 포함 |
| 폭 | 본문 전체, 균등 3열 |
| 높이 | 최소 44px |
| 외곽 radius | 12px |
| 내부 패딩 | 좌우 8px, 상하 10px (신규 제안: 기본 높이 44px 확보) |
| 라벨 | 14px / 20px / 500 |
| 기본 | surface + text-secondary + 1px border-default |
| 선택 | selected-bg + primary + 600 굵기, 2px primary 선택 경계 |
| 건수 | 기존 위치와 라벨 유지, 숫자 tabular-nums |

선택한 탭 자체는 primary, 탭 안 제품 상태 정보는 각 semantic color를 사용한다. 0건 탭의 활성 여부나 필터링 동작은 변경하지 않는다.

### 8.9 Status badge

- 시각 높이 최소 26px = 18px 행간 + 4px 상하 × 2. 기존 v0.1의 최소 24px 표기를 실제 치수와 일치하도록 조정한 **[신규 제안]**.
- 좌우 8px, 상하 4px, radius 8px. 텍스트 12px / 18px / 500.
- 사용 중·졸업: neutral-bg + text-primary/text-secondary.
- 교체 예정·확인 필요: attention-bg + attention.
- 등록 완료: success-bg + success.
- 등록 등의 실패: error-bg + error (해당 상태가 기획에 존재할 때만).
- 상태 배지는 정보 표식이다. 버튼처럼 보이는 굵은 테두리나 클릭 동작을 새로 추가하지 않는다.

### 8.10 Inline notice (S06) 및 보조 상태

| 속성 | 값 |
|---|---|
| 최소 높이 | 56px |
| 패딩 | 12px |
| Radius | 8px |
| 제목 | 14px / 20px / 600 |
| 설명 | 14px / 20px / 400 |
| 내부 간격 | 4px |
| 재확인·점검 | #FDF0EC 배경, 제목 #AD4438, 설명 #171C19 |
| 오류 | #FBEDEF 배경, 제목 #9D3440, 설명 #171C19 |
| 검색 없음·목록 없음·정보 부족 | #F3F2EF 배경, 제목 #171C19, 설명 #666B67 |

기본 S06의 재확인 문구를 코랄로 강조하되 교체가 확정되었다고 오인시키지 않는다. 예외 및 빈 상태는 기존 기획에 필요한 경우에만 표시하며 새 화면을 추가하지 않는다.

### 8.11 Key–value rows (S06)

- 정보 행 한 줄 최소 44px, 상하 8px, 라벨과 값 사이 12px, 기존 경계에 1px border-default.
- 라벨 14px / 20px / 400·text-secondary, 값 14px / 20px / 600·text-primary.
- 사용 시작일 / 현재 사용 기간 / 재확인 예정일의 기존 단어와 값 유지. 숫자의 형태는 tabular-nums.
- 값 오른쪽 정렬; 텍스트가 길면 행의 높이가 확장될 수 있게 한다.
- 누락 값은 기존 예시 표기 또는 '—'를 사용하고 추정 데이터를 생성하지 않는다.

### 8.12 Selection controls (S06/S07)

| 속성 | Checkbox (S06) | Radio (S07) |
|---|---|---|
| 표시 크기 | 20 × 20px | 20 × 20px |
| 모서리 | 4px | 999px |
| 표시 영역 | 기존 항목 레이블과 함께 최소 44px 행 | 후보 카드 전체 최소 44px |
| 기본 | surface + 1px border-control | surface + 1px border-control |
| 선택 | primary + 14px 흰색 체크 | 2px primary 원 + 10px primary 내부 점 |
| 레이블/간격 | 14px / 20px / 400, 8px gap | compact card 규칙, 12px gap |
| 포커스 | 2px primary, offset 2px | 동일 |

S06 체크리스트의 선택·해제 방식과 S07 단일 선택 방식의 차이를 유지한다. 체크 여부에 따라 제품 교체를 자동 판단하는 로직을 추가하지 않는다.

### 8.13 Completion result (S03, S08)

| 속성 | 값 |
|---|---|
| 레이아웃 | 기존 가용 본문 중앙, 위·아래 최소 24px 여백 |
| 완료 아이콘 배경 | 64 × 64px, radius 999px, success-bg |
| 체크 아이콘 | 32 × 32px, success |
| 아이콘-제목 | 16px |
| 제목 | 22px / 30px / 700, text-primary, 중앙 정렬 |
| 제목-설명 | 8px |
| 설명 | 14px / 20px / 400, text-secondary, 중앙 정렬 |
| 결과-기존 등록 제품 카드 | 24px (S03에만) |
| 실패 표현 | 기존 실패 상태가 있을 때만 success 대신 error 색/기호 |

S03는 구매 완료 및 자동 등록 결과, S08은 다음 제품 저장 완료로 구분한다. 저장 완료를 구매 또는 교체 완료로 잘못 표현하지 않는다. 신규 축하 애니메이션·캐릭터·추가 버튼 없음.

### 8.14 System notification (S01, S05)

OS 잠금 화면에서 보여지는 알림은 플랫폼 스타일이 우선이다. 아래는 기존 알림 구성을 표현할 **정적 디자인 시안용** 제안 규칙이며 실제 푸시 알림의 UI 제어 범위, 이미지, 버튼 표현은 OS 지원 범위에서 별도로 확인해야 한다.

| 요소 | 시안 기준 |
|---|---|
| 전체 프레임 | 375 × 812px; 시간·날짜·상태바는 OS 표현 유지 |
| 잠금 화면 배경 | #FAF8F5 또는 저채도의 차분한 사진 배경(텍스트 대비 확보, 신규 감성 사진 추가 불필요) |
| 알림 카드 | 화면 좌우 20px, 가용 폭 335px, radius 16px, surface |
| 내부 패딩 | 12px |
| 앱 식별 영역 | 아이콘 24 × 24px, 앱 이름/수신 시점 12px / 18px / 500 |
| 콘텐츠 이미지 | 56 × 56px, radius 8px, 중앙 contain (기존 48px에서 확대, 신규 제안) |
| 이미지-텍스트 간격 | 12px |
| 제목 | 16px / 24px / 600, text-primary |
| 본문 | 14px / 20px / 400, text-secondary, 제목과 4px 간격 |
| 카드 그룹 간격 | 12px |
| 기존 알림 CTA | 최소 높이 44px, radius 12px, 14px / 20px / 600, primary와 on-primary(시안) |
| S01 의미 | 현재 필요한 제품 및 준비 시점 안내 → 필요한 제품 확인하기 |
| S05 의미 | 제품 재확인 시점 안내 → 제품 상태 확인하기. 점검 의미 컬러 사용 가능 |

OS 잠금 화면에 앱 하단 내비게이션을 넣지 않는다. 알림 미수신 상태에 새 카드를 만들지 않는다. 알림 날짜, 제품 사용 기준은 예시 데이터이며 디자인 규칙으로 확정하지 않는다.

---

## 9. Image & Icon

### 9.1 Image direction [확정 방향]

- 제품 사진은 제품을 실제로 확인하기 위한 요소이다. 따뜻한 자연광·저채도 베이지/아이보리 배경·부드러운 접지 그림자·제품 중심 구도를 사용한다.
- S02에는 상품의 형태와 품질이 충분히 보이는 사진형 카드. S03/04/06/07는 제품 인지를 돕는 일관된 64px 썸네일.
- 동일 상품은 같은 제품 이미지·색상·용량을 일관되게 사용한다. 임의로 브랜드·로고·용량·안전성 정보를 생성하지 않는다.
- 사람 사진은 기존 와이어프레임의 정보 슬롯이나 필요한 제품 맥락을 방해하지 않을 때만 별도 승인 후 고려한다. 새 대형 인물 이미지를 추가하지 않는다.
- 제품 원본이 확보되지 않으면 중립 배경의 동일 크기 썸네일 또는 기존 카테고리 아이콘으로 표현한다. 연출용 AI 이미지는 실제 판매 제품의 검증된 사진처럼 사용하지 않는다.

| 이미지 유형 | 표시 크기 | Radius | 적용/구분 |
|---|---:|---:|---|
| Featured product | 카드 내부 너비 × 208px (375px에서 약 333 × 208px; 카드 외곽 335px), 360px 미만은 184px 높이 | 상단 16px | S02 / 신규 제안 |
| Compact product | 64 × 64px | 12px | S03/04/06/07 / 유지 제안 |
| Notification product | 56 × 56px | 8px | S01/05 / 신규 제안 |
| Category icon | 28 × 28px | — | S02 / 유지 제안 |

사진은 기본 contain, 중앙 정렬. 영역에 맞지 않는 원본의 제품을 인위적으로 늘리거나 잘라내지 않는다. 큰 카드용 이미지는 가로 구도에 맞게 별도로 제작하고 배경을 재구성할 수 있지만 제품 형태는 유지한다.

### 9.2 Icon system

**친근하지만 정제된 아웃라인 아이콘**. 기능 식별 우선, 과도한 유아용 캐릭터 그래픽·다채로운 컬러 아이콘 지양.

| 역할 | 크기 | Stroke | 컬러 |
|---|---:|---:|---|
| 작은 상태/보조 아이콘 | 16 × 16px | 1.75px | 해당 상태 또는 text-secondary |
| 입력/컨트롤 | 20 × 20px | 1.75px | text-secondary / primary |
| 앱바/내비게이션 | 24 × 24px | 1.75px | text-primary / text-secondary / primary |
| 카테고리 | 28 × 28px | 1.75px | text-secondary / primary |
| 결과 체크 | 32 × 32px | 2px | success 또는 error |

- Round cap, round join, 동일 아이콘 계열. 선택된 탭의 채움 표현은 같은 아이콘의 형태 안에서만 사용한다.
- 크기와 별개로 버튼 및 아이콘의 최소 터치 타깃 44 × 44px.
- 기존 아이콘의 의미를 보조하는 텍스트를 함께 제공한다. 선택·오류·상태는 컬러에만 의존하지 않는다.
- 캐릭터의 구체적인 모습·사용 위치는 현재 8개 와이어프레임에서 정해지지 않았으므로 기본 디자인 토큰과 필수 컴포넌트에서 제외한다.

---

## 10. CSS Design Tokens — Single source of truth

아래 블록을 CSS 커스텀 프로퍼티의 기준으로 사용한다. 위의 표와 동일한 값이며 주석에 **NEW**가 표시된 토큰은 신규 제안이다. 별칭은 공통 원시 토큰을 재사용한다. CSS에 적용할 때 개별 화면에서 원시 값이나 컬러를 반복 선언하지 않는다. 이 문서는 토큰 정의이며 실제 UI 코드에 적용하지 않았다.

```css
:root {
  /* COLOR — semantic palette */
  --color-primary: #254E40;
  --color-primary-pressed: #1B3B31;
  --color-on-primary: #FFFFFF;
  --color-background: #FAF8F5;
  --color-surface: #FFFFFF;
  --color-neutral-bg: #F3F2EF;
  --color-selected-bg: #E8F1EC;
  --color-text-primary: #171C19;
  --color-text-secondary: #666B67;
  --color-border: #E5E7E3;
  --color-border-control: #818D86; /* NEW: contrast improvement */
  --color-attention: #AD4438;
  --color-attention-bg: #FDF0EC;
  --color-success: #36745C;
  --color-success-bg: #E8F1EC;
  --color-error: #9D3440;
  --color-error-bg: #FBEDEF;
  --color-disabled-bg: #EEF0EE;
  --color-disabled-text: #666B67;
  --color-disabled-border: #D7DBD7;
  --color-focus: var(--color-primary);
  --color-photo-bg: #EBE3D8; /* NEW */

  /* TYPOGRAPHY — font family / weights */
  --font-family-base: Pretendard, -apple-system, BlinkMacSystemFont,
    "Noto Sans KR", "Malgun Gothic", sans-serif;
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
  --font-size-product-feature: var(--font-size-section-title); /* NEW */
  --line-height-product-feature: var(--line-height-section-title); /* NEW */
  --font-size-price-feature: 20px; /* NEW */
  --line-height-price-feature: 28px; /* NEW */
  --font-size-product-compact: var(--font-size-body); /* NEW */
  --line-height-product-compact: var(--line-height-body); /* NEW */
  --font-size-button: var(--font-size-body);
  --line-height-button: var(--line-height-body);
  --font-size-button-secondary: var(--font-size-caption);
  --line-height-button-secondary: var(--line-height-caption);
  --font-size-header: var(--font-size-section-title);
  --line-height-header: var(--line-height-section-title);
  --letter-spacing-default: 0px;
  --letter-spacing-title: -0.3px;
  --font-variant-number: tabular-nums;

  /* SPACING */
  --space-0: 0px;
  --space-4: 4px;
  --space-8: 8px;
  --space-12: 12px;
  --space-16: 16px;
  --space-20: 20px;
  --space-24: 24px;
  --space-32: 32px;
  --space-40: 40px;
  --space-48: 48px; /* NEW */
  --space-64: 64px; /* NEW */
  --gap-inline: var(--space-8);
  --gap-card: var(--space-12);
  --padding-card: var(--space-16);
  --gap-section: var(--space-24);

  /* LAYOUT / GRID */
  --layout-reference-width: 375px;
  --layout-reference-height: 812px;
  --layout-page-padding: var(--space-20);
  --layout-content-padding-y: var(--space-20);
  --grid-columns: 4;
  --grid-gutter: var(--space-12);
  --category-columns: 4;
  --category-gap: var(--space-8);
  --header-min-height: 56px;
  --nav-min-height: 60px;
  --action-area-padding-y: var(--space-12);
  --completion-min-padding-y: var(--space-24);
  --safe-top: env(safe-area-inset-top, 0px);
  --safe-bottom: env(safe-area-inset-bottom, 0px);
  --safe-left: env(safe-area-inset-left, 0px);
  --safe-right: env(safe-area-inset-right, 0px);

  /* BORDER / RADIUS / ELEVATION */
  --border-width-default: 1px;
  --border-width-selected: 2px;
  --radius-xs: 4px; /* NEW */
  --radius-sm: 8px;
  --radius-md: 12px;
  --radius-lg: 16px;
  --radius-xl: 24px;
  --radius-pill: 999px;
  --border-default: var(--border-width-default) solid var(--color-border);
  --border-control: var(--border-width-default) solid var(--color-border-control);
  --border-selected: var(--border-width-selected) solid var(--color-primary);
  --border-disabled: var(--border-width-default) solid var(--color-disabled-border);
  --shadow-none: none;
  --shadow-low: 0px 2px 8px #0000000A;
  --shadow-mid: 0px 4px 16px #00000014;

  /* BUTTON / INPUT / INTERACTION */
  --touch-min: 44px;
  --focus-offset: 2px;
  --button-height: 52px;
  --button-compact-height: 44px;
  --button-padding-x: var(--space-16);
  --button-padding-y: var(--space-12);
  --button-secondary-padding-x: var(--space-12);
  --button-secondary-padding-y: 10px; /* NEW */
  --button-radius: var(--radius-md);
  --button-gap: var(--space-8);
  --action-panel-radius: var(--radius-lg); /* NEW: top corners */
  --input-height: 48px;
  --input-padding-x: var(--space-12);
  --input-padding-y: 10px; /* NEW */
  --input-radius: var(--radius-md);

  /* CATEGORY / SEGMENTED TAB / NAVIGATION */
  --category-min-height: 72px;
  --category-icon-size: 28px;
  --category-padding: var(--space-8);
  --category-label-gap: var(--space-4);
  --tab-height: 44px;
  --tab-padding-x: var(--space-8);
  --tab-padding-y: 10px; /* NEW */
  --tab-radius: var(--radius-md);
  --nav-columns: 3;
  --nav-label-gap: var(--space-4);
  --nav-padding-y: var(--space-4); /* NEW */

  /* PRODUCT CARDS — reusable variants */
  --card-radius: var(--radius-lg);
  --card-min-height: 96px;
  --card-thumb-size: var(--space-64);
  --card-thumb-radius: var(--radius-md);
  --card-padding: var(--padding-card);
  --card-gap: var(--gap-card);
  --card-copy-gap: var(--space-4);
  --card-feature-photo-height: 208px; /* NEW */
  --card-feature-photo-height-small: 184px; /* NEW */
  --card-feature-copy-padding: var(--space-16); /* NEW */
  --card-feature-photo-bg: var(--color-photo-bg); /* NEW */

  /* STATUS / INLINE INFORMATION */
  --badge-min-height: 26px; /* NEW: correct height for label + padding */
  --badge-padding-x: var(--space-8);
  --badge-padding-y: var(--space-4);
  --badge-radius: var(--radius-sm);
  --notice-min-height: 56px;
  --notice-padding: var(--space-12);
  --notice-gap: var(--space-4);
  --notice-radius: var(--radius-sm);
  --info-row-min-height: var(--touch-min);
  --info-row-padding-y: var(--space-8);
  --info-row-gap: var(--space-12);

  /* SELECTION / RESULT */
  --control-size: 20px;
  --control-check-size: 14px; /* NEW */
  --control-radio-dot-size: 10px; /* NEW */
  --check-row-min-height: var(--touch-min);
  --check-gap: var(--space-8);
  --result-icon-container: 64px;
  --result-icon-size: 32px;
  --result-icon-gap: var(--space-16);
  --result-copy-gap: var(--space-8);
  --result-card-gap: var(--space-24);

  /* NOTIFICATION — prototype only, not native OS constants */
  --notification-thumb-size: 56px; /* NEW */
  --notification-padding: var(--space-12);
  --notification-gap: var(--space-12);
  --notification-radius: var(--radius-lg);
  --notification-action-height: var(--button-compact-height);
  --prototype-os-safe-top: 44px;
  --prototype-os-safe-bottom: 34px;

  /* ICON SYSTEM */
  --icon-size-sm: 16px;
  --icon-size-md: 20px;
  --icon-size-lg: 24px;
  --icon-size-category: var(--category-icon-size);
  --icon-size-result: var(--result-icon-size);
  --icon-stroke: 1.75px;
  --icon-stroke-result: 2px; /* NEW */
}

/* Optional mobile narrow-width adaptation. All screens retain information. */
@media (max-width: 359px) {
  :root {
    --card-feature-photo-height: var(--card-feature-photo-height-small);
  }
}
```

**재사용 구조의 예시 이름:** .app-bar, .button, .button--primary, .button--secondary, .action-panel, .bottom-nav, .search-field, .category-tile, .product-card, .product-card--featured, .product-card--compact, .product-card--selectable, .status-badge, .segmented-tab, .notice, .info-row, .checkbox, .radio, .completion-result, .notification-card.

같은 컴포넌트의 상태는 기본 클래스와 is-selected, is-active, is-disabled 같은 상태 표현으로 구분한다. 개별 화면 전용으로 스타일을 복제하지 않는다. 실제 클래스 코드나 HTML·JavaScript 구현은 이번 문서의 범위가 아니다.

---

## 11. Wireframe coverage — 화면별 적용 가이드

최신 첨부 이미지의 기본 화면 8개 기준. 아래 내용은 컴포넌트 일관성 검토용이며 새 화면 설계가 아니다.

| 화면 | 기존 정보 구조 | 시각적 핵심 | 공통 컴포넌트 |
|---|---|---|---|
| S01 필요한 제품 알림 | 시간·날짜 → 앱 식별·제품 이미지 → 개인화 필요 제품 메시지 → 필요한 제품 확인하기 | 따뜻한 제품 준비 안내 | System notification |
| S02 필요한 제품 탐색 | 앱바 → 개인화 안내 → 검색창 → 4개 카테고리 → 맞춤 제품명·제품군·가격 → 준비하기 → 하단 메뉴 | 간결한 제목, 사진 중심 탐색, 명확한 딥그린 CTA | App bar, Search, Category tile, Featured photo card, Button, Bottom action panel, Bottom navigation |
| S03 제품 자동 등록 완료 | 앱바 → 구매/등록 완료 메시지 → 등록 제품 정보·배지 → 내 제품 보러가기 | 성공 상태와 등록 사실 구분 | App bar, Completion result, Compact product card, Status badge, Bottom action panel |
| S04 사용 현황 관리 | 앱바 → 보관함 안내 → 사용 중/교체 예정/졸업 → 사용 제품·시작일·기간 → 하단 메뉴 | 사용 상태를 빠르게 읽는 정돈된 리스트 | App bar, Segmented tab, Compact product card, Status badge, Bottom navigation |
| S05 교체 시점 선제 알림 | 시간·날짜 → 앱 식별·제품 → 재확인 사유 → 제품 상태 확인하기 | 과도한 경고 없이 점검 시점 명료화 | System notification |
| S06 제품 상태 확인 및 교체 판단 | 앱바 → 제품 → 재확인 안내 → 사용 정보 3행 → 상태 체크리스트 → 교체 준비하기 / 계속 사용하기 / 나중에 다시 확인 | 코랄 안내와 그린 CTA의 의미 분리 | App bar, Compact product card, Inline notice, Key-value row, Checkbox, Bottom action panel |
| S07 다음 단계 제품 추천 및 비교 | 앱바 → 다음 단계 안내·현재 정보 → 후보 2개 → 선택·설명 → 선택한 제품 저장하기 | 동일 비교 조건 및 선택 표현 | App bar, Selectable product card, Radio, Bottom action panel |
| S08 다음 단계 제품 준비 완료 | 앱바 → 저장 완료 → 후속 행동 안내 → 구매하러 가기 / 구매 시점 알림받기 | 완료와 후속 행동의 명확한 분리 | App bar, Completion result, Primary/Secondary button, Bottom action panel |

---

## 12. 기존 대비 변경 요약 및 검수 체크리스트

| 변경 사항 | 기존 v0.1 | 이번 v0.2 신규 제안 이유 |
|---|---|---|
| 탐색 이미지 | 모든 제품 카드 64px 썸네일 | S02 208px 높이 사진형 카드 변형, 나머지 64px 유지. 실제 제품의 시각적 신뢰를 강화하고 관리 화면의 밀도는 유지 |
| 제품명 및 가격 | 공통 제품명 14px, 가격 16px | 탐색 제품명 18px·가격 20px, 관리 제품명 16px로 위계를 분리 |
| 고정 액션 영역 | 하단 CTA 컨테이너 | 상단 radius 16px의 액션 패널로 정제. 기존 버튼+메뉴 구조 유지 |
| 읽기 쉬운 컨트롤 경계 | #89948E | #818D86으로 변경해 warm background에서도 경계 대비 3:1 이상 목표 충족 |
| 상태 배지 | 최소 24px | 12px 텍스트/18px 행간 및 상하 4px에 맞춰 최소 26px |
| 컨트롤 내부 여백 | 기존 제안 기본값 | 입력·상태 탭 상하 10px, 하단 내비 상하 4px로 조정하여 최소 높이 안의 정렬 정합성 확보 |
| 알림 이미지 | 48 × 48px | 56 × 56px로 제품 인지성 강화. OS에서는 구현 가능 범위 검토 |
| 이미지 배경 | 중립 회색/화이트 | 제품 탐색 사진용 #EBE3D8 추가. 상태 컬러로 사용하지 않음 |
| 문서 범위 | 예외 상태 포함 상세 와이어프레임 | 최신 기본 8개 화면을 주 기준으로, 기존 상태 스타일은 보조 규칙으로만 유지 |

- [ ] 신규 제안 토큰·크기·컴포넌트 변형 승인 여부 확인.
- [ ] 화면별 기존 데이터·문구·CTA·카테고리·탭과 UX 흐름 비교.
- [ ] 375 × 812px 및 360px 미만 폭 실제 렌더링에서 줄바꿈·스크롤·하단 영역 겹침 확인.
- [ ] 버튼·탭·입력·선택·비활성·포커스·완료·오류의 대비, 터치 영역 확인.
- [ ] 카드 종류별 이미지 배치 및 일반 카드의 그림자 미사용 확인.
- [ ] 상품 이미지의 정확성, 개인정보 및 이미지 사용 권한 확인.
- [ ] 점검 알림이 교체 확정 또는 안전 보증처럼 표현되지 않는지 확인.
- [ ] OS 알림·safe area는 실제 플랫폼 제약에서 별도 검토.

**정의 완료 · 화면 미적용.** 이 파일은 승인과 이후 일관된 고품질 UI 제작을 위한 기준 문서이며, 기존 와이어프레임 또는 HTML/CSS 화면을 수정하지 않는다.