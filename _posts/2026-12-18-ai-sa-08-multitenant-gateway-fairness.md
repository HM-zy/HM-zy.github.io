---
title: "[AI SA 실전 08] 멀티테넌트 AI 게이트웨이 — 토큰 쿼터·공정 큐잉·우아한 강등으로 '옆 팀 배치'에 SLA 지키기"
date: 2026-12-18 08:00:00 +0900
categories: [Project, AI SA 실전]
tags: [MultiTenancy, LLMGateway, FairQueuing, WeightedFairQueue, TokenQuota, RateLimit, GracefulDegradation, LoadShedding, NoisyNeighbor, SLA, SRE, SolutionArchitect, AI]
image:
  path: /assets/img/posts/2026-12-18-ai-sa-08-multitenant-gateway-fairness.png
  alt: 여러 색 파이프가 푸른 유리 게이트웨이 탑으로 모이고, 각 파이프마다 공정 분배 회전판이 달려 있으며, 주황색 굵은 파이프는 옆 대기 레인으로 빠지고, 초록 파이프의 밸브가 붉은 큐브 하나를 거절 상자로 떨어뜨리고, 흰 서버 랙 8대가 가지런히 큐브를 받는 3D 일러스트
---

*"GPU 8장 중에 3장이 놀고 있는데요. 왜 우리 팀 챗봇만 11초씩 기다리죠?"*

엔터프라이즈 AI PoV에서 이 질문을 받으면, 대부분은 **모델**을 의심합니다. 프롬프트를 줄여 보고, 모델을 작은 것으로 바꿔 보고, 그래도 안 되면 **GPU를 더 삽니다**. 그런데 실제 원인은 대개 그 옆에 있습니다. **야간에 시작된 문서 요약 배치가 게이트웨이의 대기열을 통째로 차지했고, 챗봇 요청은 그 뒤에 줄을 섰기 때문**입니다.

앞선 일곱 편에서 [비용 라우터](/posts/ai-sa-01-finops-router/), [RAG 평가](/posts/ai-sa-02-enterprise-rag-evals/), [멀티에이전트](/posts/ai-sa-03-multi-agent-orchestration/), [접근 제어](/posts/ai-sa-04-agentic-rag-acl-guardrails/), [MCP 도구 위임](/posts/ai-sa-05-mcp-tool-delegation/), [GPU 서빙](/posts/ai-sa-06-vllm-serving-optimization/), [프롬프트 인젝션 방어](/posts/ai-sa-07-prompt-injection-guardrails/)를 다뤘습니다. 06편이 **한 대의 GPU 안쪽**(배치·KV 캐시)을 최적화했다면, 오늘은 그 바깥 — **여러 팀이 한 클러스터를 나눠 쓸 때 누가 먼저 들어가는가**를 정하는 계층입니다.

![여러 색 파이프가 푸른 게이트웨이 탑으로 모이고, 파이프마다 공정 분배 회전판이 달려 있으며, 주황 파이프는 옆 대기 레인으로 빠지고, 초록 파이프의 밸브가 붉은 큐브를 거절 상자로 떨어뜨리는 3D 일러스트](/assets/img/posts/2026-12-18-ai-sa-08-multitenant-gateway-fairness.png)
_게이트웨이의 일은 "누구에게 먼저"를 정하는 것 — 그리고 그 결정은 세 숫자(SLA·429·강등률)로만 검증된다_

