# 트러블슈팅 가이드

개발 과정에서 만난 주요 이슈와 해결 방법을 정리한 문서.

---

## 1. 매출 계산 공식 오류 (SALES_NET 부호 버그)

### 증상
매출 집계에서 환불/환급 금액이 차감되지 않고 오히려 **가산**되어, 실매출이 비정상적으로 높게 나옴.

### 원인
SAP 원본 테이블(ZTIF9001)은 환불/환급/포인트/할인 금액을 **음수**로 저장한다.

```
결제: +500,000
환불: -100,000  ← 이미 음수
환급: -50,000   ← 이미 음수
```

기존 공식이 `amt_pay - amt_refund - amt_return`이면:
```
500,000 - (-100,000) - (-50,000) = 650,000  ← 오히려 가산됨!
```

### 해결
더하기(+)로 변경하여 음수 금액이 자연스럽게 차감되도록 수정:

```python
# app.py
SALES_NET = "(amt_pay + amt_refund + amt_return)"
# 500,000 + (-100,000) + (-50,000) = 350,000  ← 정상
```

### 추가 참고
- 포인트/할인은 결제금액(LSN_AMT)에 **이미 반영**되어 있어 중복 차감하지 않는다.
- 포인트·할인까지 명시적으로 빼려면 `+ amt_point + amt_discount` 추가.

---

## 2. LEVEL2 복수선택 시 결과 0건 (tuple→문자열 버그)

### 증상
사이드바에서 LEVEL2를 **복수 선택**(리스트)했을 때 매출이 0원으로 표시됨.

### 원인
`filters_key()` 함수가 캐시 키 생성을 위해 list를 tuple로 변환한다.
이 tuple이 BigQuery `ScalarQueryParameter`에 넘어가면 `"('중개사', '주택관리사')"` **문자열**이 되어 매칭 실패.

### 해결
LEVEL2가 list 또는 tuple일 경우 `ArrayQueryParameter` + `IN UNNEST()` 사용:

```python
# app.py - _filter_params()
if isinstance(l2, (list, tuple)) and len(l2) > 0:
    params = [
        _bsark_array_param(filters.get("bsark")),
        bigquery.ScalarQueryParameter("level1", "STRING", levels[0]),
        bigquery.ArrayQueryParameter("level2_arr", "STRING", list(l2)),  # ← 배열로
        ...
    ]
```

```sql
-- _sales_filter_clause()
AND level2 IN UNNEST(@level2_arr)   -- 배열 매칭
```

빈 리스트/튜플은 '선택 없음'이므로 NULL로 넘겨 전체 조회가 되게 처리.

---

## 3. 상품코드(LID) 미선택 시 결과 0건 (빈 배열 NULL 문제)

### 증상
상품코드 필터를 선택하지 않았는데(전체 조회 의도) 결과가 0건으로 나옴.

### 원인
BigQuery는 **빈 배열 파라미터를 NULL**로 넘긴다.
`ARRAY_LENGTH(NULL)`은 NULL이므로, 조건식 `ARRAY_LENGTH(@lid_arr) = 0`이 FALSE가 됨.

```sql
-- 기존 (버그)
AND (ARRAY_LENGTH(@lid_arr) = 0 OR lid IN UNNEST(@lid_arr))
-- @lid_arr이 빈 배열 → NULL → ARRAY_LENGTH(NULL) = NULL → 조건 FALSE → 0건
```

### 해결
`COALESCE`로 NULL을 0으로 치환:

```sql
-- 수정 후
AND (COALESCE(ARRAY_LENGTH(@lid_arr), 0) = 0 OR lid IN UNNEST(@lid_arr))
```

---

## 4. BSARK 리매핑 (사업군 분리)

### 상황
원본 9001에는 `BSARK='3060'`(중개사)에 주택관리사, 경매 데이터가 혼재되어 있어
사업군별 독립 분석이 불가능했음.

### 해결 (dash_sales/run_sales_etl.py)
ETL 단계에서 CASE 문으로 분리:

```sql
CASE
  WHEN BSARK = '3060' AND (CLASS_LEVEL2_KOR = '주택관리사'
       OR (SUITE = '10' AND LID = '1'))
  THEN '3210'                          -- 주택관리사로 분리

  WHEN BSARK = '3060' AND CLASS_LEVEL2_KOR = '경매'
  THEN '30601'                         -- 부동산경매로 분리

  WHEN BSARK IN ('3140','3141','3142','3143')
       AND (CLASS_LEVEL2_KOR = '주택관리사' OR (SUITE = '10' AND LID = '1'))
  THEN '3220'                          -- 학원 주택관리사로 분리

  ELSE BSARK
END AS bsark
```

