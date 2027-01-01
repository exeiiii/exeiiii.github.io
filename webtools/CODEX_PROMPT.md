# CODEX 후속 프롬프트 — 계산기 웹도구 배포 · 확장용

기준일 2027-01-01 · 대상 파일 2개 (둘 다 외부 라이브러리·빌드 도구·서버 없는 단일 HTML 파일)

| 파일 | 내용 |
| --- | --- |
| `drafts/webtools/life-finance-calculators.html` | 탭 3개 통합 계산기 ① 2027 근로장려금 간편 추정기 ② 민생지킴크레딧 vs 불법사금융예방대출 월 상환액 비교기 ③ 신칸센·JR패스 손익 비교기 |
| `drafts/webtools/kmong-thumbnail-checker.html` | 크몽 `#989948` 숫자 비교형 유튜브 썸네일 시안 생성·검수기 (1280×720 · 180px 판독 미리보기 · PNG 다운로드 · 체크리스트 자동 점검) |

공통 원칙(프롬프트에 매번 붙여서 쓸 것):
- 외부 유료 API·CDN·폰트 링크·빌드 도구를 추가하지 않는다. 두 파일 모두 오프라인에서 열어도 그대로 동작해야 한다.
- 수치는 **공식 발표·법령 원문에서 확인한 값만** 넣고, 확인한 날짜(기준일)와 출처 링크를 함께 적는다. 확인하지 못한 세율·구간·환율·금액은 지어내지 말고 “공식 공고 확인 필요”로 표시한다.
- 외부 배포(`git push`, GitHub Pages 공개, 블로그 링크 삽입, SNS 게시)는 **사용자 승인을 받은 뒤에만** 실행하고, 결과 URL·HTTP 상태를 증거로 보고한다.

---

## A. 무료 GitHub Pages 배포 (복붙용)

```text
아래 두 단일 HTML 파일을 무료 정적 호스팅(GitHub Pages)으로 바로 열 수 있게 배포해 줘.

대상 파일 (그대로 복사, 내용 수정 금지):
- drafts/webtools/life-finance-calculators.html
- drafts/webtools/kmong-thumbnail-checker.html

요구 사항:
1. 저장소는 사용자의 GitHub 계정(exeiiii) 아래 공개 저장소 1개(예: exeiiii/webtools)로 만들거나, 이미 승인된 기존 Pages 저장소가 있으면 그 하위 폴더(`webtools/`)에 넣어.
2. 두 HTML 파일은 바이트 그대로 올리고, `webtools/index.html`에는 두 도구로 가는 링크 카드 2개(제목·한 줄 설명·상대 경로 링크)만 두는 간단한 정적 페이지를 추가해.
3. GitHub Pages를 `main` 브랜치 `/ (root)` 또는 `/docs`에서 활성화하고, 배포 후 두 URL을 `curl -I`로 확인해 HTTP 200을 증거로 남겨.
   - 예상 URL: https://<계정>.github.io/webtools/life-finance-calculators.html
   - 예상 URL: https://<계정>.github.io/webtools/kmong-thumbnail-checker.html
4. 두 HTML 안에 외부 요청(fetch/XHR/외부 스크립트·CDN·폰트 링크)이 없음을 `grep`으로 확인해 보고해. (소스 링크 `<a href>`의 공식 출처 링크는 제외)
5. README.md에 도구 2개 설명·업데이트 방법(파일 교체 후 push), 기준일 2027-01-01을 적어 둬.
6. 네이버 블로그(information_discount) 글에 링크를 넣는 것은 아직 하지 말고, 배포 URL만 보고해. 블로그 수정은 사용자가 승인한 뒤 별도로 진행.
7. 보고: 저장소 URL, 커밋 SHA, 두 도구 URL, HTTP 200 확인 결과, 외부 요청 0건 확인 결과, 남은 승인 단계(블로그 링크 삽입).
```

---

## B. 새 수요 주제 계산기 탭 추가 (복붙용)

