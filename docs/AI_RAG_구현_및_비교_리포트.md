# AI / RAG 구현 및 비교 리포트

> 전체 시스템 아키텍처는 [`architecture.md`](./architecture.md)에서 확인할 수 있습니다.  
> 이 문서는 그중 **AI / RAG 기능을 실제로 어떻게 구현했는지**를 중심으로 정리합니다.

---

## 1. AI 리포트 생성

대시보드에서 선택한 분석 영역의 데이터만 AI 컨텍스트로 구성하고,
Cloud Run Job을 통해 Gemini에 전달하여 리포트를 생성합니다.

```mermaid
flowchart LR
    D["Dashboard"] --> DATA["선택 데이터"]
    DATA --> Q["AI_JOB_QUEUE"]
    Q --> J["Cloud Run Job"]
    J --> G["Gemini 2.5 Flash"]
    G --> R["AI Report"]

    style DATA fill:#669DF6,color:#fff
    style Q fill:#669DF6,color:#fff
    style J fill:#5B9BD5,color:#fff
    style G fill:#8E75B2,color:#fff
    style R fill:#8E75B2,color:#fff
```

### AI 컨텍스트 구성

전체 데이터를 그대로 프롬프트에 넣지 않고, 사용자가 선택한 분석 영역만 포함합니다.

주요 데이터 컨텍스트:

- `monthly_summary` — 월별 매출 추이
- `product_summary` — 카테고리별 매출
- `weekly_summary` / `daily_summary` — 주간·일간 추이
- `ga_summary` / `ga_source_summary` — GA4 채널·소스 성과
- `book_summary` — 교재 순위
- `event_summary` — 이벤트 전환율
- `trend_summary` — 네이버 검색 트렌드
- `refund_summary` — 환불·환급 분석
- `mapping_summary` — 상품 그룹 비교
- `kpi_summary` — KPI 달성률

사용자가 선택한 분석 영역에 따라 `include_flags`로 필요한 리포트 섹션만 활성화합니다.

### 리포트 섹션

| 섹션 | 내용 |
|---|---|
| `executive_summary` | 종합 요약 |
| `sales_trend` | 매출 추이 |
| `sales_increase` / `sales_decrease` | 매출 증가·감소 요인 |
| `refund_analysis` | 환불·환급 분석 |
| `product_mapping` | 상품 그룹 비교 |
| `book_ranking` | 교재 순위 |
| `search_trend` | 검색 트렌드 |
| `ga_campaign` / `ga_source_revenue` | GA 성과 |
| `event_conversion` | 이벤트 전환 |
| `next_action` | Next Action |

### 미완료 월 처리

기준일이 월말이 아닌 경우 해당 월의 KPI가 낮게 보일 수 있으므로,
프롬프트에 **미완료 월 경고**를 자동 삽입하여 AI가 이를 실제 실적으로 오해하지 않도록 합니다.

---

## 2. 비동기 AI 처리

Streamlit에서 Gemini를 직접 호출하지 않고,
`AI_JOB_QUEUE`와 Cloud Run Job을 이용해 비동기로 처리합니다.

```mermaid
sequenceDiagram
    participant U as 사용자
    participant D as Dashboard
    participant Q as AI_JOB_QUEUE
    participant J as Cloud Run Job
    participant G as Gemini

    U->>D: AI 분석 생성
    D->>Q: 작업 등록 (pending)
    D->>J: Job 트리거
    J->>Q: 작업 claim (running)
    J->>G: Prompt 전송
    G-->>J: 섹션별 분석
    J->>Q: 결과 저장 (done)
    D->>Q: 2초 폴링
    Q-->>D: 결과 반환
```

### Job 상태

| 상태 | 의미 |
|---|---|
| `pending` | 작업 대기 |
| `running` | Worker가 작업 처리 중 |
| `done` | 결과 저장 완료 |
| `error` | 처리 실패 |

### 처리 구조

- 모델: `gemini-2.5-flash`
- Vertex AI 리전: `asia-northeast3`
- 타임아웃: 240초
- `worker_id` 기반 claim으로 동시성 안전 처리
- 결과는 `## 섹션제목` 기준으로 파싱

Streamlit 세션을 AI 처리 동안 블로킹하지 않도록 분리하여,
대시보드와 장시간 AI 작업을 독립적으로 처리합니다.