> **이 글에서 하는 일**: 외부 API도 GPU도 없이 노트북에서 **0.02초**에 도는 멀티테넌트 게이트웨이 시뮬레이터(표준 라이브러리만)로, 테넌트 5개·워커 8개짜리 클러스터에 90초간 **1,785건**을 흘려보냅니다. 정상 부하는 용량의 **58%**인데, 야간 배치 버스트(25~45초, ×25)와 상담봇 피크(30~50초, ×2.3)가 겹치면 **183%**가 됩니다. 다섯 가지 구성을 같은 트래픽으로 통과시킨 결과입니다.
>
> - **A. 무제한 FIFO**: 완료율 **100%**인데 상담봇 p95 **11,462ms**, SLA **0/3**. 전원이 같이 느려집니다.
> - **B. 고정 쿼터**: SLA **3/3**로 깔끔해 보이지만, **429가 532건(29.8%)**, 완료율 **71.5%**, 가동률 **58.0%**. 요청을 버려서 지킨 것입니다.
> - **C. 가중 공정 큐**: 429 **0건**, 완료율 **100%**, SLA **2/3**. 대신 배치 p95가 **28,560ms**로 늘어납니다 — 지연을 지불할 수 있는 쪽이 지불합니다.
> - **D. C + 우아한 강등**: 대기 800ms를 넘긴 대형 모델 요청을 소형 모델로 강등 → 상담봇 p95 **1,127ms**, SLA **3/3**, 강등 **76건(4.3%)**.
> - **E. D + 피크 스케일아웃**: 워커 8→10대(+25% 비용) → 상담봇 p95 **755ms**, 강등 **0건**, 가동률 **64.8%**.
>
> 결론은 이렇습니다. **"GPU 더 사야 하나요?"의 답은 증설이 아니라 순서입니다.** 큐잉·강등·지연을 다 써 보고도 숫자가 안 되면, 그때 증설이 마지막 카드입니다.

---

## 🍳 일상 비유: 주방 하나, 배달 주문 다섯 집

작은 식당 주방 하나에 배달 앱 다섯 집이 주문을 넣는다고 해 보세요. 조리대는 8칸입니다.

### 1. 선착순(FIFO) — 주문 들어온 순서대로
가장 공정해 보이고, 가장 나쁩니다. 옆 동네 회사가 회식 김밥 **300줄**을 한꺼번에 넣으면, 그 뒤에 들어온 **김치찌개 1인분**도 300줄이 다 나갈 때까지 기다립니다. 주방은 100% 바쁘고, 주문은 100% 처리됩니다. 그런데 **한 명도 만족하지 못합니다.** 오늘 실습 A 구성이 정확히 이 모습입니다 — 완료율 100%, 전원 p95 11초.

### 2. 고정 쿼터 — 단골마다 하루 주문량 계약
"이 집은 하루 60그릇까지"처럼 미리 양을 정합니다. 회식 주문이 몰려도 다른 집은 안전합니다. 그런데 두 가지가 망가집니다. 첫째, **주방이 비는데도 "오늘은 안 됩니다"라고 돌려보내는 시간**이 생깁니다(오늘 실습에서 가동률 58%, 429 29.8%). 둘째, **쿼터 안에서는 여전히 선착순**이라, 쿼터를 꽉 채운 단체 주문 하나가 그 집의 다른 주문까지 밀어냅니다.

### 3. 가중 공정 큐 — 집별 바구니에 나눠 담고, 한 그릇씩 돌아가며
주문을 **집별 바구니**에 나눠 담고, 조리대가 비면 "가장 뒤처진 집"의 바구니에서 하나를 꺼냅니다. 회식 집은 바구니에 300개가 쌓여 있어도 **한 번에 한 칸만** 가져갑니다. 그래서 김치찌개는 바로 나가고, 회식 김밥은 저녁 늦게까지 이어집니다. **주문을 버리지 않고(429 0건), 순서만 바꾸는 것**이 핵심입니다.

### 4. 우아한 성능 저하 — 바쁠 때는 간단 메뉴로
피크에 김치찌개 주문이 3배로 몰리면, 3번 방식으로도 손님이 기다립니다. 이때 "지금은 정성껏 끓이면 4분, 간단 버전이면 1분 걸리는데 어느 쪽으로 드릴까요"를 **자동으로 정하는 규칙**이 강등입니다. 답의 질은 조금 떨어지지만 **기다림은 4분의 1**이 됩니다. 오늘 실습에서 상담봇 p95가 3,615ms에서 1,127ms로 내려간 이유입니다.

### 5. 보조 주방장 부르기 — 스케일아웃
돈으로 푸는 방법입니다. 피크가 **예고되어 있을 때**(캠페인 발송, 월말 마감)는 이게 가장 깔끔합니다. 대신 조리대를 25% 늘리면 **평소에는 65%만 씁니다** — 그게 인프라 비용입니다.