### 주의사항
- `CLASS_LEVEL2_KOR` 이름 매칭과 `SUITE='10' AND LID='1'` 교재 조건을 **OR**로 결합
- 새 사업군 코드(3210, 30601, 3220)는 `BSARK_CONFIG` 테이블에도 등록해야 대시보드에 노출됨

---

## 5. GA4 ETL campaign 컬럼 누락

### 증상
GA 성과 탭에서 캠페인별 분석이 안 되거나, ETL 실행 시 에러 발생.

### 원인
기존 `GA4_DAY_PERFORM` 테이블에 `campaign` 컬럼이 없는 상태에서 ETL 코드에 campaign 집계가 추가됨.
`CREATE TABLE IF NOT EXISTS`는 이미 존재하는 테이블에 컬럼을 추가하지 않음.

### 해결
ETL 시작 시 명시적으로 컬럼 추가 (실패해도 계속 진행):

```python
# dash_ga4/run_ga_etl.py - ensure_tables()
try:
    _run(client, f"ALTER TABLE {PERF_TABLE} ADD COLUMN IF NOT EXISTS campaign STRING")
except Exception as err:
    print(f"[GA ETL] campaign 컬럼 추가 건너뜀: {err}")
```

---

## 6. 스키마 진화 안전성 (신규 컬럼 미존재 시 앱 크래시)

### 증상
`SALES_DAILY`에 신규 컬럼(lid, week_rdate, yearmon)을 ETL에 추가했지만, ETL을 아직 재실행하지 않은 환경에서 앱이 깨짐.

### 해결
런타임에 실제 스키마를 확인하고 조건부로 기능 사용:

```python
@st.cache_data(ttl=600, show_spinner=False)
def sales_columns() -> set:
    """SALES_DAILY의 실제 컬럼 집합 확인."""
    try:
        return {f.name for f in bq().get_table(SALES_TABLE).schema}
    except Exception:
        return set()

def sales_has_lid() -> bool:
    return "lid" in sales_columns()

def sales_has_week() -> bool:
    return {"week_ryear", "week_rdate"} <= sales_columns()

def sales_has_yearmon() -> bool:
    return "yearmon" in sales_columns()
```

쿼리 빌드 시 컬럼 존재 여부에 따라 SELECT/WHERE 절을 동적으로 구성.
ETL을 돌리면 10분(TTL 600초) 내에 새 스키마가 반영됨.

---

## 7. PowerShell 배포 스크립트 인자 파싱 실패

### 증상
`deploy.ps1`에서 `gcloud builds submit` 실행 시 "Invalid choice" 에러.

### 원인
PowerShell에서 gcloud 인자를 하나의 문자열로 넘기면 공백이 포함된 채 단일 인자로 전달됨.

```powershell
# 잘못된 예
& "gcloud builds submit --tag $IMG_APP --project $PROJECT"
```

### 해결
배열로 분리하여 각 인자를 개별 전달:

```powershell
# deploy.ps1 - Invoke-Step 함수
& $Cmd[0] $Cmd[1..($Cmd.Length - 1)]

# 호출 예
Invoke-Step '이미지 빌드' @(
    'gcloud', 'builds', 'submit', '--tag', $IMG_APP, '--project', $PROJECT
)
```

추가 조치:
- `$ErrorActionPreference = 'Stop'`으로 에러 시 즉시 중단
- `[Console]::OutputEncoding = [System.Text.Encoding]::UTF8`로 한글 깨짐 방지
- `$LASTEXITCODE` 체크로 비정상 종료 감지

---

## 8. Streamlit 탭 전환 시 조회조건 초기화

### 증상
탭을 전환하면 이벤트/교재/GA/트렌드 조건 패널의 값이 모두 초기화됨.

### 원인
Streamlit은 `st.rerun()` 실행 시 **그 런에서 렌더되지 않은 위젯의 session_state를 삭제**한다.
탭 버튼이 조건 패널보다 먼저 렌더되면, 탭을 옮기는 순간 조건 패널이 그려지기 전에 스크립트가 중단되어 상태가 사라짐.

