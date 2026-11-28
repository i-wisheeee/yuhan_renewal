# 유한킴벌리 반응형 리뉴얼 (yuhan_renewal)

기존 `포트폴리오/참고/yuhan_mainpage`를 참고해서 피그마 시안 기준으로 새로 만든 프로젝트. 디자인이 기존과 많이 다르므로 기존 코드를 옮기지 않고, 비슷한 섹션만 참고한다.
전역 `~/.claude/CLAUDE.md`의 공통 규칙(한국어 답변, 주석 임의 추가 금지, 작업본 우선 원칙)을 따르고, 아래는 이 프로젝트 전용 값이다.

## 폴더
- `참고/yuhan_mainpage` : 기존 사이트 clone. 참고용이라 **절대 수정하지 않는다**
- `yuhan_renewal`
  - `index.html` : 메인 페이지 한 장 (예전 2안을 확정본으로 사용, 1안은 삭제)
  - `css/` : `main.scss` → `main.css` 컴파일, `reset.css`
  - `font/` : 유한킴벌리체 `YuhanKimberly-Light/Medium/Bold.ttf`
  - `img/` : 페이지에서 실제로 쓰는 이미지만 둔다. 안 쓰는 파일은 정리
  - `lib/` : `gsap.min.js`, `ScrollTrigger.min.js` (3.13.0, 로컬)
  - `js/` : 비어 있음 (스크립트는 `index.html` 인라인)
  - `시안/` : 피그마 시안 캡처(PC·태블릿·모바일). 페이지에서 쓰지 않는 참고용
- 깃허브 저장소: https://github.com/i-wisheeee/yuhan_renewal (public, main 브랜치)

## 시안 기준 폭과 브레이크포인트
- 시안 폭: PC 1440 / 태블릿 768 / 모바일 375
- 브레이크포인트: 모바일 ≤767 / 태블릿 768~1279 / PC ≥1280
- PC 콘텐츠는 1440 기준 가운데 정렬(`margin: 0 auto`)

## rem 기준 (html, body font-size)
각 구간의 시안 폭에서 1rem = 10px이 되도록 비례 축소한다.
- 1440 이상: `62.5%`
- 1280~1439: `calc(100vw / 144)`
- 768~1279: `min(calc(100vw / 76.8), 13.333px)` (1024 이상에서 멈춤)
- 767 이하: `min(calc(100vw / 37.5), 11.5px)`

## 코드 작성 방식
- 단위: **rem**
- CSS: SCSS로 작성하고 `main.css`로 컴파일. 맨 위 `@charset "utf-8";` → `@import url('reset.css');` → Pretendard CDN → 유한킴벌리체 `@font-face`. 중첩(`&.active`, 자식 셀렉터 중첩)을 쓴다
- 컴파일: `css` 폴더에서 `npx --yes sass@1.77.8 --no-source-map main.scss main.css` 후, sass가 지우는 `@charset "utf-8";`을 `main.css` 맨 위에 다시 붙인다
- 미디어쿼리: `max-width` 방식이고, **각 섹션 스타일 바로 아래**에 그 섹션 전용으로 둔다 (`1279px`, `767px`). 파일 끝에 몰아 쓰지 않는다
- 클래스 이름: 구조·영역은 snake_case(`main_visual`, `brand_stage`, `close_banner`), 번호·변형은 kebab-case(`section-01`, `depth-01`, `goal-01`, `menu-toggle`). 상태는 `.active`. 최상위 `#wrap`, `header > .inner`, `main > section`
- JS: `index.html` `<head>` 안에 인라인. `$(function () { ... })` 안에서 jQuery와 바닐라(`querySelector`, `addEventListener`)를 섞어 쓴다. 헤더 숨김 같은 스크롤 로직은 `preScrollBar` / `scrollBar` 변수로 처리
- 라이브러리: jQuery 3.7.1(cdnjs), GSAP 3.13 + ScrollTrigger(`lib/` 로컬), AOS 2.3.1(unpkg, `once: false`라 스크롤할 때마다 재생). Swiper는 쓰지 않는다. 새 라이브러리는 추가 전에 물어본다

