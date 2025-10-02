# Cursor Prompts – FluffyChat 기반 사내 메신저

> 이 문서는 Cursor(Chat/Tasks)에서 바로 복사-붙여넣기 하여 사용할 **표준 프롬프트 모음**입니다. 각 항목은 *목표/요구/검증*을 포함합니다. 필요 시 `docs/PLAN.md`를 참조하도록 지시하세요.

---

## 0) 공통 규칙 헤더(모든 작업 시작 시 붙이기)
이 작업은 docs/PLAN.md의 규칙과 범위를 따른다.

코드 스타일: .cursorrules 준수(Null-safety, Material 3, l10n, 로깅 보안)

출력 형식: 변경 파일 목록 → 코드 diff → 실행/빌드 명령 → 커밋 메시지(Conventional) → 수동 테스트 체크리스트 → 리스크/롤백 가이드

파일 생성/수정 시 사유와 대안 포함

yaml
코드 복사

---

## A. Sprint 0 (환경/브랜딩)

### A1) 앱 아이콘/스플래시
목표: 앱 아이콘과 스플래시를 모바일/데스크톱에 일괄 적용한다.
요구: flutter_launcher_icons, flutter_native_splash 도입과 플랫폼별 설정, 실행 명령 제시.
검증: dev 빌드에서 새 아이콘/스플래시가 모든 플랫폼에 표시된다.
작업:

설정 파일 생성 → 패키지 설치 → 적용 커맨드 → iOS/Android/Windows/macOS 경로 명시

커밋 메시지: feat: add app icon & splash setup

shell
코드 복사

### A2) 번들/패키지 식별자 변경
목표: Android applicationId / iOS·macOS Bundle ID / Windows 패키지 이름을 회사 규칙으로 변경.
요구: 변경 포인트와 Xcode/Gradle/Windows 설정 경로, 주의사항 정리.
검증: 각 플랫폼 빌드 성공, 앱명/식별자 정상.
작업:

현재 값 검색 → 제안 값 → diff → 빌드 확인 명령

커밋 메시지: chore: rename bundle identifiers

shell
코드 복사

### A3) 테마/폰트(Material3 + 한글 폰트)
목표: 기업 팔레트/다크/라이트 테마와 한글 폰트 적용.
요구: ColorScheme/typography 분리, Pretendard 또는 Noto Sans KR 적용.
검증: 주요 화면 타이포/색상 이슈 없음.
작업:

theme.dart 도입, 글로벌 폰트 설정, 라이선스 표기 위치 안내

커밋 메시지: feat: apply M3 theme and KR font

scss
코드 복사

### A4) l10n(ko/en)
목표: Flutter l10n 구조 구성(ko, en).
요구: l10n/arb 키 생성(홈/채팅/설정), Localizations 설정, 예제 위젯 적용.
검증: 시스템 언어/앱내 스위치 시 문구 반영.
작업:

arb 생성 → delegate 세팅 → 샘플 화면 갱신

커밋 메시지: feat: add l10n with ko/en

yaml
코드 복사

---

## B. Sprint 1 (환경분리/서버/E2EE)

### B1) 환경 분리(dev/stg/prod)
목표: HOMESERVER_URL 등 환경 값을 flavors 또는 --dart-define로 분리.
요구: 주입 DI 구조와 런타임 스위치 토글 구현 제안.
검증: dev↔stg 전환 시 로그인/룸 목록 정상.
작업:

env 읽는 Config 클래스, main_dev/main_stg/main_prod 엔트리 구성 또는 run 스크립트

커밋 메시지: feat: add env configs and DI for homeserver

shell
코드 복사

### B2) Matrix 홈서버 연결 지점 리팩터링
목표: 코드에서 홈서버 URL/토큰 흐름을 시각화하고, Config 기반으로 주입되도록 변경.
요구: 의존성 역전(DI), 테스트 더블 주입 포인트 제시.
검증: 기존 기능 유지, 설정만 바뀌어도 정상 동작.
작업:

의존성 바인딩 레이어 추가, 인터페이스 도입

커밋 메시지: refactor: inject homeserver configs via DI

shell
코드 복사

