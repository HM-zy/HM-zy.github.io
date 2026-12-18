---
title: "[AI SA 실전 09] AI 카나리 배포와 슬라이스 회귀 게이트 — '평균 점수는 올랐는데 환불 챗봇이 망가졌다' 막기"
date: 2026-12-19 08:00:00 +0900
categories: [Project, AI SA 실전]
tags: [CanaryDeployment, ShadowTraffic, RegressionGate, LLMOps, DriftDetection, Rollback, EvalPipeline, SolutionArchitect, AI]
image:
  path: /assets/img/posts/2026-12-19-ai-sa-09-canary-rollout-regression-gate.png
  alt: 빛나는 파란색 트래픽 분배 게이트가 들어오는 큐브를 두 경로로 나누어 90%는 청록색 서버 랙으로, 10%는 산호색 카나리 서버 랙으로 보내고 그 사이에 확대 검사 렌즈와 자동 롤백 스위치가 놓여 있는 3D 일러스트
---

*"새 모델로 바꿨더니 평균 정확도가 84%에서 87%로 올랐습니다! ...어? 그런데 오늘 아침부터 환불 문의 고객들이 전부 이상한 약관 안내를 받고 있는데요?"*

엔터프라이즈 AI 운영(Day-2 Ops)에서 가장 무서운 사고는 **서버가 죽는 장애가 아니라, 대시보드 초록불 속에서 특정 업무만 조용히 망가지는 회귀(Regression)**입니다. 프롬프트 한 줄을 고쳤거나, 더 빠르고 싼 새 모델 스냅샷으로 올렸을 뿐인데 전체 평균 점수는 올라갑니다. 그런데 전체 트래픽의 12%를 차지하는 '환불·약관' 같은 고위험 업무에서만 환각률이 2%에서 24%로 치솟아 있을 수 있습니다.

앞선 편들에서 [RAG 평가](/posts/ai-sa-02-enterprise-rag-evals/)로 오프라인 채점표를 만들고, [멀티테넌트 게이트웨이](/posts/ai-sa-08-multitenant-gateway-fairness/)로 트래픽 순서를 세웠다면, 오늘은 그 게이트웨이 위에서 **새 모델이나 새 프롬프트를 실제 운영에 어떻게 안전하게 갈아끼우는가**를 다룹니다.

![빛나는 파란색 트래픽 분배 게이트가 들어오는 큐브를 두 경로로 나누어 90%는 청록색 서버 랙으로, 10%는 산호색 카나리 서버 랙으로 보내고 그 사이에 확대 검사 렌즈와 자동 롤백 스위치가 놓여 있는 3D 일러스트](/assets/img/posts/2026-12-19-ai-sa-09-canary-rollout-regression-gate.png)
_트래픽을 10%만 나누는 것만으로는 절반의 안전장치다 — '평균'이 아니라 '업무 슬라이스' 단위로 자동 롤백이 걸려야 한다_

> **이 글에서 하는 일**: 외부 API 없이 파이썬 표준 라이브러리만으로 **1,000건의 고객지원 트래픽(4개 업무 슬라이스)**을 흘려보내는 카나리 롤아웃 시뮬레이터를 돌립니다. 새 버전 `v2`는 전체 평균 정확도가 더 높지만, `refund_policy`(전체의 12%)에서만 심각한 회귀가 숨어 있는 상황입니다. 세 가지 배포 전략의 실제 실행 결과입니다.
>
> - **A. 일괄 교체(Big Bang)**: 전체 정확도 **87.0%**, 전체 환각률 **3.6%**로 평균은 좋아 보이지만, 환불·약관 정확도는 **55.3%**·환각률 **20.3%**(오답 **55건**).
> - **B. 평균 점수 게이트(10% 카나리 후 평균 ≥ 84% 통과)**: 카나리 평균을 가볍게 넘겨 **100% 전환**됨 → 환불·약관 정확도 **59.3%**·환각률 **26.0%**(오답 **50건**). **평균 게이트는 12%짜리 치명적 회귀를 막지 못합니다.**
> - **C. 슬라이스 회귀 게이트(10% 카나리 + 슬라이스별 자동 롤백)**: 100건 단계에서 `refund_policy` 회귀를 잡아내 나머지 900건을 `v1`로 자동 복귀 → 전체 환각률 **1.4%**, 환불·약관 정확도 **82.9%**·환각률 **1.6%**(오답 **21건**, A 대비 **61.8% 감소**).

