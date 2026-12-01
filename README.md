# 포항시세 (Pohang Apartment Price Tracker)

포항시 남구·북구 아파트 **671개 단지**의 국토교통부 실거래가를 지도와 리스트로 보는 개인 열람용 웹앱입니다.

- 주소: https://jayme-maker.github.io/Pickle/
- 데이터: 국토교통부 실거래가 공개시스템(rt.molit.go.kr) 조건별 CSV, 2024-12 ~ 2026-11 (계약일 기준·해제거래 제외)
- 규모: 매매 9,115건 / 전월세 16,393건, 매매 거래가 있는 단지 617곳 + 전월세만 있는 단지 54곳
- 기능: 전월·전년 대비 변동률(평당가 중위값) 필터, 평형·가격·정렬, 24개월 추이, 전세가율, 지도 클러스터/확대

## 파일

- `index.html` — 화면(HTML/CSS/JS). 외부 CDN 없음.
- `data.json` — 단지·실거래 데이터(약 528KB, gzip 약 124KB). 페이지에서 `fetch('./data.json')`로 읽습니다.

## 갱신

`handoffs/🏘️-포항-전체-620개-단지-github-pages-업그레이드/build/`의 `parse.py → build_base.py → build_map.py → build_data.py` 순서로 CSV를 다시 파싱한 뒤 `site/`에 복사합니다.
