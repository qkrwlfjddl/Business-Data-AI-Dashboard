# 전체 시스템 구조 및 데이터 파이프라인

## 1. 시스템 아키텍처 개요

- **Project**: `ga4-bigquery-431807`
- **Region**: `asia-northeast3` (Seoul)

```mermaid
flowchart LR
    subgraph GCP["Google Cloud Platform"]
        APP["Cloud Run Service<br/>sales-dashboard<br/>(Streamlit)"]
        JOBS["Cloud Run Jobs<br/>dash-sales · dash-ga4 · dash-ai"]
        BQ[("BigQuery<br/>DASHBOARD · HANABQ · GA4 exports")]
        AI["Vertex AI<br/>Gemini 2.5 Flash<br/>Embedding 002"]
        AR["Artifact Registry<br/>Docker Images"]
    end

    APP --> BQ
    JOBS --> BQ
    APP --> AI
    JOBS --> AI
    AR -.배포.-> APP
    AR -.배포.-> JOBS

    style BQ fill:#669DF6,color:#fff
    style AI fill:#8E75B2,color:#fff
```

---

## 2. 컴포넌트 구성

| 컴포넌트 | 유형 | 디렉토리 | 역할 |
|---|---|---|---|
| **sales-dashboard** | Cloud Run Service | `/` | Streamlit 대시보드 UI |
| **dash-sales** | Cloud Run Job | `/dash_sales/` | 매출(9001) ETL |
| **dash-ga4** | Cloud Run Job | `/dash_ga4/` | GA4 트래픽/성과 ETL |
| **dash-ai** | Cloud Run Job | `/dash_ai/` | AI 리포트 생성 (Gemini) |

### 배포

```mermaid
flowchart LR
    CMD["deploy.ps1 -Target<br/>app | ga | sales | ai | all"] --> BUILD["Docker 빌드"]
    BUILD --> APP["Cloud Run Service 배포"]
    BUILD --> JOB["Cloud Run Job 갱신<br/>(+ 선택적 실행)"]
```

- 이미지 레지스트리: `asia-northeast3-docker.pkg.dev/ga4-bigquery-431807/sales-dashboard/`
- 서비스 URL: `https://sales-dashboard-xxxxx.asia-northeast3.run.app`

---

## 3. 데이터 파이프라인

### 3.1 매출 파이프라인 (dash_sales)

```mermaid
flowchart LR
    SRC[("HANABQ.ZTIF9001<br/>SAP 원본")] --> ETL["run_sales_etl.py<br/>CREATE OR REPLACE"]
    ETL --> OUT[("SALES_DAILY<br/>파티션: dt · 클러스터: bsark")]

    style SRC fill:#E8F0FE,color:#1A3A7A
    style OUT fill:#669DF6,color:#fff
```

**핵심 변환 로직**

1. **BSARK 리매핑** — `3060+주택관리사 → 3210`, `3060+경매 → 30601`, `3140~3143+주택관리사 → 3220`
2. **Grain 집계** — `bsark × dt × special × suite × level1~4 × product_category × lid`
3. **금액 컬럼** — `amt_pay`(결제), `amt_refund`(환불, 음수), `amt_return`(환급, 음수), `amt_point`, `amt_discount`

**실매출(순매출) 공식**

```sql
SALES_NET = amt_pay + amt_refund + amt_return
```

> 원본 9001은 환불/환급을 **음수**로 저장하므로, 더하기(+)가 실질적 차감이다.
> 포인트/할인은 결제금액에 이미 반영되어 있어 중복 차감하지 않는다.

**갱신 전략** — 매 실행 시 전체 재집계(`CREATE OR REPLACE TABLE`). 원본이 매일 2일치 교체 + 10일 주기 전체 갱신되므로 증분 방식이 부적합.

---

### 3.2 GA4 파이프라인 (dash_ga4)

```mermaid
flowchart LR
    SRC[("GA4 exports<br/>events_* (사업군별)")] --> ETL["run_ga_etl.py<br/>멱등 delete-then-insert"]
    ETL --> OUT[("GA4_DAY_*<br/>TRAFFIC · PERFORM · PAGES<br/>OVERVIEW · EVENT_VISITORS")]

    style SRC fill:#E8F0FE,color:#1A3A7A
    style OUT fill:#669DF6,color:#fff
```

| 요약 테이블 | 내용 |
|---|---|
| `GA4_DAY_TRAFFIC` | 방문자 / 세션 / PV |
| `GA4_DAY_PERFORM` | 소스 · 매체별 성과 |
| `GA4_DAY_PAGES` | 페이지별 조회수 |
| `GA4_DAY_OVERVIEW` | 일별 개요 |
| `GA4_EVENT_VISITORS` | 이벤트 방문자 |

**사업군 매핑** — `DASHBOARD.GA_SOURCES` 테이블에서 관리 (BQ INSERT 1줄로 신규 추가)

```sql
INSERT INTO `DASHBOARD.GA_SOURCES` (bsark, dataset)
VALUES ('XXXX', 'analytics_XXXXXXXXX');
```