### B3) E2EE 키 스토리지 확인
목표: Keychain/Keystore 저장 및 백업/복구 정책 점검.
요구: 경로/권한/삭제 시나리오, 로그 마스킹.
검증: 재설치/로그아웃/기기 변경 시 안전 동작.
작업:

보안 점검 체크리스트 포함

커밋 메시지: chore: review e2ee key storage and masking

shell
코드 복사

### B4) 로깅/크래시리포팅
목표: Crashlytics 또는 Sentry 도입, PII 마스킹.
요구: 환경별 로그 레벨, 민감정보 필터.
검증: 크래시 수집/대시보드 확인.
작업:

커밋 메시지: feat: add crash reporting with PII masking

yaml
코드 복사

---

## C. Sprint 2 (푸시/파일전송)

### C1) 푸시 알림(FCM/APNs)
목표: 포그라운드/백그라운드/딥링크 처리.
요구: 토큰 등록, 권한, 테스트 케이스.
검증: 메시지 수신 후 알림 탭→대화방 진입.
작업:

커밋 메시지: feat: integrate push notifications (FCM/APNs)

shell
코드 복사

### C2) 데스크톱 알림
목표: Windows/macOS Native Notification 연동.
요구: 알림 클릭 시 라우팅.
검증: 데스크톱에서 새 메시지 알림 동작.
작업:

커밋 메시지: feat: desktop notifications integration

shell
코드 복사

### C3) 파일전송 UX
목표: 이미지/파일 선택→프리뷰→전송→진행률/재시도.
요구: 실패/취소/재전송 플로우, 대용량 업로드 청크 전략 제안.
검증: 오프라인 후 재접속 시 재시도 정상.
작업:

커밋 메시지: feat: file upload with preview and retry

shell
코드 복사

### C4) 객체스토리지/서명 URL
목표: S3/MinIO 등 외부 스토리지와 서명 URL 연동 설계.
요구: 보안/만료/권한 모델.
검증: 임시 URL 흐름 보고서.
작업:

문서/샘플 코드

커밋 메시지: docs: signed url design and samples

yaml
코드 복사

---

## D. Sprint 3 (데스크톱 패키징/업데이트)

### D1) Windows/macOS 패키징/서명
목표: MSIX/DMG(or zip) 생성과 코드 서명/노터리.
요구: 파이프라인 스크립트와 수동 가이드.
검증: 설치/실행/업데이트 확인.
작업:

커밋 메시지: chore: desktop packaging and code signing setup

shell
코드 복사

### D2) 자동 업데이트 전략
목표: stable/beta 채널과 롤백 전략.
요구: 배포 서버/체크 방식, 사용자 알림 UX.
검증: 샌드박스에서 업데이트→롤백 테스트.
작업:

커밋 메시지: docs: desktop auto-update strategy

shell
코드 복사

### D3) 트레이/시작 옵션/창 관리
목표: 상주형 UX(시작 시 트레이, 최소화, 메시지 뱃지 등).
요구: 플랫폼별 제약/대안.
검증: 재부팅 후 자동 시작 옵션 동작.
작업:

커밋 메시지: feat: tray and window behavior options

yaml
코드 복사

---

## E. Sprint 4 (품질/보안/테스트)

### E1) 성능 최적화(리스트)
목표: 메시지 리스트 60fps 근접.
요구: 가상화/이미지 캐시/const 최적화, 재빌드 최소화.
검증: 프로파일링 리포트 포함.
작업:

커밋 메시지: perf: optimize message list rendering

shell
코드 복사

### E2) 오프라인 큐/백오프/재시도
목표: 네트워크 변동 시 안정적 전송.
요구: 상태 머신/큐 정책/백오프.
검증: 에어플레인 모드 시나리오 통과.
작업:

커밋 메시지: feat: offline queue and retry/backoff

shell
코드 복사

### E3) 테스트 자동화
목표: 단위/통합/스크린샷/골든 테스트 구성.
요구: 핵심 유즈케이스 E2E 흐름 포함.
검증: CI에서 녹색.
작업:

커밋 메시지: test: add unit/integration and golden tests

shell
코드 복사

### E4) 보안 점검
목표: 민감정보 로깅 금지, E2EE 키 백업/복구 UX 확정.
요구: 점검 체크리스트/조치서.
검증: 리뷰 승인.
작업:

커밋 메시지: chore: security review and actions

