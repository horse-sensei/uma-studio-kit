---
name: plan-episode
description: "Plan a horsesenseitv episode before any storyboard: one-sentence takeaway, audience, length, key analogy and section structure, written to episode.yaml in the uma-episodes repo. Use when the user wants to start a new episode, pick a topic angle, outline sections, or says 에피소드 기획, 새 에피소드, 구성 잡아줘."
---

# plan-episode

에피소드 제작 공정의 첫 단계(기획)다. 결과물은 `episode.yaml` 하나이고, 컷이나 대사는 쓰지 않는다. 다음 단계는 `shape-story`(이야기 설계: 주인공, 질문, 구조, 비트)이고, 그다음 `draw-storyboard`(콘티), 내레이션은 콘티가 나온 뒤 `write-narration`이 쓴다.

## 영상 규격

모든 에피소드는 **세로 1분짜리**다: 9:16(1080×1920), 목표 약 60초, **90초를 넘기지 않는다.** 넘을 것 같으면 늘리지 말고 핵심만 남기거나 다음 편으로 넘긴다.

## 어디에 쓰는가

에피소드 저장소 `uma-episodes`의 `episodes/<슬러그>/episode.yaml`. 저장소 루트에 `docs/cut-format.md`가 있으면 먼저 읽고 그 형식을 따른다. 이 스킬 저장소(uma-studio-kit)에는 쓰지 않는다.

## 절차

1. **사용자에게 묻는다** (없는 것만): 주제, 대상 시청자, 목표 길이(기본 60초, 최대 90초), 꼭 넣고 싶은 데모나 장면.
2. **한 문장 요약(`summary`)을 정한다.** 시청자가 영상을 보고 나서 친구에게 말할 수 있는 문장이다. 정의가 아니라 메커니즘을 담는다. 이것이 정해지기 전에는 다음으로 가지 않는다.
3. **핵심 비유를 정한다.** 필요하면 `find-analogy`를 쓴다. 비유가 깨지는 지점도 함께 기억해 둔다.
4. **섹션(비트)의 초안을 잡는다.** 1분 안에 들어가야 하므로 개념은 **하나**만 다룬다. 비트 구조는 다음 단계 `shape-story`가 확정한다. 여기서는 아래 틀로 초안만 둔다(괄호는 대략의 길이):
   - `hook` 훅 (약 10초): 시청자가 겪어 본 현상이나 질문. 정의로 시작하지 않는다. 첫 3초 안에 궁금하게 만든다.
   - `problem` 문제 (약 15초): 순진한 방법과 그게 깨지는 모습
   - `fix` 해결 (약 20초): 비유 → 실제 메커니즘
   - `demo` 비교 (약 7초, 선택): 차이를 한 화면에서
   - `outro` 정리 (약 5초): 한 문장 요약, 다음 편 예고
   - 다루지 못한 내용은 `episode.yaml`에 넣지 말고 사용자에게 다음 편 후보로 알린다.
5. **`episode.yaml`을 쓴다.**

```yaml
format: 1
slug: game-loop
title: 컴퓨터가 빨라지면 게임도 빨라질까?
summary: 게임은 갱신을 고정된 시간 간격으로 돌리고 그리기와 분리해서, 컴퓨터 속도와 상관없이 같은 속도로 움직인다.
audience: 코딩은 해 봤지만 게임 엔진 내부는 처음인 개발자
target_seconds: 60
analogy: 심판은 정해진 간격으로 판정하고, 중계 카메라는 자기 속도로 찍는다
sections:
  - { id: hook, title: 훅 }
  - { id: problem, title: 프레임에 묶인 게임 }
  - { id: fix, title: 고정 시간 간격 }
  - { id: demo, title: 비교 }
  - { id: outro, title: 정리 }
```

필수: `format`(1), `slug`(폴더 이름과 같음), `title`, `summary`, `sections`(`id`는 소문자·숫자·하이픈). 선택: `audience`, `target_seconds`(기본 60, 최대 90), `analogy`.

6. **확인한다.** 저장소에 `pnpm board check`가 있으면 돌린다. 사실 확인이 필요한 주장은 사용자에게 목록으로 알린다.

## 원칙

- 섹션마다 "이 섹션이 끝나면 시청자가 무엇을 새로 알게 되는가"를 한 줄로 말할 수 있어야 한다. 말할 수 없으면 섹션을 합치거나 뺀다.
- 근거가 불확실한 기술 주장은 단정하지 않고 확인 목록에 올린다.
