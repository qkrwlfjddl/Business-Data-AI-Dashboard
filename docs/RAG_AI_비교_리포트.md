# Architecture

## 1. System Overview

여러 업무 시스템에 분산되어 있던 데이터를 BigQuery로 통합한 뒤,
**Dashboard → AI Report → Comparison → RAG Search**로 연결되는
업무용 데이터 분석 플랫폼입니다.

```mermaid
flowchart LR
    SRC["SAP / GA4<br/>Web / Content"]
    ETL["Airflow<br/>DAGs"]
    BQ[("BigQuery<br/>Integrated Data")]
    
    DASH["Dashboard<br/>Streamlit"]
    AI["AI Analysis<br/>Gemini"]
    REPORT["AI Report"]
    CMP["Comparison<br/>Past Reports"]
    RAG["RAG<br/>Embedding + Search"]
    SEARCH["Natural Language<br/>Search"]

    SRC --> ETL --> BQ

    BQ --> DASH
    BQ --> AI
    AI --> REPORT

    REPORT --> CMP
    REPORT --> RAG
    RAG --> SEARCH

    style BQ fill:#669DF6,color:#fff
    style AI fill:#8E75B2,color:#fff
    style REPORT fill:#8E75B2,color:#fff
    style RAG fill:#412991,color:#fff
    style SEARCH fill:#412991,color:#fff
```

> **Data Integration → Analytics → AI Analysis → Report → Comparison / RAG**로 이어지는 구조입니다.

---

## 2. Data Integration Layer

