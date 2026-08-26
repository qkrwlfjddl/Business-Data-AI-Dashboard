<div align="center">

# Business Data & AI Dashboard

### 통합 성과 분석 · AI 리포트 · RAG 기반 업무용 데이터 플랫폼

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white">
  <img src="https://img.shields.io/badge/SQL-4479A1?style=flat-square&logoColor=white">
  <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white">
  <img src="https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white">
  <img src="https://img.shields.io/badge/Plotly-3F4F75?style=flat-square&logo=plotly&logoColor=white">
  <img src="https://img.shields.io/badge/BigQuery-669DF6?style=flat-square&logo=googlebigquery&logoColor=white">
  <img src="https://img.shields.io/badge/Google%20Analytics%204-E37400?style=flat-square&logo=googleanalytics&logoColor=white">
  <img src="https://img.shields.io/badge/SAP-0FAAFF?style=flat-square&logo=sap&logoColor=white">
  <img src="https://img.shields.io/badge/Cloud%20Run-4285F4?style=flat-square&logo=googlecloud&logoColor=white">
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white">
  <img src="https://img.shields.io/badge/Cloud%20Build-4285F4?style=flat-square&logo=googlecloud&logoColor=white">
  <img src="https://img.shields.io/badge/Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white">
  <img src="https://img.shields.io/badge/Vertex%20AI-4285F4?style=flat-square&logo=googlecloud&logoColor=white">
  <img src="https://img.shields.io/badge/RAG-412991?style=flat-square&logoColor=white">
  <img src="https://img.shields.io/badge/Google%20OAuth%202.0-4285F4?style=flat-square&logo=google&logoColor=white">
</p>


<sub> 🔐 실제 업무 데이터와 소스 코드는 보안상 공개하지 않습니다.
공개 가능한 범위에서 시스템 구조, 데이터 흐름, 분석 로직 및 구현 내용을 정리했습니다.</sub>

</div>

---

온라인 교육 사업에 분산되어 있던 **매출 · 마케팅 · 콘텐츠 데이터를 BigQuery로 통합**하고,
통합 데이터를 기반으로 **성과 분석 → AI 리포트 → 과거 리포트 비교 → RAG 검색**까지 연결한 업무용 데이터 분석 플랫폼입니다.

---

## 🎥 Demo

> 📹 실제 업무 시스템 시연 영상

[![Dashboard Demo](docs/images/screenshot_main.png)](YOUTUBE_URL)

---

## 📌 프로젝트 개요

SAP · GA4 · 네이버 검색 트렌드 등 여러 곳에 흩어진 데이터를 BigQuery로 통합하고,
매출 · GA · 이벤트 · 교재 · 검색 트렌드를 하나의 대시보드에서 분석하는 통합 성과 분석 플랫폼입니다.

단순 시각화를 넘어, 조회한 데이터를 컨텍스트로 구성해 **AI가 성과 리포트를 생성**하고,
과거 리포트와 비교하며, 분석 결과를 임베딩으로 축적해 **자연어로 검색(RAG)**할 수 있습니다.

분산된 데이터를 **통합 → 분석 → AI 해석 → 지식 축적**하는 순환 구조로 설계했습니다.

---

## ⭐ 핵심 성과

- **무중단 확장 구조** — 사업군 · GA 연동 · 사용자 권한을 코드 수정·재배포 없이 BigQuery 테이블 행 추가만으로 확장
- **비동기 AI 처리** — Cloud Run Job + 작업 큐 폴링으로 Streamlit 세션 끊김 없이 최대 10분 AI 리포트 생성
- **RAG 지식 축적** — 리포트를 3계층(원문·청크·원본 스냅샷)으로 저장하고 `VECTOR_SEARCH`로 자연어 검색
- **자연어 커스텀 분석** — 원하는 분석을 문장으로 입력하면 AI가 행/열/값/조건을 자동 구성해 표·차트 생성
- **데이터 정합성** — 환불·환급 음수 저장, 사업군 코드 분리 등 원본 특성을 ETL 단계에서 정규화

---

## 🏗️ Architecture

아키텍처 (전체 데이터 플로우)

