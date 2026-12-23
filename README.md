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
│   ├── frost-cover.jpg     # 차량용 자석 성에 방지 커버 대형 (원본 32503505.jpg)
│   ├── snow-brush.jpg      # 차량용 360도 스노우 브러시 (원본 70596304.jpg)
│   └── og.jpg              # 카카오톡/유튜브 공유 미리보기 (1200×630)
├── .nojekyll
└── README.md
```

## 새 상품/쇼츠 추가하는 방법

1. 상품 사진을 `assets/`에 넣는다 (정사각형, 700~760px, JPEG 품질 80 정도면 70~90KB).
   - 쿠팡 윙 상품 링크 형식: `https://www.coupang.com/vp/products/{노출상품ID}?vendorItemId={...}`
2. `index.html`의 `<!-- 상품 3 -->` 아래(또는 맨 위에 넣으면 최신 상품이 먼저 노출) 같은 `article.card` 블록을 복사해
   제목·설명·가격·이미지 경로·쿠팡 링크만 바꾼다.
3. `git -C workspace/sseulmo-links add -A && git commit -m "상품 추가: ..." && git push`
   → 1분 내 GitHub Pages에 자동 반영.

## 현재 등록 상품 (2026-12-23 18:10 기준)

| 상품 | 쿠폰 적용가 | 쿠팡 링크 |
|---|---|---|
| 360도 회전 높이·각도 조절 사이드테이블 | 22,900원 | https://www.coupang.com/vp/products/9884253840?vendorItemId=96516712024 |
| 볼케이노 불멍 가습기 V19 | 30,500원 | https://www.coupang.com/vp/products/9772182819?vendorItemId=96513187636 |
| 차량용 자석 성에 방지 커버 대형 | 18,000원 | https://www.coupang.com/vp/products/9884069996?vendorItemId=96516053255 |
| 차량용 360도 스노우 브러시 | 15,900원 | https://www.coupang.com/vp/products/9876134646?vendorItemId=96513225510 |

## 콘텐츠 링크

- 블로그: https://tjk-pick.tistory.com/
- 유튜브: https://www.youtube.com/@sseulmo_yeonguso

## 디자인 토큰

- 배경 `#F7F3EE` · 잉크 `#1E1B18` · 테라코타 포인트 `#C45D3A` (채널 프로필 아이콘에서 추출)
- 최대 폭 480px 모바일 우선, 터치 영역 최소 42px·버튼 54px, 외부 폰트/스크립트 없음
