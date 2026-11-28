---
name: write-narration
description: "Write narration for a horsesenseitv episode cut by cut after the storyboard exists, filling the narration section of each cut file in the uma-episodes repo so the voice adds only what the picture cannot say. Use when the user asks for narration, voice-over, dialogue lines, or says 내레이션, 대사 써줘, 나레이션."
---

# write-narration

에피소드 제작 공정의 내레이션 단계다. **콘티(컷 파일의 화면, 의도, 레이아웃)가 먼저 있어야 한다.** 그림을 보고 거기에 목소리를 붙인다.

## 시작 전

- 에피소드 저장소 `uma-episodes`에서 작업한다. `docs/cut-format.md`가 있으면 먼저 읽는다.
- `episodes/<슬러그>/episode.yaml`과 `cuts/*.md`를 모두 읽는다.
- `status.storyboard`가 `done`이 아닌 컷이 있으면 사용자에게 알리고, 그 컷은 건너뛰거나 콘티부터 확정하자고 제안한다.

## 원칙

- 영상은 세로 1분짜리다(목표 60초, 최대 90초). 문장은 짧게, 한 문장 한 정보.
- **화자는 1인칭 "나"다.** 강의하지 않고 겪은 일을 말한다. "~입니다"보다 "~했어요/~거든요" 같은 구어체.
- `episode.yaml`의 비트 `link`를 대사에 살린다: `but` 비트의 첫 문장은 "근데", "그런데" 같은 반전으로, `therefore`는 "그래서", "그러니까"로 시작할 수 있다. "그리고"로 잇지 않는다.
- 훅 컷의 첫 문장은 `story.question`을 시청자가 품게 만드는 말이다. 답을 먼저 말하지 않는다.

- **그림이 말하는 것은 말하지 않는다.** 화면에 "FPS 30"이 크게 떠 있으면 "지금 FPS가 30입니다"라고 읽지 않는다. 대신 그 숫자가 왜 중요한지 말한다.
- **그림이 못 하는 것을 채운다:** 이유, 연결("그런데"), 시청자가 품을 질문, 감정과 농담.
- 컷의 `seconds.estimate`에 맞춘다. 한국어 내레이션은 대략 초당 4~5음절이다. 크게 넘치면 문장을 줄이거나, 사용자에게 컷을 늘리거나 나누자고 제안한다(콘티를 직접 고치지는 않는다).
- 문단 하나가 한 호흡이다. 녹음할 때 끊어 읽는 단위가 된다.
- 용어는 처음 나올 때 한 번 풀어 쓴다. 영어 용어는 한국어 설명과 함께.
- 컷끼리 이어지게 쓴다. 앞 컷의 마지막 문장과 다음 컷의 첫 문장을 이어 읽어 본다.
- 첫 컷(훅)과 마지막 컷(정리)은 `episode.yaml`의 `summary`와 호응하게 쓴다.
- 확인되지 않은 기술 주장은 단정하지 않고 `## 메모`에 "확인 필요: …"로 적는다.

## 쓰는 법

각 컷 파일의 `## 내레이션` 섹션만 채우고 `status.narration`을 바꾼다. 사용자 확인 전이면 `review`, 확인을 받았으면 `done`. 다른 섹션과 다른 공정 상태는 건드리지 않는다.

```markdown
## 내레이션
옛날 게임 중에는 컴퓨터를 바꾸면 게임이 빨라지는 것들이 있었습니다.

더 좋은 컴퓨터를 샀는데, 왜 적이 더 빨리 달려올까요?
```

## 끝나면

1. `pnpm board check`가 있으면 돌린다.
2. 컷마다 예상 초와 내레이션 음절 수로 잡은 길이를 표로 보여 주고, 많이 어긋나는 컷을 짚는다.
3. 다음 단계는 녹음이다. 녹음 파일을 `audio/c010.wav`처럼 두면 스튜디오 프로그램이 실제 길이를 읽을 수 있다고 알린다.
