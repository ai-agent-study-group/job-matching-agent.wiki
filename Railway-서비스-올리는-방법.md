
## Railway 배포 및 MCP endpoint 검증

해당 이슈 페이지: [이슈 48번](https://github.com/ai-agent-study-group/job-matching-agent/issues/48)


### 환경 변수 및 Public Domain

- Railway Shared Variables에 `LLM_MODEL`, `OPENAI_API_KEY`를 설정했습니다.
- Railway Public Networking에서 공개 HTTPS domain을 생성했습니다.
- MCP endpoint:

```text
https://job-matching-agent-production-7884928e.up.railway.app/mcp
```

### Health check

실행 명령:

```bash
curl https://job-matching-agent-production-7884928e.up.railway.app/health
```

출력:

```json
{"status":"ok"}
```

### MCP Streamable HTTP 검증

#### 1. 일반 GET 요청

실행 명령:

```bash
curl https://job-matching-agent-production-7884928e.up.railway.app/mcp
```

출력:

```json
{
  "jsonrpc": "2.0",
  "id": null,
  "error": {
    "code": -32600,
    "message": "Bad Request: Missing session ID"
  }
}
```

`/mcp`는 일반 REST endpoint가 아니라 세션 기반 MCP endpoint이므로, 초기화 전 GET 요청의 `Missing session ID` 응답은 정상입니다.

#### 2. MCP 세션 초기화

실행 명령:

```bash
curl -i -X POST "$URL" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "initialize",
    "params": {
      "protocolVersion": "2025-11-25",
      "capabilities": {},
      "clientInfo": {
        "name": "manual-curl-check",
        "version": "0.1.0"
      }
    }
  }'
```

주요 출력:

```text
HTTP/2 200
content-type: text/event-stream
mcp-session-id: [redacted]

event: message
data: {
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "protocolVersion": "2025-11-25",
    "serverInfo": {
      "name": "jobs",
      "version": "4.1.3"
    }
  }
}
```

#### 3. 초기화 완료 notification

실행 명령:

```bash
curl -i -X POST "$URL" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "Mcp-Session-Id: $SESSION" \
  -H "MCP-Protocol-Version: 2025-11-25" \
  -d '{"jsonrpc":"2.0","method":"notifications/initialized"}'
```

출력:

```text
HTTP/2 202 Accepted
content-length: 0
```

#### 4. MCP 도구 목록 조회

실행 명령:

```bash
curl -sS -X POST "$URL" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "Mcp-Session-Id: $SESSION" \
  -H "MCP-Protocol-Version: 2025-11-25" \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/list","params":{}}'
```

출력 요약:

```text
event: message
data: {
  "jsonrpc": "2.0",
  "id": 2,
  "result": {
    "tools": [
      "list_sources",
      "get_usage",
      "search_jobs",
      "get_job"
    ]
  }
}
```

### 결론

- Railway 서비스가 공개 HTTPS domain에서 정상 실행됨
- `/health` endpoint가 `200 OK`로 응답함
- MCP Streamable HTTP 세션 초기화가 성공함
- FastMCP `jobs` server(version `4.1.3`)가 정상 응답함
- 배포된 `/mcp`에서 읽기 전용 MCP 도구 4개가 정상 노출됨