## 색상·폰트
- 포인트 `#00AAE7`, 텍스트 `#1A1A1A`, 배경 `#F1F2EC` / `#F5F5F5`
- 폰트: 기본은 유한킴벌리체(`"YuhanKimberly"`, Light 300 / Medium 400~600 / Bold 700~900). 설명글(목표 설명, 브랜드 소개, 뉴스 본문, 지속가능 설명·캡션, 푸터 정보·저작권)만 Pretendard
- 브랜드 섹션은 브랜드마다 `data-color` / `data-bg`로 `--brand-color`, `--brand-bg` 변수를 바꾼다

## 페이지 구성 (index.html)
- 헤더: 호버 메가메뉴(`.gnb .depth-01 > .depth-02`), 채용은 "채용 준비중입니다" 문구, 유틸(우리강산 `gangsan.svg`, 직영몰 호버 시 `tooltip.svg`), 모바일 `.menu-toggle`
- `.main_visual` : GSAP pin + scrub으로 이미지 축소, 텍스트는 늦게 나타남
- `.section-01` : 2030 목표 카드 3개. `sec01.png` 한 장을 세 칸에 이어지게 나눠 깔고, `.img_box` 덮개가 스크롤 시 걷히는 효과
- `.section-02.brand-02` : 브랜드 9개(굿나이트 제외). 768 이상은 스크롤 pin으로 넘기고, 모바일은 버튼·스와이프. 아래 `banner_list`(`banner1~3.svg`, 모바일 숨김)
- `.section-03` : 뉴스 3건
- `.section-04` : 지속가능 4개 메뉴. 호버/포커스 시 `.active`, 오른쪽 이미지 `sec04_01~4` 교체. 비활성 글자 `#bbb`, 모서리 `1.5rem`. 태블릿은 이미지 위 흰 캡션, 첫 탭은 활성화만
- 푸터: SNS(호버 전 흑백), 메뉴(찾아오시는 길만 Bold, 나머지 Medium), 주소·저작권
- 고정 요소: `.top_btn`(radius `0.3rem`) 위에 `.close_banner`(`closebanner.png` + 닫기 `evt-close.png`). 모바일은 둘 다 숨김

## 기존 사이트 참고 정보
기존 `참고/yuhan_mainpage/index.html`, `img/` 기준. 새로 필요한 요소가 있을 때만 `img/`로 복사해서 쓴다 (원본은 건드리지 않음).

### 메뉴 구조 (GNB)
- 회사소개(기업소개: CEO인사말·개요·가치체계 / 사업소개: 사업분야·사업장·재무정보 / 연혁), 브랜드, 지속가능성(목표와 전략·환경·사회·사회공헌활동), 뉴스(보도자료·SNS·공지사항·이벤트), 고객만족(응대절차·FAQ·문의접수·소비자교육·정보형컨텐츠), 채용
- GNB 브랜드 전체 14개: 크리넥스, 하기스, 좋은느낌, 디펜드, 스카트, 화이트, 그린핑거, Forest, 마이비데, 굿나이트, 뽀삐, 산업위생용품, 헬스케어, 베베그로우

### 문구
- 맘큐/달다방 안내: "믿고 주문하는 유한킴벌리 직영 쇼핑앱 맘큐", "건강한 삶을 위한 선택 여성 건강관리 플랫폼 달다방"
- 고객만족 안내: 상담 시간(평일 09:00~17:30, 점심 12:00~13:00, 토·일·공휴일 휴무), 문자상담 1666-7067, 챗봇 24시간 안내
- 기존 뉴스 본문 일부가 "여유한킴벌리"로 오타라 사용 시 교정 필요

### 푸터 정보
- 대표자 이제훈 / 서울시 송파구 올림픽로 300 롯데월드타워 29층 (우)05551 / 사업자번호 120-81-11436
- 제품관련 문의 080-022-7007 / 회사관련 문의 1566-2074 / 회사대표 이메일(링크만 있고 주소 없음)
