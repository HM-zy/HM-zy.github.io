---
title: "[AI SA 실전 11] 엔터프라이즈 AI 관측성(Observability)과 OpenTelemetry 트레이싱 — '평균은 멀쩡한데 왜 느리고 비쌀까?' 쪼개 보기"
date: 2026-12-21 08:00:00 +0900
categories: [Project, AI SA 실전]
tags: [Observability, OpenTelemetry, LLMOps, FinOps, Tracing, SolutionArchitect, AI]
image:
  path: /assets/img/posts/2026-12-21-ai-sa-11-ai-observability-otel.png
  alt: 게이트웨이, 검색, 리랭킹, LLM, 도구 호출 노드가 투명한 유리 파이프로 연결되고 그 위에서 돋보기와 타임라인 스팬 막대 그래프가 지연 시간과 토큰 비용을 분해해 보여주는 3D 아이소메트릭 일러스트
---

*"대시보드 평균 응답시간은 1.48초고 HTTP 에러율도 0%인데, CS팀은 '가끔 4~5초씩 멈춘다'고 하고 재무팀은 'LLM 청구서가 왜 우리한테까지 똑같이 나오냐'고 따집니다."*

엔터프라이즈 AI 시스템을 운영에 올리고 나면 가장 먼저 부딪히는 벽이 **관측성(Observability)**입니다. 기존 웹 서버는 `HTTP 200 OK`와 전체 응답시간만 찍어도 대충 병목이 보였습니다. 하지만 AI 에이전트 요청 한 건 안에는 **게이트웨이 인증 → 벡터 검색(Retrieval) → 리랭킹(Rerank) → 계획 LLM(Plan) → 외부 도구 호출(Tool) → 최종 LLM(Final)**까지 최소 5~6개의 전혀 다른 단계가 직렬·반복으로 얽혀 있습니다.

앞선 편들에서 [01편 FinOps 라우터](/posts/ai-sa-01-finops-router/), [08편 멀티테넌트 게이트웨이](/posts/ai-sa-08-multitenant-gateway-fairness/), [09편 카나리 롤아웃](/posts/ai-sa-09-canary-rollout-regression-gate/)으로 비용·격리·품질을 다뤘다면, 오늘은 그 모든 판단의 눈이 되는 **OpenTelemetry 기반 AI 분산 트레이싱과 토큰 비용 귀속(Chargeback)**을 다룹니다.

![게이트웨이, 검색, 리랭킹, LLM, 도구 호출 노드가 투명한 유리 파이프로 연결되고 그 위에서 돋보기와 타임라인 스팬 막대 그래프가 지연 시간과 토큰 비용을 분해해 보여주는 3D 아이소메트릭 일러스트](/assets/img/posts/2026-12-21-ai-sa-11-ai-observability-otel.png)
_요청 하나가 지나간 파이프를 스팬(Span) 단위로 잘라 놓아야 — '누가 느리게 만들었는지'와 '누가 토큰을 더 썼는지'가 한눈에 보인다_

> **이 글에서 하는 일**: 외부 API 없이 파이썬 표준 라이브러리만으로 **300건의 멀티테넌트 에이전트 트래픽**(영업팀·CS팀·재무팀 각 100건)을 흘려보내는 OpenTelemetry 트레이싱 시뮬레이터를 돌립니다. 세 가지 관측 수준의 실제 실행 결과입니다.
>
> - **A. HTTP 액세스 로그만 보는 경우**: 300건 전부 `200 OK`, 평균 지연 **1,482.2ms**. 월말 총 LLM 비용 **$3.8154**를 요청 수 비율(1:1:1)로 나누면 팀당 **$1.2718**씩 청구됩니다. 실제로 **$0.8421**만 쓴 영업팀은 **51.0% 과다 청구**, **$1.9904**를 쓴 CS팀은 **36.1% 과소 청구**를 받습니다.
> - **B. LLM 프록시 로그만 보는 경우**: LLM 호출 구간만 보면 평균 **818.0ms** · p95 **1,375.4ms**로 쾌적해 보입니다. 하지만 전체 E2E 시간의 **44.8%**를 차지하는 비-LLM 구간(검색·리랭킹·외부 도구)이 아예 보이지 않는 암흑 구간(Blind Spot)이라, 실제 E2E p95가 **3,851.7ms**까지 튀는 이유를 찾지 못합니다.
> - **C. OpenTelemetry 분산 트레이싱 + GenAI 속성(Attribute)**: `trace_id` 하나로 전 구간 스팬을 묶으면 p95 이상 느린 요청(16건) 지연의 **65.7%**가 `rag.rerank`(35.8%)와 `tool.crm_lookup`(29.9%)에서 발생함을 즉시 특정합니다. 또한 겉으론 200 OK지만 내부 재시도로 새어 나간 낭비 비용 **$0.2598**(전체의 **6.8%**)과 테넌트별 실제 비용(영업 22.1% · CS 52.2% · 재무 25.8%)을 오차 없이 분리합니다.

