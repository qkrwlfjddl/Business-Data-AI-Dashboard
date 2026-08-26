# RAG 시스템 및 AI 비교 리포트 아키텍처

## 1. 시스템 개요

대시보드의 AI 기능은 **AI 리포트 생성 → 리포트 저장 → 비교 분석 / RAG 검색**으로 이어지는 구조입니다.

```mermaid
flowchart LR
    D["Dashboard<br/>Streamlit"]
    AI["AI Report<br/>Gemini"]
    STORE["Report Storage<br/>BigQuery"]
    CMP["Comparison<br/>과거 리포트 비교"]
    RAG["RAG<br/>Embedding + Vector Search"]
    ANSWER["Natural Language<br/>Answer"]

    D --> AI --> STORE
    STORE --> CMP
    STORE --> RAG --> ANSWER

    style AI fill:#8E75B2,color:#fff
    style STORE fill:#669DF6,color:#fff
    style CMP fill:#8E75B2,color:#fff
    style RAG fill:#412991,color:#fff
    style ANSWER fill:#412991,color:#fff
```

### 핵심 모듈

| 모듈 | 역할 |
|---|---|
| **AI 리포트 생성** | 대시보드 데이터를 선택적으로 수집하여 Gemini로 분석 리포트 생성 |
| **비교 리포트** | 현재 리포트와 과거 리포트를 비교하여 변화·반복 패턴 추출 |
| **RAG** | 저장된 리포트를 검색 가능한 Chunk로 구성하고 자연어 질의에 근거 기반 답변 생성 |

---

## 2. AI 리포트 생성 흐름

사용자가 선택한 분석 영역만 AI 컨텍스트에 포함하고, Cloud Run Job을 통해 비동기로 처리합니다.

```mermaid
flowchart LR
    D["Dashboard<br/>분석 영역 선택"]
    DATA["Data Context<br/>선택 데이터 구성"]
    PROMPT["Prompt<br/>include_flags"]
    Q["AI_JOB_QUEUE<br/>pending"]
    JOB["Cloud Run Job<br/>run_ai_job.py"]
    G["Gemini 2.5 Flash"]
    R["AI Report"]

    D --> DATA --> PROMPT --> Q --> JOB --> G --> R

    style DATA fill:#669DF6,color:#fff
    style Q fill:#669DF6,color:#fff
    style JOB fill:#5B9BD5,color:#fff
    style G fill:#8E75B2,color:#fff
    style R fill:#8E75B2,color:#fff
```

### 비동기 처리

```mermaid
sequenceDiagram
    participant D as Dashboard
    participant Q as AI_JOB_QUEUE
    participant J as Cloud Run Job
    participant G as Gemini

    D->>Q: 작업 등록 (pending)
    D->>J: Job 트리거
    J->>Q: claim (running)
    J->>G: Prompt 전송
    G-->>J: 분석 결과
    J->>Q: 결과 저장 (done)
    D->>Q: 2초 폴링
    Q-->>D: 결과 반환
```

> 선택된 영역 데이터만 프롬프트에 포함하여 토큰 효율과 분석 정확도를 높였습니다.

### 데이터 컨텍스트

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

사용자가 체크한 분석 영역에 따라 `include_flags`로 필요한 섹션만 활성화합니다.

### 미완료 월 처리

기준일이 월말이 아닌 경우 해당 월의 KPI가 낮게 보일 수 있으므로,
프롬프트에 **미완료 월 경고**를 자동 삽입하여 AI가 이를 실제 실적으로 오해하지 않도록 합니다.

---

## 3. Report Storage Layer

생성된 리포트는 목적에 따라 **3개의 BigQuery 테이블**로 분리하여 저장합니다.

```mermaid
flowchart TB
    REPORT["AI Report"]

    REPORT --> R1["AI_REPORTS<br/>사람이 읽는 리포트"]
    REPORT --> R2["AI_REPORT_CHUNKS<br/>RAG 검색용"]
    REPORT --> R3["AI_REPORT_DATA<br/>분석 데이터 Snapshot"]

    R1 --> P1["섹션 · AI 내용<br/>담당자 의견 · 메타데이터"]
    R2 --> P2["Chunk · Embedding<br/>768차원"]
    R3 --> P3["data_json / gcs_uri<br/>schema · row_count"]

    style REPORT fill:#8E75B2,color:#fff
    style R1 fill:#669DF6,color:#fff
    style R2 fill:#412991,color:#fff
    style R3 fill:#669DF6,color:#fff
```

| Layer | Purpose |
|---|---|
| `AI_REPORTS` | 리포트 섹션 · AI 내용 · 담당자 의견 · 메타데이터 |
| `AI_REPORT_CHUNKS` | RAG 검색용 Chunk + Embedding (768차원) |
| `AI_REPORT_DATA` | 분석 당시 사용한 원본 데이터 Snapshot |

---

## 4. RAG (Retrieval-Augmented Generation)

저장된 리포트를 검색 가능한 Chunk로 만들고,
사용자의 자연어 질문과 관련된 과거 분석 내용을 찾아 Gemini가 답변합니다.

```mermaid
flowchart LR
    R["Saved Reports"]
    C["AI_REPORT_CHUNKS"]
    E["Embedding<br/>768 dim"]
    V["BigQuery<br/>VECTOR_SEARCH"]
    G["Gemini"]
    A["Grounded<br/>Answer"]

    R --> C --> E --> V --> G --> A

    style C fill:#669DF6,color:#fff
    style E fill:#8E75B2,color:#fff
    style V fill:#412991,color:#fff
    style G fill:#8E75B2,color:#fff
    style A fill:#412991,color:#fff
```

