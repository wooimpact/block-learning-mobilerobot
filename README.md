# 블록을 이용한 놀이 기반 학습 Temi

**RFID 알파벳 블록 인식판을 설계하고, 외장 케이스 조립 후 발생한 인식 저하를 줄이기 위해 구조를 재설계한 프로젝트입니다.**

한양대학교 ERICA 전자공학부 「모바일 로봇의 이해」 팀 프로젝트 · 2025년 9~12월

어린이가 알파벳 블록을 인식판에 놓아 단어를 만드는 영어 학습 시제품입니다. 저는 팀장을 맡아 역할과 일정을 조율하고, 블록·인식판·외장 케이스의 CAD 설계, 3D 프린팅, 조립과 인식 상태 확인을 담당했습니다.

---

## Portfolio | 프로젝트 포트폴리오

### 블록을 이용한 놀이 기반 학습 모바일 로봇

RFID 기반 알파벳 블록 인식 시스템과 Temi 모바일 로봇을 연동한 영어 학습용 프로젝트입니다.

**[모바일로봇 프로젝트 포트폴리오 V1 다운로드 (PDF)](docs/portfolio/mobile-robot-portfolio-v1-wooyeol.pdf)**

- Author: 이우열
- Role: Team Leader / Hardware Design / CAD / 3D Printing
- Technologies: AutoCAD, RFID, Arduino, WeMos, Firebase, Android, Temi SDK


## 조립 후 인식 저하와 설계 수정

외장 케이스를 조립한 뒤 RFID 리더가 가까운 배치에서 블록 인식이 불안정해졌습니다. 리더 배치 간격과 구조물 두께를 조정해 케이스를 다시 설계했고, 수정안을 출력하고 조립한 상태에서 인식을 반복 확인했습니다. 최종 발표 자료에 케이스 전면 수정이 기록돼 있으며, 시연 영상에서 배치 홈 5개가 있는 시제품을 확인할 수 있습니다. 수정 전후를 같은 조건으로 비교한 인식률 수치는 남아 있지 않습니다.

## 팀의 인식·송신 경로

**알파벳 블록의 RFID 태그 → 인식판의 RFID 리더 → Arduino의 SPI 순차 확인 → WeMos의 Wi-Fi 전송 → Firebase Realtime Database**

팀은 RFID 태그별로 알파벳을 할당하고, 여러 리더를 SPI로 순차 확인해 인식한 데이터를 Wi-Fi로 전송하는 흐름을 발표 자료에 기록했습니다. Arduino와 WeMos 사이의 연결 방식 및 송신 형식은 미확인입니다. Firebase 이후에는 수업에서 대여한 상용 Temi를 활용했습니다. 시연 당시 연동 APK와 로봇을 현재 확보할 수 없어 Temi에서의 수신·동작은 재검증하지 못했습니다.

## 프로젝트 문서

- [인식판 설계와 RFID 문제 해결](docs/hardware/rfid-prototype.md)
- [블록 인식부터 송신까지의 데이터 흐름](docs/software/rfid-data-flow.md)
- [RFID·SPI·Wi-Fi 기술 학습 노트](docs/learning/rfid-spi-wifi.md)
- [인식·송신 구간의 현재 검증 범위와 장비 확보 후 확인 방법](docs/verification/rfid-transmission-validation.md)
- [발표·코드 캡처·시연 영상의 근거 위치](docs/evidence/rfid-source-index.md)


## 시제품과 팀 시연

| 입력: RFID 알파벳 블록 | 출력: Temi 화면 |
| --- | --- |
| ![5슬롯 인식판에 배치된 DANCE 블록](media/photos/dance-blocks.jpg) | ![Temi 화면에 표시된 DANCE](media/photos/temi-dance-display.jpg) |

5슬롯 인식판에 블록을 놓아 `DANCE`를 구성하고, 팀 시연에서 Temi 화면에 같은 단어를 표시했습니다. 원본 시연 영상에는 이어서 Temi가 회전하는 장면이 있습니다. 이 사진들은 당시 시연 기록이며, 인식률 측정이나 RFID부터 Firebase까지의 전 구간을 재검증한 결과는 아닙니다.

추가 사진: [빈 인식판과 케이스](media/photos/rfid-reader-tray.jpg) · [DANCE 시연 중 Temi 전경](media/photos/temi-dance-demo-frame.jpg)
