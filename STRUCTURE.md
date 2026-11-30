# STRUCTURE · recorded-today-sample (v0.1 · 원페이지 · Bright Record · 두 지점)

```
recorded-today-sample/
├─ index.html                  단일 파일(CSS · JS 인라인) · lang="ko" · JSON-LD @graph 지점 2개
├─ wrangler.toml               name = recorded-today-sample
├─ .assetsignore               img/ · _old/ · 문서 · _deploy 배포 제외
├─ rt-logo.svg / rt-logo-light.svg   워드마크 「오늘의 기록.」(나눔손글씨 붓 윤곽 · 빨강 / 푸터용 연분홍)
├─ rt-allura-v01.woff2         영문 손글씨(Allura · 쓰는 글자만)
├─ rt-pretendard-v01.woff2     본문 · 제목(Pretendard 300–700 · 페이지 글자만)
├─ rt-h1~h4.webp               히어로 사진 4(img #2 · #20 · #49 · #53)
├─ rt-id1~id6.webp             ID PHOTO(img #3 · #11 · #21 · #36 · #39 · #46)
├─ rt-p1~p6.webp               PROFILE(img #0 · #7 · #13 · #19 · #45 · #58)
├─ rt-pet.webp                 반려동물(img #41)
├─ og-recorded.jpg · favicon.png
├─ img/                        원본 63장 + _원문.md (배포 제외)
└─ CHANGELOG.md / STRUCTURE.md (레포에 안 올림 · R-38)
```

## 섹션 순서
헤더(+ 모바일 `.snav`) → 히어로(지점별 예약 2 + 카톡 · 사진 4) → `#promise`(띠) → `#id` → `#profile`(띠) → `#price`(지점별 표) → `#locations`(띠 · 지점 카드 2 + 지도 2) → 푸터(먹) + 모바일 `.quick`(해운대 예약 · 서면 예약 · 카톡).

## 규칙
- 지점 정보가 바뀌면 3곳을 같이: 지점 카드 · 가격 표 · JSON-LD(@graph).
- 색: 흰 바탕 · 로고 빨강 #A3202C = 버튼 · 라벨 · 가격, 장미 #E7A9A8 = 숫자 장식만.
- 손글씨(Allura)는 영문 짧은 제목 · 장식만. 한글 제목은 Pretendard 700.
- 헤더 불투명(R-61) · 섹션 앵커 여유 118/84(R-60) · 상단 메뉴는 1000 이상, 그 아래 `.snav`(R-59) · 리빌 `is-in`(R-57) · 모서리 2px.

## 링크
- 해운대 예약 recorded-today.com/index · 서면 예약 recordedtoday-s.imweb.me/index · 카카오채널 pf.kakao.com/_xbVDjG(공용) · 인스타 @recorded_today · 셀프 @self_recorded_today · 네이버 지도 해운대 1546484864 · 서면 2001008920