---

## 🍳 일상 비유: 신메뉴 레시피 교체 3단계

인기 있는 분식집이 떡볶이 소스 레시피를 `v2`로 바꾸려고 합니다. 손님 100명 중 88명은 보통 맛을 시키고, 12명은 알레르기·저염식 특별 주문을 합니다.

### 1. 일괄 교체(Big Bang) — 오늘부터 전 메뉴 v2로!
개점과 동시에 모든 냄비를 새 소스로 바꿉니다. 보통 맛 손님들은 "더 맛있어졌다"고 칭찬합니다(전체 평점 상승). 하지만 특별 주문 12명의 음식에는 새 소스 속 견과류가 들어가서 **전부 컴플레인**이 들어옵니다. 이미 하루 장사가 끝난 뒤에야 알게 됩니다.

### 2. 평균 점수 게이트 — 10명만 먼저 주고 전체 별점 보기
"오늘은 선착순 10명에게만 새 소스를 내어드리고, 평균 별점이 4.2점 이상이면 점심부터 전체 교체하자." 언뜻 안전해 보입니다. 그런데 10명 중 9명이 보통 맛 손님이고 1명만 특별 주문 손님이라면? 9명이 5점을 주고 1명이 1점을 줘도 **평균은 4.6점**입니다. 게이트는 "합격!"을 외치고, 오후 내내 특별 주문 손님들에게 문제가 그대로 나갑니다.

### 3. 섀도우 + 카나리 + 슬라이스 게이트 — 주방 뒤에서 먼저 맛보고, 메뉴별로 커트라인 걸기
가장 안전한 식당은 두 가지를 더 합니다.
- **섀도우(Shadow) 테스트**: 손님에게는 기존 `v1` 음식을 내보내면서, 주방 한쪽에서 똑같은 주문표로 `v2`도 몰래 한 그릇 만들어 맛을 비교합니다. 손님 피해는 **0건**입니다.
- **슬라이스(Slice)별 자동 롤백**: 실제 10% 카나리 손님에게 내보낼 때도 "전체 평균"이 아니라 **"보통 맛 별점도 유지되고, 특별 주문 별점도 5%p 이상 안 떨어져야 통과"**처럼 **업무 그룹별 커트라인**을 겁니다. 특별 주문에서 한 번이라도 경고등이 켜지면, 주방장이 눈치채기 전에 스위치가 자동으로 `v1`으로 돌아갑니다.

---

## 🧱 SA가 설계하는 3단 AI 배포 파이프라인

실제 엔터프라이즈 환경에서 모델 버전 업그레이드(예: `Llama-3.1` → `3.3`, 혹은 시스템 프롬프트 개편)를 할 때 SA는 게이트웨이 뒤에 다음 3단 파이프라인을 제안합니다.

1. **오프라인 골든셋 평가(CI Gate)**: 배포 전 사내 검증 데이터셋 200~500건에 대해 정확도·형식(JSON)·환각률을 먼저 통과시킵니다([02편 Evals 참고](/posts/ai-sa-02-enterprise-rag-evals/)).
2. **섀도우 트래픽(Shadow / Mirroring, 노출 0%)**: 실제 운영 요청을 게이트웨이가 복제해 `v2`에도 비동기로 보냅니다. 응답은 버리되 **지연 시간, 토큰 비용, LLM-as-a-Judge 점수**만 수집해 분포 차이(Drift)를 확인합니다. 단, 외부 DB를 바꾸는 Tool Call이나 결제 에이전트에는 읽기 전용(Dry-run) 샌드박스에서만 써야 합니다.
3. **카나리 롤아웃 + 슬라이스 회귀 게이트(Canary 5%→25%→100%)**: 실제 트래픽 일부를 `v2`로 보내되, **고위험 인텐트(환불, 약관, 보안, 결제)**를 별도 슬라이스로 쪼개 **단 한 슬라이스라도 기준을 깨면 즉시 `v1`으로 자동 롤백**합니다.

