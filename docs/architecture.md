# Architecture

## 1. System Overview

여러 업무 시스템에 분산되어 있던 데이터를 BigQuery로 통합한 뒤,
통합 데이터를 기반으로 성과 분석, AI 리포트 생성, 과거 리포트 비교,
RAG 기반 검색까지 연결한 업무용 데이터 분석 플랫폼입니다.

```mermaid
flowchart TB
    SRC["SAP / GA4 / Web / Content"]
    ETL["Airflow / DAGs"]
    BQ[("BigQuery<br/>통합 데이터")]
    DASH["Dashboard"]
    AI["AI Analysis"]
    REPORT["AI Report"]
    CMP["Comparison"]
    RAG["RAG"]
    SEARCH["Natural Search"]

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

---

## 2. Data Integration Layer

👉 [HANA-BQ-ApacheAirflow](https://github.com/qkrwlfjddl/HANA-BQ-ApacheAirflow)

이 파이프라인은 본 대시보드의 **Data Integration Layer** 역할을 합니다.

```mermaid
flowchart LR
    S["Source Data<br/>SAP HANA"] --> A["Airflow / DAG"]
    A --> R["Cloud Run Job"]
    R --> B[("BigQuery")]

    style B fill:#669DF6,color:#fff
    style A fill:#017CEE,color:#fff
    style R fill:#4285F4,color:#fff
```

> | 레포지토리 | 역할 |
> |---|---|
> | **HANA-BQ-ApacheAirflow** | 데이터를 통합하는 계층 |
> | **Business-Data-AI-Dashboard** | 통합된 데이터를 분석하고 AI로 활용하는 계층 |

---

## 3. Integrated Analytics Layer

BigQuery에는 대시보드와 AI 분석에서 사용할 수 있도록 여러 데이터 소스를 분석 목적에 맞게 집계한 데이터가 저장됩니다.

```mermaid
flowchart LR
    BQ[("BigQuery")] --> M1["매출"]
    BQ --> M2["상품"]
    BQ --> M3["이벤트"]
    BQ --> M4["GA 성과"]
    BQ --> M5["교재"]
    BQ --> M6["검색 트렌드"]
    BQ --> M7["환불 / 환급"]
    BQ --> M8["상품 매핑"]

    style BQ fill:#669DF6,color:#fff
```

---

## 4. Dashboard Layer

Streamlit 기반 대시보드에서 통합된 BigQuery 데이터를 조회합니다.

| 분석 영역 | 주요 기능 |
|---|---|
| 📈 **매출** | 연간 / 주간 / 일간 분석, KPI 달성률, 전년 대비 증감률 |
| 📦 **상품** | 상품별 Drill-down, 상품 매핑 비교 |
| 🎯 **이벤트** | 무료 → 유료 전환 분석 |
| 📊 **GA 성과** | 소스 · 매체별 마케팅 성과 |
| 📚 **교재** | 서점별 교재 순위 |
| 🔍 **검색 트렌드** | 네이버 검색 트렌드 |
| 🧩 **커스텀 분석** | 자연어로 원하는 표·차트 생성 (AI가 행/열/값/조건 자동 구성) |

---

## 5. AI Analysis Layer

대시보드에서 조회된 데이터 중 **선택된 분석 영역만** AI 컨텍스트로 구성합니다.

```mermaid
flowchart LR
    D["Dashboard Data"] --> S["Selected<br/>Analysis Areas"]
    S --> SUM["Data Summary"]
    SUM --> P["AI Prompt"]
    P --> G["Gemini"]
    G --> RP["Structured<br/>AI Report"]

    style G fill:#8E75B2,color:#fff
    style RP fill:#8E75B2,color:#fff
```

> 선택된 분석 영역에 해당하는 데이터만 프롬프트에 포함하여 토큰 효율과 분석 정확도를 높였습니다.

AI 처리는 Streamlit 세션을 블로킹하지 않도록 **비동기 방식**으로 동작합니다.

```mermaid
sequenceDiagram
    participant U as 사용자
    participant D as 대시보드 (Streamlit)
    participant Q as AI_JOB_QUEUE
    participant J as dash-ai (Cloud Run Job)
    participant G as Vertex AI (Gemini)

    U->>D: "AI 분석 생성" 클릭
    D->>D: 탭별 데이터 요약 수집 (병렬)
    D->>Q: 작업 등록 (status=pending)
    D->>J: Cloud Run Job 트리거
    J->>Q: 작업 claim (status=running)
    J->>G: 프롬프트 전송
    G-->>J: 섹션별 분석 응답
    J->>Q: 결과 저장 (status=done)
    D->>Q: 2초 간격 폴링
    Q-->>D: 완료된 리포트 반환
