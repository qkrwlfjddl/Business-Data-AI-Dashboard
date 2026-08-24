# RAG 시스템 및 AI 비교 리포트 아키텍처

## 1. 시스템 개요

대시보드의 AI 기능은 **3가지 핵심 모듈**로 구성된다:

1. **AI 리포트 생성** — 대시보드 데이터를 수집하여 Gemini로 종합 분석 리포트 작성
2. **RAG (Retrieval-Augmented Generation)** — 과거 리포트를 임베딩 벡터로 저장하고, 자연어 검색으로 관련 맥락을 찾아 답변 생성
3. **비교 리포트** — 현재 리포트와 과거 보관 리포트를 자동 비교하여 변화 포인트 추출

```
┌─────────────────────────────────────────────────────────────────┐
│                     AI 리포트 탭 (app.py)                        │
├──────────────┬───────────────────┬──────────────────────────────┤
│  종합 리포트  │   비교 리포트      │   RAG 챗봇                   │
│  (생성/보관)  │  (과거 대비 분석)  │  (자연어 Q&A)               │
└──────┬───────┴────────┬──────────┴──────────────┬───────────────┘
       │                │                         │
       ▼                ▼                         ▼
┌──────────────┐ ┌──────────────┐ ┌──────────────────────────────┐
│ Gemini 2.5   │ │ Gemini 2.5   │ │ VECTOR_SEARCH (BQ)           │
│ Flash        │ │ Flash        │ │ + text-multilingual-embed-002│
│ (리포트생성) │ │ (비교분석)   │ │ + Gemini (종합답변)          │
└──────────────┘ └──────────────┘ └──────────────────────────────┘
```

---

## 2. AI 리포트 생성 흐름

### 2.1 데이터 수집 → 프롬프트 조립 → 비동기 처리

```
[사용자: "AI 분석 생성" 클릭]
       │
       ▼
┌─────────────────────────────────────────────┐
│ 데이터 수집 (app.py _build_ai_prompt)       │
│                                             │
│ • monthly_summary (월별 매출 추이)          │
│ • product_summary (카테고리별 매출)         │
│ • weekly_summary (주간 추이)               │
│ • daily_summary (일간 추이)                │
│ • ga_summary (GA4 채널 성과)               │
│ • ga_source_summary (소스/매체 매출전환)    │
│ • book_summary (교재 순위)                 │
│ • event_summary (이벤트 전환율)            │
│ • trend_summary (네이버 검색 트렌드)       │
│ • refund_summary (환불/환급 분석)          │
│ • mapping_summary (상품 그룹 비교)         │
│ • kpi_summary (KPI 달성률)                 │
└──────────────────────┬──────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────┐
│ 프롬프트 빌드 (prompts/report_prompt.py)    │
│                                             │
│ • include_flags에 따라 섹션 활성화          │
│ • 미완료 월 경고 자동 삽입                  │
│ • 출력 형식 지시 (섹션별 5~8문장)          │
└──────────────────────┬──────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────┐
│ 비동기 처리                                  │
│                                             │
│ 1. AI_JOB_QUEUE에 INSERT (status=pending)   │
│ 2. Cloud Run Job 트리거                     │
│ 3. 2초 간격 폴링 (최대 240초)              │
│ 4. 결과 수신 → 섹션별 파싱 → UI 렌더       │
└─────────────────────────────────────────────┘
```

### 2.2 리포트 섹션 구조

| 섹션 키 | 제목 | 의존 플래그 |
|---------|------|------------|
| `executive_summary` | 종합 요약 | 항상 포함 |
| `sales_trend` | 매출 추이 분석 | 매출 |
| `sales_increase` | 매출 증가 항목 — 견인 요인 | 매출 |
| `sales_decrease` | 매출 감소 항목 — 하락 요인 | 매출 |
| `refund_analysis` | 환불·환급 분석 | 환불/환급 |
| `product_mapping` | 상품 그룹 비교 분석 | 상품별 매핑 |
| `book_ranking` | 교재 순위 분석 | 교재 순위 |
| `search_trend` | 네이버 검색 트렌드 분석 | 검색 트렌드 |
| `search_book_corr` | 검색 트렌드 × 교재순위 상관 | 검색 트렌드 AND 교재 순위 |
| `ga_campaign` | GA 채널 효율 × 매출 기여 | GA 성과 |
| `ga_source_revenue` | GA 소스/매체별 매출전환 | GA 소스 매출 |
| `event_conversion` | 이벤트 전환 분석 | 이벤트 |
| `next_action` | Next Action 제안 | 항상 포함 |

