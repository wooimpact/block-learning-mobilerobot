# 프로젝트 맥락

## 배경과 범위

「블록을 이용한 놀이 기반 학습 Temi」는 한양대학교 ERICA 전자공학부 「모바일 로봇의 이해」에서 2025년 9~12월에 수행한 팀 프로젝트다. 어린이가 RFID 알파벳 블록을 인식판에 놓아 영어 단어를 만드는 시제품이며, 수업에서 대여한 상용 Temi를 활용했다. 초기 기획 PDF에는 한글 자모 블록과 Bluetooth를 활용한 퀴즈가 있고, 최종 발표는 영어 알파벳, RFID, Wi-Fi, Firebase 구성을 설명한다.

개인 기여는 팀장으로서 역할·일정 조율, 알파벳 블록·인식판·케이스의 CAD 설계와 3D 프린팅, 조립, 조립 상태에서 발생한 RFID 인식 저하 대응이다. 리더 간격과 구조물 두께를 조정하고 재출력·조립 상태에서 인식을 확인했다. 약 10회의 반복은 참여자 회고다. Arduino/RFID 제어, Firebase 및 Temi 앱 개발은 담당 팀원들의 구현 영역이다.

## 기술 구조와 근거

| 기술 대상 | 현재 근거와 범위 |
| --- | --- |
| RFID·기구·3D 프린팅 | 구매 목록에 RFID-RC522와 Arduino Due가 있다. 블록 시연에서 인식판의 5개 배치 홈과 글자 블록 배치를 관찰했다. 최종 발표 5장은 조립 상태의 인식 저하와 케이스 수정을 기록한다. |
| SPI·복수 리더 | 최종 발표 5·7장은 Arduino 보드 한 대가 여러 리더를 SPI로 순차 확인한다고 설명한다. 실제 리더 수, 핀맵, 전원, RF 동작 순서는 미확인이다. |
| WeMos·Wi-Fi·Firebase | 발표는 WeMos의 Firebase 송신을 설명한다. 수신 코드 캡처에는 `letter_0`~`letter_4`와 정수→문자 변환이 있다. Arduino–WeMos 연결 방식, 송신 펌웨어, 쓰기 로그, 당시 DB 설정은 미확인이다. |
| Android·Temi SDK·시연 | 팀 GitHub에는 수동 숫자 입력용 Android 앱과 Temi SDK 호출이 있다. 영상에서 Temi 화면의 문자 갱신, `DANCE` 회전, `CALL` 통화 UI 진입을 관찰했다. 영상과 특정 APK, RFID 판독, DB 쓰기를 연결할 로그는 확보하지 못했다. |
| 케이스 개선·재현 | 구조 변경과 재출력 경험에 근거해 설명한다. 실제 치수, 전자기적 원인, 개선율, 최종 OLED·ToF 구성과 CAD 원본은 미확인이다. |

포트폴리오에서는 **블록 인식부터 Wi-Fi를 통한 Firebase 송신까지**를 기술 초점으로 사용한다. Firebase 이후는 상용 Temi의 사용 맥락으로 기록한다. 당시 연동 APK와 대여 로봇은 현재 확보할 수 없다. [포트폴리오 검토 PR #2](https://github.com/wooimpact/block-learning-mobilerobot/pull/2)

## 저장소와 자료 위치

| 위치 | 내용과 용도 |
| --- | --- |
| [개인 비공개 GitHub](https://github.com/wooimpact/block-learning-mobilerobot) | 공통 문서의 기준 저장소. 정상 기준은 `main`. 작업별 브랜치와 PR 사용 |
| [기존 팀 GitHub](https://github.com/yunseohello/mobile_robot/tree/a23b5becadbd5ee142b1df11437b948657032d1f) | 당시 수동 입력 Android 소스. 검토한 ZIP 및 풀어 놓은 자료와 파일 47개 일치 |
| [Drive ChatGPT 상위 폴더](https://drive.google.com/drive/folders/1kpkgu_HizqhBs5i8sITayzjoR8pP-Plq) | 사용자가 지정한 상위 폴더 |
| [Drive 모바일로봇 프로젝트](https://drive.google.com/drive/folders/19bv4tkAclAx9ng_nbDsdKZAcMkRVRFGD) | 이미 생성된 4개 하위 폴더의 상위 위치 |
| [프로젝트 문서](https://drive.google.com/drive/folders/1nRB4YT7XjosUWGi3ejb9Q1ILWdhfWg4O) | GitHub 기준 Markdown 복제본 및 `SYNC_STATUS.md` |
| [원본 자료](https://drive.google.com/drive/folders/1QJc60yIqb7Vffa20qE8BDhnO5pi7tyB-) | 과거 코드, 사진, 영상, 관련 기록의 관리 위치 |
| [설계 및 발표자료](https://drive.google.com/drive/folders/1qddyl6qazMhBHQVK6-43ggx8wsIOrDtM) | CAD, 회로·하드웨어 설계자료, 시스템 구성도, 발표·시연 자료의 관리 위치 |
| [포트폴리오](https://drive.google.com/drive/folders/1XoL6TbN0mD5jeq7dRUpHyOLeaGgc197W) | 취업용 포트폴리오, PDF, 기술 설명, 면접 준비 자료의 관리 위치 |
| [기존 모바일 로봇 원본 보관 폴더](https://drive.google.com/drive/folders/1WcFvQgLVh9eawyuEpUpCun9tLY3ybQRp) | 2026년 12월 14일에 재확인. 최종 PPTX, 기획 PDF, 코드 캡처 6장, 구매·상품 자료, 영상 6개, Android ZIP과 소스 폴더가 여기에 있음 |

소스코드는 GitHub와 로컬을, CAD·발표자료·영상·PDF는 Drive를 중심으로 관리한다. 새 원본·설계·포트폴리오 폴더는 2026년 12월 14일 조회 시 비어 있었다. 이번 관리 작업에서는 기존 원본 자료의 위치를 참조로 기록한다.
