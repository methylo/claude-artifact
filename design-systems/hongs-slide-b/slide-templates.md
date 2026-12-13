# 슬라이드 견본

Slides 덱을 만들 때 그대로 복사해 쓰는 유형별 슬라이드 HTML이다. 모든 견본은 Slides 형식(1920×1080, 인라인 스타일, hex 색)으로 썼다. `[대괄호]` 안만 바꾸고 위치·크기·색은 바꾸지 않는다. 출처는 대학생 대상 특강 덱이고, 표 견본(6)과 띠 견본(14)은 교수자 연수 덱에서, 「PART 구성 순서」와 견본 15~21은 수업 설계 교수자 연수 덱에서 보탰다. 견본 22~24는 화이트보드·시트·다른 아티팩트의 내용을 슬라이드로 옮길 때 쓰고, 견본 25~28은 피라미드·타임라인·역할 레인·선 그래프 같은 전문 도식에 쓴다.

## 쓰는 규칙

1. 덱의 `faces`에 G마켓 산스 세 파일을 패밀리 이름 `GmarketSansLight`·`GmarketSansMedium`·`GmarketSansBold`로 등록한다. `src`는 디자인 시스템을 설치한 경로(`project/ds/<folder>/fonts/GmarketSansTTF<굵기>.ttf`)다.
2. `section`의 기본 글꼴은 `GmarketSansMedium`이다. 굵게 쓸 요소에는 `font-family:'GmarketSansBold'`과 `font-weight:400`을 함께 지정한다. `<b>`나 `font-weight:700`은 쓰지 않는다(정적 폰트라 가짜 볼드가 생긴다).
3. 본문 슬라이드는 모두 견본 2의 골격을 쓴다. 바꾸는 곳은 `<!-- 본문 -->` 칸 하나뿐이다. 본문 칸 높이는 약 620px이다. 여백은 위 80 · 좌우 128 · 아래 128, 세로 간격은 32px다(2026-11-30 변경).
4. 한 슬라이드에서 강조색(#C9654D)은 한 곳에만 쓴다. 결론 라인의 핵심어 한 곳, 또는 카드·행 하나를 고른다.
5. 글자는 24px 아래로 쓰지 않는다.
6. 강조가 있는 표는 견본 6(블록형)으로 만든다. Slides는 표 칸의 배경·테두리·굵기를 표시하지 않으므로 `<table>`은 강조 없는 참고용 표(6-3)에만 쓴다.

## 색 대응표 (토큰 → Slides hex)

| 토큰 | hex | 토큰 | hex |
| --- | --- | --- | --- |
| surface | #FDFCFA | ink | #1F1D1B |
| surface-summary | #F2EEEA | ink-soft | #4A4540 |
| surface-divider | #E4DDD6 | muted | #6B655F |
| surface-dark | #1F1D1B | subtle | #8A837D |
| card | #F7F2EC | accent | #C9654D |
| card-alt | #ECE6E0 | accent-deep | #B0523C |
| tint | #FBEDE8 | line | #E2DCD6 |
| tint-strong | #F2DDD5 | line-strong | #B9AEA4 |
| on-dark | #F7F2EC | line-card | #D8CFC6 |
| on-dark-muted | #B9AEA4 | | |

## PART 구성 순서

실습이 있는 PART는 아래 순서로 장을 세운다. 같은 유형 견본이 두 장 연달아 나오지 않게 고른다. 실습 세부(프롬프트 원문·메뉴 경로·설정)는 워크북에 두고, 슬라이드에는 "무엇을 하는지"만 둔다.

| 순서 | 단계 | 장의 질문 | 쓰는 견본 |
| --- | --- | --- | --- |
| 1 | 디바이더 | 이 PART에서 무엇을 하나 | 9 (할 일 3줄을 "왜 / 어디서 / 어떻게" 개조식으로) |
| 2 | 지금의 불편 | 지금 어떻게 하고 있나 | 15 또는 16 |
| 3 | 실제 예 · 문제 | 무엇이 어긋나 있나 | 17 또는 14 |
| 4 | 무엇으로 | 어떤 기능으로 푸나 | 18 또는 3 |
| 5 | 장점 | 쓰면 무엇이 달라지나 | 19 |
| 6 | 방법 | 어떤 순서로 하나 | 20 |
| 7 | 실습 안내 | 지금 무엇을 하나 | 10 |

마무리는 정리(12 또는 21) → 오늘의 답(11) → Q&A(13) 순서다. 오늘의 답은 오프닝 질문과 같은 단어로 짝을 맞춘다.

## 1. 표지

왼쪽에는 제목, 오른쪽 688px에는 어두운 패널과 한 문장 메시지를 둔다.

```html
<section id="cover" data-transition="fade" style="background:#FDFCFA;color:#1F1D1B;font-family:'GmarketSansMedium', Arial, sans-serif;padding:128px;display:flex;flex-direction:column;justify-content:space-between">
<div style="position:absolute;left:1232px;top:0px;width:688px;height:1080px;background:#1F1D1B"></div>
<p style="position:absolute;left:1328px;top:384px;width:496px;font-size:26px;color:#B9AEA4">[패널 위 문장]</p>
<h2 style="position:absolute;left:1328px;top:470px;width:496px;font-family:'GmarketSansBold', Arial, sans-serif;font-weight:400;font-size:72px;line-height:1.25;color:#F7F2EC">[메시지 1행]<br>[메시지 2행]<br><span style="color:#C9654D">[메시지 강조행]</span></h2>
<p style="position:absolute;left:1328px;top:900px;width:496px;font-size:26px;color:#B9AEA4">[흐름: 글쓰기 → 레포트 → 에이전트]</p>
<div style="display:flex;flex-direction:column;gap:32px;width:1000px">
<div style="width:72px;height:6px;background:#C9654D"></div>
<p style="font-size:28px;color:#6B655F">[행사명]</p>
<h1 style="font-family:'GmarketSansBold', Arial, sans-serif;font-weight:400;font-size:112px;line-height:1.2;color:#1F1D1B">[제목 1행]<br>[제목 2행 앞부분] <span style="color:#C9654D">[핵심어]</span></h1>
</div>
<div style="display:flex;flex-direction:column;gap:12px;width:1000px">
<p style="font-family:'GmarketSansBold', Arial, sans-serif;font-weight:400;font-size:32px">홍순성 · HONGS LAB</p>
<p style="font-size:26px;color:#6B655F">[YYYY. MM. DD (요일)] · [장소]</p>
</div>
<aside>[발표자 노트]</aside>
</section>
```

## 2. 본문 골격 (모든 본문 슬라이드의 틀)

아이브로와 제목 블록, 본문, 결론 라인, 푸터 순서다. 본문 칸에는 아래 3~8번 패턴 중 하나를 넣는다.

```html
<section id="[id]" data-transition="fade" style="background:#FDFCFA;color:#1F1D1B;font-family:'GmarketSansMedium', Arial, sans-serif;padding:80px 128px 128px;display:flex;flex-direction:column;gap:32px">
<div style="display:flex;flex-direction:column;gap:16px">
<p style="font-size:24px;color:#C9654D">[NN]   [구역명]</p>
<h2 style="font-family:'GmarketSansBold', Arial, sans-serif;font-weight:400;font-size:56px;line-height:1.2">[한 문장 판단형 제목, ~다]</h2>
</div>
<div style="flex:1;display:flex;gap:24px">
<!-- 본문 -->
</div>
<p style="font-size:28px;color:#4A4540;border-top:2px solid #1F1D1B;padding-top:24px">[결론 문장 앞부분] <span style="color:#C9654D">[핵심어]</span>[결론 문장 뒷부분]</p>
<p style="position:absolute;left:128px;bottom:64px;width:1000px;font-size:24px;color:#8A837D">[Part 0N · 파트명]</p>
<p style="position:absolute;right:128px;bottom:64px;width:300px;font-size:24px;color:#8A837D;text-align:right">[NN] / [전체]</p>
<aside>[발표자 노트]</aside>
</section>
```

## 3. 본문 패턴 · 카드 3열

같은 무게의 항목 3개를 둔다. 4개면 `flex:1` 카드를 하나 더 넣는다.

```html
<div style="flex:1;display:flex;flex-direction:column;gap:14px;background:#F7F2EC;padding:36px">
<h3 style="font-family:'GmarketSansBold', Arial, sans-serif;font-weight:400;font-size:34px"><span style="color:#C9654D">01</span>  [카드 제목]</h3>
<p style="font-size:26px;line-height:1.5;color:#4A4540">[설명 1~2줄]</p>
<hr style="border-top:1px solid #D8CFC6">
<p style="font-size:24px;color:#C9654D">[라벨]</p>
<p style="font-size:26px;line-height:1.4">[값]</p>
</div>
```

강조 카드 하나만 다르게 둘 때는 `background:#FBEDE8;border:3px solid #C9654D`로 바꾼다.

## 4. 본문 패턴 · 흐름 칸 (요청 → 빠진 재료 → 결과)

본문 칸 `div`를 이 그리드로 바꾼다. 한 행이 칸 6개다.

```html
<div style="flex:1;display:grid;grid-template-columns:200px 1fr 40px 1fr 40px 1fr;gap:18px 16px;align-items:center">
<p style="font-size:24px;color:#8A837D">[열1 머리]</p><p style="font-size:24px;color:#8A837D">[열2 머리]</p><div></div><p style="font-size:24px;color:#C9654D">[열3 머리]</p><div></div><p style="font-size:24px;color:#8A837D">[열4 머리]</p>
<p style="font-family:'GmarketSansBold', Arial, sans-serif;font-weight:400;font-size:28px">[행 이름]</p>
<p style="font-size:26px;background:#F7F2EC;padding:22px 24px">[입력]</p>
<p style="font-size:24px;color:#B9AEA4;text-align:center">▶</p>
<p style="font-size:26px;color:#C9654D;border:2px dashed #C9654D;padding:20px 22px">[빠진 것]</p>
<p style="font-size:24px;color:#B9AEA4;text-align:center">▶</p>
<p style="font-size:26px;color:#4A4540;background:#E4DDD6;padding:22px 24px">[결과]</p>
</div>
```

## 5. 본문 패턴 · AI / 나 2단 띠

위 행은 AI가 하는 일(`card-alt`), 아래 행은 내 판단(accent 테두리)이다. 마지막 칸만 accent로 채운다.

```html
<div style="flex:1;display:grid;grid-template-columns:180px 1fr 1fr 1fr 1fr 1fr;gap:16px 16px;align-items:stretch">
<div></div>
<p style="font-family:'GmarketSansBold', Arial, sans-serif;font-weight:400;font-size:28px"><span style="color:#C9654D">1</span>  [단계] ▸</p>
<!-- 단계 머리 4개 더 -->
<p style="font-size:26px;line-height:1.4;color:#6B655F;align-self:center">AI가<br>돕는 작업</p>
<p style="font-size:26px;line-height:1.5;color:#4A4540;background:#ECE6E0;padding:28px 24px">[AI 작업]</p>
<!-- AI 작업 4개 더 -->
<p style="font-size:26px;line-height:1.4;color:#C9654D;align-self:center">내가<br>내리는 판단</p>
<p style="font-family:'GmarketSansBold', Arial, sans-serif;font-weight:400;font-size:28px;line-height:1.4;border:3px solid #C9654D;padding:28px 24px">[내 판단]</p>
<!-- 내 판단 3개 더 -->
<p style="font-family:'GmarketSansBold', Arial, sans-serif;font-weight:400;font-size:28px;line-height:1.4;color:#FDFCFA;background:#C9654D;border:3px solid #C9654D;padding:28px 24px">[마지막 판단]</p>
</div>
```

## 6. 본문 패턴 · 표 (블록형)

Slides는 표 칸(`td`·`th`)에 넣은 배경·테두리·굵기를 표시하지 않는다. 그래서 강조가 있는 표는 `<table>` 대신 `div` 블록으로 만든다. 본문 칸 `div`를 아래 블록으로 바꾼다.

| 칸 | 모양 |
| --- | --- |
| 머리 행 | 높이 60px, 채움 없음, 24px `subtle` |
| 강조 열 머리 | `accent` 채움, 흰 글자 Bold 26px |
| 행 라벨 열 | `surface-divider`(#E4DDD6) 채움, Bold 26px `ink` |
| 일반 칸 | `card`(#F7F2EC) 채움, 26px `ink-soft` |
| 강조 열 칸 | 흰 바탕(#FFFFFF), 2px `accent` 테두리, Bold 26px `ink` |

본문 행 높이는 84px, 두 줄이 들어가는 행은 104px로 둔다. 칸 사이는 가로 4px, 행 사이는 6px다. 강조 열은 한 열만 고른다. 열 너비는 `flex` 비율로 맞춘다.

```html
<div style="flex:1;display:flex;flex-direction:column;gap:6px">
<div style="height:60px;display:flex;gap:4px"><div style="flex:2;display:flex;align-items:center;padding:0px 24px"><p style="font-size:24px;color:#8A837D">[구분]</p></div><div style="flex:3;display:flex;align-items:center;padding:0px 24px"><p style="font-size:24px;color:#8A837D">[열]</p></div><div style="flex:3;display:flex;align-items:center;padding:0px 24px"><p style="font-size:24px;color:#8A837D">[열]</p></div><div style="flex:3;display:flex;align-items:center;padding:0px 24px;background:#C9654D"><p style="font-family:'GmarketSansBold', Arial, sans-serif;font-weight:400;font-size:26px;color:#FFFFFF">[강조 열]</p></div></div>
<div style="height:84px;display:flex;gap:4px"><div style="flex:2;display:flex;align-items:center;padding:0px 24px;background:#E4DDD6"><p style="font-family:'GmarketSansBold', Arial, sans-serif;font-weight:400;font-size:26px;line-height:1.25;color:#1F1D1B">[행 이름]</p></div><div style="flex:3;display:flex;align-items:center;padding:0px 24px;background:#F7F2EC"><p style="font-size:26px;line-height:1.25;color:#4A4540">[값]</p></div><div style="flex:3;display:flex;align-items:center;padding:0px 24px;background:#F7F2EC"><p style="font-size:26px;line-height:1.25;color:#4A4540">[값]</p></div><div style="flex:3;display:flex;align-items:center;padding:0px 22px;background:#FFFFFF;border:2px solid #C9654D"><p style="font-family:'GmarketSansBold', Arial, sans-serif;font-weight:400;font-size:26px;line-height:1.25;color:#1F1D1B">[강조 값]</p></div></div>
<!-- 같은 행 반복 -->
</div>
```

### 6-1. 변형 · 피할 말 / 쓸 말

대비 열 하나를 지운 말로 보인다. 피할 말 칸의 `p`에만 취소선과 `subtle` 색을 더하고, 쓸 말 열을 강조 열로 둔다.

```html
<div style="height:104px;display:flex;gap:4px"><div style="flex:2;display:flex;align-items:center;padding:0px 24px;background:#E4DDD6"><p style="font-family:'GmarketSansBold', Arial, sans-serif;font-weight:400;font-size:26px;line-height:1.25;color:#1F1D1B">[자료 종류]</p></div><div style="flex:3;display:flex;align-items:center;padding:0px 24px;background:#F7F2EC"><p style="font-size:26px;line-height:1.25;color:#4A4540;text-decoration:line-through #B9AEA4;color:#8A837D">[피할 말]</p></div><div style="flex:4;display:flex;align-items:center;padding:0px 22px;background:#FFFFFF;border:2px solid #C9654D"><p style="font-family:'GmarketSansBold', Arial, sans-serif;font-weight:400;font-size:26px;line-height:1.25;color:#1F1D1B">“[쓸 수 있는 말]”</p></div></div>
```

### 6-2. 변형 · 열 나눠 보여 주기

왼쪽 열을 먼저 보이고 질문한 뒤, 클릭하면 오른쪽 열이 나타난다. 표를 왼쪽 블록과 오른쪽 블록으로 나누고 오른쪽 블록에 `data-build-in="fade 1"`을 붙인다. 두 블록의 행 높이를 같게 두어야 행이 맞는다. 결론이 뒤집히는 행 하나는 라벨 칸을 `accent`로 채우고 값 칸을 `tint`로 둔다.

```html
<div style="flex:1;display:flex;gap:4px">
<div style="flex:5;display:flex;flex-direction:column;gap:6px">
<div style="height:56px;display:flex;gap:4px"><div style="flex:1;display:flex;align-items:center;padding:0px 24px"><p style="font-size:24px;color:#8A837D">[구분]</p></div><div style="flex:3;display:flex;align-items:center;padding:0px 24px"><p style="font-size:24px;color:#8A837D">[먼저 보일 열]</p></div></div>
<div style="height:84px;display:flex;gap:4px"><div style="flex:1;display:flex;align-items:center;padding:0px 24px;background:#E4DDD6"><p style="font-family:'GmarketSansBold', Arial, sans-serif;font-weight:400;font-size:26px;line-height:1.25;color:#1F1D1B">[행 이름]</p></div><div style="flex:3;display:flex;align-items:center;padding:0px 24px;background:#F7F2EC"><p style="font-size:26px;line-height:1.25;color:#4A4540">[값]</p></div></div>
<div style="height:84px;display:flex;gap:4px"><div style="flex:1;display:flex;align-items:center;padding:0px 24px;background:#C9654D"><p style="font-family:'GmarketSansBold', Arial, sans-serif;font-weight:400;font-size:26px;line-height:1.25;color:#FFFFFF">[결론 행]</p></div><div style="flex:3;display:flex;align-items:center;padding:0px 24px;background:#FBEDE8"><p style="font-size:26px;line-height:1.25;color:#4A4540">[값]</p></div></div>
</div>
<div data-build-in="fade 1" style="flex:5;display:flex;flex-direction:column;gap:6px">
<div style="height:56px;display:flex;gap:4px"><div style="flex:3;display:flex;align-items:center;padding:0px 24px;background:#C9654D"><p style="font-family:'GmarketSansBold', Arial, sans-serif;font-weight:400;font-size:26px;color:#FFFFFF">[나중에 보일 열]</p></div><div style="flex:2;display:flex;align-items:center;padding:0px 24px"><p style="font-size:24px;color:#8A837D">[위치]</p></div></div>
<div style="height:84px;display:flex;gap:4px"><div style="flex:3;display:flex;align-items:center;padding:0px 22px;background:#FFFFFF;border:2px solid #C9654D"><p style="font-family:'GmarketSansBold', Arial, sans-serif;font-weight:400;font-size:26px;line-height:1.25;color:#1F1D1B">[값]</p></div><div style="flex:2;display:flex;align-items:center;padding:0px 24px;background:#F7F2EC"><p style="font-size:26px;line-height:1.25;color:#4A4540">[위치]</p></div></div>
<div style="height:84px;display:flex;gap:4px"><div style="flex:3;display:flex;align-items:center;padding:0px 22px;background:#FFFFFF;border:2px solid #C9654D"><p style="font-family:'GmarketSansBold', Arial, sans-serif;font-weight:400;font-size:26px;line-height:1.25;color:#1F1D1B">[값]</p></div><div style="flex:2;display:flex;align-items:center;padding:0px 24px;background:#FBEDE8"><p style="font-size:26px;line-height:1.25;color:#4A4540">[위치]</p></div></div>
</div>
</div>
```

### 6-3. 강조 없는 참고용 표

강조가 필요 없는 표에만 `<table>`을 쓴다. 표는 항상 가로줄이 그어지고, 행 배경과 글자색만 반영된다.

```html
<table style="font-size:26px;color:#1F1D1B">
<tr style="background:#F7F2EC"><th style="width:16%;color:#8A837D;text-align:left">구분</th><th style="width:28%;text-align:left">[열]</th><th style="width:28%;text-align:left">[열]</th><th style="width:28%;text-align:left">[열]</th></tr>
<tr><td style="color:#6B655F">[행 이름]</td><td>[값]</td><td>[값]</td><td>[값]</td></tr>
</table>
```

## 7. 본문 패턴 · 막대 + 큰 숫자

왼쪽에 가로 막대, 오른쪽에 핵심 수치 하나를 둔다. 막대 길이는 `값% × 7.2px`(100% = 720px)로 계산한다. 강조할 막대 하나만 accent로 칠한다. 본문 칸 아래에 출처 줄을 붙인다.

```html
<div style="flex:1;display:flex;gap:64px;align-items:center">
<div style="flex:1;display:flex;flex-direction:column;gap:28px">
<p style="font-family:'GmarketSansBold', Arial, sans-serif;font-weight:400;font-size:26px">[차트 제목]</p>
<div style="display:flex;align-items:center;gap:20px"><p style="width:280px;font-size:24px;color:#4A4540;text-align:right">[항목]</p><div style="width:[길이]px;height:44px;background:#B9AEA4"></div><p style="font-family:'GmarketSansBold', Arial, sans-serif;font-weight:400;font-size:26px">[값]%</p></div>
<div style="display:flex;align-items:center;gap:20px"><p style="width:280px;font-size:24px;color:#C9654D;text-align:right">[강조 항목]</p><div style="width:[길이]px;height:44px;background:#C9654D"></div><p style="font-family:'GmarketSansBold', Arial, sans-serif;font-weight:400;font-size:26px;color:#C9654D">[값]%</p></div>
</div>
<div style="width:400px;display:flex;flex-direction:column;gap:20px">
<div style="width:72px;height:6px;background:#C9654D"></div>
<p style="font-family:'GmarketSansBold', Arial, sans-serif;font-weight:400;font-size:120px;line-height:1;color:#C9654D">[숫자]<span style="font-size:44px">[단위]</span></p>
<p style="font-size:26px;line-height:1.5;color:#4A4540">[해설 1행]<br>[해설 2행]</p>
</div>
</div>
<p style="font-size:24px;color:#8A837D">출처  [기관] · [자료명] ([발표일])</p>
```

## 8. 본문 패턴 · 2×2 매트릭스

권장 칸 하나(오른쪽 위)만 `tint`와 accent 테두리로 강조한다. 빈 칸은 점선으로 남긴다.

```html
<div style="flex:1;display:grid;grid-template-columns:200px 1fr 1fr;grid-template-rows:1fr 1fr auto;gap:16px 16px">
<p style="font-size:24px;line-height:1.4;color:#4A4540;align-self:center">[Y축 위]<br>↑</p>
<div style="display:flex;flex-direction:column;justify-content:center;gap:10px;background:#F7F2EC;padding:24px 32px"><p style="font-size:24px;color:#8A837D">[라벨]</p><h3 style="font-family:'GmarketSansBold', Arial, sans-serif;font-weight:400;font-size:32px">[칸 제목]</h3><p style="font-size:24px;color:#6B655F">[설명]</p></div>
<div style="display:flex;flex-direction:column;justify-content:center;gap:10px;background:#FBEDE8;border:3px solid #C9654D;padding:24px 32px"><p style="font-size:24px;color:#C9654D">[권장 라벨]</p><h3 style="font-family:'GmarketSansBold', Arial, sans-serif;font-weight:400;font-size:32px;color:#C9654D">[권장 칸 제목]</h3><p style="font-size:24px;color:#4A4540">[설명]</p></div>
<p style="font-size:24px;line-height:1.4;color:#8A837D;align-self:center">[Y축 아래]</p>
<div style="border:2px dashed #CECDCD"></div>
<div style="display:flex;flex-direction:column;justify-content:center;gap:10px;background:#F7F2EC;padding:24px 32px"><p style="font-size:24px;color:#8A837D">[라벨]</p><h3 style="font-family:'GmarketSansBold', Arial, sans-serif;font-weight:400;font-size:32px">[칸 제목]</h3><p style="font-size:24px;color:#6B655F">[설명]</p></div>
<div></div>
<p style="font-size:24px;color:#8A837D;text-align:center">[X축 왼쪽]</p>
<p style="font-size:24px;color:#4A4540;text-align:center">[X축 오른쪽] →</p>
</div>
```

## 9. 파트 디바이더

배경은 `surface-divider`다. 파트 번호, 질문형 제목, 할 일 3줄, 4칸 진행 막대로 구성한다. 진행 막대는 현재 파트만 accent로 칠한다.

```html
<section id="[id]" data-transition="fade" style="background:#E4DDD6;color:#1F1D1B;font-family:'GmarketSansMedium', Arial, sans-serif;padding:128px 128px 112px;display:flex;flex-direction:column;justify-content:end">
<p style="position:absolute;left:128px;top:250px;width:560px;font-family:'GmarketSansBold', Arial, sans-serif;font-weight:400;font-size:320px;line-height:1;color:#C9654D">[0N]</p>
<div style="position:absolute;left:780px;top:280px;width:1000px;display:flex;flex-direction:column;gap:28px">
<p style="font-size:26px;color:#C9654D;letter-spacing:2px">PART [0N][  ·  실습]</p>
<h2 style="font-family:'GmarketSansBold', Arial, sans-serif;font-weight:400;font-size:64px;line-height:1.3">[질문형 제목 1행,]<br>[질문형 제목 2행?]</h2>
<div style="width:64px;height:3px;background:#B9AEA4"></div>
<p style="font-size:28px;line-height:1.8;color:#6B655F">— [할 일 1]<br>— [할 일 2]<br>— [할 일 3]</p>
</div>
<div style="display:flex;gap:24px">
<div style="flex:1;display:flex;flex-direction:column;gap:14px"><div style="height:6px;background:#C9BFB5"></div><p style="font-size:24px;color:#8A837D">01  [파트명]</p></div>
<div style="flex:1;display:flex;flex-direction:column;gap:14px"><div style="height:6px;background:#C9654D"></div><p style="font-size:24px;color:#C9654D">02  [현재 파트명]</p></div>
<div style="flex:1;display:flex;flex-direction:column;gap:14px"><div style="height:6px;background:#C9BFB5"></div><p style="font-size:24px;color:#8A837D">03  [파트명]</p></div>
<div style="flex:1;display:flex;flex-direction:column;gap:14px"><div style="height:6px;background:#C9BFB5"></div><p style="font-size:24px;color:#8A837D">04  [파트명]</p></div>
</div>
<aside>[발표자 노트]</aside>
</section>
```

## 10. 실습 안내

본문 골격(2)의 본문 칸에 넣는다. 결론 라인은 “호출 문구는 <span>워크북</span>에 있다. 화면은 순서만 본다”로 고정한다.

```html
<div style="width:380px;display:flex;flex-direction:column;gap:18px;background:#F7F2EC;padding:36px">
<p style="font-size:24px;color:#8A837D">실습 시간</p>
<p style="font-family:'GmarketSansBold', Arial, sans-serif;font-weight:400;font-size:120px;line-height:1;color:#C9654D">[NN]<span style="font-size:40px">분</span></p>
<p style="font-size:24px;color:#4A4540;border:2px solid #4A4540;padding:6px 16px;text-align:center">[PART N STEP 1~N]</p>
<div style="flex:1"></div>
<p style="font-size:24px;color:#C9654D">막혔을 때</p>
<p style="font-size:24px;line-height:1.5;color:#4A4540">[대처 방법]</p>
</div>
<div style="flex:1;display:flex;flex-direction:column;gap:24px">
<p style="font-size:24px;color:#8A837D">지금 할 일</p>
<div style="display:flex;gap:12px;align-items:stretch">
<div style="flex:1;display:flex;flex-direction:column;gap:6px;background:#F7F2EC;padding:20px"><p style="font-size:24px;color:#C9654D">1</p><p style="font-family:'GmarketSansBold', Arial, sans-serif;font-weight:400;font-size:26px;line-height:1.3">[단계]</p></div>
<!-- 2, 3단계 같은 모양 -->
<div style="flex:1;display:flex;flex-direction:column;gap:6px;background:#C9654D;padding:20px"><p style="font-size:24px;color:#FBEDE8">4</p><p style="font-family:'GmarketSansBold', Arial, sans-serif;font-weight:400;font-size:26px;line-height:1.3;color:#FDFCFA">[마지막 단계]</p></div>
</div>
<div style="flex:1;display:flex;gap:24px">
<div style="flex:1;display:flex;flex-direction:column;gap:20px;border:2px solid #4A4540;padding:32px"><p style="font-size:24px;color:#8A837D">시작 전 확인</p><p style="font-size:26px;line-height:1.4">☐  [확인 항목]</p><p style="font-size:26px;line-height:1.4">☐  [확인 항목]</p></div>
<div style="flex:1;display:flex;flex-direction:column;gap:20px;background:#FBEDE8;border:2px solid #C9654D;padding:32px"><p style="font-size:24px;color:#C9654D">끝났을 때 받는 것</p><p style="font-family:'GmarketSansBold', Arial, sans-serif;font-weight:400;font-size:36px">[산출물]</p><p style="font-size:26px;color:#6B655F">[분량]</p></div>
</div>
</div>
```

## 11. 오늘의 답 (한 문장 슬라이드)

제목 블록 없이 아이브로만 두고, 76px 한 문장 아래에 확인 질문 3개를 놓는다. 결론 라인은 넣지 않는다.

```html
<section id="[id]" data-transition="fade" style="background:#FDFCFA;color:#1F1D1B;font-family:'GmarketSansMedium', Arial, sans-serif;padding:80px 128px 128px;display:flex;flex-direction:column;gap:32px">
<p style="font-size:24px;color:#C9654D">[NN]   오늘의 답</p>
<div style="flex:1;display:flex;flex-direction:column;justify-content:center;gap:72px">
<h2 style="font-family:'GmarketSansBold', Arial, sans-serif;font-weight:400;font-size:76px;line-height:1.35">[문장 1행,]<br><span style="color:#C9654D">[문장 2행]</span></h2>
<div style="display:flex;gap:40px">
<div style="flex:1;display:flex;flex-direction:column;gap:12px;border-top:3px solid #C9654D;padding:20px 0px 0px 0px"><p style="font-family:'GmarketSansBold', Arial, sans-serif;font-weight:400;font-size:28px;color:#C9654D">[항목]</p><p style="font-size:26px;line-height:1.5;color:#4A4540">[확인 질문]</p></div>
<!-- 항목 2개 더 -->
</div>
</div>
<p style="position:absolute;left:128px;bottom:64px;width:1000px;font-size:24px;color:#8A837D">마무리 · 오늘 남는 것</p>
<p style="position:absolute;right:128px;bottom:64px;width:300px;font-size:24px;color:#8A837D;text-align:right">[NN] / [전체]</p>
</section>
```

## 12. 정리

배경은 `surface-summary`다. 본문 골격(2)의 `section` 배경만 #F2EEEA로 바꾸고, 본문 칸에 아래 내용을 넣는다. 카드는 흰색(#FDFCFA)이다.

```html
<div style="flex:1;display:flex;flex-direction:column;gap:20px">
<p style="font-family:'GmarketSansBold', Arial, sans-serif;font-weight:400;font-size:28px;color:#FDFCFA;background:#C9654D;padding:20px 32px">01  [원칙 이름]      [원칙 한 줄]</p>
<div style="flex:1;display:flex;gap:20px">
<div style="flex:1;display:flex;flex-direction:column;gap:12px;background:#FDFCFA;padding:32px">
<h3 style="font-family:'GmarketSansBold', Arial, sans-serif;font-weight:400;font-size:32px"><span style="color:#C9654D">02</span>  [파트]</h3>
<p style="font-size:24px;color:#C9654D">오늘 만든 것</p>
<p style="font-family:'GmarketSansBold', Arial, sans-serif;font-weight:400;font-size:26px;line-height:1.4">[산출물]</p>
<div style="flex:1"></div>
<hr style="border-top:1px solid #E2DCD6">
<p style="font-size:24px;color:#8A837D">쓴 스킬·기준</p>
<p style="font-size:26px;line-height:1.4;color:#4A4540">[스킬]</p>
</div>
<!-- 카드 2개 더 -->
</div>
</div>
```

## 13. Q&A

배경은 `surface-dark`다. 큰 “Q&A”, 한 줄 메시지, 흰 카드 안 QR로 구성한다. QR 이미지는 덱에 올린 뒤 `/_blob/<id>`로 넣는다.

```html
<section id="[id]" data-transition="fade" style="background:#1F1D1B;color:#F7F2EC;font-family:'GmarketSansMedium', Arial, sans-serif;padding:128px;display:flex;align-items:center;gap:96px">
<div style="flex:1;display:flex;flex-direction:column;gap:36px">
<div style="width:72px;height:6px;background:#C9654D"></div>
<h1 style="font-family:'GmarketSansBold', Arial, sans-serif;font-weight:400;font-size:200px;line-height:1;color:#F7F2EC">Q&amp;A</h1>
<p style="font-size:36px;line-height:1.4;color:#E2DCD6">[메시지 앞부분] <span style="color:#C9654D">[핵심어]</span></p>
</div>
<div style="width:420px;display:flex;flex-direction:column;gap:20px;background:#FDFCFA;padding:36px">
<img src="/_blob/[QR id]" alt="[QR 설명]" style="width:348px;height:348px;object-fit:contain">
<p style="font-size:24px;color:#C9654D;letter-spacing:2px">OPEN CHAT</p>
<p style="font-family:'GmarketSansBold', Arial, sans-serif;font-weight:400;font-size:26px;color:#1F1D1B">[채널 이름]</p>
</div>
<p style="position:absolute;left:128px;bottom:64px;width:1000px;font-size:24px;color:#8A837D">홍순성 · HONGS LAB · sshong.com</p>
<aside>[발표자 노트]</aside>
</section>
```

## 14. 본문 패턴 · 문제 → 원인 → 해결 기준 띠

세 줄 띠를 위에서 아래로 쌓는다. 왼쪽 280px 칸에 번호와 이름을 두고, 띠 사이에 ▼를 둔다. 해결 기준 띠만 흰 바탕에 3px `accent` 테두리와 `accent` 채움 라벨로 강조한다. 클릭마다 한 줄씩 나타난다(`rise 1~3`). 원인 띠 오른쪽에 근거 수치를 둘 때는 `border-left:2px solid #E2DCD6` 칸(너비 440px)을 덧붙인다.

```html
<div style="flex:1;display:flex;flex-direction:column;gap:6px;justify-content:center">
<div data-build-in="rise 1" style="height:150px;display:flex;align-items:center;background:#F7F2EC"><div style="width:280px;height:100%;display:flex;flex-direction:column;justify-content:center;align-items:center;gap:6px;background:#E4DDD6"><p style="font-size:24px;color:#8A837D">01</p><p style="font-family:'GmarketSansBold', Arial, sans-serif;font-weight:400;font-size:36px;color:#4A4540">문제</p></div><p style="flex:1;font-size:32px;line-height:1.3;padding:0px 48px">[무엇이 일어나는가]</p></div>
<p style="width:280px;font-size:24px;line-height:1;color:#B9AEA4;text-align:center">▼</p>
<div data-build-in="rise 2" style="height:150px;display:flex;align-items:center;background:#F7F2EC"><div style="width:280px;height:100%;display:flex;flex-direction:column;justify-content:center;align-items:center;gap:6px;background:#E4DDD6"><p style="font-size:24px;color:#8A837D">02</p><p style="font-family:'GmarketSansBold', Arial, sans-serif;font-weight:400;font-size:36px;color:#4A4540">원인</p></div><p style="flex:1;font-size:32px;line-height:1.3;padding:0px 48px">[왜 일어나는가]</p></div>
<p style="width:280px;font-size:24px;line-height:1;color:#B9AEA4;text-align:center">▼</p>
<div data-build-in="rise 3" style="height:150px;display:flex;align-items:center;background:#FFFFFF;border:3px solid #C9654D"><div style="width:280px;height:100%;display:flex;flex-direction:column;justify-content:center;align-items:center;gap:6px;background:#C9654D"><p style="font-size:24px;color:#FBEDE8">03</p><p style="font-family:'GmarketSansBold', Arial, sans-serif;font-weight:400;font-size:36px;color:#FFFFFF">해결 기준</p></div><p style="flex:1;font-size:32px;line-height:1.3;padding:0px 48px;font-family:'GmarketSansBold', Arial, sans-serif;font-weight:400">[무엇을 보고 멈출 곳을 정하는가]</p></div>
</div>
```

## 15. 본문 패턴 · 지금의 방식 두 칸

PART 도입의 "지금 어떻게 하고 있나" 장이다. 두 칸에 방식 이름, 하는 일 3줄, "그러면" 결과 한 줄을 둔다. 문제가 더 큰 쪽 칸을 강조 칸으로 둔다. 견본 문구는 수업 설계 교수자 연수 덱 예시다. 15~21번 모두 같다.

```html
<div style="flex:1;display:flex;gap:28px"><div style="flex:1;display:flex;flex-direction:column;gap:18px;background:#F7F2EC;padding:36px 40px">
<p style="font-size:24px;line-height:1.4;color:#8A837D">방식 1</p><p style="font-family:'GmarketSansBold', Arial, sans-serif;font-weight:400;font-size:36px;line-height:1.3;color:#1F1D1B">혼자 쓴다</p>
<div style="display:flex;flex-direction:column;gap:10px"><p style="font-size:26px;line-height:1.5;color:#4A4540;word-break:keep-all">— 빈 문서에서 첫 문장부터 시작한다</p><p style="font-size:26px;line-height:1.5;color:#4A4540;word-break:keep-all">— 실을 곳마다 분량·문체를 다시 찾아본다</p><p style="font-size:26px;line-height:1.5;color:#4A4540;word-break:keep-all">— 마감 직전에 몰아서 쓴다</p></div>
<div style="border-top:1px solid #D8CFC6;margin-top:auto"></div>
<p style="font-size:24px;line-height:1.4;color:#8A837D">그러면</p><p style="font-family:'GmarketSansBold', Arial, sans-serif;font-weight:400;font-size:28px;line-height:1.4;color:#1F1D1B">마감에 쫓기고 매번 같은 고민을 반복한다</p></div><div style="flex:1;display:flex;flex-direction:column;gap:18px;background:#FBEDE8;border:3px solid #C9654D;padding:36px 40px">
<p style="font-size:24px;line-height:1.4;color:#C9654D">방식 2</p><p style="font-family:'GmarketSansBold', Arial, sans-serif;font-weight:400;font-size:36px;line-height:1.3;color:#1F1D1B">채팅에 맡긴다</p>
<div style="display:flex;flex-direction:column;gap:10px"><p style="font-size:26px;line-height:1.5;color:#4A4540;word-break:keep-all">— "학보 칼럼 써 줘" 한 줄로 요청한다</p><p style="font-size:26px;line-height:1.5;color:#4A4540;word-break:keep-all">— 주제와 사례까지 AI가 정한다</p><p style="font-size:26px;line-height:1.5;color:#4A4540;word-break:keep-all">— 고칠 때마다 독자·분량을 다시 설명한다</p></div>
<div style="border-top:1px solid #D8CFC6;margin-top:auto"></div>
<p style="font-size:24px;line-height:1.4;color:#8A837D">그러면</p><p style="font-family:'GmarketSansBold', Arial, sans-serif;font-weight:400;font-size:28px;line-height:1.4;color:#B0523C">누가 써도 같은 칼럼이 나온다</p></div></div>
```

## 16. 본문 패턴 · 쌓임 → 막힘

"가지고 있는데 쓰지 못한다"를 보여 준다. 위 띠에 쌓인 것(파일 칩), 가운데 "그런데" 한 줄, 아래 ✕ 카드 3개로 막힌 일을 둔다.

```html
<div style="flex:1;display:flex;flex-direction:column;gap:22px"><div style="flex:none;display:flex;flex-direction:column;gap:14px;background:#F7F2EC;padding:28px 32px"><div style="display:flex;align-items:baseline;gap:20px"><p style="font-size:24px;line-height:1.4;color:#8A837D">가지고 있는 것</p><p style="font-family:'GmarketSansBold', Arial, sans-serif;font-weight:400;font-size:28px;line-height:1.4;color:#1F1D1B">한 학기 15주, 매주 쌓이는 강의 녹화</p></div><div style="display:flex;gap:8px"><div style="flex:1;height:96px;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:4px;background:#FFFFFF;border:2px solid #D8CFC4"><p style="font-family:'GmarketSansBold', Arial, sans-serif;font-weight:400;font-size:24px;color:#C9654D">01</p><p style="font-size:16px;color:#6B635B">녹화</p></div><!-- 칩을 주차 수만큼 반복 --></div></div><div style="flex:none;display:flex;align-items:center;gap:16px"><p style="font-size:24px;line-height:1.4;color:#C9654D">그런데</p><p style="font-size:26px;line-height:1.5;color:#4A4540">소리로만 남아 있어 아래 세 가지를 하지 못한다</p></div><div style="flex:1;display:flex;gap:20px"><div style="flex:1;display:flex;align-items:center;gap:24px;padding:0 32px;background:#FBEDE8;border:3px solid #C9654D"><p style="font-family:'GmarketSansBold', Arial, sans-serif;font-weight:400;font-size:56px;line-height:1;color:#C9654D">✕</p><div style="display:flex;flex-direction:column;gap:8px"><p style="font-family:'GmarketSansBold', Arial, sans-serif;font-weight:400;font-size:28px;line-height:1.4;color:#1F1D1B;word-break:keep-all">대목 찾기</p><p style="font-size:26px;line-height:1.5;color:#4A4540;word-break:keep-all">처음부터 다시 재생해야 한다</p></div></div><!-- 같은 ✕ 카드 2개 더 --></div></div>
```

## 17. 본문 패턴 · 말과 화면 대조

실제로 어긋난 예를 보여 준다. 왼쪽 말풍선(한 말·원문), 가운데 ≠, 오른쪽 화면 모형(슬라이드·문서)을 두고, 어긋난 단어만 `tint-strong` 바탕에 `accent-deep` 글자로 표시한다. 아래 두 칸은 원인과 해결 기준이다. 이 패턴을 쓰면 결론 라인은 넣지 않는다.

```html
<div style="flex:1;display:flex;flex-direction:column;gap:22px"><div style="flex:1;display:flex;align-items:center;gap:28px"><div style="flex:1;height:100%;display:flex;flex-direction:column;gap:14px"><p style="font-size:24px;line-height:1.4;color:#8A837D">강의에서 한 말 · 전사문 00:31–01:30</p><div style="flex:1;display:flex;flex-direction:column;justify-content:center;gap:16px;background:#FFFFFF;border:3px solid #1F1D1B;border-radius:28px;padding:32px 44px"><p style="font-family:'GmarketSansBold', Arial, sans-serif;font-weight:400;font-size:40px;line-height:1.4;word-break:keep-all">“<span style="background:#F2DDD5;color:#B0523C;padding:0 6px">한 시점</span>의 좌석 점유율 50%”</p><p style="font-size:26px;line-height:1.5;color:#4A4540;word-break:keep-all">특정 시점의 값이라 평균으로 넓히지 않는다</p></div></div><p style="font-family:'GmarketSansBold', Arial, sans-serif;font-weight:400;font-size:72px;color:#C9654D">≠</p><div style="flex:1;height:100%;display:flex;flex-direction:column;gap:14px"><p style="font-size:24px;line-height:1.4;color:#8A837D">슬라이드 3장 · 화면에 남은 문장</p><div style="flex:1;display:flex;flex-direction:column;background:#FFFFFF;border:2px solid #D8CFC6;box-shadow:0 6px 0 #E2DCD6"><div style="height:14px;background:#1F1D1B"></div><div style="flex:1;display:flex;flex-direction:column;justify-content:center;gap:16px;padding:28px 44px"><p style="font-size:24px;line-height:1.4;color:#8A837D">공간 이용 현황</p><p style="font-family:'GmarketSansBold', Arial, sans-serif;font-weight:400;font-size:40px;line-height:1.4;word-break:keep-all">A실 <span style="background:#F2DDD5;color:#B0523C;padding:0 6px">평균</span> 좌석 점유율 50%</p></div></div></div></div><div style="flex:none;display:flex;gap:16px"><div style="flex:1;display:flex;align-items:center;gap:20px;background:#F7F2EC;padding:22px 32px"><p style="font-size:24px;line-height:1.4;color:#8A837D;flex:none">원인</p><p style="font-size:26px;line-height:1.5;color:#4A4540;word-break:keep-all">슬라이드는 요약하며 조건을 빼고, 녹음은 다시 듣지 않는다</p></div><div style="flex:1;display:flex;align-items:center;gap:20px;background:#FBEDE8;border:3px solid #C9654D;padding:22px 32px"><p style="font-size:24px;line-height:1.4;color:#C9654D;flex:none">해결 기준</p><p style="font-size:26px;line-height:1.5;color:#4A4540;word-break:keep-all">녹음을 전사해 대조하고, 고칠 곳은 교수자가 고른다</p></div></div></div>
```

## 18. 본문 패턴 · 설명 + 프롬프트 박스

왼쪽 640px에 세 줄 설명, 오른쪽에 실제로 넣는 프롬프트를 어두운 박스로 둔다. 화면 캡처를 보일 때는 오른쪽 박스 자리에 `img`(object-fit:contain, position:absolute로 칸 안에 고정)를 둔다. 프롬프트는 3~4줄까지만 둔다. 더 길면 워크북으로 보낸다.

```html
<div style="flex:1;display:flex;gap:40px;min-height:0"><div style="width:640px;display:flex;flex-direction:column;gap:14px"><div style="flex:1;display:flex;align-items:center;gap:20px;padding:0 28px;background:#F7F2EC;border-left:6px solid #D8CFC6"><p style="font-family:'GmarketSansBold', Arial, sans-serif;font-weight:400;font-size:40px;color:#C9654D;width:44px">1</p><div style="display:flex;flex-direction:column;gap:6px"><p style="font-family:'GmarketSansBold', Arial, sans-serif;font-weight:400;font-size:28px;line-height:1.4;color:#1F1D1B;word-break:keep-all">내 폴더의 녹음</p><p style="font-size:26px;line-height:1.5;color:#4A4540;word-break:keep-all">mp3·녹화 파일을 그대로 둔다</p></div></div><!-- 같은 줄 2개 더 (강조 줄은 border-left 색만 #C9654D) --></div><div style="flex:1;display:flex;flex-direction:column;background:#1F1D1B"><div style="height:64px;flex:none;display:flex;align-items:center;justify-content:space-between;padding:0 32px;border-bottom:1px solid #4A4540"><p style="font-family:'GmarketSansBold', Arial, sans-serif;font-weight:400;font-size:24px;color:#F2DDD5">전사 프롬프트</p><p style="font-size:24px;color:#B9AEA4">워크북 PART 4 STEP 1</p></div><div style="flex:1;display:flex;flex-direction:column;justify-content:center;gap:14px;padding:0 40px"><p style="font-size:26px;line-height:1.5;color:#FDFCFA;word-break:keep-all">이 폴더의 강의 녹음(mp3)을 한국어로 전사해줘.</p><p style="font-size:26px;line-height:1.5;color:#FDFCFA;word-break:keep-all">타임스탬프가 붙은 txt 파일로 같은 폴더에 저장해줘.</p><p style="font-size:26px;line-height:1.5;color:#FDFCFA;word-break:keep-all">들리지 않은 부분은 지어 쓰지 말고 [확인 필요]로 표시해줘.</p></div></div></div>
```

## 19. 본문 패턴 · 장점 카드 4장 (검은 띠)

"쓰면 무엇이 달라지나" 장이다. 위 검은 띠에 기능 이름과 한 줄 정의를 두고, 아래 카드 4장에 번호·제목·설명을 둔다. 카드 제목은 동사로 끝나는 8자 안팎으로 쓴다.

```html
<div style="flex:1;display:flex;flex-direction:column;gap:24px">
<div style="height:76px;flex:none;display:flex;align-items:center;gap:32px;background:#1F1D1B;padding:0 36px"><p style="font-size:24px;line-height:1.4;color:#C9654D">스킬</p><p style="font-family:'GmarketSansBold', Arial, sans-serif;font-weight:400;font-size:32px;color:#FDFCFA">칼럼 쓰는 순서와 기준을 담은 폴더 하나</p></div>
<div style="flex:1;display:flex;gap:20px"><div style="flex:1;display:flex;flex-direction:column;background:#F7F2EC;border-top:8px solid #C9654D;padding:40px 32px;gap:20px"><p style="font-family:'GmarketSansBold', Arial, sans-serif;font-weight:400;font-size:64px;line-height:1;color:#C9654D">01</p><p style="font-family:'GmarketSansBold', Arial, sans-serif;font-weight:400;font-size:36px;line-height:1.3;color:#1F1D1B;word-break:keep-all">기준 설명이 필요 없다</p><div style="border-top:1px solid #D8CFC6"></div><p style="font-size:26px;line-height:1.5;color:#4A4540;word-break:keep-all">실을 곳 3종의 독자·분량·문체가 스킬에 들어 있다</p></div><!-- 같은 카드 3개 더 (02~04) --></div>
</div>
```

## 20. 본문 패턴 · 두 줄 4단계 흐름

"어떤 순서로 하나" 장이다. 왼쪽 검은 칸에 줄 이름(설치·작업, 전사·갱신)을 두고 4단계를 ▶로 잇는다. 줄마다 4단계 칸만 강조한다. 아래 한 줄에 주의 사항과 메뉴 이름 안내를 둔다.

```html
<div style="flex:1;display:flex;flex-direction:column;gap:20px"><div style="flex:1;display:flex;gap:12px;align-items:stretch"><div style="width:150px;display:flex;align-items:center;justify-content:center;background:#1F1D1B"><p style="font-family:'GmarketSansBold', Arial, sans-serif;font-weight:400;font-size:30px;color:#FDFCFA">전사</p></div><div style="flex:1;display:flex;flex-direction:column;justify-content:center;gap:10px;padding:0 26px;background:#F7F2EC"><p style="font-size:24px;color:#C9654D">1</p><p style="font-family:'GmarketSansBold', Arial, sans-serif;font-weight:400;font-size:28px;line-height:1.4;color:#1F1D1B;word-break:keep-all">앱 열기</p><p style="font-size:24px;line-height:1.4;color:#4A4540;word-break:keep-all">클로드 데스크톱 앱을 실행한다</p></div><p style="font-size:28px;color:#B9AEA4;align-self:center">▶</p><!-- 2·3단계 같은 칸과 ▶ 반복 --><div style="flex:1;display:flex;flex-direction:column;justify-content:center;gap:10px;padding:0 26px;background:#FBEDE8;border:3px solid #C9654D"><p style="font-size:24px;color:#C9654D">4</p><p style="font-family:'GmarketSansBold', Arial, sans-serif;font-weight:400;font-size:28px;line-height:1.4;color:#1F1D1B;word-break:keep-all">전사문 저장</p><p style="font-size:24px;line-height:1.4;color:#4A4540;word-break:keep-all">같은 폴더에 txt 파일이 생긴다</p></div></div><!-- 둘째 줄: 같은 구조로 줄 이름과 단계만 바꿔 반복 --><p style="font-size:24px;line-height:1.4;color:#8A837D">[주의 사항] · 메뉴 이름은 화면에 따라 다르다</p></div>
```

## 21. 정리표 (PART별 4칸)

정리 슬라이드(12)의 표 변형이다. 배경은 `surface-summary`다. PART마다 넣은 재료 · 쓴 기능 · 받은 결과 · 교수자가 한 일을 한 행에 두고, 마지막 열만 강조한다. 이 열이 다음 장 "오늘의 답"(11)으로 이어진다.

```html
<div style="flex:1;display:flex;flex-direction:column;gap:10px"><div style="display:grid;grid-template-columns:330px 1fr 1fr 1fr 300px;gap:8px"><p style="font-size:24px;color:#8A837D;padding:0 24px">PART</p><p style="font-size:24px;color:#8A837D;padding:0 24px">넣은 재료</p><p style="font-size:24px;color:#8A837D;padding:0 24px">쓴 기능</p><p style="font-size:24px;color:#8A837D;padding:0 24px">받은 결과</p><p style="font-size:24px;color:#B0523C;padding:0 24px">교수자가 한 일</p></div><div style="flex:1;display:grid;grid-template-columns:330px 1fr 1fr 1fr 300px;gap:8px"><div style="display:flex;flex-direction:column;justify-content:center;gap:4px;background:#1F1D1B;padding:0 24px"><p style="font-family:'GmarketSansBold', Arial, sans-serif;font-weight:400;font-size:30px;color:#F2DDD5">02</p><p style="font-family:'GmarketSansBold', Arial, sans-serif;font-weight:400;font-size:24px;color:#FDFCFA;word-break:keep-all">[PART 이름]</p></div><div style="display:flex;align-items:center;background:#FFFFFF;padding:0 24px"><p style="font-size:26px;line-height:1.5;color:#4A4540;word-break:keep-all">[넣은 재료]</p></div><div style="display:flex;align-items:center;background:#FFFFFF;padding:0 24px"><p style="font-size:26px;line-height:1.5;color:#4A4540;word-break:keep-all">[쓴 기능]</p></div><div style="display:flex;align-items:center;background:#FFFFFF;padding:0 24px"><p style="font-size:26px;line-height:1.5;color:#4A4540;word-break:keep-all">[받은 결과]</p></div><div style="display:flex;align-items:center;background:#FBEDE8;border:3px solid #C9654D;padding:0 24px"><p style="font-family:'GmarketSansBold', Arial, sans-serif;font-weight:400;font-size:28px;line-height:1.4;color:#B0523C;word-break:keep-all">[교수자가 한 일]</p></div></div><!-- 같은 행을 PART 수만큼 반복 --></div>
```

## 22. 본문 패턴 · 이미지 한 장 (화이트보드·화면 캡처)

화이트보드, 다른 아티팩트 화면, 도구 캡처처럼 이미 만든 그림을 한 장 보여 준다. 이미지는 먼저 업로드하고, 받은 주소(`/_blob/<id>`)를 `src`에 넣는다. 그림은 `object-fit:contain`으로 칸 안에 맞추고, 칸 바탕은 `card`(#F7F2EC)로 둔다. 이미지 칸 아래에는 무엇을 캡처했는지 밝히는 출처 줄을 둔다. 그림 안 글자가 24px보다 작아 보이면 그림을 잘라 두 장으로 나눈다. 원본이 바뀌면 이미지를 다시 내보내 바꾼다.

```html
<div style="flex:1;display:flex;flex-direction:column;gap:16px;min-height:0">
<div style="flex:1;position:relative;background:#F7F2EC">
<img src="[업로드한 이미지 주소]" alt="[그림 설명 한 줄]" style="position:absolute;left:24px;top:24px;width:1616px;height:432px;object-fit:contain">
</div>
<p style="font-size:24px;color:#8A837D">출처  [아티팩트·도구 이름] · [화면 이름] ([캡처일])</p>
</div>
```

## 23. 본문 패턴 · 도식 (하나 → 세 갈래 → 하나)

화이트보드에 그린 흐름을 Slides 도형과 연결선으로 다시 그린다. 그림이 아니라 상자와 선이므로 슬라이드에서 글자와 위치를 바로 고칠 수 있다. 왼쪽 입력 하나가 가운데 세 갈래로 나뉘고 오른쪽 결과 하나로 모인다. 상자는 `card`, 결과 상자 하나만 `tint` 채움과 `accent` 테두리로 강조한다. 선은 `line-strong`(#B9AEA4) 3px다. 단계가 한 줄로 이어지기만 하면 이 견본 대신 흐름 칸(4)을 쓴다. 상자를 더 늘리면 연결선까지 합해 고정 요소가 24개를 넘지 않게 한다.

상자 좌표(왼쪽, 위, 너비, 높이): 입력 0,195,320,130 / 갈래1 672,0,320,130 / 갈래2 672,195,320,130 / 갈래3 672,390,320,130 / 결과 1344,195,320,130. 연결선은 상자 가장자리 가운데에서 시작해 x 496과 x 1168의 세로 줄기에서 나뉘고 모인다.

```html
<div style="position:relative;width:1664px;height:520px;flex:none">
<div style="position:absolute;left:0px;top:195px;width:320px;height:130px;box-sizing:border-box;display:flex;flex-direction:column;justify-content:center;gap:6px;padding:0 28px;background:#F7F2EC"><p style="font-size:24px;color:#8A837D">[입력 라벨]</p><p style="font-family:'GmarketSansBold', Arial, sans-serif;font-weight:400;font-size:28px;line-height:1.3;color:#1F1D1B">[입력]</p></div>
<div style="position:absolute;left:672px;top:0px;width:320px;height:130px;box-sizing:border-box;display:flex;flex-direction:column;justify-content:center;gap:6px;padding:0 28px;background:#F7F2EC"><p style="font-size:24px;color:#8A837D">[갈래 라벨 1]</p><p style="font-family:'GmarketSansBold', Arial, sans-serif;font-weight:400;font-size:28px;line-height:1.3;color:#1F1D1B">[갈래 1]</p></div>
<div style="position:absolute;left:672px;top:195px;width:320px;height:130px;box-sizing:border-box;display:flex;flex-direction:column;justify-content:center;gap:6px;padding:0 28px;background:#F7F2EC"><p style="font-size:24px;color:#8A837D">[갈래 라벨 2]</p><p style="font-family:'GmarketSansBold', Arial, sans-serif;font-weight:400;font-size:28px;line-height:1.3;color:#1F1D1B">[갈래 2]</p></div>
<div style="position:absolute;left:672px;top:390px;width:320px;height:130px;box-sizing:border-box;display:flex;flex-direction:column;justify-content:center;gap:6px;padding:0 28px;background:#F7F2EC"><p style="font-size:24px;color:#8A837D">[갈래 라벨 3]</p><p style="font-family:'GmarketSansBold', Arial, sans-serif;font-weight:400;font-size:28px;line-height:1.3;color:#1F1D1B">[갈래 3]</p></div>
<div style="position:absolute;left:1344px;top:195px;width:320px;height:130px;box-sizing:border-box;display:flex;flex-direction:column;justify-content:center;gap:6px;padding:0 28px;background:#FBEDE8;border:3px solid #C9654D"><p style="font-size:24px;color:#B0523C">[결과 라벨]</p><p style="font-family:'GmarketSansBold', Arial, sans-serif;font-weight:400;font-size:28px;line-height:1.3;color:#B0523C">[결과]</p></div>
<x-connector x1="320" y1="260" x2="496" y2="260" head="none" style="color:#B9AEA4;border-width:3px"></x-connector>
<x-connector x1="496" y1="260" x2="496" y2="65" head="none" style="color:#B9AEA4;border-width:3px"></x-connector>
<x-connector x1="496" y1="65" x2="672" y2="65" style="color:#B9AEA4;border-width:3px"></x-connector>
<x-connector x1="496" y1="260" x2="672" y2="260" style="color:#B9AEA4;border-width:3px"></x-connector>
<x-connector x1="496" y1="260" x2="496" y2="455" head="none" style="color:#B9AEA4;border-width:3px"></x-connector>
<x-connector x1="496" y1="455" x2="672" y2="455" style="color:#B9AEA4;border-width:3px"></x-connector>
<x-connector x1="992" y1="65" x2="1168" y2="65" head="none" style="color:#B9AEA4;border-width:3px"></x-connector>
<x-connector x1="1168" y1="65" x2="1168" y2="260" head="none" style="color:#B9AEA4;border-width:3px"></x-connector>
<x-connector x1="992" y1="455" x2="1168" y2="455" head="none" style="color:#B9AEA4;border-width:3px"></x-connector>
<x-connector x1="1168" y1="455" x2="1168" y2="260" head="none" style="color:#B9AEA4;border-width:3px"></x-connector>
<x-connector x1="992" y1="260" x2="1168" y2="260" head="none" style="color:#B9AEA4;border-width:3px"></x-connector>
<x-connector x1="1168" y1="260" x2="1344" y2="260" style="color:#B9AEA4;border-width:3px"></x-connector>
</div>
```

## 24. 본문 패턴 · 시트 요약 (큰 숫자 3개 + 표)

엑셀·시트에서 핵심 수치 세 개를 위 카드에, 근거 행 두세 개를 아래 표에 둔다. 값은 덱을 만들 때 시트에서 옮겨 적은 숫자로 고정된다. 시트가 바뀌면 숫자를 다시 옮긴다. 강조는 위 카드 하나의 숫자에만 쓴다. 그래서 아래 표에는 강조 열을 두지 않고 행 라벨·일반 칸만 쓴다. 숫자 단위는 숫자 옆에 작게 붙인다. 출처 줄에는 시트 이름과 기준일을 적는다.

```html
<div style="flex:1;display:flex;flex-direction:column;gap:24px">
<div style="display:flex;gap:24px">
<div style="flex:1;display:flex;flex-direction:column;gap:8px;background:#F7F2EC;padding:24px 32px"><p style="font-size:24px;color:#8A837D">[지표 1]</p><p style="font-family:'GmarketSansBold', Arial, sans-serif;font-weight:400;font-size:120px;line-height:1;color:#1F1D1B">[숫자]<span style="font-size:44px">[단위]</span></p></div>
<div style="flex:1;display:flex;flex-direction:column;gap:8px;background:#F7F2EC;padding:24px 32px"><p style="font-size:24px;color:#8A837D">[지표 2]</p><p style="font-family:'GmarketSansBold', Arial, sans-serif;font-weight:400;font-size:120px;line-height:1;color:#1F1D1B">[숫자]<span style="font-size:44px">[단위]</span></p></div>
<div style="flex:1;display:flex;flex-direction:column;gap:8px;background:#FBEDE8;padding:24px 32px"><p style="font-size:24px;color:#B0523C">[강조 지표]</p><p style="font-family:'GmarketSansBold', Arial, sans-serif;font-weight:400;font-size:120px;line-height:1;color:#C9654D">[숫자]<span style="font-size:44px">[단위]</span></p></div>
</div>
<div style="flex:1;display:flex;flex-direction:column;gap:6px">
<div style="height:60px;display:flex;gap:4px"><div style="flex:2;display:flex;align-items:center;padding:0px 24px"><p style="font-size:24px;color:#8A837D">[구분]</p></div><div style="flex:3;display:flex;align-items:center;padding:0px 24px"><p style="font-size:24px;color:#8A837D">[열]</p></div><div style="flex:3;display:flex;align-items:center;padding:0px 24px"><p style="font-size:24px;color:#8A837D">[열]</p></div><div style="flex:3;display:flex;align-items:center;padding:0px 24px"><p style="font-size:24px;color:#8A837D">[열]</p></div></div>
<div style="height:84px;display:flex;gap:4px"><div style="flex:2;display:flex;align-items:center;padding:0px 24px;background:#E4DDD6"><p style="font-family:'GmarketSansBold', Arial, sans-serif;font-weight:400;font-size:26px;line-height:1.25;color:#1F1D1B">[행 이름]</p></div><div style="flex:3;display:flex;align-items:center;padding:0px 24px;background:#F7F2EC"><p style="font-size:26px;line-height:1.25;color:#4A4540">[값]</p></div><div style="flex:3;display:flex;align-items:center;padding:0px 24px;background:#F7F2EC"><p style="font-size:26px;line-height:1.25;color:#4A4540">[값]</p></div><div style="flex:3;display:flex;align-items:center;padding:0px 24px;background:#F7F2EC"><p style="font-size:26px;line-height:1.25;color:#4A4540">[값]</p></div></div>
<!-- 같은 행 1~2개 반복 -->
</div>
<p style="font-size:24px;color:#8A837D">출처  [시트 이름] · [탭 이름] ([기준일])</p>
</div>
```

## 25. 본문 패턴 · 단계 피라미드

단계가 쌓여 올라가는 구조(활용 수준, 역량 단계, 우선순위)를 보여 준다. 위로 갈수록 폭이 좁아지는 띠 4개를 가운데 정렬로 쌓는다. 띠 너비는 위에서부터 720 · 1040 · 1360 · 1664px이고 높이는 112px이다. 아래 띠일수록 진하게(`card` → `card-alt` → `surface-divider`) 칠하고, 정점 띠 하나만 `accent`로 채운다. 띠 안에는 단계 라벨 · 단계명(Bold 30px) · 한 줄 설명(24px)을 한 줄로 둔다. 정점 띠의 설명은 18자 안팎까지만 쓴다. 더 길면 띠 너비를 줄이지 말고 설명을 줄인다. 단계가 3개면 맨 아래 띠를 빼고, 5개 이상이면 세로 단계 흐름으로 바꾼다.

```html
<div style="flex:1;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:12px">
<div style="width:720px;height:112px;flex:none;display:flex;align-items:center;justify-content:center;gap:28px;background:#C9654D"><p style="font-size:24px;color:#F2DDD5">[4단계]</p><p style="font-family:'GmarketSansBold', Arial, sans-serif;font-weight:400;font-size:30px;color:#FFFFFF">[정점 단계]</p><p style="font-size:24px;color:#FBEDE8">[한 줄 설명]</p></div>
<div style="width:1040px;height:112px;flex:none;display:flex;align-items:center;justify-content:center;gap:28px;background:#F7F2EC"><p style="font-size:24px;color:#8A837D">[3단계]</p><p style="font-family:'GmarketSansBold', Arial, sans-serif;font-weight:400;font-size:30px;color:#1F1D1B">[단계명]</p><p style="font-size:24px;color:#4A4540">[한 줄 설명]</p></div>
<div style="width:1360px;height:112px;flex:none;display:flex;align-items:center;justify-content:center;gap:28px;background:#ECE6E0"><p style="font-size:24px;color:#8A837D">[2단계]</p><p style="font-family:'GmarketSansBold', Arial, sans-serif;font-weight:400;font-size:30px;color:#1F1D1B">[단계명]</p><p style="font-size:24px;color:#4A4540">[한 줄 설명]</p></div>
<div style="width:1664px;height:112px;flex:none;display:flex;align-items:center;justify-content:center;gap:28px;background:#E4DDD6"><p style="font-size:24px;color:#8A837D">[1단계]</p><p style="font-family:'GmarketSansBold', Arial, sans-serif;font-weight:400;font-size:30px;color:#1F1D1B">[바닥 단계]</p><p style="font-size:24px;color:#4A4540">[한 줄 설명]</p></div>
</div>
```

## 26. 본문 패턴 · 타임라인 (시점 5개)

일정·도입 순서처럼 시점이 있는 흐름을 보여 준다. 위에 시점 라벨, 가운데 회색 선(`line-strong` 4px)과 사각 점(28px), 아래에 할 일 카드를 둔다. 둥근 점은 쓰지 않는다. 지금 강조할 시점 하나만 점·라벨·카드 제목을 `accent`로, 카드 바탕을 `tint`로 바꾼다. 카드는 최소 높이 200px이고 내용만큼 늘어난다. 타임라인 전체는 본문 칸 세로 가운데에 놓인다. 시점은 4~6개까지 쓰고, 6개를 넘기면 두 장으로 나눈다. 첫 칸의 왼쪽 선과 마지막 칸의 오른쪽 선은 `transparent`로 둔다.

```html
<div style="flex:1;display:flex;align-items:center">
<div style="flex:1;display:flex;flex-direction:column;gap:20px"><p style="font-size:24px;color:#8A837D;text-align:center">[시점 1]</p><div style="height:28px;display:flex;align-items:center"><div style="flex:1;height:4px;background:transparent"></div><div style="width:28px;height:28px;flex:none;background:#4A4540"></div><div style="flex:1;height:4px;background:#B9AEA4"></div></div><div style="display:flex;flex-direction:column;gap:10px;background:#F7F2EC;padding:28px 24px;margin:0 8px;min-height:200px"><p style="font-family:'GmarketSansBold', Arial, sans-serif;font-weight:400;font-size:28px;line-height:1.3;color:#1F1D1B;word-break:keep-all">[할 일]</p><p style="font-size:24px;line-height:1.5;color:#4A4540;word-break:keep-all">[한 줄 설명]</p></div></div>
<div style="flex:1;display:flex;flex-direction:column;gap:20px"><p style="font-size:24px;color:#8A837D;text-align:center">[시점 2]</p><div style="height:28px;display:flex;align-items:center"><div style="flex:1;height:4px;background:#B9AEA4"></div><div style="width:28px;height:28px;flex:none;background:#4A4540"></div><div style="flex:1;height:4px;background:#B9AEA4"></div></div><div style="display:flex;flex-direction:column;gap:10px;background:#F7F2EC;padding:28px 24px;margin:0 8px;min-height:200px"><p style="font-family:'GmarketSansBold', Arial, sans-serif;font-weight:400;font-size:28px;line-height:1.3;color:#1F1D1B;word-break:keep-all">[할 일]</p><p style="font-size:24px;line-height:1.5;color:#4A4540;word-break:keep-all">[한 줄 설명]</p></div></div>
<div style="flex:1;display:flex;flex-direction:column;gap:20px"><p style="font-size:24px;color:#C9654D;text-align:center">[시점 3]</p><div style="height:28px;display:flex;align-items:center"><div style="flex:1;height:4px;background:#B9AEA4"></div><div style="width:28px;height:28px;flex:none;background:#C9654D"></div><div style="flex:1;height:4px;background:#B9AEA4"></div></div><div style="display:flex;flex-direction:column;gap:10px;background:#FBEDE8;padding:28px 24px;margin:0 8px;min-height:200px"><p style="font-family:'GmarketSansBold', Arial, sans-serif;font-weight:400;font-size:28px;line-height:1.3;color:#C9654D;word-break:keep-all">[강조할 일]</p><p style="font-size:24px;line-height:1.5;color:#4A4540;word-break:keep-all">[한 줄 설명]</p></div></div>
<div style="flex:1;display:flex;flex-direction:column;gap:20px"><p style="font-size:24px;color:#8A837D;text-align:center">[시점 4]</p><div style="height:28px;display:flex;align-items:center"><div style="flex:1;height:4px;background:#B9AEA4"></div><div style="width:28px;height:28px;flex:none;background:#4A4540"></div><div style="flex:1;height:4px;background:#B9AEA4"></div></div><div style="display:flex;flex-direction:column;gap:10px;background:#F7F2EC;padding:28px 24px;margin:0 8px;min-height:200px"><p style="font-family:'GmarketSansBold', Arial, sans-serif;font-weight:400;font-size:28px;line-height:1.3;color:#1F1D1B;word-break:keep-all">[할 일]</p><p style="font-size:24px;line-height:1.5;color:#4A4540;word-break:keep-all">[한 줄 설명]</p></div></div>
<div style="flex:1;display:flex;flex-direction:column;gap:20px"><p style="font-size:24px;color:#8A837D;text-align:center">[시점 5]</p><div style="height:28px;display:flex;align-items:center"><div style="flex:1;height:4px;background:#B9AEA4"></div><div style="width:28px;height:28px;flex:none;background:#4A4540"></div><div style="flex:1;height:4px;background:transparent"></div></div><div style="display:flex;flex-direction:column;gap:10px;background:#F7F2EC;padding:28px 24px;margin:0 8px;min-height:200px"><p style="font-family:'GmarketSansBold', Arial, sans-serif;font-weight:400;font-size:28px;line-height:1.3;color:#1F1D1B;word-break:keep-all">[할 일]</p><p style="font-size:24px;line-height:1.5;color:#4A4540;word-break:keep-all">[한 줄 설명]</p></div></div>
</div>
```

## 27. 본문 패턴 · 역할 레인 (나 / AI)

사람과 AI가 번갈아 맡는 일의 순서를 보여 준다. 왼쪽 200px 검은 칸에 레인 이름을, 오른쪽 4칸에 단계 상자를 둔다. 단계마다 한 레인에만 상자를 두고 다른 레인 칸은 비워 둔다. 순서는 상자 번호(1~4)로 읽게 하고 연결선은 쓰지 않는다. 사람 레인 바탕은 `card`, AI 레인 바탕은 `card-alt`이며, 상자는 흰 바탕이다. 사람이 판단하는 상자 하나만 `tint` 채움과 `accent` 테두리로 강조한다. 단계가 5개 이상이면 열을 늘리지 말고 두 장으로 나눈다.

```html
<div style="flex:1;display:grid;grid-template-columns:200px 1fr 1fr 1fr 1fr;grid-template-rows:1fr 1fr;gap:8px">
<div style="display:flex;flex-direction:column;justify-content:center;gap:6px;background:#1F1D1B;padding:0 28px"><p style="font-size:24px;color:#F2DDD5">사람</p><p style="font-family:'GmarketSansBold', Arial, sans-serif;font-weight:400;font-size:32px;color:#FDFCFA">나</p></div>
<div style="display:flex;align-items:center;padding:0 16px;background:#F7F2EC"><div style="flex:1;display:flex;flex-direction:column;gap:8px;padding:24px;background:#FFFFFF"><p style="font-family:'GmarketSansBold', Arial, sans-serif;font-weight:400;font-size:28px;color:#8A837D">1</p><p style="font-family:'GmarketSansBold', Arial, sans-serif;font-weight:400;font-size:28px;line-height:1.3;color:#1F1D1B;word-break:keep-all">[사람 단계]</p><p style="font-size:24px;line-height:1.4;color:#4A4540;word-break:keep-all">[한 줄 설명]</p></div></div>
<div style="background:#F7F2EC"></div>
<div style="display:flex;align-items:center;padding:0 16px;background:#F7F2EC"><div style="flex:1;display:flex;flex-direction:column;gap:8px;padding:24px;background:#FBEDE8;border:3px solid #C9654D"><p style="font-family:'GmarketSansBold', Arial, sans-serif;font-weight:400;font-size:28px;color:#C9654D">3</p><p style="font-family:'GmarketSansBold', Arial, sans-serif;font-weight:400;font-size:28px;line-height:1.3;color:#B0523C;word-break:keep-all">[강조할 판단]</p><p style="font-size:24px;line-height:1.4;color:#4A4540;word-break:keep-all">[한 줄 설명]</p></div></div>
<div style="background:#F7F2EC"></div>
<div style="display:flex;flex-direction:column;justify-content:center;gap:6px;background:#1F1D1B;padding:0 28px"><p style="font-size:24px;color:#F2DDD5">도구</p><p style="font-family:'GmarketSansBold', Arial, sans-serif;font-weight:400;font-size:32px;color:#FDFCFA">AI</p></div>
<div style="background:#ECE6E0"></div>
<div style="display:flex;align-items:center;padding:0 16px;background:#ECE6E0"><div style="flex:1;display:flex;flex-direction:column;gap:8px;padding:24px;background:#FFFFFF"><p style="font-family:'GmarketSansBold', Arial, sans-serif;font-weight:400;font-size:28px;color:#8A837D">2</p><p style="font-family:'GmarketSansBold', Arial, sans-serif;font-weight:400;font-size:28px;line-height:1.3;color:#1F1D1B;word-break:keep-all">[AI 단계]</p><p style="font-size:24px;line-height:1.4;color:#4A4540;word-break:keep-all">[한 줄 설명]</p></div></div>
<div style="background:#ECE6E0"></div>
<div style="display:flex;align-items:center;padding:0 16px;background:#ECE6E0"><div style="flex:1;display:flex;flex-direction:column;gap:8px;padding:24px;background:#FFFFFF"><p style="font-family:'GmarketSansBold', Arial, sans-serif;font-weight:400;font-size:28px;color:#8A837D">4</p><p style="font-family:'GmarketSansBold', Arial, sans-serif;font-weight:400;font-size:28px;line-height:1.3;color:#1F1D1B;word-break:keep-all">[AI 단계]</p><p style="font-size:24px;line-height:1.4;color:#4A4540;word-break:keep-all">[한 줄 설명]</p></div></div>
</div>
```

## 28. 본문 패턴 · 추이 선 그래프 (SVG)

시간에 따른 변화를 두 계열로 비교한다. 왼쪽에 범례와 그래프, 오른쪽 400px에 핵심 수치 하나를 둔다(견본 7과 같은 구성). 그래프는 SVG 한 장이고, 축 숫자와 시점 라벨은 SVG 밖 `p`로 고정한다(SVG 안에는 글자를 넣지 않는다). 강조 계열은 `accent` 6px, 비교 계열은 `line-strong` 4px이며, 강조 계열 끝점에만 16px 사각 표시를 둔다.

좌표 계산: 시점 x는 80 · 288 · 496 · 704 · 912 · 1120(6개 고정)이고, 값 v(0~100)의 y는 `360 − v × 3.4`다. 값을 바꾸면 두 `polyline`의 `points`와 끝점 `rect`의 x·y(끝점 좌표 − 8)를 함께 고친다. 눈금은 0 · 50 · 100이고, 최댓값이 100이 아니면 축 숫자를 바꾸고 같은 비율로 계산한다. 아래 견본의 points는 계산 예시 값이며 실제 수치가 아니다. 값은 덱을 만들 때 고정되고, 슬라이드에서는 그래프가 그림 한 장으로 편집된다.

```html
<div style="flex:1;display:flex;flex-direction:column;gap:16px;min-height:0">
<div style="flex:1;display:flex;gap:64px;align-items:flex-start">
<div style="width:1200px;display:flex;flex-direction:column;gap:16px"><div style="display:flex;gap:40px;align-items:center"><div style="display:flex;align-items:center;gap:12px"><div style="width:40px;height:6px;background:#C9654D"></div><p style="font-size:24px;color:#C9654D">[강조 계열]</p></div><div style="display:flex;align-items:center;gap:12px"><div style="width:40px;height:4px;background:#B9AEA4"></div><p style="font-size:24px;color:#6B655F">[비교 계열]</p></div></div>
<div style="position:relative;width:1160px;height:440px;flex:none"><svg aria-label="[강조 계열]와 [비교 계열] 추이 선 그래프" style="position:absolute;left:0px;top:0px" width="1160" height="440" viewBox="0 0 1160 440"><path d="M 80 20 L 1120 20 M 80 190 L 1120 190" fill="none" stroke="#E2DCD6" stroke-width="2"/><path d="M 80 360 L 1120 360" fill="none" stroke="#B9AEA4" stroke-width="2"/><polyline points="80,326.0 288,315.8 496,309.0 704,298.8 912,292.0 1120,285.2" fill="none" stroke="#B9AEA4" stroke-width="4" stroke-linejoin="round" stroke-linecap="round"/><polyline points="80,319.2 288,298.8 496,268.2 704,241.0 912,196.8 1120,149.2" fill="none" stroke="#C9654D" stroke-width="6" stroke-linejoin="round" stroke-linecap="round"/><rect x="1112" y="141.2" width="16" height="16" fill="#C9654D"/></svg><p style="position:absolute;left:0px;top:6px;width:64px;font-size:24px;line-height:28px;color:#8A837D;text-align:right">100</p><p style="position:absolute;left:0px;top:176px;width:64px;font-size:24px;line-height:28px;color:#8A837D;text-align:right">50</p><p style="position:absolute;left:0px;top:346px;width:64px;font-size:24px;line-height:28px;color:#8A837D;text-align:right">0</p><p style="position:absolute;left:0px;top:380px;width:160px;font-size:24px;line-height:28px;color:#8A837D;text-align:center">[1]</p><p style="position:absolute;left:208px;top:380px;width:160px;font-size:24px;line-height:28px;color:#8A837D;text-align:center">[2]</p><p style="position:absolute;left:416px;top:380px;width:160px;font-size:24px;line-height:28px;color:#8A837D;text-align:center">[3]</p><p style="position:absolute;left:624px;top:380px;width:160px;font-size:24px;line-height:28px;color:#8A837D;text-align:center">[4]</p><p style="position:absolute;left:832px;top:380px;width:160px;font-size:24px;line-height:28px;color:#8A837D;text-align:center">[5]</p><p style="position:absolute;left:1040px;top:380px;width:160px;font-size:24px;line-height:28px;color:#8A837D;text-align:center">[6]</p></div></div>
<div style="width:400px;display:flex;flex-direction:column;gap:20px;padding-top:60px"><div style="width:72px;height:6px;background:#C9654D"></div><p style="font-family:'GmarketSansBold', Arial, sans-serif;font-weight:400;font-size:120px;line-height:1;color:#C9654D">[숫자]<span style="font-size:44px">[단위]</span></p><p style="font-size:26px;line-height:1.5;color:#4A4540">[해설 1행]<br>[해설 2행]</p></div>
</div>
<p style="font-size:24px;color:#8A837D">출처  [기관] · [자료명] ([발표일])</p>
</div>
```
