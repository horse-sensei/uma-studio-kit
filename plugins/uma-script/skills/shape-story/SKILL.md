---
name: shape-story
description: "Design the story of a one-minute horsesenseitv short before the storyboard: logline, first-person protagonist, stakes, open question, a structure (mistake-crash, mystery, prediction quiz, myth-busting) and beats linked by but/therefore, written into episode.yaml. Use when the user says the episode feels like a lecture, lacks narrative or tension, wants a hook, or says 스토리, 서사, 몰입, 훅, 비트 시트, 이야기 구조."
---

# shape-story

에피소드 제작 공정의 이야기 설계 단계다. `plan-episode`(무엇을 말할지) 다음, `draw-storyboard`(어떻게 보일지) 앞이다. 결과물은 `episode.yaml`의 `story` 블록과 비트(섹션)다. 컷이나 대사는 쓰지 않는다.

1분 안에 개념을 **설명**하면 강의가 되고, **겪게** 하면 이야기가 된다.

## 시작 전

- 에피소드 저장소 `uma-episodes`에서 작업한다. `docs/storytelling.md`가 있으면 **먼저 읽는다.** 원칙, 구조 템플릿, 예시가 있다. 이 스킬의 요약보다 그 문서가 우선한다. `docs/research/`에 벤치마킹 자료가 있으면 함께 읽는다.
- `episodes/<슬러그>/episode.yaml`의 `summary`(한 문장 요약)가 있어야 한다. 없으면 `plan-episode`를 먼저 한다.
- 채널 규격: 세로 9:16, 목표 60초, 최대 90초. 화자는 **1인칭 "나"**.

## 원칙 (요약)

1. 질문 하나, 답 하나, 반전 하나. 개념은 하나만.
2. 첫 3초에 열린 고리: 정의가 아니라 이미 벌어진 이상한 장면.
3. 주인공("나")이 곤란해야 하고, 걸린 것이 있어야 한다.
4. 비트는 "그런데"(but) 또는 "그래서"(therefore)로 잇는다. "그리고"는 금지. "그런데"가 최소 하나.
5. 오답을 먼저 보여 주고 더 크게 망가뜨린다.
6. 비유는 하나를 끝까지.
7. 시청자에게 예측시키는 순간을 둔다.
8. 끝은 처음 문제의 해소. 가능하면 마지막 프레임이 첫 프레임으로 이어지는 루프. 다음 편 질문은 한 줄.

## 절차

1. **열린 질문을 고른다.** 시청자가 겪어 봤거나 "어? 왜?" 할 만한 현상. 정의형 질문("X란 무엇인가")은 쓰지 않는다.
2. **구조를 2~3개 짜 본다.** `mistake`(오답 → 사고), `mystery`(미스터리), `prediction`(예측 퀴즈), `myth`(통념 깨기). 같은 주제를 각 구조로 비트 5~7개씩 짜서 사용자에게 표로 비교해 보여 주고 고르게 한다.
3. **고른 구조로 `story`와 비트를 쓴다.** 비트마다 `role`, `link`, `line`(이 비트에서 일어나는 일 한 줄).
4. **비트별 길이를 대략 잡는다.** 훅 3~6초, 전환(핵심 개념) 비트가 가장 길게. 합이 60초 안팎.
5. **점검표를 돌린다** (아래). `pnpm board check`가 있으면 돌린다.
6. 다음 단계는 `draw-storyboard`라고 알린다.

## 쓰는 형식

```yaml
story:
  logline: 내가 만든 게임이 친구 컴퓨터에서만 빨라서, 고쳤더니 더 망가지고, 결국 시계를 둘로 나눠 고친다.
  protagonist: 나 (인디 게임을 처음 만들어 친구에게 보여 준 개발자)
  stakes: 친구가 내 게임이 버그투성이에 불공평하다며 그만하려 한다
  question: 같은 게임인데 왜 친구 화면에서만 적이 빠를까?
  structure: mistake        # mistake | mystery | prediction | myth | other
  loop: true                # 마지막 프레임이 첫 프레임 구도로 돌아오는가
sections:                   # 섹션 = 비트
  - id: hook
    title: 친구 화면에서만 빠른 적
    role: hook
    line: 같은 게임인데 친구 화면에서만 적이 두 배 넘게 빨라서 친구가 죽는다
  - id: cause
    title: 프레임마다 3칸
    role: cause
    link: therefore         # but | therefore (첫 비트에는 없음)
    line: 원인은 프레임마다 3칸씩 움직이게 짠 것
  - id: attempt
    title: 흐른 시간만큼
    role: attempt
    link: therefore
    line: 흐른 시간만큼 움직이게 고친다. 안심한다
  - id: crash
    title: 바닥을 뚫다
    role: escalate
    link: but
    line: 렉 한 번에 캐릭터가 바닥을 뚫는다
  # turn → resolve → payoff …
```

`role`: `hook` `setup` `cause` `attempt` `escalate` `turn` `predict` `reveal` `resolve` `payoff`. 첫 비트는 `hook`, 마지막은 `payoff`나 `resolve`. `mistake` 구조에는 `attempt`와 `escalate`가 있어야 한다.

기존 섹션이 있는 에피소드라면 섹션 `id`를 바꿀 때 컷 파일의 `section`도 함께 바꾼다.

## 점검표

- 한 문장 요약이 개념 하나를 말하는가
- 첫 비트가 정의가 아니라 장면인가
- 주인공("나")과 걸린 것이 분명한가
- 모든 비트가 "그런데/그래서"로 이어지고, "그런데"가 하나 이상인가
- 비유가 하나뿐인가
- 시청자가 예측하거나 "나라도 그랬겠다" 할 순간이 있는가
- 마지막 비트가 처음 문제를 풀어 주는가
- 다루지 못한 내용을 다음 편 후보로 사용자에게 알렸는가
