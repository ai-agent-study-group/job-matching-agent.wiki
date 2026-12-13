<html>
<body>
<!--StartFragment--><h2><span>1. 작업 개요</span></h2><ul><li><p><span>관련 이슈: </span><a href="https://github.com/ai-agent-study-group/job-matching-agent/issues/92"><span>#92</span></a></p></li><li><p><span>관련 PR: </span><a href="https://github.com/ai-agent-study-group/job-matching-agent/pull/126"><span>#126</span></a></p></li><li><p><span>후속 이슈: </span><a href="https://github.com/ai-agent-study-group/job-matching-agent/issues/72"><span>#72</span></a></p></li><li><p><span>작성일: 2026-12-13</span></p></li></ul><h3><span>작업 목적</span></h3><ul><li><p><span>Profile Agent의 이력서 정보 추출 성능을 정량적으로 평가하기 위한 Evaluation Framework 구축.</span></p></li><li><p><span>필드별 평가 기준 정의 및 Ground Truth 기반 자동 채점 구현.</span></p></li><li><p><span>Prompt 및 LLM 모델 변경에 따른 성능 비교를 위한 Baseline 확보.</span></p></li></ul><h2><span>2. Evaluation Dataset</span></h2><p><span>실제 이력서와 유사한 가상의 영어 이력서 12개 및 Ground Truth Profile 구축.</span></p>
Case | 직군
-- | --
01 | Data Analyst
02 | Software Developer
03 | Backend Developer
04 | Accounts Receivable Clerk
05 | Registered Nurse
06 | Logistics Coordinator
07 | Junior Data Analyst / Intern
08 | Freelance Developer
09 | Research Scientist
10 | Sales Operations Specialist
11 | Automation Engineer
12 | Project Manager

<h3><span>Agent 실행 및 평가</span></h3><p><span>Repository 최상위에 </span><code><span>.env</span></code><span>가 있는 경우:</span></p><pre><code><span>cd backend
uv run --env-file ../.env python -m evals.profile.run --generate</span></code></pre><h3><span>기존 Output 재평가</span></h3><pre><code><span>uv run python -m evals.profile.run</span></code></pre><p><span>저장된 Output 평가 시 LLM API 호출 및 비용 없음.</span></p><p><span>새 모델 또는 Prompt 평가 시 기존 outputs 폴더를 별도로 보존하고 새로운 Output 생성.</span></p><h2><span>10. 테스트 결과</span></h2><ul><li><p><span>Evaluation Unit Test: 12 passed</span></p></li><li><p><span>전체 Unit Test: 146 passed</span></p></li><li><p><span>Ruff Lint: 통과</span></p></li><li><p><span>Ruff Format: 통과</span></p></li></ul><!--EndFragment-->
</body>
</html>## 1. 작업 개요

