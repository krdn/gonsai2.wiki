# CI/CD 설정 가이드

GitHub Secrets, Variables, Environments 설정 방법입니다.

---

## 1. GitHub Secrets 설정

**경로**: Repository → Settings → Secrets and variables → Actions → Secrets

### 필수 Secrets

| Secret 이름 | 설명 | 예시 |
|-------------|------|------|
| `DEPLOY_SSH_KEY` | 배포 서버 SSH 프라이빗 키 | `-----BEGIN OPENSSH PRIVATE KEY-----...` |
| `DEPLOY_HOST` | 배포 서버 호스트 | `192.168.1.100` 또는 `server.example.com` |
| `DEPLOY_USER` | 배포 서버 사용자 | `gon` |
| `DEPLOY_PATH` | 배포 경로 | `/home/gon/projects/gonsai2` |

### 선택 Secrets

| Secret 이름 | 설명 | 용도 |
|-------------|------|------|
| `CODECOV_TOKEN` | Codecov 업로드 토큰 | 커버리지 리포트 |
| `SLACK_WEBHOOK_URL` | Slack 웹훅 URL | 알림 전송 |

### SSH 키 생성 방법

```bash
# 1. 배포용 SSH 키 생성
ssh-keygen -t ed25519 -C "github-deploy" -f ~/.ssh/github_deploy

# 2. 서버에 공개키 추가
ssh-copy-id -i ~/.ssh/github_deploy.pub user@server

# 3. 프라이빗 키 확인 (이것을 Secret에 추가)
cat ~/.ssh/github_deploy
```

---

## 2. GitHub Variables 설정

**경로**: Repository → Settings → Secrets and variables → Actions → Variables

### 필수 Variables

| Variable 이름 | 설명 | 예시 |
|---------------|------|------|
| `NEXT_PUBLIC_API_URL` | 프론트엔드 API URL | `https://api.gonsai2.com` |
| `NEXT_PUBLIC_WS_URL` | WebSocket URL | `wss://ws.gonsai2.com` |
| `PRODUCTION_URL` | 프로덕션 URL | `https://gonsai2.com` |

### 선택 Variables

| Variable 이름 | 설명 | 예시 |
|---------------|------|------|
| `SLACK_WEBHOOK_URL` | Slack 웹훅 | `https://hooks.slack.com/...` |

---

## 3. GitHub Environments 설정

**경로**: Repository → Settings → Environments

### Production 환경 생성

1. **New environment** 클릭
2. **Name**: `production`
3. **Protection rules 설정**:
   - ✅ Required reviewers
     - 승인자 추가 (예: @krdn)
   - ⏱️ Wait timer: 5분 (선택)
4. **Deployment branches**:
   - Selected branches
   - `main` 추가

### 환경별 설정 예시

```yaml
production:
  protection:
    - required_reviewers: 1
    - wait_timer: 5min
  branches: [main]

staging:
  protection:
    - required_reviewers: 0
  branches: [develop, release/*]
```

---

## 4. Branch Protection Rules

**경로**: Repository → Settings → Branches → Add rule

### main 브랜치 보호 규칙

```yaml
Branch name pattern: main

✅ Require a pull request before merging
  ✅ Require approvals: 1
  ✅ Dismiss stale pull request approvals when new commits are pushed

✅ Require status checks to pass before merging
  ✅ Require branches to be up to date before merging
  Required checks:
    - ESLint & TypeScript
    - Prettier Format Check
    - Unit Tests (Node 20.x)
    - Integration Tests

✅ Require conversation resolution before merging

✅ Include administrators

❌ Allow force pushes
❌ Allow deletions
```

### develop 브랜치 보호 규칙

```yaml
Branch name pattern: develop

✅ Require a pull request before merging
  ✅ Require approvals: 0

✅ Require status checks to pass before merging
  Required checks:
    - ESLint & TypeScript
    - Unit Tests (Node 20.x)
```

---

## 5. 서버 설정

### Docker 로그인 (서버)