### 해결
탭 전용 조건 패널을 탭 버튼보다 **먼저** 렌더하되, 비활성 탭의 패널은 **숨김 처리**:

```python
# 반드시 탭 버튼보다 '먼저' 렌더해야 한다
_event_cond = render_event_conditions(_bsark, base_year, active == "이벤트")
_book_cond = render_book_conditions(active == "교재 순위")
_ga_cond = render_ga_conditions(_bsark, active == "GA 성과")
render_trend_conditions(_bsark, active == "네이버 검색 트렌드")

# 이후에 탭 버튼 렌더
_tab_cols = st.columns(...)
```

---

## 9. AI Job 동시 실행 시 작업 중복 처리

### 증상
두 워커가 동시에 같은 pending 작업을 claim하여 중복 실행될 가능성.

### 해결
worker_id 태깅 방식으로 원자적 claim:

```python
# 1) pending → running 변경 시 worker_id를 error_message에 임시 저장
UPDATE AI_JOB_QUEUE
SET status = 'running', started_at = CURRENT_TIMESTAMP(), error_message = @worker_id
WHERE job_id = (SELECT job_id FROM AI_JOB_QUEUE WHERE status = 'pending' ORDER BY created_at LIMIT 1)

# 2) 자기가 claim한 행만 읽기
SELECT ... WHERE status = 'running' AND error_message = @worker_id

# 3) 읽은 후 error_message 비우기
UPDATE AI_JOB_QUEUE SET error_message = NULL WHERE job_id = @job_id
```

BQ UPDATE는 전체 테이블 스캔이라 완전한 원자성은 아니지만, worker_id로 필터하므로 실질적 중복 방지.

---

## 10. Streamlit 캐시 무효화 타이밍

### 증상
- KPI 업로드 후 대시보드에 즉시 반영되지 않음
- ETL 실행 후에도 옛 데이터가 계속 표시됨

### 원인
`@st.cache_data`는 TTL 만료 전까지 캐시를 유지함.

### 해결 전략
1. **사용자 액션 후 즉시 반영이 필요한 경우**: 저장 후 `.clear()` 호출

```python
save_kpi_monthly(bsark, year, month_kpi)
load_kpi_monthly.clear()  # 캐시 즉시 무효화
st.rerun()
```

2. **ETL 이후 자연스럽게 반영**: TTL을 용도에 맞게 차등 설정 (120초 ~ 3600초)
3. **스키마 변경**: `sales_columns()` TTL을 600초로 짧게 → ETL 재실행 후 10분 내 반영

---

## 11. 조회 결과 0건 진단 (교차 필터 충돌)

### 증상
LEVEL 조건과 상품코드를 동시에 걸었을 때 결과가 0건으로 나옴.

### 원인
LEVEL 조건과 LID 조건은 **AND(교집합)**으로 걸린다.
특정 상품코드가 선택한 LEVEL에 속하지 않으면 교집합이 공집합.

### 해결
`diagnose_empty_filters()` 함수로 충돌 원인을 사용자에게 안내:

```python
def diagnose_empty_filters(bsark, lids, levels) -> str:
    """0건일 때 원인을 짚어주는 안내문. 상품코드의 실제 소속 LEVEL을 BQ에서 조회하여 알려줌."""
```

---

## 12. 탭 렌더 속도 개선 (N+1 · 지연 실행 · fragment · 병렬 쿼리)

### 증상
이벤트/쿠폰/GA 탭 진입 시 로딩이 느림. 특히 이벤트 코드를 여러 개 조회하거나
탭 안에서 위젯(정렬·월 선택 등)을 조작할 때마다 눈에 띄게 지연됨.

### 원인과 해결

**(1) 이벤트 탭 N+1 쿼리**
- 원인: `render_event_tab`의 `for code in codes:` 루프 안에서 `lookup_evnetinfo_by_code`를
  코드당 4~5회, 서브탭(연간/주간/일간)마다 `web_evt_code`를 다시 조회. 코드 N개면
  최초(캐시 미스) 로딩 시 N개의 순차 BQ 쿼리가 발생.
- 해결: 루프 시작 전에 코드별 정보를 1회씩만 조회해 dict에 담아 재사용.