---

## 🎯 왜 SA 면접과 고객 PoV에서 이게 핵심인가

### 1. "GPU 더 사야 하나요?"는 성능 질문이 아니라 배분 질문이다
고객이 던지는 증설 요구의 상당수는 **노이지 네이버(noisy neighbor)** 입니다. 대시보드에는 GPU 사용률이 60%로 찍히는데 특정 팀만 느립니다. SA가 여기서 "증설하시죠"라고 답하면 예산만 쓰고 다음 달에 같은 질문을 다시 받습니다. 순서대로 물어야 합니다. **① 대기열이 공정한가 ② 강등으로 버틸 수 있는가 ③ 미룰 수 있는 일을 피크에 돌리고 있지 않은가 ④ 그래도 안 되면 증설.** 오늘 실습은 이 네 단계를 숫자로 나눠 보여줍니다.

### 2. SLA를 '완료된 요청'으로만 재면 반드시 속는다
B 구성이 오늘의 함정입니다. SLA **3/3**, 상담봇 p95 **443ms** — 표만 보면 최고입니다. 그런데 **429가 532건**, 완료율 71.5%, 가동률 58%입니다. 사용자 5명 중 1명 이상이 에러 화면을 봤고, 클러스터는 절반이 놀았습니다. **p95는 성공한 요청만 세기 때문에, 버린 요청은 통계에서 사라집니다.** 그래서 SLA는 반드시 **처리율(또는 429율)·강등률과 세트**로 봐야 합니다. 이건 면접에서 "SLA 몇 초입니까?"라는 질문에 **"p95 1.5초, 429 0.1% 이하, 강등 5% 이하"** 세 숫자로 답하는 습관으로 이어집니다.

### 3. 429와 큐는 같은 것이 아니다
쿼터 초과를 **429로 즉시 거절**하면 지연은 안 늘지만, 클라이언트가 재시도하면 **트래픽이 증폭**됩니다(backoff·jitter 없는 재시도는 장애를 키웁니다). 반대로 **큐에 넣으면** 지연으로 흡수되고 사용자는 "느린 답"을 받습니다. 어느 쪽이 나쁜지는 **업무**가 정합니다. 결제 승인·에이전트 도구 호출은 늦으면 의미가 없으니 빠른 실패가 낫고, 문서 요약·리포트는 30초 늦어도 됩니다. 그래서 게이트웨이 정책은 **테넌트별로 '기다릴 수 있는 시간'을 계약값으로 받는 것**에서 시작합니다.

### 4. 실제 제품에서는 이 기능이 어디에 있나
개념만 알면 제품 이름 앞에서 흔들립니다. 정리하면 이렇습니다.
- **클라우드 API 계층**: 배포·프로젝트 단위로 **TPM(분당 토큰)·RPM(분당 요청) 쿼터**를 두고, 초과 시 429와 `Retry-After`를 돌려줍니다. 프로비저닝된 처리량(전용 용량)을 사면 그 쿼터가 예약됩니다.
- **셀프호스팅 계층**: Kubernetes 위에서 **우선순위 클래스·쿼터·동시성 상한**으로 테넌트를 격리하고(예: Kueue 같은 배치 큐잉), 추론 서버(KServe/vLLM)는 큐 대기와 배치를 담당합니다. 06편의 continuous batching과 **다른 층**입니다 — 하나는 GPU 안쪽, 하나는 GPU 앞입니다.
- **게이트웨이 계층**: 위 둘을 하나의 정책 언어로 감싸 테넌트별 가중치·쿼터·강등 규칙을 걸고, 요청마다 **어느 테넌트·어느 모델·강등 여부**를 로그로 남깁니다.

---

## 💻 5분 파이썬 실습: 다섯 구성으로 SLA·429·강등률을 동시에 재기

