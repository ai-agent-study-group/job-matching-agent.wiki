# MCP 커넥터 연결

AI 앱에 JMA의 MCP 서버를 연결하는 방법입니다.

| 항목 | 값 |
| --- | --- |
| 서버 주소 | `https://jma-api.up.railway.app/mcp` |
| 로그인 | Google 계정. 처음 로그인하면 가입까지 같이 됨 |
| 연결 뒤 보이는 도구 | `list_sources`, `get_usage`, `search_jobs`, `get_job` |

## claude.ai

1. [claude.ai/customize/connectors](https://claude.ai/customize/connectors)를 엽니다.
2. **+ Add** → **Add custom connector**를 누릅니다.
3. 이름에 `JMA`, 주소에 `https://jma-api.up.railway.app/mcp`를 넣고 **Continue**를 누릅니다.
4. 나머지는 기본값 그대로 두고 **Add**를 누릅니다. OAuth 클라이언트 ID는 넣지 않습니다.
5. 로그인 창이 뜨면 Google 계정으로 로그인합니다.
6. 채팅 화면 왼쪽 아래 **+** → **Connectors**에서 JMA를 켭니다.

무료 요금제는 커스텀 커넥터를 하나만 추가할 수 있습니다.

## ChatGPT

1. [chatgpt.com/plugins](https://chatgpt.com/plugins)를 엽니다. 웹에서만 됩니다.
2. **+** → **Add custom MCP server**를 누릅니다.
3. 이름에 `JMA`, Server URL에 `https://jma-api.up.railway.app/mcp`를 넣습니다.
4. 인증은 **OAuth**를 고릅니다.
5. 경고에 동의하고 **Create as a plugin**을 누릅니다.
6. 만든 플러그인을 설치하고 Google 계정으로 로그인합니다.
7. 채팅에서 `@`를 치고 JMA를 고릅니다.

요금제와 지역에 따라 이 메뉴가 안 보일 수 있습니다.

## Claude Code

```bash
claude mcp add --transport http jma https://jma-api.up.railway.app/mcp
```

Claude Code 안에서 `/mcp`를 치고 `jma`를 골라 로그인합니다.

## Codex

```bash
codex mcp add jma --url https://jma-api.up.railway.app/mcp
codex mcp login jma
```

## 직접 불러 보기

AI 앱 없이 도구를 하나씩 불러 보려면 MCP Inspector를 씁니다. 배포한 뒤 서버를 확인할 때 씁니다.

```bash
npx @modelcontextprotocol/inspector
```

1. 브라우저에 Inspector 화면이 열립니다.
2. Transport Type은 **Streamable HTTP**, URL에는 `https://jma-api.up.railway.app/mcp`를 넣습니다.
3. **Connect**를 누르고 Google 계정으로 로그인합니다.
4. **Tools** 탭에서 **List Tools**를 누르면 도구 네 개가 보입니다.
5. 도구를 고르고 값을 넣은 뒤 **Run Tool**을 누릅니다.

| 도구 | 넣을 값 |
| --- | --- |
| `list_sources` | 없음 |
| `get_usage` | source: `arbeitsagentur` |
| `search_jobs` | source: `arbeitsagentur`, params: `{"keywords": ["Data Analyst"], "locations": ["Berlin"]}` |
| `get_job` | source: `arbeitsagentur`, posting_id: `search_jobs` 결과의 `id` |

## 확인

AI 앱에 아래처럼 물어보고, 공고 목록이 나오면 된 것입니다.

```text
JMA로 베를린의 Data Analyst 공고를 찾아 줘
```

## 안 될 때

| 증상 | 할 일 |
| --- | --- |
| OAuth 클라이언트 ID를 넣으라고 함 | 넣지 않음. 서버 설정 문제라 담당자에게 알림 |
| "인증에 실패했습니다" | 커넥터를 지우고 다시 추가함. 그래도 안 되면 담당자에게 알림 |
| 도구가 안 보임 | 채팅에서 커넥터가 켜져 있는지 확인 |

서버 쪽 원인은 [[BE 티켓 39]]에 있습니다.

## 참고 문서

- [claude.ai 커스텀 커넥터](https://support.claude.com/en/articles/11175166-getting-started-with-custom-connectors-using-remote-mcp)
- [ChatGPT MCP 서버 추가](https://developers.openai.com/api/docs/guides/developer-mode)
- [Claude Code MCP](https://code.claude.com/docs/en/mcp)
- [Codex MCP](https://learn.chatgpt.com/docs/extend/mcp?surface=cli)
- [MCP Inspector](https://modelcontextprotocol.io/docs/tools/inspector)
