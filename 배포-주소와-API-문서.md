# 배포 주소와 API 문서

| 무엇 | 주소 |
| --- | --- |
| JMA 앱 (웹) | https://jma.up.railway.app |
| 백엔드 서버 | https://jma-api.up.railway.app |
| API 문서 (읽기 좋음) | https://jma-api.up.railway.app/redoc |
| API 문서 (직접 불러 볼 수 있음) | https://jma-api.up.railway.app/docs |
| MCP 서버 | https://jma-api.up.railway.app/mcp |

- 배포 서버에는 main에 머지된 것까지 올라가 있습니다. 머지 전인 변경은 문서에 안 보입니다.
- FE 코드가 쓰는 타입은 저장소의 `web/lib/api-types/api.generated.ts`입니다.
- `/docs`에서 `/api/profile`은 파일 선택 칸만 나옵니다. 글로 보내 보려면 `curl -F 'resume=...'`을 씁니다.
- MCP 서버를 AI 앱에 연결하는 방법은 [[MCP 커넥터 연결]]에 있습니다.

## 배포 방법 (Railway)

같은 저장소로 Railway 서비스 두 개를 만들어 배포합니다 (#102). main에 머지하면 바뀐 폴더의 서비스만 다시 배포됩니다.

| 서비스 | Root Directory | Watch Paths | 빌드 |
| --- | --- | --- | --- |
| `backend` | `/backend` | `/backend/**` | `backend/Dockerfile` |
| `web` | `/web` | `/web/**` | `web/Dockerfile` |

web 서비스 변수입니다. `NEXT_PUBLIC_*`는 빌드할 때 코드에 들어가므로, 바꾸면 다시 배포해야 반영됩니다.

| 변수 | 값 |
| --- | --- |
| `NEXT_PUBLIC_SITE_URL` | `https://jma.up.railway.app` |
| `BACKEND_URL` | `https://jma-api.up.railway.app` (#75 머지 뒤) |
| `NEXT_PUBLIC_WORKOS_REDIRECT_URI` | `https://jma.up.railway.app/callback` (#78 머지 뒤. WorkOS 대시보드에도 등록) |

backend 서비스의 `BASE_URL`은 `https://jma-api.up.railway.app`입니다. MCP 로그인 토큰의 대상 주소로 쓰여서, 도메인을 바꾸면 같이 바꿔야 합니다.
