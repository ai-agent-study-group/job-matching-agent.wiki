# 배포 주소와 API 문서

| 무엇 | 주소 |
| --- | --- |
| 배포 서버 | https://jma.up.railway.app |
| API 문서 (읽기 좋음) | https://jma.up.railway.app/redoc |
| API 문서 (직접 불러 볼 수 있음) | https://jma.up.railway.app/docs |
| MCP 서버 | https://jma.up.railway.app/mcp |

- 배포 서버에는 main에 머지된 것까지 올라가 있습니다. 머지 전인 변경은 문서에 안 보입니다.
- FE 코드가 쓰는 타입은 저장소의 `web/lib/api-types/api.generated.ts`입니다.
- `/docs`에서 `/api/profile`은 파일 선택 칸만 나옵니다. 글로 보내 보려면 `curl -F 'resume=...'`을 씁니다.
- MCP 서버를 AI 앱에 연결하는 방법은 [[MCP 커넥터 연결]]에 있습니다.
