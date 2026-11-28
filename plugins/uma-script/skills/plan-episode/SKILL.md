---
name: plan-episode
description: "Plan a horsesenseitv episode before any storyboard: one-sentence takeaway, audience, length, key analogy and section structure, written to episode.yaml in the uma-episodes repo. Use when the user wants to start a new episode, pick a topic angle, outline sections, or says 에피소드 기획, 새 에피소드, 구성 잡아줘."
---

# plan-episode

에피소드 제작 공정의 첫 단계(기획)다. 결과물은 `episode.yaml` 하나이고, 컷이나 대사는 쓰지 않는다. 다음 단계는 `draw-storyboard`(콘티)이고, 내레이션은 콘티가 나온 뒤 `write-narration`이 쓴다.

## 어디에 쓰는가

에피소드 저장소 `uma-episodes`의 `episodes/<슬러그>/episode.yaml`. 저장소 루트에 `docs/cut-format.md`가 있으면 먼저 읽고 그 형식을 따른다. 이 스킬 저장소(uma-studio-kit)에는 쓰지 않는다.

## 절차

1. **사용자에게 묻는다** (없는 것만): 주제, 대상 시청자, 목표 길이(기본 10~15분), 꼭 넣고 싶은 데모나 장면.
2. **한 문장 요약(`summary`)을 정한다.** 시청자가 영상을 보고 나서 친구에게 말할 수 있는 문장이다. 정의가 아니라 메커니즘을 담는다. 이것이 정해지기 전에는 다음으로 가지 않는다.
3. **핵심 비유를 정한다.** 필요하면 `find-analogy`를 쓴다. 비유가 깨지는 지점도 함께 기억해 둔다.
4. **섹션을 나눈다.** 기본 틀:
   - `hook` 훅: 시청자가 겪어 본 현상이나 질문. 정의로 시작하지 않는다.
   - `problem` 문제 제기: 순진한 방법과 그게 깨지는 모습
   - 개념 섹션 1~3개: 비유 → 실제 메커니즘 → 코드/다이어그램
   - `demo` 데모: 직접 돌려서 차이를 보여 준다
   - `deeper` 심화 한 걸음
   - `outro` 정리: 한 문장 요약을 다시 말하고 다음 편 예고
5. **`episode.yaml`을 쓴다.**

```yaml
format: 1
slug: game-loop
title: 게임 루프 - 왜 옛날 게임은 컴퓨터가 빨라지면 빨라졌을까
summary: 게임은 갱신과 그리기를 분리하고 갱신을 고정 간격으로 돌려서, 컴퓨터 속도와 상관없이 같은 속도로 움직인다.
audience: 코딩은 해 봤지만 게임 엔진 내부는 처음인 개발자
target_minutes: 12
analogy: 심판은 정해진 간격으로 판정하고, 중계 카메라는 자기 속도로 찍는다
sections:
  - { id: hook, title: 훅 }
  - { id: problem, title: 문제 제기 }
  - { id: delta-time, title: 가변 시간 간격 }
  - { id: fixed-step, title: 고정 시간 간격과 누적기 }
  - { id: interpolation, title: 렌더링 보간 }
  - { id: demo, title: 데모 }
  - { id: deeper, title: 심화 - 네트워크 tick rate }
  - { id: outro, title: 정리 }
```

필수: `format`(1), `slug`(폴더 이름과 같음), `title`, `summary`, `sections`(`id`는 소문자·숫자·하이픈). 선택: `audience`, `target_minutes`, `analogy`.

6. **확인한다.** 저장소에 `pnpm board check`가 있으면 돌린다. 사실 확인이 필요한 주장은 사용자에게 목록으로 알린다.

## 원칙

- 섹션마다 "이 섹션이 끝나면 시청자가 무엇을 새로 알게 되는가"를 한 줄로 말할 수 있어야 한다. 말할 수 없으면 섹션을 합치거나 뺀다.
- 근거가 불확실한 기술 주장은 단정하지 않고 확인 목록에 올린다.
