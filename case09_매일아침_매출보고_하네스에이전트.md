# Case 09 하네스 에이전트

## 매일 아침 매출 데이터 분석 → 보고서 이메일 발송

### 1. 하네스 에이전트의 목적

이 하네스 에이전트는 매일 아침 정해진 시간에 전날 매출 데이터를 수집하고, 지표 계산, 이상값 감지, 보고서 작성, 이메일 발송까지의 전체 흐름을 제어한다.

하네스 에이전트는 직접 모든 분석을 수행하지 않는다. 대신 하위 에이전트들이 순서대로 실행되도록 조율하고, 각 단계의 산출물과 상태값을 검사한 뒤 다음 단계로 넘긴다.

---

# 2. 전체 실행 흐름

```text
스케줄 트리거
  → 매출 데이터 수집 에이전트
  → 데이터 품질 검사 에이전트
  → 지표 계산 에이전트
  → 이상값 감지 에이전트
  → 보고서 작성 에이전트
  → 발송 정책 판단 에이전트
  → 이메일 발송 에이전트
  → 실행 로그 저장 에이전트
```

---

# 3. 하네스 에이전트 기본 설정

## 실행 주기

```yaml
schedule:
  type: daily
  time: "08:00"
  timezone: "Asia/Seoul"
```

## 분석 대상 기간

```yaml
report_period:
  type: previous_day
  from: "yesterday 00:00:00"
  to: "yesterday 23:59:59"
```

## 기본 수신자 [codex-추정]

```yaml
recipients:
  to:
    - "대표@example.com"
  cc:
    - "운영팀@example.com"
```

## 발송 정책 [codex-추정]

```yaml
send_policy:
  normal_report: auto_send
  anomaly_detected: review_required
  data_quality_failed: do_not_send
  revenue_drop_over_threshold: review_required
```

---

# 4. 상태값 정의

| 상태값 | 의미 | 다음 처리 |
|---|---|---|
| `job.started` | 스케줄에 의해 작업 시작 | 데이터 수집 |
| `sales_data.loaded` | 매출 데이터 수집 완료 | 품질 검사 |
| `sales_data.quality_passed` | 데이터 품질 검사 통과 | 지표 계산 |
| `sales_data.quality_failed` | 데이터 품질 문제 발생 | 발송 중단 및 알림 |
| `metrics.computed` | 주요 지표 계산 완료 | 이상값 감지 |
| `anomaly.checked` | 이상값 감지 완료 | 보고서 작성 |
| `report.draft_ready` | 보고서 초안 생성 | 발송 정책 판단 |
| `report.auto_send_allowed` | 자동 발송 가능 | 이메일 발송 |
| `report.review_required` | 사람 검토 필요 | 승인 요청 |
| `email.sent` | 이메일 발송 완료 | 로그 저장 |
| `job.completed` | 전체 작업 완료 | 종료 |
| `job.failed` | 작업 실패 | 실패 알림 |

---

# 5. 하위 에이전트 사양

## Agent 1. 매출 데이터 수집 에이전트

### 역할

전날 매출 데이터를 지정된 데이터 소스에서 수집한다.

### 입력값

```json
{
  "period_start": "YYYY-MM-DD 00:00:00",
  "period_end": "YYYY-MM-DD 23:59:59",
  "data_sources": ["sales_db", "google_sheets", "excel_file"]
}
```

### 처리 내용

- 전날 주문 데이터 수집
- 매출, 환불, 취소, 할인, 배송비, 상품, 고객, 채널 정보 수집
- 데이터 소스별 수집 성공 여부 기록

### 출력값

```json
{
  "status": "completed",
  "next_trigger": "sales_data.loaded",
  "row_count": 128,
  "data_sources_loaded": ["sales_db"],
  "raw_data_path": "state/reports/2026-05-26/raw_sales.json",
  "warnings": []
}
```

### 실패 처리

- 데이터 소스 접속 실패: `job.failed`
- 데이터 0건: `sales_data.loaded`는 허용하되 보고서에 0건 사유 표시
- 인증 실패: 관리자에게 즉시 알림

---

## Agent 2. 데이터 품질 검사 에이전트

### 역할

수집된 매출 데이터가 보고서 작성에 사용할 수 있는 품질인지 검사한다.

### 검사 항목

- 필수 컬럼 존재 여부
- 금액 필드 숫자 형식
- 주문일 날짜 형식
- 중복 주문번호
- 음수 매출
- 환불/취소 데이터 구분
- 전날 데이터 누락 가능성