```mermaid
flowchart TB
    subgraph SRC["데이터 소스"]
        SAP["SAP<br/>ZTIF9001 · ZTIF9081 · ZTIF9009"]
        GA4["GA4<br/>events_* export"]
        NAVER["네이버 검색 트렌드 API"]
    end

    subgraph ETL["ETL · Cloud Run Jobs"]
        SALES["dash-sales<br/>매출 집계"]
        GAETL["dash-ga4<br/>트래픽·성과 집계"]
    end

    subgraph BQ["BigQuery · DASHBOARD"]
        SUMMARY["요약 테이블<br/>SALES_DAILY · GA4_DAY_*"]
        CONFIG["설정 테이블<br/>BSARK_CONFIG · GA_SOURCES · AUTH_USERS"]
        RAGDB["RAG 저장소<br/>AI_REPORTS · CHUNKS · DATA"]
    end

    subgraph APP["Cloud Run · Streamlit"]
        DASH["대시보드<br/>매출·GA·이벤트·교재·커스텀"]
    end

    subgraph AI["AI · Cloud Run Job + Vertex AI"]
        AIJOB["dash-ai<br/>Gemini 2.5 Flash"]
    end

    SAP --> SALES
    GA4 --> GAETL
    SALES --> SUMMARY
    GAETL --> SUMMARY
    NAVER --> DASH
    SUMMARY --> DASH
    CONFIG --> DASH
    DASH -->|작업 큐| AIJOB
    AIJOB -->|리포트·임베딩| RAGDB
    RAGDB -->|벡터 검색| DASH
```

AI 리포트 파이프라인 (비동기 처리)

```mermaid
sequenceDiagram
    participant U as 사용자
    participant D as 대시보드 (Streamlit)
    participant Q as AI_JOB_QUEUE (BigQuery)
    participant J as dash-ai (Cloud Run Job)
    participant G as Vertex AI (Gemini)
    participant R as RAG 저장소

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
    U->>D: 리포트 보관 (선택)
    D->>R: 청크 임베딩 + 원본 스냅샷 저장
```

AI 기능 계층

```mermaid
flowchart LR
    DATA["대시보드 데이터"] --> REPORT["AI 리포트 생성<br/>13개 섹션"]
    REPORT --> CMP["기간 비교 분석<br/>과거 vs 현재"]
    REPORT --> SAVE["RAG 코퍼스 보관<br/>임베딩 768차원"]
    SAVE --> SEARCH["자연어 검색<br/>VECTOR_SEARCH"]
    SEARCH --> CHAT["RAG 챗봇<br/>근거 기반 Q&A"]
```

[전체 아키텍처 보기 →](docs/architecture.md)

---



## 구현 결과

| 기능 | 설명 |
|---|---|
| 🔗 **데이터 통합** | SAP · GA4 · 웹 · 콘텐츠 데이터를 BigQuery로 통합 |
| 📊 **통합 성과 분석** | 매출 · GA · 이벤트 · 교재 · 검색 트렌드를 하나의 대시보드에서 분석 |
| 🤖 **AI 분석 리포트** | 조회 데이터를 분석 컨텍스트로 구성하여 AI 성과 분석 리포트 생성 |
| 🔄 **과거 리포트 비교** | 현재 리포트와 저장된 과거 리포트를 AI로 비교 분석 |
| 🧠 **분석 지식 축적** | AI 분석 결과 + 담당자 의견 + 분석 데이터를 구조화하여 저장 |
| 🔍 **RAG 검색** | Chunk + Embedding + `VECTOR_SEARCH` 기반 자연어 검색 |
| 🧩 **AI 커스텀 분석** | 자연어로 원하는 표·차트를 생성 (행/열/값/조건 자동 설정) |
| 🔐 **권한 관리** | Google OAuth + 사업군별 접근 제어 (테이블 기반, 무중단 확장) |

> 분산된 데이터를 **통합 → 분석 → AI 해석 → 지식 축적**하는 순환 구조

---
## 📚 Documentation

[주요 기능과 화면 보기 →](docs/features.md)  
대시보드에서 제공하는 매출·이벤트·GA·AI 리포트·비교·RAG 기능을 정리했습니다.

[전체 아키텍처 보기 →](docs/architecture.md)  
데이터 통합부터 Dashboard, AI Analysis, Report Storage, Comparison, RAG까지 전체 시스템 흐름을 확인할 수 있습니다.

[AI / RAG 구현 보기 →](docs/ai-rag.md)  
선택적 AI 컨텍스트 구성, 리포트 저장, RAG Corpus, Vector Search, 과거 리포트 비교 구조를 정리했습니다.

