# FluffyChat 기반 사내 메신저 – 프로젝트 계획서 (PLAN)

본 문서는 FluffyChat(Flutter, Matrix 클라이언트) 포크를 **Cursor AI 중심**으로 커스터마이즈하여 사내 메신저(Mobile + Desktop)를 구축하기 위한 실행 계획입니다.

---

## 1. 목표
- **브랜딩 적용**: 앱명/아이콘/컬러/폰트/다국어(ko-KR) 반영
- **서버 연동**: 사내 Matrix(Synapse) 또는 평가용 퍼블릭 홈서버 연결(개발/스테이징/운영 분리)
- **핵심 기능 MVP**: 로그인, 1:1/그룹채팅, 파일전송(기본), 푸시 알림, E2EE 유지
- **멀티플랫폼 빌드**: iOS/Android/Windows/macOS 패키징 및(필요 시) 자동 업데이트 준비
- **CI/CD**: GitHub Actions 기반 빌드 파이프라인(브랜치 전략/버전 태깅 포함)
- **보안/품질**: 린트/테스트/비밀정보 관리/크래시 리포팅

---

## 2. 범위 & 산출물
- **브랜딩된 앱**(dev/stg/prod): 모바일/데스크톱 빌드 아티팩트
- **환경설정 체계**: dart-define 또는 flavors로 홈서버/푸시 키/로깅 레벨 분리
- **CI/CD 스크립트**: GitHub Actions 워크플로우(yml)
- **개발 가이드**: 커밋 규칙, PR 템플릿, 코딩 컨벤션(.cursorrules)
- **테스트 시나리오**: E2EE, 동기화, 알림, 파일전송, 오프라인 큐/재시도

---

## 3. 사전 조건
- FluffyChat 포크 저장소(Private 권장)
- Flutter 3.x, Xcode/Android SDK, Node(optional), GitHub Actions 권한
- 사내 Matrix 서버(Synapse) 또는 테스트용 홈서버 주소
- FCM/APNs 인증 정보(스테이징/운영 분리)

---

## 4. 프로젝트 운영

### 4.1 브랜치 전략
- `main`: 운영 릴리스
- `develop`: 통합 개발
- `feature/*`: 기능 단위 작업
- `release/*`: 릴리스 후보
- `hotfix/*`: 운영 긴급 수정

### 4.2 버전/태깅
- `MAJOR.MINOR.PATCH` (예: `0.1.0`), 릴리스 태그: `v0.1.0`
- 릴리스 노트: 기능/버그/보안/마이그레이션 구분

### 4.3 커밋 규칙(Conventional Commits)
- `feat:`, `fix:`, `chore:`, `refactor:`, `docs:`, `test:` 등

---

## 5. Cursor AI 설정

### 5.1 `.cursorrules` (루트 파일)