데이터 통합은 별도 파이프라인이 담당합니다 → [HANA-BQ-ApacheAirflow](https://github.com/qkrwlfjddl/HANA-BQ-ApacheAirflow)

```mermaid
flowchart LR
    S["SAP HANA"]
    A["Airflow<br/>DAG"]
    R["Cloud Run Job"]
    B[("BigQuery")]

    S --> A --> R --> B

    style S fill:#5B9BD5,color:#fff
    style A fill:#5B9BD5,color:#fff
    style R fill:#5B9BD5,color:#fff
    style B fill:#669DF6,color:#fff
```

| 레포지토리                          | 역할                     |
| ------------------------------ | ---------------------- |
| **HANA-BQ-ApacheAirflow**      | 데이터를 통합하는 계층           |
| **Business-Data-AI-Dashboard** | 통합 데이터를 분석·AI로 활용하는 계층 |

---

## 3. Integrated Analytics Layer

BigQuery에는 대시보드·AI 분석용으로 집계된 데이터가 분석 영역별로 저장됩니다.

```mermaid
flowchart TB
    BQ[("BigQuery")]

    BQ --> SALES["매출"]
    BQ --> PRODUCT["상품"]
    BQ --> EVENT["이벤트"]
    BQ --> GA["GA 성과"]
    BQ --> BOOK["교재"]
    BQ --> TREND["검색 트렌드"]
    BQ --> REFUND["환불 / 환급"]
    BQ --> MAPPING["상품 매핑"]

    style BQ fill:#669DF6,color:#fff
```

`매출` · `상품` · `이벤트` · `GA 성과` · `교재` · `검색 트렌드` · `환불/환급` · `상품 매핑`

---

## 4. Dashboard Layer

Streamlit 기반 대시보드에서 통합된 BigQuery 데이터를 조회합니다.

```mermaid
flowchart LR
    BQ[("BigQuery")] --> DASH["Streamlit Dashboard"]

    DASH --> SALES["매출"]
    DASH --> PRODUCT["상품"]
    DASH --> EVENT["이벤트"]
    DASH --> GA["GA 성과"]
    DASH --> BOOK["교재"]
    DASH --> TREND["검색 트렌드"]
    DASH --> CUSTOM["커스텀 분석"]

    style BQ fill:#669DF6,color:#fff
    style DASH fill:#5B9BD5,color:#fff
```

| 분석 영역     | 주요 기능                             |
| --------- | --------------------------------- |
| 📈 매출     | 연간/주간/일간 분석, KPI 달성률, 전년 대비 증감률   |
| 📦 상품     | 상품별 Drill-down, 상품 매핑 비교          |
| 🎯 이벤트    | 무료 → 유료 전환 분석                     |
| 📊 GA 성과  | 소스·매체별 마케팅 성과                     |
| 📚 교재     | 서점별 교재 순위                         |
| 🔍 검색 트렌드 | 네이버 검색 트렌드                        |
| 🧩 커스텀 분석 | 자연어로 표·차트 생성 (AI가 행/열/값/조건 자동 구성) |

---

## 5. AI Analysis Layer

선택된 분석 영역만 AI 컨텍스트로 구성하며,
Streamlit 세션을 블로킹하지 않도록 **비동기**로 처리합니다.

```mermaid
sequenceDiagram
    participant D as Dashboard
    participant Q as AI_JOB_QUEUE
    participant J as Cloud Run Job
    participant G as Gemini

    D->>Q: 작업 등록<br/>(pending)
    D->>J: Job 트리거
    J->>Q: 작업 claim<br/>(running)
    J->>G: 선택 데이터 + Prompt
    G-->>J: 섹션별 분석 결과
    J->>Q: 결과 저장<br/>(done)
    D->>Q: 2초 폴링
    Q-->>D: 결과 반환
```

### AI Report 생성 구조

```mermaid
flowchart LR
    DATA["Dashboard Data"]
    CONTEXT["AI Context<br/>선택 영역만 구성"]
    PROMPT["Prompt<br/>include_flags"]
    JOB["AI_JOB_QUEUE"]
    RUN["Cloud Run Job"]
    GEMINI["Gemini 2.5 Flash"]
    REPORT["AI Report"]

    DATA --> CONTEXT --> PROMPT --> JOB --> RUN --> GEMINI --> REPORT

    style CONTEXT fill:#8E75B2,color:#fff
    style JOB fill:#669DF6,color:#fff
    style RUN fill:#5B9BD5,color:#fff
    style GEMINI fill:#8E75B2,color:#fff
    style REPORT fill:#8E75B2,color:#fff
```

> 선택된 영역 데이터만 프롬프트에 포함하여 토큰 효율과 정확도를 높였습니다.

---

## 6. Report Storage Layer

리포트를 목적에 따라 3계층으로 저장합니다.

```mermaid
flowchart TB
    REPORT["AI Report"]

    REPORT --> R1["AI_REPORTS<br/>사람이 읽는 단위"]
    REPORT --> R2["AI_REPORT_CHUNKS<br/>RAG 검색 단위"]
    REPORT --> R3["AI_REPORT_DATA<br/>분석 데이터 Snapshot"]

    R1 --> P1["리포트 섹션<br/>AI 내용 · 담당자 의견"]
    R2 --> P2["Chunk + Embedding<br/>768차원"]
    R3 --> P3["원본 집계 데이터<br/>data_json / gcs_uri"]

    style REPORT fill:#8E75B2,color:#fff
    style R1 fill:#669DF6,color:#fff
    style R2 fill:#412991,color:#fff
    style R3 fill:#669DF6,color:#fff
```

| Layer              | Purpose                           |
| ------------------ | --------------------------------- |
| `AI_REPORTS`       | 리포트 섹션 · AI 내용 · 담당자 의견 · 메타데이터   |
| `AI_REPORT_CHUNKS` | RAG 검색용 Chunk + Embedding (768차원) |
| `AI_REPORT_DATA`   | 분석 당시 사용한 원본 데이터 Snapshot         |

---

## 7. Report Lifecycle

**분석 → 검토 → 저장 → 비교 → 검색 → 재활용**으로 이어지는 순환 구조입니다.

```mermaid
flowchart LR
    A["조회"] --> B["AI 리포트"]
    B --> C["검토 · 의견"]
    C --> D["저장"]

    D --> E["RAG Corpus"]
    D --> F["과거 리포트"]

    F --> G["비교 분석"]
    E --> H["자연어 검색"]

    G --> B
    H --> A

    style B fill:#8E75B2,color:#fff
    style E fill:#412991,color:#fff
    style G fill:#8E75B2,color:#fff
    style H fill:#412991,color:#fff
```

---

## 8. Report Comparison

현재 리포트와 과거 리포트를 함께 AI에 전달하여 변화·반복 패턴을 분석합니다.

```mermaid
flowchart LR
    CURRENT["현재 리포트"]
    PAST["과거 리포트"]

    CURRENT --> INPUT["Comparison Context"]
    PAST --> INPUT

    INPUT --> GEMINI["Gemini<br/>Comparison Analysis"]
    GEMINI --> RESULT["비교 리포트"]

    RESULT --> IMPROVE["✅ 개선"]
    RESULT --> WORSE["⚠️ 악화"]
    RESULT --> PATTERN["🔁 반복 패턴"]
    RESULT --> ACTION["🎯 확인 필요"]

    style INPUT fill:#669DF6,color:#fff
    style GEMINI fill:#8E75B2,color:#fff
    style RESULT fill:#8E75B2,color:#fff
```

비교 항목: ✅ 개선 · ⚠️ 악화 · 🔁 반복 패턴 · 🎯 확인 필요 · 💬 과거 담당자 의견

---

## 9. RAG Layer

저장된 리포트를 검색 가능한 단위로 구성하고,
자연어 질문에 **근거 기반**으로 답합니다.

```mermaid
flowchart LR
    REPORT["Report<br/>Summary"]
    CHUNK["AI_REPORT_CHUNKS"]
    EMB["Embedding<br/>768 dim"]
    SEARCH["BigQuery<br/>VECTOR_SEARCH"]
    GEMINI["Gemini"]
    ANSWER["Grounded<br/>Answer"]

    REPORT --> CHUNK --> EMB --> SEARCH --> GEMINI --> ANSWER

    style CHUNK fill:#669DF6,color:#fff
    style EMB fill:#8E75B2,color:#fff
    style SEARCH fill:#412991,color:#fff
    style GEMINI fill:#8E75B2,color:#fff
    style ANSWER fill:#412991,color:#fff
```

### RAG 검색 흐름

```mermaid
sequenceDiagram
    participant U as User
    participant E as Embedding
    participant B as BigQuery
    participant G as Gemini

    U->>E: 자연어 질문
    E-->>B: Query Embedding
    B->>B: VECTOR_SEARCH<br/>COSINE / Top-K
    B-->>G: 관련 Chunk + Metadata
    G-->>U: 근거 기반 답변<br/>[1] [2] 인용
```

> 별도 Vector DB 없이 BigQuery `VECTOR_SEARCH`로 인프라를 단순화했습니다.
> 임베딩 실패 시 키워드 `LIKE` 검색으로 자동 폴백합니다.

---

## 10. Tech Stack

| 구분           | 기술                                                                      |
| ------------ | ----------------------------------------------------------------------- |
| **언어**       | Python, SQL                                                             |
| **대시보드**     | Streamlit, Plotly, pandas                                               |
| **데이터**      | BigQuery, SAP, Google Analytics 4                                       |
| **ETL / 배포** | Cloud Run (Service · Job), Docker, Cloud Build                          |
| **AI**       | Vertex AI (Gemini 2.5 Flash), Text Embedding 002, RAG (`VECTOR_SEARCH`) |
| **인증**       | Google OAuth 2.0 + 사업군별 접근 제어                                           |
