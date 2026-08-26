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