```python
# 루프 밖에서 코드별 evt_url / web_evt_code 를 미리 계산
_info_by_code: dict[str, dict] = {}
for _c in codes:
    _ei = lookup_evnetinfo_by_code(_c, bsark)
    _url = str(_ei["evt_url"].iloc[0]) if not _ei.empty and pd.notna(_ei["evt_url"].iloc[0]) else ""
    _wc = url_code_map.get(_c) or (_extract_url_code(_url) if _url else "")
    _info_by_code[_c] = {"evt_url": _url, "web_evt_code": _wc}
# 루프/서브탭 안에서는 _info_by_code[code] 만 참조 (재조회 없음)
```

**(2) 서브탭 지연 실행 (`st.tabs` → `st.radio`)**
- 원인: `st.tabs([...])`는 **보이지 않는 서브탭의 콘텐츠까지 매번 실행**한다.
  쿠폰 탭을 한 번 열면 상세/사용률/강의별 쿼리 3개가 전부 나가고,
  GA 탭도 채널/팀·소스매체/커스텀 쿼리가 전부 실행됨.
- 해결: 서브탭 전환을 `st.radio`로 바꿔 **선택한 서브탭만 렌더/쿼리**하도록 지연 실행.

```python
_choice = st.radio("세부", ["A", "B", "C"], horizontal=True, key="..._subtab", label_visibility="collapsed")
if _choice == "A":
    render_a()
elif _choice == "B":
    render_b()
else:
    render_c()
```

**(3) `@st.fragment` 로 부분 재실행**
- 원인: 쿠폰 탭은 fragment가 아니라, 탭 내부 위젯을 만질 때마다 `main()` 전체가 rerun됨.
- 해결: `render_coupon_tab`에 `@st.fragment`를 붙여 탭 내부 상호작용 시 그 탭만 재실행.
  (이벤트·교재·GA·트렌드 탭은 이미 `@st.fragment` 적용됨)

**(4) 독립 쿼리 병렬화 (`ThreadPoolExecutor`)**
- 원인: GA 팀/소스매체 탭이 연도별로 `load_ga_source_performance` /
  `load_ga_source_monthly`를 **순차** 조회(3개년이면 쿼리 3번을 하나씩 대기).
- 해결: 연도별 독립 쿼리를 스레드 풀로 병렬 실행 → 벽시계 시간 약 1/N.

```python
from concurrent.futures import ThreadPoolExecutor
with ThreadPoolExecutor(max_workers=min(4, len(years))) as pool:
    futs = {yr: pool.submit(load_ga_source_performance, bsark, yr, months=months_t) for yr in years}
    dfs = {yr: f.result() for yr, f in futs.items()}
```
> BigQuery 클라이언트(`bq()`)는 `@st.cache_resource` 싱글톤이며 스레드 세이프하므로
> 여러 스레드에서 동시에 `.query()`를 호출해도 안전하다.

### 주의
- `st.tabs` → `st.radio` 전환 시 탭 전환 애니메이션은 사라지지만, 쿼리 수가 줄어 체감 속도가 빠르다.
- fragment 안에서 세션 상태를 바꾼 뒤 다른 탭에 영향을 줘야 하면 `st.rerun(scope="app")`이 필요할 수 있다. 쿠폰 탭은 자기 완결적이라 문제 없음.
- 집계를 BigQuery로 더 밀어넣는 최적화(raw fetch → GROUP BY 푸시다운)는 값이 바뀌지 않지만
  여러 서브탭이 공유하는 raw를 없애면 다른 서브탭이 깨질 수 있어, 필요 시 별도로 신중히 진행한다.

---

## 빠른 참조: 환경별 체크리스트

### 로컬 개발
- [ ] `.streamlit/secrets.toml`에 OAuth 설정 (없으면 인증 우회)
- [ ] `gcloud auth application-default login` 실행
- [ ] BigQuery 테이블 접근 권한 확인

### 배포 전
- [ ] `deploy.ps1 -Target app -WhatIf`로 dry-run 확인
- [ ] ETL 스키마 변경 시 → ETL 먼저 배포·실행 → 앱 배포
- [ ] `BSARK_CONFIG` 변경 시 → BQ INSERT 후 10분 대기 (또는 앱 재시작)

