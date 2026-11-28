---
name: game-loop-sim
description: "Build a self-contained browser canvas simulation that demonstrates how game loops work (fixed vs variable timestep, accumulator, render interpolation, FPS caps) for a horsesenseitv demo, ready to screen-record. Use when the user asks for a game simulation, a game loop demo, a canvas demo, or says 게임 루프, 게임 시뮬레이션, 프레임 데모."
---

# game-loop-sim

게임이 동작하는 원리를 보여 주는 브라우저 캔버스 시뮬레이션을 만든다. 영상에서 녹화해 쓰고, 시청자가 직접 열어 볼 수 있게 한다.

## 환경 확인

빌드 도구 없이 HTML 파일 하나로 만든다. 브라우저만 있으면 된다. 로컬 서버가 필요하면:

```bash
python3 -m http.server 8000   # 또는 npx serve
```

## 컷 파일과 연결

이 데모는 `uma-episodes`의 컷(`tool: sim`)을 위해 만든다. 해당 컷 파일(`episodes/<슬러그>/cuts/c###.md`)의 `## 화면`과 `## 레이아웃`을 기준으로 무엇을 녹화할지 정하고, 작업을 시작하면 `status.key`를 `wip`, 녹화까지 끝나면 `review`로 바꾼다. 녹화 파일은 `episodes/<슬러그>/renders/c###.mp4`에 둔다.

## 만들 때 지킬 것

- 위치: 에피소드 저장소 `uma-episodes`의 `episodes/<에피소드-슬러그>/labs/<데모-이름>/index.html` (예: `episodes/game-loop/labs/timestep/index.html`). 외부 CDN 의존 없이 파일 하나.
- **결정론**: 난수는 시드를 받는 간단한 PRNG(mulberry32 등)를 쓰고, URL 쿼리(`?seed=1&fps=30&mode=fixed`)로 설정을 바꿀 수 있게 한다. 녹화를 다시 해도 같은 장면이 나와야 한다.
- **조작 패널**: 목표 FPS(가짜 부하로 낮춤), 갱신 방식, 갱신 Hz, 보간 켜기/끄기, 일시 정지, 한 프레임씩 진행.
- **계측 표시**: 화면 구석에 실제 FPS, 갱신 횟수/초, 누적기 값, 프레임 시간 그래프. 영상에서 읽히도록 글자를 크게.
- 같은 시뮬레이션을 여러 방식으로 **나란히** 돌릴 수 있게 한다. 비교가 영상의 핵심이다.
- 녹화용으로 캔버스 크기를 세로 1080×1920 또는 그 절반(540×960)으로 고정하는 옵션을 둔다(채널 규격: 세로 1분짜리).

## 보여 줄 세 가지 방식

```js
// 1) 프레임마다 고정량 이동: FPS에 따라 속도가 바뀐다
function loopNaive() { update(1 / 60); render(); requestAnimationFrame(loopNaive); }

// 2) 가변 시간 간격: 속도는 맞지만 dt가 들쭉날쭉하면 물리가 불안정하고 재현되지 않는다
function loopVariable(now) {
  const dt = (now - last) / 1000; last = now;
  update(dt); render(); requestAnimationFrame(loopVariable);
}

// 3) 고정 시간 간격 + 누적기 + 보간 ("Fix Your Timestep!", Glenn Fiedler)
const STEP = 1 / 60;
function loopFixed(now) {
  let frame = Math.min((now - last) / 1000, 0.25); last = now;  // 죽음의 나선 방지
  acc += frame;
  while (acc >= STEP) { prev = clone(state); update(STEP); acc -= STEP; }
  render(lerpState(prev, state, acc / STEP));
  requestAnimationFrame(loopFixed);
}
```

FPS를 낮추는 가짜 부하는 `render` 안에서 목표 시간만큼 바쁜 대기(busy wait)로 만든다. `requestAnimationFrame`은 모니터 주사율에 묶이므로, 높은 FPS 시연은 주사율이 높은 모니터에서 녹화하거나 `setTimeout` 기반 루프로 따로 흉내 낸다고 화면에 밝힌다.

## 확인

- 세 방식을 30/60/144(가능하면) FPS로 돌려 1)만 속도가 달라지는지 확인한다.
- 같은 시드와 설정으로 두 번 돌려 3)의 상태가 같은지 확인한다(프레임 수 기준 로그 비교).
- 녹화 전에 계측 수치가 화면에서 읽히는지 확인한다.

녹화한 영상은 `remotion-scene`에서 주석을 겹쳐 쓴다.