사용자가 체크박스로 포함할 섹션을 선택하면, `include_flags`에 따라 해당 섹션만 프롬프트에 포함된다.

### 2.3 미완료 월 처리

기준일이 월말이 아닌 경우, 해당 월의 KPI 달성률이 낮게 나오는 것은 데이터가 미완성이기 때문.
프롬프트에 자동으로 경고를 삽입하여 AI가 "미달"로 오분석하지 않도록 한다:

```python
if end_date.day < last_day_of_month:
    # "[중요 — 미완료 월 주의] N월은 아직 진행 중인 달입니다..."
    # AI에게 달성률 미달로 분석하지 말라고 명시
```

---

## 3. RAG (Retrieval-Augmented Generation) 시스템

### 3.1 3-레이어 저장 구조

```
┌─────────────────────────────────────────────────────────┐
│ Layer 1: AI_REPORTS (사람이 읽는 단위)                   │
│                                                         │
│ • report_id, bsark, period, base_date                  │
│ • section_key, section_title, ai_content               │
│ • opinion (담당자 의견)                                 │
│ • report_scope: 'tab' | 'full'                         │
│ • filters_json, created_by, source_type                │
└─────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────┐
│ Layer 2: AI_REPORT_CHUNKS (RAG 검색 대상)               │
│                                                         │
│ • chunk_id = "{report_id}_{seq}"                       │
│ • chunk_text (요약 + 수치, 8000자 제한)                │
│ • embedding (768차원, COSINE 유사도)                    │
│ • tab, section_key, source_ref, filters_json           │
│ • Partition: DATE(created_at)                          │
│ • Cluster: bsark, tab, period                          │
└─────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────┐
│ Layer 3: AI_REPORT_DATA (원본 집계 스냅샷)              │
│                                                         │
│ • report_id, tab, dataset_name                         │
│ • data_json (인라인) 또는 gcs_uri (대용량)             │
│ • schema_json (컬럼/타입/의미)                         │
│ • row_count                                            │
└─────────────────────────────────────────────────────────┘
```

### 3.2 임베딩 생성 파이프라인

```python
# 사용 모델: text-multilingual-embedding-002 (768차원)
# 리전 폴백: asia-northeast3 → us-central1

def _embed_texts(texts, task_type="RETRIEVAL_DOCUMENT"):
    """
    - 배치 크기: 5 (모델 한도 고려)
    - 텍스트 제한: 8000자 truncate
    - 실패 시: 빈 배열 반환 (나중에 백필 가능)
    """
```

**임베딩 대상 청크 종류:**
1. AI 분석 섹션 텍스트 + 담당자 의견
2. 원본 데이터 요약 (프롬프트 근거로 사용된 데이터)

각 청크 앞에 `[사업군명 · 기간 · 리포트명]` 컨텍스트 프리픽스를 붙여 검색 정확도 향상.

### 3.3 벡터 검색 흐름

```
[사용자: "7월 매출 하락 원인이 뭐야?"]
       │
       ▼
┌──────────────────────────────────────┐
│ 1. 쿼리 임베딩                        │
│    task_type = "RETRIEVAL_QUERY"     │
└──────────────────────┬───────────────┘
                       │
                       ▼
┌──────────────────────────────────────┐
│ 2. VECTOR_SEARCH (BigQuery)          │
│                                      │
│    • distance_type: COSINE           │
│    • top_k: 8 (최대 50)             │
│    • 사전 필터: bsark, period, tab   │
│                                      │
│    폴백: 임베딩 실패 시 LIKE 검색    │
└──────────────────────┬───────────────┘
                       │
                       ▼
┌──────────────────────────────────────┐
│ 3. Gemini 종합 답변                   │
│                                      │
│    • 검색된 청크를 [근거 1]~[근거 N] │
│      형태로 컨텍스트 제공            │
│    • "근거에 없는 내용은 추측 금지"  │
│    • 인용 번호 [1], [2] 형식 표기    │
│    • 서로 다른 탭/기간 데이터 교차    │
└──────────────────────────────────────┘
```

### 3.4 저장 단위 (report_id 규칙)

| 유형 | report_id 패턴 | 설명 |
|------|---------------|------|
| 탭 저장 | `{bsark}_{period}_{tab}_{yyyymmddHHMM}` | 개별 탭 분석 결과 |
| 전체 저장 | `{bsark}_{period}_{name}_full` | 모든 탭 종합 리포트 |

같은 이름으로 다시 보관하면 해당 건만 교체 (DELETE → INSERT).