외부 패키지 없이 표준 라이브러리만 씁니다. 이산 사건 시뮬레이션(heap 기반)이라 90초 트래픽을 **0.02초**(파이썬 실행 포함)에 계산합니다. 시드는 고정(20261218)이라 **누가 언제 돌려도 같은 숫자**가 나옵니다. 모델 품질은 확률로 흉내 내지 않고, "대형 모델 400ms / 소형 모델 120ms"라는 **용량 차이만** 결정론적으로 모델링했습니다.

> **체감 포인트**: 코드를 읽기 전에 이 순서만 기억하세요. `pick()`이 **누구를 먼저 조리대에 올릴지** 정하고, `simulate()`가 그 결과를 시간으로 쌓습니다. 정책을 바꾸는 것은 세 줄이고, 바뀌는 것은 p95·429·강등률입니다.

```python
"""멀티테넌트 AI 게이트웨이 시뮬레이터 (표준 라이브러리만). 실행: python3 gateway_sim.py"""
import heapq
import random
from collections import deque
from dataclasses import dataclass

SEED = 20261218
SIM_MS = 90_000
WARMUP_MS = 8_000
WORKERS = 8
TIER_MS = {"large": 400.0, "small": 120.0}
DEGRADE_AFTER_MS = 800.0


@dataclass
class Tenant:
    name: str
    tier: str
    rpm: float
    weight: float
    sla_ms: int
    quota_rpm: float
    burst: tuple = None      # (시작ms, 끝ms, 배수)
    degrade: bool = False    # 강등 허용(인터랙티브)


@dataclass
class Req:
    tid: int
    tenant: Tenant
    arrive: float
    tier: str
    tag: float = 0.0


TENANTS = [
    Tenant("상담봇", "large", 420, 6.0, 1_500, 500,
           burst=(30_000, 50_000, 2.3), degrade=True),
    Tenant("사내검색", "small", 300, 4.0, 2_000, 350, degrade=True),
    Tenant("문서요약배치", "large", 40, 1.0, 60_000, 300, burst=(25_000, 45_000, 25.0)),
    Tenant("마케팅카피", "large", 90, 2.0, 2_500, 120, degrade=True),
    Tenant("실험노트북", "small", 180, 1.0, 60_000, 60),
]

CONFIGS = ["A. 무제한 FIFO", "B. 고정 쿼터", "C. 가중 공정 큐", "D. C + 강등", "E. D + 피크 스케일아웃"]
FIFO_CFGS = ("A. 무제한 FIFO", "B. 고정 쿼터")
DEGRADE_CFGS = ("D. C + 강등", "E. D + 피크 스케일아웃")


def arrivals(tenants):
    ev, seq = [], 0
    for i, tn in enumerate(tenants):
        rng = random.Random(SEED + i)
        t = 0.0
        while True:
            rate = tn.rpm / 60_000.0
            if tn.burst and tn.burst[0] <= t < tn.burst[1]:
                rate *= tn.burst[2]
            t += rng.expovariate(rate)
            if t >= SIM_MS:
                break
            seq += 1
            ev.append((t, seq, tn))
    ev.sort()
    return ev


def simulate(cfg, tenants):
    workers = 10 if cfg.startswith("E") else WORKERS
    fifo = deque()
    q = {tn.name: deque() for tn in tenants}
    tag = {tn.name: 0.0 for tn in tenants}
    vtime = 0.0
    bucket = {tn.name: tn.quota_rpm / 60.0 for tn in tenants}
    last = {tn.name: 0.0 for tn in tenants}
    free = [0.0] * workers
    inbox = arrivals(tenants)
    heap = [(t, s, tn) for t, s, tn in inbox]
    heapq.heapify(heap)
    done, rejected = [], {}
    dispatched_ms = 0.0
    tid = 0

    def pick(now):
        nonlocal vtime
        if cfg in FIFO_CFGS:
            return fifo.popleft()
        best, best_tag = None, None
        for tn in tenants:
            if q[tn.name]:
                h = q[tn.name][0]
                if best_tag is None or h.tag < best_tag:
                    best, best_tag = h, h.tag
        if best is None:
            return None
        vtime = max(vtime, best_tag)
        return q[best.tenant.name].popleft()

    def queue_empty():
        if cfg in FIFO_CFGS:
            return not fifo
        return not any(q[tn.name] for tn in tenants)

    def push(req):
        if cfg in FIFO_CFGS:
            fifo.append(req)
            return
        tn = req.tenant
        req.tag = max(tag[tn.name], vtime) + TIER_MS[req.tier] / tn.weight
        tag[tn.name] = req.tag
        q[tn.name].append(req)

    dispatch = []
    while heap or dispatch or not queue_empty():
        if not heap and not dispatch:
            break
        tnxt = heap[0][0] if heap else float("inf")
        tdone = dispatch[0][0] if dispatch else float("inf")
        if tnxt <= tdone:
            now, _, tn = heapq.heappop(heap)
            tid += 1
            req = Req(tid, tn, now, tn.tier)
            if cfg == "B. 고정 쿼터":
                bucket[tn.name] = min(tn.quota_rpm / 60.0,
                                      bucket[tn.name] + (now - last[tn.name]) * tn.quota_rpm / 60_000.0)
                last[tn.name] = now
                if bucket[tn.name] < 1.0:
                    rejected[tn.name] = rejected.get(tn.name, 0) + 1
                    continue
                bucket[tn.name] -= 1.0
            push(req)
        else:
            now, _, req = heapq.heappop(dispatch)
            heapq.heappush(free, now)
            if req.arrive >= WARMUP_MS:
                done.append((req.tenant.name, now - req.arrive,
                             req.tier != req.tenant.tier))
        while free and free[0] <= now and not queue_empty():
            req = pick(now)
            if req is None:
                break
            heapq.heappop(free)
            served = req.tier
            if cfg in DEGRADE_CFGS and req.tenant.degrade and served == "large" \
                    and now - req.arrive > DEGRADE_AFTER_MS:
                served = "small"
            svc = TIER_MS[served]
            if now >= WARMUP_MS:
                dispatched_ms += svc
            heapq.heappush(dispatch, (now + svc, req.tid, Req(req.tid, req.tenant, req.arrive, served)))
    return done, rejected, dispatched_ms, workers


def pc(x, n):
    return 100.0 * x / n if n else 0.0


def p95(xs):
    s = sorted(xs)
    return s[min(len(s) - 1, int(round(0.95 * (len(s) - 1))))]


if __name__ == "__main__":
    inbox = arrivals(TENANTS)
    dem = {}
    for t, _, tn in inbox:
        if t >= WARMUP_MS:
            dem[tn.name] = dem.get(tn.name, 0) + 1
    total = sum(dem.values())
    print(f"테넌트 5개 · 워커 {WORKERS}개 · {SIM_MS/1000:.0f}초 시뮬레이션(웜업 {WARMUP_MS/1000:.0f}초 제외)")
    def load(mult_burst):
        w = 0.0
        for tn in TENANTS:
            m = 1.0
            if tn.burst:
                m = tn.burst[2] if mult_burst else 1.0
            w += tn.rpm / 60_000.0 * m * TIER_MS[tn.tier]
        return pc(w, WORKERS)
    print(f"정상 부하 = 용량의 {load(False):.0f}%, 배치 버스트(25~45초 ×25)와 상담봇 피크(30~50초 ×2.3)가 겹치면 {load(True):.0f}%")
    print(f"총 도착 {total}건\n")
    for cfg in CONFIGS:
        done, rej, busy, workers = simulate(cfg, TENANTS)
        by = {}
        for name, lat, deg in done:
            by.setdefault(name, {"lat": [], "deg": 0})
            by[name]["lat"].append(lat)
            by[name]["deg"] += deg
        slas = sum(1 for tn in TENANTS if tn.sla_ms <= 5_000
                   and p95(by.get(tn.name, {"lat": [0]})["lat"]) <= tn.sla_ms)
        n_sla = sum(1 for tn in TENANTS if tn.sla_ms <= 5_000)
        print(f"{cfg}")
        print(f"  완료 {len(done):4d}건({pc(len(done), total):5.1f}%) | 429 {sum(rej.values()):4d}건"
              f"({pc(sum(rej.values()), total):5.1f}%) | 강등 {sum(v['deg'] for v in by.values()):4d}건"
              f"({pc(sum(v['deg'] for v in by.values()), sum(len(v['lat']) for v in by.values())):5.1f}%) | "
              f"가동률 {pc(busy, workers*(SIM_MS-WARMUP_MS)):5.1f}% | SLA {slas}/{n_sla} | 워커 {workers}")
        for tn in TENANTS:
            lat = by.get(tn.name, {"lat": []})["lat"]
            print(f"    {tn.name:8s} {len(lat):4d}/{dem[tn.name]:4d} | p95 {p95(lat) if lat else 0:6.0f}ms"
                  f" | 평균 {sum(lat)/len(lat) if lat else 0:6.0f}ms"
                  f" | 거절 {rej.get(tn.name,0):3d} | 강등 {by.get(tn.name,{'deg':0})['deg']:3d}")
        print()
```