---

## 3. Report Storage

생성된 AI 리포트는 용도에 따라 3개의 BigQuery 테이블로 분리하여 저장합니다.

```mermaid
flowchart LR
    R["AI Report"] --> A["AI_REPORTS<br/>리포트 원문"]
    R --> C["AI_REPORT_CHUNKS<br/>RAG 검색 단위"]
    R --> D["AI_REPORT_DATA<br/>분석 Snapshot"]

    style A fill:#669DF6,color:#fff
    style C fill:#412991,color:#fff
    style D fill:#669DF6,color:#fff
```

| Layer | Purpose |
|---|---|
| `AI_REPORTS` | 리포트 섹션 · AI 내용 · 담당자 의견 · 메타데이터 |
| `AI_REPORT_CHUNKS` | RAG 검색용 Chunk + Embedding (768차원) |
| `AI_REPORT_DATA` | 분석 당시 사용한 원본 데이터 Snapshot |

### 저장 목적

- `AI_REPORTS` — 사람이 읽고 검토하는 리포트
- `AI_REPORT_CHUNKS` — 자연어 검색을 위한 검색 단위
- `AI_REPORT_DATA` — 리포트 생성 당시 분석에 사용한 데이터 보존

리포트 원문과 검색용 데이터, 분석 당시 Snapshot을 분리하여
각각의 목적에 맞게 활용할 수 있도록 구성했습니다.

---

## 4. RAG 구현

저장된 AI 리포트를 Chunk 단위로 구성하고,
Embedding을 생성하여 BigQuery `VECTOR_SEARCH`로 검색합니다.

```mermaid
flowchart LR
    R["AI Report"] --> C["Chunk"]
    C --> E["Embedding<br/>768 dim"]
    E --> V["BigQuery<br/>VECTOR_SEARCH"]
    V --> G["Gemini"]
    G --> A["Grounded Answer"]

    style C fill:#669DF6,color:#fff
    style E fill:#8E75B2,color:#fff
    style V fill:#412991,color:#fff
    style G fill:#8E75B2,color:#fff
    style A fill:#412991,color:#fff
```

### Chunk 구성

검색 단위에는 다음 내용을 포함합니다.

- AI 분석 내용
- 담당자 의견
- 분석 근거 데이터 요약
- 사업군 / 기간 / 리포트명 Context

각 Chunk에 `[사업군명 · 기간 · 리포트명]` 컨텍스트를 함께 저장하여
검색 시 문서의 맥락을 유지합니다.

### Embedding

사용 모델은 `text-multilingual-embedding-002`이며
**768차원** 벡터를 생성합니다.

- 배치 크기: 5
- 텍스트 최대 8,000자
- 리전 폴백: `asia-northeast3 → us-central1`

### Vector Search

```text
User Question
      ↓
Query Embedding
      ↓
BigQuery VECTOR_SEARCH
      ↓
관련 Chunk + Metadata
      ↓
Gemini
      ↓
근거 기반 Answer
```

검색 조건:

- `COSINE` 유사도
- 기본 `top_k = 8` (최대 50)
- `bsark / period / tab` 사전 필터
- 임베딩 실패 시 키워드 `LIKE` 검색으로 폴백

별도 Vector DB를 두지 않고 기존 BigQuery 인프라에서
벡터 검색과 메타데이터 필터링을 함께 처리하도록 구성했습니다.

---

## 5. 과거 리포트 비교

현재 리포트와 과거에 저장된 리포트를 함께 Gemini에 전달하여
변화와 반복 패턴을 분석합니다.

```mermaid
flowchart LR
    CURRENT["현재 리포트"]
    PAST["과거 리포트"]

    CURRENT --> G["Gemini"]
    PAST --> G

    G --> RESULT["비교 리포트"]

    RESULT --> A["✅ 개선"]
    RESULT --> B["⚠️ 악화"]
    RESULT --> C["🔁 반복 패턴"]
    RESULT --> D["🎯 확인 필요"]

    style G fill:#8E75B2,color:#fff
    style RESULT fill:#8E75B2,color:#fff
```

### 비교 항목

1. 📊 한눈에 보기
2. ✅ 개선된 항목
3. ⚠️ 악화된 항목
4. 🔁 반복되는 패턴
5. 🎯 지금 봐야 할 것

