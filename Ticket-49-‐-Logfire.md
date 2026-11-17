## Logfire 관찰 실습 (이슈 #49)

이 프로젝트는 한 FastAPI 앱 안에서 두 경로를 제공합니다.

```text
Codex · ChatGPT · Claude ── MCP ──> /mcp ──> RegistryService ──> 출처 API
JMA 웹 앱                 ── API ──> /api/search ──> profile/search agent ──> MCP 도구
```

- `/mcp`: AI 앱이 직접 네 개의 읽기 전용 도구를 부릅니다. FastMCP 4 (`mcp>=2`)는
  OpenTelemetry span과 trace context를 기본으로 만들어, Logfire 설정만으로 도구별 시간과
  오류를 기록합니다.
- `/api/search`: 서버의 Pydantic AI agent가 이력서를 `Profile`로 정리하고 MCP 도구를
  부릅니다. Logfire는 agent 실행 순서·시간·토큰/비용 메타데이터를 기록합니다.
- 도메인과 서비스는 FastAPI·MCP·Logfire에 의존하지 않습니다. 바깥 연결은
  `adapter/`와 `main.py`의 조립부에서만 합니다.

### 안전한 기본값

`src/observability.py`가 앱 시작 때 Logfire를 설정합니다.

- `LOGFIRE_TOKEN`이 없으면 `send_to_logfire="if-token-present"` 때문에 외부 전송을 하지
  않습니다. 따라서 로컬·테스트·CI는 토큰 없이 그대로 실행됩니다.
- FastAPI의 요청 인자를 비워 `resume_text`가 request span에 남지 않게 했고, Pydantic AI는
  `include_content=False`로 agent 입력·출력(이력서와 공고 본문)을 기록하지 않습니다.
- 출처 API는 시간·상태·오류만 관찰하고, HTTP 요청·응답 본문은 기록하지 않습니다.

### 0 LLM 토큰 로컬 확인

아래 명령은 LLM이나 외부 출처 API를 부르지 않고 가짜 MCP 출처와 테스트 모델을 사용합니다.
즉, Codex/ChatGPT 구독이나 OpenAI API 키를 쓰지 않고도 연결이 깨지지 않았는지 확인할 수
있습니다.

```bash
uv run pytest
uv run ruff check . && uv run ruff format --check .
```

실제 Live trace를 보고 싶다면 Logfire 프로젝트에서 만든 write token을 로컬 `.env`에만
추가한 뒤 앱을 실행합니다.

```env
LOGFIRE_TOKEN=<Logfire write token>
LLM_MODEL=openai:gpt-4.1-mini
OPENAI_API_KEY=<API key>
```

```bash
uv run --env-file .env uvicorn main:app --reload
curl http://localhost:8000/health
```

`/health`는 LLM을 전혀 호출하지 않아 0 토큰이고 FastAPI 요청 trace만 확인할 수 있습니다.
`/api/search`는 실제 모델 API 키를 사용하는 서버 agent 경로라 토큰이 발생합니다. 외부
Codex·ChatGPT가 `/mcp`를 호출할 경우, 이 서버 쪽 MCP 도구 시간은 보이지만 해당 앱 내부의
LLM 토큰·시간은 이 서버에서 알 수 없습니다.