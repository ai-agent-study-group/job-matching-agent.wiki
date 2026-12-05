# Logfire 모니터링 및 대시보드 가이드

## 1. 개요

Job Matching Agent 프로젝트의 Observability 구축을 위해 Logfire를 사용한다.

Logfire는 OpenTelemetry 기반의 Observability Platform으로, 애플리케이션에서 발생하는 Logs, Traces, Metrics를 수집하고 분석할 수 있다.

- **Logging:** 애플리케이션 이벤트 및 오류 확인
- **Tracing:** API, Agent, MCP Tool 등의 실행 흐름 및 소요 시간 추적
- **Metrics:** 요청 수, 오류율, 응답 시간, 시스템 리소스 등의 수치 데이터 수집
- **Dashboard:** 수집된 데이터를 기반으로 서비스 상태 및 성능 시각화

관련 작업: [#106 Logfire 대시보드 구성 및 워크플로우 검증](https://github.com/ai-agent-study-group/job-matching-agent/issues/106)

## 2. Logfire 계정 및 개인 테스트 환경

PoC 진행 시 확인한 Logfire 무료 Personal 플랜의 제한은 다음과 같다.

| 항목 | 제한 |
| --- | --- |
| Guest | 최대 2명 (읽기 전용) |
| Project | 최대 3개 |
| Data Retention | 30일 |

무료 플랜의 인원 제한으로 인해 모든 개발자가 공용 프로젝트를 사용하기 어려우므로, Hands-on 및 로컬 테스트는 각자 개인 Logfire 계정과 테스트 프로젝트를 생성하여 진행한다.

- [Logfire 가입 및 로그인](https://logfire.pydantic.dev/)
- [Getting Started](https://pydantic.dev/docs/logfire/get-started/first-trace/)
- [Pricing & Plans](https://pydantic.dev/pricing)

무료 플랜 정책은 변경될 수 있으므로 공식 가격 정책을 참조한다.

### 프로젝트 연결

개인 프로젝트에서 Write Token을 발급받아 환경변수로 설정한다.

```bash
export LOGFIRE_TOKEN="<your-write-token>"
```

또는 Logfire CLI를 사용하여 인증하고 프로젝트를 연결한다.

```bash
uvx logfire-cli auth
uvx logfire-cli init
```

개인 테스트 환경에서는 운영 프로젝트의 Token을 사용하지 않는다.

## 3. 현재 Backend 계측 및 추가 활용 가능한 기능

현재 Backend의 Logfire 설정은 다음 파일에서 관리하고 있다.

- [backend/src/observability.py](https://github.com/ai-agent-study-group/job-matching-agent/blob/main/backend/src/observability.py)
- [backend/src/main.py](https://github.com/ai-agent-study-group/job-matching-agent/blob/main/backend/src/main.py)

기존 Backend에는 FastAPI, Pydantic AI, HTTPX 계측이 적용되어 있다.

다음 기능은 PoC에서 사용했으며, 실제 프로젝트에서는 필요에 따라 추가 적용을 검토한다.

### 3.1. Python Standard Logging

`LogfireLoggingHandler`를 사용하면 Python의 표준 logging 모듈에서 발생하는 로그를 Logfire로 전송할 수 있다.

```python
import logging
import logfire

logfire.configure(
    service_name="logfire-lab",
    environment="local",
)

logging.basicConfig(
    level=logging.INFO,
    handlers=[
        logging.StreamHandler(),
        logfire.LogfireLoggingHandler(),
    ],
)

logger = logging.getLogger(__name__)

logger.info("Application started")

logger.warning(
    "Database connection is slow",
    extra={"latency_ms": 450},
)

logfire.force_flush()
```

활용 항목:

- Log Level (INFO, WARNING, ERROR)
- Structured Logging
- Custom Attributes
- Application Error Monitoring

현재 #125에서는 FastAPI 계측과 중복되는 오류 기록을 방지하기 위해 `LogfireLoggingHandler`를 활성화하지 않는 방향을 제안하고 있다.

위 코드는 개인 실습용 예제이며, 실제 Backend 적용 여부는 별도로 협의한다.

- [Python Standard Logging 공식 문서](https://pydantic.dev/docs/logfire/integrations/logging/logging/)
- [#125 앱 logging 설정과 HTTP 오류 원인 남기기](https://github.com/ai-agent-study-group/job-matching-agent/issues/125)

### 3.2. Custom Metrics

`metric_counter()`와 `metric_histogram()`을 사용하여 애플리케이션에서 필요한 메트릭을 직접 수집할 수 있다.

| 기능 | 설명 | 활용 예시 |
| --- | --- | --- |
| Counter | 누적 발생 횟수 기록 | API 요청 수, Tool 호출 수, 오류 수 |
| Histogram | 측정값의 분포 기록 | API Latency, Agent 실행 시간 |

#### Counter 예제

```python
import logfire

logfire.configure(
    service_name="logfire-lab",
    environment="local",
)

request_counter = logfire.metric_counter(
    "job_matching.requests",
    unit="1",
    description="Number of job matching requests",
)

request_counter.add(1, {"status": "success"})
```

#### Histogram 예제

```python
import logfire

logfire.configure(
    service_name="logfire-lab",
    environment="local",
)

request_duration = logfire.metric_histogram(
    "job_matching.duration",
    unit="ms",
    description="Job matching processing duration",
)

request_duration.record(250.0)
```

수집된 데이터를 활용하여 요청 수, 성공·실패 비율, 응답 시간 분포 등의 Dashboard를 구성할 수 있다.

위 예제의 수치는 테스트용이며 실제 요청 횟수 및 실행 시간을 측정한 값이 아니다.

- [Custom Metrics 공식 문서](https://pydantic.dev/docs/logfire/instrument/python/add-metrics/)

### 3.3. System Metrics

`instrument_system_metrics()`를 사용하여 실행 환경의 시스템 및 프로세스 리소스 관련 메트릭을 수집할 수 있다.

```bash
uv add "logfire[system-metrics]"
```

```python
import logfire

logfire.configure(
    service_name="logfire-lab",
    environment="local",
)

logfire.instrument_system_metrics()
```

활용 가능한 항목:

- CPU Usage
- Memory Usage
- Process Metrics
- System Resource Monitoring

수집 가능한 지표는 실행 환경 및 SDK 설정에 따라 달라질 수 있다.

System Metrics는 주기적으로 전송되므로 애플리케이션을 일정 시간 실행한 후 확인한다. 기본 Metrics Export Interval은 60초이다.

Railway에서 제공하는 인프라 메트릭과의 중복 여부도 확인한다.

- [System Metrics 공식 문서](https://pydantic.dev/docs/logfire/integrations/system-metrics/)

## 4. Logfire Dashboard 검증 결과

#106의 PoC에서는 Web Service 및 AI Agent/MCP 모니터링을 위한 두 가지 Dashboard를 구성하였다.

- [Logfire Hands-on Project (EU)](https://logfire-eu.pydantic.dev/smars6751/logfire-hands-on/)

프로젝트 접근 권한이 있는 사용자만 조회할 수 있다.

아래 Dashboard는 로컬 테스트 데이터를 기반으로 구성한 예제이며, 실제 운영 서비스의 성능 측정 결과는 아니다.

### 4.1. Web Service & RED Metrics Dashboard

FastAPI 기반 Web Service의 상태, 요청 처리량, 오류 및 응답 시간을 확인하기 위한 Dashboard이다.

| Metric | 설명 |
| --- | --- |
| Health Status | 서비스 정상 동작 여부 |
| Request Rate | 단위 시간당 요청 수 |
| Error Rate | 전체 요청 대비 실패 비율 |
| Request Duration | 요청 처리 시간 |
| P80 Latency | 요청 처리 시간의 80번째 백분위수 |
| P95 Latency | 요청 처리 시간의 95번째 백분위수 |

RED Metrics는 서비스의 기본적인 성능 및 상태를 모니터링하는 방법이다.

- **Rate:** 요청 처리량
- **Errors:** 요청 실패 및 오류
- **Duration:** 요청 처리 시간

#### Dashboard Screenshot

![Web Service and RED Metrics Dashboard](https://github.com/user-attachments/assets/e7ab1ad8-9d16-4f4d-baa8-6df03748f7da)

관련 검증 결과:

- [RED Metrics & Web Service Dashboard 초기 테스트](https://github.com/ai-agent-study-group/job-matching-agent/issues/106#issuecomment-7384125018)
- [Customized Sample Dashboard](https://github.com/ai-agent-study-group/job-matching-agent/issues/106#issuecomment-7405740389)

### 4.2. AI Agent & MCP Observability Dashboard

Agent Workflow 및 MCP Tool 실행 과정의 상태와 성능을 확인하기 위한 Dashboard이다.

| Metric | 설명 |
| --- | --- |
| Total Agent Runs | 전체 Agent 실행 횟수 |
| Agent Runs Over Time | 시간대별 Agent 실행 횟수 |
| Agent Execution Latency | Agent 실행 소요 시간 |
| MCP Tool Invocation Count | MCP Tool 호출 횟수 |
| P95 Latency by MCP Tool | Tool별 P95 실행 시간 |
| MCP Tool Error Rate | MCP Tool 호출 실패 비율 |
| Agent Workflow Failure Rate | Agent Workflow 실패 비율 |
| Slowest MCP Tool Executions | 실행 시간이 오래 걸린 MCP Tool 호출 |

#### Dashboard Screenshot

![AI Agent and MCP Observability Dashboard](https://github.com/user-attachments/assets/527e69f0-5ccb-427a-817f-090e9b001cfa)

관련 검증 결과:

- [AI Agent & MCP Observability Dashboard](https://github.com/ai-agent-study-group/job-matching-agent/issues/106#issuecomment-7425405131)

PoC에서는 Pydantic AI의 TestModel 및 Mock MCP Server를 사용하였다.

실제 LLM Token Usage 및 비용은 실제 모델 연동 시 별도로 확인한다.

## 5. Logfire 데이터 확인 방법

Logfire에 접속하여 개인 또는 접근 권한이 있는 프로젝트를 선택한다.

### 5.1. Live

- 애플리케이션 실행 후 Logs 및 Traces 수집 여부 확인
- INFO, WARNING, ERROR 등의 Log Level 확인
- Service Name 및 Environment 기준으로 데이터 필터링
- Parent/Child Span을 통해 요청 및 Tool 실행 흐름 확인
- 오류 발생 시 관련 Trace 및 실행 단계 확인

### 5.2. Metrics Explorer

- 수집된 Metrics 목록 확인
- Metric Name 및 Service Name 기준으로 데이터 필터링
- 시간대별 메트릭 변화 확인
- System Metrics 및 Custom Metrics 확인

### 5.3. Dashboards

- 요청 수, 오류율, 응답 시간 등의 메트릭 확인
- 시간 범위 및 서비스별 데이터 필터링
- Standard Dashboard 활용
- 필요한 메트릭을 기반으로 Custom Dashboard 구성
- 정상 및 실패 요청을 발생시켜 수집 결과 확인

Dashboard에서 데이터가 확인되지 않는 경우 다음 항목을 확인한다.

- Logfire Project 및 Write Token 설정
- Service Name 및 Environment
- Dashboard의 시간 범위 및 필터
- Metrics Export Interval
- 애플리케이션 실행 및 데이터 전송 여부

## 6. Logfire Hands-on 가이드

Logfire의 기본 기능은 별도의 개인 실습용 프로젝트를 생성한 후 공식 문서의 예제 코드를 활용하여 테스트할 수 있다.

실제 Job Matching Agent 애플리케이션과 분리하여 실습하며, 별도의 PoC 코드에 의존하지 않는다.

### 6.1. 공식 Hands-on 문서

| 테스트 항목 | 공식 문서 | 확인할 내용 |
| --- | --- | --- |
| Getting Started | [Send your first trace](https://pydantic.dev/docs/logfire/get-started/first-trace/) | SDK 설치, 인증 및 데이터 전송 |
| Observability Concepts | [Core Concepts](https://pydantic.dev/docs/logfire/get-started/concepts/) | Logs, Traces, Spans, Metrics |
| Python Instrumentation | [Python Guide](https://pydantic.dev/docs/logfire/instrument/python/) | Logging, Tracing, 자동 계측 |
| Standard Logging | [Python Logging](https://pydantic.dev/docs/logfire/integrations/logging/logging/) | Python 표준 로그 전송 |
| Custom Metrics | [Adding Metrics](https://pydantic.dev/docs/logfire/instrument/python/add-metrics/) | Counter, Histogram |
| System Metrics | [System Metrics](https://pydantic.dev/docs/logfire/integrations/system-metrics/) | CPU, Memory, Process Metrics |
| Framework & Agent Monitoring | [Integrations](https://pydantic.dev/docs/logfire/integrations/) | FastAPI, HTTPX, Pydantic AI |
| Frontend 및 기타 언어 | [Instrument your app](https://pydantic.dev/docs/logfire/instrument/) | JavaScript, TypeScript 및 OpenTelemetry |
| Metrics 확인 | [Metrics Explorer](https://pydantic.dev/docs/logfire/observe/metrics-explorer/) | 수집된 Metrics 조회 및 분석 |

### 6.2. 실습 및 확인 방법

1. 개인 Logfire 계정 및 테스트 프로젝트를 생성한다.
2. 공식 문서를 참조하여 SDK를 설치하고 인증을 설정한다.
3. 예제 코드를 실행하여 Logs, Traces, Metrics를 전송한다.
4. Logfire Live 및 Metrics Explorer에서 수집된 데이터를 확인한다.
5. 수집된 데이터를 기반으로 Dashboard를 구성하고 확인한다.

실습 과정에서는 실제 사용자 정보 및 운영 프로젝트의 Token을 사용하지 않는다.

## 7. 보안 및 개인정보 보호

Job Matching Agent는 이력서 및 사용자 개인정보를 처리하므로 다음 데이터가 Logfire에 전송되지 않도록 주의한다.

- 이력서 및 사용자 프로필 원문
- 이름, 이메일, 전화번호 등 개인정보
- LLM Prompt 및 Response 원문
- HTTP Request/Response Body 내 민감정보
- API Key, Password, Access Token 및 인증 정보

현재 Backend에서는 Pydantic AI 메시지, HTTPX 요청/응답 본문 및 FastAPI 요청 인자의 수집을 제한하고 있다.

```python
logfire.instrument_pydantic_ai(
    include_content=False,
)

logfire.instrument_httpx(
    capture_request_body=False,
    capture_response_body=False,
)
```

FastAPI의 요청 인자 수집 제한을 포함한 전체 설정은 다음 파일을 참조한다.

- [backend/src/observability.py](https://github.com/ai-agent-study-group/job-matching-agent/blob/main/backend/src/observability.py)

위 설정 외에도 다음 항목에 민감정보가 포함되지 않는지 확인한다.

- Custom Logging
- Span Attributes
- Exception Messages
- URL 및 Query Parameters
- Metric Attributes

`LOGFIRE_TOKEN`은 환경변수 또는 Railway의 환경변수 관리 기능을 통해 설정하며 GitHub에 커밋하지 않는다.

Backend Write Token은 Frontend 코드에 포함하지 않는다.

## 8. 실제 프로젝트 적용 방향

현재 서비스 규모를 고려하여 기본적인 Logging 및 Telemetry 수집을 우선 진행한다.

| 담당 영역 | 작업 범위 |
| --- | --- |
| BE | Backend API 및 MCP 기본 계측 |
| FE | Frontend 오류 및 기본 Telemetry 수집 |
| LLM | Agent 및 LLM 실행 데이터 수집 |
| DevOps | 공통 설정, Metrics 선정 및 Dashboard 구성 |

각 파트와 협업이 필요한 공통 설정은 다음과 같다.

- Service Name
- Environment
- 기본 Logging 및 Metrics 전송 설정
- 데이터 수집 정상 동작 확인
- 개인정보 및 민감정보 보호

DevOps 담당자가 실제 수집된 데이터를 기반으로 필요한 Metrics를 선정하고 초기 Dashboard를 구성한다.

추가적인 Metrics, Dashboard 및 Alerting은 서비스가 확장되거나 각 파트의 요구사항이 발생하는 경우 검토한다.

### 관련 EPIC 및 하위 티켓

- [#140 Logfire Observability EPIC](https://github.com/ai-agent-study-group/job-matching-agent/issues/140)
- [#143 Backend Telemetry](https://github.com/ai-agent-study-group/job-matching-agent/issues/143)
- [#150 Frontend Telemetry](https://github.com/ai-agent-study-group/job-matching-agent/issues/150)
- [#145 Agent/LLM Telemetry](https://github.com/ai-agent-study-group/job-matching-agent/issues/145)

## References

- [Logfire Official Documentation](https://pydantic.dev/docs/logfire/)
- [Logfire Pricing & Plans](https://pydantic.dev/pricing)
- [Pydantic AI Documentation](https://ai.pydantic.dev/)
- [OpenTelemetry Documentation](https://opentelemetry.io/docs/)

## Related Issues

- [#49 Logfire Agent/MCP 계측](https://github.com/ai-agent-study-group/job-matching-agent/issues/49)
- [#106 Logfire 대시보드 구성 및 워크플로우 검증](https://github.com/ai-agent-study-group/job-matching-agent/issues/106)
- [#125 Application Logging](https://github.com/ai-agent-study-group/job-matching-agent/issues/125)