---

## 🍳 일상 비유: 주방의 '월말 총액 영수증' vs '주문표 스톱워치'

손님 세 팀(영업·CS·재무)이 똑같이 100번씩 주문을 넣는 큰 식당을 떠올려 봅시다. 월말에 식자재 비용이 총 38만 원 나왔고, 가끔 음식이 4분 넘게 늦게 나온다는 불만이 들어옵니다.

### 1. HTTP 로그만 보기(A) — "손님 다 잘 나갔고, 영수증은 N빵"
카운터 포스(POS)에는 "결제 완료 300건, 평균 서빙 1분 30초, 총 재료비 38만 원"만 찍혀 있습니다. 주방 안에서 무슨 일이 있었는지 모르니 세 팀에 똑같이 12만 7천 원씩 나눕니다. 가벼운 샐러드만 시킨 영업팀은 억울하고, 특선 스테이크에 재료 실수로 세 번이나 다시 구워 나간 CS팀은 실제보다 덜 냅니다.

### 2. LLM 프록시 로그만 보기(B) — "불판 앞 셰프 시간만 재기"
답답해서 메인 셰프(LLM) 앞에만 스톱워치를 뒀습니다. 셰프는 매번 0.8초 만에 요리를 끝냅니다. "셰프는 빠른데 왜 손님 테이블까지 4분이나 걸리지?" 알고 보니 냉장고에서 재료 꺼내 다듬는 **보조 주방(Rerank)**이 가끔 얼어붙고, **외부 식재료 창고(CRM Tool)** 문이 안 열려 몇 번씩 왔다 갔다 한 탓이었습니다. 불판 앞만 재서는 절대 안 보입니다.

### 3. OpenTelemetry 분산 트레이싱(C) — "주문서 번호 하나에 모든 구간 기록"
주문서마다 고유 번호(`trace_id`)를 찍고, **재료 꺼내기 → 다듬기 → 셰프 1차 조리 → 창고 확인 → 마무리** 각 단계(`span`)의 시작·끝 시간, 실패 여부, 들어간 재료량(토큰), 그리고 주문한 팀 이름(`tenant.id`)을 함께 적습니다. 이제 "왜 늦었는지"와 "누가 재료를 더 썼는지"가 숫자 하나로 증명됩니다.

---

## 🔍 3분 핵심 개념: 엔터프라이즈 AI 관측성의 4가지 기둥

### 1. Trace · Span · Attribute (분산 추적의 뼈대)
- **Trace (`trace_id`)**: 사용자의 질문 1건이 들어와서 최종 답변이 나갈 때까지의 **전체 여정**입니다.
- **Span (`span_id`, `parent_span_id`)**: 그 여정 안의 **개별 작업 단위**입니다(`gateway`, `rag.retrieval`, `rag.rerank`, `llm.plan`, `tool.crm_lookup`, `llm.final_answer`). 부모-자식 관계로 연결되어 타임라인(Waterfall) 차트를 그릴 수 있습니다.
- **Attribute**: 각 Span에 붙이는 구조화된 메타데이터입니다. 여기에 `tenant.id`, `retry_attempt`, 토큰 수 등을 달아야 나중에 부서별 정산과 장애 필터링이 됩니다.

### 2. OpenTelemetry GenAI Semantic Conventions (벤더 종속 피하기)
LangSmith, Langfuse, Datadog, Arize Phoenix 등 AI 관측 도구는 많지만, 코드 안에 특정 벤더 SDK를 깊게 박아두면 나중에 바꾸기 어렵습니다. **OpenTelemetry(OTel) GenAI 표준 규약**에 맞춰 아래와 같은 표준 키 이름으로 이벤트를 내보내고, 중간의 **OTel Collector**에서 원하는 백엔드로 라우팅하는 것이 엔터프라이즈 SA의 기본 설계입니다.

