---
name: manim-scene
description: "Write and render a Manim (Community Edition) scene for a horsesenseitv episode: algorithms, data structures, timing diagrams and math such as cryptography. Also decides whether Manim, Remotion, D2/Mermaid or a browser simulation fits a scene. Use when the user asks for a Manim scene, an algorithm animation, or says 마님, 애니메이션 장면, 어떤 도구로 그릴까."
---

# manim-scene

horsesenseitv 영상에 들어갈 Manim 장면을 만든다. 이 스킬은 **장면마다 도구를 고르는 기준**도 담고 있다.

## 장면마다 도구 고르기

| 장면 | 도구 |
|---|---|
| 알고리즘, 자료구조, 암호 수학, 타이밍 그래프 | Manim (이 스킬) |
| 네트워크와 프로토콜 흐름, 터미널, 코드 하이라이트 | Remotion (`remotion-scene`) |
| 인프라 구성도 | D2나 Mermaid로 그리고 Remotion으로 움직임 |
| 게임 원리 | 브라우저 캔버스 시뮬레이션(`game-loop-sim`) 녹화 + Remotion |

판단이 애매하면 "수식이나 시간 축이 주인공이면 Manim, UI와 텍스트가 주인공이면 Remotion"으로 정한다.

## 환경 확인

Manim Community Edition은 Python 3.9 이상과 FFmpeg가 필요하다. LaTeX는 `MathTex`/`Tex`를 쓸 때만 필요하다.

```bash
python3 --version
ffmpeg -version | head -1
manim --version            # 없으면 아래로 설치
# 권장: 프로젝트별 가상환경
uv venv && uv pip install manim   # 또는 python3 -m venv .venv && .venv/bin/pip install manim
latex --version            # MathTex를 쓸 때만
```

설치가 안 되어 있으면 사용자에게 알리고 설치 명령을 제안한다. 사용자 동의 없이 전역 설치하지 않는다.

## 컷 파일과 연결

에피소드는 `uma-episodes` 저장소에서 컷 단위로 관리한다(`docs/cut-format.md`). 컷 하나를 구현할 때:

1. `episodes/<슬러그>/cuts/c###.md`를 읽는다. `## 화면`, `## 레이아웃`, `## 내레이션`이 구현의 기준이다. 콘티와 다르게 만들어야 하면 먼저 사용자에게 묻는다.
2. `seconds.actual`이 있으면 그 길이에, 없으면 `seconds.estimate`에 맞춘다.
3. 구현을 시작하면 `status.key`를 `wip`, 끝나면 `review`로 바꾼다. 렌더 결과를 `episodes/<슬러그>/renders/c###.mp4`에 두고 `status.render`를 `done`으로 바꾼다.
4. 다른 섹션과 다른 공정 상태는 건드리지 않는다.

## 작성 규칙

- 장면 하나는 클래스 하나, 길이는 대략 10~40초. 긴 설명은 여러 장면으로 나눈다.
- 파일 위치: 에피소드 저장소 `uma-episodes`의 `episodes/<에피소드-슬러그>/manim/c010_<이름>.py`
- 채널 규격은 세로 1080×1920, 30fps다. `manim -r 1080,1920 --fps 30 file.py SceneName`(미리보기는 `-ql -r 540,960`). 화면 아래 약 400px는 Shorts UI에 가려지므로 비워 둔다. 필요하면 `--format=mov -t`로 투명 배경.
- 컷 하나에 Scene 클래스 하나를 기본으로 하고, 클래스 이름은 `C010SomeTitle`처럼 컷 번호로 시작한다. docstring에 컷의 내레이션을 적는다.
- 색은 상수로 모아 둔다. 채널 스타일 규칙이 정해지기 전까지는 Manim 기본 팔레트를 쓰되 의미별로 일관되게(입력=BLUE, 갱신=GREEN, 렌더=YELLOW 등).
- `self.wait()`로 대사가 들어갈 여유를 둔다.

## 게임 루프 예시: 고정 시간 간격 타임라인

```python
from manim import *

UPDATE, RENDER = GREEN, YELLOW

class FixedTimestep(Scene):
    """대사: 갱신은 정해진 간격으로, 그리기는 화면이 준비될 때마다."""
    def construct(self):
        axis = NumberLine(x_range=[0, 100, 16.67], length=12, include_numbers=False)
        label = Text("time (ms)", font_size=24).next_to(axis, DOWN)
        self.play(Create(axis), FadeIn(label))
        updates = VGroup(*[
            Line(UP * 0.4, ORIGIN, color=UPDATE).move_to(axis.n2p(t) + UP * 0.3)
            for t in range(0, 101, 10)  # 100Hz 갱신
        ])
        renders = VGroup(*[
            Dot(axis.n2p(t) + DOWN * 0.3, color=RENDER)
            for t in [0, 16.7, 33.3, 50, 66.7, 83.3, 100]  # 60Hz 렌더
        ])
        self.play(LaggedStart(*[Create(u) for u in updates], lag_ratio=0.15))
        self.play(LaggedStart(*[FadeIn(r) for r in renders], lag_ratio=0.15))
        self.wait(2)
```

## 참고

커뮤니티의 `adithya-s-k/manim_skill`(3Blue1Brown 스타일)은 참고만 하고 내용을 복사하지 않는다.
