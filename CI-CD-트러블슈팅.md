# CI/CD 트러블슈팅

일반적인 문제와 해결 방법입니다.

---

## 워크플로우 실행 문제

### 1. 워크플로우가 실행되지 않음

**증상**: Push/PR 후 Actions가 트리거되지 않음

**원인 및 해결**:

| 원인 | 해결 방법 |
|------|-----------|
| 브랜치 이름 불일치 | 워크플로우의 `branches` 설정 확인 |
| 경로 필터 불일치 | `paths` 설정과 변경된 파일 확인 |
| 워크플로우 비활성화 | Actions 탭에서 워크플로우 활성화 |
| YAML 문법 오류 | 워크플로우 파일 문법 검증 |

```yaml
# 브랜치 패턴 확인
on:
  push:
    branches: [main, develop, feature/*]
```

---

### 2. 권한 오류 (403 Forbidden)

**증상**: `Resource not accessible by integration`

**해결**:

1. Repository Settings → Actions → General
2. "Workflow permissions" → "Read and write permissions" 선택
3. "Allow GitHub Actions to create and approve pull requests" 체크

---

## 빌드 문제

### 3. Docker 빌드 실패

**증상**: `Error: buildx failed with: ERROR: failed to solve`

**원인 및 해결**:

| 원인 | 해결 방법 |
|------|-----------|
| 캐시 손상 | Actions에서 "Re-run all jobs" 선택 |
| Dockerfile 오류 | 로컬에서 `docker build` 테스트 |
| 컨텍스트 경로 오류 | `context:` 설정 확인 |

```bash
# 로컬 테스트
docker build -f apps/backend/Dockerfile .
```

---

### 4. npm ci 실패

**증상**: `npm ERR! code ERESOLVE`

**해결**:

```bash
# package-lock.json 재생성
rm package-lock.json
npm install
git add package-lock.json
git commit -m "fix: regenerate package-lock.json"
```

---

## 테스트 문제

### 5. 테스트 타임아웃

**증상**: `Timeout - Async callback was not invoked within 30000ms`

**해결**:

```javascript
// jest.config.js에서 타임아웃 증가
testTimeout: 60000, // 60초
```

---

### 6. MongoDB 연결 실패 (Integration Tests)

**증상**: `MongoNetworkError: connect ECONNREFUSED`

**원인**: 서비스 컨테이너 준비 안됨

**해결**:

```yaml
services:
  mongodb:
    options: >-
      --health-cmd "mongosh --eval 'db.adminCommand({ping: 1})'"
      --health-interval 10s
      --health-timeout 5s
      --health-retries 10  # 재시도 횟수 증가
```

---

## 배포 문제

### 7. SSH 연결 실패

**증상**: `ssh: connect to host ... port 22: Connection refused`

**확인 사항**:

1. `DEPLOY_HOST` Secret 값 확인
2. 서버 SSH 서비스 상태: `sudo systemctl status sshd`
3. 방화벽 설정: `sudo ufw status`
4. SSH 키 권한: `chmod 600 ~/.ssh/id_ed25519`

---

### 8. 헬스 체크 실패

**증상**: `Health check failed after 10 attempts`

**확인 사항**:

```bash
# 서버에서 직접 확인
curl -v http://localhost:3000/api/health

# Docker 로그 확인
docker-compose logs backend

# 컨테이너 상태 확인
docker-compose ps
```

**해결**:

```yaml
# 대기 시간 증가
- name: Health check
  run: |
    sleep 60  # 30 → 60초로 증가
```

---

### 9. 이미지 Pull 실패

**증상**: `Error: unauthorized: authentication required`

**해결**:

```bash
# 서버에서 GitHub Container Registry 로그인
echo $GITHUB_TOKEN | docker login ghcr.io -u USERNAME --password-stdin
```

GitHub Token 필요 권한:
- `read:packages`
- `write:packages`

---

## 보안 스캔 문제

### 10. CodeQL 분석 실패

**증상**: `Error: Code Scanning could not process the submitted SARIF file`

**원인**: 메모리 부족

**해결**:

```yaml
jobs:
  codeql:
    runs-on: ubuntu-latest-4-cores  # 더 큰 러너 사용
```

---

### 11. Trivy 스캔 타임아웃

**증상**: `context deadline exceeded`

**해결**:

```yaml
- uses: aquasecurity/trivy-action@master
  with:
    timeout: '30m'  # 타임아웃 증가
```

---

## 성능 문제

### 12. Lighthouse CI 실패

**증상**: `Lighthouse failed to collect results`

**확인 사항**:

1. 프론트엔드 빌드 성공 여부
2. 서버 시작 명령어 확인
3. URL 접근 가능 여부

```json
// lighthouserc.json
{
  "ci": {
    "collect": {
      "startServerReadyTimeout": 60000  // 타임아웃 증가
    }
  }
}
```

---

## 릴리스 문제

### 13. Changelog 생성 실패

**증상**: 빈 Changelog

**원인**: PR 라벨 누락

**해결**:
- PR에 적절한 라벨 추가: `feature`, `bug`, `docs`, `chore`

---

### 14. 태그 푸시 후 릴리스 미생성

**증상**: 태그 푸시했지만 Release 워크플로우 미실행

**확인**:
```bash
# 올바른 태그 형식
git tag v1.0.0   # ✅
git tag 1.0.0    # ❌
```

---

## 디버깅 방법

### 워크플로우 로그 확인

1. Actions 탭 → 워크플로우 선택
2. 실행 선택 → 작업 선택
3. 로그 확인 (확장하여 상세 보기)

### 아티팩트 다운로드

1. Actions 탭 → 실행 선택
2. Artifacts 섹션에서 다운로드

### 수동 실행으로 테스트

```yaml
on:
  workflow_dispatch:  # 수동 실행 활성화
```

1. Actions 탭 → 워크플로우 선택
2. "Run workflow" 클릭
3. 파라미터 설정 후 실행

### 로컬 테스트

```bash
# act를 사용한 로컬 테스트
brew install act
act push -j lint
```

---

## 긴급 대응

### 빠른 롤백

```bash
# 서버에서 직접 롤백
ssh user@server
cd /path/to/project
docker-compose -f docker-compose.prod.yml down
docker pull ghcr.io/repo/backend:previous-tag
docker-compose -f docker-compose.prod.yml up -d
```

### 워크플로우 일시 중지

1. Actions 탭 → 워크플로우 선택
2. "..." 메뉴 → "Disable workflow"

### 긴급 배포 (테스트 스킵)

```yaml
# deploy.yml 수동 실행
Actions → Deploy → Run workflow
  - skip_tests: true
```

---

## 지원 요청

문제가 해결되지 않으면:

1. [GitHub Actions 문서](https://docs.github.com/en/actions)
2. [GitHub Community](https://github.community/)
3. 프로젝트 Issue 생성

---

## 관련 문서

- [[CI-CD-파이프라인]] - 파이프라인 개요
- [[CI-CD-워크플로우-상세]] - 워크플로우 상세
- [[CI-CD-설정-가이드]] - 설정 방법

---

**생성일**: 2025-11-21
