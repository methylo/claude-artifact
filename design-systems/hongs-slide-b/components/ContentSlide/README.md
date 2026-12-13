# ContentSlide

본문 슬라이드의 골격으로, 아이브로·판단형 제목·본문·결론 라인·푸터를 위에서 아래로 쌓는다.

- 캔버스 1920×1080, 여백 80 / 128 / 128 (`margin-top`, `margin-x`, `margin-bottom`). 제목 블록·본문·결론 라인 사이는 `space-4`(32px).
- 아이브로: `label`, `accent`, “03   강의 소개” 형식.
- 제목: `slide-title`(56px Bold), `ink`, 한 문장 ~다.
- 본문: 남는 높이를 모두 쓴다(약 620px). 카드는 `card` 채움, `radius-0`, 패딩 `space-4`.
- 결론 라인: `ink` 2px 선 위 24px 패딩, `lead` 28px, `ink-soft`. 핵심어 한 곳만 `accent`.
- 푸터: bottom 64px 고정, 왼쪽 구역명·오른쪽 “NN / 40”, `label`, `subtle`.

사용하는 쪽이 준비할 것: 제목 문장, 본문 레이아웃(칸·표·막대), 결론 문장, 구역명과 쪽수.