---

## 4. 비교 리포트 시스템

### 4.1 비교 흐름

```
┌────────────────────────────────────────────┐
│ 입력                                        │
│                                            │
│ • current_sections: 현재 기간 리포트 내용  │
│ • past_reports: 보관된 과거 기간별 리포트   │
│   {period: {section_key: {title, content,  │
│    opinion}}}                               │
└────────────────────────┬───────────────────┘
                         │
                         ▼
┌────────────────────────────────────────────┐
│ 프롬프트 조립 (comparison_prompt.py)        │
│                                            │
│ • 현재 리포트: 모든 섹션 텍스트            │
│ • 과거 리포트: 기간별 섹션 + 담당자 의견   │
│ • 출력 형식: 5개 고정 섹션                 │
└────────────────────────┬───────────────────┘
                         │
                         ▼
┌────────────────────────────────────────────┐
│ Gemini 비교 분석                            │
│                                            │
│ AI_JOB_QUEUE → Cloud Run Job → 결과 반환   │
│ (job_type = "comparison")                  │
└────────────────────────────────────────────┘
```

### 4.2 비교 리포트 출력 형식

```markdown
## 📊 한눈에 보기
- 총평: (1문장, 40자 이내)
- 좋아진 점: (1문장, 40자 이내)
- 나빠진 점: (1문장, 40자 이내)

## ✅ 개선된 항목
- **[항목명]** 과거 수치 → 현재 수치 · 한 줄 설명
(최대 4개)

## ⚠️ 악화된 항목
- **[항목명]** 과거 수치 → 현재 수치 · 한 줄 설명
(최대 4개)

## 🔁 반복되는 패턴
- (여러 기간에 걸쳐 반복되는 것만, 최대 3개)

## 🎯 지금 봐야 할 것
- (담당자가 바로 확인·조치할 것만, 최대 3개)
```

### 4.3 비교 프롬프트 작성 규칙

- 5개 고정 섹션 외 추가 금지
- 모든 항목은 불릿(- ) 한 줄, 줄바꿈 없는 한 문장
- 각 줄 60자 제한
- 수치 변화: `과거 → 현재` 형태 필수
- 근거 없는 항목은 아예 생략 (없다는 설명도 금지)
- 마크다운 표(| |) 사용 금지

---

## 5. AI Job 처리 아키텍처

### 5.1 비동기 큐 구조

```sql
-- AI_JOB_QUEUE 테이블
CREATE TABLE AI_JOB_QUEUE (
  job_id        STRING,     -- UUID
  job_type      STRING,     -- 'report' | 'comparison'
  bsark         STRING,
  status        STRING,     -- 'pending' | 'running' | 'done' | 'error'
  request_json  STRING,     -- {prompt: "...", ...}
  result_json   STRING,     -- {sections: {...}} 또는 {text: "..."}
  error_message STRING,
  created_at    TIMESTAMP,
  started_at    TIMESTAMP,
  completed_at  TIMESTAMP
)
```

### 5.2 작업 처리 (dash_ai/run_ai_job.py)

```
pending → [claim] → running → [Gemini 호출] → done
                                     └─ 실패 → error
```

- **모델**: `gemini-2.5-flash` (Vertex AI, asia-northeast3)
- **타임아웃**: 240초
- **응답 파싱**: `## 섹션제목` 헤더로 split → section_map 키워드 매칭
- **동시성 안전**: worker_id 태깅으로 claim 충돌 방지

### 5.3 두 가지 호출 모드

| 모드 | 파일 | 모델 | 용도 |
|------|------|------|------|
| Cloud Run Job | `run_ai_job.py` | Gemini 2.5 Flash (Vertex AI) | 종합 리포트, 비교 분석 |
| HTTP Service | `server.py` | Gemini 3.5 Flash Lite (AI Studio) | 저지연 단발 응답 |

---

## 6. 담당자 의견 시스템

리포트 각 섹션에 담당자가 **의견(opinion)**을 추가할 수 있다:

- AI가 생성한 분석에 대한 보완/수정 의견
- RAG 저장 시 청크 텍스트에 `[담당자 의견] ...` 형태로 포함
- 비교 리포트 프롬프트에도 `[당시 담당자 의견]`으로 제공
- 과거 리포트의 맥락을 AI가 더 정확하게 이해하는 데 활용

```python
# 청크 생성 시
text = f"[{bsark_name} · {period} · {report_name}] {title}\n{content}"
if opinion:
    text += f"\n[담당자 의견] {opinion}"
```

---

## 7. 벡터 인덱스 전략

