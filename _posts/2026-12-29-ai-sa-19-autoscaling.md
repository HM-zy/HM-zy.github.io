---
title: "[AI SA 실전 19] LLM 서빙 오토스케일링 — GPU 사용률은 왜 거짓말을 하나? 큐·KV 캐시로 스케일하고 콜드스타트를 이기는 법"
date: 2026-12-29 08:00:00 +0900
categories: [Project, AI SA 실전]
tags: [Autoscaling, vLLM, KEDA, HPA, KVCache, QueueDepth, TTFT, ScaleToZero, ColdStart, OpenShiftAI, KServe, LLMInference, FinOps, SolutionArchitect, AI]
image:
  path: /assets/img/posts/2026-12-29-ai-sa-19-autoscaling.png
  alt: 왼쪽 원형 계기판은 바늘이 빨간 구간 끝에 꽂혀 있고, 가운데 GPU 모양 스토브 위 로봇 셰프들이 큐브를 조리하며 옆 투명 원통에는 파란 KV 캐시 액체가 가득 차 있고, 앞 레드 로프 뒤 컨베이어에 대기 큐브가 줄 서 있고, 오른쪽 유리 돔 주방 포드들 중 몇 개는 불이 켜져 있고 하나는 모래시계 옆에서 부풀어 오르는 로딩 캡슐 안에 있으며 위 알람시계가 아래 줄 포드들을 미리 비추고, 먼 구석 달 아래 꺼진 포드들과 동전 단지가 있는 3D 아이소메트릭 일러스트
---

*"GPU 사용률이 70%만 넘으면 파드를 늘리라고 해서 HPA를 걸었습니다. 그랬더니 요청이 한 자리수인 새벽에도 노드가 6대까지 올라가 있고, 정작 오전 9시에 트래픽이 5배로 뛴 순간에는 새 파드가 90초 동안 로딩만 하다가 그 사이 들어온 요청 100건이 30초씩 기다렸습니다. 대기 큐와 KV 캐시로 바꿨어도 첫 1분은 똑같이 무너지던데 — LLM 서빙 오토스케일링은 대체 어떻게 설계하는 겁니까?"*

[06편 vLLM 서빙 최적화](/posts/ai-sa-06-vllm-serving-optimization/)가 **GPU 한 장 안에서 배치를 키우는 일**(continuous batching·PagedAttention)이었다면, [14편 프리픽스 캐싱](/posts/ai-sa-14-prefix-caching-routing/)은 **KV 캐시를 아껴 TTFT를 줄이는 일**, [17편 GPU 분할](/posts/ai-sa-17-gpu-slicing-openshift-ai/)은 **GPU 한 장을 쪼개 쓰는 일**, [18편 AI 게이트웨이](/posts/ai-sa-18-ai-gateway/)는 **요청 앞단에서 한도와 폴백을 정하는 일**이었습니다. 오늘은 그 다음 질문 — **이 한 장(레플리카)을 몇 장으로 늘리고, 언제 줄이는가**입니다.

핵심을 먼저 말하면 이렇습니다. LLM 서빙 오토스케일링이 어려운 이유는 딱 두 가지입니다. 첫째 **무엇을 보고 스케일할지(시그널)** — GPU 사용률은 답이 아닙니다. continuous batching 엔진은 요청이 하나만 들어와도 스텝마다 커널을 돌리므로 사용률이 거의 99%로 보이고, 메모리도 시작할 때 KV 캐시 몫을 미리 잡아 두어 늘 꽉 차 있습니다. 둘째 **시간** — 새 레플리카는 판단한 순간에 오지 않습니다. 이미지 pull·모델 로드·프로브에 수십 초에서 수 분이 걸리는 동안 들어온 요청은 그 시간만큼 그냥 기다립니다. 그래서 정답은 "**큐와 KV 캐시를 신호로 쓰고, 콜드스타트를 예산으로 계산해 미리 데워 두는 것**"입니다.

![왼쪽 원형 계기판은 바늘이 빨간 구간 끝에 꽂혀 있고, 가운데 GPU 모양 스토브 위 로봇 셰프들이 큐브를 조리하며 옆 투명 원통에는 파란 KV 캐시 액체가 가득 차 있고, 앞 레드 로프 뒤 컨베이어에 대기 큐브가 줄 서 있고, 오른쪽 유리 돔 주방 포드들 중 몇 개는 불이 켜져 있고 하나는 모래시계 옆에서 부풀어 오르는 로딩 캡슐 안에 있으며 위 알람시계가 아래 줄 포드들을 미리 비추고, 먼 구석 달 아래 꺼진 포드들과 동전 단지가 있는 3D 아이소메트릭 일러스트)](/assets/img/posts/2026-12-29-ai-sa-19-autoscaling.png)
_왼쪽 계기판 = GPU 사용률(요리 2개만 해도 바늘이 빨간 구간), 가운데 스토브 옆 파란 원통 = KV 캐시(먼저 차오른다), 앞 레드 로프 뒤 컨베이어 = 대기 큐, 오른쪽 유리 돔 = 레플리카(모래시계 옆 캡슐은 콜드스타트, 알람시계 불빛은 예약 사전 스케일, 달 아래 꺼진 돔은 스케일 투 제로)_

> **이 글에서 하는 일**: GPU·API 없이 파이썬 3 표준 라이브러리만으로 **약 5초**에 도는 vLLM 오토스케일링 시뮬레이터(실험 3개)를 직접 실행하고, 2026년 12월 기준 vLLM·KEDA·Kubernetes·Red Hat OpenShift AI·llm-d 문서와 대조합니다.
>
> - **실험 [1] GPU 사용률은 거짓말을 한다** (8B 모델 1장·KV 32,000토큰, 0.06~1.00 rps × 시드 5개): 처리량 한계가 약 0.78 rps인데 **0.30 rps(한계의 38%)에서 이미 GPU util 88.8% · KV 평균 5.9% · 대기 큐 0.00 · TTFT p95 0.40초**. 0.45 rps(58%)에선 util **98.3%**·KV 14.2%·TTFT p95 0.41초로 아직 40% 여유. 진짜 포화는 **0.80 rps에서 큐 평균 11.64·TTFT p95 70.83초·선점 1,183회**로 터지고 util은 그때도 99.9%입니다. 0.60 rps까지 util 99.8%·TTFT p95 0.42초 — **util을 70% 목표로 HPA를 걸면 한계의 40%도 안 되는 부하에서 스케일이 올라갑니다.**
> - **실험 [2] 오토스케일 정책 5종** (2시간·도착률 0.30 → 1.50(스파이크) → 0.45 → 1.10 → 0.08 rps, 최대 10대·판단 15초·**Ready까지 90초**·scaleDown 안정화 300초, 요청 4,282건): **A GPU 70%** SLA 100%·p95 0.38초지만 **평균 6.5대·784 GPU분·$44.8** / **B 대기 큐 2건/대** SLA 93.6%·p95 26.93초·최악 107.9초·$18.2 / **C 큐+KV 80%** SLA 94.4%·p95 15.86초·$18.3 / **D C+예약 사전 스케일(스파이크 90초 전 3대)** **SLA 100%·p95 0.40초·평균 1.7대·$11.9** / **E C+상시 여유(min 3)** SLA 100%·$20.6.
> - **실험 [3] 콜드스타트와 스케일 투 제로** (하루 3번·1시간씩 0.50 rps, 창당 약 1,800건): **항상 켜둠** 24.00 GPU시간/일·$82.3·SLA 100% / **스케일 투 제로** **3.34 GPU시간/일·$11.4(−86%)**이지만 첫 판단 15초+로드 90초 동안 도착한 **69건(3.8%)이 2초 초과·최악 TTFT 103.9초** / **cron 사전 기동(창 120초 전)** 3.10 GPU시간/일·$10.6·SLA 100%.
> - 실무 설정: KEDA `ScaledObject`(큐+KV 두 트리거)·OpenShift AI `LLMInferenceService` 스케일링 파라미터·도구 비교표, SA 면접 방어 포인트 3가지.

---

## 🍳 일상 비유: "주방의 계기판 세 개, 그리고 새 셰프의 출근 시간"

가게 주방 하나에 화구(GPU)는 하나뿐입니다. 손님 주문(요청)은 한 번에 여러 개를 동시에 올려 조리합니다(continuous batching). 사장님이 오토스케일러입니다.

### 1. 화력 계기판(GPU 사용률)은 "불이 켜져 있었는가"만 말한다

화구 옆 계기판은 **지난 1초 동안 불이 한 번이라도 켜져 있었는지**를 %로 보여 줍니다. 그런데 조리대에 냄비가 하나만 올라가 있어도 불은 거의 계속 켜져 있습니다. 냄비 1개를 끓일 때도, 40개를 한꺼번에 끓일 때도 계기판은 99%입니다. 계기판이 "불이 켜져 있음"을 말하지 "**더 올릴 냄비가 몇 개 남았는가**"를 말해 주지 않기 때문입니다. NVIDIA 문서의 정의도 그대로입니다 — GPU 사용률은 "표본 기간 동안 GPU에서 하나 이상의 커널이 실행되고 있던 **시간의 비율**"입니다.[^3] Red Hat 문서도 "높은 GPU 사용률은 가속기를 효율적으로 쓰고 있다는 뜻일 수도, 포화에 도달했다는 뜻일 수도 있다"고 적습니다.[^4] 메모리 사용률도 마찬가지입니다. vLLM은 시작할 때 `gpu_memory_utilization` 기준으로 KV 캐시를 **미리 통째로 예약**해 두므로, 아무도 안 왔을 때도 메모리는 꽉 차 보입니다.

### 2. 대기 줄(큐)과 물탱크(KV 캐시)

진짜 신호는 주방 안에 있습니다. **대기 줄**은 "재료는 준비됐는데 화구에 못 올라간 주문 수"입니다. 줄이 계속 서 있으면 주문이 처리 속도보다 빨리 들어오는 것이니 화구를 늘릴 때입니다. 하지만 줄은 재료가 **화구에 다 못 올라갈 때까지 0**입니다 — 줄이 10명이 되었을 땐 이미 10명이 늦었습니다.

**KV 캐시**는 조리대 위에 펼쳐 놓은 재료를 담는 **물탱크**입니다. 손님 한 명이 올 때마다 프롬프트 토큰만큼, 토큰을 하나 만들 때마다 1칸씩 물이 찹니다. 탱크가 차면 새 주문은 줄로 돌아가고, 꽉 찬 상태에서 진행 중인 주문이 더 만들 칸이 없으면 **가장 최근에 올린 주문을 재료째 버리고 다시 줄 세웁니다(선점·recompute)**. 물탱크는 줄보다 **먼저** 차오르니 선행 지표입니다. 다만 상한이 100%라서 한 번에 두 배로 늘어날 수 없습니다(아래 산수 참고).