수치 변화는 `과거 → 현재` 형태로 표시하고,
근거가 없는 내용은 생성하지 않도록 구성합니다.

---

## 6. 담당자 의견의 재활용

AI가 생성한 리포트는 담당자가 검토하고 의견을 추가할 수 있습니다.
저장된 담당자 의견은 이후 RAG와 비교 분석에서 다시 활용합니다.

```mermaid
flowchart LR
    AI["AI 분석"] --> SAVE["Report Storage"]
    OP["담당자 의견"] --> SAVE
    SAVE --> RAG["RAG Corpus"]
    SAVE --> CMP["Comparison"]

    style AI fill:#8E75B2,color:#fff
    style OP fill:#669DF6,color:#fff
    style RAG fill:#412991,color:#fff
    style CMP fill:#8E75B2,color:#fff
```

담당자 의견은:

- RAG Chunk에 `[담당자 의견]` 형태로 포함
- 비교 리포트에는 `[당시 담당자 의견]`으로 제공
- 과거 리포트의 맥락을 이해하는 근거로 활용

즉, AI가 한 번 생성하고 끝나는 것이 아니라

**AI 분석 → 담당자 검토 → 저장 → RAG / 비교 분석 재활용**

으로 이어지는 구조입니다.

---

## 7. 설계 결정

### Cloud Run Job + BigQuery Polling

| 대안 | 선택 | 이유 |
|---|---|---|
| Streamlit 직접 호출 | ❌ | WebSocket 타임아웃 및 메모리 부담 |
| Cloud Functions | ❌ | 장시간 AI 처리에 부적합 |
| **Cloud Run Job + BQ Polling** | ✅ | 비동기 처리, 상태 추적, 비용 효율 |
| Pub/Sub + Push | ❌ | Streamlit이 HTTP endpoint가 아님 |

### BigQuery VECTOR_SEARCH

| 대안 | 선택 | 이유 |
|---|---|---|
| Pinecone / Weaviate | ❌ | 별도 인프라 관리 및 비용 |
| Vertex AI Vector Search | ❌ | 소규모 데이터에 과도한 인프라 |
| **BigQuery VECTOR_SEARCH** | ✅ | 기존 데이터 인프라 활용, SQL 기반 필터링 |

### 왜 Chunk 단위로 저장하는가?

리포트 전체를 하나의 벡터로 저장하지 않고,
**섹션 + 데이터 요약 단위**로 나누어 저장합니다.

이를 통해 질문과 관련된 내용만 검색할 수 있도록 하고
검색 정밀도를 높였습니다.

### Embedding 실패 Fallback

Embedding 생성에 실패한 경우에도 검색이 중단되지 않도록
키워드 `LIKE` 검색으로 자동 전환합니다.

---

## 8. Prompt 구조

### AI Report

```text
[Role]
온라인 교육 사업부 데이터 분석 전문가

[Data]
기본 정보 · 매출 · 상품 · GA · 교재
이벤트 · 검색 트렌드 · 환불 · 상품 매핑

[Output]
선택된 섹션만 생성
구체적인 수치 포함
지정된 섹션 형식 유지
근거 없는 추측 금지
```

### RAG

```text
[Question]
사용자 자연어 질의

[Context]
VECTOR_SEARCH로 검색된 관련 Chunk

[Output]
근거 기반 답변
인용 번호 [1], [2] 표시
구체적인 수치 인용
근거에 없는 내용 추측 금지
```

---

## 9. 운영 모니터링

### AI Job

```sql
-- 최근 실패 작업
SELECT job_id, job_type, error_message, created_at
FROM `DASHBOARD.AI_JOB_QUEUE`
WHERE status = 'error'
ORDER BY created_at DESC
LIMIT 10;
```

### RAG Corpus

```sql
-- 사업군별 청크 수
SELECT bsark_name, tab, COUNT(*) AS chunks
FROM `DASHBOARD.AI_REPORT_CHUNKS`
GROUP BY bsark_name, tab
ORDER BY chunks DESC;
```

```sql
-- 임베딩 미생성 청크
SELECT COUNT(*) AS empty_embeddings
FROM `DASHBOARD.AI_REPORT_CHUNKS`
WHERE ARRAY_LENGTH(embedding) = 0;
```
