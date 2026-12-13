# PartDivider

파트가 바뀔 때 넣는 디바이더로, 큰 파트 번호와 질문형 제목, 이번 파트에서 할 일 세 줄, 4칸 진행 막대로 구성한다.

- 배경 `surface-divider`.
- 왼쪽: `part-number`(320px Bold), `accent`. 위 250px 지점.
- 오른쪽(x 780부터): “PART 02  ·  실습” 라벨(`accent`, 자간 2px) → `divider-title` 64px 두 줄 → 64×3 `line-strong` 막대 → “— ” 대시 목록 3줄(`lead`, `muted`, 줄간 1.8).
- 아래: 4칸 진행 막대(높이 `stroke-bar` 6px, 간격 `space-3`). 현재 파트만 `accent` 막대와 accent 라벨, 나머지는 `line-strong` 계열과 `subtle` 라벨.

사용하는 쪽이 준비할 것: 파트 번호, 질문형 제목(두 줄), 할 일 세 줄, 네 파트 이름.
