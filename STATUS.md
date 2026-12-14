# 프로젝트 상태

기준일은 2026년 12월 14일(KST)이다. [확인 근거와 원본 위치](PROJECT_CONTEXT.md) · [확정 사항](DECISIONS.md) · [변경 이력](CHANGELOG.md)

| 항목 | 완료하거나 확인한 내용 | 남은 범위 |
| --- | --- | --- |
| 자료 조사 | 기존 Drive에 파일 21개와 소스 폴더 1개를 확인했다. 최종 발표 11장, 기획 PDF 2쪽, 코드 캡처 6장, 구매·상품 자료, 영상 6개, ZIP과 팀 GitHub를 대조했다. | CAD 원본·도면, 실제 배선과 펌웨어 자료는 미확보 |
| 시스템 복원 | 발표·코드·시연 기반 인식·송신 구조, RFID 기구 변경, 검증 범위 문서를 작성했다. | 보드 간 통신과 Firebase 쓰기 결과의 실증은 미실시 |
| 사후 빌드·검증 | 팀 저장소 `a23b5be` 수동 입력 앱의 디버그 빌드와 APK 서명 검사를 완료했다. 원본 기본 테스트 1개, 별도 문자·사전 검사 14개가 통과했다. | 당시 Firebase 연동 APK와 Temi 장비는 확보 불가. 실장비 RFID·송신 재시험은 미실시 |
| 포트폴리오 | RFID 인식·송신에 초점을 둔 README 및 기술 문서 6개가 PR #2에 있다. 2026년 12월 14일 확인 시 초안·미병합이다. | 사용자가 검토 및 병합을 결정한다. 승인된 시연 미디어나 최종 PDF는 아직 새 Drive 포트폴리오 폴더에 없다. |
| 취업 자료 | 6개 직무의 지원 문장과 자기소개서 원고 2편, 1분 소개와 기술 면접 예상 질문·답변 13개를 작성했다. | Codex의 별도 로컬 작업 사본에서 검토할 수 있다. 새 Drive 포트폴리오 폴더에는 미반영이다. |
| 공통 문서 | `AGENTS.md`, `PROJECT_CONTEXT.md`, `STATUS.md`, `DECISIONS.md`, `CHANGELOG.md`를 관리 변경으로 작성했다. 기존 `README.md`를 공통 복제 대상에 포함한다. | Drive의 실제 동기화 결과와 기준 SHA는 `SYNC_STATUS.md`에서 확인한다. |

원격 조회 시 `main`의 최신 커밋은 `6f6382342b7b204f5defe49ff4067c6fb79bcebe`였고, 기존 포트폴리오 PR #2의 헤드는 `cb54953258f22a19e7ed2d91fabd366166347060`이었다. [개인 저장소 main](https://github.com/wooimpact/block-learning-mobilerobot/tree/main) · [포트폴리오 PR #2](https://github.com/wooimpact/block-learning-mobilerobot/pull/2)

Codex의 이전 작업 사본에는 복원 문서 `docs/temi-system-reconstruction`, 빌드 검증 `verify/temi-android-baseline`, 취업 원고 `docs/temi-career-prep`가 있다. 로컬 초안은 원격 커밋에 반영된 자료와 구분한다.
