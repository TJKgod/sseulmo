# 쓸모연구소 링크 페이지 (GitHub Pages)

- 라이브 주소: https://tjkgod.github.io/sseulmo/
- 리포지토리: https://github.com/TJKgod/sseulmo (public, `main` 브랜치 root → GitHub Pages)
- 유튜브 프로필 링크용 `쓸모연구소` 링크 허브 (2026-12-23 제작)

## 폴더 구성

```
sseulmo-links/
├── index.html              # 링크 페이지 전체 (CSS 인라인, 외부 요청 0)
├── assets/
│   ├── logo.png            # 채널 프로필 아이콘 (192px)
│   ├── apple-touch-icon.png
│   ├── favicon-64.png
│   ├── side-table.jpg     # 360도 회전 높이·각도 조절 사이드테이블 (원본 downloads/sourcing_hidden/64821911.jpg)
│   ├── humidifier-v19.jpg  # 볼케이노 불멍 가습기 V19 (원본 downloads/sourcing/31411257.jpg)
│   ├── sink-rack.jpg       # 싱크대 하부장 4단 정리대 (원본 티스토리_3호글_싱크대정리대_2026-12-23/01_싱크대하부장_4단정리대_실사.jpg)
│   ├── wood-shelf.jpg      # 우드 철제 미니 2단 선반 (원본 쿠팡윙_등록_우드철제2단선반_2026-12-25/assets/52036717/01_main.jpg)
│   ├── slim-rack.jpg       # 이동식 슬림 수납선반 3·4단 (원본 쿠팡윙_등록_슬림수납선반_66326320_2026-12-26/assets/66326320/01_main.jpg)
│   ├── trolley-side.jpg    # 투명 스틸 프레임 트롤리 협탁 2·3·4단 (원본 쿠팡윙_신상5종_2026-12-27/assets/60317499/opt_3dan.jpg)
│   ├── cart7.jpg           # 접이식 장바구니 쇼핑카트 (원본 쿠팡윙_신상5종_2026-12-28/assets/27093201/opt_black.jpg)
│   ├── corner-shelf.jpg    # 주방 코너받침대 화이트 17×30×5cm (원본 쿠팡윙_신상5종_2026-12-27/assets/18411249/01_main.jpg → 760×760)
│   ├── mini-corner.jpg     # 조립식 미니 코너장 오트밀 (원본 workspace/쓸모연구소_9호_배포_2026-12-30/thumb_9.jpg → 760×760)
│   ├── bath-shelf.jpg      # 심플 무타공 다용도 욕실 수납장 화이트 (원본 workspace/쓸모연구소_10호_배포_2026-12-30/thumb_10.jpg → 760×760)
│   ├── rice-container.jpg  # 손잡이형 쌀보관통 2kg 2개 세트 (원본 workspace/쓸모연구소_11호_배포_2026-12-30/thumb_11.jpg → 760×760)
│   ├── laundry-basket.jpg  # 접이식 틈새 빨래통 2개 세트 (원본 workspace/쓸모연구소_12호_배포_2026-12-30/thumb_12.jpg → 760×760)
│   ├── swing-trash-can.jpg # 피즈 스윙 휴지통 7.5L (원본 workspace/쓸모연구소_13호_배포_2026-12-31/thumb_13.jpg → 760×760)
│   ├── frost-cover.jpg     # 차량용 자석 성에 방지 커버 대형 (원본 32503505.jpg)
│   ├── snow-brush.jpg      # 차량용 360도 스노우 브러시 (원본 70596304.jpg)
│   └── og.jpg              # 카카오톡/유튜브 공유 미리보기 (1200×630)
├── samples/                # TJK스튜디오 외주 샘플 5종 (2026-12-23 제작)
│   ├── cafe/index.html      # 오후의 볕 (Afternoon Sun Coffee) — 카페·디저트숍 모바일 메뉴판 (크몽 #977102)
│   ├── portfolio/index.html # 김서연 · 1:1 필라테스 & 체형교정 스튜디오 — 1인 강사 소개 (크몽 #977170)
│   ├── wedding/index.html   # 김도윤 ♥ 이서연 — 모바일 청첩장 (D-day·달력·오시는 길·계좌 복사·참석 여부·방명록)
│   ├── namecard/index.html  # 김현우 · 다온 인테리어 — 모바일 명함 + QR 링크페이지
│   └── survey/index.html    # 구글 폼 설문 + 응답 시트 자동 집계 (조건부 분기·수식·차트)
├── .nojekyll
└── README.md
```

