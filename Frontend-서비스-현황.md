# Frontend 서비스 현황

## ✅ 현재 실행 상태

| 서비스 | 포트 | 버전 | 상태 | 비고 |
|--------|------|------|------|------|
| **Frontend** (Next.js) | `0.0.0.0:3002` | v15.5.6 | ✅ 실행 중 | 개발 모드 |
| **Backend** (Express) | `0.0.0.0:3000` | - | ✅ 실행 중 | WebSocket 포함 |

---

## 🔗 서비스 아키텍처

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│   브라우저       │     │   Frontend      │     │   Backend       │
│                 │────▶│   Next.js       │────▶│   Express       │
│   :3002         │     │   :3002         │     │   :3000         │
└─────────────────┘     └────────┬────────┘     └────────┬────────┘
                                 │                       │
                                 │ WebSocket             │
                                 └───────────────────────┤
                                                         │
                              ┌──────────────────────────┼──────────────┐
                              ▼                          ▼              ▼
                       ┌──────────┐              ┌──────────┐    ┌──────────┐
                       │ MongoDB  │              │   n8n    │    │  n8n UI  │
                       │  :27017  │              │  :5678   │    │ DuckDNS  │
                       └──────────┘              └──────────┘    └──────────┘
```

---

## ⚙️ Frontend 환경 설정

### `.env.local` 파일

| 변수 | 값 | 용도 |
|------|-----|------|
| `NEXT_PUBLIC_API_URL` | `http://localhost:3000` | Backend API 호출 |
| `NEXT_PUBLIC_WS_URL` | `ws://localhost:3000/ws` | WebSocket 연결 |
| `NEXT_PUBLIC_SOCKET_URL` | `http://localhost:3000` | Socket.io (AI Agents) |
| `NEXT_PUBLIC_N8N_BASE_URL` | `https://krdn-n8n.duckdns.org` | n8n API 직접 호출 |
| `NEXT_PUBLIC_N8N_UI_URL` | `https://krdn-n8n.duckdns.org` | n8n UI 링크 |

---

## 📍 접속 URL

| 서비스 | URL | 비고 |
|--------|-----|------|
| **Frontend** | http://localhost:3002 | 개발 서버 |
| **Backend API** | http://localhost:3000 | Express API |
| **n8n UI** | https://krdn-n8n.duckdns.org | 외부 DuckDNS |

---

## 🚀 실행 명령어

### 개발 모드

```bash
# Frontend
cd /home/gon/projects/gonsai2/apps/frontend
npx next dev -p 3002 -H 0.0.0.0

# Backend
cd /home/gon/projects/gonsai2
npm run server:dev
```

### 프로덕션 모드

```bash
# Frontend 빌드 및 실행
cd /home/gon/projects/gonsai2/apps/frontend
npm run build
npm start
```

---

## 💡 참고사항

### 개발 모드 특성
- Hot Reload 지원
- 메모리 사용량 높음 (~2.4GB)
- 프로덕션 최적화 미적용

### 네트워크 바인딩
- `0.0.0.0`: 외부 네트워크에서도 접근 가능
- 방화벽 설정에 따라 외부 접근 제어

### WebSocket 통합
- Backend(3000)에서 WebSocket과 REST API를 함께 제공
- `/ws` 경로로 WebSocket 연결

---

## ⚠️ 주의사항

1. **프로덕션 배포 시**: `npm run build && npm start` 권장
2. **환경 변수**: `.env.local` 파일은 git에 포함되지 않음
3. **API 키**: `NEXT_PUBLIC_*` 변수는 클라이언트에 노출됨

---

**최종 업데이트**: 2025-11-20
