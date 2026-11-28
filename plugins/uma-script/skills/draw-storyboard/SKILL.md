---
name: draw-storyboard
description: "Break a planned horsesenseitv episode into cuts and write the storyboard and layout for each cut as cut files (cuts/c010.md) in the uma-episodes repo, before any narration is written. Use when the user asks for a storyboard, conte, cut list, shot breakdown, or says 콘티, 스토리보드, 컷 나눠줘, 레이아웃."
---

# draw-storyboard

에피소드 제작 공정의 콘티(storyboard)와 레이아웃(layout) 단계다. 애니메이션 현장의 그림콘티처럼 **그림(화면)이 먼저**이고, 대사는 쓰지 않는다. 내레이션은 다음 단계에서 `write-narration`이 콘티를 보고 쓴다.

## 영상 규격

모든 에피소드는 **세로 1분짜리**다: 9:16(1080×1920), 목표 약 60초, **90초를 넘기지 않는다.** 넘을 것 같으면 늘리지 말고 핵심만 남기거나 다음 편으로 넘긴다.

## 시작 전

- 에피소드 저장소 `uma-episodes`에서 작업한다. 루트의 `docs/cut-format.md`가 있으면 **반드시 먼저 읽는다.** 이 스킬의 요약보다 그 문서가 우선한다.
- `episodes/<슬러그>/episode.yaml`이 있어야 한다. 없으면 `plan-episode`를 먼저 하자고 제안한다.
- 이미 컷 파일이 있으면 덮어쓰지 않는다. 고치거나 끼워 넣는다.

## 컷 나누기

- 컷 하나 = 화면 전환 없이 한 가지를 보여 주는 단위. **2~5초가 기본, 길어도 15초.** 1분 영상이면 보통 10~15컷.
- `episode.yaml`에 `story`와 비트(`role`, `link`, `line`)가 있으면 그대로 따른다. 없으면 `shape-story`를 먼저 하자고 제안한다. 비트의 `line`이 컷들로 보여야 한다.
- **첫 컷은 4초 이내**이고 이미 벌어진 장면으로 시작한다. 제목 카드나 정의로 시작하지 않는다.
- `story.loop`가 `true`면 마지막 컷의 마지막 프레임을 첫 컷의 첫 프레임과 같은 구도로 맞추고 `## 메모`에 적는다.
- 비유는 `analogy` 하나만 쓴다. 다른 비유가 필요해 보이면 사용자에게 묻는다.
- 한 컷에 전달할 것은 하나다. 둘이면 나눈다.
- 섹션(`episode.yaml`의 `sections`)마다 컷을 배정한다. 모든 섹션에 컷이 하나 이상 있어야 한다.
- 예상 길이 합이 `target_seconds`(기본 60)에 가깝게, **90초는 절대 넘지 않게** 한다. 콘티 단계의 예상 길이는 대사가 없으므로 "이 화면을 이해하는 데 필요한 시간"으로 잡는다.
- 번호는 10 단위(10, 20, 30 …), 파일 이름은 `c010.md`. 사이에 넣을 때는 빈 번호(15)를 쓴다.

## 컷마다 쓸 것

`## 화면`: 시청자가 보는 것을 **움직임 순서대로** 쓴다. "설명한다", "보여 준다" 대신 화면에 무엇이 나타나고 어떻게 변하는지 쓴다.
`## 의도`: 이 컷이 전달할 것 한두 문장.
`## 레이아웃`: 구도(무엇이 어디에, 크기), 카메라(고정/줌/패닝), 들어오고 나가는 전환. 세로 1080×1920 화면 기준으로 위/가운데/아래 정도로 충분하다. 요소는 위아래로 쌓는다. 화면 아래 약 400px와 오른쪽 가장자리는 Shorts UI에 가려지므로 글자와 핵심 동작을 두지 않는다.
`## 내레이션`: 비워 둔다.
`## 메모`: 사실 확인이 필요한 것, 데모 의존성.

도구(`tool`)는 장면마다 고른다.

| 장면 | tool |
|---|---|
| 알고리즘, 자료구조, 수학, 시간 축 그래프 | `manim` |
| 네트워크 흐름, 코드 하이라이트, 터미널, UI | `remotion` |
| 인프라 구성도 | `diagram` |
| 브라우저 시뮬레이션 녹화 | `sim` |
| 패킷 캡처, 실제 터미널 녹화 | `capture` |
| 기존 영상 | `footage` |
| 타이틀, 검은 화면 | `none` |

## 컷 파일 형식 (요약)

```markdown
---
cut: 10
section: hook
title: 빨라지는 옛날 게임
tool: manim
seconds:
  estimate: 8
  actual: null
status:
  storyboard: done
  layout: done
  narration: todo
  recording: todo
  key: todo
  render: todo
---

## 화면
…

## 의도
…

## 레이아웃
…

## 내레이션

## 메모
```

`status` 값은 `todo | wip | review | done | retake`. 이 스킬은 `storyboard`와 `layout`만 바꾼다. 사용자 확인 전이면 `review`, 확인을 받았으면 `done`으로 둔다.

## 끝나면

1. 저장소에 `pnpm board check`가 있으면 돌려서 오류를 고친다.
2. 사용자에게 컷 목록(번호, 제목, 도구, 예상 초)과 예상 총 길이를 표로 보여 준다. 스튜디오 프로그램(`pnpm board`)의 콘티 보기에서 확인할 수 있다고 알린다.
3. 다음 단계는 `make-animatic`(움직이는 시안으로 흐름 확인)과 `write-narration`이라고 알린다.