**갱신 전략** — 기본 최근 3일치. `--start/--end`로 백필, `--visitors-only`로 이벤트 방문자만 갱신.

---

### 3.3 AI 리포트 파이프라인 (dash_ai)

```mermaid
sequenceDiagram
    participant D as Dashboard (app.py)
    participant Q as AI_JOB_QUEUE
    participant J as dash-ai (Job)
    participant G as Gemini 2.5 Flash

    D->>D: 탭 데이터 수집 + 프롬프트 조립
    D->>Q: pending 작업 INSERT
    D->>J: Cloud Run Job 트리거
    J->>Q: 작업 claim (원자적, running)
    J->>G: 프롬프트 전송 (timeout 240s)
    G-->>J: 섹션별 분석 응답
    J->>Q: result 저장 (done / error)
    D->>Q: 2초 폴링 → 결과 반환
```

---

## 4. 설정 테이블 (코드 변경 없이 관리)

| 테이블 | 용도 | 추가 방법 |
|---|---|---|
| `BSARK_CONFIG` | 사업군 정의/표시명/정렬/합산 | BQ INSERT |
| `GA_SOURCES` | GA4 데이터셋 ↔ 사업군 매핑 | BQ INSERT |
| `AUTH_USERS` | 사용자 권한 (이메일/사업군/역할) | 관리자 화면 |
| `KPI_MONTHLY` | 월별 KPI 목표 | 대시보드 업로드 |
| `KPI_RATE` | 연간 성장률 목표 | BQ INSERT |

### BSARK_CONFIG 스키마

```sql
bsark            STRING   -- 사업군 코드 또는 가상 합산 ID
label            STRING   -- UI 표시명
group_name       STRING   -- 대분류 (사이드바 1단계)
sort_order       INT64    -- 정렬 순서
has_textbook     BOOL     -- 교재(SUITE=10) 해당 여부
combined_members STRING   -- 합산 대상 코드 (콤마구분, 일반은 NULL)
ga_bsark         STRING   -- GA 조회 시 대체 코드 (NULL이면 자기 자신)
```

**3가지 표현 방식**

| 방식 | 구성 | 예시 |
|---|---|---|
| 개별 | group_name 안에 행 1개 | 자격증 |
| 대주제(합산 X) | group_name 안에 여러 행 | 전문자격증 → 중개사/주택사 |
| 대주제(합산 O) | 여러 행 + combined_members 합산 행 | 경영 → 합산/인강/학원 |

---

## 5. 캐싱 전략

| TTL | 대상 | 이유 |
|---|---|---|
| 120초 | AI 리포트 목록 | 저장 직후 즉시 반영 |
| 300초 | 권한/사용자, KPI, 프리셋 | 사용자가 수시로 변경 |
| 600초 | 매출 일별, 환불, 교재, 이벤트, GA 트래픽, 스키마 | 적절한 신선도 |
| 1800초 | 상품/LEVEL 옵션, GA 성과, 네이버 트렌드 | 느리게 변하는 참조 데이터 |
| 3600초 | 주차 캘린더, GA 소스 필터 옵션 | 거의 불변 |

---

## 6. 인증 및 권한 체계

```mermaid
flowchart TB
    OAUTH["Google OAuth 2.0<br/>email 확인"] --> AUTH[("AUTH_USERS 조회")]
    AUTH --> ALL["bsark = all<br/>→ 모든 사업군 (관리자)"]
    AUTH --> GRP["bsark = group_name<br/>→ 그룹 전체 접근"]
    AUTH --> ONE["bsark = 개별코드<br/>→ 코드 + 같은 그룹 확장"]

    style OAUTH fill:#4285F4,color:#fff
```

- OAuth 미설정 시 인증 없이 진행 (로컬 개발용)
- 합산 사업부는 구성 코드를 모두 볼 수 있을 때만 노출
- `role = 'admin'`: 사용자 관리 탭 접근 가능

---

## 7. 디렉토리 구조

```
sales-dashboard/
├── app.py                    # 메인 Streamlit 앱 (모놀리식)
├── deploy.ps1                # 통합 배포 스크립트
├── cloudbuild.yaml           # Cloud Build CI/CD
├── Dockerfile                # 대시보드 서비스 이미지
│
├── dash_sales/               # 매출 ETL Job
│   └── run_sales_etl.py
├── dash_ga4/                 # GA4 ETL Job
│   └── run_ga_etl.py
├── dash_ai/                  # AI 리포트 Job
│   ├── run_ai_job.py
│   └── server.py             # HTTP 서비스 모드
│
├── prompts/                  # AI 프롬프트 템플릿
│   ├── report_prompt.py      # 종합 리포트
│   └── comparison_prompt.py  # 기간 비교
│
├── sql/                      # 스키마 정의/유틸
│   ├── ai_rag_schema.sql     # RAG 3레이어 테이블
│   ├── ai_job_queue.sql      # AI 작업 큐
│   ├── kpi_rate.sql
│   ├── v_sales_base.sql
│   └── cleanup_presets.sql
│
├── .streamlit/               # 테마 · secrets (gitignored)
└── docs/                     # 문서
```