- `gen_ai.system`: 모델 제공자 (예: `openai`, `anthropic`, `vllm`)
- `gen_ai.request.model`: 호출한 모델명
- `gen_ai.usage.input_tokens` / `gen_ai.usage.output_tokens`: 입출력 토큰 수
- `gen_ai.response.finish_reasons`: 종료 사유 (`stop`, `length`, `tool_calls`)

### 3. 평균의 함정(Tail Latency)과 숨은 재시도 폭탄(Silent Retry Storm)
- **평균은 정상을 가장한다**: 전체의 88%가 1초 안에 끝나고 12%만 3~4초가 걸려도 평균은 평온해 보입니다. 실제 사용자 체감 불만은 **p95·p99(상위 5%·1% 느린 요청)**에서 나오므로, p95 이상 트레이스만 따로 모아 스팬별 지연 기여도를 쪼개 봐야 합니다.
- **200 OK 뒤의 재시도 폭탄**: 에이전트가 도구 호출 실패를 스스로 복구하려고 2~3번 재시도한 끝에 결국 답을 내면, HTTP 상태 코드는 `200 OK`로 찍힙니다. 에러율 대시보드는 0%인데 토큰 비용만 2~3배씩 새는 이유입니다. Span에 `tool.error=true`와 `retry_attempt > 0`을 반드시 남겨야 낭비 비용을 잡아낼 수 있습니다.

### 4. 프라이버시(PII)와 수집 비용(Sampling)의 균형
모든 요청의 프롬프트 원문과 응답을 통째로 저장하면 **개인정보·사내 기밀 유출 위험**과 **로그 저장 비용**이 커집니다. 실무에서는 다음 두 가지 규칙을 함께 씁니다.
- **기본은 메타데이터만, 본문은 마스킹 후 선택 저장**: Span Attribute에는 토큰 수·지연·모델·테넌트 ID만 남기고, 프롬프트 본문 로깅이 필요하면 OTel Collector 단계에서 주민번호·이메일·API 키를 정규식/NER로 마스킹합니다.
- **Tail-based Sampling**: 정상이고 빠른 요청은 5~10%만 샘플링해 저장하고, **에러가 났거나 p95 임계치(예: 3초)를 넘긴 요청, 재시도가 발생한 요청은 100% 전수 보존**합니다.

---

## 💻 5분 파이썬 실습: 300건 트레이스 시뮬레이터

외부 패키지 없이 파이썬 3 표준 라이브러리만으로 `Gateway → Retrieval → Rerank → LLM Plan ↔ Tool → LLM Final` 파이프라인 300건을 실행하고, A(HTTP 로그)·B(LLM 프록시)·C(OTel 풀 트레이싱)가 각각 무엇을 보고 무엇을 놓치는지 직접 확인해 봅니다.