```text
drafts/webtools/life-finance-calculators.html 에 새 계산기 탭을 하나 추가해 줘. 기존 3개 탭의 코드 스타일(단일 HTML·인라인 CSS/JS·외부 요청 0)을 그대로 따라야 해.

추가할 탭: <여기에 주제 입력 — 예: 「2027 다주택자 양도세 중과 완화 연도별 세액 비교기」 또는 「국민연금 군복무·출산 크레딧 계산기」>
근거 자료: <drafts/trends/<날짜>.md · drafts/blog/<날짜>.md 중 해당 절 — 공식 수치·출처 링크·기준일을 여기에 적는다>

구현 규칙:
1. 탭 버튼을 `<div class="tabs" role="tablist">`에 하나 추가하고(`id="tab-xxx"`, `aria-controls="panel-xxx"`), `<section id="panel-xxx" role="tabpanel" aria-labelledby="tab-xxx" class="panel" hidden tabindex="0">` 패널을 기존 3개 패널 뒤에 추가해. 탭 전환 JS는 기존 코드가 `[role="tab"]` 전체를 자동 수집하므로 수정 없이 동작해야 한다.
2. 패널 구성은 기존 탭과 같은 순서로: `.panel-head`(kicker·h2·lead) → 입력 `.card`(`.field-grid` 안의 label+input/select) → 결과 `.hero`(aria-live="polite") → 상세 `.card` → 공식 출처 `<details class="card sources">`.
3. 계산식은 순수 함수 하나(예: `renderXxx()` + `xxxEvaluate()`)로 분리하고, 입력 이벤트(`input`·`change`)에 연결해. 숫자 입력은 `toNum()`·표시는 `fmtInt()`·`amt()`/`won()`/`yen()` 헬퍼를 재사용해.
4. **수치는 근거 자료에 있는 공식 수치만 사용**한다. 자료에 없는 세율·구간·환율·정확 금액은 지어내지 말고 “공식 공고/기관 확인 필요”로 표시한다. 계산 결과가 확정 금액이 아닌 추정이면 결과 영역에 면책 문구를 명시해.
5. 각 탭 하단에 공식 출처 링크와 기준일을 넣고, 입력값이 비거나 잘못돼도 페이지가 멈추지 않게(가드) 처리해.
6. 초기화 코드 맨 아래에 새 `renderXxx();` 호출을 추가하고, 파일 끝에 빈 값·경계값(0, 구간 경계, 최대값 초과)으로 직접 계산해 본 검증 결과(테스트 케이스 2~3개)를 보고해.
7. 기존 탭의 수치·문구·레이아웃은 건드리지 말고, 변경 파일은 이 HTML 하나만 유지해.
```

---

## C. 수정 후 최소 검증 (복붙용 · 배포 전 매번)

```text
drafts/webtools/life-finance-calculators.html 과 drafts/webtools/kmong-thumbnail-checker.html 수정 후 아래를 확인해 줘.
1. HTML에서 <script> 블록을 꺼내 `node --check`(또는 가능한 JS 문법 검사)로 문법 오류 0건 확인. node가 없으면 브라우저 콘솔에서 오류 0건인지 화면 캡처로 확인.
2. 외부 요청 0건: `grep -nE "fetch\\(|XMLHttpRequest|https?://[^\\\"']*\\.(js|css|woff|png|jpg)" 파일` 결과가 없어야 함(공식 출처 `<a href>` 링크는 허용).
3. 계산식 단위 검증(알려진 공식 값과 대조):
   - 원리금균등: 100만 원·연 4.5%·120개월 → 월 10,364원·총이자 243,661원 (반올림 ±2원), 100만 원·연 12.5%·24개월 → 월 47,307원·총이자 135,375원.
   - 명도 대비(WCAG): #FFD43B vs #0B1B3A = 11.96:1, #FFFFFF vs #000000 = 21:1.
   - 신칸센: 도쿄↔신오사카 보통차 지정석 14,720→15,420(+700엔), 왕복 1회(편도 2회) 합계 29,440→30,840(+1,400엔).
   - 근로장려금 경계: 맞벌이 5,199만 원 = 소득요건 통과, 5,200만 원 = 초과. 재산 17,000만 원 = 50% 감액, 24,000만 원 = 대상 아님.
4. 브라우저에서 두 파일을 직접 열어 탭 전환·입력 변경·PNG 다운로드·180px 미리보기가 동작하는지 확인하고, 실패 항목은 성공으로 보고하지 말아.
```

---

## D. 배포 후 체크리스트 (사람 확인용)

- [ ] GitHub Pages URL 2개 HTTP 200
- [ ] 휴대폰에서 탭 3개·입력·결과 확인 (가로 스크롤 없음)
- [ ] `kmong-thumbnail-checker.html`에서 PNG 다운로드 → 파일 이름·1280×720 확인
- [ ] 블로그 글(information_discount) 본문·요약 박스 아래에 도구 링크 삽입 — **사용자 승인 후**
- [ ] 제휴 링크를 넣을 경우 `life-finance-calculators.html` 하단 `disclosure-slot` 자리에 대가성 고지 문구를 함께 표시
- [ ] 기준일(2027-01-01) 이후 수치가 바뀐 제도는 `drafts/trends/`·`drafts/blog/`의 최신 검증 자료로 갱신