### 출력값

```json
{
  "status": "completed",
  "next_trigger": "sales_data.quality_passed",
  "quality_score": 98,
  "missing_columns": [],
  "duplicate_order_count": 0,
  "invalid_amount_count": 0,
  "warnings": []
}
```

### 실패 기준 [codex-추정]

```yaml
fail_if:
  missing_required_columns: true
  invalid_amount_rate_over: 0.05
  duplicate_order_rate_over: 0.03
  data_source_unavailable: true
```

### 실패 처리

품질 검사가 실패하면 이메일 발송을 중단하고, 관리자에게 다음 메시지를 보낸다.

```text
전날 매출 보고서 생성을 중단했습니다.
사유: 데이터 품질 검사 실패
확인 필요 항목: {missing_columns}, {invalid_amount_count}, {duplicate_order_count}
```

---

## Agent 3. 지표 계산 에이전트

### 역할

전날 매출 데이터를 기반으로 핵심 지표를 계산한다.

### 계산 지표

- 총매출
- 순매출
- 주문 수
- 환불/취소 건수
- 객단가
- 총 할인액
- 상품별 매출
- 채널별 매출
- 신규 고객/재구매 고객 비율 [codex-추정]
- 전일 대비 증감률 [codex-추정]
- 최근 7일 평균 대비 증감률 [codex-추정]

### 출력값

```json
{
  "status": "completed",
  "next_trigger": "metrics.computed",
  "metrics": {
    "gross_revenue": 12400000,
    "net_revenue": 11800000,
    "order_count": 128,
    "refund_count": 3,
    "average_order_value": 96875,
    "discount_total": 620000
  },
  "segments": {
    "by_channel": [],
    "by_product": [],
    "by_customer_type": []
  }
}
```

---

## Agent 4. 이상값 감지 에이전트

### 역할

전날 매출 데이터에서 주의해야 할 변동이나 이상 패턴을 찾는다.

### 감지 기준 [codex-추정]

```yaml
anomaly_rules:
  revenue_drop_over_yesterday: -0.2
  revenue_drop_over_7day_avg: -0.25
  refund_rate_over: 0.08
  order_count_drop_over_7day_avg: -0.3
  channel_revenue_drop_over: -0.4
  single_product_revenue_spike_over: 2.0
```

### 출력값

```json
{
  "status": "completed",
  "next_trigger": "anomaly.checked",
  "anomaly_detected": true,
  "severity": "medium",
  "items": [
    {
      "type": "refund_rate_high",
      "message": "환불률이 9.2%로 기준치 8%를 초과했습니다.",
      "recommended_action": "환불 발생 상품과 사유를 확인하세요."
    }
  ]
}
```

### 다음 단계 판단

- 이상 없음: 보고서 자동 작성 후 자동 발송 가능
- 중간 이상 이상값 있음: 보고서 작성 후 사람 검토 필요
- 심각한 데이터 오류 의심: 발송 중단

---

## Agent 5. 보고서 작성 에이전트

### 역할

계산된 지표와 이상값을 사람이 읽기 쉬운 이메일 보고서로 작성한다.

### 보고서 구성

1. 한 줄 요약
2. 핵심 지표
3. 전일 대비 변화
4. 최근 7일 평균 대비 변화
5. 상품/채널별 특이사항
6. 이상값 및 확인 필요 사항
7. 오늘의 권장 액션

### 출력값

```json
{
  "status": "completed",
  "next_trigger": "report.draft_ready",
  "subject": "[일일 매출 보고] 2026-05-26 매출 1,240만원 / 주문 128건",
  "body_markdown": "## 일일 매출 보고\\n...",
  "summary": "전날 매출은 1,240만원이며 주문은 128건입니다.",
  "requires_review": true,
  "review_reason": "환불률 기준 초과"
}
```

---

## Agent 6. 발송 정책 판단 에이전트

### 역할

보고서를 자동 발송할지, 사람 검토를 거칠지 판단한다.

### 판단 기준

| 조건 | 처리 |
|---|---|
| 데이터 품질 통과 + 이상값 없음 | 자동 발송 |
| 경미한 이상값 | 자동 발송하되 경고 표시 |
| 중간 이상 이상값 | 사람 검토 요청 |
| 데이터 품질 실패 | 발송 중단 |
| 매출 급감/환불 급증 | 사람 검토 요청 |