---

## 💻 5분 파이썬 실습: 평균 게이트 vs 슬라이스 회귀 게이트

아래 코드는 외부 패키지 없이 표준 라이브러리만 사용하며, 노트북에서 바로 실행해 **왜 평균 점수 기반 카나리가 실패하고 슬라이스 게이트가 필요한지** 숫자로 확인할 수 있습니다.

```python
import random

random.seed(42)

# 4개 업무 슬라이스 정의 (refund_policy만 v2에서 심각한 회귀 발생)
SLICES = {
    "general_faq":   {"weight": 0.48, "v1_acc": 0.85, "v2_acc": 0.92, "v1_hall": 0.02, "v2_hall": 0.01},
    "order_status":  {"weight": 0.25, "v1_acc": 0.88, "v2_acc": 0.93, "v1_hall": 0.01, "v2_hall": 0.01},
    "tech_trouble":  {"weight": 0.15, "v1_acc": 0.76, "v2_acc": 0.86, "v1_hall": 0.03, "v2_hall": 0.02},
    "refund_policy": {"weight": 0.12, "v1_acc": 0.91, "v2_acc": 0.58, "v1_hall": 0.02, "v2_hall": 0.24},
}

def sample_requests(n=1000):
    names = list(SLICES.keys())
    weights = [SLICES[k]["weight"] for k in names]
    return random.choices(names, weights=weights, k=n)

def eval_request(slice_name, version):
    cfg = SLICES[slice_name]
    ok = random.random() < cfg[f"{version}_acc"]
    hall = random.random() < cfg[f"{version}_hall"]
    return ok, hall

def run_policy(requests, mode):
    n = len(requests)
    ok_cnt = hall_cnt = refund_ok = refund_tot = refund_hall = 0
    rolled_back = False

    if mode == "big_bang":
        for s in requests:
            ok, hall = eval_request(s, "v2")
            ok_cnt += ok
            hall_cnt += hall
            if s == "refund_policy":
                refund_tot += 1
                refund_ok += ok
                refund_hall += hall
        return {
            "mode": "A. 일괄 교체(Big Bang)",
            "v2_share": "100%",
            "total_acc": round(ok_cnt / n * 100, 1),
            "total_hall": round(hall_cnt / n * 100, 1),
            "refund_acc": round(refund_ok / refund_tot * 100, 1),
            "refund_hall": round(refund_hall / refund_tot * 100, 1),
            "bad_refund": refund_tot - refund_ok,
        }

    # 1단계: 10% 카나리 (앞 100건)
    canary_n = int(n * 0.10)
    stats = {k: {"ok": 0, "hall": 0, "tot": 0} for k in SLICES}

    for s in requests[:canary_n]:
        ok, hall = eval_request(s, "v2")
        ok_cnt += ok
        hall_cnt += hall
        stats[s]["tot"] += 1
        stats[s]["ok"] += ok
        stats[s]["hall"] += hall
        if s == "refund_policy":
            refund_tot += 1
            refund_ok += ok
            refund_hall += hall

    canary_avg = sum(v["ok"] for v in stats.values()) / canary_n

    if mode == "avg_gate":
        rolled_back = not (canary_avg >= 0.84)
    elif mode == "slice_gate":
        breach = False
        for k, st in stats.items():
            if st["tot"] == 0:
                continue
            s_acc = st["ok"] / st["tot"]
            s_hall = st["hall"] / st["tot"]
            # 어느 슬라이스든 v1 대비 정확도 -5%p 초과 하락 또는 환각률 5% 초과 시 롤백
            if (SLICES[k]["v1_acc"] - s_acc) > 0.05 or s_hall > 0.05:
                breach = True
                break
        rolled_back = breach

    ver = "v1" if rolled_back else "v2"
    for s in requests[canary_n:]:
        ok, hall = eval_request(s, ver)
        ok_cnt += ok
        hall_cnt += hall
        if s == "refund_policy":
            refund_tot += 1
            refund_ok += ok
            refund_hall += hall

    return {
        "mode": "B. 평균 점수 게이트" if mode == "avg_gate" else "C. 슬라이스 회귀 게이트",
        "v2_share": "10% (롤백)" if rolled_back else "100%",
        "total_acc": round(ok_cnt / n * 100, 1),
        "total_hall": round(hall_cnt / n * 100, 1),
        "refund_acc": round(refund_ok / refund_tot * 100, 1),
        "refund_hall": round(refund_hall / refund_tot * 100, 1),
        "bad_refund": refund_tot - refund_ok,
    }

reqs = sample_requests(1000)
for m in ["big_bang", "avg_gate", "slice_gate"]:
    print(run_policy(reqs, m))
```

