---
name: remotion-scene
description: "Plan and build a Remotion (React) scene for a horsesenseitv episode in the channel's style: network and protocol flows, terminal and code highlights, animated D2/Mermaid infrastructure diagrams, and composited game-simulation footage. Use when the user asks for a Remotion scene, a code or terminal animation, a packet flow animation, or says 리모션, 코드 애니메이션, 패킷 흐름."
---

# remotion-scene

horsesenseitv 영상에 들어갈 Remotion 장면을 만든다. 이 스킬은 **이 채널에서 어떤 장면에 Remotion을 쓰는지와 채널 전용 컴포넌트 규칙**만 다룬다. Remotion API 자체는 공식 Remotion 플러그인과 문서를 따른다.

## 공식 Remotion 플러그인 함께 쓰기

Remotion 사용법(컴포지션, 시퀀스, 보간, 렌더링)은 remotion-dev가 배포하는 공식 스킬/플러그인을 함께 설치해서 따른다. 설치되어 있지 않으면 사용자에게 안내한다. 공식 스킬 내용은 이 저장소에 복사하지 않는다.

## 환경 확인

```bash
node --version     # Node 18 이상
npx remotion --version 2>/dev/null || echo "Remotion 프로젝트 없음"
```

프로젝트가 없으면 `npx create-video@latest`로 만들지 사용자에게 먼저 묻는다. Remotion 프로젝트는 에피소드 저장소 `uma-episodes`의 루트 `remotion/` 하나를 모든 에피소드가 같이 쓰고, 에피소드별 컴포지션은 `remotion/src/episodes/<에피소드-슬러그>/`에 둔다.

## 컷 파일과 연결

에피소드는 `uma-episodes` 저장소에서 컷 단위로 관리한다(`docs/cut-format.md`). 컷 하나를 구현할 때:

1. `episodes/<슬러그>/cuts/c###.md`를 읽는다. `## 화면`, `## 레이아웃`, `## 내레이션`이 구현의 기준이다. 콘티와 다르게 만들어야 하면 먼저 사용자에게 묻는다.
2. `seconds.actual`이 있으면 그 길이에, 없으면 `seconds.estimate`에 맞춘다.
3. 구현을 시작하면 `status.key`를 `wip`, 끝나면 `review`로 바꾼다. 렌더 결과를 `episodes/<슬러그>/renders/c###.mp4`에 두고 `status.render`를 `done`으로 바꾼다.
4. 다른 섹션과 다른 공정 상태는 건드리지 않는다.

컴포지션 id는 `<슬러그>-c010`처럼 정한다. 스튜디오 프로그램이 이 id로 미리보기를 찾는다.

## Remotion을 쓰는 장면

- 네트워크와 프로토콜 흐름: 패킷이 노드 사이를 오가는 장면
- 터미널 출력과 코드 하이라이트: 줄 단위로 강조하며 설명
- 인프라 구성도: D2나 Mermaid로 SVG를 만든 뒤 Remotion에서 노드와 엣지를 순서대로 등장시킴
- 게임 원리: `game-loop-sim` 화면 녹화를 넣고 그 위에 주석, 화살표, 수치를 겹침

알고리즘이나 수학이 주인공이면 `manim-scene`을 쓴다.

## 채널 전용 컴포넌트

재사용할 컴포넌트는 `uma-episodes`의 `remotion/src/uma/`에 모은다. 처음 필요할 때 만들고, 이미 있으면 새로 만들지 말고 고친다.

| 컴포넌트 | 용도 | 주요 props |
|---|---|---|
| `Node` | 클라이언트, 서버, 라우터 | `kind`, `label`, `x`, `y` |
| `Packet` | 노드 사이를 이동하는 패킷 | `from`, `to`, `startFrame`, `durationInFrames`, `label` |
| `Terminal` | 타이핑되는 터미널 | `lines`, `charsPerFrame` |
| `CodeBlock` | 줄 강조 코드 | `code`, `language`, `highlight: {line, fromFrame}[]` |
| `FrameTimeline` | 게임 루프의 input/update/render 단계 막대 | `ticks`, `fps`, `updateHz` |

- 모든 애니메이션은 `useCurrentFrame()`과 `interpolate`/`spring`으로 만든다. CSS transition이나 `setTimeout`은 렌더링에서 재현되지 않으므로 쓰지 않는다.
- 시간은 초 단위 상수로 적고 `fps`를 곱해 프레임으로 바꾼다. 기본 세로 1080×1920, 30fps(채널 규격: 세로 1분짜리). 화면 아래 약 400px와 오른쪽 가장자리는 Shorts UI에 가려진다.
- 색과 글꼴은 `src/uma/theme.ts` 한 곳에 둔다.

## 게임 루프 예시

"FPS가 바뀌어도 게임 속도는 같다" 장면:

1. 왼쪽과 오른쪽에 `game-loop-sim`을 30FPS, 144FPS로 녹화한 영상을 `<OffthreadVideo>`로 나란히 배치
2. 위에 `FrameTimeline`으로 각 쪽의 update 틱(같은 간격)과 render 틱(다른 간격)을 보여 줌
3. 마지막에 두 공의 위치가 같은 지점에 있음을 화살표로 강조
