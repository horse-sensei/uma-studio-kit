# uma-studio-kit

YouTube 채널 **horsesenseitv**의 교육 자료와 영상 제작을 돕는 에이전트 플러그인 마켓플레이스입니다. 이 채널은 CS, 인프라, 네트워크, 보안 개념과 게임이 동작하는 원리를 재미있게 설명합니다. uma(馬)는 채널명 horsesensei에서 왔습니다.

지원 클라이언트: Pi, Claude Code, Codex, Cursor (Grok Bot은 `.cursor-plugin/plugin.json`을 읽습니다).

## 플러그인

| 플러그인 | 영역 | 스킬 |
|---|---|---|
| [`uma-script`](plugins/uma-script) | 기획, 콘티, 내레이션 | `find-analogy`, `plan-episode`, `shape-story`, `draw-storyboard`, `write-narration` |
| [`uma-visuals`](plugins/uma-visuals) | 시각화: 애니매틱, Manim, Remotion, 장면마다 도구 선택 | `make-animatic`, `manim-scene`, `remotion-scene` |
| [`uma-lab`](plugins/uma-lab) | 실습: 재현 가능한 데모 환경 (Docker 네트워크, 패킷 캡처, 게임 시뮬레이션) | `packet-capture`, `game-loop-sim` |

## 설치

### Claude Code

```bash
claude plugin marketplace add horse-sensei/uma-studio-kit
claude plugin install uma-script@uma-studio-kit
claude plugin install uma-visuals@uma-studio-kit
claude plugin install uma-lab@uma-studio-kit
```

### Codex

```bash
codex plugin marketplace add horse-sensei/uma-studio-kit
```

### Cursor

`.cursor-plugin/marketplace.json`을 읽습니다. 이 저장소를 Cursor 플러그인 마켓플레이스로 추가하세요.

### Pi

플러그인마다 Pi 패키지(`package.json`)가 있습니다.

```bash
pi install git:github.com/horse-sensei/uma-studio-kit
```

또는 필요한 플러그인 폴더(`plugins/<이름>`)를 Pi 설정의 패키지로 추가합니다.

## 함께 설치할 것: 공식 Remotion 플러그인

Remotion 사용법은 [remotion-dev](https://github.com/remotion-dev)가 배포하는 공식 스킬과 플러그인(Claude, Cursor, Codex용)을 따릅니다. **함께 설치하세요.** `uma-visuals`는 이 채널에서 어떤 장면에 어떤 도구를 쓸지와 채널 스타일만 다룹니다. 공식 스킬은 이 저장소에 복사하지 않습니다.

## 필요한 환경

- Manim: Python 3.9 이상, FFmpeg, (수식을 쓰면) LaTeX
- Remotion: Node 18 이상
- 실습: Docker, Docker Compose, 브라우저

각 스킬 앞부분에 설치를 확인하는 절차가 있습니다.

## 영상 규격

모든 에피소드는 세로 1분짜리입니다: 9:16(1080×1920), 목표 약 60초, 최대 90초.

## 제작 공정

애니메이션 제작 공정을 설명 영상에 맞게 옮겼습니다. 콘티가 먼저이고, 내레이션은 콘티를 보고 씁니다.

| 순서 | 공정 | 스킬 |
|---|---|---|
| 0 | 기획 (`episode.yaml`) | `find-analogy`, `plan-episode` |
| 0.5 | 이야기 설계 (주인공, 질문, 구조, 비트) | `shape-story` |
| 1~2 | 콘티, 레이아웃 (컷 파일) | `draw-storyboard` |
| 2 | 애니매틱 (움직이는 시안으로 흐름 확인) | `make-animatic` |
| 3 | 내레이션 | `write-narration` |
| 4 | 녹음 | 사람 |
| 5~6 | 원화, 렌더 | `manim-scene`, `remotion-scene`, `game-loop-sim`, `packet-capture` |

컷 파일 형식은 `uma-episodes/docs/cut-format.md`가 기준입니다.

## 에피소드 저장소와의 관계

이 저장소에는 **스킬만** 둡니다. 대본, Manim과 Remotion 장면, 실습 코드 같은 에피소드 결과물은 별도 저장소 `uma-episodes`에 둡니다.

```
uma-episodes/
├── remotion/                  # 모든 에피소드가 함께 쓰는 Remotion 프로젝트
│   └── src/{uma,episodes/<슬러그>}/
├── apps/board/                # 스튜디오 프로그램: 제작진행표, 컷 상세, 콘티 보기
└── episodes/<슬러그>/
    ├── episode.yaml
    ├── cuts/c010.md …
    ├── manim/
    └── labs/
```

## 안전 원칙

보안과 네트워크 실습은 **직접 만든 격리 환경(Docker 등)에서만** 합니다. 실제 서비스나 남의 시스템을 대상으로 하지 않습니다.

## 기여 규칙

- 플러그인 이름은 `uma-<영역 명사>`, 스킬 이름은 `동사-목적어`로 짓습니다. 스킬 이름은 모든 플러그인을 통틀어 겹치면 안 됩니다(Pi는 이름만으로 구분합니다).
- 이름은 소문자, 숫자, 하이픈만 쓰고(`--` 금지) 64자 이하로 합니다. description은 1024자 이하로 쓰고, YAML 값에 `: `가 있으면 따옴표로 감쌉니다.
- 플러그인은 [plugsmith](https://github.com/kodingwarrior/calliopi)로 만들고 검사합니다. 플러그인 폴더마다 실행합니다.

  ```bash
  plugsmith add skill <이름>      # 플러그인 폴더에서
  plugsmith sync && plugsmith lint --strict && plugsmith doctor --strict
  ```

  `doctor`는 저장소 루트에서 돌리지 마세요. 마켓플레이스 파일을 읽지 않아 루트에서는 실패로 나옵니다.
- 플러그인을 추가하면 루트의 마켓플레이스 파일 세 개(`.claude-plugin/`, `.cursor-plugin/`, `.agents/plugins/`)에 직접 항목을 추가합니다.

## 라이선스

MIT