### 3. 새 셰프는 부른다고 바로 오지 않는다 — 콜드스타트 90초

주문이 몰려서 "셰프 한 명 더!"를 외치면, 새 셰프는 출근해서 **오븐 예열·레시피 숙지(모델 다운로드→로드→CUDA 초기화→워밍업)**에 시간이 걸립니다. 이 실습에선 90초를 가정했습니다. 그동안 손님들은 이미 들어와 줄을 서고, 이 **90초+판단 15초 = 최선 105초**가 실험 [2]·[3]의 SLA를 깨는 진짜 범인입니다. 해결책은 셋뿐입니다 — **항상 대기조를 한두 명 더 둔다(상시 여유), 피크 시간을 알고 그 전에 출근시킨다(예약·cron 사전 스케일), 셰프가 더 빨리 준비하게 한다(로컬 모델 캐시·워밍업·sleep mode)**.

---

## 🧱 3분 핵심 개념 3가지

### ① GPU 사용률은 왜 거짓말인가 — 지표의 정의부터

| 지표 | 정의(문서) | LLM 서빙에서 실제 의미 | 오토스케일 입력으로 |
|---|---|---|---|
| **GPU 사용률** | 표본 구간 동안 하나 이상의 커널이 실행되던 시간 비율(표본 1초~1/6초)[^3] | 요청이 1건만 돌아도 거의 100%. "바쁜가"를 말하고 "얼마나 더 받을 수 있나"를 말하지 않는다[^4] | ❌ (상시 포화로 과다 스케일) |
| **GPU 메모리** | 메모리가 읽히거나 쓰이던 시간 비율[^3] / 메모리 점유율 | vLLM이 시작 시 KV 캐시를 미리 예약 → 유휴에도 꽉 차 보인다 | ❌ |
| **CPU** | 코어 사용률 | GPU 작업은 CPU를 거의 안 쓴다 | ❌ |

그래서 vLLM은 `/metrics`(Prometheus 형식)에 **엔진 내부의 상태**를 그대로 노출합니다.[^1][^2]

| 무엇을 보나 | vLLM 지표 | 타입 | 성질 |
|---|---|---|---|
| **대기 큐** | `vllm:num_requests_waiting` (+ `vllm:num_requests_waiting_by_reason`의 `capacity` / `deferred` 레이블) | Gauge | 포화 전까지 0 → 포화 뒤엔 무한히 커짐. `deferred`는 LoRA·KV 전송 등 다른 이유로 밀린 것이라 **`capacity`만 보는 게 정확** |
| **실행 중 배치** | `vllm:num_requests_running` | Gauge | 배치 크기. 한도까진 부하를 따라가고 그 뒤 평평 |
| **KV 캐시** | `vllm:kv_cache_usage_perc` (0~1, 1=100%) | Gauge | **줄보다 먼저 차오르는 선행 지표**. 단 상한이 있어 한 스텝에 ×1.25까지만 |
| **선점** | `vllm:num_preemptions` | Counter | KV가 넘쳐 요청을 되돌린 횟수. 이미 늦은 신호 |
| **지연(TTFT·TPOT·e2e)** | `vllm:time_to_first_token_seconds`, `vllm:inter_token_latency_seconds`, `vllm:request_time_per_output_token_seconds`, `vllm:e2e_request_latency_seconds` | Histogram | 사용자가 느끼는 SLO. 스케일 입력으로는 늦어서 알림용[^2] |

- **복붙 함정 하나**: 2025년 글·예제에는 KV 지표가 `vllm:gpu_cache_usage_perc`라는 이름으로 적혀 있습니다(Red Hat의 2025년 9월 KEDA 글도 이 이름을 후보로 소개합니다[^4]). 현재 `/metrics` 이름은 `vllm:kv_cache_usage_perc`이고[^1][^2] — **대시보드·KEDA 쿼리를 붙이기 전에 `curl :8000/metrics | grep kv_cache`로 이름부터 확인**해야 지표가 0으로 보이는 사고를 막습니다.
- **실험 [1] 표에서 다시 보기** (1장 한계 ≈ 0.78 rps, 0.30 rps = 한계의 38%):

| 도착률(한계 대비) | 처리량 | GPU util | KV 평균 | 대기 큐 평균 | TTFT p95 |
|---|---|---|---|---|---|
| 0.15 rps (19%) | 36 tok/s | 60.7% | 2.3% | 0.00 | 0.41초 |
| **0.30 rps (38%)** | 73 tok/s | **88.8%** | 5.9% | 0.00 | 0.40초 |
| 0.45 rps (58%) | 118 tok/s | **98.3%** | 14.2% | 0.01 | 0.41초 |
| 0.60 rps (77%) | 147 tok/s | 99.8% | 25.0% | 0.02 | 0.42초 |
| 0.70 rps (90%) | 176 tok/s | 99.9% | 48.4% | 0.24 | 0.58초 |
| **0.80 rps (103%)** | 189 tok/s | 99.9% | 76.1% | **11.64** | **70.83초** |

  0.45 rps에서 util은 98.3%인데 **TTFT p95 0.41초·큐 0.01** — 아직 한계의 40%가 남아 있는데 계기판은 이미 빨간불입니다. 반대로 진짜 포화(0.80 rps)의 신호는 util이 아니라 **KV 76%·큐 11.64·TTFT 70.83초·선점 1,183회**가 보여 줍니다.

### ② 컨트롤 루프의 산수 — HPA 공식, 유계 KV vs 무계 큐

오토스케일러는 대부분 HPA(또는 KEDA가 만든 HPA)입니다. 공식은 단순합니다.[^6]

```
desiredReplicas = ceil( currentReplicas × currentMetric / desiredMetric )
```

- **기본값**: HPA는 15초마다 판단(`--horizontal-pod-autoscaler-sync-period`), 비율이 **±10% tolerance** 안이면 안 움직이고, scaleUp 기본은 15초마다 **최대 +100% 또는 +4대**(둘 중 큰 쪽), scaleDown 기본은 **300초 stabilizing window**를 두고 그 사이 가장 큰 권고 밑으로 내리지 않습니다.[^6]
- **KEDA의 역할**: Prometheus 같은 외부 지표를 HPA가 읽을 형태로 바꿔 주는 어댑터입니다. `pollingInterval` 기본 30초, `cooldownPeriod` 기본 300초(단 **0대까지 갈 때만** 적용), `metricType` 기본 `AverageValue`, Prometheus trigger는 `serverAddress`·`query`(벡터/스칼라 **1개**를 반환해야 함)·`threshold`·`activationThreshold`(기본 0)를 받습니다.[^7][^8] **0→1대는 KEDA가 직접, 1→N대는 KEDA가 만들어 둔 HPA가** 합니다.[^7]
- **함정 1 — KV 비율은 유계다**: KV는 0~1이므로 목표 0.80이면 비율이 최대 1/0.8 = 1.25 → **한 스텝에 +25%밖에 못 늘립니다.** 1→2→3→4→5→7→9…(실험 [2]의 C는 이 한계를 체감합니다). 그래서 KV는 "바닥선(floor)"으로 두고, **무계인 큐(또는 게이트웨이 동시성)** 와 `max()`로 묶습니다.[^9] 둘 중 U로 주는 쪽이 이깁니다 — 실험 [2] B(큐만) p95 26.93초 → C(큐+KV) 15.86초.
- **함정 2 — 큐는 적분기다**: 실험이 큐를 "적분기(unbounded)"로 표현한 그대로입니다. 줄이 15초 만에 60건 쌓이면 `desired = ceil(60/2) = 30` — `maxReplicas`가 없으면 폭주합니다. 게다가 HPA 계산에는 **Ready인 파드만** 들어가므로, 새 파드가 로딩 중인 90초 동안 같은 큐가 계속 권고를 밀어 올립니다. → **`maxReplicas`는 "GPU 노드가 실제로 스케줄할 수 있는 수"로 못 박고**, 큐 목표는 "레플리카당 2건" 정도로 낮게, scaleUp 정책으로 배수 한도를 겁니다.[^5][^6]
- **함정 3 — 요청 수는 무게를 무시한다**: 8,192토큰 프롬프트는 512토큰 프롬프트의 **16배 프리필 작업**인데 큐 지표에는 똑같이 1건입니다. llm-d의 실험적 **토큰 인식 오토스케일링**은 prefill 쪽은 `ceil(대기 토큰 ÷ peakPrefillThroughput ÷ threshold)`(대기 토큰을 초 단위 TTFT 예산으로 환산), decode 쪽은 `kv_cache_usage_perc ÷ 0.8`로 계산해 `max(둘)`을 씁니다.[^9] 요청 크기가 들쭉날쭉하면 이 방향으로 가야 합니다.

### ③ 콜드스타트와 스케일 투 제로 — 시간이 진짜 병목이다

