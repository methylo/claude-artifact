# 블로그 본문에 인라인 SVG로 넣기

이 디자인 시스템의 삽화를 이미지 파일로 올리지 않고, 블로그 글 본문 HTML 안에 SVG 코드로 넣는 방법이다. 워드프레스 블록 편집기 기준으로 쓰지만 HTML을 넣을 수 있는 블로그라면 같다.

## 크기: 1600×900, 값은 0.83배

본문 삽화는 1600×900(16:9) 한 가지로 그린다. 디자인 시스템의 기준값은 1920×1080이므로 모든 값을 1600÷1920(약 0.83)배로 줄인다.

| 토큰 | 1920 기준 | 블로그 1600 기준 |
| --- | --- | --- |
| stroke-thin | 2.5px | 2.1 |
| stroke-main | 5px | 4.2 |
| stroke-bold | 8px | 6.7 |
| label | 48px | 40 |
| label-sm | 34px | 28 |
| note | 38px | 32 |
| caption | 26px | 24 (화면에서 읽히도록 조금 키움) |
| figure-head | 48px | 40 (반지름 20) |
| figure-height | 190px | 158 |

`viewBox="0 0 1600 900"`을 꼭 넣는다. 본문 폭이 좁으면 그림이 비율을 지키며 줄어든다.

## 블로그에서 깨지지 않게 하는 네 가지

1. **클래스는 그림마다 이름을 붙여 묶는다.** `<svg class="ill-글번호">`처럼 그림 이름을 주고, 스타일은 `.ill-글번호 .s{…}`로 쓴다. `svg .s{…}`처럼 쓰면 같은 페이지의 다른 SVG(아이콘, 테마 장식)까지 바뀐다.
2. **테두리를 원하지 않는 도형에는 `stroke:none`을 적는다.** 테마 CSS가 SVG `rect`·`text`에 테두리 선을 넣는 경우가 있다. 바탕 사각형은 `style="stroke:none"`, 글자 클래스에는 `stroke:none`을 직접 적는다. 색도 `var(--ink)` 같은 변수 대신 `#111111`처럼 값으로 적는다. 블로그 테마에는 그 변수가 없다.
3. **글꼴은 SVG 안에서 부른다.** `<style>` 첫 줄에 Google Fonts `@import`를 두고, `font-family`에 대체 글꼴을 이어 적는다(`'Gaegu','Nanum Pen Script',cursive`). 글꼴 파일은 넣지 않는다.
4. **흰 바탕 사각형을 맨 앞에 깐다.** 다크 모드나 색 있는 테마에서도 그림 바탕이 흰색으로 남는다.

빈 틀은 [examples/blog-template.svg](examples/blog-template.svg)에 있다. 그대로 복사해 이름표와 도형만 바꾼다.

## 넣는 순서

1. 본문에서 그림 자리를 고른다. 글로 설명하면 세 문장을 넘는 순서·비교·순환이 후보다.
2. AI에게 아래 요청문으로 SVG를 받는다.
3. 받은 SVG를 PNG로 렌더해 보고 겹침·잘림을 고친다. 원본 SVG와 PNG를 같은 폴더에 남긴다.
4. 워드프레스 블록 편집기에서 「사용자 정의 HTML」 블록을 추가하고 SVG 코드를 붙여 넣는다.
5. 미리보기에서 테두리·글꼴·크기를 확인한다.

## 요청문

```
"HONGS 책 - 삽화 스틱맨" 기준으로 블로그 본문 삽화 SVG를 그려 줘.
본문 판단 한 문장: [이 그림이 보여 줄 한 문장]
구도: [StepFlow·Compare·Cycle 등 구도 이름]
이름표: [2~6자 이름표, 6개까지]
메모: [선택, 2개까지]
캡션: [그림 아래 한 줄]
조건
1. viewBox 0 0 1600 900, 값은 BLOG-INLINE.md의 1600 기준표를 따른다
2. <svg>에 class="ill-[그림 이름]"을 주고 스타일은 모두 그 클래스 아래에 쓴다
3. 바탕 rect와 모든 글자에 stroke:none, 색은 hex 값으로 쓴다
4. 글꼴은 <style> 안 Google Fonts @import로 부른다
5. 결과는 <svg>로 시작하는 코드 하나와 PNG 미리보기
```

## 이미지 파일로 올리는 것

사진, 화면 캡처, 책 표지는 그대로 이미지 파일로 올린다. 글 공유 카드(og:image)도 SNS가 SVG를 읽지 않으므로 1200×630 PNG·JPG 파일로 만든다.

## 예시

`examples/` 안의 `post-*.svg`는 이 기준으로 그려 sshong.com 글에 실제로 넣은 삽화다. 숫자는 글 번호이고, 같은 이름의 PNG는 렌더 결과다. 그림 안 문구는 그 글의 내용이므로 자기 글에 쓸 때는 바꾼다.

| 파일 | 구도 | 글 |
| --- | --- | --- |
| post-24655-stairs.svg | Stairs | https://sshong.com/24655 |
| post-24655-chain.svg | 나눠 돌리기(HubSpoke 변형) | https://sshong.com/24655 |
| post-24655-cycle.svg | Cycle | https://sshong.com/24655 |
| post-24758-call.svg | StepFlow 변형 | https://sshong.com/24758 |
| post-24758-make.svg | StepFlow + 되돌아오는 점선 | https://sshong.com/24758 |