## TJK스튜디오 라이브 샘플 (2026-12-23)

- 카페·디저트숍 모바일 메뉴판 샘플: https://tjkgod.github.io/sseulmo/samples/cafe/
- 1인 강사·프리랜서 소개 샘플: https://tjkgod.github.io/sseulmo/samples/portfolio/
- 모바일 청첩장 샘플: https://tjkgod.github.io/sseulmo/samples/wedding/
- 모바일 명함 + QR 링크페이지 샘플: https://tjkgod.github.io/sseulmo/samples/namecard/
- 구글 폼 설문 + 응답 시트 자동 집계 샘플: https://tjkgod.github.io/sseulmo/samples/survey/
- 다섯 페이지 모두 단일 HTML 파일(CSS·JS·SVG 일러스트 인라인)이며, 하단에 `Sample by TJK스튜디오` 배지(크몽 프로필 링크)가 붙는다. (cafe·portfolio·wedding·survey는 Google Fonts만 불러오고, namecard는 외부 요청 없음)

## 상품 번호 배지 · 실시간 검색 (2026-12-23)

- 각 상품 카드 제목 앞에 `1번`~`5번` 번호 배지(`.num`)를 표시해 쇼츠/릴스의 "프로필 링크 N번" 안내와 맞춘다. (사진 위에 올리지 않아 상품 사진에 박힌 문구를 가리지 않는다.)
- 상품 목록 상단 검색창(`#product-search`)에서 `1` · `01` · `1번` 같은 번호는 해당 번호의 상품만 정확히 필터링하고(번호가 있는 경우 다른 번호·여러 자리 수와 섞이지 않음), `가습기` 같은 상품명은 제목·설명에서 찾는다. 없는 번호(`360` 등)는 상품명 안의 숫자로 다시 찾는다. 검색어를 지우면 전체 목록이 다시 보인다.
- 검색 스크립트는 `index.html` 하단 인라인 `<script>`에 있으며, 새 상품 추가 시 `article.card`에 `data-num="5"`처럼 번호만 붙이면 자동으로 검색 대상이 된다.

## 새 상품/쇼츠 추가하는 방법

1. 상품 사진을 `assets/`에 넣는다 (정사각형, 700~760px, JPEG 품질 80 정도면 70~90KB).
   - 쿠팡 윙 상품 링크 형식: `https://www.coupang.com/vp/products/{노출상품ID}?vendorItemId={...}`
2. `index.html`의 `<!-- 상품 3 -->` 아래(또는 맨 위에 넣으면 최신 상품이 먼저 노출) 같은 `article.card` 블록을 복사해
   제목·설명·가격·이미지 경로·쿠팡 링크만 바꾼다.
3. `git -C workspace/sseulmo-links add -A && git commit -m "상품 추가: ..." && git push`
   → 1분 내 GitHub Pages에 자동 반영.

## 현재 등록 상품 (2027-01-02 08:23 기준)

