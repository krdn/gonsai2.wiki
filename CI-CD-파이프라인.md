# CI/CD 파이프라인 개요

gonsai2 프로젝트의 자동화된 CI/CD 파이프라인 구성입니다.

---

## 📋 목차

- [[CI-CD-워크플로우-상세|워크플로우 상세]]
- [[CI-CD-설정-가이드|설정 가이드]]
- [[CI-CD-트러블슈팅|트러블슈팅]]

---

## 파이프라인 흐름

```
Push/PR → Lint → Test → Security → Build → Deploy
```

## 주요 기능

| 기능 | 설명 | 워크플로우 |
|------|------|------------|
| ✅ 코드 품질 | ESLint, Prettier, TypeScript 검사 | `lint.yml` |
| ✅ 보안 스캔 | CodeQL, Trivy, npm audit | `security.yml` |
| ✅ 자동 테스트 | Unit, Integration, E2E | `test.yml` |
| ✅ Docker 빌드 | 멀티스테이지 + 캐싱 | `build.yml` |
| ✅ 자동 배포 | 헬스체크 + 롤백 | `deploy.yml` |
| ✅ 성능 모니터링 | Lighthouse CI | `performance.yml` |
| ✅ 릴리스 자동화 | Changelog 생성 | `release.yml` |

---

## 워크플로우 구조

```
.github/
├── workflows/
│   ├── test.yml          # 테스트 (Unit/Integration/E2E)
│   ├── lint.yml          # 코드 품질 검사
│   ├── security.yml      # 보안 스캔
│   ├── build.yml         # Docker 이미지 빌드
│   ├── deploy.yml        # 프로덕션 배포
│   ├── performance.yml   # 성능 모니터링
│   └── release.yml       # 릴리스 자동화
├── dependabot.yml        # 의존성 자동 업데이트
└── CODEOWNERS            # 코드 소유자
```

---

## 파이프라인 실행 다이어그램

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   Push/PR   │ ──▶ │    Lint     │ ──▶ │    Test     │
└─────────────┘     └─────────────┘     └─────────────┘
                            │                   │
                            ▼                   ▼
                    ┌─────────────┐     ┌─────────────┐
                    │  Security   │     │   Build     │
                    └─────────────┘     └─────────────┘
                                               │
                                               ▼
                                       ┌─────────────┐
                                       │   Deploy    │
                                       └─────────────┘
                                               │
                                               ▼
                                       ┌─────────────┐
                                       │  Monitor    │
                                       └─────────────┘
```

---

## 브랜치별 트리거

| 브랜치 | lint | test | security | build | deploy |
|--------|------|------|----------|-------|--------|
| `main` | ✅ | ✅ | ✅ | ✅ | ✅ |
| `develop` | ✅ | ✅ | ✅ | ✅ | ❌ |
| `feature/*` | ✅ | ✅ | ❌ | ❌ | ❌ |
| PR | ✅ | ✅ | ✅ | ✅ | ❌ |

---

## 성과 지표

| 지표 | 목표 | 설명 |
|------|------|------|
| 빌드 성공률 | > 95% | 전체 빌드 중 성공 비율 |
| 테스트 커버리지 | > 70% | 코드 커버리지 비율 |
| 배포 빈도 | 주 2-3회 | 프로덕션 배포 횟수 |
| 변경 실패율 | < 10% | 배포 후 롤백 비율 |
| 평균 복구 시간 | < 1시간 | 장애 발생부터 복구까지 |

---

## 관련 문서

- [[CI-CD-워크플로우-상세]] - 각 워크플로우의 상세 설명
- [[CI-CD-설정-가이드]] - GitHub Secrets/Variables 설정 방법
- [[CI-CD-트러블슈팅]] - 일반적인 문제 해결 방법

---

**생성일**: 2025-11-21
**버전**: 1.0.0
