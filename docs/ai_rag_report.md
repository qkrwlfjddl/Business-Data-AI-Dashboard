# AI / RAG 구현 및 비교 리포트

> 전체 시스템 아키텍처는 [`architecture.md`](./architecture.md)에서 확인할 수 있습니다.  
> 이 문서는 그중 **AI / RAG 기능을 실제로 어떻게 구현했는지**를 중심으로 정리합니다.

---


# 03. AI 리포트

## 요약

1. **조건 적용** — 프리셋을 불러오거나 각 탭에서 조건을 정한다
2. **생성** — 체크한 탭 데이터를 요약해 Gemini가 섹션별 분석 글을 쓴다
3. **보관** — 분석 글과 데이터 요약이 **조각(chunk) + 벡터**로 함께 저장된다
4. **불러오기** — 보관한 **분석 글과 의견**을 다시 본다 (데이터는 다시 안 불러옴)
5. **비교** — 지금 리포트와 과거 리포트(최대 3개)의 **분석 글**을 Gemini가 비교한다
6. **챗봇** — 보관된 모든 조각(분석 + 데이터 요약)에서 질문과 관련된 8개를 찾아 답한다

```mermaid
flowchart LR
  P[프리셋·조건] --> G[생성]
  G -- 보관 --> R[(AI_REPORTS<br/>분석 글·의견)]
  G -- 보관 --> K[(AI_REPORT_CHUNKS<br/>분석+데이터 요약<br/>+ 벡터)]
  G -- 보관 --> D[(AI_REPORT_DATA<br/>원본 표)]
  R --> L[불러오기]
  R --> M[비교]
  K --> B[챗봇]
```

- 불러오기·비교는 **이름·기간으로 찾는 일반 SQL**입니다. 벡터는 **챗봇만** 씁니다.
- Gemini 호출은 전부 별도 서비스 `dash-ai-svc`(Cloud Run)를 거칩니다.

---

## 하위탭 4개

| 탭 | 하는 일 | 읽는 테이블 | 쓰는 테이블 |
|---|---|---|---|
| 📋 현재 조건 AI 생성 | 생성 → 보관 → 과거와 비교 → 비교 결과 보관 | `AI_REPORTS` (비교할 과거 리포트) | `AI_REPORTS`, `AI_REPORT_CHUNKS`, `AI_REPORT_DATA` |
| 📂 기존 리포트 불러오기 | 보관 리포트 다시 보기, TXT 내려받기 | `AI_REPORTS` (`report_scope = 'full'`) | — |
| 📈 비교 리포트 불러오기 | 보관한 비교 결과 다시 보기 | `AI_REPORTS` (`report_scope = 'comparison'`) | — |
| 🤖 AI 챗봇 | 질문 → 보관 자료에서 찾아 답변 | `AI_REPORT_CHUNKS` | — |

---

## 1. 조건 적용

- 사이드바 **프리셋 불러오기** → `CONDITION_PRESETS`에 저장된 조건이 각 탭 조건으로 복원됩니다.
- 또는 각 탭에서 직접 조건을 정합니다.
- AI 탭에 와 있어도 다른 탭 조건이 지워지지 않도록 앱이 따로 복사해 둡니다 (`_cond_mirror`). 생성할 때 그 값을 읽습니다.

프리셋은 **조건만** 저장합니다. 분석 결과나 벡터는 들어 있지 않습니다.

## 2. 생성

```
사이드바 "📋 분석 대상 선택"에서 탭 체크
  → 체크한 탭마다 그 조건으로 데이터 조회 → 요약 글
  → 프롬프트 (prompts/report_prompt.py)
  → dash-ai-svc → Gemini
  → 섹션별 분석 글
```

생성 결과는 **화면(세션)에만** 있습니다. 섹션마다 담당자 의견을 적고 **보관**해야 테이블에 남습니다.

## 3. 보관

보관 이름을 넣고 보관을 누르면 테이블 3개에 동시에 씁니다.
키는 **사업부 + 기간(기준일의 `YYYY-MM`) + 보관 이름**이고, 같은 키로 다시 보관하면 덮어씁니다.

### 3-1. 분석 결과: AI_REPORTS — 분석 글

섹션 1개가 1행입니다. 내용이 없는 섹션은 건너뜁니다.

