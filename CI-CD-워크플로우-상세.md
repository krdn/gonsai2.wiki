# CI/CD 워크플로우 상세

각 GitHub Actions 워크플로우의 상세 설명입니다.

---

## 1. Lint (lint.yml)

### 트리거
- Push: `main`, `develop`, `feature/*`
- Pull Request: `main`, `develop`

### 작업 내용

| Job | 설명 |
|-----|------|
| `lint` | ESLint 실행, TypeScript 타입 체크 |
| `format` | Prettier 포맷 검사 |
| `build-check` | 백엔드/프론트엔드 빌드 검증 |
| `commitlint` | 커밋 메시지 규칙 검사 (PR만) |

### 성공 조건
- 모든 lint 규칙 통과
- 포맷팅 검사 통과
- TypeScript 타입 에러 없음
- 빌드 성공

---

## 2. Security (security.yml)

### 트리거
- Push: `main`, `develop`
- Pull Request: `main`, `develop`
- Schedule: 매주 일요일 00:00 UTC

### 작업 내용

| Job | 도구 | 설명 |
|-----|------|------|
| `codeql` | CodeQL | 정적 코드 분석 (SAST) |
| `dependency-audit` | npm audit | 의존성 취약점 검사 |
| `trivy-scan` | Trivy | 파일시스템 보안 스캔 |
| `secret-scan` | TruffleHog | 시크릿 키 탐지 |
| `license-check` | license-checker | 라이센스 준수 검사 |

### 결과 확인
- GitHub Security 탭
- PR의 Security 알림
- Actions Summary

---

## 3. Test (test.yml)

### 트리거
- Push: `main`, `develop`
- Pull Request: `main`, `develop`

### 작업 내용

| Job | 설명 | 서비스 |
|-----|------|--------|
| `unit-tests` | 유닛 테스트 (Node 18.x, 20.x) | - |
| `integration-tests` | 통합 테스트 | MongoDB 7, Redis 7 |
| `e2e-tests` | E2E 테스트 (Cypress) | - |
| `coverage-report` | 커버리지 리포트 | - |

### 커버리지 임계값
- Branches: 70%
- Functions: 70%
- Lines: 70%
- Statements: 70%

---

## 4. Build (build.yml)

### 트리거
- Push: `main`, `develop` (apps/, package.json, Dockerfile 변경 시)
- Pull Request: `main`, `develop`
- Manual: workflow_dispatch

### 작업 내용

| Job | 설명 |
|-----|------|
| `build-backend` | 백엔드 Docker 이미지 빌드 |
| `build-frontend` | 프론트엔드 Docker 이미지 빌드 |
| `trivy-image-scan` | 이미지 보안 스캔 |
| `build-summary` | 빌드 결과 요약 |

### 이미지 태그 규칙
```
ghcr.io/{owner}/{repo}/backend:{tag}
ghcr.io/{owner}/{repo}/frontend:{tag}

태그 유형:
- branch명 (예: main, develop)
- PR 번호 (예: pr-123)
- SHA (예: abc1234)
- latest (main 브랜치만)
```

### 캐싱 전략
- Docker Buildx + GitHub Actions Cache
- 예상 빌드 시간 단축: 50-70%

---

## 5. Deploy (deploy.yml)

### 트리거
- Push: `main`
- Manual: workflow_dispatch

### 배포 단계

```mermaid
graph TD
    A[Pre-deploy Checks] --> B[Build Images]
    B --> C[Deploy to Server]
    C --> D{Health Check}
    D -->|Success| E[Complete]
    D -->|Failure| F[Rollback]
```

### 작업 내용

| 단계 | 설명 |
|------|------|
| 1. Pre-deploy | Lint, Type Check, Unit Tests |
| 2. Build | Docker 이미지 빌드 & 푸시 |
| 3. Deploy | SSH로 서버 접속, 이미지 Pull |
| 4. Health Check | 10회 재시도 (10초 간격) |
| 5. Rollback | 실패 시 자동 롤백 |

### 수동 실행 옵션
- `environment`: production (기본값)
- `skip_tests`: false (기본값)

---

## 6. Performance (performance.yml)

### 트리거
- Push: `main`, `develop`
- Pull Request: `main`, `develop`
- Manual: workflow_dispatch

### 작업 내용

| Job | 도구 | 설명 |
|-----|------|------|
| `lighthouse` | Lighthouse CI | 성능, 접근성, SEO 점수 |
| `bundle-analysis` | Next.js Analyzer | 번들 크기 분석 |
| `api-benchmark` | k6 | API 성능 벤치마크 |

### Lighthouse 임계값

| 지표 | 목표 | 수준 |
|------|------|------|
| Performance | ≥ 70 | warn |
| Accessibility | ≥ 90 | error |
| Best Practices | ≥ 80 | warn |
| SEO | ≥ 80 | warn |

### Core Web Vitals 임계값

| 지표 | 최대값 |
|------|--------|
| First Contentful Paint | 2000ms |
| Largest Contentful Paint | 3000ms |
| Cumulative Layout Shift | 0.1 |
| Total Blocking Time | 500ms |

---

## 7. Release (release.yml)

### 트리거
- Tag Push: `v*.*.*`
- Manual: workflow_dispatch

### 릴리스 프로세스

```
1. Validate → 2. Build Images → 3. Generate Changelog → 4. Create Release
```

### 작업 내용

| 단계 | 설명 |
|------|------|
| Validate | 버전 검증, 테스트 실행, 빌드 |
| Build | 버전 태그로 Docker 이미지 생성 |
| Changelog | PR 기반 자동 변경 내역 생성 |
| Release | GitHub Release 생성 |

### Changelog 카테고리

| 라벨 | 카테고리 |
|------|----------|
| `feature`, `enhancement` | 🚀 Features |
| `bug`, `fix` | 🐛 Bug Fixes |
| `documentation`, `docs` | 📚 Documentation |
| `chore`, `maintenance` | 🔧 Maintenance |
| `security` | 🔒 Security |

### 릴리스 생성 방법

```bash
# 태그로 릴리스
git tag v1.0.0
git push origin v1.0.0

# 또는 수동 실행
Actions → Release → Run workflow
```

---

## 관련 문서

- [[CI-CD-파이프라인]] - 파이프라인 개요
- [[CI-CD-설정-가이드]] - 설정 방법
- [[CI-CD-트러블슈팅]] - 문제 해결

---
```
  🚀 다음 단계

  이제 CI/CD 워크플로우를 커밋하고 푸시하면 자동으로 실행됩니다:

  cd /home/gon/projects/gonsai2
  git add .
  git commit -m "ci: implement comprehensive CI/CD pipeline"
  git push origin feature/error-msg

```


**생성일**: 2025-11-21