- 관련 이슈: [[#92](https://github.com/ai-agent-study-group/job-matching-agent/issues/92)](https://github.com/ai-agent-study-group/job-matching-agent/issues/92)
- 관련 PR: [[#126](https://github.com/ai-agent-study-group/job-matching-agent/pull/126)](https://github.com/ai-agent-study-group/job-matching-agent/pull/126)
- 후속 이슈: [[#72](https://github.com/ai-agent-study-group/job-matching-agent/issues/72)](https://github.com/ai-agent-study-group/job-matching-agent/issues/72)
- 작성일: 2026-12-13

### 작업 목적

- Profile Agent의 이력서 정보 추출 성능을 정량적으로 평가하기 위한 Evaluation Framework 구축.
- 필드별 평가 기준 정의 및 Ground Truth 기반 자동 채점 구현.
- Prompt 및 LLM 모델 변경에 따른 성능 비교를 위한 Baseline 확보.

## 2. Evaluation Dataset

실제 이력서와 유사한 가상의 영어 이력서 12개 및 Ground Truth Profile 구축.

| Case | 직군 |
| --- | --- |
| 01 | Data Analyst |
| 02 | Software Developer |
| 03 | Backend Developer |
| 04 | Accounts Receivable Clerk |
| 05 | Registered Nurse |
| 06 | Logistics Coordinator |
| 07 | Junior Data Analyst / Intern |
| 08 | Freelance Developer |
| 09 | Research Scientist |
| 10 | Sales Operations Specialist |
| 11 | Automation Engineer |
| 12 | Project Manager |

### 데이터셋 고려 사항

- IT 및 비IT 직군
- 신입, 인턴, 경력직, 프리랜서
- 중복 경력 및 재직 중인 경력
- 단일 날짜 및 미래 계약 종료일
- 다양한 학력 및 언어 능력
- 업무 관련 프로젝트와 개인 프로젝트 구분
- 업무 설명, Tech Stack, Skills, Certifications 등 다양한 기술 정보 위치
- 희망 근무지 등 추출 과정에서 혼동할 수 있는 정보

각 이력서에 대해 3회 반복 실행하여 총 36개 Run 평가.

## 3. 평가 시스템 설계

### Deterministic Evaluation

동일한 GT와 Agent Output에 대해 항상 동일한 평가 점수를 반환하는 방식 채택.

초기 개발 과정에서 String Similarity, Embedding, Cross-Encoder, Double Threshold 및 LLM Judge 기반 Semantic Matching 검토.

최종 구현에서는 다음 이유로 규칙 기반 평가 방식 채택.

- 평가 결과의 재현성 확보
- 평가 기준의 명확성 및 설명 가능성
- 평가 과정에서 추가 LLM API 호출 및 비용 제거
- 유사하지만 서로 다른 기술의 잘못된 일치 판정 방지
- 코드 및 의존성 간소화
- Prompt와 모델 변경에 따른 성능 비교 용이

LLM은 이력서에서 Profile을 추출하는 단계에서만 사용. GT와 Output을 비교하는 채점 단계에서는 LLM 및 Embedding 미사용.

## 4. Evaluation Metrics

| 그룹 | 평가 대상 | 평가 방식 |
| --- | --- | --- |
| Record | Experience, Education | Greedy Matching 후 필드별 정규화 Exact Match |
| List | Highlight Skills, Other Skills, Languages | 정규화 후 F1 Score |
| Text | Highlight Text, Exact Text | difflib 문자열 유사도 및 원문 일치 검사 |
| Hallucination | Highlight Skills, Other Skills, Company | 원문 및 GT 기반 규칙 검사 |
| Extraction | Experiences, Educations, Languages, Other Skills | 필드 추출 여부 |
| Consistency | 전체 Profile | 반복 실행 결과의 완전 일치 여부 |

### 4.1 Record Evaluation

**평가 대상**

- Experience: title, company, start, end
- Education: degree, subject, end

**주요 함수**

- `scalar_score()`
- `record_score()`
- `match_records()`
- `records_score()`
- `experience_score()`
- `education_score()`

대소문자 및 공백 정규화 후 개별 Scalar 값 비교. 일치 시 1점, 불일치 시 0점.

Experience는 title 또는 company, Education은 degree 또는 subject가 일치하는 Record를 매칭 후보로 선정.

점수가 높은 Record부터 일대일 Greedy Matching 수행.

Record Score = 일치한 Scalar 필드 수 / 전체 평가 필드 수

최종 점수 = 매칭된 Record 점수 합계 / max(GT Record 수, Actual Record 수)

개별 필드의 부분 점수 및 Record 누락·추가를 함께 반영하기 위한 방식.

### 4.2 List Evaluation

**평가 대상**

- Highlight Skills
- Other Skills
- Languages (code, level)

**주요 함수**

- `f1()`
- `list_f1_score()`
- `skills_diff()`
- `languages_score()`
- `evaluate_highlights()`

정규화 후 Exact Match를 기반으로 TP, FP, FN 집계.

- TP: GT와 일치하는 항목
- FP: 추가되거나 일치하지 않는 항목
- FN: 누락된 GT 항목

F1 = 2 × TP / (2 × TP + FP + FN)

추출 누락과 불필요한 추가 항목을 동시에 평가하기 위해 F1 Score 적용.

Highlight Skills는 매칭된 Experience 내부에서 대응하는 Highlight 문장끼리 비교.

Languages는 code와 level의 조합이 일치하는 경우 정답 처리.

별도의 기술명 Alias Matching 및 Semantic Matching 미적용.

### 4.3 Text Evaluation

**평가 대상**

- Highlight Text
- Exact Text

**주요 함수**

- `text_similarity()`
- `match_highlights()`
- `evaluate_highlights()`
- `exact_text_score()`

#### Highlight Text

Python `difflib.SequenceMatcher` 기반 문자열 유사도 계산.

매칭된 Experience 내부에서 유사도가 높은 Highlight 문장끼리 일대일 매칭.

Highlight Text Score = 매칭된 문장 유사도 합계 / max(GT Highlight 수, Actual Highlight 수)

문자 단위 차이와 Highlight 누락 및 추가를 함께 평가.

#### Exact Text

추출된 Highlight가 이력서 원문 문장과 완전히 일치하는 비율 계산.

Exact Text Score = 원문과 일치하는 Highlight 수 / 전체 추출 Highlight 수

Highlight가 없는 정상 Output은 Exact Text 평가에서 제외.

원문 보존 여부를 평가하기 위한 지표이며, Highlight의 전체 추출률을 의미하지 않음.

### 4.4 Hallucination Evaluation

**주요 함수**

- `hallucination_count()`

Highlight Skills, Other Skills 및 Company를 대상으로 원문과 GT 양쪽에 존재하지 않는 값을 검사.

동일한 의심 값은 중복 제거 후 집계.

예시:

| 원문 | GT | Actual | Hallucination |
| --- | --- | --- | --- |
| Excel | Microsoft Excel | Microsoft Excel | 0 |
| Excel | Microsoft Excel | Excel | 0 |
| Excel | Microsoft Excel | Tableau | 1 |

정식 기술명으로 추출된 값이 원문에 없더라도 GT에 존재하면 Hallucination에서 제외.

현재 검사는 Skills 및 Company로 제한되며 모든 종류의 사실 오류를 검출하는 것은 아님.

### 4.5 Extraction Evaluation

**주요 함수**

- `extraction_score()`

GT에 정보가 존재하는 필드를 대상으로 Actual Output의 추출 여부 평가.

- 정보 추출: 1점
- 빈 리스트: 0점
- GT에 해당 정보가 없음: 평가 제외

전체 필드 누락과 추출 정확도를 구분하여 분석하기 위한 지표.

### 4.6 Consistency Evaluation

**주요 함수**

- `canonicalize()`
- `consistency_score()`

동일한 이력서의 3회 실행 결과 비교.

리스트 순서 차이는 무시하며 전체 Profile의 값이 모두 일치하는 경우 1점, 하나라도 다르면 0점.

실패 Run이 포함된 완료 Case는 0점 처리.

추론된 job_titles 및 계산 필드도 Consistency 평가에 포함.

## 5. Overall Score

다음 7개 정확도 지표의 동일 가중 평균.

- Exact Text
- Highlight Text
- Highlight Skills
- Experience
- Education
- Languages
- Other Skills

각 Metric의 Run별 점수를 평균한 후 7개 Metric 평균으로 Overall Score 계산.

Hallucination Count, Extraction Rate, Consistency, Output Availability는 별도의 진단 지표로 관리.

### 실패 Run 처리

Agent의 UnexpectedModelBehavior 발생 시 실패 결과 JSON 저장.

- 실패 Run의 7개 정확도 지표: 0점
- GT에 정보가 존재하는 Extraction 항목: 0점
- Output Availability: 실제 성공 Run만 반영
- 재실행 시 기존 실패 기록 유지

API Key 만료 등 평가 환경의 인증 오류는 모델의 추출 실패와 구분하여 실행 중단.

## 6. Baseline Evaluation

### 평가 환경

- Model: `openai:gpt-4.1-mini`
- Dataset: 영어 이력서 12개
- 반복 실행: 이력서당 3회
- 전체 Run: 36회
- 성공: 36회
- 실패: 0회
- 미실행: 0회
- Agent 기준: #136 반영 이후 main (`a0b0597`)
- 평가일: 2026-12-13

### Baseline 결과

| Metric | 이전 Baseline | 신규 Baseline |
| --- | ---: | ---: |
| Exact Text | 99.21% | 98.15% |
| Highlight Text | 55.36% | 97.18% |
| Highlight Skills | 50.35% | 88.01% |
| Experience | 56.13% | 96.76% |
| Education | 53.70% | 96.30% |
| Languages | 63.33% | 82.41% |
| Other Skills | 52.31% | 94.14% |
| **Overall Score** | **61.49%** | **93.28%** |
| Hallucination Count | 0 | 0 |
| Consistency | 0% | 0% |
| 최초 Output Availability | 94.44% | 100% |

이전 Baseline은 #136 병합 이전 Agent 기준이며, 누락 Run 재실행 후 36개 Output을 확보한 결과.

신규 Baseline은 실패 Run을 포함하는 평가 구조로 재측정.

Prompt, 평가 로직 및 일부 GT가 함께 변경되었으므로 점수 차이를 순수 Prompt 개선 효과로 해석할 수 없음.

### Extraction Rate

| 평가 대상 | 이전 Baseline | 신규 Baseline |
| --- | ---: | ---: |
| Experiences | 58.33% | 100% |
| Educations | 55.56% | 100% |
| Languages | 66.67% | 100% |
| Other Skills | 55.56% | 100% |

### 결과 분석

- Overall Score 61.49% → 93.28%.
- 기존 Agent에서 발생했던 전체 필드 추출 누락 현상 미발생.
- 신규 Baseline의 모든 Run에서 주요 필드 추출 확인.
- Exact Text 평가 대상 21회 → 36회.
- Consistency는 전체 Profile 완전 일치 기준으로 0%.

## 7. 주요 오류 및 개선 방향

| 평가 대상 | GT | Actual | 오류 유형 |
| --- | --- | --- | --- |
| Highlight Skills | PostgreSQL | Postgres | 기술명 표준화 |
| Highlight Skills | Microsoft Excel | Excel | 기술명 표준화 |
| Languages | fluent | good | 언어 수준 변환 |
| Education | Bachelor’s degree | Bachelor's degree | 원문 표기 차이 |
| Experience | 개인 프로젝트 제외 | 개인 프로젝트 포함 | 경력 분류 |

### 후속 작업 (#72)

- 언어 수준 변환 규칙 명시 (A1/A2 → basic, B1/B2 → good, C1/C2 → fluent).
- Highlight Skills의 기술명 표준화 개선.
- Other Skills 추출 누락 개선.
- 개인 프로젝트와 실제 경력의 구분 개선 검토.
- 전체 Profile 반복 실행 일관성 분석.
- Prompt 및 모델 변경에 따른 성능 비교.
- 신규 Baseline 93.28%를 기준으로 개선 효과 측정.

## 8. 평가 시스템의 한계

- 영어 이력서 12개로 제한된 데이터셋.
- 기술명 및 학위명의 의미적 동일성 평가 미적용.
- Greedy Matching이 항상 전역 최적 매칭을 보장하지 않음.
- Exact Text는 추출된 문장의 원문 보존 여부만 평가.
- Extraction Rate는 필드가 비어 있지 않은지를 평가하며 개별 항목의 완전성을 보장하지 않음.
- Consistency는 전체 Profile의 완전 일치 기준으로 엄격하게 평가.
- Hallucination 검사는 Skills 및 Company로 제한.
- job_titles 및 계산 필드에 대한 별도 정확도 평가 미구현.
- 동일 Dataset을 반복적으로 활용한 Prompt 최적화 시 데이터셋 과적합 가능성.

## 9. 코드 구조 및 실행 방법

| 파일 | 역할 |
| --- | --- |
| `backend/evals/profile/dataset/` | Resume 및 Ground Truth JSON |
| `backend/evals/profile/metrics.py` | 평가 알고리즘 및 정규화 |
| `backend/evals/profile/run.py` | Agent 실행, 평가 및 결과 집계 |
| `backend/evals/profile/outputs/` | Agent Output 저장 |
| `backend/evals/profile/results/` | 평가 결과 및 상세 Diff 저장 |
| `backend/test/evals/test_metrics.py` | 평가 Unit Test |

### Agent 실행 및 평가

Repository 최상위에 `.env`가 있는 경우:

```bash
cd backend
uv run --env-file ../.env python -m evals.profile.run --generate
```

### 기존 Output 재평가

```bash
uv run python -m evals.profile.run
```

저장된 Output 평가 시 LLM API 호출 및 비용 없음.

새 모델 또는 Prompt 평가 시 기존 outputs 폴더를 별도로 보존하고 새로운 Output 생성.

## 10. 테스트 결과

- Evaluation Unit Test: 12 passed
- 전체 Unit Test: 146 passed
- Ruff Lint: 통과
- Ruff Format: 통과