```bash
# GitHub Container Registry 로그인
echo $GITHUB_TOKEN | docker login ghcr.io -u USERNAME --password-stdin
```

### 환경 변수 파일 (서버)

**경로**: `/home/gon/projects/gonsai2/.env`

```bash
# Database
MONGODB_URI=mongodb://admin:password@localhost:27017/gonsai2?authSource=admin
REDIS_HOST=localhost
REDIS_PORT=6379

# n8n Integration
N8N_API_KEY=your-n8n-api-key
N8N_BASE_URL=http://localhost:5678

# Security
JWT_SECRET=your-very-secure-jwt-secret-key-at-least-32-chars

# Application
NODE_ENV=production
PORT=3000
WS_PORT=3001
HOST=0.0.0.0

# CORS
CORS_ORIGINS=https://gonsai2.com,https://www.gonsai2.com
```

### 헬스 체크 엔드포인트

```bash
# 백엔드 헬스 체크
curl http://localhost:3000/api/health
# → { "status": "ok", "timestamp": "2025-11-21T..." }

# 프론트엔드 헬스 체크
curl http://localhost:3002/api/health
# → { "status": "ok" }
```

---

## 6. Dependabot 설정

자동으로 적용됩니다. 설정 파일: `.github/dependabot.yml`

### 의존성 업데이트 스케줄

| 패키지 | 주기 | 시간 |
|--------|------|------|
| npm | 매주 월요일 | 09:00 KST |
| GitHub Actions | 매주 월요일 | 09:00 KST |
| Docker | 매주 월요일 | 09:00 KST |

### PR 라벨

- `dependencies` - 모든 의존성 업데이트
- `npm` - npm 패키지
- `github-actions` - GitHub Actions
- `docker` - Docker 이미지
- `automated` - 자동 생성

---

## 7. CODEOWNERS 설정

자동으로 적용됩니다. 설정 파일: `.github/CODEOWNERS`

### 소유자 규칙

| 경로 | 소유자 |
|------|--------|
| `*` (기본) | @krdn |
| `/apps/frontend/` | @krdn |
| `/apps/backend/` | @krdn |
| `/.github/` | @krdn |
| `/deployment/` | @krdn |

---

## 8. Commitlint 설정

### 커밋 메시지 형식

```
type(scope): subject

body

footer
```

### 허용 타입

| 타입 | 설명 |
|------|------|
| `feat` | 새로운 기능 |
| `fix` | 버그 수정 |
| `docs` | 문서 변경 |
| `style` | 코드 포맷팅 |
| `refactor` | 코드 리팩토링 |
| `perf` | 성능 개선 |
| `test` | 테스트 추가/수정 |
| `build` | 빌드 시스템 변경 |
| `ci` | CI 설정 변경 |
| `chore` | 기타 변경 |
| `revert` | 커밋 되돌리기 |

### 예시

```bash
feat(auth): add JWT token refresh endpoint

- Implement automatic token refresh
- Add refresh token storage
- Update auth middleware

Closes #123
```

---

## 설정 체크리스트

### 필수 항목

- [ ] `DEPLOY_SSH_KEY` Secret 설정
- [ ] `DEPLOY_HOST` Secret 설정
- [ ] `DEPLOY_USER` Secret 설정
- [ ] `DEPLOY_PATH` Secret 설정
- [ ] `NEXT_PUBLIC_API_URL` Variable 설정
- [ ] `NEXT_PUBLIC_WS_URL` Variable 설정
- [ ] `production` Environment 생성
- [ ] `main` 브랜치 보호 규칙 설정

### 선택 항목

- [ ] `CODECOV_TOKEN` Secret 설정
- [ ] `SLACK_WEBHOOK_URL` Variable 설정
- [ ] `develop` 브랜치 보호 규칙 설정

---

## 관련 문서

- [[CI-CD-파이프라인]] - 파이프라인 개요
- [[CI-CD-워크플로우-상세]] - 워크플로우 상세
- [[CI-CD-트러블슈팅]] - 문제 해결

---

**생성일**: 2025-11-21