```sql
-- 행이 수천 건 이상일 때 활성화 (현재는 브루트포스)
CREATE VECTOR INDEX IF NOT EXISTS ai_report_chunks_idx
ON `DASHBOARD.AI_REPORT_CHUNKS`(embedding)
OPTIONS (index_type = 'IVF', distance_type = 'COSINE');
```

- **현재**: 행 수가 적어 인덱스 없이 브루트포스 VECTOR_SEARCH 동작
- **향후**: 데이터 누적 시 IVF 인덱스 생성으로 검색 가속
- **폴백**: 임베딩 생성 실패 시 `LIKE` 키워드 검색으로 자동 전환

---

## 8. 설계 결정 사항

### 왜 Cloud Run Job + 폴링?

| 대안 | 채택 여부 | 이유 |
|------|----------|------|
| Streamlit 내 직접 호출 | ❌ | WebSocket 타임아웃 (60초), 메모리 부족 |
| Cloud Functions | ❌ | 240초 응답 시간 초과 가능, 콜드 스타트 |
| Cloud Run Job + BQ 폴링 | ✅ | 최대 10분 실행, 상태 추적 용이, 비용 효율 |
| Pub/Sub + Push | ❌ | Streamlit이 HTTP endpoint가 아니라 수신 불가 |

### 왜 BQ VECTOR_SEARCH?

| 대안 | 채택 여부 | 이유 |
|------|----------|------|
| Pinecone/Weaviate | ❌ | 별도 인프라 관리, 비용 추가 |
| Vertex AI Vector Search | ❌ | 최소 과금 높음, 소규모에 부적합 |
| BQ VECTOR_SEARCH | ✅ | 기존 인프라 활용, 필터(bsark/period/tab) 자연스러움, SQL 통합 |

### 왜 청크 단위 저장?

- 리포트 전체를 하나의 벡터로 만들면 검색 정밀도 저하
- 섹션(매출/GA/교재 등) + 데이터 요약을 각각 청크로 → 질문과 관련 높은 부분만 정확히 검색
- `token_count` 기록으로 향후 토큰 예산 관리 가능

---

## 9. 프롬프트 엔지니어링 패턴

### 리포트 생성 프롬프트 구조

```
[역할 부여] 온라인 교육 사업부 데이터 분석 전문가

[데이터 블록]
  ## 기본 정보 (기간, 비교 연도, KPI)
  ## 매출 데이터 (월별)
  ## 카테고리별 매출
  ## 주간/일간 추이
  ## GA/교재/이벤트/트렌드/환불/매핑...

[출력 지시]
  • 섹션 수 명시 ("지정된 N개 섹션으로")
  • 섹션 제목 정확히 유지
  • 각 섹션 5~8문장
  • 구체적 수치 필수 포함
  • **굵게** 대신 이모지 사용
  • 번호(1. 2. 3.) 사용, 불릿(-) 금지
  • 마크다운 표 금지
```

### RAG 답변 프롬프트 구조

```
[역할 부여] 데이터 분석 전문가

[질문] 사용자 자연어 질의

[근거 문서]
  [근거 1] tab=X, 기간=Y, 사업군=Z
  청크 텍스트...

  [근거 2] ...

[지시]
  • 근거에 없는 내용 추측 금지
  • 인용 번호 [1], [2] 형식 표기
  • 서로 다른 탭/기간 교차 비교
  • 구체적 수치 인용
```

---

## 10. 운영 모니터링

### AI Job 상태 확인

```sql
-- 최근 실패 작업
SELECT job_id, job_type, error_message, created_at
FROM `DASHBOARD.AI_JOB_QUEUE`
WHERE status = 'error'
ORDER BY created_at DESC
LIMIT 10;

-- 평균 처리 시간
SELECT
  job_type,
  AVG(TIMESTAMP_DIFF(completed_at, started_at, SECOND)) AS avg_sec
FROM `DASHBOARD.AI_JOB_QUEUE`
WHERE status = 'done'
GROUP BY job_type;
```

### RAG 코퍼스 현황

```sql
-- 사업군별 청크 수
SELECT bsark_name, tab, COUNT(*) AS chunks
FROM `DASHBOARD.AI_REPORT_CHUNKS`
GROUP BY bsark_name, tab
ORDER BY chunks DESC;

-- 임베딩 미생성 청크 (백필 대상)
SELECT COUNT(*) AS empty_embeddings
FROM `DASHBOARD.AI_REPORT_CHUNKS`
WHERE ARRAY_LENGTH(embedding) = 0;
```
