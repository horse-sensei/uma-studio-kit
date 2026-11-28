---
name: write-episode
description: "Structure and write a horsesenseitv episode script about a CS, infrastructure, network, security or game-engine topic, with hook, sections, visual cues and demo cues. Use when the user asks to plan an episode, outline a video, write a script, or says 에피소드 구성, 대본 써줘, 영상 기획."
---

# write-episode

horsesenseitv 에피소드 하나의 구성과 대본을 쓴다. 채널은 개발 개념과 게임이 동작하는 원리를 재미있게, 그러나 정확하게 설명한다.

## 먼저 정할 것

사용자에게 없으면 묻는다.

- 주제와 한 문장 요약: 시청자가 영상을 보고 나서 말할 수 있어야 하는 한 문장
- 목표 길이 (기본 10~15분)
- 대상 시청자 수준 (기본: 코딩은 해 봤지만 이 개념은 처음)
- 실습 데모를 넣을지 (`uma-lab`), 어떤 시각화를 쓸지 (`uma-visuals`)

## 구성 틀

1. **훅 (0:00~0:30)**: 시청자가 겪어 본 현상이나 질문으로 시작한다. 정의로 시작하지 않는다.
2. **문제 제기**: 순진한 방법을 먼저 보여 주고 그게 왜 깨지는지 보여 준다.
3. **핵심 개념**: 비유(`find-analogy`) → 실제 메커니즘 → 코드나 다이어그램 순서로 간다.
4. **데모**: 직접 돌려서 차이를 눈으로 보여 준다.
5. **심화 한 걸음**: 실제 엔진/프로토콜/시스템은 여기서 무엇을 더 하는지.
6. **정리와 다음 편 예고**: 처음의 한 문장 요약을 다시 말한다.

## 저장 위치

에피소드 결과물은 이 스킬 저장소(uma-studio-kit)가 아니라 에피소드 저장소 `uma-episodes`에 둔다. 구성과 대본은 `episodes/<에피소드-슬러그>/script.md`에 쓴다(예: `episodes/game-loop/script.md`).

## 대본 형식

섹션마다 아래 형식으로 쓴다.

```
## [섹션 이름] (예상 시간)
대사: …
화면: …            # 장면 설명. 도구가 정해졌으면 [manim]/[remotion]/[d2]/[캡처] 표시
데모: …            # uma-lab 실습이 있으면 명령이나 조작
확인 필요: …        # 사실 확인이 필요한 주장과 출처 후보
```

## 게임 루프 에피소드 예시 개요

- 훅: "왜 옛날 게임은 컴퓨터가 빨라지면 게임도 빨라졌을까?"
- 문제 제기: `while (true) { input(); update(); render(); }`에서 update가 프레임마다 고정량 이동 → FPS에 따라 속도가 달라진다.
- 개념 1: 가변 시간 간격(delta time) — 해결되지만 물리가 불안정해지고 결과가 재현되지 않는다.
- 개념 2: 고정 시간 간격 + 누적기(accumulator) — "Fix Your Timestep!"(Glenn Fiedler) 패턴.
- 개념 3: 렌더링 보간 — 갱신은 60Hz, 화면은 144Hz여도 부드럽게.
- 데모: `game-loop-sim`으로 세 방식을 나란히 돌리고 FPS를 바꿔 본다.
- 심화: 네트워크 게임의 tick rate와 결정론적 시뮬레이션으로 다음 편 연결.

## 원칙

- 주장마다 근거를 댈 수 있어야 한다. 근거가 불확실하면 `확인 필요:`에 적고 단정하지 않는다.
- 용어는 처음 나올 때 한 번 풀어 쓴다. 영어 용어는 한국어 설명과 함께 쓴다.
- 농담은 개념을 가리지 않는 선에서 쓴다.
