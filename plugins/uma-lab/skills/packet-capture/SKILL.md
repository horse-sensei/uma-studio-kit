---
name: packet-capture
description: "Set up a reproducible, isolated Docker network and capture packets with tcpdump or tshark to demonstrate a protocol for a horsesenseitv episode, such as TCP handshakes, DNS, or UDP game-server ticks. Only targets containers you create yourself. Use when the user asks for a packet capture demo, a network lab, a Wireshark or tcpdump example, or says 패킷 캡처, 네트워크 실습."
---

# packet-capture

직접 만든 Docker 네트워크 안에서 패킷을 캡처해 프로토콜 동작을 보여 주는 실습 환경을 만든다.

## 안전 원칙 (반드시 지킨다)

- 캡처와 실습은 **이 스킬로 직접 만든 격리 환경(Docker 네트워크와 컨테이너) 안에서만** 한다.
- 실제 서비스, 공개 서버, 회사나 학교 네트워크, 남의 시스템을 대상으로 하지 않는다. 호스트의 실제 네트워크 인터페이스(`en0`, `eth0` 등)는 캡처하지 않는다.
- 사용자가 외부 대상을 요청하면 거절하고 같은 현상을 격리 환경에서 재현하는 방법을 제안한다.
- 캡처 파일에 개인정보, 토큰, 실제 IP가 들어가지 않게 한다. 영상에 나오는 화면도 같다.
- 이 원칙은 YouTube 정책과 법적 문제를 피하기 위한 것이다. 영상 안에서도 "직접 만든 실습 환경"이라고 밝힌다.

## 환경 확인

```bash
docker --version && docker compose version
docker info >/dev/null && echo "docker daemon ok"
```

Docker가 없거나 데몬이 꺼져 있으면 사용자에게 알리고 멈춘다.

## 컷 파일과 연결

이 데모는 `uma-episodes`의 컷(`tool: capture`)을 위해 만든다. 해당 컷 파일(`episodes/<슬러그>/cuts/c###.md`)의 `## 화면`과 `## 레이아웃`을 기준으로 무엇을 녹화할지 정하고, 작업을 시작하면 `status.key`를 `wip`, 녹화까지 끝나면 `review`로 바꾼다. 녹화 파일은 `episodes/<슬러그>/renders/c###.mp4`에 둔다.

## 구성

위치: 에피소드 저장소 `uma-episodes`의 `episodes/<에피소드-슬러그>/labs/<데모-이름>/`. 이 스킬 저장소(uma-studio-kit)에는 만들지 않는다.

```yaml
# compose.yaml
name: uma-<데모-이름>
networks:
  lab:
    internal: true          # 외부 인터넷과 격리
    ipam:
      config: [{ subnet: 10.77.0.0/24 }]
services:
  server:
    image: alpine:3
    command: ["sh", "-c", "apk add --no-cache socat && socat -v UDP-RECVFROM:7777,fork EXEC:cat"]
    networks: { lab: { ipv4_address: 10.77.0.10 } }
  client:
    image: alpine:3
    command: ["sleep", "infinity"]
    networks: { lab: { ipv4_address: 10.77.0.20 } }
  capture:
    image: nicolaka/netshoot
    network_mode: "service:server"   # server의 네트워크 네임스페이스만 본다
    command: ["tcpdump", "-i", "eth0", "-w", "/out/capture.pcap"]
    volumes: ["./out:/out"]
```

- `internal: true`로 외부와 격리한다. 이미지 안에서 패키지를 받아야 하면 미리 빌드한 이미지를 쓰거나, 설치 단계만 별도 네트워크에서 하고 실습 네트워크는 격리 상태로 둔다고 사용자에게 설명한다.
- 서브넷은 사설 대역을 쓰고 고정 IP를 줘서 영상 속 주소가 매번 같게 한다.
- `README.md`에 실행(`docker compose up -d`), 재현 명령, 정리(`docker compose down -v`)를 적는다.

## 게임 루프 에피소드 예시: 서버 tick rate 보기

1. 클라이언트에서 UDP로 입력 패킷을 보내고, 서버가 고정 간격(예: 20Hz)으로 상태 패킷을 보내는 작은 스크립트를 만든다.
2. `capture` 컨테이너로 캡처한 뒤 `tshark -r out/capture.pcap -T fields -e frame.time_relative -e ip.src -e udp.length`로 간격을 뽑는다.
3. 패킷 간격이 tick 간격(50ms)과 맞는지 보여 주고, 렌더링 FPS와는 무관하다는 점을 `game-loop-sim`과 연결한다.

## 끝나면

`docker compose down -v`로 정리하고 `out/`의 캡처 파일에 민감한 정보가 없는지 확인한다.
