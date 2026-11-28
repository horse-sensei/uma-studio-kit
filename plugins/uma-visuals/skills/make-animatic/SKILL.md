---
name: make-animatic
description: "Turn a horsesenseitv storyboard into a moving animatic: one rough, hand-drawn looking Remotion composition per cut, timed relative to the cut length, with 2-3 keyframes for the storyboard sheet, so the director can watch flow and timing in uma board before narration and final animation. Use when the user asks for an animatic, a video storyboard, a rough preview of cuts, or says 애니매틱, 비디오 콘티, 라이카 릴, 움직이는 시안."
---

# make-animatic

애니메이션 현장의 애니매틱(비디오 콘티, 라이카 릴)을 만든다. 콘티의 화면과 레이아웃을 **움직이는 시안**으로 바꿔서, 녹음과 원화 전에 흐름과 타이밍을 눈으로 확인하게 한다. 완성 그림이 아니라 시안이다. 빠르고 거칠게, 하지만 구도와 동작 순서는 정확하게.

## 영상 규격

세로 9:16, 1080×1920, 30fps. 에피소드는 약 60초, 최대 90초. 화면 아래 약 400px와 오른쪽 가장자리는 Shorts UI에 가려지므로 글자와 핵심 동작을 두지 않는다.

## 시작 전

- 에피소드 저장소 `uma-episodes`에서 작업한다. `docs/cut-format.md`의 "애니매틱" 절을 먼저 읽는다.
- `episodes/<슬러그>/cuts/*.md`의 `## 화면`, `## 레이아웃`, `seconds`를 읽는다. 콘티가 없으면 `draw-storyboard`를 먼저 하자고 제안한다.
- 환경: Node 22 이상, `pnpm install`이 된 상태. `remotion/src/uma/sketch.tsx`(콘티 스케치 키트)가 있어야 한다.

## 만들 것

컷마다 `remotion/src/episodes/<슬러그>/animatic/c010.tsx` 하나:

```tsx
import { Ball, C, Code, Note, Sheet, Txt, lin, span, useCut } from '../../../uma/sketch.tsx';

export const keyframes = [
  { at: 0.15, note: 'x += 3 (프레임마다 3픽셀)' },
  { at: 0.6, note: '60FPS 공이 두 배 빠르다' },
  { at: 0.95, note: '60FPS만 도착' },
];

export default function C040() {
  const { t } = useCut(); // 0 → 1 over the cut
  return (
    <Sheet>
      <Code x={110} y={330} size={58} lines={['update() {', '  x += 3;', '}']} reveal={span(t, 0, 0.12)} />
      <Ball cx={200 + lin(t, 0.3, 0.95) * 700} cy={1110} r={40} />
      <Note x={540} y={1470} anchor="middle" opacity={span(t, 0.9, 0.95)}>연출 메모는 빨간 글씨로</Note>
    </Sheet>
  );
}
```

그리고 같은 폴더 `index.ts`의 `animatic` 맵에 `40: c040`처럼 등록한다.

## 규칙

- **타이밍은 비율로.** 프레임 번호나 초를 직접 쓰지 말고 `useCut().t`(0→1)와 `span(t, a, b)`, `lin(t, a, b)`, `stepAt(t, [...])`를 쓴다. 그래야 녹음 후 컷 길이가 바뀌어도 시안이 함께 늘고 준다.
- **콘티를 따른다.** `## 화면`의 동작 순서와 `## 레이아웃`의 구도를 그대로 옮긴다. 다르게 하고 싶으면 먼저 묻는다.
- **키프레임 2~3개.** 컷 안에서 동작이 바뀌는 지점을 고르고 `note`에 무엇을 봐야 하는지 쓴다. 콘티 보기와 컷 봉투에 프레임(A, B, C)으로 나온다.
- **키트를 쓴다.** `Sheet`, `Box`, `Circle`, `Ball`, `Line`(arrow), `Txt`, `Typed`, `Code`, `Ticks`, `Axis`, `Camera`(줌/팬), `Note`(빨간 연출 메모), `Screen`, `Placeholder`. 에피소드 전용 소품은 같은 폴더 `parts.tsx`에 둔다. 필요한 도형이 없으면 키트에 추가한다.
- **색 규칙:** 입력 = 파랑(`C.input`), 갱신 = 초록(`C.update`), 그리기 = 노랑(`C.render`), 경고 = 빨강(`C.alert`).
- 아직 만들 수 없는 실제 영상(옛날 게임 화면 등)은 `Placeholder`나 비슷한 모양으로 대신하고, 화면에 "(재현 예정)"처럼 적는다.
- 상태: 이 스킬은 공정 상태를 바꾸지 않는다. 애니매틱은 `layout` 공정의 확인 도구다. 사용자가 스튜디오에서 보고 체크(통과/리테이크)를 남긴다.

## 확인

1. `pnpm -C remotion typecheck`(또는 `npx tsc -p remotion`)가 통과해야 한다.
2. `pnpm board`를 띄우고 애니매틱 탭에서 전체를 재생해 본다. 컷 봉투(`#/ep/<슬러그>/cut/c010`)에서 키프레임이 의도대로 잡혔는지 본다.
3. 글자가 화면 밖이나 Shorts UI 영역(아래 빗금)에 걸리지 않는지 확인한다.
4. 사용자에게 컷 목록과 함께 "애니매틱 탭에서 확인하고 컷 봉투에서 체크를 남겨 달라"고 알린다.