### 실제 실행 결과

```
테넌트 5개 · 워커 8개 · 90초 시뮬레이션(웜업 8초 제외)
정상 부하 = 용량의 58%, 배치 버스트(25~45초 ×25)와 상담봇 피크(30~50초 ×2.3)가 겹치면 183%
총 도착 1785건

A. 무제한 FIFO
  완료 1785건(100.0%) | 429    0건(  0.0%) | 강등    0건(  0.0%) | 가동률  81.1% | SLA 0/3 | 워커 8
    상담봇       753/ 753 | p95  11462ms | 평균   4353ms | 거절   0 | 강등   0
    사내검색      416/ 416 | p95  10970ms | 평균   3404ms | 거절   0 | 강등   0
    문서요약배치    260/ 260 | p95  10449ms | 평균   5324ms | 거절   0 | 강등   0
    마케팅카피     121/ 121 | p95  11149ms | 평균   3156ms | 거절   0 | 강등   0
    실험노트북     235/ 235 | p95  11131ms | 평균   3142ms | 거절   0 | 강등   0

B. 고정 쿼터
  완료 1276건( 71.5%) | 429  532건( 29.8%) | 강등    0건(  0.0%) | 가동률  58.0% | SLA 3/3 | 워커 8
    상담봇       601/ 753 | p95    443ms | 평균    406ms | 거절 152 | 강등   0
    사내검색      403/ 416 | p95    147ms | 평균    125ms | 거절  13 | 강등   0
    문서요약배치    112/ 260 | p95    441ms | 평균    408ms | 거절 148 | 강등   0
    마케팅카피      98/ 121 | p95    430ms | 평균    406ms | 거절  29 | 강등   0
    실험노트북      62/ 235 | p95    151ms | 평균    125ms | 거절 190 | 강등   0

C. 가중 공정 큐
  완료 1785건(100.0%) | 429    0건(  0.0%) | 강등    0건(  0.0%) | 가동률  81.1% | SLA 2/3 | 워커 8
    상담봇       753/ 753 | p95   3615ms | 평균   1192ms | 거절   0 | 강등   0
    사내검색      416/ 416 | p95    256ms | 평균    157ms | 거절   0 | 강등   0
    문서요약배치    260/ 260 | p95  28560ms | 평균  18047ms | 거절   0 | 강등   0
    마케팅카피     121/ 121 | p95    873ms | 평균    545ms | 거절   0 | 강등   0
    실험노트북     235/ 235 | p95    409ms | 평균    212ms | 거절   0 | 강등   0

D. C + 강등
  완료 1785건(100.0%) | 429    0건(  0.0%) | 강등   76건(  4.3%) | 가동률  77.8% | SLA 3/3 | 워커 8
    상담봇       753/ 753 | p95   1127ms | 평균    641ms | 거절   0 | 강등  76
    사내검색      416/ 416 | p95    258ms | 평균    153ms | 거절   0 | 강등   0
    문서요약배치    260/ 260 | p95  22621ms | 평균  13703ms | 거절   0 | 강등   0
    마케팅카피     121/ 121 | p95    807ms | 평균    509ms | 거절   0 | 강등   0
    실험노트북     235/ 235 | p95    407ms | 평균    189ms | 거절   0 | 강등   0

E. D + 피크 스케일아웃
  완료 1785건(100.0%) | 429    0건(  0.0%) | 강등    0건(  0.0%) | 가동률  64.8% | SLA 3/3 | 워커 10
    상담봇       753/ 753 | p95    755ms | 평균    480ms | 거절   0 | 강등   0
    사내검색      416/ 416 | p95    211ms | 평균    136ms | 거절   0 | 강등   0
    문서요약배치    260/ 260 | p95  13497ms | 평균   8733ms | 거절   0 | 강등   0
    마케팅카피     121/ 121 | p95    654ms | 평균    457ms | 거절   0 | 강등   0
    실험노트북     235/ 235 | p95    326ms | 평균    160ms | 거절   0 | 강등   0
```