### 장애 대응
- [ ] Cloud Run 로그: `gcloud run services logs read sales-dashboard --region=asia-northeast3`
- [ ] AI Job 실패: `SELECT * FROM AI_JOB_QUEUE WHERE status = 'error' ORDER BY created_at DESC LIMIT 5`
- [ ] 캐시 문제 의심: 앱 재배포 (캐시 전부 초기화됨)


---

## 12. 대시보드 속도 개선 — 3단계 병렬화 + 캐시 최적화

### 증상
탭 전환, 필터 변경, AI 리포트 생성 등 모든 인터랙션이 **3~10초** 걸림.
특히 AI 리포트 "AI 자동 생성" 클릭 시 10~20초 대기.

### 원인
1. Streamlit은 위젯 하나 바꿔도 **전체 스크립트(11,000줄)를 처음부터 끝까지 재실행**
2. 매출 데이터(`load_sales_daily`)를 **탭과 무관하게 항상** 로딩 (GA/이벤트 탭에서도)
3. AI 리포트 생성 시 7개 데이터 수집 함수를 **직렬(순서대로)** 호출
4. 사이드바 조건 패널에서 비활성 탭용 옵션을 매번 BQ에서 재로딩

### 해결 — 3단계 적용

#### 단계 1: 병렬 BQ 쿼리 (ThreadPoolExecutor)

AI 리포트 생성 시 독립적인 BQ/API 호출 7개를 동시 실행:

```python
from concurrent.futures import ThreadPoolExecutor

with ThreadPoolExecutor(max_workers=6) as _pool:
    _futures["ga"] = _pool.submit(_build_ga_summary, base_date, bsark)
    _futures["ga_src"] = _pool.submit(_build_ga_source_summary, bsark, base_date)
    _futures["book"] = _pool.submit(_build_book_summary, bsark)
    _futures["event"] = _pool.submit(_build_event_summary, ...)
    _futures["trend"] = _pool.submit(_build_trend_summary)
    _futures["refund"] = _pool.submit(_build_refund_summary, ...)
    _futures["mapping"] = _pool.submit(_build_mapping_summary, ...)

# 결과 수집 (가장 느린 1개 시간만 대기)
ga_summary = _futures["ga"].result()
```

효과: 직렬 10~20초 → 병렬 **3~5초** (가장 느린 쿼리 1개 시간)

#### 단계 2: st.fragment (부분 재실행)

각 탭의 렌더 함수에 `@st.fragment` 데코레이터를 추가하여, 탭 내부 위젯 변경 시 **해당 탭만 재실행** (전체 11,000줄 스크립트 재실행 X):

```python
@st.fragment
def render_ga_tab(bsark, cond):
    ...

@st.fragment
def render_event_tab(bsark, base_year, prev_year, cond):
    ...
```

적용 대상: `render_ga_tab`, `render_ga_source_tab`, `render_event_tab`, `render_book_tab`, `render_trend_tab`

효과: 탭 안에서 필터 변경 시 **2~5초 → 0.5~1초**

#### 단계 3: Lazy 로딩 (비활성 탭 데이터 건너뛰기)

- **매출 데이터**: 매출/상품매핑/AI 탭에서만 `load_sales_daily` 호출, 나머지 탭에서는 건너뜀
- **GA 옵션 목록**: 비활성 시 BQ 호출 건너뛰고 session_state 캐시 재사용

```python
# GA 조건 패널 (render_ga_conditions)
if active:
    _opt_df = load_ga_performance(...)
    st.session_state["_ga_sm_opts_cache"] = _sm_opts  # 캐시에 저장
else:
    _sm_opts = st.session_state.get("_ga_sm_opts_cache", [])  # 캐시에서 복원
```

### 캐시 TTL 조정 (부수 최적화)

| 함수 | 기존 TTL | 변경 TTL | 사유 |
|------|----------|----------|------|
| auth 관련 | 60초 | 300초 | 하루 1회 변경 |
| sales_columns | 60초 | 600초 | ETL 후 1회 변경 |
| load_level_options | 600초 | 1800초 | 신규 상품 추가 시에만 |
| load_sales_daily | 600초 | 1800초 | ETL 하루 1~2회 |
| load_ga_performance | 600초 | 1800초 | GA ETL 하루 1회 |
| load_event_data | 600초 | 1800초 | 원본 데이터 하루 1회 갱신 |
| load_ga_source_performance | 600초 | 1800초 | ZTIF9081 하루 1회 |