- **콜드스타트의 구성**: Red Hat 문서는 "LLM의 콜드스타트는 **파드 스케줄링·이미지 pull·모델 다운로드와 로딩**을 포함하고 큰 모델은 **몇 분**이 걸릴 수 있다"고 적습니다.[^5] GKE 예제는 startupProbe 한도를 10분으로 두고 "10분을 넘으면 파드가 무한 크래시루프에 빠진다"고 경고합니다.[^12] vLLM production-stack 기본값은 startupProbe `initialDelaySeconds 15·periodSeconds 10·failureThreshold 60`으로 약 10분을 허용합니다.[^11] 실습의 **90초는 낙관적인 값**입니다(모델이 노드 로컬 디스크에 캐시돼 있다고 가정).
- **그래서 스케일은 "반응"이 아니라 "예측"이어야 한다**: 실험 [2]에서 D(예약 사전 스케일)만 **SLA 100%·p95 0.40초**를 지켰습니다. 스파이크가 시작되기 90초 전(=로드 시간만큼 전)에 3대를 미리 올렸고, 비용은 C($18.3)보다도 싼 $11.9였습니다 — 무부하 구간(0.08 rps)에 1대만 유지했기 때문입니다. 스파이크 시각을 모르는 서비스라면 E(상시 여유 min 3)가 $20.6로 "SLA 보험료"를 내는 셈입니다.
- **스케일 투 제로(KEDA `idleReplicaCount: 0`)**: OpenShift AI 3.6 문서 기준으로 `idleReplicaCount`는 **`0`만 안정적으로 지원**되고, 트리거가 활성화되면 `0 → minReplicas`로 한 번에 올라간 뒤 HPA가 `minReplicas~maxReplicas`를 봅니다. `cooldownPeriod`는 **300~600초**(0으로 내려갈 때만), `pollingInterval`은 15~30초, `initialCooldownPeriod`는 **모델 로드 시간 이상**으로 두는 걸 권합니다. 또 "콜드스타트를 피하려면 `idleReplicaCount`를 두지 말라"고 명시합니다.[^5] KEDA `activationThreshold`는 "이 값보다 크면 활성"이라는 **엄격한 비교**이고(기본 0이면 0보다 큰 아무 값에나 0→1),[^5][^8] 지표 조회가 3번 연속 실패하면 `fallback.replicas`로 버티되 LLM엔 `currentReplicasIfHigher`(가장 최근에 더 높았던 복제 수)를 권합니다.[^5]
- **0대의 함정 — 파드가 없으면 vLLM 지표도 없다**: `vllm:num_requests_waiting`은 파드의 `/metrics`에서 스크랩합니다. 0대로 내려가면 스크랩할 대상이 사라지므로 **활성화 트리거는 게이트웨이/라우터의 대기(동시성·요청 수)나 큐, cron 같은 파드 밖 지표**여야 합니다([18편 AI 게이트웨이](/posts/ai-sa-18-ai-gateway/)의 로그·카운터, llm-d EPP의 미완료 토큰 같은 지표[^9]). 실험 [3]은 이 "게이트웨이 대기 감지"를 가정했습니다.
- **스케일 다운은 스트림을 끊는 일이다**: 응답이 30초씩 이어지는 요청이 다운 중인 파드에 남아 있으면 SIGTERM과 함께 사라집니다. `preStop` sleep(서비스 엔드포인트에서 빠질 시간) + `terminationGracePeriodSeconds`(예: 120초)로 먼저 빼고 처리 중인 요청은 끝까지 기다립니다. KEDA의 `cooldownPeriod`(300~600초)[^5]와 HPA 안정화 창 300초[^6]도 이 드레인과 함께 봐야 합니다.
- **중간 해법 — vLLM Sleep Mode**: 파드를 죽이지 않고 **Level 1은 가중치를 CPU RAM으로 내리고 KV 캐시를 버리며 GPU 메모리의 90% 이상을 반환**, Level 2는 가중치까지 버립니다. `/sleep`·`/wake_up` HTTP 엔드포인트로 깨우므로 모델을 디스크에서 다시 안 올려도 됩니다.[^13] 같은 모델을 여러 테넌트가 쓰고 간헐적으로 호출이 들어오는 경우의 스케일 투 제로 대안입니다.

---

## 💻 5분 파이썬 실습: vLLM 오토스케일링 랩

외부 패키지·GPU·API 없이 파이썬 3 표준 라이브러리만으로 세 가지 질문에 답합니다. 전체 실행은 약 **5초**, 시드(20261229)가 고정이라 누가 언제 돌려도 같은 숫자가 나옵니다.

1. **GPU 사용률은 거짓말** — 8B 모델 1장(vLLM 방식 continuous batching + KV 캐시·선점 시뮬레이션)에 도착률을 0.06~1.00 rps로 올려 가며 GPU util·KV·큐·TTFT를 잽니다(시드 5개 평균).
2. **오토스케일 정책 5종** — 2시간 트래픽(스파이크 2번)에서 HPA 로직(15초 판단·10% tolerance·×2/틱·300초 안정화)으로 레플리카 수를 조절합니다. 새 파드는 **90초 뒤 Ready**가 됩니다. A GPU 70% / B 큐 2건/대 / C 큐+KV 80% / D C+예약 사전 스케일 / E C+상시 여유(min 3).
3. **콜드스타트와 스케일 투 제로** — 하루 3번 1시간씩 0.50 rps가 오는 내부 도구를 항상 켜둠·스케일 투 제로·cron 사전 기동으로 나눠 SLA와 하루 GPU 시간을 비교합니다.

> **체감 포인트**: ① 실험 [1]의 GPU util은 `if running: busy += dt` 한 줄입니다 — "배치가 있으면 그 시간은 바쁜 것"이라는 NVML 정의 그대로라, 요청 1건에도 99%가 나오는 걸 몸으로 보게 됩니다. ② 실험 [2]에서 정책을 바꾸는 코드는 **`want`를 계산하는 5줄**(util·큐·KV·max·floor)뿐이고, 나머지는 전부 같은 것입니다. ③ 실험 [3]에서 스케일 투 제로의 비용은 24h가 아니라 **`첫 판단(15초) + 로드(90초) + 창(1h) + 쿨다운(300초)`을 3번** 더한 값입니다 — 절약한 만큼이 그대로 첫 요청들의 TTFT로 청구됩니다.

````python
#!/usr/bin/env python3
"""vLLM 오토스케일링 랩 — 파이썬 3 표준 라이브러리만 사용.

[1] GPU 사용률은 왜 거짓말을 하나 — 부하별 GPU util · KV 캐시 · 대기 큐 · TTFT
[2] 오토스케일 정책 5종 — GPU 70% / 큐만 / 큐+KV / 예약 사전 스케일 / 상시 여유
[3] 콜드스타트와 스케일 투 제로 — 09·13·16시 버스트 3번/일 비용과 SLA
"""
import heapq
import math
import random
import statistics
from collections import deque

SEED = 20261229
INF = float('inf')

# --- 모델·엔진 가정 (8B급 모델 1개, GPU 1장 = 레플리카 1개) -------------------
STEP_BASE = 0.020        # 디코드 1스텝 기본 시간(초)
STEP_PER_REQ = 0.0045    # 배치에 요청 1개가 늘 때 추가되는 시간(초) → 최대 222 tok/s
PREFILL_TOK_PER_S = 3000  # 단일 스트림 프리필 속도(가정)
KV_CAP = 32_000          # GPU 1장의 KV 캐시 토큰 슬롯(가정)
MAX_SEQS = 64            # 동시 실행(배치) 상한
BOOT_S = 90.0            # 새 레플리카 Ready까지 걸리는 시간(모델 로드 포함, 가정)
SYNC = 15.0              # 오토스케일러 판단 주기(초)
TOL = 0.10               # HPA 기본 tolerance 10%
MIN_REPLICAS, MAX_REPLICAS = 1, 10
GPU_USD_PER_HR = 3.43    # A100 80GB 온디맨드 예시(17편과 동일 가정)


def pctl(values, p):
    if not values:
        return float('nan')
    s = sorted(values)
    k = min(len(s) - 1, max(0, int(math.ceil(p / 100 * len(s))) - 1))
    return s[k]


class Req:
    __slots__ = ('id', 'arr', 'prompt', 'out', 'gen', 'admit', 'first', 'done')

    def __init__(self, rid, arr, prompt, out):
        self.id, self.arr, self.prompt, self.out = rid, arr, prompt, out
        self.gen, self.admit, self.first, self.done = 0, None, None, None


def make_req(rid, arr, rng, mean_p=512, mean_o=256):
    sp, so = 0.6, 0.7
    p = int(min(4096, max(64, rng.lognormvariate(math.log(mean_p) - sp * sp / 2, sp))))
    o = int(min(2048, max(16, rng.lognormvariate(math.log(mean_o) - so * so / 2, so))))
    return Req(rid, arr, p, o)


def step_dur(n_running):
    """배치가 클수록 1스텝이 느려진다(메모리 대역폭·커널 시간)."""
    return STEP_BASE + STEP_PER_REQ * n_running


# ============================================================================
# [1] GPU 사용률은 왜 거짓말을 하나 — 단일 레플리카 부하 스윕
# ============================================================================

def sweep_one(rate, horizon, seed):
    rng = random.Random(seed)
    reqs, t = [], 0.0
    while True:
        t += rng.expovariate(rate)
        if t >= horizon:
            break
        reqs.append(make_req(len(reqs), t, rng))

    q, running = deque(), []
    kv, preempt, done, i = 0, 0, [], 0
    t = last = 0.0
    busy = kv_area = wait_area = qmax = kvmax = 0.0
    next_step = INF

    def admit(now, running, q, kv):
        while q and len(running) < MAX_SEQS:
            r = q[0]
            if kv + len(running) + 1 + r.prompt + 1 > KV_CAP:   # 이번·다음 스텝 몫까지 예약
                break
            q.popleft()
            r.admit, r.first = now, now + r.prompt / PREFILL_TOK_PER_S
            running.append(r)
            kv += r.prompt
        return kv

    while True:
        next_arr = reqs[i].arr if i < len(reqs) else INF
        ev = min(next_arr, next_step)
        if ev == INF:
            break
        if running:
            busy += ev - last
        kv_area += (kv / KV_CAP) * (ev - last)
        wait_area += len(q) * (ev - last)
        last = ev
        if next_arr <= next_step:
            t = next_arr
            while i < len(reqs) and reqs[i].arr <= t:
                q.append(reqs[i]); i += 1
            qmax = max(qmax, len(q))
            if not running:
                kv = admit(t, running, q, kv)
                if running:
                    next_step = t + step_dur(len(running))
            continue
        # 스텝 완료
        t = next_step
        for r in running:
            r.gen += 1
        kv += len(running)                      # 새로 생성된 토큰 1개씩이 KV 슬롯을 차지한다
        alive = []
        for r in running:
            if r.gen >= r.out:
                r.done = t
                done.append(r)
                kv -= r.prompt + r.gen
            else:
                alive.append(r)
        running = alive
        # 다음 스텝에 필요한 토큰 슬롯이 모자라면 최신 요청부터 선점(recompute)
        while running and kv + len(running) > KV_CAP:
            r = running.pop()
            kv -= r.prompt + r.gen
            r.gen = 0
            r.admit = r.first = None
            q.appendleft(r)
            preempt += 1
        # 빈 슬롯이 생기면 대기 큐에서 승격
        kv = admit(t, running, q, kv)
        kvmax = max(kvmax, kv / KV_CAP)
        if running:
            next_step = t + step_dur(len(running))
        else:
            next_step = INF

    span = max(done[-1].done if done else 0, horizon)
    return dict(n=len(done), span=span, gpu_util=busy / span * 100, kv_avg=kv_area / span * 100,
                kv_max=kvmax * 100, q_avg=wait_area / span, q_max=qmax, preempt=preempt,
                ttft=[r.first - r.arr for r in done], e2e=[r.done - r.arr for r in done],
                tokens=sum(r.out for r in done))