### 실행 결과 해석
같은 1,000건(`refund_policy` 123건 포함)에서 **평균 점수 게이트(B)**는 전체 평균이 기준(84%)을 넘자 그대로 100% 전환해 버려 환불 오답이 **50건**, 환불 환각률이 **26.0%**까지 치솟습니다. 반면 **슬라이스 회귀 게이트(C)**는 카나리 100건 구간에서 `refund_policy`의 회귀를 즉시 포착해 나머지 900건을 `v1`으로 되돌렸고, 환불 오답을 **21건**으로, 전체 환각률을 **1.4%**로 방어했습니다.

---

## 🎯 SA 면접 방어 포인트 3가지

### 1. "새 모델 성능이 벤치마크상 더 좋은데 왜 바로 못 바꾸나요?"
> *"벤치마크와 전체 평균 점수는 소수 고위험 도메인의 회귀를 가립니다(Simpson's Paradox). 그래서 오프라인 골든셋 통과 후에도 섀도우 트래픽(노출 0%)으로 레이턴시와 스키마 준수율을 보고, 카나리 단계에서는 반드시 업무 슬라이스별 회귀 게이트와 자동 롤백을 걸어 점진 전환합니다."*

### 2. "섀도우 트래픽을 쓸 때 주의할 점은 무엇인가요?"
> *"두 가지입니다. 첫째, 읽기 전용 응답은 그냥 복제하면 되지만, **외부 상태를 바꾸는 에이전트(DB 수정·메일 발송·결제)를 그대로 미러링하면 이중 실행 사고**가 납니다. 액션 레이어는 Mock/Dry-run으로 막아야 합니다. 둘째, 같은 GPU 클러스터에 섀도우 트래픽을 두 배로 태우면 운영 SLA가 밀릴 수 있으므로, [08편 게이트웨이](/posts/ai-sa-08-multitenant-gateway-fairness/)에서 섀도우 요청을 최하위 우선순위(Best-effort)로 분리해야 합니다."*

### 3. "롤백 기준은 무엇으로 잡아야 하나요?"
> *"지연 시간(p95)이나 HTTP 5xx 같은 인프라 지표만으로는 LLM 회귀를 못 잡습니다. **① JSON/스키마 파싱 실패율 ② 가드레일 차단율 급증 ③ 고위험 슬라이스별 Judge 점수 하락 ④ 사용자 부정 피드백/재질문 비율** 네 가지를 5~15분 윈도우로 감시해, 하나라도 임계치를 넘기면 사람의 개입 없이 게이트웨이가 즉시 이전 버전으로 트래픽을 되돌리게 설계합니다."*
