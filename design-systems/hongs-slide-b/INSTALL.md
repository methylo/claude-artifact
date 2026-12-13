# 다운로드와 설치

## 1. 내려받기

| 방법 | 순서 |
| --- | --- |
| ZIP 한 번에 받기(권장) | [hongs-slide-b-v1.zip](https://github.com/methylo/claude-artifact/raw/main/downloads/hongs-slide-b-v1.zip)을 눌러 받고 압축을 푼다 |
| 저장소 전체 받기 | [저장소 첫 화면](https://github.com/methylo/claude-artifact)에서 초록색 Code 버튼 → Download ZIP → 압축을 풀고 `design-systems/hongs-slide-b` 폴더만 쓴다 |

압축을 풀면 `hongs-slide-b` 폴더 안에 다음 파일이 있다.

| 파일 | 내용 |
| --- | --- |
| `README.md` | 색·글꼴·배치 규칙(디자인 시스템 본문) |
| `tokens.json` | 색·글자 크기·간격 값 |
| `slide-templates.md` | Slides 덱용 견본 28종 |
| `components/` | 표지·본문·파트 디바이더 미리보기 |
| `previews/` | 미리보기 이미지 |

## 2. 글꼴 준비

이 디자인 시스템은 G마켓 산스 Light·Medium·Bold 세 굵기를 쓴다. 저장소에는 글꼴 파일이 없으므로 따로 받는다.

1. [산돌구름 G마켓 산스 무료 글꼴 페이지](https://www.sandollcloud.com/free-font/15744/Gmarket-Sans)에서 TTF를 받는다.
2. `hongs-slide-b` 폴더 안에 `fonts` 폴더를 만들고 세 파일을 넣는다.
3. 파일 이름을 `GmarketSansTTFLight.ttf`, `GmarketSansTTFMedium.ttf`, `GmarketSansTTFBold.ttf`로 맞춘다. 견본이 이 이름으로 글꼴을 찾는다.

## 3. Claude에 설치하기

Claude의 디자인 시스템(Design System) 아티팩트로 만들어 두면, 슬라이드 덱을 만들 때 이 규칙을 그대로 불러 쓴다.

1. Claude 새 대화를 연다.
2. `README.md`, `tokens.json`, `slide-templates.md`, `components` 폴더 안 파일, `fonts` 폴더 안 글꼴 3개를 첨부한다.
3. 아래 프롬프트를 붙여 넣는다.

```
첨부한 파일로 디자인 시스템(Design System) 아티팩트를 만들어 줘.
이름은 "HONGS 슬라이드 - B형 일반강의"로 해 줘.
파일 내용은 바꾸지 말고 아래 경로에 그대로 넣어 줘.
- README.md, tokens.json, slide-templates.md → project/ 바로 아래
- components 안 파일 → project/components/<컴포넌트 이름>/ 아래
- 글꼴 3개 → project/fonts/ 아래
```

4. 만들어진 디자인 시스템 링크를 열어 표지 카드와 색 견본이 보이면 설치가 끝난 것이다.

## 4. 슬라이드 덱에 쓰기

새 대화에서 디자인 시스템 이름을 부르며 요청한다.

```
"HONGS 슬라이드 - B형 일반강의" 디자인 시스템으로 슬라이드 덱을 만들어 줘.
대상은 [대학생·교수자·직장인 중 하나], 주제는 [주제], 분량은 [장 수]장이야.
견본은 slide-templates.md에서 고르고 [대괄호] 자리만 채워 줘.
```

## Claude 밖에서 쓸 때

파워포인트·구글 슬라이드·피그마에서는 `tokens.json`의 색 값(hex)과 글자 크기를 직접 옮겨 쓴다. `slide-templates.md` 앞부분의 「색 대응표」에 자주 쓰는 색 19개가 정리되어 있다.
