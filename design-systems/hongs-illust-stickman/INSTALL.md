# 다운로드와 설치

## 1. 내려받기

| 방법 | 순서 |
| --- | --- |
| ZIP 한 번에 받기(권장) | [hongs-illust-stickman-v1.zip](https://github.com/methylo/claude-artifact/raw/main/downloads/hongs-illust-stickman-v1.zip)을 눌러 받고 압축을 푼다 |
| 저장소 전체 받기 | [저장소 첫 화면](https://github.com/methylo/claude-artifact)에서 초록색 Code 버튼 → Download ZIP → 압축을 풀고 `design-systems/hongs-illust-stickman` 폴더만 쓴다 |

| 파일 | 내용 |
| --- | --- |
| `README.md` | 원칙·캐릭터·글자·구도 14종(디자인 시스템 본문) |
| `tokens.json` | 색·글자 크기·선 굵기·캐릭터 비율 값 |
| `components/` | 구도·캐릭터 15종 설명과 미리보기 |
| `BLOG-INLINE.md` | 블로그 본문에 SVG 코드로 넣는 법 |
| `examples/` | 빈 틀 SVG와 실제 블로그 삽화 5장 |
| `previews/` | 미리보기 이미지 |

## 2. 글꼴

글꼴 파일은 없다. Gaegu, Nanum Pen Script, Noto Sans KR 세 가지를 Google Fonts에서 부른다. 셋 다 SIL Open Font License라 상업용 글에도 쓸 수 있다. 미리보기 HTML과 SVG가 인터넷에서 글꼴을 불러오므로 따로 설치하지 않아도 된다.

## 3. Claude에 설치하기

1. Claude 새 대화를 연다.
2. `README.md`, `tokens.json`, `BLOG-INLINE.md`, `components` 폴더 안 파일을 첨부한다.
3. 아래 프롬프트를 붙여 넣는다.

```
첨부한 파일로 디자인 시스템(Design System) 아티팩트를 만들어 줘.
이름은 "HONGS 책 - 삽화 스틱맨"으로 해 줘.
파일 내용은 바꾸지 말고 아래 경로에 그대로 넣어 줘.
- README.md, tokens.json, BLOG-INLINE.md → project/ 바로 아래
- components 안 파일 → project/components/<컴포넌트 이름>/ 아래
```

4. 만들어진 디자인 시스템을 열어 스틱맨 카드와 구도 카드가 보이면 설치가 끝난 것이다.

## 4. 삽화 만들기

책·문서용 그림은 README.md 「클로드 디자인에 요청할 때」 틀로, 블로그 본문 그림은 BLOG-INLINE.md 「요청문」으로 부른다.

## Claude 밖에서 쓸 때

`examples/blog-template.svg`를 텍스트 편집기로 열어 이름표 글자와 도형 좌표를 바꾸면 된다. 색과 선 굵기는 `tokens.json`과 BLOG-INLINE.md의 1600 기준표를 따른다.