def load_sweep(rate, horizon=1200.0, reps=5):
    """같은 도착률을 시드 5개로 반복해 평균·합산(우연한 한 번의 스파이크를 지운다)."""
    runs = [sweep_one(rate, horizon, SEED + 100 * k + int(rate * 1000)) for k in range(reps)]
    ttft = [x for r in runs for x in r['ttft']]
    e2e = [x for r in runs for x in r['e2e']]
    span = sum(r['span'] for r in runs)
    return dict(n=sum(r['n'] for r in runs),
                gpu_util=statistics.fmean(r['gpu_util'] for r in runs),
                kv_avg=statistics.fmean(r['kv_avg'] for r in runs),
                kv_max=max(r['kv_max'] for r in runs),
                q_avg=statistics.fmean(r['q_avg'] for r in runs),
                q_max=max(r['q_max'] for r in runs),
                preempt=sum(r['preempt'] for r in runs),
                ttft50=pctl(ttft, 50), ttft95=pctl(ttft, 95), e2e95=pctl(e2e, 95),
                tok_s=sum(r['tokens'] for r in runs) / span)


def experiment_1():
    print('=' * 104)
    print('[1] GPU 사용률은 거짓말을 한다 — 부하(도착률)별 GPU util · KV 캐시 · 대기 큐 · TTFT')
    print('=' * 104)
    print('8B 모델 1개 · GPU 1장 · KV 캐시 32,000토큰 · 평균 프롬프트 512 / 출력 256토큰 · 20분 트래픽 × 시드 5개 평균')
    print('1스텝 = 20ms + 배치×4.5ms(최대 222 tok/s) · 실측 포화 처리량 ≈ 200 tok/s → 0.8 rps 부근에서 큐가 쌓인다')
    print('GPU util = 실행 중인 배치가 있는 시간의 비율(NVML 정의: 커널이 하나라도 돌고 있던 시간)')
    print()
    hdr = (f"{'도착률':>7} | {'요청수':>5} | {'처리량':>7} | {'GPU util':>8} | {'KV 평균':>7} | {'KV 최대':>7} | "
           f"{'큐 평균':>7} | {'큐 최대':>7} | {'선점':>4} | {'TTFT p50':>8} | {'TTFT p95':>8} | {'e2e p95':>8}")
    print(hdr); print('-' * len(hdr))
    for rate in [0.06, 0.15, 0.30, 0.45, 0.60, 0.70, 0.80, 0.90, 1.00]:
        s = load_sweep(rate)
        print(f"{rate:>5.2f}rps | {s['n']:>5} | {s['tok_s']:>5.0f}t/s | {s['gpu_util']:>7.1f}% | "
              f"{s['kv_avg']:>6.1f}% | {s['kv_max']:>6.1f}% | {s['q_avg']:>7.2f} | {s['q_max']:>7} | "
              f"{s['preempt']:>4} | {s['ttft50']:>7.2f}s | {s['ttft95']:>7.2f}s | {s['e2e95']:>7.2f}s")


# ============================================================================
# [2] 오토스케일 정책 4종 — 2시간 트래픽(스파이크 2번)
# ============================================================================

class Pod:
    def __init__(self, pid, ready_at=0.0, state='booting'):
        self.pid, self.state, self.ready_at = pid, state, ready_at
        self.q, self.running = deque(), []
        self.kv, self.next_step = 0, INF
        self.busy, self.busy_mark = 0.0, 0.0     # GPU가 배치 처리로 바쁜 시간
        self.done = []

    def kv_frac(self):
        return self.kv / KV_CAP


def _admit_pod(pod, now):
    while pod.q and len(pod.running) < MAX_SEQS:
        r = pod.q[0]
        if pod.kv + len(pod.running) + 1 + r.prompt + 1 > KV_CAP:
            break
        pod.q.popleft()
        r.admit, r.first = now, now + r.prompt / PREFILL_TOK_PER_S
        pod.running.append(r)
        pod.kv += r.prompt