```

---

## 6. Report Storage Layer

리포트를 목적에 따라 3계층으로 나누어 저장합니다.

```mermaid
flowchart TB
    RP["AI Report"] --> L1["AI_REPORTS<br/>섹션 · AI 내용 · 담당자 의견"]
    RP --> L2["AI_REPORT_CHUNKS<br/>Chunk + Embedding (RAG 검색용)"]
    RP --> L3["AI_REPORT_DATA<br/>원본 데이터 Snapshot"]

    style L1 fill:#E8F0FE,color:#1A3A7A
    style L2 fill:#412991,color:#fff
    style L3 fill:#E8F0FE,color:#1A3A7A
```

| Layer | Purpose |
|---|---|
| `AI_REPORTS` | 리포트 섹션, AI 내용, 담당자 의견, 저장 메타데이터 |
| `AI_REPORT_CHUNKS` | RAG 검색용 Chunk + Embedding (768차원) |
| `AI_REPORT_DATA` | 분석 당시 사용한 원본 데이터 Snapshot |

---

## 7. Report Lifecycle

**분석 → 검토 → 저장 → 비교 → 검색 → 재활용**으로 이어지는 순환 구조입니다.

```mermaid
flowchart LR
    A["1. 데이터 조회"] --> B["2. AI 리포트 생성"]
    B --> C["3. 담당자 검토·의견"]
    C --> D["4. 리포트 저장"]
    D --> E["5. RAG Corpus 생성"]
    E --> F["6. 과거 리포트 비교"]
    F --> G["7. 자연어 검색·재활용"]
    G -.-> A

    style B fill:#8E75B2,color:#fff
    style E fill:#412991,color:#fff
    style G fill:#412991,color:#fff
```

---

## 8. Report Comparison

현재 리포트와 과거에 저장된 리포트를 함께 AI에 전달하여 시간에 따른 변화와 반복 패턴을 분석합니다.

```mermaid
flowchart LR
    CUR["Current Report"] --> G["Gemini"]
    PAST["Past Reports"] --> G
    OP["Previous Opinions"] --> G
    G --> CR["Comparison Report"]

    style G fill:#8E75B2,color:#fff
    style CR fill:#8E75B2,color:#fff
```

**비교 항목**

- ✅ 개선된 항목
- ⚠️ 악화된 항목
- 🔁 반복되는 패턴
- 🎯 지금 확인해야 할 사항
- 💬 과거 담당자의 의견

---

## 9. RAG Layer

저장된 리포트와 분석 근거를 검색 가능한 단위로 구성합니다.

```mermaid
flowchart TB
    SRC["AI Report / Data Summary"] --> CHUNK["Text Chunk"]
    CHUNK --> EMB["Embedding<br/>(768차원)"]
    EMB --> STORE[("AI_REPORT_CHUNKS")]
    STORE --> VS["BigQuery VECTOR_SEARCH"]
    VS --> REL["Relevant Chunks"]
    REL --> G["Gemini"]
    G --> ANS["Grounded Answer"]

    style STORE fill:#669DF6,color:#fff
    style VS fill:#412991,color:#fff
    style G fill:#8E75B2,color:#fff
    style ANS fill:#412991,color:#fff
```

> 별도의 Vector Database 없이 BigQuery의 `VECTOR_SEARCH`를 활용해 인프라를 단순화했습니다.
> 임베딩 생성에 실패하면 키워드 기반 `LIKE` 검색으로 자동 폴백합니다.

---

## 10. Tech Stack

| 구분 | 기술 |
|---|---|
| **언어** | Python, SQL |
| **대시보드** | Streamlit, Plotly, pandas |
| **데이터** | BigQuery, SAP, Google Analytics 4 |
| **ETL / 배포** | Cloud Run (Service · Job), Docker, Cloud Build |
| **AI** | Vertex AI (Gemini 2.5 Flash), Text Embedding 002, RAG (`VECTOR_SEARCH`) |
| **인증** | Google OAuth 2.0 + 사업군별 접근 제어 |