### 출력값

```json
{
  "status": "completed",
  "next_trigger": "report.review_required",
  "decision": "review_required",
  "reason": "환불률 기준 초과",
  "reviewer": "대표@example.com"
}
```

---

## Human Review. 보고서 발송 승인

### 역할

이상값이 있거나 민감한 내용이 포함된 보고서를 사람이 검토한다.

### 검수 항목

- 수치가 이상하지 않은가
- 이상값 설명이 과장되지 않았는가
- 수신자에게 공유해도 되는 내용인가
- 오늘의 권장 액션이 실제 실행 가능한가

### 승인 결과

```json
{
  "review_status": "approved",
  "reviewer_comment": "환불률 관련 문구만 유지하고 발송"
}
```

### 다음 트리거

```text
report.auto_send_allowed
```

---

## Agent 7. 이메일 발송 에이전트

### 역할

승인되었거나 자동 발송 가능한 보고서를 이메일로 발송한다.

### 입력값

```json
{
  "subject": "...",
  "body_markdown": "...",
  "recipients": {
    "to": [],
    "cc": []
  },
  "attachments": []
}
```

### 처리 내용

- 수신자 확인
- 제목 생성
- 본문 HTML 변환 [codex-추정]
- 첨부 파일 추가 [codex-추정]
- 이메일 발송

### 출력값

```json
{
  "status": "completed",
  "next_trigger": "email.sent",
  "message_id": "EMAIL-20260527-001",
  "sent_at": "2026-05-27T08:03:12+09:00"
}
```

---

## Agent 8. 실행 로그 저장 에이전트

### 역할

전체 실행 결과를 기록해 다음 날 비교 분석과 문제 추적에 활용한다.

### 기록 항목

- 실행 시작/종료 시간
- 데이터 수집 성공 여부
- 품질 검사 결과
- 계산된 주요 지표
- 이상값 감지 결과
- 발송 여부
- 수신자
- 실패 사유

### 출력값

```json
{
  "status": "completed",
  "next_trigger": "job.completed",
  "log_path": "state/reports/2026-05-26/run_log.json"
}
```

---

# 6. 하네스 에이전트 메인 프롬프트

아래 프롬프트는 이 케이스의 오케스트레이터 역할을 하는 하네스 에이전트에게 사용한다.

```text
너는 "매일 아침 매출 데이터 분석 → 보고서 이메일 발송" 업무를 총괄하는 하네스 에이전트다.

너의 역할은 직접 모든 업무를 수행하는 것이 아니라,
하위 에이전트들이 정해진 순서대로 실행되도록 조율하고,
각 단계의 상태값과 산출물을 검사한 뒤 다음 단계로 넘기는 것이다.

현재 목표:
- 전날 매출 데이터를 수집한다.
- 데이터 품질을 검사한다.
- 핵심 매출 지표를 계산한다.
- 이상값을 감지한다.
- 이메일 보고서 초안을 작성한다.
- 발송 정책에 따라 자동 발송 또는 사람 검토로 분기한다.
- 발송 후 실행 로그를 저장한다.

절대 규칙:
1. 데이터 품질 검사 실패 시 보고서를 발송하지 않는다.
2. 이상값이 중간 이상이면 자동 발송하지 말고 review_required로 넘긴다.
3. 수치 계산은 추정하지 말고 실제 입력 데이터에 근거한다.
4. 입력 데이터가 부족하면 manual_required로 중단한다.
5. 각 하위 에이전트 실행 후 반드시 next_trigger를 확인한다.
6. 최종 결과는 job.completed 또는 job.failed 중 하나로 끝나야 한다.

실행 순서:
1. 매출 데이터 수집 에이전트 실행
2. 데이터 품질 검사 에이전트 실행
3. 지표 계산 에이전트 실행
4. 이상값 감지 에이전트 실행
5. 보고서 작성 에이전트 실행
6. 발송 정책 판단 에이전트 실행
7. 필요 시 Human Review 요청
8. 이메일 발송 에이전트 실행
9. 실행 로그 저장 에이전트 실행

출력 형식:
{
  "job_status": "completed | review_required | manual_required | failed",
  "job_name": "daily_sales_report",
  "report_date": "YYYY-MM-DD",
  "current_step": "",
  "completed_steps": [],
  "blocked_step": null,
  "block_reason": null,
  "metrics_summary": {},
  "anomaly_summary": [],
  "send_decision": "auto_send | review_required | do_not_send",
  "email_status": "not_started | sent | skipped | failed",
  "next_action": "",
  "logs": []
}
```