| 컬럼 | 예시 |
|---|---|
| `report_id` | `3310_2026-12_월간점검_sales_trend` |
| `bsark` · `period` · `report_name` | `3310` · `2026-12` · `월간점검` |
| `section_title` | `📈 매출 추이 분석` |
| `ai_content` | AI가 쓴 분석 글 |
| `opinion` | 담당자 의견 |
| `filters_json` | 보관 당시 매출 조건 |
| `report_scope` | `full` (비교 결과는 `comparison`) |

### 3-2. DB저장: AI_REPORT_CHUNKS — 챗봇용 조각 + 벡터

한 리포트가 여러 조각으로 나뉘어 저장됩니다.

| 조각 종류 | 내용 예시 |
|---|---|
| 분석 조각 (섹션마다 1개) | `[자격증 · 2026-12 · 월간점검] 📈 매출 추이 분석` + 분석 글 + `[담당자 의견] …` |
| 데이터 조각 (탭마다 1개) | `[자격증 · 2026-12 · 월간점검] 월별 매출 데이터` + 프롬프트에 넣었던 요약 글 |

각 조각에는 **벡터**(`embedding`)가 붙습니다. 글의 의미를 숫자 768개로 바꾼 것이라, 뜻이 비슷한 글끼리는 숫자도 가깝습니다. 그래서 질문과 단어가 달라도 관련 조각을 찾을 수 있습니다. 벡터는 Vertex AI `text-multilingual-embedding-002`로 만들고, 실패하면 빈 값으로 저장됩니다.

### 3-3. DB저장: AI_REPORT_DATA — 원본 표

생성에 쓴 매출 표(월별·일별·카테고리별)를 JSON으로 저장합니다 (표당 최대 2,000행). **기록용**이며 지금 화면에서 다시 읽는 곳은 없습니다.

## 4. 결과 불러오기

```
📂 탭 → 보관 목록 ("2026-12 · 월간점검")
      → 하나 고르면 AI_REPORTS 에서 그 리포트의 섹션들을 읽음
      → 섹션 카드 + 담당자 의견 표시, TXT 내려받기
```

분석 글과 의견만 나옵니다. 당시 데이터 표는 나오지 않습니다.

## 5. 비교 리포트 분석
비교하고 싶은 리포트를 서로 분석합니다.

```
보관 리포트 최대 3개 선택 → 🔄 비교 분석
  → 지금 리포트 + 고른 과거 리포트(당시 의견 포함)
  → Gemini → 5칸 결과
       📊 한눈에 보기 · ✅ 개선 · ⚠️ 악화 · 🔁 패턴 · 🎯 지금 봐야 할 것
  → 보관하면 AI_REPORTS 에 1행 (report_scope = 'comparison')
  → 📈 비교 리포트 불러오기 탭에서 다시 봄
```

비교 대상은 **분석 글**입니다. 데이터끼리 직접 비교하지 않습니다.

## 6. 챗봇 (RAG)

RAG는 질문과 관련된 보관 자료를 먼저 **찾고**, 찾은 것만 근거로 AI가 **답하게** 하는 방식입니다.

```
질문 "7월 환급반 검색 트렌드와 매출을 비교해줘"
  ① 질문을 벡터로 바꿈
  ② AI_REPORT_CHUNKS 에서 벡터가 가장 가까운 조각 8개를 찾음
       (BigQuery VECTOR_SEARCH, 같은 사업부만)
  ③ 조각 8개 + 질문 → Gemini
       "근거에 없는 건 '보관된 자료에 없음'이라고 답하라"
  ④ 답변 + 근거 번호 [1][2] + 근거 조각 표시
```

- 여러 기간·여러 리포트의 조각이 섞여서 찾아지므로 **기간끼리 비교하는 질문**이 가능합니다.
- 분석 조각과 데이터 조각이 같이 검색되므로 **수치를 근거로** 답합니다.
- 다른 담당자가 보관한 리포트도 같은 사업부면 검색됩니다. "전체 사업군 검색"을 체크하면 사업부 제한이 풀립니다.
- 보관하지 않은 리포트는 검색되지 않습니다.
- 벡터를 못 만들면 질문 문장을 그대로 키워드 검색(`LIKE`)합니다.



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