```python
import math
import random
from collections import defaultdict

random.seed(42)

TENANTS = ["tenant_A_sales", "tenant_B_cs", "tenant_C_finance"]
INPUT_PRICE_PER_1K = 0.0025   # $2.50 / 1M tokens
OUTPUT_PRICE_PER_1K = 0.0100  # $10.00 / 1M tokens

traces = []

for req_idx in range(300):
    tenant = TENANTS[req_idx % 3]
    spans = []

    # 1. Gateway 인증·라우팅
    gw_ms = max(8.0, random.gauss(18, 4))
    spans.append({"name": "gateway.auth_route", "ms": gw_ms, "in_tok": 0, "out_tok": 0, "err": False, "is_llm": False, "retry": False})

    # 2. Vector Retrieval
    ret_ms = max(40.0, random.gauss(95, 20))
    spans.append({"name": "rag.retrieval", "ms": ret_ms, "in_tok": 0, "out_tok": 0, "err": False, "is_llm": False, "retry": False})

    # 3. Rerank (간헐적 배치 지연: 12% 확률로 1.8~2.9초 스파이크)
    rerank_ms = random.uniform(1800, 2900) if random.random() < 0.12 else max(35.0, random.gauss(75, 15))
    spans.append({"name": "rag.rerank", "ms": rerank_ms, "in_tok": 0, "out_tok": 0, "err": False, "is_llm": False, "retry": False})

    # 4. LLM Plan + CRM Tool (CS팀에 18% 확률로 도구 실패 → 2~3회 재시도 폭탄)
    retry_prob = 0.18 if tenant == "tenant_B_cs" else 0.03
    retries = random.choice([2, 3]) if random.random() < retry_prob else 0

    base_in = 2200 if tenant == "tenant_B_cs" else (900 if tenant == "tenant_A_sales" else 1100)
    base_out = 380 if tenant == "tenant_B_cs" else (180 if tenant == "tenant_A_sales" else 210)

    for attempt in range(retries + 1):
        plan_ms = max(180.0, random.gauss(340, 60))
        in_tok = int(base_in * random.uniform(0.9, 1.15))
        out_tok = int(base_out * 0.4 * random.uniform(0.85, 1.15))
        spans.append({
            "name": "llm.plan", "ms": plan_ms,
            "in_tok": in_tok, "out_tok": out_tok,
            "err": False, "is_llm": True, "retry": attempt > 0
        })

        tool_failed = attempt < retries
        tool_ms = random.uniform(450, 750) if tool_failed else max(60.0, random.gauss(120, 25))
        spans.append({
            "name": "tool.crm_lookup", "ms": tool_ms,
            "in_tok": 0, "out_tok": 0,
            "err": tool_failed, "is_llm": False, "retry": attempt > 0
        })

    # 5. LLM Final Answer
    final_ms = max(220.0, random.gauss(420, 70))
    f_in = int((base_in + 400) * random.uniform(0.9, 1.15))
    f_out = int(base_out * random.uniform(0.9, 1.15))
    spans.append({"name": "llm.final_answer", "ms": final_ms, "in_tok": f_in, "out_tok": f_out, "err": False, "is_llm": True, "retry": False})

    total_ms = sum(s["ms"] for s in spans)
    cost = sum((s["in_tok"] / 1000.0) * INPUT_PRICE_PER_1K + (s["out_tok"] / 1000.0) * OUTPUT_PRICE_PER_1K for s in spans)
    traces.append({"trace_id": f"tr_{req_idx:04d}", "tenant": tenant, "spans": spans, "total_ms": total_ms, "cost": cost, "retries": retries})


def percentile(vals, p):
    s = sorted(vals)
    return s[min(len(s) - 1, math.ceil(len(s) * p / 100.0) - 1)]


all_ms = [t["total_ms"] for t in traces]
total_cost = sum(t["cost"] for t in traces)
print(f"Total requests: {len(traces)}")
print(f"E2E latency avg: {sum(all_ms)/len(all_ms):.1f}ms, p50: {percentile(all_ms, 50):.1f}ms, p95: {percentile(all_ms, 95):.1f}ms, p99: {percentile(all_ms, 99):.1f}ms")
print(f"Total LLM cost: ${total_cost:.4f}")

# Level A: HTTP 로그만 볼 때 (균등 배분)
print(f"\n[Level A: HTTP Logs] Equal 1/3 cost per tenant: ${total_cost/3:.4f}")

# Level B: LLM 프록시만 볼 때
llm_only_ms = [sum(s["ms"] for s in t["spans"] if s["is_llm"]) for t in traces]
print(f"\n[Level B: LLM Proxy Only] LLM avg: {sum(llm_only_ms)/len(llm_only_ms):.1f}ms, p95: {percentile(llm_only_ms, 95):.1f}ms")
print(f"Blind spot (non-LLM spans): {(sum(all_ms) - sum(llm_only_ms))/sum(all_ms)*100:.1f}% of total time invisible")

# Level C: OTel p95 꼬리 구간 스팬 분해
p95_thresh = percentile(all_ms, 95)
tail_traces = [t for t in traces if t["total_ms"] >= p95_thresh]
tail_span = defaultdict(float)
tail_grand = sum(t["total_ms"] for t in tail_traces)
for t in tail_traces:
    for s in t["spans"]:
        tail_span[s["name"]] += s["ms"]

print(f"\n[Level C: p95+ Tail ({len(tail_traces)} requests >= {p95_thresh:.1f}ms) Breakdown]")
for k, v in sorted(tail_span.items(), key=lambda x: -x[1]):
    print(f"  {k:20s}: avg {v/len(tail_traces):7.1f}ms ({v/tail_grand*100:5.1f}%)")

# Level C: 숨은 재시도 낭비 & 테넌트별 실제 Chargeback
retry_waste = sum(
    (s["in_tok"] / 1000.0) * INPUT_PRICE_PER_1K + (s["out_tok"] / 1000.0) * OUTPUT_PRICE_PER_1K
    for t in traces for s in t["spans"] if s["retry"]
)
retry_reqs = sum(1 for t in traces if t["retries"] > 0)
print(f"\n[Retry Storm] Retried requests: {retry_reqs}/300 ({retry_reqs/3:.1f}%), Wasted cost: ${retry_waste:.4f} ({retry_waste/total_cost*100:.1f}%)")

print("\n[Tenant Cost Attribution (Actual)]")
for tn in TENANTS:
    tc = sum(t["cost"] for t in traces if t["tenant"] == tn)
    tr = sum(1 for t in traces if t["tenant"] == tn and t["retries"] > 0)
    print(f"  {tn:16s}: ${tc:.4f} ({tc/total_cost*100:5.1f}%), retry reqs: {tr}/100")
```

