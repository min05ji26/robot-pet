# 시스템 구조도

> 14주차 발표용 (SW). 통신 값은 [protocol.md](protocol.md), 상태 흐름은 [fsm.md](fsm.md) 참고.

## 1. 전체 구조

```mermaid
flowchart LR
  subgraph PC["노트북 · LabVIEW (판단)"]
    GUI["앞 패널 GUI<br/>상태 LED · 임계값 슬라이더<br/>거리·배터리 · 로그 차트<br/>비상 정지 · 시험 버튼"]
    MAIN["main.vi<br/>상태머신 (While + Case + SR)"]
    GUI <--> MAIN
  end

  BT(("블루투스 HC-05<br/>9600bps<br/>6바이트 패킷"))

  subgraph ARD["아두이노 Uno · 펌웨어 (실행 + 안전)"]
    FW["robot_pet.ino<br/>receivePacket → handleCommand<br/>주기 작업 · 안전 정지"]
  end

  MAIN -- "명령 0x01~0x07" --> BT
  BT -- "센서·알림 0x81~0x86" --> MAIN
  BT <--> FW

  MIC["MAX4466 마이크 (A0)"] --> FW
  US["HC-SR04 초음파 (D10/D11)"] --> FW
  BAT["배터리 분압 (A1)"] --> FW
  FW --> PCA["PCA9685 (I2C)<br/>→ SG90 꼬리 서보 ch0"]
  FW --> OLED["OLED 표정 (I2C)"]
  FW --> BUZ["피에조 부저 (D12)<br/>멜로디"]
  FW --> L298["L298N (D2~D7)<br/>→ 바퀴 모터 2개"]
```

## 2. 역할 나누기

| | LabVIEW (노트북) | 아두이노 |
|---|---|---|
| 하는 일 | **무엇을 할지 판단**: 상태 전이, 탐색·회피 패턴, 꼬리 흔들기 박자, GUI | **명령 실행**: 모터·서보·표정·멜로디, 센서 값 주기 전송 |
| 안전 | 0x86 받으면 복귀, 비상 정지 버튼 | **LabVIEW 없이 바로 정지**: 10cm 근접, 하트비트 1초 끊김, 6.6V 저전압 |
| 이유 | 상태 로직을 화면으로 보고 고치기 쉬움 | 통신이 끊기거나 늦어도 로봇이 혼자 멈출 수 있어야 함 |

## 3. 전원 구조 (HW) — ⚠️ 소연 확인 필요 (Claude가 기록 기준으로 그림)

```mermaid
flowchart LR
  B["18650 ×2 (8.4V)"] --> BMS --> SW["전원 스위치"]
  SW --> C1["강압① LM2596S 5V"] --> SERVO["PCA9685 V+ → 서보"]
  SW --> C2["강압② LM2596S 5V"] --> LOGIC["아두이노 · 센서 · OLED"]
  SW --> MOT["L298N → 모터"]
  SW --> DIV["분압 10kΩ×2 → A1"]
```

- 서보 전원을 로직과 **따로** 둬서 서보가 움직일 때 아두이노가 리셋되지 않게 했다.

## 4. LabVIEW 파일 구성 (`labview/`)

```mermaid
flowchart TB
  MAIN["main.vi"]
  MAIN --> RX["packet_receive.vi<br/>STX 찾기 · 체크섬 검사"]
  MAIN --> SIG["signals.vi<br/>박수 · 멜로디끝 · 가까움 · 안전정지"]
  MAIN --> NS["next_state.vi<br/>다음 상태 계산"]
  MAIN --> MP["motor_pattern.vi<br/>상태·경과 → 바퀴 방향"]
  MAIN --> TP["tail_pattern.vi<br/>상태·경과 → 꼬리 각도"]
  MAIN --> SV["sensor_values.vi<br/>거리 · 배터리 · 배터리 부족"]
  MAIN --> SL["state_leds.vi<br/>상태 LED 6개"]
  MAIN --> PV["packet_view.vi<br/>받은 패킷 · 마지막 0x84"]
  MAIN --> MT["motor_test.vi<br/>모터 시험 버튼 (대기에서만)"]
  MAIN --> PB["packet_build.vi<br/>[02][CMD][D1][D2][CHK][03]"]
```

| subVI | 입력 → 출력 |
|---|---|
| packet_receive | VISA 바이트 → 유효, CMD, D1, D2 |
| signals | 유효, CMD, D1 → 박수(0x81), 멜로디끝(0x84 & D1=3), 가까움(0x82 & ≤20cm), 안전정지(0x86) |
| next_state | 현재 상태, 신호, 경과ms, 무반응ms → 다음 상태 |
| motor_pattern | 현재 상태, 경과ms → 방향 (0 정지 / 1 전진 / 2 후진 / 4 우회전) |
| tail_pattern | 현재 상태, 경과ms → 꼬리 각도 (60 / 120 / 90) |
| sensor_values | 패킷, 이전 값 → 거리 cm, 배터리 V, 배터리 부족 |
| packet_build | CMD, D1, D2 → 6바이트 문자열 |

**공통 패턴: 바뀔 때만 보내기** — 시프트 레지스터에 이전 값을 두고 `이전 ≠ 지금`일 때만 패킷을 만든다. 20ms 루프마다 같은 명령을 보내지 않아서 블루투스(9600bps)가 막히지 않는다.

## 5. 펌웨어 구성 (`firmware/robot_pet/`)

| 파일 | 내용 |
|---|---|
| `robot_pet.ino` | `loop()`: 패킷 받기 → 명령 처리 → 주기 작업 → 하트비트 감시 → 표정·서보·멜로디 갱신 → 박수 감지 |
| `protocol.h` | CMD 번호, 오류·안전정지 원인, 상태 번호 |
| `face.h` | OLED 표정 6개 (U8g2 페이지 버퍼) |
| `melody.h` | 멜로디 3곡 (PROGMEM), 기다리지 않고 재생 |

- `delay()` 없이 `millis()`로만 시간을 재서, 멜로디·서보가 움직이는 중에도 패킷을 계속 받는다.
- 플래시 58% / SRAM 47% (목표 75% 이하).