yaml
코드 복사

---

## F. 리팩터링/코드 리뷰/버그픽스 템플릿

### F1) 리팩터링 요청
이 파일(또는 폴더)의 위젯 트리를 atoms/molecules/organisms로 분해하고, 재빌드 최소화를 위한 const/Selector/ValueListenableBuilder 적용 포인트를 제안해줘.
변경 전/후 구조 다이어그램과 diff를 제공하고, 위험/대안까지 서술.

shell
코드 복사

### F2) 코드 리뷰 체크리스트 생성
이 PR에 대한 체크리스트를 생성해줘.

기능/보안/성능/접근성/테스트/문서 측면의 확인 항목과 예상 리스크 작성.

shell
코드 복사

### F3) 버그 재현/수정
아래 이슈/로그를 바탕으로 재현 스텝을 정리하고, 원인 가설 3가지와 검증 방법, 수정 패치(테스트 포함)를 작성해줘.
수정 후 회귀 테스트 체크리스트 포함.

yaml
코드 복사

---

## G. CI/CD

### G1) GitHub Actions – PR 파이프라인
목표: lint/build/test 자동화.
요구: 캐시 전략, 실패 알림, 아티팩트 업로드.
출력: .github/workflows/pr.yml 제안과 시크릿 키 사용 가이드.

shell
코드 복사

### G2) 릴리스 파이프라인
목표: 태그(v*) 푸시 시 플랫폼별 릴리스 빌드 생성.
요구: 서명/프로비저닝, 릴리스 노트 자동 생성.
출력: release.yml 제안.

yaml
코드 복사

---

## H. 디자인/UX

### H1) 디자인 토큰 적용
목표: 컬러/타이포/간격 토큰화.
요구: tokens.dart 또는 JSON → Theme 변환 레이어.
검증: 테마 스위치 시 일관성 유지.

shell
코드 복사

### H2) 접근성(Accessibility)
목표: 스크린리더, 포커스 순서, 대비, 동적 폰트.
요구: 접근성 체크리스트와 수정 diff.

yaml
코드 복사

---

## I. i18n/분기 처리

### I1) 번역 키 확장
목표: 신규 화면 번역 키 추가와 맥락 설명(주석).
요구: ko/en arb 업데이트, 미사용 키 정리.

shell
코드 복사

### I2) 기능 플래그/실험
목표: Remote config 또는 로컬 플래그로 기능 온/오프.
요구: 안전 롤백 절차.

yaml
코드 복사

---

## J. Matrix 특화 작업

### J1) 메시지 동기화/읽음 상태/타이핑 표시
목표: 멀티 디바이스 일관성 확보.
요구: 이벤트 흐름도, 상태 저장 전략.

shell
코드 복사

### J2) E2EE 키 백업/복구 UX
목표: 사용자 주도 백업/복구(문구, 경고, 실패 복구 경로).
요구: 위험/책임 고지 문구.

shell
코드 복사

### J3) 미디어/썸네일 최적화
목표: 썸네일 캐시/리사이즈 정책 설계.
요구: 네트워크/스토리지 비용 추정.

yaml
코드 복사

---

## K. 성능/프로파일링

### K1) 프레임 드랍 분석
목표: Jank 원인(레이아웃 재계산/이미지 디코딩 등) 파악.
요구: DevTools 캡처/추적 리포트와 개선 패치.

shell
코드 복사

### K2) 메모리/이미지 캐시 전략
목표: 대화방 전환/스크롤 중 메모리 안정화.
요구: 캐시 크기/만료/프리로드 정책.

yaml
코드 복사

---

## 부록: 한 줄 지시 모음
PLAN.md의 Sprint0를 기준으로 4개 태스크를 순서대로 실행하고, 각 태스크마다 변경 파일 목록/명령/커밋 메시지/수동 테스트 체크리스트를 포함해 제안해줘.

dev/stg/prod 환경 분리를 --dart-define 기반으로 구성하고, Config 주입/테스트 방법을 문서화해줘.

메시지 리스트 성능을 프로파일링한 뒤, 재빌드 최소화와 이미지 캐싱 중심으로 패치를 제안해줘.

E2EE 키 백업/복구 UX 초안을 작성하고, 위험 고지 문구와 실패 케이스 대응책을 포함해줘.