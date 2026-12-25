# 픽딜 PickDeal — 오늘의 특가 모음 (프로필 링크 페이지)

`@pickdeal.kr` 인스타그램 프로필 상단에 거는 공개 링크모음 페이지입니다.

- 주소: https://pitchlink-kr.github.io/pickdeal-links/
- 구성: `index.html` 한 파일(HTML+CSS) + `assets/` 썸네일 이미지 2장. 빌드 과정 없음.
- 호스팅: GitHub Pages (`main` 브랜치 루트)

## 상품 추가·수정 방법

1. `index.html`에서 카드 하나(`<a class="deal" ...> ... </a>`)를 통째로 복사해 아래에 붙여넣습니다.
2. 바꿀 값:
   - `href="..."` → 새 쿠팡 파트너스 단축 링크 (`https://link.coupang.com/a/...`)
   - `aria-label="..."` → 카드 요약
   - `<span class="chip">` → 카테고리 배지 (예: `여행 · 숙소 특가`)
   - `<img src="assets/..." alt="...">` → 썸네일 (16:10 비율, 1200×750 권장)
   - `<h2 class="title">` 상품명 / `<p class="price">` 가격 / `<p class="sub">` 조건 요약
3. 썸네일 사진은 `assets/`에 올리고 파일명을 맞춥니다.
4. 저장(커밋)하면 1~2분 안에 같은 주소에 반영됩니다. (GitHub 연동 또는 GitHub 웹에서 직접 수정 가능)

## 주의

- 모든 카드 링크는 `target="_blank" rel="sponsored nofollow noopener noreferrer"`를 유지합니다.
- 페이지 하단의 쿠팡 파트너스 대가성 문구(`이 페이지는 쿠팡 파트너스 활동의 일환으로, 이에 따른 일정액의 수수료를 제공받습니다.`)는 지우지 않습니다.
- 가격·후기 수치는 확인한 시점 기준으로만 적고, 바뀌면 함께 고칩니다. (현재 기준일: 2026-12-25)