읽는 법은 세 줄입니다. **`429`** 는 거절된 요청, **`강등`** 은 소형 모델로 답한 요청, **`가동률`** 은 워커가 실제로 일한 시간 비율입니다. `SLA`는 대화형 테넌트 3곳(상담봇 1.5초·사내검색 2초·마케팅 2.5초, p95 기준)의 충족 수입니다.

| 구성 | 완료율 | 429 | 강등 | 가동률 | SLA | 상담봇 p95 | 배치 p95 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **A. 무제한 FIFO** | 100.0% | 0 | 0 | 81.1% | **0/3** | **11,462ms** | 10,449ms |
| **B. 고정 쿼터** | **71.5%** | **532 (29.8%)** | 0 | **58.0%** | 3/3 | 443ms | 441ms |
| **C. 가중 공정 큐** | 100.0% | 0 | 0 | 81.1% | 2/3 | 3,615ms | 28,560ms |
| **D. C + 강등** | 100.0% | 0 | 76 (4.3%) | 77.8% | **3/3** | 1,127ms | 22,621ms |
| **E. D + 스케일아웃** | 100.0% | 0 | **0** | 64.8% | **3/3** | **755ms** | 13,497ms |

### 결과에서 반드시 짚어야 할 5가지

1. **완료율 100%가 좋은 게 아니다(A).** A는 모든 요청을 처리했지만 상담봇 p95가 **11,462ms**입니다. "다 처리했는데 아무도 안 쓴다"가 선착순 큐의 민낯입니다. 그런데도 대시보드에는 **처리량 100%**로 찍힙니다. 지연 분포를 안 보면 이 상태가 성공으로 보입니다.
2. **SLA 3/3은 버린 요청 위에 서 있다(B).** 429 **532건** 중 실험노트북이 **190/235(80.9%)** 를 잃었습니다. 가동률은 **58%** — 클러스터의 40%가 놀았습니다. 쿼터는 **평균**을 자르지만, 남는 용량을 다른 팀에 넘기지는 않습니다. 고정 쿼터의 진짜 비용은 이 **유휴**입니다.
3. **공정 큐는 지연을 '지불할 수 있는 쪽'으로 옮긴다(C).** 429 0건, 완료 100%, 상담봇 3,615ms. 대신 배치 p95가 **28,560ms**로 늘었습니다. 이건 실패가 아니라 **설계**입니다 — 배치는 마감이 밤 6시이고, 챗봇은 1.5초입니다. SA가 고객에게 물어야 할 것은 "누가 얼마나 기다릴 수 있습니까"입니다.
4. **강등은 '품질'을 팔아 '지연'을 산다(D).** 대기 800ms를 넘긴 대형 모델 요청만 소형 모델로 내리자 상담봇 p95가 **3,615ms → 1,127ms**로 내려가고 SLA가 3/3이 됐습니다. 대가는 **76건(4.3%)** — 상담봇 요청 753건 중 **10.1%** 가 작은 모델로 답했습니다. 이 숫자가 곧 **"품질 저하를 어디까지 허용합니까"** 라는 고객과의 협상 카드입니다.
5. **증설은 마지막 카드, 그리고 가장 비싼 카드(E).** 워커를 8→10대로 늘리면(+25% 인프라) 상담봇 p95 **755ms**, 강등 **0건**입니다. 깔끔하지만 평소 가동률이 **64.8%** 로 떨어집니다. 피크가 **예고된** 경우(캠페인·마감)에만 쓰고, 상시로는 D로 버티는 것이 보통의 정답입니다.