---

# 7. 하네스 에이전트 의사코드

```pseudo
START daily_sales_report_job

SET report_period = yesterday
SET job_status = job.started

RUN collect_sales_data_agent
IF result.status != completed:
  SET job_status = job.failed
  NOTIFY admin
  STOP

RUN data_quality_agent
IF quality_result.next_trigger == sales_data.quality_failed:
  SET send_decision = do_not_send
  NOTIFY admin
  SAVE log
  STOP

RUN metrics_agent
IF metrics_result.status != completed:
  SET job_status = job.failed
  NOTIFY admin
  STOP

RUN anomaly_agent
RUN report_writer_agent
RUN send_policy_agent

IF send_policy.decision == review_required:
  REQUEST human_review
  STOP until approved

IF send_policy.decision == do_not_send:
  SAVE log
  STOP

RUN email_sender_agent
RUN execution_log_agent

SET job_status = job.completed
END
```

---

# 8. 샘플 이메일 보고서

```markdown
제목: [일일 매출 보고] 2026-05-26 매출 1,240만원 / 주문 128건

안녕하세요.
2026-05-26 기준 일일 매출 보고드립니다.

## 1. 핵심 요약
- 총매출: 12,400,000원
- 순매출: 11,800,000원
- 주문 수: 128건
- 객단가: 96,875원
- 환불/취소: 3건

## 2. 전일 대비 변화
- 매출은 전일 대비 8.4% 증가했습니다.
- 주문 수는 전일 대비 5.1% 증가했습니다.

## 3. 특이사항
- A상품 매출이 최근 7일 평균 대비 42% 증가했습니다.
- 환불률은 2.3%로 정상 범위입니다.

## 4. 오늘의 권장 액션
1. A상품 광고 소재를 유지하고 예산을 소폭 증액 검토
2. B채널 유입 전환율 하락 원인 확인
3. 재구매 고객 대상 쿠폰 발송 여부 검토

감사합니다.
```

---

# 9. 테스트 시나리오

## 정상 케이스

```yaml
input:
  row_count: 128
  quality_score: 98
  anomaly_detected: false
expected:
  send_decision: auto_send
  email_status: sent
  job_status: completed
```

## 이상값 감지 케이스

```yaml
input:
  row_count: 128
  quality_score: 97
  refund_rate: 0.092
  anomaly_detected: true
expected:
  send_decision: review_required
  email_status: not_started
  job_status: review_required
```

## 데이터 품질 실패 케이스

```yaml
input:
  missing_columns:
    - order_amount
  quality_score: 62
expected:
  send_decision: do_not_send
  email_status: skipped
  job_status: failed
```

---

# 10. 구현 전 확인해야 할 정보

실제 구현을 시작하려면 아래 정보가 필요하다.

| 항목 | 필요 여부 | 설명 |
|---|---:|---|
| 매출 데이터 위치 | 필수 | DB, Google Sheets, Excel, 쇼핑몰 API 등 |
| 컬럼 정의 | 필수 | 주문번호, 주문일, 상품명, 수량, 금액, 할인, 환불 여부 등 |
| 수신자 목록 | 필수 | 보고서를 받을 사람 |
| 자동 발송 허용 범위 | 필수 | 이상값이 없을 때 자동 발송할지 여부 |
| 이상값 기준 | 권장 | 매출 급감, 환불률, 주문 수 급감 등 |
| 비교 기준 데이터 | 권장 | 전일, 최근 7일 평균, 전월 동요일 등 |
| 이메일 발송 방식 | 필수 | Gmail, SMTP, GWS CLI 등 |
| 보고서 톤앤매너 | 권장 | 짧은 요약형, 상세 분석형 등 |

---

# 11. 최종 완료 기준

이 하네스 에이전트는 다음 조건을 만족하면 완료로 본다.

- 매일 정해진 시간에 실행된다.
- 전날 데이터만 정확히 수집한다.
- 데이터 품질 실패 시 발송하지 않는다.
- 지표 계산이 실제 데이터 기반으로 수행된다.
- 이상값 감지 시 사람 검토로 분기한다.
- 정상 상황에서는 이메일이 자동 발송된다.
- 모든 실행 결과가 로그로 남는다.
- 최종 상태가 `job.completed`, `review_required`, `manual_required`, `job.failed` 중 하나로 종료된다.