### 주의사항
- `st.fragment` 안에서 **외부 session_state를 변경 후 st.rerun()** 하면 full rerun 발생 (이건 정상 동작)
- `ThreadPoolExecutor`는 `@st.cache_data` 캐시 히트 시 thread-safe. 캐시 미스 시 BQ Client도 thread-safe
- Streamlit **1.33+** 필요 (`st.fragment` 지원). 현재 1.60.0 사용 중

---

## 13. GA 채널성과 조회조건이 AI 리포트에 반영 안 됨

### 증상
GA 탭에서 소스/매체·캠페인 필터를 설정한 뒤 AI 리포트를 생성하면, 필터가 적용되지 않은 전체 데이터로 분석됨.

### 원인
속도 개선(lazy 로딩)에서 GA 탭이 비활성일 때 `load_ga_performance()`를 건너뛰었더니 → multiselect 옵션이 빈 리스트가 됨 → Streamlit이 "선택값이 옵션에 없다"고 판단 → `ga_sm_filter`, `ga_campaign_filter` session_state 값을 **자동 초기화**.

### 해결
비활성 시 옵션 목록을 session_state에 캐시해두고, BQ 호출은 건너뛰되 옵션은 캐시에서 복원:

```python
if active:
    _opt_df = load_ga_performance(...)
    _sm_opts = sorted({...})
    st.session_state["_ga_sm_opts_cache"] = _sm_opts
else:
    _sm_opts = st.session_state.get("_ga_sm_opts_cache", [])
```

이렇게 하면 multiselect 옵션이 유지되어 이전 선택값이 사라지지 않음.

### 교훈
Streamlit multiselect에서 **옵션 리스트가 빈 상태로 렌더되면 기존 선택값이 초기화**된다.
lazy 로딩을 적용할 때 위젯 옵션까지 건너뛰면 안 되고, 옵션은 별도 캐시로 유지해야 함.

---

## 14. 같은 bsark 코드를 여러 그룹에 등록 시 label 충돌

### 증상
BSARK_CONFIG에서 같은 bsark 코드(예: 3310)를 "자격증" 그룹과 "test" 그룹에 각각 등록하면, 세부 선택 드롭다운에서 **마지막으로 등록된 label만** 표시됨.

### 원인
`options[code] = label` 로직이 나중 행으로 덮어씌움:
```python
# 순서대로 처리하면:
options["3310"] = "자격증"   # 처음
options["3310"] = "test2"   # 덮어씀!
```

세부 선택의 `format_func`가 `options.get(code, code)`를 사용하므로, 자격증 그룹에서도 "test2"로 표시됨.

### 해결
1. `options.setdefault(code, label)` — 첫 번째 label 유지 (덮어쓰기 방지)
2. `group_labels` dict 추가 — `{group_name: {bsark: label}}` 구조로 그룹별 label 분리
3. 세부 선택에서 **현재 그룹의 label**을 우선 사용:

```python
_grp_labels = load_bsark_config()["group_labels"].get(bsark_group, {})
format_func=lambda code: _grp_labels.get(code, _options.get(code, code))
```

### 주의사항
같은 bsark를 여러 그룹에 넣는 것은 **데모·테스트 목적**에서 가능하며, 실제 운영에서는 데이터 해석이 혼란스러울 수 있음.

---

## 15. st.fragment와 session_state 연동 시 주의점

### 증상
`@st.fragment`를 적용한 탭에서 사이드바 조건을 변경해도 탭 내용이 갱신되지 않음.

### 원인
`st.fragment`는 **fragment 안의 위젯만** 감시한다.
사이드바 위젯은 fragment 밖에 있으므로, 사이드바 값이 바뀌어도 fragment는 재실행되지 않고 **전체 rerun이 발생해야** 반영됨.

### 현재 동작 (정상)
- 사이드바 조건 변경 → `st.rerun()` 호출 → **full rerun** → 모든 fragment 새로 렌더
- fragment 안 위젯 변경 (예: 이벤트 탭 내 "그래프 지표" 라디오) → **fragment만 재실행** (빠름)

### 결론
`st.fragment`는 탭 **내부** 인터랙션을 빠르게 해주는 것이지, 사이드바 조건 변경을 빠르게 하는 건 아님.
사이드바 조건은 어차피 full rerun이 필요하고, 이건 A 개선(불필요 BQ 호출 제거)으로 이미 빨라진 상태.
