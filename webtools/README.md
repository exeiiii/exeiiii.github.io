# 무료 웹도구 (webtools)

네이버 블로그 `information_discount`에서 소개하는 무료 웹도구 모음입니다. GitHub Pages로 제공되며, 모든 계산과 이미지 처리는 브라우저 안에서만 동작합니다(외부 요청·전송 0건).

- 허브: https://exeiiii.github.io/webtools/
- 생활금융·여행 계산기: https://exeiiii.github.io/webtools/life-finance-calculators.html
- 크몽 #989948 썸네일 시안·검수기: https://exeiiii.github.io/webtools/kmong-thumbnail-checker.html

## 도구 설명

| 파일 | 내용 |
| --- | --- |
| `life-finance-calculators.html` | 탭 3개 통합 계산기 ① 2027 근로장려금 간편 추정기 ② 민생지킴크레딧 vs 불법사금융예방대출 월 상환액 비교기 ③ 신칸센·JR패스 손익 비교기 |
| `kmong-thumbnail-checker.html` | 크몽 `#989948` 숫자 비교형 유튜브 썸네일 시안 생성·검수기 (1280×720 · 180px 판독 미리보기 · PNG 다운로드 · 체크리스트 자동 점검) |
| `index.html` | 두 도구로 이동하는 허브 페이지 |
| `CODEX_PROMPT.md` | 후속 수정·확장용 프롬프트 참고 문서 |

- 기준일: **2027-01-01** (공식 발표·법령 원문에서 확인한 수치만 사용)
- 외부 라이브러리·CDN·폰트 링크·서버 없음 — 단일 HTML 파일, 오프라인에서도 동작
- 제휴 링크 없음. 나중에 제휴 링크를 넣을 때는 `life-finance-calculators.html` 하단 `disclosure-slot` 자리에 대가성 고지 문구를 함께 표시합니다.

## 업데이트 방법

1. 원본 `drafts/webtools/`의 HTML 파일을 수정한 뒤 이 저장소의 `webtools/` 폴더에 같은 이름으로 교체합니다.
2. `main` 브랜치에 커밋·푸시하면 1~2분 안에 GitHub Pages에 반영됩니다.
3. 기준일(2027-01-01) 이후 수치가 바뀐 제도는 최신 검증 자료로 갱신하고, 각 파일의 "기준일" 표기를 함께 바꿉니다.