### 이 시뮬레이터가 일부러 모델링하지 않은 것

정직하게 남겨 둡니다. 이 코드는 ① **선점(preemption)이 없습니다** — 이미 돌고 있는 400ms 작업은 중간에 끊지 않습니다. ② 용량을 **요청 수**로 셉니다. 실제로는 **토큰 수**가 비용과 시간을 정하므로, 입출력 길이가 들쭉날쭉하면 숫자가 흔들립니다. ③ 대기열에 **상한이 없습니다** — 실제 게이트웨이는 큐가 넘치면 429로 떨어뜨려야 하고, 그 지점이 또 하나의 정책입니다. ④ 캐시 적중·재시도 폭풍·크레딧 소진은 넣지 않았습니다. 그래서 이 숫자는 **"우리 시스템의 예상치"가 아니라 "정책 간의 차이"** 로 읽어야 합니다.

---

## 🛡️ SA 면접 방어 포인트 3가지

### 1. "GPU를 더 사야 할까요?" → 순서를 먼저 말한다
*"증설 전에 세 가지를 확인합니다. ① 대기열이 테넌트 간 공정한가 ② 지연에 민감한 요청만 소형 모델로 강등할 수 있는가 ③ 피크에 돌 필요 없는 배치를 옮길 수 있는가. 이 셋을 적용한 뒤에도 p95가 SLA를 넘으면 증설합니다. 오늘 실습 기준으로 ①②만으로 SLA 0/3 → 3/3이 되고, 증설은 강등률을 0으로 만드는 데 씁니다."* 여기에 **비용 비교**를 붙이면 완성됩니다 — 강등 10%의 품질 손실 vs 상시 25% 인프라 비용.