class Cluster:
    def __init__(self, policy, prescale=None, seed=0, start_ready=1, idle_zero=False):
        self.policy = policy
        self.prescale = prescale or {}      # {시각: 최소 목표 레플리카}
        self.start_ready = start_ready      # 0이면 스케일 투 제로에서 시작
        self.idle_zero = idle_zero          # 유휴가 COOLDOWN 넘으면 0대로
        self.idle_since = None
        self.seed = seed
        self.pods = []
        self.pending = []
        self.done = []
        self.booted = 0
        self.boot_times = []
        self.up_events = 0
        self.down_events = 0
        self.replica_seconds = 0.0
        self._pid = 0

    def run(self, reqs, horizon):
        heap = []
        seq = 0

        def push(t, kind, payload=None):
            nonlocal seq
            seq += 1
            heapq.heappush(heap, (t, seq, kind, payload))

        for r in reqs:
            push(r.arr, 0, r)
        for k in range(1, int(horizon // SYNC) + 1):
            push(k * SYNC, 3, None)

        for _ in range(self.start_ready):
            self.pods.append(Pod(self._pid, ready_at=0.0, state='ready'))
            self._pid += 1
        recs = deque()      # (시각, HPA 원시 권고) — scaleDown 안정화 창
        last_t = 0.0
        active = lambda: [p for p in self.pods if p.state in ('booting', 'ready', 'terminating')]

        def route(now, r):
            ready = [p for p in self.pods if p.state == 'ready']
            if not ready:
                self.pending.append(r)
                return
            p = min(ready, key=lambda x: (len(x.q) + len(x.running), x.kv))
            p.q.append(r)
            if not p.running and p.next_step == INF:
                _admit_pod(p, now)
                if p.running:
                    p.next_step = now + step_dur(len(p.running))
                    push(p.next_step, 1, p)

        def step(now, p):
            # [last, now] 구간 바쁨 집계
            for r in p.running:
                r.gen += 1
            p.kv += len(p.running)
            alive = []
            for r in p.running:
                if r.gen >= r.out:
                    r.done = now
                    p.done.append(r)
                    self.done.append(r)
                    p.kv -= r.prompt + r.gen
                else:
                    alive.append(r)
            p.running = alive
            while p.running and p.kv + len(p.running) > KV_CAP:   # 선점(recompute)
                r = p.running.pop()
                p.kv -= r.prompt + r.gen
                r.gen = 0
                p.q.appendleft(r)
            _admit_pod(p, now)
            if p.running:
                p.next_step = now + step_dur(len(p.running))
                push(p.next_step, 1, p)
            else:
                p.next_step = INF

        while heap:
            now, _, kind, payload = heapq.heappop(heap)
            # 직전 이벤트 이후 구간의 바쁨 시간·GPU 점유 시간 누적
            dt = now - last_t
            if dt > 0:
                for p in active():
                    if p.state == 'ready' and p.running:
                        p.busy += dt
                    self.replica_seconds += dt         # 부팅·드레인 중인 GPU도 예약·과금된다
                last_t = now

            if kind == 0:
                route(now, payload)
            elif kind == 1:
                p = payload
                if p.state in ('ready', 'terminating'):
                    step(now, p)
            elif kind == 2:                            # 새 레플리카 Ready
                p = payload
                p.state = 'ready'
                p.ready_at = now
                p.busy = p.busy_mark = 0.0
                # 대기 중이던 요청을 이 레플리카로 흘려보낸다(도착 시각은 유지 → TTFT에 대기 반영)
                while self.pending:
                    r = self.pending.pop(0)
                    p.q.append(r)
                _admit_pod(p, now)
                if p.running:
                    p.next_step = now + step_dur(len(p.running))
                    push(p.next_step, 1, p)
            else:                                      # 컨트롤러 틱(15초)
                ready = [p for p in self.pods if p.state == 'ready']
                n_ready = len(ready)
                waiting = sum(len(p.q) for p in ready)
                kv_avg = statistics.fmean(p.kv_frac() for p in ready) if ready else 0.0
                util = statistics.fmean(min(1.0, (p.busy - p.busy_mark) / SYNC) for p in ready) if ready else 0.0
                if n_ready:
                    for p in ready:
                        p.busy_mark = p.busy

                def hpa(metric_per_pod, target, cur):
                    if metric_per_pod <= 0:
                        return MIN_REPLICAS
                    ratio = metric_per_pod / target
                    if abs(ratio - 1.0) <= TOL:
                        return cur
                    return math.ceil(cur * ratio)

                cur = len(active())
                busy_running = sum(len(p.running) for p in ready)
                if self.policy == 'util':
                    want = hpa(util, 0.70, max(n_ready, 1))
                elif self.policy == 'queue':
                    want = hpa(waiting / n_ready if n_ready else waiting, 2.0, max(n_ready, 1))
                else:                                   # 'queue_kv' · 'prescale' · 'min3'
                    w_q = hpa(waiting / n_ready if n_ready else waiting, 2.0, max(n_ready, 1))
                    w_kv = hpa(kv_avg, 0.80, max(n_ready, 1))
                    want = max(w_q, w_kv)
                if self.policy == 'min3':
                    want = max(want, 3)
                want = max(MIN_REPLICAS, min(MAX_REPLICAS, want))
                for t0, floor in self.prescale.items():
                    if t0 <= now < t0 + 45:
                        want = max(want, floor)

                # scaleDown 안정화(기본 300초): 최근 5분 권고 중 가장 큰 값 밑으로 못 내린다
                recs.append((now, want))
                while recs and now - recs[0][0] > 300:
                    recs.popleft()
                if want < cur:
                    want = max(want, max(r for _, r in recs))
                # scaleUp 정책(기본): 한 번에 최대 100% 또는 +4대
                if want > cur:
                    want = min(want, cur + max(cur, 4))
                    if want > cur:
                        self.up_events += 1

                # KEDA 유휴 0대(scale-to-zero): 유휴가 300초 넘으면 0으로, 게이트웨이 대기가 생기면 1로
                if self.idle_zero:
                    idle = waiting == 0 and not self.pending and busy_running == 0
                    if idle:
                        if self.idle_since is None:
                            self.idle_since = now
                        if now - self.idle_since >= 300:
                            want = 0
                    else:
                        self.idle_since = None
                    if cur == 0:
                        want = 1 if self.pending else 0

                if want > cur:
                    for _ in range(want - cur):
                        self._pid += 1
                        self.booted += 1
                        self.boot_times.append(now)
                        p = Pod(self._pid, ready_at=now + BOOT_S)
                        self.pods.append(p)
                        push(now + BOOT_S, 2, p)
                elif want < cur:
                    ready_sorted = sorted(ready, key=lambda x: (len(x.running) + len(x.q)))
                    for p in ready_sorted:
                        if cur <= want:
                            break
                        if not p.running and not p.q:
                            p.state = 'gone'
                            cur -= 1
                            self.down_events += 1

        tts = [r.first - r.arr for r in self.done]
        return dict(done=len(self.done), total=len(reqs), sla=sum(1 for x in tts if x <= 2.0) / max(len(tts), 1) * 100,
                    p50=pctl(tts, 50), p95=pctl(tts, 95), p99=pctl(tts, 99), max_ttft=max(tts) if tts else 0,
                    gpu_min=self.replica_seconds / 60, cost=self.replica_seconds / 3600 * GPU_USD_PER_HR,
                    booted=self.booted, up=self.up_events, down=self.down_events)


def exp2_requests(horizon=7200.0):
    rng = random.Random(SEED + 2)
    phases = [(0, 1200, 0.30), (1200, 2400, 1.50), (2400, 3600, 0.45),
              (3600, 4800, 1.10), (4800, horizon, 0.08)]
    reqs = []
    for a, b, rate in phases:
        t = a
        while True:
            t += rng.expovariate(rate)
            if t >= b:
                break
            reqs.append(make_req(len(reqs), t, rng))
    return reqs


def experiment_2():
    print()
    print('=' * 104)
    print('[2] 오토스케일 정책 5종 — 2시간(7,200초) · 도착률 0.30 → 1.50(스파이크①) → 0.45 → 1.10(스파이크②) → 0.08 rps')
    print('=' * 104)
    print(f'min 1 · max 10 · 판단 주기 {SYNC:.0f}초 · 새 레플리카 Ready까지 {BOOT_S:.0f}초 · scaleDown 안정화 300초 · scaleUp 최대 ×2/틱')
    print('SLA = TTFT ≤ 2초. A GPU 70% / B 대기 큐(레플리카당 2건) / C 큐 2건 + KV 80% / D C + 예약 사전 스케일(스파이크 90초 전 3대) / E C + 상시 여유(min 3)')
    print()
    reqs0 = exp2_requests()
    print(f'총 요청 {len(reqs0)}건 · 스파이크① 구간 {sum(1 for r in reqs0 if 1200 <= r.arr < 2400)}건 · 스파이크② 구간 {sum(1 for r in reqs0 if 3600 <= r.arr < 4800)}건')
    print()
    hdr = (f"{'정책':<34}| {'SLA(≤2s)':>8} | {'TTFT p50':>8} | {'TTFT p95':>8} | {'TTFT p99':>8} | {'최악 TTFT':>9} | "
           f"{'부팅한 Pod':>8} | {'GPU분':>6} | {'비용($)':>7} | {'스케일업/다운':>10}")
    print(hdr); print('-' * len(hdr))
    runs = [
        ('A. GPU 사용률 70%', 'util', {}),
        ('B. 대기 큐 2건/레플리카', 'queue', {}),
        ('C. 큐 2건 + KV 80%', 'queue_kv', {}),
        ('D. C + 예약 사전 스케일', 'prescale', {1110.0: 3, 3510.0: 3}),
        ('E. C + 상시 여유(min 3)', 'min3', {}),
    ]
    for name, pol, pre in runs:
        c = Cluster(pol, prescale=pre, seed=SEED)
        s = c.run(exp2_requests(), 7200.0)
        print(f"{name:<34}| {s['sla']:>7.1f}% | {s['p50']:>7.2f}s | {s['p95']:>7.2f}s | {s['p99']:>7.2f}s | "
              f"{s['max_ttft']:>8.1f}s | {s['booted']:>8} | {s['gpu_min']:>6.0f} | {s['cost']:>7.1f} | "
              f"{s['up']:>4} / {s['down']:>4}")
        # 구간별 TTFT p95를 따로 찍어 스파이크 구간만 본다
        spikes = [r for r in c.done if 1200 <= r.arr < 2400 or 3600 <= r.arr < 4800]
        st = [r.first - r.arr for r in spikes]
        print(f"    스파이크 구간({len(spikes)}건): TTFT p95 {pctl(st, 95):.2f}s · 최악 {max(st):.1f}s · "
              f"SLA {sum(1 for x in st if x <= 2.0)/max(len(st),1)*100:.1f}% · 평균 레플리카 {s['gpu_min']/120:.1f}대")
    return


# ============================================================================
# [3] 콜드스타트와 스케일 투 제로 — 09·13·16시 3번, 1시간씩 0.50 rps
# ============================================================================

def exp3_requests(horizon=3600.0, rate=0.50):
    rng = random.Random(SEED + 3)
    reqs, t = [], 0.0
    while True:
        t += rng.expovariate(rate)
        if t >= horizon:
            break
        reqs.append(make_req(len(reqs), t, rng))
    return reqs


def experiment_3():
    print()
    print('=' * 104)
    print('[3] 콜드스타트와 스케일 투 제로 — 1시간 0.50 rps(약 1,800건) 창이 하루 3번(09·13·16시)')
    print('=' * 104)
    print('A 항상 켜둠(min 1) / B 스케일 투 제로(게이트웨이 대기 감지 → 첫 판단 15초 → 로드 90초, 유휴 300초 뒤 0대) / C cron 사전 기동(창 120초 전)')
    print('하루 GPU 시간: A = 24h / B = 3 × (첫 판단 + 90초 + 1h + 300초 쿨다운) / C = 3 × (120초 사전 기동 + 1h)')
    print()
    variants = [
        ('A. 항상 켜둠 (min 1)', dict(start_ready=1, idle_zero=False), 24.0),
        ('B. 스케일 투 제로 (idle 0)', dict(start_ready=0, idle_zero=True), None),
        ('C. cron 사전 기동 (120초 전)', dict(start_ready=1, idle_zero=False), 3 * (120 + 3600) / 3600),
    ]
    hdr = (f"{'방식':<28}| {'TTFT p50':>8} | {'TTFT p95':>8} | {'TTFT 최악':>9} | {'SLA(≤2s)':>8} | {'2초 초과 요청':>10} | "
           f"{'GPU시간/일':>9} | {'$ / 일':>7}")
    print(hdr); print('-' * len(hdr))
    for name, kw, gpu_h in variants:
        c = Cluster('queue_kv', seed=SEED, **kw)
        s = c.run(exp3_requests(), 3600.0)
        tts = [r.first - r.arr for r in c.done]
        slow = sum(1 for x in tts if x > 2.0)
        if gpu_h is None:
            lag = c.boot_times[0] if c.boot_times else 0.0
            gpu_h = 3 * (lag + BOOT_S + 3600 + 300) / 3600
        print(f"{name:<28}| {s['p50']:>7.2f}s | {s['p95']:>7.2f}s | {s['max_ttft']:>8.1f}s | {s['sla']:>7.1f}% | "
              f"{slow:>4}/{s['done']:<5} | {gpu_h:>8.2f}h | {gpu_h * GPU_USD_PER_HR:>7.1f}")
        if name.startswith('B'):
            print(f"    첫 대기 발생 → 오토스케일러 첫 판단 {c.boot_times[0]:.0f}초 → 파드 Ready {c.boot_times[0] + BOOT_S:.0f}초 → "
                  f"그 사이 도착한 요청 {slow}건이 2초를 넘겨 기다렸다")


if __name__ == '__main__':
    experiment_1()
    experiment_2()
    experiment_3()
````

### 실제 실행 결과 (`python3 autoscaling_lab.py`)

```text
========================================================================================================
[1] GPU 사용률은 거짓말을 한다 — 부하(도착률)별 GPU util · KV 캐시 · 대기 큐 · TTFT
========================================================================================================
8B 모델 1개 · GPU 1장 · KV 캐시 32,000토큰 · 평균 프롬프트 512 / 출력 256토큰 · 20분 트래픽 × 시드 5개 평균
1스텝 = 20ms + 배치×4.5ms(최대 222 tok/s) · 실측 포화 처리량 ≈ 200 tok/s → 0.8 rps 부근에서 큐가 쌓인다
GPU util = 실행 중인 배치가 있는 시간의 비율(NVML 정의: 커널이 하나라도 돌고 있던 시간)

    도착률 |   요청수 |     처리량 | GPU util |   KV 평균 |   KV 최대 |    큐 평균 |    큐 최대 |   선점 | TTFT p50 | TTFT p95 |  e2e p95
--------------------------------------------------------------------------------------------------------------------
 0.06rps |   371 |    15t/s |    32.7% |    0.9% |   14.8% |    0.00 |       1 |    0 |    0.15s |    0.42s |   16.05s
 0.15rps |   874 |    36t/s |    60.7% |    2.3% |   25.8% |    0.00 |       1 |    0 |    0.15s |    0.41s |   17.35s
 0.30rps |  1778 |    73t/s |    88.8% |    5.9% |   41.7% |    0.00 |       2 |    0 |    0.16s |    0.40s |   22.83s
 0.45rps |  2843 |   118t/s |    98.3% |   14.2% |   55.9% |    0.01 |       2 |    0 |    0.17s |    0.41s |   36.09s
 0.60rps |  3567 |   147t/s |    99.8% |   25.0% |   78.6% |    0.02 |       3 |    0 |    0.18s |    0.42s |   51.45s
 0.70rps |  4268 |   176t/s |    99.9% |   48.4% |   99.9% |    0.24 |      20 |   61 |    0.21s |    0.58s |   82.94s
 0.80rps |  4835 |   189t/s |    99.9% |   76.1% |   99.9% |   11.64 |      69 | 1183 |    0.81s |   70.83s |  149.51s
 0.90rps |  5445 |   194t/s |    99.9% |   89.5% |   99.9% |   54.21 |     179 | 2129 |   58.26s |  195.71s |  261.08s
 1.00rps |  6056 |   195t/s |    99.9% |   91.7% |   99.9% |  107.20 |     318 | 2456 |  131.50s |  315.22s |  384.89s

========================================================================================================
[2] 오토스케일 정책 5종 — 2시간(7,200초) · 도착률 0.30 → 1.50(스파이크①) → 0.45 → 1.10(스파이크②) → 0.08 rps
========================================================================================================
min 1 · max 10 · 판단 주기 15초 · 새 레플리카 Ready까지 90초 · scaleDown 안정화 300초 · scaleUp 최대 ×2/틱
SLA = TTFT ≤ 2초. A GPU 70% / B 대기 큐(레플리카당 2건) / C 큐 2건 + KV 80% / D C + 예약 사전 스케일(스파이크 90초 전 3대) / E C + 상시 여유(min 3)

총 요청 4282건 · 스파이크① 구간 1809건 · 스파이크② 구간 1364건

정책                                | SLA(≤2s) | TTFT p50 | TTFT p95 | TTFT p99 |   최악 TTFT |  부팅한 Pod |   GPU분 |   비용($) |    스케일업/다운
------------------------------------------------------------------------------------------------------------------------------------
A. GPU 사용률 70%                    |   100.0% |    0.14s |    0.38s |    0.59s |      1.1s |       19 |    784 |    44.8 |   16 /   18
    스파이크 구간(3173건): TTFT p95 0.38s · 최악 1.1s · SLA 100.0% · 평균 레플리카 6.5대
B. 대기 큐 2건/레플리카                   |    93.6% |    0.17s |   26.93s |   74.76s |    107.9s |       18 |    319 |    18.2 |    5 /   18
    스파이크 구간(3173건): TTFT p95 33.75s · 최악 107.9s · SLA 91.3% · 평균 레플리카 2.7대
C. 큐 2건 + KV 80%                  |    94.4% |    0.17s |   15.86s |   68.82s |    103.2s |       18 |    320 |    18.3 |    7 /   18
    스파이크 구간(3173건): TTFT p95 29.89s · 최악 103.2s · SLA 92.5% · 평균 레플리카 2.7대
D. C + 예약 사전 스케일                  |   100.0% |    0.16s |    0.40s |    0.60s |      1.1s |        4 |    208 |    11.9 |    2 /    4
    스파이크 구간(3173건): TTFT p95 0.39s · 최악 1.1s · SLA 100.0% · 평균 레플리카 1.7대
E. C + 상시 여유(min 3)               |   100.0% |    0.16s |    0.40s |    0.60s |      1.1s |        2 |    360 |    20.6 |    1 /    0
    스파이크 구간(3173건): TTFT p95 0.40s · 최악 1.1s · SLA 100.0% · 평균 레플리카 3.0대

========================================================================================================
[3] 콜드스타트와 스케일 투 제로 — 1시간 0.50 rps(약 1,800건) 창이 하루 3번(09·13·16시)
========================================================================================================
A 항상 켜둠(min 1) / B 스케일 투 제로(게이트웨이 대기 감지 → 첫 판단 15초 → 로드 90초, 유휴 300초 뒤 0대) / C cron 사전 기동(창 120초 전)
하루 GPU 시간: A = 24h / B = 3 × (첫 판단 + 90초 + 1h + 300초 쿨다운) / C = 3 × (120초 사전 기동 + 1h)

방식                          | TTFT p50 | TTFT p95 |   TTFT 최악 | SLA(≤2s) |   2초 초과 요청 |   GPU시간/일 |   $ / 일
-----------------------------------------------------------------------------------------------------------
A. 항상 켜둠 (min 1)            |    0.17s |    0.39s |      1.1s |   100.0% |    0/1838  |    24.00h |    82.3
B. 스케일 투 제로 (idle 0)        |    0.17s |    0.55s |    103.9s |    96.2% |   69/1838  |     3.34h |    11.4
    첫 대기 발생 → 오토스케일러 첫 판단 15초 → 파드 Ready 105초 → 그 사이 도착한 요청 69건이 2초를 넘겨 기다렸다
C. cron 사전 기동 (120초 전)      |    0.17s |    0.39s |      1.1s |   100.0% |    0/1838  |     3.10h |    10.6
```

_출력에서 `요청수`는 20분 트래픽 × 시드 5회의 합산, `TTFT p95`는 5회에서 모은 요청 전체의 분위수입니다. `KV 평균·최대`는 KV 캐시 용량(32,000토큰) 대비 백분율, `선점`은 KV가 넘쳐 진행 중인 요청을 큐로 되돌린 횟수입니다. 실험 [2]의 `GPU분`은 부팅 중인 파드까지 포함한 GPU 점유 시간이고, `스케일업/다운`은 컨트롤러가 레플리카를 바꾼 이벤트 수입니다._

### 결과 읽기 3가지

| 항목 | 실험 [1] · GPU 사용률은 거짓말 | 실험 [2] · 정책 5종 | 실험 [3] · 콜드스타트와 스케일 투 제로 |
|---|---|---|---|
| **핵심 표** | 0.30 rps(한계의 38%)에서 util **88.8%**·KV 5.9%·큐 0.00·TTFT p95 0.40초. 0.45 rps(58%)에서 util **98.3%**·KV 14.2%·큐 0.01·TTFT p95 0.41초. 0.60 rps에서 util 99.8%·KV 25.0%·TTFT p95 0.42초. **0.70 rps(90%)**에서 KV 48.4%·큐 최대 20·선점 61·TTFT p95 0.58초. **0.80 rps(103%)**에서 KV 76.1%·**큐 평균 11.64·최대 69**·**TTFT p95 70.83초**·선점 1,183. **0.90 rps**에서 큐 평균 54.21·TTFT p95 195.71초·선점 2,129, 처리량은 194 tok/s에서 평평 | **A** SLA 100%·p95 0.38초·평균 6.5대·784 GPU분·**$44.8** / **B** SLA **93.6%**·p95 26.93초·최악 107.9초·$18.2 / **C** SLA **94.4%**·**p95 15.86초**·최악 103.2초·$18.3 / **D** **SLA 100%·p95 0.40초·평균 1.7대·$11.9·부팅 4대** / **E** SLA 100%·$20.6. 스파이크 구간 3,173건 기준 SLA: B 91.3%·C 92.5%·A·D·E 100% | **A 항상 켜둠** SLA 100%·최악 1.1초·**24.00h·$82.3** / **B 스케일 투 제로** SLA **96.2%**·**최악 103.9초**·**69/1,838건(3.8%) 2초 초과**·**3.34h·$11.4(−86%)** / **C cron 사전 기동** SLA 100%·**3.10h·$10.6** |
| **왜** | util은 "커널이 돌았는가"만 세므로 배치 1개일 때도 99%. KV는 줄보다 먼저 차지만 상한 100% 때문에 잼점(0.70~0.80)을 넘어선 뒤에야 큐가 보인다. 처리량은 195~200 tok/s에서 고정 — **util이 아니라 큐·KV·TTFT가 "여유"를 말한다** | A는 util이 늘 99%에 가까워 **한계의 40% 부하에서도 2대를 더 띄운다** → SLA를 사지만 평균 6.5대·$44.8. B·C는 신호는 정직하지만 **스파이크 후 15초 판단 + 90초 로드** 동안 이미 늦다(최악 107.9·103.2초). C는 KV 덕에 B보다 약 11초 일찍 p95가 내려온다. D는 로드 시간만큼 **미리** 올려 105초의 구멍을 없앴다. E는 예측 불가 서비스의 보험료($20.6) | 24h 중 3시간만 쓰는데 항상 켜두면 GPU 21시간을 버린다. 스케일 투 제로는 그걸 $11.4로 줄이지만 **창이 시작된 뒤 첫 판단 15초+로드 90초 = 105초** 동안 도착한 69건이 최악 103.9초를 기다린다. 120초 전 cron으로 미리 켜면 그 구멍이 그대로 사라지고 비용은 $10.6 |
| **실무 결론** | **스케일 신호 = `sum(vllm:num_requests_waiting)` (+ `kv_cache_usage_perc` 바닥선)**. util·메모리·CPU는 쓰지 않는다. 지표 이름(`kv_cache_usage_perc`)을 `/metrics`에서 먼저 확인 | 정책: `max(큐→레플리카당 2건, KV 80%)` + `maxReplicas`(GPU 스케줄 가능 수) + scaleDown 안정화 300초·정책 −1대/분 + `preStop`·`terminationGracePeriodSeconds`. **피크를 알면 cron 사전 스케일**, 모르면 `minReplicas` 여유 | 스케일 투 제로는 **배치·내부 도구·간헐 모델**에만. 대화형은 `idleReplicaCount` 두지 않기(문서 권고)[^5]. 0대 활성 트리거는 게이트웨이/큐/cron. 콜드스타트 줄이는 순서: 로컬 모델 캐시·워밍업 → sleep mode → 노드 웜풀 |

> **시뮬레이터 가정의 한계**: 스텝 시간(20ms + 배치×4.5ms), KV 용량(32,000토큰), 프리필 속도(3,000 tok/s), 토큰 길이 분포(로그노말 평균 512/256), 부팅 90초, 비용($3.43/GPU·hr)은 **가정값**입니다. 실험 [2]·[3]의 트래픽(시드 고정)과 HPA 동작(15초 판단·10% tolerance·×2/틱·300초 안정화·Ready 파드만 집계)은 Kubernetes 문서[^6]와 KEDA 문서[^7]의 **기본값을 단순화**한 것입니다. 실제 수치는 모델·GPU·프롬프트 길이 분포에 따라 크게 달라지므로, 절대값이 아니라 **"무엇이 언제 먼저 무너지고, 어느 정책이 무엇을 바꾸는가"** 의 구조와 상대 비교만 읽어 주세요. 결정은 대상 모델·하드웨어에서 부하·장애 시험을 한 뒤 내려야 합니다.

---

## 🧱 실무 설정: KEDA ScaledObject와 OpenShift AI 스케일링 파라미터

**KEDA `ScaledObject` 예시** — 큐(AverageValue)와 KV(Value) 두 트리거를 `max()`로 묶습니다. 필드 이름은 KEDA 문서 기준[^7][^8], 이름·숫자는 자리표시입니다.

```yaml
apiVersion: keda.sh/v1alpha1
kind: ScaledObject
metadata:
  name: llama-8b-predictor
  namespace: llm
spec:
  scaleTargetRef:
    name: llama-8b-predictor        # KServe RawDeployment면 Deployment 이름
  minReplicaCount: 1                # 대화형 서비스: 0으로 내리지 않는다
  maxReplicaCount: 6                # GPU 노드가 실제로 스케줄할 수 있는 수(넘으면 Pending)
  pollingInterval: 15               # 기본 30초 → 15~30초 권장
  cooldownPeriod: 300               # 0대로 갈 때만 적용(KEDA 기본 300초)
  advanced:
    horizontalPodAutoscalerConfig:
      behavior:
        scaleUp:
          stabilizationWindowSeconds: 0
          policies:
            - {type: Percent, value: 100, periodSeconds: 15}
            - {type: Pods,    value: 4,   periodSeconds: 15}
          selectPolicy: Max
        scaleDown:
          stabilizationWindowSeconds: 300
          policies:
            - {type: Pods, value: 1, periodSeconds: 60}   # 한 번에 1대씩, 드레인할 시간을 준다
          selectPolicy: Min
  triggers:
    # ① 대기 큐 — 전 포드 합계를 '레플리카당 2건' 기준으로(AverageValue)
    - type: prometheus
      metricType: AverageValue
      metadata:
        serverAddress: http://prometheus.monitoring:9090
        query: sum(vllm:num_requests_waiting_by_reason{namespace="llm",reason="capacity"}) or vector(0)
        threshold: "2"
        activationThreshold: "0"
    # ② KV 캐시 — 전 포드 평균이 80%를 넘으면(Value). 0~1 유계라 한 틱에 +25%씩만 오른다
    - type: prometheus
      metricType: Value
      metadata:
        serverAddress: http://prometheus.monitoring:9090
        query: avg(vllm:kv_cache_usage_perc{namespace="llm"}) or vector(0)
        threshold: "0.8"
```

- **`query`는 반드시 벡터/스칼라 1개**를 반환해야 합니다. 포드가 없을 때 빈 결과로 에러가 나지 않게 `or vector(0)` 같은 가드를 붙입니다.[^8] `AverageValue`는 HPA가 포드 수로 나눠 비교하므로 **쿼리는 합계(`sum`)**, `Value`(비율의 평균)는 나누지 않으므로 그대로 `avg`를 돌려줍니다.[^7]
- **KServe `RawDeployment`의 함정**: KServe 기본 HPA가 같이 돌면 KEDA와 충돌합니다 — `serving.kserve.io/autoscalerClass: external`로 기본 HPA를 끄고, 파드에 `prometheus.io/scrape: "true"`·`path: /metrics`·`port: "8000"` 어노테이션을 붙이고, 클러스터 모니터링 `enableUserWorkload: true`와 Prometheus 토큰 `TriggerAuthentication`을 준비합니다.[^4] KServe의 KEDA 오토스케일은 **Standard 모드에서만** 가능합니다.[^10]
- **OpenShift AI 3.6의 `LLMInferenceService` `spec.scaling`** 주요 파라미터(Red Hat 문서 기준)[^5]:

| 파라미터 | 기본값 | LLM 권고 | 왜 |
|---|---|---|---|
| `minReplicas` | 1 | **1 이상 유지** | 콜드스타트를 피하려면 `idleReplicaCount`를 두지 않는다 |
| `maxReplicas` | (필수) | **안정적으로 스케줄되는 GPU 수** | 넘는 레플리카는 Pending으로 남는다 |
| `keda.idleReplicaCount` | 미설정(0대 비활성) | 배치·내부 도구만 **0** | 0대는 KEDA가 안정적으로 지원하는 유일한 값 |
| `keda.pollingInterval` | 30초 | 15~30초 | 0대에서 감지 지연 vs Prometheus 부하 |
| `keda.cooldownPeriod` | 300초 | **300~600초** | 버스트 사이 오르내림(flapping) 방지 |
| `keda.initialCooldownPeriod` | 0 | **모델 로드 시간 이상** | 로드 전 부정확한 지표로 판단하지 않게 |
| `keda.fallback.failureThreshold` / `replicas` / `behavior` | 미설정 | 3 / 1 이상 / `currentReplicasIfHigher` | Prometheus 장애 시에도 활성 서비스 용량을 깎지 않게 |
| trigger `activationThreshold` | 0 | 지표에 맞게 | 0→1대 활성 기준(엄격한 `>` 비교). `threshold`와 별개 |

**도구 비교** — 무엇으로 스케일하나:

| 도구 | 스케일 신호 | 0대 | 주의점 |
|---|---|---|---|
| **HPA v2** | CPU·메모리(+ custom/external은 어댑터 필요) | ❌ (`minReplicas ≥ 1`) | 기본 tolerance 10%·15초 sync·scaleUp ×2/+4·scaleDown 안정화 300초[^6] |
| **KEDA** | Prometheus·큐·cron 등 다양한 트리거 | ✅ (0→1은 KEDA가 직접, 1→N은 HPA) | `cooldownPeriod`는 0대로 갈 때만. `query` 1개 벡터·`maxReplicas` 필수[^7][^8] |
| **KServe** | 기본 오토스케일러 + KEDA(`external`) | Standard 모드 KEDA | RawDeployment에선 `autoscalerClass: external`로 기본 HPA를 끈다[^4][^10] |
| **llm-d 토큰 인식(실험적)** | EPP의 미완료 prefill 토큰 + vLLM KV 비율 | — | 8k 프롬프트=16× 프리필. 프리필/디코드 분리 시 역할별 스케일[^9] |

---

## 🎯 SA 면접 방어 포인트 3가지

### 1. "GPU 사용률 70%로 HPA를 걸면 안 되나요?"

**"안 됩니다. LLM 서빙에서 GPU 사용률은 '커널이 돌았는가'를 세는 지표라 continuous batching 엔진은 요청 1건에도 99%로 보입니다. 실측에서 한계의 38% 부하에서 이미 88.8%, 58%에서 98.3%였는데 TTFT p95는 0.41초·대기 큐 0.01이었습니다. 스케일 신호는 엔진 내부의 대기 큐와 KV 캐시로 씁니다."**

- **숫자로**: 실험 [1] 0.45 rps에서 util 98.3% · KV 14.2% · 큐 0.01 · TTFT p95 0.41초(처리량 118 tok/s, 한계 195의 60%). 진짜 포화는 0.80 rps에서 KV 76.1%·큐 평균 11.64·TTFT p95 70.83초·선점 1,183회로 시작됐습니다 — **util은 포화 전후로 99.9% vs 99.8%라 구분을 못 합니다.** 실험 [2]에서 GPU 70% 정책(A)은 SLA 100%를 샀지만 평균 6.5대·$44.8로, 큐+KV(KV 80%)(C) $18.3의 2.4배였습니다.
- **지표 정의까지 말하면**: NVML의 GPU 사용률은 "표본 구간(1초~1/6초) 중 하나 이상의 커널이 실행되던 시간 비율"입니다.[^3] "바쁜가"는 답하지만 "얼마나 더 받을 수 있나"는 답하지 않습니다.[^4] 메모리도 마찬가지 — vLLM이 시작 시 `gpu_memory_utilization`으로 KV 풀을 미리 예약해 유휴에도 꽉 차 보입니다.
- **무엇을 보나**: 주 신호 `vllm:num_requests_waiting`(용량 압박만 보려면 `vllm:num_requests_waiting_by_reason{reason="capacity"}`), 바닥선 `vllm:kv_cache_usage_perc`, 보조로 `num_requests_running`·`num_preemptions`, SLO엔 TTFT/TPOT 히스토그램.[^1][^2] `gpu_cache_usage_perc`처럼 옛 이름이 남은 글·예제가 있으니 `/metrics`에서 이름을 먼저 확인합니다.
- **한 줄**: *"GPU 사용률은 LLM에서 '켜져 있음' 표시등이지 연료 게이지가 아닙니다. 연료 게이지는 실행 중 요청이 차지한 KV 캐시이고, 계기판 바늘이 흔들리기 시작하면 이미 대기 큐에 줄이 서 있습니다."*

### 2. "트래픽이 5배로 뛰는 순간, SLA는 어떻게 지키죠?"

**"신호를 잘 골라도 그 순간에 이미 늦습니다. 오토스케일러 판단 15초 + 새 레플리카가 Ready가 되는 90초~수 분이 그대로 TTFT로 청구됩니다. 그래서 ① 피크를 알면 로드 시간만큼 미리 올리고(cron), ② 모르면 minReplicas로 여유를 사고, ③ 모델 로드·드레인 시간을 줄입니다."**

- **실측 비교**(실험 [2], 2시간·요청 4,282건·스파이크 2번): 큐만(B) **SLA 93.6%·TTFT p95 26.93초·최악 107.9초** → 큐+KV(C) **SLA 94.4%·p95 15.86초** → C+예약 사전 스케일(D) **SLA 100%·p95 0.40초·평균 1.7대·$11.9** → C+상시 여유 min 3(E) **SLA 100%·$20.6**. 스파이크 구간(3,173건) SLA는 B 91.3%·C 92.5%.
- **왜 B·C는 못 막나**: 스파이크 시작 뒤 첫 판단까지 최대 15초, 새 파드는 그 시점 +90초에야 Ready → **최선 105초**가 구멍입니다. 그 사이 들어온 요청이 최악 103.2~107.9초를 기다립니다 — 15초 판단 주기를 줄여도 90초 로드는 남습니다.
- **신호의 산수까지**: KV 비율은 0~1 유계라 목표 0.80이면 한 틱에 최대 +25%(1→2→3→4→5→7→9)만 늘어납니다. 큐는 무계 적분기라 15초 만에 60건이 쌓이면 `ceil(60/2)=30`대를 요구하고, 로딩 중인 파드는 HPA 계산에 안 들어가 계속 밀어 올립니다. → `max(큐, KV)` + `maxReplicas`(GPU 스케줄 가능 수) + scaleUp ×2/틱 + scaleDown 300초 안정화·−1대/분.[^5][^6][^7]
- **콜드스타트·드레인**: startupProbe는 넉넉하게(vLLM production-stack 기본 약 10분[^11], GKE 예시 10분[^12]), `preStop` sleep + `terminationGracePeriodSeconds`로 스케일 다운 중 스트림을 지키고, KEDA `cooldownPeriod` 300~600초·`initialCooldownPeriod` ≥ 로드 시간.[^5] 로드 시간은 로컬 모델 캐시·워밍업·vLLM sleep mode(가중치를 CPU RAM에 두고 GPU 메모리 90%+ 반환, `/wake_up`으로 복귀)[^13]로 줄입니다.
- **한 줄**: *"오토스케일링은 반응이 아니라 예측의 문제입니다. 90초짜리 로드를 감지로 멈추려 하지 말고, 피크 캘린더로 미리 켜거나, 상시 여유의 보험료를 계산해서 내야 합니다. 신호가 정직해도 로드 시간보다 빠를 수는 없습니다."*

### 3. "스케일 투 제로는 언제 쓰고, 함정은 뭐죠?"

**"하루 중 실제로 쓰는 시간이 짧고(TTFT보다 완료 시간이 중요한) 배치·내부 도구에는 이득이 큽니다. 실측에서 24 GPU시간이 3.34 GPU시간(−86%)으로 줄었지만, 창이 시작된 뒤 첫 105초에 들어온 69건(3.8%)이 최악 103.9초를 기다렸습니다. 대화형은 0대로 내리지 말고 cron 사전 기동으로 로드 시간을 숨깁니다."**

- **실측**(실험 [3], 하루 3번 1시간씩 0.50 rps): 항상 켜둠 24.00h·$82.3·SLA 100% → 스케일 투 제로 **3.34h·$11.4(−86%)·SLA 96.2%·최악 TTFT 103.9초·2초 초과 69/1,838건** → cron 사전 기동(창 120초 전) **3.10h·$10.6·SLA 100%**. 즉 **"0대로 내리기"와 "로드 시간만큼 먼저 켜기"는 비용이 거의 같지만 SLA는 하늘과 땅**입니다.
- **문서의 조건**: `idleReplicaCount: 0`이 안정적으로 지원하는 유일한 값, 활성화는 `activationThreshold`(엄격한 `>`)와 KEDA polling(15~30초), `cooldownPeriod` 300~600초는 0대로 갈 때만, `initialCooldownPeriod` ≥ 모델 로드 시간, fallback은 `currentReplicasIfHigher`.[^5][^7] **"콜드스타트를 피하려면 `idleReplicaCount`를 두지 말라"** 는 게 문서 권고입니다.[^5]
- **0대의 함정**: `vllm:num_requests_waiting`은 파드 `/metrics`에서 옵니다 — 0대면 스크랩 대상이 없어 그 시리즈 자체가 없습니다. 활성 트리거는 **게이트웨이/라우터의 대기(동시성·요청 수)나 외부 큐, cron**이어야 합니다.[^9] 그리고 응답이 수십 초 이어지는 스트림은 다운 시 끊깁니다 — `preStop` sleep + `terminationGracePeriodSeconds`, 안 되면 vLLM sleep mode(Level 1: 가중치 CPU 백업·KV 폐기로 GPU 메모리 90%+ 반환, `/sleep`·`/wake_up`).[^13]
- **한 줄**: *"스케일 투 제로는 '요금을 0으로 만드는 스위치'가 아니라 '콜드스타트 비용을 첫 요청들에게 청구하는 계약'입니다. 피크가 예측되면 0대가 아니라 cron으로 미리 깨우고, 예측이 안 되면 minReplicas에 여유를 두는 게 싸게 먹힙니다."*

### ✅ 프로덕션 체크리스트

- [ ] **신호**: `sum(vllm:num_requests_waiting_by_reason{reason="capacity"})` 주 신호 + `avg(vllm:kv_cache_usage_perc)` 바닥선(KV 80%). GPU util·메모리·CPU는 스케일 신호로 쓰지 않는다.
- [ ] **지표 이름·노출**: `curl :8000/metrics`로 `vllm:kv_cache_usage_perc` 등 현재 이름 확인. Prometheus scrape 어노테이션·`enableUserWorkload: true`, KEDA용 `TriggerAuthentication`.[^4]
- [ ] **HPA 산수**: `desired = ceil(current × metric/target)`, tolerance 10%, 15초 sync. KV(유계, +25%/틱)는 바닥선, 큐(무계 적분기)는 `maxReplicas`·scaleUp 정책(×2 또는 +4/15초)으로 폭주를 막는다.[^6]
- [ ] **바운드**: `maxReplicas` = GPU 노드가 실제로 스케줄 가능한 수, `minReplicas` = SLA 보험(예측 불가 스파이크는 2~3대), scaleDown 안정화 300초·−1대/분.[^5]
- [ ] **사전 스케일**: 피크 캘린더가 있으면 KEDA cron/예약으로 **로드 시간 + 여유(≥90초~수 분)** 만큼 먼저 목표 레플리카로 올린다.
- [ ] **콜드스타트 줄이기**: 모델 로컬 디스크 캐시(PVC/hostPath·HF cache), 워밍업 1회, `startupProbe`는 모델 로드 최대 시간만큼(예: failureThreshold 60×10s).[^11] 필요 시 vLLM sleep mode Level 1.[^13]
- [ ] **드레인**: `preStop` sleep(엔드포인트 제거 전파 시간) + `terminationGracePeriodSeconds`(예: 120초)로 진행 중 스트림을 끝까지 처리. KEDA `cooldownPeriod` 300~600초.[^5]
- [ ] **제로 스케일(선택)**: `idleReplicaCount: 0`은 배치·내부·간헐 모델만. 0대 활성은 게이트웨이/큐/cron 같은 파드 밖 지표로, `initialCooldownPeriod` ≥ 모델 로드 시간, `fallback.behavior: currentReplicasIfHigher`.
- [ ] **검증**: 배포 전에 (i) 부하를 0.3/0.6/0.9×용량으로 쓸어 `TTFT p95·KV·큐`의 잼점(knee) 측정, (ii) 스파이크 주입 카오스 테스트로 "판단 15초 + 로드 T"의 SLA 구멍 크기와 cron 사전 기동 효과를 실측.

---

## ✅ 한 줄 정리
> LLM 오토스케일링은 **계기판(GPU 사용률)을 버리고 엔진의 연료 게이지(KV 캐시·대기 큐)를 보는 일**에서 시작한다. 하지만 신호가 정직해도 **새 레플리카는 90초~수 분 뒤에 온다** — 그래서 피크를 알면 로드 시간만큼 미리 켜고(cron 사전 스케일), 모르면 최소 여유를 사고(상시 여유), 스케일 다운은 드레인한다. 스케일 투 제로는 요금을 0으로 만드는 마법이 아니라 **콜드스타트를 첫 요청들에게 청구하는 계약**이며, 비용 비교는 늘 **SLA를 만족한 요청당 비용**으로 한다.

[^1]: vLLM, "Production Metrics" — `/metrics` 엔드포인트, `vllm:kv_cache_usage_perc`(1=100%), `vllm:num_requests_running`, `vllm:num_requests_waiting`, `vllm:num_requests_waiting_by_reason`(capacity·deferred), `vllm:num_preemptions`, `vllm:time_to_first_token_seconds`·`vllm:inter_token_latency_seconds`·`vllm:e2e_request_latency_seconds`, `vllm:admission_rejections` — https://docs.vllm.ai/en/latest/usage/metrics/
[^2]: vLLM, "Metrics" (design) — 서버 수준/요청 수준 지표, V1 지표 목록(`kv_cache_usage_perc`는 사용한 KV 블록의 비율 0~1), Grafana 대시보드가 고른 핵심 지표, 스케줄러 상태·선점 구간 — https://docs.vllm.ai/en/stable/design/metrics/
[^3]: NVIDIA, NVML API Reference `nvmlUtilization_t` / nvidia-smi "Utilization" — GPU: 표본 구간 동안 하나 이상의 커널이 실행 중이던 시간 비율(표본 1초~1/6초), Memory: 전역 메모리가 읽히거나 쓰이던 시간 비율 — https://docs.nvidia.com/deploy/nvml-api/latest/api/structnvmlUtilization__t.html
[^4]: Red Hat Developer (Alberto Perdomo, 2025-09-23), "How to set up KServe autoscaling for vLLM with KEDA" — "높은 GPU 사용률은 효율일 수도, 포화에 도달했다는 뜻일 수도", `serving.kserve.io/autoscalerClass: external`로 기본 HPA 끄기, `prometheus.io/scrape/path/port` 어노테이션, `enableUserWorkload: true`, `TriggerAuthentication`, `sum(vllm:num_requests_waiting)` threshold 2, `pollingInterval: 5`, 2025년 글의 후보 지표 `vllm:gpu_cache_usage_perc` — https://developers.redhat.com/articles/2025/09/23/how-set-kserve-autoscaling-vllm-keda
[^5]: Red Hat OpenShift AI 3.6, "KEDA autoscaling parameter reference" — `LLMInferenceService` `spec.scaling`: `minReplicas`(기본 1), `maxReplicas`(스케줄 가능한 GPU 수), `idleReplicaCount`(0만 안정적, 콜드스타트 피하려면 두지 말라), `pollingInterval` 15~30초, `cooldownPeriod` 300~600초, `initialCooldownPeriod` ≥ 모델 로드 시간, `fallback`(failureThreshold 3 · replicas · `currentReplicasIfHigher`), `activationThreshold`(엄격한 `>`, `threshold`와 별개), "콜드스타트는 파드 스케줄링·이미지 pull·모델 다운로드·로딩을 포함해 큰 모델은 수 분" — https://docs.redhat.com/en/documentation/red_hat_openshift_ai/3.6/optimize-llmd_keda_autoscaling_parameters
[^6]: Kubernetes, "Horizontal Pod Autoscaling" — `behavior`의 `scaleUp`/`scaleDown` 정책(periodSeconds 최대 1800), 기본값: scaleUp 최대 100%/15초 또는 4대/15초(`selectPolicy: Max`), scaleDown 100%/15초·안정화 창 300초, tolerance 기본 10%(v1.37 stable), 알고리즘 공식과 `--horizontal-pod-autoscaler-sync-period`(기본 15초) — https://kubernetes.io/docs/concepts/workloads/autoscaling/horizontal-pod-autoscale/
[^7]: KEDA, "ScaledObject specification" — `pollingInterval` 기본 30초, `cooldownPeriod` 기본 300초(0대로 갈 때만), `initialCooldownPeriod`, `metricType`(`AverageValue`·`Value`·`Utilization`, 기본 AverageValue), HPA가 1→N, KEDA가 0→1과 0대 판단 — https://keda.sh/docs/2.21/reference/scaledobject-spec/
[^8]: KEDA, "Prometheus scaler" (2.21) — `serverAddress`·`query`(벡터/스칼라 1개 반환 필수)·`threshold`·`activationThreshold`(기본 0, 깊이 float)·`ignoreNullValues`(기본 true)·`namespace`·`authModes` — https://github.com/kedacore/keda-docs/blob/main/content/docs/2.21/scalers/prometheus.md
[^9]: llm-d docs, "Token-Aware Autoscaling (Experimental)" — 토큰 단위 백로그(8,192토큰 프롬프트=512토큰의 16배 프리필), `replicas = ceil(queued_tokens ÷ peakPrefillThroughput ÷ threshold)`, decode `vllm:kv_cache_usage_perc` threshold 0.8, 공존 배치 `max(ceil(backlog_s/1.5), ceil(kv/0.8))`, EPP `llm_d_epp_inflight_tokens`(게이트웨이 쪽 파드 밖 지표) — https://llm-d.ai/docs/operations/autoscaling/token-aware
[^10]: KServe, "Autoscaler" — KEDA 오토스케일은 Standard 모드에서만, Prometheus `vllm:num_requests_running` target 2 예시 — https://kserve.github.io/website/docs/model-serving/generative-inference/autoscaling
[^11]: vLLM production-stack, Helm README — `startupProbe` 기본값: `initialDelaySeconds 15`·`periodSeconds 10`·`failureThreshold 60`(약 10분), `livenessProbe` 기본값 — https://github.com/vllm-project/production-stack/blob/main/helm/README.md
[^12]: Google Cloud, "Serve an LLM with GKE Inference Gateway" — `startupProbe` `failureThreshold: 600`·`periodSeconds: 1`(최대 10분), "10분을 넘으면 파드가 무한 크래시루프" 경고 — https://docs.cloud.google.com/kubernetes-engine/docs/tutorials/serve-with-gke-inference-gateway
[^13]: vLLM docs, "Sleep Mode" — Level 1: 가중치를 CPU RAM으로 옮기고 KV 캐시 폐기, Level 2: 파라미터까지 폐기, GPU 메모리 90% 이상 반환, `/sleep`·`/wake_up` HTTP 엔드포인트 — https://docs.vllm.ai/en/stable/features/sleep_mode/