| 번호 | 상품 | 반값 판매가 | 쿠팡 링크 |
|---|---|---|---|
| 1 | 360도 회전 높이·각도 조절 사이드테이블 | 22,900원 | https://www.coupang.com/vp/products/9884253840?itemId=29614395078&vendorItemId=96516712024 |
| 2 | 볼케이노 불멍 가습기 V19 | 30,500원 | https://www.coupang.com/vp/products/9884206820?itemId=29614233472&vendorItemId=96513187636 |
| 3 | 싱크대 하부장 4단 정리대 | 25,900원 | https://www.coupang.com/vp/products/9578797384?itemId=28592107427&vendorItemId=96516750185 |
| 4 | 우드 철제 미니 2단 선반 | 49,950원 | https://www.coupang.com/vp/products/9885609473?vendorItemId=96520915924 |
| 5 | 이동식 슬림 수납선반 3·4단 | 39,900원 | https://www.coupang.com/vp/products/9886344922?vendorItemId=96523202927 |
| 6 | 투명 스틸 프레임 트롤리 협탁 2·3·4단 | 30,000원 | https://www.coupang.com/vp/products/9887001164?itemId=29623839023&vendorItemId=96525270105 |
| 7 | 접이식 장바구니 쇼핑카트 | 30,000원 | https://www.coupang.com/vp/products/9887772944?vendorItemId=96527263204 |
| 8 | 주방 코너받침대 화이트 (17×30×5cm) | 17,050원 | https://www.coupang.com/vp/products/9887023915?vendorItemId=96525343466 |
| 9 | 조립식 미니 코너장 오트밀 | 30,000원 | https://www.coupang.com/vp/products/9887016860?itemId=29623897497&vendorItemId=96525323861 |
| 10 | 심플 무타공 다용도 욕실 수납장 (화이트 32×13×41cm) | 27,500원 | https://www.coupang.com/vp/products/9887804546?itemId=29626112216&vendorItemId=96527365566 |
| 11 | 손잡이형 쌀보관통 2kg 2개 세트 (1+1) | 26,900원 | https://www.coupang.com/vp/products/9890178266?itemId=29633016697&vendorItemId=96533691743 |
| 12 | 접이식 틈새 빨래통 2개 세트 (1+1) | 29,900원 | https://www.coupang.com/vp/products/9890114924?itemId=29632902958&vendorItemId=96533655763 |
| 13 | 피즈 스윙 휴지통 7.5L | 19,000원 | https://www.coupang.com/vp/products/9795319878 |

(2027-01-02 08:23 수정 — 쓸모연구소 13호 상품 13번 추가: 쿠팡 등록상품ID 16516911282 · 노출상품ID 7.5L 9795319878 (2L 9734625845 · 5L 9734817849, 3옵션 모두 19,000원) · 카드 링크는 7.5L 노출상품ID만 확인된 상태(옵션 itemId·vendorItemId 미확인 — 쿠팡 윙 미개방); 2026-12-31 19:44 — 쓸모연구소 12호 상품 12번 추가: 노출상품ID 9890114924 · 아이보리 2개 세트 (1+1) itemId 29632902958 / vendorItemId 96533655763 · 그레이 2개 세트 (1+1) itemId 29632902960 / vendorItemId 96533655764 — 카드 링크는 아이보리 옵션; 2026-12-30 19:15 — 쓸모연구소 11호 상품 11번 추가; 9번 옵션 5종: 사각 2단 96525323862 · 사각 3단 96525323860 · 사각 4단 96525323861 · 삼각 3단 96525323863 · 삼각 4단 96525323864 · 10호 옵션 1종: 1개 화이트 32×13×41cm 96527365566 / itemId 29626112216 / 노출상품ID 9887804546 · 11호 옵션 1종: 투명, 2kg 2개 세트 (1+1), 1세트 96533691743 / itemId 29633016697 / 노출상품ID 9890178266)

## 콘텐츠 링크

- 블로그: https://tjk-pick.tistory.com/
- 유튜브: https://www.youtube.com/@sseulmo_yeonguso

## 디자인 토큰

- 배경 `#F7F3EE` · 잉크 `#1E1B18` · 테라코타 포인트 `#C45D3A` (채널 프로필 아이콘에서 추출)
- 최대 폭 480px 모바일 우선, 터치 영역 최소 42px·버튼 54px, 외부 폰트/스크립트 없음