### 2. "테넌트 격리는 어떻게 보장하나요?" → 격리의 스펙트럼으로 답한다
격리는 **켜고 끄는 스위치가 아니라 사다리**입니다. ① **논리 격리**(가중치·쿼터·동시성 상한, 같은 GPU를 밀집해서 씀 — 싸고 효율적, 이웃 영향 가능) ② **프로세스/네임스페이스 격리**(모델 서버·큐 분리 — 중간) ③ **물리 격리**(전용 GPU·전용 클러스터 — 예측 가능, 비쌈). 기준은 **데이터 등급과 규제**입니다. 개인정보·규제 데이터는 물리 격리, 사내 일반 업무는 논리 격리. 그리고 격리 수준이 올라갈수록 **가동률이 떨어진다**는 비용을 반드시 같이 말합니다 — 오늘 표의 81.1% → 64.8%가 그 축소판입니다.

### 3. "SLA를 뭐라고 약속하시겠어요?" → 세 숫자 + 강등 조항
좋은 답은 한 문장으로 계약서에 들어갈 수 있어야 합니다. *"대화형 API 기준 p95 1.5초, 429율 0.1% 이하, 강등률 5% 이하. 피크 시 강등은 최대 10%까지 허용하고, 강등된 응답에는 이를 표시합니다."* 여기서 **강등 표시**가 실무의 갈림길입니다. 조용히 작은 모델로 답하면 품질 사고가 되고, 표시하면 **계약된 동작**이 됩니다. 그리고 이 세 숫자를 **부하 테스트로 매 배포마다 재측정**한다고 덧붙이면, "우리도 노력합니다"가 아니라 "우리는 측정합니다"가 됩니다.

---

## 📌 오늘의 한 줄 요약

**멀티테넌트 게이트웨이의 일은 성능을 올리는 것이 아니라 "누구에게 먼저"를 정하는 것입니다. 그 결정은 SLA·429율·강등률 세 숫자로만 검증되고, 완료된 요청만 세는 p95는 그중 가장 속기 쉬운 숫자입니다. 증설은 이 셋을 다 써본 뒤의 마지막 카드입니다.**
