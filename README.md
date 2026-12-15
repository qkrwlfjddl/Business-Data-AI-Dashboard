<div align="center">

# Business Data & AI Dashboard

### Data Platform · Data Mart · BI · AI/RAG 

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

분산되어 있던 **매출 · 마케팅 · 콘텐츠 데이터를 BigQuery로 통합**하고,  

**분석용 데이터마트와 OLAP 환경을 구축하여 BI 성과 분석부터 AI 리포트·RAG 검색까지 연결한 업무용 데이터 플랫폼입니다.**

---

## 🤖 AI-Assisted Development

**Claude Code를 활용해 ETL부터 AI/RAG까지 End-to-End 시스템 단독 구축 (4~6주)**

**Kiro + Claude Sonnet / Opus**를 활용해 프로젝트를 개발했습니다.

* **Sonnet**: 주요 기능 구현 및 코드 작성
* **Opus**: 코드·설계 검증 및 리뷰
* 설계 → 구현 → 검증 → 수정 과정을 반복하며 개발


---

## 🎥 Demo

> 📹 실제 업무 시스템 시연 영상

[![Dashboard Demo](docs/dashboard.png)](https://www.youtube.com/watch?v=M0CzSnH7BRw)

---

## ⭐ 핵심 성과

- **무중단 확장 구조** — 사업군·GA·권한을 코드 수정 없이 테이블 설정만으로 확장
- **비동기 AI 처리** — Cloud Run Job + 작업 큐 폴링으로 Streamlit 세션 끊김 없이 최대 10분 AI 리포트 생성
- **RAG 지식 축적** — 리포트를 3계층(원문·청크·원본 스냅샷)으로 저장하고 `VECTOR_SEARCH`로 자연어 검색
- **자연어 커스텀 분석** — 원하는 분석을 문장으로 입력하면 AI가 행/열/값/조건을 자동 구성해 표·차트 생성

## 🧱 Data Platform & Analytics

- **분석용 데이터마트 구축** — SAP·GA4 등 분산 데이터를 통합하고 매출·상품·이벤트·GA 성과 등 분석 목적별 집계 데이터를 BigQuery에 구성
- **OLAP 분석 환경 구축** — 기간·상품·채널 등 다양한 차원으로 데이터를 집계·비교할 수 있도록 분석 구조 설계
- **BI 데이터 제공** — 대시보드에서 반복적으로 활용할 수 있도록 KPI 및 분석 데이터를 목적별로 구조화
- **데이터 처리 자동화** — Airflow · Cloud Run Job · BigQuery 기반으로 데이터 적재·집계 파이프라인 자동화
- **확장 가능한 플랫폼 구조** — 사업군·GA·권한을 설정 테이블로 관리하여 코드 수정 없이 확장

---
---

## Architecture

아키텍처 (전체 데이터 플로우)

```mermaid
flowchart LR
  subgraph SRC[원천 시스템]
    SAP[SAP·GA 연동<br/>이 저장소 밖]
    HIS[(MariaDB HIS<br/>his_order·his_cs·his_billing·eland·LCMS)]
    BOOK[서점 순위 수집]
  end

  subgraph API[외부 API · 실시간 호출]
    GA4API[GA4 Data API]
    NAVER[네이버 DataLab API]
  end

  subgraph BQ[BigQuery ga4-bigquery-431807]
    Z9001[HANABQ.ZTIF9001<br/>매출 원장]
    Z9009[HANABQ.ZTIF9009<br/>이벤트 참여·매출]
    Z9081[HANABQ.ZTIF9081<br/>GA 소스/매체 월집계]
    GAMAP[HANABQ.GA_API_BSARK]
    REF[sap_his.dashboard_refund]
    CPN[sap_his.eland_coupon]
    LSC[sap_his.lecture_sapcode]
    EVI[sap_his.eventinfo_2]
    BSM[lab_asia.BSM_KWD / BSM_CATE]
    SD[DASHBOARD.SALES_DAILY]
    CFG[DASHBOARD.BSARK_CONFIG<br/>KPI_RATE · AUTH_USERS]
    APPT[DASHBOARD 앱 저장 테이블<br/>프리셋·매핑·AI 리포트]
  end

  SAP --> Z9001 & Z9009 & Z9081 & GAMAP
  HIS -- MariaDB 프로시저 --> REF & CPN & LSC
  BOOK --> BSM
  Z9001 -- "dash-sales Job<br/>매일 06:00" --> SD

  SD & Z9001 & REF & LSC --> T1[매출 탭]
  Z9009 & EVI --> T2[이벤트 탭]
  BSM --> T3[교재 순위 탭]
  CPN --> T4[쿠폰 탭]
  Z9081 & GAMAP --> T5[GA 성과 탭]
  GA4API -- 채널 성과 --> T5
  GA4API -- 방문자수 --> T2
  NAVER --> T6[네이버 검색 트렌드 탭]
  CFG --> ALL[모든 탭]
  T1 & T2 & T3 & T4 & T5 & T6 --> AI[AI 리포트] --> APPT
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

[전체 아키텍처 보기 →](docs/architecture.md)

---

## 구현 결과

| 기능 | 설명 |
|---|---|
| **데이터 통합** | SAP · GA4 · 웹 · 콘텐츠 데이터를 BigQuery로 통합 |
| **분석용 데이터마트** | 분석 영역별 집계 데이터를 구성하여 BI·AI 분석에 활용 |
| **OLAP 분석** | 기간·상품·채널 등 다양한 기준으로 데이터 집계·비교 |
| **데이터 플랫폼** | Airflow · Cloud Run · BigQuery 기반 데이터 처리 및 자동화 |
| **통합 성과 분석** | 매출 · GA · 이벤트 · 교재 · 검색 트렌드를 하나의 대시보드에서 분석 |
| **AI 분석 리포트** | 조회 데이터를 분석 컨텍스트로 구성하여 AI 성과 분석 리포트 생성 |
| **분석 지식 축적** | AI 분석 결과 + 담당자 의견 + 분석 데이터를 구조화하여 저장 |
| **RAG 검색** | Chunk + Embedding + `VECTOR_SEARCH` 기반 자연어 검색 |
| **권한 관리** | Google OAuth + 사업군별 접근 제어 (테이블 기반, 무중단 확장) |

---

## 📚 Documentation

[전체 아키텍처 →](docs/architecture.md)  
전체 시스템 구성과 데이터 흐름을 확인할 수 있습니다.

[Date Pipeline →](docs/pipeline.md)  
데이터 수집부터 BigQuery, Dashboard까지의 파이프라인을 정리했습니다.

[AI / RAG 리포트 →](docs/ai_rag_report.md)  
AI 리포트 생성, RAG 검색, 과거 리포트 비교 구조를 상세히 정리했습니다.

[Troubleshooting →](docs/troubleshooting.md)  
주요 문제와 원인, 해결 과정 및 설계 변경 사항을 정리했습니다.
