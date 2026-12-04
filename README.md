# robot-pet

디지털시스템설계 팀 프로젝트: 박수에 반응하는 펫로봇 (아두이노 Uno + LabVIEW 블루투스 연동)

| 폴더 | 내용 |
|---|---|
| `firmware/` | 아두이노 스케치 (`fake_arduino/`: LabVIEW 통신 시험용) |
| `labview/` | LabVIEW `.vi` 파일과 구현 가이드 |
| `docs/` | 통신 규칙 표 등 문서 |
| `progress/` | 단계별 진행 기록 (설명 + 스크린샷) |

- 통신 규칙: [통신프로토콜.md](https://github.com/min05ji26/robot-pet/blob/main/docs/통신프로토콜.md) (main 브랜치, 변경 시 HW·SW 둘 다 합의)
- SW 설계 문서 목차: [SW설계문서.md](https://github.com/min05ji26/robot-pet/blob/main/docs/SW설계문서.md)
- HW 담당은 최신 코드를 받아 업로드만 한다.

## 진행 상황

노션 체크리스트 단계별로 나눠 기록한다. 각 폴더의 README에 항목별 설명·테스트·사진이 있다.

| 단계 | 내용 (SW) | 상태 |
|---|---|---|
| [1단계](progress/1단계/) | 가짜 아두이노, 패킷 송신·수신 subVI, 상태머신 뼈대, 박수 → 트리거감지, VISA 연결 | ✅ SW 완료 (통합 점검 ① 대기) |
| [2단계](progress/2단계/) | 펌웨어 receivePacket·handleCommand, 주기 작업, 하트비트, 근접 10cm 정지 | ✅ SW 완료 (통합 점검 ② 대기) |
| [3단계](progress/3단계/) | 표정 drawFace, 멜로디, 소음 블랭킹, SRAM | ✅ SW 완료 (통합 점검 ③ 대기) |
| [4단계](progress/4단계/) | LabVIEW 상태별 동작·전이·탐색 패턴·안전 정지·GUI (+ 소연 요청 시험 버튼) | ✅ SW 완료 |
| [10주차](progress/10주차/) | 중간 점검 이월: 반응 꼬리 흔들기 + 1초 전진, 전체 시나리오 영상 | ✅ SW 완료 (실제 로봇 확인 대기) |
| [5단계](progress/5단계/) | 6.6V 이하 모터 정지 + 경고 LED / 튜닝·버그 | 🚧 6.6V ✅, 튜닝·버그는 실제 로봇 시험 때 |
| 13주차 | 통합 테스트 (함께) | ⏳ |
| [14주차](progress/14주차/) | 시스템 구조도, FSM 상태도, 통신 프로토콜, 설계근거슬라이드 (SW) | ✅ 초안 (소연 확인 대기) |
