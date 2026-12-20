# 60초 견적서 · 거래명세표 (quick-invoice-kr)

회원가입·설치·서버 없이 브라우저에서 바로 쓰는 **무료 견적서·거래명세표 PDF 생성기**입니다.
입력하면 견적서/거래명세표가 실시간으로 만들어지고, A4 PDF 인쇄·저장과 HTML 파일 저장을 지원합니다.

- 배포 주소: https://geragera99-max.github.io/quick-invoice-kr/
- 저장소: https://github.com/geragera99-max/quick-invoice-kr
- 구성 파일: `index.html` (앱 전체), `README.md`

---

## 1. 서버비 0원 구조

| 항목 | 방식 | 비용 |
|---|---|---|
| 호스팅 | GitHub Pages (정적 파일) | 0원 |
| 서버/DB | 없음. 계산·문서 생성은 전부 브라우저에서 처리 | 0원 |
| 데이터 저장 | 사용자 브라우저 `localStorage`에만 저장 (외부 전송 없음) | 0원 |
| 도메인 | `*.github.io` 기본 주소 사용 (커스텀 도메인은 선택) | 0원 |
| 수익 | ① 화면 광고(Google AdSense / 카카오 애드핏) ② Pro 라이선스 코드 판매 | – |

모든 것이 `index.html` 한 파일에 들어 있어, 파일을 고쳐 `main` 브랜치에 푸시하면 1~2분 안에 자동 배포됩니다.
폰트(Pretendard)만 jsDelivr CDN을 쓰고, 실패해도 `system-ui`로 자연스럽게 대체됩니다.

## 2. 광고 코드 넣는 법 (AdSense / 카카오 애드핏)

`index.html` 본문에 광고 자리 두 곳이 주석으로 표시되어 있습니다.

```html
<div class="ad-slot no-print" id="adTop"><!-- AD_SLOT_TOP --></div>
...
<div class="ad-slot no-print" id="adBottom"><!-- AD_SLOT_BOTTOM --></div>
```

1. Google AdSense 승인 후, 해당 주석 자리에 애드센스 광고 단위 코드를 붙여넣습니다.

   ```html
   <div class="ad-slot no-print" id="adTop">
     <ins class="adsbygoogle"
          style="display:block"
          data-ad-client="ca-pub-XXXXXXXXXXXXXXXX"
          data-ad-slot="1234567890"
          data-ad-format="auto"
          data-full-width-responsive="true"></ins>
     <script>(adsbygoogle = window.adsbygoogle || []).push({});</script>
   </div>
   ```

2. AdSense 사이트 확인용 스크립트는 `<head>`에 한 번 넣습니다.

   ```html
   <script async src="https://pagead2.googlesyndication.com/pagead/js/adsbygoogle.js?client=ca-pub-XXXXXXXXXXXXXXXX" crossorigin="anonymous"></script>
   ```

3. 카카오 애드핏을 쓸 경우에도 같은 자리에 애드핏에서 발급받은 코드를 그대로 넣으면 됩니다.
4. 광고 영역(`.ad-slot`)은 **비어 있으면 자동으로 숨겨지고**, 광고 코드를 넣으면 나타납니다.
   인쇄/PDF 저장 시에는 자동으로 빠지므로 문서가 지저분해지지 않습니다.
5. (선택) AdSense `ads.txt`가 필요하면 저장소 루트에 `ads.txt` 파일을 추가하세요.
   예: `google.com, pub-XXXXXXXXXXXXXXXX, DIRECT, f08c47fec0942fa0`

## 3. Pro 결제 링크 연결하는 법

`index.html` 아래쪽 `<script>` 첫머리의 설정만 바꾸면 됩니다.

```js
const PRO_CHECKOUT_URL = '';          // ← 결제 페이지 URL을 넣으세요
const PRO_PRICE_LABEL = '3,000원';    // 화면에 표시되는 가격
const TRIAL_CODES = ['PRO2026'];      // 라이선스 코드 목록 (체험용)
const SHOW_TRIAL_HINT = true;         // 체험 코드 안내 문구 표시 여부
```

1. **결제 링크**: Gumroad, Lemon Squeezy, 토스페이먼츠 결제 링크, 스마트스토어, 네이버폼 등
   결제를 받을 페이지 주소를 `PRO_CHECKOUT_URL`에 넣으면 ‘결제하고 코드 받기’ 버튼이
   그 주소로 연결됩니다. 비워 두면 버튼을 눌렀을 때 "결제 링크가 아직 연결되지 않았습니다" 안내만 뜹니다.
2. **라이선스 코드**: 고객에게 코드를 전달하면, 고객이 문서 하단 Pro 박스에 코드를 입력해
   `localStorage`(`qi:v1:pro`)에 저장되고 워터마크가 사라집니다.
   - 실판매 전에는 `TRIAL_CODES`의 체험 코드 `PRO2026`을 실제 발급 코드 목록으로 바꾸고
     `SHOW_TRIAL_HINT`를 `false`로 두는 것을 권장합니다.
   - 정적 사이트라 코드 검증은 브라우저에서 목록을 대조하는 방식입니다. 코드가 많아지면
     결제 서비스(Gumroad 등)의 라이선스 키 검증 기능과 함께 쓰거나, 발급 코드를 주기적으로 갱신하세요.
3. **무료로 되돌리기(테스트용)**: Pro 박스에 `RESET`을 입력하면 무료 모드로 돌아갑니다.

## 4. 그 밖의 커스터마이즈 포인트

- **기본값 예시** (`defaultDoc`, `defaultItems`): 상호명·연락처·거래처·샘플 품목을 바꿀 수 있습니다.
- **워터마크 문구**: `renderPreview()`의 `watermarkHtml` 문자열.
- **안내/FAQ 문구**: `<section class="card info-card">` 안의 내용 (검색 노출·애드센스 심사에 도움이 되는 콘텐츠입니다).
- **SEO 메타태그**: `<head>`의 `description`, `keywords`, OpenGraph 태그.
  커스텀 도메인을 연결하면 `canonical`·`og:url`도 새 주소로 바꾸세요.

## 5. 로컬에서 미리 보기 · 배포

```bash
# 로컬 확인: index.html을 브라우저로 열면 끝 (서버 불필요)

# 배포: 이 저장소의 GitHub Pages는 `gh-pages` 브랜치를 게시 소스로 사용합니다.
git add index.html README.md
git commit -m "update"
git push origin main
git push origin main:gh-pages   # 실제 웹사이트(gh-pages 브랜치)에 반영 → 1~2분 뒤 자동 배포
```

- `main`: 작업 원본 / `gh-pages`: 실제로 배포되는 브랜치 (내용 동일)
- 저장소 **Settings → Pages**에서 게시 소스를 `main` 브랜치로 바꿀 수도 있습니다. 그 경우 `git push origin main`만으로 배포됩니다.

인쇄 팁: 브라우저 인쇄 창에서 용지 **A4**, 여백 **없음**, 배경 그래픽 **켜기**로 저장하면
화면 그대로의 PDF가 만들어집니다.

## 6. 참고

- 이 도구가 만드는 것은 일반 견적서·거래명세표 양식이며, **국세청 전자세금계산서가 아닙니다**.
- 입력 데이터는 서버로 전송되지 않으며 브라우저를 떠나지 않습니다.