### 검색 흐름

```mermaid
sequenceDiagram
    participant U as User
    participant E as Embedding
    participant B as BigQuery
    participant G as Gemini

    U->>E: 자연어 질문
    E->>B: Query Embedding
    B->>B: VECTOR_SEARCH
    B-->>G: 관련 Chunk
    G-->>U: 근거 기반 답변
```

**검색 조건**
- `COSINE` 유사도
- 기본 `top_k = 8` (최대 50)
- `bsark / period / tab` 사전 필터
- 임베딩 실패 시 `LIKE` 검색으로 폴백

### Embedding

사용 모델은 `text-multilingual-embedding-002`이며 **768차원** 벡터를 생성합니다.

- 배치 크기: 5
- 텍스트 최대 8,000자
- 리전 폴백: `asia-northeast3 → us-central1`
- 대상: AI 분석 내용 + 담당자 의견 + 분석 근거 데이터 요약

각 Chunk에는 `[사업군명 · 기간 · 리포트명]` 컨텍스트를 함께 저장하여 검색 정확도를 높입니다.

---

## 5. 비교 리포트

현재 리포트와 과거 보관 리포트를 함께 Gemini에 전달하여
**개선 / 악화 / 반복 패턴 / 확인 필요 항목**을 추출합니다.

```mermaid
flowchart LR
    CURRENT["현재 리포트"]
    PAST["과거 리포트"]

    CURRENT --> CONTEXT["Comparison Context"]
    PAST --> CONTEXT

    CONTEXT --> JOB["AI_JOB_QUEUE"]
    JOB --> RUN["Cloud Run Job"]
    RUN --> G["Gemini 2.5 Flash"]
    G --> RESULT["비교 리포트"]

    style CONTEXT fill:#669DF6,color:#fff
    style JOB fill:#669DF6,color:#fff
    style G fill:#8E75B2,color:#fff
    style RESULT fill:#8E75B2,color:#fff
```

### 출력 구조

1. 📊 한눈에 보기
2. ✅ 개선된 항목
3. ⚠️ 악화된 항목
4. 🔁 반복되는 패턴
5. 🎯 지금 봐야 할 것

> 수치 변화는 `과거 → 현재` 형태로 표시하고, 근거가 없는 항목은 생성하지 않습니다.

---

## 6. AI Job 처리 아키텍처

AI 리포트와 비교 리포트는 공통 `AI_JOB_QUEUE`를 사용합니다.

```mermaid
flowchart LR
    REQ["Report / Comparison<br/>요청"]
    Q["AI_JOB_QUEUE"]
    CLAIM["Claim<br/>pending → running"]
    JOB["Cloud Run Job"]
    G["Gemini"]
    DONE["done"]
    ERROR["error"]

    REQ --> Q --> CLAIM --> JOB --> G --> DONE
    JOB -. 실패 .-> ERROR

    style Q fill:#669DF6,color:#fff
    style JOB fill:#5B9BD5,color:#fff
    style G fill:#8E75B2,color:#fff
    style DONE fill:#669DF6,color:#fff
```

| 상태 | 의미 |
|---|---|
| `pending` | 작업 대기 |
| `running` | Worker가 작업 처리 중 |
| `done` | 결과 저장 완료 |
| `error` | 처리 실패 |

- 모델: `gemini-2.5-flash` (Vertex AI, `asia-northeast3`)
- 타임아웃: 240초
- 동시성 안전: `worker_id` 기반 claim
- 응답: `## 섹션제목` 기준으로 파싱

---

## 7. 담당자 의견 및 RAG 연결

담당자는 AI가 생성한 각 리포트 섹션에 의견을 추가할 수 있습니다.

```mermaid
flowchart LR
    AI["AI 분석"]
    OP["담당자 의견"]
    SAVE["Report Storage"]
    RAG["RAG Chunk"]
    CMP["Comparison"]

    AI --> SAVE
    OP --> SAVE
    SAVE --> RAG
    SAVE --> CMP

    style AI fill:#8E75B2,color:#fff
    style OP fill:#669DF6,color:#fff
    style RAG fill:#412991,color:#fff
    style CMP fill:#8E75B2,color:#fff
```

담당자 의견은:
- RAG Chunk에 `[담당자 의견]` 형태로 포함
- 비교 리포트에는 `[당시 담당자 의견]`으로 제공
- 과거 리포트의 맥락을 이해하는 근거로 활용

---

## 8. 벡터 인덱스 전략

현재 데이터 규모에서는 인덱스 없이 `VECTOR_SEARCH`를 사용합니다.

```mermaid
flowchart LR
    DATA["AI_REPORT_CHUNKS"]
    BF["현재<br/>Brute Force"]
    IVF["향후<br/>IVF Vector Index"]

    DATA --> BF
    DATA -. 데이터 증가 .-> IVF

    style DATA fill:#669DF6,color:#fff
    style BF fill:#412991,color:#fff
    style IVF fill:#8E75B2,color:#fff
```

- **현재**: 소규모 데이터 → Brute Force
- **향후**: 데이터 누적 → IVF 인덱스 생성
- **폴백**: Embedding 실패 → `LIKE` 키워드 검색

---

## 9. 주요 설계 결정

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

### 왜 Chunk 단위 저장?

리포트 전체를 하나의 벡터로 저장하지 않고,
**섹션 + 데이터 요약 단위**로 나누어 저장합니다.

→ 질문과 관련된 내용만 검색할 수 있어 검색 정밀도를 높일 수 있습니다.

---

## 10. Prompt Engineering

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

## 11. 운영 모니터링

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