### 실제 실행 결과 요약

| 관측 수준 | 보이는 것 | 놓치는 것(사각지대) |
|---|---|---|
| **A. HTTP 액세스 로그** | 300건 `200 OK`, 평균 `1,482.2ms`, 총액 `$3.8154` | 병목 위치, 재시도 낭비, 테넌트별 실제 비용(영업 51.0% 과다 청구) |
| **B. LLM 프록시 로그** | LLM 평균 `818.0ms`, LLM p95 `1,375.4ms` | 전체 지연의 **44.8%**(비-LLM 스팬), 실제 p95 `3,851.7ms` 원인 |
| **C. OpenTelemetry 풀 트레이스** | p95 지연의 **65.7%**가 `rag.rerank`(35.8%)+`tool.crm_lookup`(29.9%), 재시도 낭비 **6.8%**(`$0.2598`), 테넌트별 정확 정산(영업 22.1% · CS 52.2% · 재무 25.8%) | 없음 (전 구간 상관관계 추적) |

---

## 🎯 SA 면접 방어 포인트 3가지

### Q1. "이미 Datadog이나 기존 APM이 있는데, AI 전용 관측 도구를 또 사야 하나요?"
> **답변 방향**: "반드시 별도 유료 SaaS를 살 필요는 없습니다. 핵심은 **OpenTelemetry GenAI Semantic Conventions** 표준으로 스팬과 토큰 속성을 내보내는 것입니다. 이미 Datadog이나 Grafana Tempo를 쓰고 있다면 기존 백엔드에 AI 대시보드를 얹을 수 있고, 프롬프트·Evals 비교까지 필요할 때만 OTel Collector에서 Langfuse 같은 AI 전용 도구로 미러링하면 벤더 종속 없이 확장할 수 있습니다."

### Q2. "프롬프트와 응답을 전부 트레이스로 남기면 고객 개인정보(PII)와 저장 비용이 감당 안 되지 않나요?"
> **답변 방향**: "맞습니다. 그래서 프로덕션에서는 두 단계로 제어합니다. 첫째, 기본 Span에는 토큰 수·모델명·지연·테넌트 ID 같은 **메타데이터만** 남기고 본문은 Collector에서 PII 마스킹 후 저장합니다. 둘째, 정상 요청은 5~10%만 Head Sampling하고 **에러·재시도·p95 초과 요청만 100% 보존하는 Tail-based Sampling**을 걸어 저장 비용과 디버깅 정확도를 동시에 잡습니다."

### Q3. "대시보드에서 p95 지연이 갑자기 뛰었을 때 SA로서 어디부터 쪼개 보시나요?"
> **답변 방향**: "LLM 모델 속도부터 의심하지 않고, 먼저 **p95 이상 트레이스만 필터링해 스팬별 지연 기여도**를 봅니다. 오늘 시뮬레이션처럼 LLM 자체는 10~20%대인데 `rag.rerank`나 외부 `tool` 호출, 혹은 200 OK 뒤에 숨은 **Silent Retry(내부 재시도)**가 전체 꼬리 지연의 60% 이상을 차지하는 경우가 많기 때문입니다. 원인이 비-LLM 스팬이면 모델 교체 대신 리랭커 배치 크기 조정이나 도구 서킷 브레이커가 정답입니다."
