---
title: "[AI SA 실전 17] GPU 분할 서빙 — MIG vs 타임슬라이싱(MPS)과 OpenShift AI 스케줄링 전략"
date: 2026-12-27 08:00:00 +0900
categories: [Project, AI SA 실전]
tags: [MIG, TimeSlicing, MPS, GPU, NVIDIA, GPUOperator, OpenShiftAI, RHOAI, Kueue, Kubernetes, LLMServing, FinOps, SolutionArchitect, AI]
image:
  path: /assets/img/posts/2026-12-27-ai-sa-17-gpu-slicing.png
  alt: GPU 칩 모양 주방 위에서 왼쪽은 투명 유리 부스 4칸에 로봇 셰프가 각자 화구로 요리하고, 가운데는 화구 1개를 로봇 4명이 타이머를 들고 돌아가며 쓰고, 오른쪽은 커다란 팬 하나를 로봇 4명이 동시에 함께 조리하는 3D 아이소메트릭 일러스트
---

*"GPU 1장(80GB)에 모델 4개를 올려달라고 했더니 K8s가 `nvidia.com/gpu`를 4장 요구합니다. 1장밖에 없는데요. 그래서 time-slicing `replicas: 4`를 켰더니 개발팀 노트북에서 학습이 돌 때마다 서빙 p99가 출렁이고, 모델 하나가 OOM이 나면 옆 모델까지 같이 죽습니다. MIG로 쪼개면 된다는데 `1g.10gb`·`1g.20gb`·`2g.20gb`… 어떤 걸 골라야 하고, OpenShift AI에서 노트북이 프로덕션 GPU를 못 잡게 어떻게 막나요?"*

[13편 멀티 LoRA 서빙](/posts/ai-sa-13-multi-lora-serving/)은 GPU 1장에 고객사 24곳의 어댑터를 얹는 **논리적 분할**이었습니다. 오늘은 그 GPU 1장을 **하드웨어(MIG)·시간(Time-Slicing)·커널(MPS) 단위로 물리적으로 나누는 세 가지 방법**과, 그 위에 얹는 Kubernetes/OpenShift AI 스케줄링 계약을 다룹니다. [06편 vLLM 서빙 최적화](/posts/ai-sa-06-vllm-serving-optimization/)에서 배치를 키워 GPU를 채우는 이야기를, [08편 멀티테넌트 게이트웨이 공정성](/posts/ai-sa-08-multitenant-gateway-fairness/)에서 요청 단위 공정성을 봤다면, 이번엔 **GPU라는 물리 자원 한 장을 누구에게 얼마나 줄 것인가**입니다.

핵심을 먼저 말하면 이렇습니다. GPU 분할은 "한 장을 잘게 팔면 다 이긴다"는 문제가 아닙니다. 세 방법이 서로 다른 대가를 받습니다 — **MIG는 격리를 얻고 유연성과 단일 요청 속도를 내주고, Time-Slicing은 밀도를 얻고 예측성과 메모리·장애 격리를 내주고, MPS는 처리량을 얻고 장애·지연 격리를 내줍니다.** SA의 일은 어느 워크로드를 어느 계층에 앉힐지 정하고, 그 선택을 강제할 **taint·priority·quota**를 설계하는 것입니다.

![GPU 칩 모양 주방 위에서 왼쪽은 투명 유리 부스 4칸에 로봇 셰프가 각자 화구로 요리하고, 가운데는 화구 1개를 로봇 4명이 타이머를 들고 돌아가며 쓰고, 오른쪽은 커다란 팬 하나를 로봇 4명이 동시에 함께 조리하는 3D 아이소메트릭 일러스트](/assets/img/posts/2026-12-27-ai-sa-17-gpu-slicing.png)
_왼쪽 유리 부스 4칸 = MIG(하드웨어 칸막이), 가운데 화구 1개를 타이머 돌아가며 = Time-Slicing, 오른쪽 큰 팬 하나를 동시에 = MPS. 같은 GPU 1장이지만 누구의 요리가 언제 멈추는지가 다르다_

> **이 글에서 하는 일**: 외부 패키지·GPU·API 없이 파이썬 3 표준 라이브러리만으로 도는 시뮬레이터 1개(실험 3개)로 **분할 방식별 지연·비용·오염·OOM**을 수치로 확인하고, OpenShift AI 2계층 스케줄링 설계로 마무리합니다.
>
> - **실험 [1] 부하별 비교** (세입자 4개 = 모델 4개, A100 80GB 1장, SLA 2초, GPU $3.43/hr 가정): λ=0.40 rps/세입자(전체 0.48 GPU 상당)에서 전용 4장 **평균 339ms · p99 1,088ms · $2,396/1M SLA충족**, Time-Slicing **626ms · p99 2,719ms · SLA 96.8% · $619/1M**, MIG(1g.20gb×4) **2,976ms · p99 10,256ms · SLA 43.6%**, MPS **638ms · p99 2,549ms · $618/1M**. λ=0.70(0.84 GPU 상당)에서는 MIG가 **42.0초 · p99 90.6초**로 포화, Time-Slicing **2,393ms · p99 10,939ms**, MPS **2,536ms**.
> - **실험 [2] 노이즈 네이버**: 한 세입자만 10배 버스트(300~480초) 때 **무고한 세입자 p99 오염 배수 — MIG 1.0x(7,904→8,218ms), Time-Slicing 2.1x(1,750→3,597ms), MPS 61.9x(1,607→99,430ms)**. 워커 프로세스를 1→4개로 늘리면 Time-Slicing 무고한 평균 **897→3,168ms(3.5배)**, p99 **3,069→10,697ms**; MIG 무고한 3개는 **2,155ms · p99 7,908ms** 그대로.
> - **실험 [3] 메모리 공유 사고** (모델 4개×12GB, KV 2GB/요청, 80GB): 세입자 0 버스트 때 **무고한 3개 OOM률 — MIG 0.5%(2/395건) vs Time-Slicing 20.1%(82/407건)**.
> - 실무 비교표 + OpenShift AI 2계층 설계(MIG 프로덕션 노드 + Time-Slicing 개발 노드, taint/toleration·PriorityClass·Kueue quota).

---

## 🍳 일상 비유: "주방 화구 1개, 셰프 4팀"

### 1. 통째 할당 = 화구 1개를 한 팀에만 내주고 문 밖에서 다른 세 팀은 기다린다
Kubernetes에 GPU는 `nvidia.com/gpu`라는 **정수 확장 리소스**로 광고됩니다. Pod 하나가 1을 요청하면 GPU 1장을 통째로 받고, 그 안에서 그 팀이 10%만 쓰든 100%를 쓰든 다른 팀은 못 씁니다. Red Hat 문서 표현 그대로 "Kubernetes에서 GPU는 기본적으로 Pod와 1:1로 할당되며, 워크로드가 GPU 용량을 다 쓰지 않아도 그렇다"입니다.[^1] 화구 하나가 엄청 비싼데(2026-12-26 기준 A100 80GB 온디맨드가 AWS p4de $3.43/GPU·hr, GCP $5.07/GPU·hr) 한 팀이 하루 종일 화구를 잡고 12%만 쓰면 나머지 88%는 그냥 증발합니다.

### 2. MIG = 주방을 유리 칸막이 부스로 개조한다
**MIG(Multi-Instance GPU)** 는 GPU 1장을 하드웨어 차원에서 **최대 7개의 미니 GPU**로 쪼갭니다. A100 80GB는 `1g.20gb` 부스 4칸(각 20GB)이나 `1g.10gb` 부스 7칸(각 10GB) 같은 조합으로 나뉘고, 부스마다 **전용 SM(연산)·L2 캐시·DRAM 대역폭·메모리**가 벽으로 갈려 있습니다.[^2] 옆 부스가 풀가동해도 내 부스의 처리량과 지연은 예측 가능한 그대로입니다.[^3] 대신 대가가 있습니다 — ① 조각 크기가 `1g.10gb`·`1g.20gb`·`2g.20gb`·`3g.40gb`·`4g.40gb`·`7g.80gb`처럼 **정해진 조합**이라 필요 용량에 딱 맞추기 어렵고, ② 부스 배치를 바꾸려면 노드를 비워야 하며(드레인) 재구성에 10~20분은 잡아야 합니다.[^4] ③ 부스 하나는 GPU 1/7의 연산과 1/8의 대역폭이라, **부스 안에서 혼자 쓰는 모델 1개의 속도는 통째 GPU보다 느립니다**(실습은 5배 느리다고 가정했습니다).

### 3. Time-Slicing = 화구 1개를 2ms씩 돌아가며 쓴다
**Time-Slicing** 은 GPU 1장을 `replicas: 4`처럼 몇 개로 **과다 예약(oversubscription)** 해서 K8s에는 "GPU 4장"인 척 보여주고, 실제로는 CUDA 프로세스들이 **고정 시간 조각(실측 ≈2ms)을 라운드로빈**으로 나눠 씁니다.[^5] 냄비 올리고 내리는 시간(컨텍스트 스위치)이 붙어서, A100에서 프로세스 2개가 번갈아 쓰면 이상적인 2배(154.24초)보다 **37.9% 더 긴 212.71초**가 걸렸고, 4개·8개로 늘릴 때는 추가 손실이 없었습니다.[^6] 더 중요한 대가 세 가지 — ① **메모리·장애 칸막이가 없다**: 한 팀이 조리대 전체에 재료를 펼치면(메모리) 다른 팀이 둘 자리가 없고, 한 팀이 가스를 망가뜨리면(치명적 GPU fault) 모두가 멈춥니다.[^8] ② 공정성의 단위가 Pod가 아니라 **프로세스**입니다: "각 Pod는 GPU 위에서 프로세스를 제한 없이 돌릴 수 있고, GPU는 모든 Pod에 걸쳐 모든 GPU 프로세스에 동등한 시간을 준다"[^8] — 한 팀이 보조 셰프(워커 프로세스)를 4명 데려오면 차례를 4번 받습니다. ③ `replicas: 2`를 요청해도 **2배의 연산 시간을 보장받지 못합니다**.[^8]

### 4. MPS = 한 화구 위에서 여러 팀이 동시에 조리한다
**MPS(Multi-Process Service)** 는 클라이언트 프로세스들의 CUDA 커널을 GPU 위에서 **동시에**(공간 분할) 실행합니다. 커널이 작고 배치가 많지 않아 GPU를 혼자서 다 못 채우는 작업에서 처리량이 가장 좋아집니다.[^9][^3] 다만 ① 주소 공간은 분리돼도 **메모리 용량·대역폭은 공유**해서, 메모리 경합이 오면 성능이 30% 가까이 나빠질 수 있고(반대로 유리할 때는 최대 30% 향상·에너지 약 20% 절감),[^10] ② 치명적 GPU fault는 같은 GPU의 **모든 클라이언트에 보고**되고 영향받은 클라이언트가 모두 종료해야 MPS 서버가 복구됩니다.[^11] ③ Kubernetes device plugin에서 MPS 공유는 아직 **실험적(experimental)** 이고 MIG와 동시에 켤 수 없습니다.[^12]

---

## 🧱 3분 핵심 개념 3가지

### ① K8s 기본은 1 GPU = 1 Pod — 통째 할당의 FinOps 계산

실습 [1]의 λ=0.40(세입자당 초당 0.4건, 전체 부하 0.48 GPU 상당)에서 비용을 보면 이렇습니다.

| 시나리오 | GPU | 평균 | p99 | SLA(≤2s) | $/1M SLA충족 요청 |
|---|---|---|---|---|---|
| 전용 4장 (1모델=1GPU) | 4 | 339ms | 1,088ms | 100.0% | **$2,396** |
| 1장 통째 (1모델만) | 1 | 337ms | 1,048ms | 100.0% | $2,389 (나머지 3모델은 못 받음) |
| MIG 4분할 (1g.20gb×4) | 1 | 2,976ms | 10,256ms | 43.6% | $1,377 |
| Time-Slicing 4공유 | 1 | 626ms | 2,719ms | 96.8% | **$619** |
| MPS 4공유 | 1 | 638ms | 2,549ms | 97.0% | $618 |

- **전용 4장은 빠르지만 3.9배 비싸다** — 지연은 가장 좋지만(339ms) 같은 요청을 SLA 안에 처리하는 비용이 Time-Slicing $619의 약 3.9배($2,396)입니다. GPU 4장을 쓰니 4배가 나오는 건 당연하고, 문제는 λ=0.40에서 전용 4장의 GPU 사용률이 12%(0.48/4장) 수준이라는 점입니다.
- **1장 통째로 1모델만 주면** 요청의 75%를 아예 못 받습니다. "1장 통째 $8,546/1M"은 전용 4장($9,262)과 사실상 같은 단가에 **모델 1개만** 서빙한 셈입니다.
- **$는 "완료 요청당"이 아니라 "SLA를 만족한 요청당"으로 봐야 한다** — 실험 [1]에서 MIG는 λ=0.40에서 SLA 43.6%(p99 10.3초)에 그쳐 $1,377, λ=0.55에서는 SLA 20.3% → $2,159로 Time-Slicing의 $494보다 4배 넘게 비쌉니다. 싼 장비가 아니라 **SLA를 못 지키는 장비**였기 때문입니다.

MIG에서 고를 수 있는 조각(프로필)은 GPU 세대·용량마다 다릅니다. 2026년 12월 기준 NVIDIA MIG User Guide의 A100/H100 80GB 프로필은 이렇습니다.[^2]

| 프로필 | 메모리 | SM 비율 | 최대 인스턴스 (80GB) | 실무 감각 |
|---|---|---|---|---|
| `1g.10gb` | 1/8 (10GB) | 1/7 | 7 | 임베딩·리랭커, 소형 모델, CI 검증 |
| `1g.20gb` | 2/8 (20GB) | 1/7 | 4 | 양자화 7~8B급 1개, 배치 작게 |
| `2g.20gb` | 2/8 (20GB) | 2/7 | 3 | 같은 메모리, 연산 2배 — 배치 조금 더 |
| `3g.40gb` | 4/8 (40GB) | 3/7 | 2 | 13B 양자화·LoRA 파인튜닝 |
| `4g.40gb` | 4/8 (40GB) | 4/7 | 1 | 메모리는 3g와 같은데 연산만 높음 |
| `7g.80gb` | 전체 (80GB) | 7/7 | 1 | 통째 GPU(사실상 MIG 없음) |

- **조각은 퍼즐처럼 맞춰야 합니다.** `1g.20gb`×4는 메모리 8/8을 다 쓰지만 SM은 4/7만 씁니다 — 연산 3/7이 남아도 메모리 조각이 없어 못 붙입니다. OpenShift GPU Operator의 `all-balanced` 프리셋이 `1g.10gb`×2 + `2g.20gb`×1 + `3g.40gb`×1 같은 혼합 조합을 제공하는 이유입니다.[^4]
- **세대마다 이름이 다릅니다**: H200(141GB)은 `1g.18gb`·`2g.35gb`, B200(180GB)은 `1g.23gb`·`2g.45gb` 식입니다.[^2] 매뉴얼의 프로필 이름을 그대로 외우지 말고 **"내 GPU에서 내 모델이 들어가는 가장 작은 프로필"** 을 표에서 고르는 습관이 맞습니다.
- **부스 하나는 생각보다 느립니다** — 1g.20gb는 SM 1/7에 대역폭 1/8입니다. 실습 가정(단일 요청 5배 지연)처럼 300ms짜리 요청이 1.5초가 되고, p99는 4.5~5초가 됩니다. 2초 SLA 서빙이라면 `1g.20gb`보다 `2g.20gb`/`3g.40gb`를 쓰거나, 모델을 더 줄여 넣어야 합니다.

### ② MIG vs Time-Slicing vs MPS — 무엇을 맞바꾸는가

세 방법의 차이를 한 장에 정리하면 이렇습니다.

| 질문 | MIG | Time-Slicing | MPS |
|---|---|---|---|
| **나누는 단위** | 하드웨어(GPU 인스턴스) | 시간(2ms 퀀텀, 프로세스 라운드로빈) | 공간(커널 동시 실행) |
| **메모리 격리** | 슬라이스별 전용 | 없음(공유) | 주소 공간은 분리, 용량·대역폭은 공유. K8s plugin은 클라이언트당 1/N로 제한[^12] |
| **장애 격리** | 슬라이스별 격리 | 없음 — "하나가 죽으면 모두가 죽는다"[^12] | 제한적 — 치명적 fault는 같은 GPU 전체에 보고[^11] |
| **지연 예측성** | 높음(부하와 무관하게 슬라이스 성능 고정) | 낮음(옆 세입자 활성 여부·프로세스 수에 따라 2~4배 출렁) | 낮음(공유 풀 경합 — 실습 [2a]서 p99 61.9배) |
| **과다 예약** | 없음(물리 분할) | replicas N으로 무제한 | replicas N으로 무제한 |
| **K8s 리소스 이름** | single: `nvidia.com/gpu` (슬라이스 수만큼) / mixed: `nvidia.com/mig-1g.20gb` 등[^4] | `nvidia.com/gpu` + 노드 라벨 `nvidia.com/gpu.replicas=N`, product `...-SHARED`[^8] | `nvidia.com/gpu` (실험적)[^12] |
| **제약** | 프로필 조합 고정, 재구성 시 노드 드레인, 오래된 GPU(T4·V100) 미지원 | Per-container DCGM 메트릭 불가[^8] | MIG와 동시 불가[^12], 모니터링이 MPS 서버에 뭉침, 최대 60 CUDA 컨텍스트 |
| **잘 맞는 워크로드** | SLA가 있는 프로덕션 추론, 멀티테넌트 서빙 | 개발·노트북·CI 평가, 버스트성 인터랙티브[^3] | 한 팀의 협력 배치(대량 임베딩 등), 소·중형 배치[^3] |

- **Time-Slicing의 값은 "낮은 부하에서 공짜에 가깝다"는 것**: 실습 [1] λ=0.10에서 Time-Slicing 평균 369ms·p99 1,347ms로 전용 4장(311ms·986ms)에 근접하면서 비용은 1/4($2,315 vs $9,262/1M)이었습니다. 세입자들이 놀고 있을 때는 한 세입자가 GPU 전체를 쓰기 때문입니다.
- **MPS의 값은 "처리량"이지만 격리는 아니다**: 실습 [1]에서 MPS 평균 지연은 Time-Slicing과 거의 같게 나왔지만(638 vs 626ms), 실습 [2a]에서 한 세입자가 몰리면 요청 수만큼 n등분하는 구조 탓에 정상 세입자의 p99가 **99.4초(61.9배)** 로 터졌습니다. 문헌도 같습니다 — Tally(2024)는 이상적 단독 실행 대비 p99 오버헤드가 Time-Slicing **252.3%**, MPS **345.0%** 라고 측정했습니다.[^13] 반대로 MPS는 워크로드가 잘 맞으면 최대 30% 성능 향상·20% 에너지 절감이 있고, MIG는 메모리 경합을 하드웨어로 막아 일관되지만 유연성이 떨어진다고 평가합니다.[^10]
- **그래서 GKE 문서도 이렇게 가른다**: MIG는 예측 가능한 처리량·지연이 필요한 추론에, Time-Sharing은 유휴 시간이 많은 버스트성 인터랙티브(개발·프로토타이핑)에, MPS는 소·중형 배치 작업의 처리량 극대화에 권장합니다.[^3]

### ③ OpenShift AI 2계층 설계 — MIG 프로덕션 + Time-Slicing 개발, 그리고 스케줄링 계약

핵심 원칙 하나: **같은 물리 GPU에 공유 방식 두 개를 섞지 않는다.** GPU Operator는 노드마다 하나의 공유 설정만 적용하고(time-slicing과 MPS는 상호 배타, MPS는 MIG와 동시 불가),[^12] MIG 프로필 변경은 노드를 비우고 다시 구성해야 합니다.[^4] 그래서 **노드 풀을 두 개로 나누는 것**이 출발점입니다.

| 계층 | 노드 풀 | GPU 설정 | 노출 리소스 | 하는 일 |
|---|---|---|---|---|
| **프로덕션 서빙** | `gpu-prod` (A100/H100 80GB) | MIG `all-1g.20gb` 또는 `all-balanced` (mixed) | single: `nvidia.com/gpu` 4개 / mixed: `nvidia.com/mig-1g.20gb` 등 | SLA 있는 KServe/vLLM 추론 |
| **개발·실험** | `gpu-dev` (같은 세대 또는 T4) | time-slicing `replicas: 4~8` + product `-SHARED` | `nvidia.com/gpu` 4~8개(실제 1장) | 노트북·파인튜닝 시험·평가 배치 |

> `all-1g.20gb` 같은 프로필은 GPU Operator의 mig-parted ConfigMap(기본 예시에 `"1g.20gb": 4` 포함)에 정의가 있어야 노드 라벨로 쓸 수 있습니다. `all-balanced`는 OpenShift GPU Operator 문서의 A100-80GB 기본 프리셋(`1g.10gb`×2 + `2g.20gb`×1 + `3g.40gb`×1)입니다.[^4]

**1) 복제하지 말고 강제하라 — Taint / Toleration**

```yaml
# 프로덕션 GPU 노드에 '서빙 전용' 테인트를 건다 (명령 예시)
# oc adm taint node <gpu-prod-node> workload=serving:NoSchedule
# 기본 테인트 nvidia.com/gpu 도 함께: GPU Operator가 내장 toleration을 가짐
# → GPU를 요청하는 Pod 중 serving toleration을 가진 것만 GPU 노드에 올라간다
```

```yaml
# 프로덕션 서빙 Pod(또는 RHOAI HardwareProfile)가 가져야 할 것
spec:
  nodeSelector:
    nvidia.com/mig.config: all-1g.20gb      # 이 MIG 프로필이 적용된 노드만
  tolerations:
    - key: nvidia.com/gpu
      operator: Exists
      effect: NoSchedule
    - key: workload
      value: serving
      operator: Equal
      effect: NoSchedule
  priorityClassName: prod-serving
  containers:
    - name: vllm
      resources:
        limits:
          nvidia.com/mig-1g.20gb: "1"       # mixed 전략의 리소스 이름. single 전략이면 nvidia.com/gpu: "1"
```

- OpenShift AI 3.6에서는 이 nodeSelector·toleration 조합을 **HardwareProfile**로 저장해 대시보드에서 모델 배포에 고르게 합니다.[^14] 노트북(Workbench)에는 기본 `nvidia.com/gpu` toleration이 이미 붙어 있지만, 커스텀 테인트를 걸면 HardwareProfile에 toleration을 명시해야 합니다.[^15]
- time-slicing 노드는 ConfigMap(`time-slicing-config`) → `ClusterPolicy.spec.devicePlugin.config` → 노드 라벨 `nvidia.com/device-plugin.config=<key>` 순서로 켭니다.[^14] 그러면 노드에 `nvidia.com/gpu.replicas=4`, `nvidia.com/gpu.product=A100-SXM4-80GB-SHARED` 같은 라벨이 붙고,[^8] 개발용 HardwareProfile은 이 라벨을 nodeSelector로 골라 잡습니다.

**2) 우선순위와 할당량 — PriorityClass + Kueue**

- **PriorityClass**: `prod-serving`(높음) > `batch` > `dev`. GPU가 모자랄 때 K8s 스케줄러가 낮은 우선순위 Pod를 evict할 수 있고, Kueue는 이 우선순위를 큐 안에서 씁니다.[^16]
- **Kueue**(Red Hat build v1.3): `LocalQueue` → `ClusterQueue`로 팀별 명목 할당량(nominalQuota)을 정하고, `coveredResources`에 **MIG 슬라이스 프로파일을 그대로 나열**합니다(`nvidia.com/mig-1g.20gb: 4` 등). 여러 ClusterQueue를 cohort로 묶으면 노는 할당량만 빌려 쓰고, 원래 주인에게 수요가 생기면 돌려줍니다. `withinClusterQueue: LowerPriority`로 두면 높은 우선순위 작업이 같은 슬라이스를 차지한 낮은 우선순위 작업을 **suspend → 나중에 재큐**합니다(작업은 체크포인트를 갖고 있어야 이어서 실행됩니다).[^16][^17]
- **RHOAI 3.x + Kueue 조합**: HardwareProfile이 LocalQueue를 가리키고, 모델 배포 화면에서 그 프로파일을 고르면 Kueue가 관리하는 큐를 통해 MIG 슬라이스에 배치됩니다.[^17]

```yaml
# Kueue ClusterQueue — MIG 프로파일을 자원으로 등록 (개념 예시)
apiVersion: kueue.x-k8s.io/v1beta1
kind: ClusterQueue
metadata:
  name: prod-mig-serving
spec:
  namespaceSelector: {}
  resourceGroups:
    - coveredResources: ["cpu", "memory", "nvidia.com/mig-1g.20gb"]
      flavors:
        - name: mig-1g20
          resources:
            - name: cpu
              nominalQuota: "64"
            - name: memory
              nominalQuota: "256Gi"
            - name: "nvidia.com/mig-1g.20gb"
              nominalQuota: "4"
  preemption:
    withinClusterQueue: LowerPriority
```

- **함정**: time-slicing 노드에서 K8s가 보는 "GPU 4개"는 실제로는 **1장**입니다.[^8] Kueue `coveredResources`에 `nvidia.com/gpu: 4`로 적으면 물리 GPU 4장이 아니라 **1장에 replica 4개를 광고한 것**을 4장으로 세는 셈이니, 용량 계획은 **replicas를 나눠 실제 물리 GPU 기준**으로 잡아야 합니다. 개발 큐가 프로덕션 cohort의 할당량을 빌려 쓰지 못하게 cohort를 분리하는 것도 이 때문입니다.

**3) 계기판과 함정 점검**

- **time-slicing에서는 DCGM-Exporter가 컨테이너별 메트릭을 못 붙입니다**(NVIDIA 문서 명시).[^8] 프로덕션 차지백은 MIG 노드에서 슬라이스별 GPU 메트릭 + 앱 레벨 토큰·요청 메트릭([11편 관측성](/posts/ai-sa-11-ai-observability-otel/))을 조합해 계산해야 합니다.
- **MIG 프로필은 배포 단위로 고정**하고 GitOps/MachineSet 라벨로 관리하세요. `nvidia.com/mig.config` 라벨을 바꾸는 순간 노드 드레인이 필요하고 반영까지 10~20분이 걸립니다.[^4] (GPU Operator 26.3부터 MIG Manager가 런타임에 노드별 ConfigMap을 자동 생성해 이 작업이 조금 나아졌습니다.[^4])
- **모델이 슬라이스보다 작아야 한다**: 20GB 슬라이스에 14GB 모델 + KV 캐시 2GB × 3건이면 딱 20GB입니다. KV가 조금만 커져도 그 세입자 혼자 OOM이 납니다(실습 [3]의 MIG 세입자 0 OOM률 92.1%). "슬라이스에 잘 들어가는 모델 + 최대 컨텍스트"를 계산해 HardwareProfile 이름에 적어 두세요(예: `mig-1g20-llama8b-int8-4k`).
- **MIG가 없는 GPU(T4·V100)는 Time-Slicing만** 쓸 수 있습니다.[^8] 이 노드는 개발 계층으로 분리하고 프로덕션에는 넣지 않는 게 깔끔합니다.

---

## 🧱 실무 수치와 도구: 2026년 12월 기준 세 방식 비교

| 항목 | MIG (Multi-Instance GPU) | Time-Slicing | MPS (Multi-Process Service) |
|---|---|---|---|
| **켜는 법** | ClusterPolicy `mig.strategy: single\|mixed` + 노드 라벨 `nvidia.com/mig.config=all-1g.20gb`[^4] | ConfigMap `time-slicing-config`(nvidia-gpu-operator ns) → ClusterPolicy `devicePlugin.config.name` → 노드 라벨 `nvidia.com/device-plugin.config=<key>`[^14] | ConfigMap `sharing.mps.replicas` (device plugin, 실험적)[^12] |
| **K8s에서 보이는 것** | single: `nvidia.com/gpu` = 슬라이스 수(예: 4), mixed: `nvidia.com/mig-1g.20gb` = 4[^4] | `nvidia.com/gpu` = replicas 수, `nvidia.com/gpu.replicas`, product `...-SHARED`[^8] | `nvidia.com/gpu` = replicas 수(실험적) |
| **격리** | SM·L2·대역폭·메모리 하드웨어 격리[^3] | 메모리·fault 격리 없음[^8] | 주소 공간만 분리, fault는 공유[^11] |
| **공정성 단위** | 슬라이스(리소스) | CUDA 프로세스 — Pod당 프로세스 수 제한 없음[^8] | 활성 요청/커널 — 몰린 세입자가 몫을 다 가져감(실습 2a) |
| **과다 예약과 요청 >1** | 불가(물리) | replicas로 가능. 2개 요청해도 2배 연산 보장 없음[^8] | replicas로 가능. 클라이언트당 메모리·연산 1/N 제한[^12] |
| **주요 제약** | 프로필 고정·드레인 재구성, T4/V100 미지원, 1g는 1/7 SM·1/8 대역폭 | 컨테이너별 DCGM 불가, OOM 전염, 워커 수 편중 | 실험적(device plugin v0.15.0부터), MIG와 동시 불가, 최대 60 컨텍스트, 모니터링이 서버에 뭉침 |
| **추천 워크로드** | 프로덕션 추론(QoS·SLA), 멀티테넌트 서빙 | 개발·노트북·CI 평가·프로토타입, 버스트 인터랙티브[^3] | 협력 배치·소형 배치 처리량(MPI류)[^3] |
| **측정된 대가** | 1g.20gb 단일 요청 5배 느림(실습 가정), 격리 대비 유연성↓[^10] | 2프로세스 공유 시 이상적 2배보다 +37.9%[^6], p99 오버헤드 252.3%[^13] | 메모리 경합 시 −30%, 유리 시 +30%[^10], p99 오버헤드 345.0%[^13] |

---

## 💻 5분 파이썬 실습: GPU 분할 서빙 시뮬레이터

외부 패키지 없이 파이썬 3 표준 라이브러리만으로 세 가지 질문에 답합니다.

1. **부하별 지연·비용** — 세입자 4개(모델 4개)를 A100 80GB 1장에 앉히는 5가지 방법(전용 4장·1장 통째·MIG 4분할·Time-Slicing 4공유·MPS 4공유)을 부하 5단계에서 비교. SLA 2초 만족 요청당 비용($/1M)까지.
2. **노이즈 네이버** — (a) 한 세입자만 10배 버스트할 때 옆 세입자 p99가 몇 배로 오염되는가. (b) 한 세입자가 워커 프로세스를 1개→4개로 늘리면 옆 세입자 몫이 1/2→1/5로 줄어드는가.
3. **메모리 공유 사고** — 80GB 한 장에 모델 4개(각 12GB)를 올리고 요청당 KV 2GB를 쓰는 상황에서, 한 세입자가 몰릴 때 OOM이 옆 세입자에게 번지는가.

````python
#!/usr/bin/env python3
"""GPU 분할 서빙 비교 시뮬레이터 — 파이썬 3 표준 라이브러리만 사용.

[1] 부하별 지연·처리량·비용 — 전용 4장 vs 1장 통째(1모델) vs MIG 4분할 vs Time-Slicing 4공유 vs MPS 4공유
[2] 노이즈 네이버 — (a) 한 세입자 버스트  (b) 워커 프로세스 수로 시간 점유율 뺏기
[3] 메모리 공유 사고 — OOM이 옆 세입자에게 번지는가 (80GB, 모델 4개 × 12GB)
"""
import heapq
import math
import random
import statistics
from collections import deque

SEED = 20261227
N = 4                      # 세입자(모델) 4개
HORIZON = 900.0            # 15분 시뮬레이션
WARMUP = 30.0              # 앞 30초는 버림
SOLO_MEAN = 0.300          # 초: GPU 1장을 혼자 쓸 때 요청 1건 평균 서비스 시간
SIGMA = 0.5                # 로그노말 서비스 시간 모양
MIG_SLOWDOWN = 5.0         # 1g.20gb(1/7 SM·1/8 대역폭) 단일 요청 지연 배수(가정)
SLICE_MS = 2.0             # Time-Slicing 퀀텀(고정 라운드로빈, 문헌 관측값 ≈2ms)
TS_EFF = 0.95              # Time-Slicing 효율: 퀀텀 사이 컨텍스트 스위치 5%
MPS_EFF = 0.98             # MPS 효율: 커널 동시 실행, 오버헤드 2%
GPU_PRICE = 3.43           # 가정: A100 80GB 온디맨드 $/GPU·hr (AWS p4de, 2026-12-26 관측)
SLA_S = 2.0                # 요청 SLA: 2초
MEM_GB = 80.0
MODEL_GB = 12.0
KV_GB = 2.0                # 요청 1건이 처리되는 동안 잡는 KV 캐시


def lognormal_draw(rng, mean=SOLO_MEAN, sigma=SIGMA):
    mu = math.log(mean) - sigma * sigma / 2
    return math.exp(rng.gauss(mu, sigma))


def gen_arrivals(rate_fn, rng, horizon=HORIZON, max_rate=None):
    """정규 포아송 도착 시각. rate_fn(t)는 초당 도착률(구간별 상수)."""
    if max_rate is None:
        max_rate = max(rate_fn(x) for x in range(0, int(horizon) + 1, 5))
    out, t = [], 0.0
    while True:
        t += rng.expovariate(max_rate)
        if t >= horizon:
            break
        if rng.random() < rate_fn(t) / max_rate:
            out.append(t)
    return out


def pct(values, p):
    if not values:
        return float('nan')
    s = sorted(values)
    k = min(len(s) - 1, max(0, int(math.ceil(p / 100 * len(s))) - 1))
    return s[k]


def summarize(events):
    """events: 세입자별 [(도착 시각, 지연 초)] — 창 안에 도착해 창 안에 끝난 요청만 집계."""
    lo, hi = WARMUP, HORIZON
    lats = [w for evs in events for (a, w) in evs if a >= lo and a + w <= hi]
    n_sla = sum(1 for w in lats if w <= SLA_S)
    span_h = (hi - lo) / 3600.0
    return {
        'mean_ms': statistics.fmean(lats) * 1000,
        'p99_ms': pct(lats, 99) * 1000,
        'sla_pct': n_sla / len(lats) * 100,
        'good_per_h': n_sla / span_h,
        'done_per_h': len(lats) / span_h,
    }


# ============================================================================
# 큐 시뮬레이터 3종 — 모두 (세입자별 이벤트, 세입자별 GPU 시간, 바쁜 시간)을 돌려준다
# ============================================================================

def sim_independent(jobs_by_tenant, work_fn, rng):
    """세입자마다 독립 서버(전용 GPU 1장 또는 MIG 슬라이스 1개). FIFO."""
    events = [[] for _ in range(N)]
    busy = 0.0
    for tid, jobs in enumerate(jobs_by_tenant):
        free = 0.0
        for a in jobs:
            w = work_fn(tid, rng)
            start = max(a, free)
            free = start + w
            events[tid].append((a, free - a))
            if start < HORIZON:
                busy += min(w, HORIZON - start)
    return events, [0.0] * N, busy


def sim_time_slicing(server_jobs, server_tenant, work_fn, rng):
    """GPU 1장을 프로세스(=서버)들 사이에 2ms 퀀텀 고정 라운드로빈으로 배분.
    서버마다 FIFO 큐 1개, GPU는 활성 서버를 순서대로 돌며 퀀텀씩 준다.
    """
    S = len(server_jobs)
    q = SLICE_MS / 1000.0
    idx = [0] * S
    queue = [deque() for _ in range(S)]
    active, remaining, job_arr = [False] * S, [0.0] * S, [0.0] * S
    rotation, current = deque(), None
    heap, seq = [], 0
    for sid in range(S):
        if server_jobs[sid]:
            heapq.heappush(heap, (server_jobs[sid][0], 0, seq, sid)); seq += 1
    events = [[] for _ in range(N)]
    gpu_time = [0.0] * N
    busy = 0.0
    while heap:
        t, kind, _, sid = heapq.heappop(heap)
        if t > HORIZON:
            break
        if kind == 0:                                  # 도착
            a = server_jobs[sid][idx[sid]]; idx[sid] += 1
            queue[sid].append((a, work_fn(server_tenant[sid], rng)))
            if idx[sid] < len(server_jobs[sid]):
                heapq.heappush(heap, (server_jobs[sid][idx[sid]], 0, seq, sid)); seq += 1
            if not active[sid]:
                active[sid] = True
                arr, rem = queue[sid].popleft()
                job_arr[sid], remaining[sid] = arr, rem
                if current is None:
                    current = sid
                    work = min(q, remaining[sid])
                    heapq.heappush(heap, (t + work / TS_EFF, 1, seq, sid)); seq += 1
                else:
                    rotation.append(sid)
        else:                                          # 퀀텀 종료
            work = min(q, remaining[sid])
            remaining[sid] -= work
            gpu_time[server_tenant[sid]] += work
            busy += work / TS_EFF
            if remaining[sid] <= 1e-12:
                events[server_tenant[sid]].append((job_arr[sid], t - job_arr[sid]))
                active[sid] = False
                if queue[sid]:
                    arr, rem = queue[sid].popleft()
                    job_arr[sid], remaining[sid] = arr, rem
                    active[sid] = True
                    rotation.append(sid)
            else:
                rotation.append(sid)
            current = None
            if rotation:
                nxt = rotation.popleft(); current = nxt
                work = min(q, remaining[nxt])
                heapq.heappush(heap, (t + work / TS_EFF, 1, seq, nxt)); seq += 1
    return events, gpu_time, busy


def sim_mps(server_jobs, server_tenant, work_fn, rng, eff=MPS_EFF):
    """MPS: 활성 요청들이 GPU를 동시에 n등분해 쓴다(프로세서 공유, 1/n 용량).
    세입자마다 동시에 여러 요청이 들어올 수 있다 — 커널 단위로 섞이므로 요청 수만큼 몫을 나눈다."""
    S = len(server_jobs)
    idx = [0] * S
    heap, seq = [], 0
    for sid in range(S):
        if server_jobs[sid]:
            heapq.heappush(heap, (server_jobs[sid][0], 0, seq, sid)); seq += 1
    remain, job_arr, job_ten = {}, {}, {}
    events = [[] for _ in range(N)]
    gpu_time = [0.0] * N
    busy, jid, t = 0.0, 0, 0.0
    while True:
        na = heap[0][0] if heap else float('inf')
        if remain:
            n = len(remain)
            rate = eff / n
            comp_id = min(remain, key=remain.get)
            next_comp = t + remain[comp_id] / rate
        else:
            rate, comp_id, next_comp = 0.0, None, float('inf')
        if min(na, next_comp) > HORIZON:
            break
        if na <= next_comp:
            dt = na - t
            if remain:
                for j in remain:
                    remain[j] -= dt * rate
                    gpu_time[job_ten[j]] += dt * rate
                busy += dt * eff
            t = na
            _, _, _, sid = heapq.heappop(heap)
            a = server_jobs[sid][idx[sid]]; idx[sid] += 1
            if idx[sid] < len(server_jobs[sid]):
                heapq.heappush(heap, (server_jobs[sid][idx[sid]], 0, seq, sid)); seq += 1
            remain[jid] = work_fn(server_tenant[sid], rng)
            job_arr[jid] = a
            job_ten[jid] = server_tenant[sid]
            jid += 1
        else:
            dt = next_comp - t
            for j in remain:
                remain[j] -= dt * rate
                gpu_time[job_ten[j]] += dt * rate
            busy += dt * eff
            t = next_comp
            a = job_arr.pop(comp_id)
            events[job_ten[comp_id]].append((a, t - a))
            del remain[comp_id]
    return events, gpu_time, busy


def slot_load(lam):
    """세입자 4개, 세입자당 초당 λ건 → 세입자(프로세스)마다 도착 시각 목록."""
    return ([gen_arrivals(lambda _t, r=lam: r, random.Random(SEED + 100 + i), max_rate=lam) for i in range(N)],
            list(range(N)))


# ============================================================================
# 실험 1: 부하별 지연·처리량·비용
# ============================================================================

def experiment_1():
    print('=' * 100)
    print('[1] 부하별 비교 — 세입자 4개(모델 4개), A100 80GB 1장 기준. SLA = 2초, GPU = $3.43/hr 가정')
    print('=' * 100)
    print('가정: 단일 요청 평균 300ms(로그노말 σ=0.5) · MIG 1g.20gb 배수 5.0x · TS 퀀텀 2ms·효율 95% · MPS 효율 98%')
    for lam in [0.1, 0.25, 0.4, 0.55, 0.7]:
        print()
        print(f'--- 세입자당 λ = {lam:.2f} rps (전체 도착 4λ = {4*lam:.1f} rps, 전체 부하 = {N*lam*SOLO_MEAN:.2f} GPU 상당) ---')
        base_jobs = [gen_arrivals(lambda _t, r=lam: r, random.Random(SEED + 100 + i), max_rate=lam) for i in range(N)]
        rows = []

        ev, _, _ = sim_independent(base_jobs, lambda tid, r: lognormal_draw(r), random.Random(SEED + 1))
        s = summarize(ev); g = 4
        rows.append(('전용 4장 (1모델=1GPU)', g, s['mean_ms'], s['p99_ms'], s['sla_pct'], s['done_per_h'],
                     g * GPU_PRICE / max(s['good_per_h'], 1e-9) * 1e6))

        ev, _, _ = sim_independent([base_jobs[0]], lambda tid, r: lognormal_draw(r), random.Random(SEED + 2))
        s = summarize(ev); g = 1
        rows.append(('1장 통째 (1모델만)', g, s['mean_ms'], s['p99_ms'], s['sla_pct'], s['done_per_h'],
                     g * GPU_PRICE / max(s['good_per_h'], 1e-9) * 1e6))

        ev, _, _ = sim_independent(base_jobs, lambda tid, r: lognormal_draw(r) * MIG_SLOWDOWN, random.Random(SEED + 3))
        s = summarize(ev); g = 1
        rows.append(('MIG 4분할 (1g.20gb×4)', g, s['mean_ms'], s['p99_ms'], s['sla_pct'], s['done_per_h'],
                     g * GPU_PRICE / max(s['good_per_h'], 1e-9) * 1e6))

        sj, st = slot_load(lam)
        ev, _, _ = sim_time_slicing(sj, st, lambda tid, r: lognormal_draw(r), random.Random(SEED + 4))
        s = summarize(ev); g = 1
        rows.append(('Time-Slicing 4공유', g, s['mean_ms'], s['p99_ms'], s['sla_pct'], s['done_per_h'],
                     g * GPU_PRICE / max(s['good_per_h'], 1e-9) * 1e6))

        ev, _, _ = sim_mps(sj, st, lambda tid, r: lognormal_draw(r), random.Random(SEED + 5))
        s = summarize(ev); g = 1
        rows.append(('MPS 4공유', g, s['mean_ms'], s['p99_ms'], s['sla_pct'], s['done_per_h'],
                     g * GPU_PRICE / max(s['good_per_h'], 1e-9) * 1e6))

        hdr = f"{'시나리오':<24}| {'GPU':>3} | {'평균(ms)':>9} | {'p99(ms)':>9} | {'SLA(≤2s)':>8} | {'완료/시간':>9} | {'$/1M SLA충족':>12}"
        print(hdr); print('-' * len(hdr))
        for name, g, mean_ms, p99_ms, sla, done_h, cost in rows:
            print(f'{name:<24}| {g:>3} | {mean_ms:>9.0f} | {p99_ms:>9.0f} | {sla:>7.1f}% | {done_h:>9.0f} | {cost:>11.0f}')


# ============================================================================
# 실험 2: 노이즈 네이버
# ============================================================================

def experiment_2():
    print()
    print('=' * 100)
    print('[2] 노이즈 네이버 — 세입자 0만 버스트 / 세입자 0만 워커 4개')
    print('=' * 100)
    base_lam, burst_lam, b0, b1 = 0.3, 3.0, 300.0, 480.0
    print(f'(a) 버스트: 기본 λ=0.3 rps/세입자, 세입자 0만 {b0:.0f}~{b1:.0f}초에 λ={burst_lam} (10배)')
    jobs = []
    for i in range(N):
        if i == 0:
            jobs.append(gen_arrivals(lambda t: burst_lam if b0 <= t < b1 else base_lam,
                                     random.Random(SEED + 200 + i), max_rate=burst_lam))
        else:
            jobs.append(gen_arrivals(lambda _t, r=base_lam: r, random.Random(SEED + 200 + i), max_rate=base_lam))
    sj, st = jobs, list(range(N))
    res = {}
    res['MIG 4분할'] = []
    for t in range(N):
        ev, _, _ = sim_independent([jobs[t]], lambda _t, r: lognormal_draw(r) * MIG_SLOWDOWN,
                                   random.Random(SEED + 11 + t))
        res['MIG 4분할'].append(ev[0])
    res['Time-Slicing'], _, _ = sim_time_slicing(sj, st, lambda tid, r: lognormal_draw(r), random.Random(SEED + 12))
    res['MPS'], _, _ = sim_mps(sj, st, lambda tid, r: lognormal_draw(r), random.Random(SEED + 13))

    print(f"{'방식':<14}| {'무고한 p99(평상시)':>16} | {'무고한 p99(버스트 중)':>18} | {'오염 배수':>7} | {'버스트 세입자 평균':>16} | {'버스트 세입자 p99':>14}")
    print('-' * 100)
    for name, per in res.items():
        inn_calm = [w for t in range(1, N) for (a, w) in per[t]
                    if WARMUP <= a < b0 and a + w <= HORIZON]
        inn_burst = [w for t in range(1, N) for (a, w) in per[t] if b0 <= a < b1 and a + w <= HORIZON]
        bst_burst = [w for (a, w) in per[0] if b0 <= a < b1 and a + w <= HORIZON]
        calm_p99, burst_p99 = pct(inn_calm, 99) * 1000, pct(inn_burst, 99) * 1000
        print(f"{name:<14}| {calm_p99:>13.0f} ms | {burst_p99:>15.0f} ms | {burst_p99/calm_p99:>6.1f}x | "
              f"{statistics.fmean(bst_burst)*1000:>13.0f} ms | {pct(bst_burst, 99)*1000:>11.0f} ms")
    print()

    print('(b) 프로세스 수 편중: 세입자 0은 워커를 항상 바쁘게(워커당 λ=4 rps), 나머지 3개는 λ=0.3 rps')
    for workers in [1, 4]:
        srv_jobs, srv_ten = [], []
        for tid in range(N):
            if tid == 0:
                for k in range(workers):
                    srv_jobs.append(gen_arrivals(lambda _t: 4.0, random.Random(SEED + 300 + k), max_rate=4.0))
                    srv_ten.append(0)
            else:
                srv_jobs.append(gen_arrivals(lambda _t, r=base_lam: r, random.Random(SEED + 300 + tid),
                                             max_rate=base_lam))
                srv_ten.append(tid)
        per, gpu_t, _ = sim_time_slicing(srv_jobs, srv_ten, lambda tid, r: lognormal_draw(r), random.Random(SEED + 21))
        inn = [w for t in range(1, N) for (a, w) in per[t] if a >= WARMUP and a + w <= HORIZON]
        bst = [w for (a, w) in per[0] if a >= WARMUP and a + w <= HORIZON]
        tot = sum(gpu_t) or 1.0
        print(f"  Time-Slicing 워커{workers}개: 무고한 3개 평균 {statistics.fmean(inn)*1000:6.0f} ms · p99 {pct(inn, 99)*1000:6.0f} ms | "
              f"세입자0 평균 {statistics.fmean(bst)*1000:6.0f} ms | GPU 점유: " +
              ', '.join(f'세입자{t}={gpu_t[t]/tot*100:.1f}%' for t in range(N)))
    print('  → 무고한 요청이 활성일 때 받는 GPU 몫: 워커 1개 = 1/2(50%), 워커 4개 = 1/5(20%)')
    # MIG는 워커 수와 무관 — 세입자 0의 워커 4개는 자기 슬라이스 안에서만 줄을 선다
    ev_mig = []
    t0 = sorted(a for k in range(4) for a in gen_arrivals(lambda _t: 4.0, random.Random(SEED + 300 + k), max_rate=4.0))
    ev0, _, _ = sim_independent([t0], lambda _t, r: lognormal_draw(r) * MIG_SLOWDOWN, random.Random(SEED + 22))
    ev_mig.append(ev0[0])
    for t in range(1, N):
        ev, _, _ = sim_independent([gen_arrivals(lambda _t, r=base_lam: r, random.Random(SEED + 300 + t),
                                                 max_rate=base_lam)],
                                   lambda _t, r: lognormal_draw(r) * MIG_SLOWDOWN, random.Random(SEED + 22 + t))
        ev_mig.append(ev[0])
    inn = [w for t in range(1, N) for (a, w) in ev_mig[t] if a >= WARMUP and a + w <= HORIZON]
    print(f"  MIG 4분할 (워커 4개)   : 무고한 3개 평균 {statistics.fmean(inn)*1000:6.0f} ms · p99 {pct(inn, 99)*1000:6.0f} ms | "
          f"세입자0은 자기 슬라이스 안에서만 대기")


# ============================================================================
# 실험 3: 메모리 공유 사고 — OOM은 옆 세입자에게 번지는가
# ============================================================================

def sim_memory(rate, burst_rate, mode, seed):
    """모델 4개 × 12GB = 48GB. 공유 풀(MPS/TS): GPU 80GB → KV 자유 32GB(2GB×16건).
    MIG 4×1g.20gb: 슬라이스마다 20GB → 모델 12GB + KV 4건.
    세입자 0은 300~480초에 burst_rate로 요청이 쏟아진다. 요청은 도착 즉시 KV 2GB를 예약하고 끝나면 반납.
    남은 자리가 없으면 그 요청은 OOM으로 거절된다."""
    rng = random.Random(seed)
    free_pool = MEM_GB - N * MODEL_GB          # 32GB
    slice_free = [20.0 - MODEL_GB] * N          # 8GB
    oom, total = [0] * N, [0] * N
    jobs = []
    for i in range(N):
        if i == 0:
            jobs.append(gen_arrivals(lambda t: burst_rate if 300.0 <= t < 480.0 else rate,
                                     random.Random(seed + 400 + i), max_rate=burst_rate))
        else:
            jobs.append(gen_arrivals(lambda _t, r=rate: r, random.Random(seed + 400 + i), max_rate=rate))
    idx = [0] * N
    heap, seq = [], 0
    for t in range(N):
        if jobs[t]:
            heapq.heappush(heap, (jobs[t][0], 0, seq, t)); seq += 1
    active, pending = [None] * N, [deque() for _ in range(N)]
    while heap:
        t, kind, _, tid = heapq.heappop(heap)
        if t > HORIZON:
            break
        if kind == 0:
            a = jobs[tid][idx[tid]]; idx[tid] += 1
            if idx[tid] < len(jobs[tid]):
                heapq.heappush(heap, (jobs[tid][idx[tid]], 0, seq, tid)); seq += 1
            if a >= WARMUP:
                total[tid] += 1
            if mode == 'mig':
                ok = slice_free[tid] >= KV_GB
                if ok:
                    slice_free[tid] -= KV_GB
            else:
                ok = free_pool >= KV_GB
                if ok:
                    free_pool -= KV_GB
            if not ok:
                oom[tid] += 1
                continue
            work = lognormal_draw(rng) * (MIG_SLOWDOWN if mode == 'mig' else 4.2)
            if active[tid] is None:
                active[tid] = (a, t + work)
                heapq.heappush(heap, (t + work, 1, seq, tid)); seq += 1
            else:
                pending[tid].append((a, work))
        else:
            a, _ = active[tid]
            if mode == 'mig':
                slice_free[tid] += KV_GB
            else:
                free_pool += KV_GB
            if pending[tid]:
                a2, work = pending[tid].popleft()
                active[tid] = (a2, t + work)
                heapq.heappush(heap, (t + work, 1, seq, tid)); seq += 1
            else:
                active[tid] = None
    return oom, total


def experiment_3():
    print()
    print('=' * 100)
    print('[3] 메모리 공유 사고 — 모델 4개 × 12GB = 48GB, GPU 80GB, 요청당 KV 2GB. OOM은 누구에게 떨어지나')
    print('=' * 100)
    print('평소 세입자당 λ=0.15 rps, 세입자 0이 300~480초에 λ=15 rps로 버스트. 요청은 도착 즉시 KV 2GB 예약, 끝나면 반납')
    for mode, name in [('mig', 'MIG 4분할'), ('ts', 'Time-Slicing')]:
        oom, total = sim_memory(0.15, 15.0, mode, SEED + (7 if mode == 'mig' else 8))
        inn_oom, inn_tot = sum(oom[1:]), sum(total[1:])
        print()
        print(f'[{name}]')
        print(f"  세입자별 OOM: {oom}  / 세입자별 도착: {total}")
        print(f"  세입자 0 OOM률 {oom[0]/total[0]*100:.1f}% | 무고한 3개 OOM률 {inn_oom/inn_tot*100:.1f}% "
              f"({inn_oom}/{inn_tot}건)")


if __name__ == '__main__':
    experiment_1()
    experiment_2()
    experiment_3()
````

### 실제 실행 결과 (`python3 gpu_slicing_lab.py`)

```text
====================================================================================================
[1] 부하별 비교 — 세입자 4개(모델 4개), A100 80GB 1장 기준. SLA = 2초, GPU = $3.43/hr 가정
====================================================================================================
가정: 단일 요청 평균 300ms(로그노말 σ=0.5) · MIG 1g.20gb 배수 5.0x · TS 퀀텀 2ms·효율 95% · MPS 효율 98%

--- 세입자당 λ = 0.10 rps (전체 도착 4λ = 0.4 rps, 전체 부하 = 0.12 GPU 상당) ---
시나리오                    | GPU |    평균(ms) |   p99(ms) | SLA(≤2s) |     완료/시간 |   $/1M SLA충족
-------------------------------------------------------------------------------------------
전용 4장 (1모델=1GPU)        |   4 |       311 |       986 |   100.0% |      1481 |        9262
1장 통째 (1모델만)            |   1 |       283 |       665 |   100.0% |       401 |        8546
MIG 4분할 (1g.20gb×4)     |   1 |      1865 |      5709 |    66.2% |      1481 |        3498
Time-Slicing 4공유        |   1 |       369 |      1347 |   100.0% |      1481 |        2315
MPS 4공유                 |   1 |       370 |      1226 |   100.0% |      1481 |        2315

--- 세입자당 λ = 0.25 rps (전체 도착 4λ = 1.0 rps, 전체 부하 = 0.30 GPU 상당) ---
시나리오                    | GPU |    평균(ms) |   p99(ms) | SLA(≤2s) |     완료/시간 |   $/1M SLA충족
-------------------------------------------------------------------------------------------
전용 4장 (1모델=1GPU)        |   4 |       325 |       969 |   100.0% |      3621 |        3789
1장 통째 (1모델만)            |   1 |       333 |      1024 |   100.0% |       927 |        3701
MIG 4분할 (1g.20gb×4)     |   1 |      2236 |      7827 |    57.6% |      3617 |        1648
Time-Slicing 4공유        |   1 |       467 |      2049 |    99.0% |      3621 |         957
MPS 4공유                 |   1 |       457 |      1731 |    99.9% |      3625 |         947

--- 세입자당 λ = 0.40 rps (전체 도착 4λ = 1.6 rps, 전체 부하 = 0.48 GPU 상당) ---
시나리오                    | GPU |    평균(ms) |   p99(ms) | SLA(≤2s) |     완료/시간 |   $/1M SLA충족
-------------------------------------------------------------------------------------------
전용 4장 (1모델=1GPU)        |   4 |       339 |      1088 |   100.0% |      5727 |        2396
1장 통째 (1모델만)            |   1 |       337 |      1048 |   100.0% |      1436 |        2389
MIG 4분할 (1g.20gb×4)     |   1 |      2976 |     10256 |    43.6% |      5714 |        1377
Time-Slicing 4공유        |   1 |       626 |      2719 |    96.8% |      5731 |         619
MPS 4공유                 |   1 |       638 |      2549 |    97.0% |      5727 |         618

--- 세입자당 λ = 0.55 rps (전체 도착 4λ = 2.2 rps, 전체 부하 = 0.66 GPU 상당) ---
시나리오                    | GPU |    평균(ms) |   p99(ms) | SLA(≤2s) |     완료/시간 |   $/1M SLA충족
-------------------------------------------------------------------------------------------
전용 4장 (1모델=1GPU)        |   4 |       347 |      1101 |   100.0% |      7846 |        1749
1장 통째 (1모델만)            |   1 |       336 |      1092 |   100.0% |      1990 |        1723
MIG 4분할 (1g.20gb×4)     |   1 |      6761 |     23013 |    20.3% |      7817 |        2159
Time-Slicing 4공유        |   1 |       980 |      4437 |    88.4% |      7846 |         494
MPS 4공유                 |   1 |       969 |      4540 |    88.3% |      7846 |         495

--- 세입자당 λ = 0.70 rps (전체 도착 4λ = 2.8 rps, 전체 부하 = 0.84 GPU 상당) ---
시나리오                    | GPU |    평균(ms) |   p99(ms) | SLA(≤2s) |     완료/시간 |   $/1M SLA충족
-------------------------------------------------------------------------------------------
전용 4장 (1모델=1GPU)        |   4 |       355 |      1112 |   100.0% |     10159 |        1351
1장 통째 (1모델만)            |   1 |       341 |      1094 |   100.0% |      2574 |        1333
MIG 4분할 (1g.20gb×4)     |   1 |     41982 |     90649 |     0.8% |      9397 |       46051
Time-Slicing 4공유        |   1 |      2393 |     10939 |    59.6% |     10154 |         567
MPS 4공유                 |   1 |      2536 |     13678 |    59.2% |     10154 |         570

====================================================================================================
[2] 노이즈 네이버 — 세입자 0만 버스트 / 세입자 0만 워커 4개
====================================================================================================
(a) 버스트: 기본 λ=0.3 rps/세입자, 세입자 0만 300~480초에 λ=3.0 (10배)
방식            |     무고한 p99(평상시) |     무고한 p99(버스트 중) |   오염 배수 |       버스트 세입자 평균 |    버스트 세입자 p99
----------------------------------------------------------------------------------------------------
MIG 4분할       |          7904 ms |            8218 ms |    1.0x |        234227 ms |      467061 ms
Time-Slicing  |          1750 ms |            3597 ms |    2.1x |         37348 ms |       74331 ms
MPS           |          1607 ms |           99430 ms |   61.9x |         39327 ms |      121416 ms

(b) 프로세스 수 편중: 세입자 0은 워커를 항상 바쁘게(워커당 λ=4 rps), 나머지 3개는 λ=0.3 rps
  Time-Slicing 워커1개: 무고한 3개 평균    897 ms · p99   3069 ms | 세입자0 평균 206928 ms | GPU 점유: 세입자0=73.1%, 세입자1=8.7%, 세입자2=9.2%, 세입자3=9.1%
  Time-Slicing 워커4개: 무고한 3개 평균   3168 ms · p99  10697 ms | 세입자0 평균 462476 ms | GPU 점유: 세입자0=73.3%, 세입자1=8.9%, 세입자2=8.6%, 세입자3=9.2%
  → 무고한 요청이 활성일 때 받는 GPU 몫: 워커 1개 = 1/2(50%), 워커 4개 = 1/5(20%)
  MIG 4분할 (워커 4개)   : 무고한 3개 평균   2155 ms · p99   7908 ms | 세입자0은 자기 슬라이스 안에서만 대기

====================================================================================================
[3] 메모리 공유 사고 — 모델 4개 × 12GB = 48GB, GPU 80GB, 요청당 KV 2GB. OOM은 누구에게 떨어지나
====================================================================================================
평소 세입자당 λ=0.15 rps, 세입자 0이 300~480초에 λ=15 rps로 버스트. 요청은 도착 즉시 KV 2GB 예약, 끝나면 반납

[MIG 4분할]
  세입자별 OOM: [2601, 0, 2, 0]  / 세입자별 도착: [2824, 121, 150, 124]
  세입자 0 OOM률 92.1% | 무고한 3개 OOM률 0.5% (2/395건)

[Time-Slicing]
  세입자별 OOM: [2569, 31, 23, 28]  / 세입자별 도착: [2825, 150, 124, 133]
  세입자 0 OOM률 90.9% | 무고한 3개 OOM률 20.1% (82/407건)
```

### 결과 읽기 3가지

| 항목 | 실험 1 · 부하별 비교 | 실험 2 · 노이즈 네이버 | 실험 3 · 메모리 공유 |
|---|---|---|---|
| **핵심 표** | λ=0.40: 전용 4장 339ms·p99 1,088ms·**$2,396/1M SLA충족** vs Time-Slicing 626ms·2,719ms·SLA 96.8%·**$619** vs MIG 2,976ms·10,256ms·SLA 43.6% vs MPS 638ms·2,549ms·$618. λ=0.70: MIG 41,982ms·p99 90,649ms, TS 2,393ms, MPS 2,536ms | 버스트 오염 배수: MIG **1.0x**(7,904→8,218ms) · TS **2.1x**(1,750→3,597ms) · MPS **61.9x**(1,607→99,430ms). 워커 1→4개: TS 무고한 평균 **897→3,168ms(3.5배)**·p99 3,069→10,697ms; MIG 무고한 2,155ms·7,908ms 그대로 | 무고한 3개 OOM률: MIG **0.5%(2/395건)** vs TS **20.1%(82/407건)**. 버스트 세입자 자신의 OOM률은 둘 다 90%대(92.1% vs 90.9%) |
| **왜** | 공유 방식은 λ=0.40(0.48 GPU 상당)까지 같은 1장으로 SLA를 지키며 비용을 1/4로 줄인다. 0.84 GPU 상당이 되면 TS/MPS는 포화(ρ≈0.84/0.95), MIG는 슬라이스당 0.2 GPU라 0.2×4=0.8에서 이미 포화. MIG의 1.5초대 지연은 서비스 자체가 5배 느려진 것 | TS는 프로세스당 1/4씩 보장되어 옆 세입자 버스트에 2배만 손해. MPS는 활성 요청 수만큼 n등분이라 몰린 세입자의 동시 요청이 몫을 다 가져가 62배 오염. TS는 워커 프로세스마다 차례가 가므로 워커 4개면 무고한 요청 몫이 1/2→1/5 | TS/MPS는 메모리 풀을 공유해 버스트 세입자의 KV(요청당 2GB × 대기열)가 32GB를 다 먹으면 무관한 세입자 요청도 거절. MIG는 세입자별 20GB 벽이 있어 그 세입자만 자기 슬라이스에서 92.1% OOM |
| **실무 결론** | SLA 2초 서빙은 1g.20gb(5배 지연)에 넣지 말고 2g/3g 슬라이스나 양자화 모델로. 공유 1장은 λ=0.40까지 $619/1M로 전용 4장의 1/4 — λ=0.70 넘으면 2장째나 Kueue 대기열·우선순위 | Time-Slicing은 "워커 1개" 규칙과 프로세스 수 모니터링이 필수, MPS는 동시 요청 상한·공정성 큐가 없으면 프로덕션 금지 | 프로덕션 세입자는 MIG(메모리 벽), 개발·배치는 time-slicing + max replicas/KV 상한 |

> **시뮬레이터 가정의 한계**: 단일 요청 평균 300ms(로그노말 σ=0.5), MIG 1g.20gb의 단일 요청 지연 5배(SM 1/7·대역폭 1/8의 중간 어림값), Time-Slicing 퀀텀 2ms·효율 95%, MPS 효율 98%, GPU 가격 $3.43/GPU·hr, KV 2GB/요청은 모두 **가정값**입니다. 2ms 퀀텀은 Gilman & Walls(2021)의 실측 관측, 지연·비용 배수는 문헌(CHEP 2024의 +37.9%, Tally 2024의 p99 252.3%/345.0%)와 앞뒤가 맞도록 잡은 장난감 파라미터입니다. 절대값이 아니라 **"어느 구간에서 무엇이 먼저 무너지는가"** 하는 구조와 상대 비교만 읽어 주세요. 실제 MIG 슬라이스 성능은 모델(대역폭 바운드 디코드 vs 연산 바운드 prefill)과 배치 크기에 따라 크게 달라지므로, 프로덕션 결정은 **대상 GPU에서 대상 모델로 직접 벤치마크**한 뒤 내려야 합니다.

---

## 🎯 SA 면접 방어 포인트 3가지

### 1. "GPU 1장에 모델 4개를 올려야 하는데, 어떤 분할을 쓰시겠어요?"
**"SLA가 있는 프로덕션은 MIG, 개발·버스트는 Time-Slicing, 협력 배치는 MPS(실험적)입니다. 격리와 밀도는 맞바꾸는 관계고, 비교는 'SLA를 만족한 요청당 비용'으로 합니다."**
- **프로덕션 계약이 있으면 MIG**: 슬라이스마다 SM·대역폭·메모리가 하드웨어로 갈려 옆 세입자가 뭘 하든 내 p99가 그대로입니다(실험 2a: 오염 배수 1.0x). 대가는 슬라이스 성능 고정(1g.20gb는 단일 요청 5배)과 프로필 조각 퍼즐·드레인 재구성입니다. 그래서 SLA 2초라면 `1g.20gb`(실험 1에서 SLA 43.6%)가 아니라 `2g.20gb`·`3g.40gb`, 또는 양자화 모델로 슬라이스에 맞는 설계를 제시합니다.
- **개발·노트북·평가는 Time-Slicing**: λ=0.40까지 SLA 96.8%, $619/1M로 전용 4장($2,396)의 약 1/4. 대신 ① 워커 프로세스 수가 시간 몫을 바꾸므로(실험 2b: 워커 1→4개에서 무고한 897→3,168ms) HardwareProfile에 "워커 1개" 규칙·프로세스 상한을 적고, ② 메모리·fault 격리가 없으니(실험 3: 무고한 OOM 20.1%) 프로덕션과 다른 노드 풀·쿼터에 둡니다.
- **MPS는 이름을 정확히**: "처리량은 좋지만 K8s device plugin에서 실험적이고 MIG와 동시에 못 켜며, 요청 단위로 몫을 나눠 몰린 세입자가 p99를 62배로 키웁니다(실험 2a). 한 팀의 협력 배치(MPS가 맞는 자리)에만 씁니다."
- **숫자로 말하기**: "1장을 4모델이 공유하면 λ=0.40에서 $619/1M SLA충족, λ=0.70(0.84 GPU 상당)에서 SLA 59.6%로 무너집니다 — 그 지점이 두 번째 GPU 또는 Kueue 대기열을 추가할 트리거입니다."

### 2. "Time-Slicing `replicas: 4`면 GPU 1장을 4배로 쓰는 건가요? 프로덕션 서빙에도 되나요?"
**"아니요. replicas는 과다 예약이고, 4배 처리량도 4배 연산 시간도 보장하지 않습니다. 격리·공정성·관측 세 가지가 프로덕션을 막습니다."**
- **정의부터**: time-slicing은 같은 물리 GPU를 4개 replica로 **광고**하고 CUDA가 2ms 퀀텀으로 프로세스들을 번갈아 실행합니다. NVIDIA 문서는 "replica 2개를 요청해도 비례한 연산력을 보장하지 않으며, 각 Pod는 제한 없이 프로세스를 돌릴 수 있고 GPU는 모든 프로세스에 동등한 시간을 준다"고 명시합니다.[^8] 문헌: 2프로세스 공유 시 이상적 2배보다 +37.9%, 4·8개에서는 추가 손실 없음.[^6]
- **격리 없음**: 메모리·fault 격리가 없어 한 세입자의 KV 버스트가 옆 세입자 OOM을 만듭니다(실험 3: 무고한 OOM 20.1% vs MIG 0.5%). "하나가 죽으면 모두가 죽는다"는 게 device plugin 문서의 표현입니다.[^12]
- **공정성은 프로세스 단위**: 여러 워커(예: `--workers 4`, 멀티 프로세스 서빙, 노트북 커널 여러 개)를 띄운 세입자가 몫을 더 가져갑니다. 실험 2b에서 워커 4개는 무고한 요청의 몫을 1/2→1/5로 줄여 평균 897→3,168ms로 만들었습니다. → **time-slicing 노드에서는 "Pod당 CUDA 프로세스 1개"를 규칙으로** 두고, 어기면 그 커널을 force-kill하도록 Admission/Lint로 강제하는 게 정직한 답입니다.
- **관측이 안 된다**: DCGM-Exporter가 time-slicing에서 컨테이너별 메트릭을 못 붙입니다.[^8] 차지백·SLO 대시보드를 만들려면 MIG(슬라이스별 메트릭) 또는 앱 레벨 토큰/요청 메트릭이 필요합니다.
- **면접 한 방**: *"time-slicing은 '개발 계층의 비용 절감 장치'지 '프로덕션의 격리 장치'가 아닙니다. 프로덕션은 MIG 슬라이스 + Kueue 할당량, 개발은 time-slicing 노드 + 워커 1개 규칙·별도 큐 — 노드 풀과 taint로 둘을 물리적으로 갈라 두는 게 제 답입니다."*

### 3. "OpenShift AI에서 남의 노트북이 프로덕션 GPU를 못 쓰게 하려면 어떻게 설계하시겠어요?"
**"노드 풀 분리 + taint/toleration + HardwareProfile + PriorityClass + Kueue quota·cohort, 그리고 재구성은 드레인 단위로 GitOps가 관리합니다."**
- **노드 풀**: `gpu-prod`(MIG `all-1g.20gb`, `nvidia.com/mig.config` 라벨)와 `gpu-dev`(time-slicing `replicas: 4~8`, `nvidia.com/device-plugin.config=dev-ts` 라벨). 같은 노드에서 두 공유 방식을 섞지 않습니다(MPS·time-slicing 상호 배타, MPS·MIG 불가).[^12] MIG 라벨 변경은 노드 드레인 + 10~20분 재구성이 필요하므로 프로파일은 배포 단위로 고정합니다.[^4]
- **스케줄링 계약**: GPU 노드에 기본 테인트 `nvidia.com/gpu`(GPU Operator가 내장 toleration)와 추가 테인트 `workload=serving:NoSchedule`. 프로덕션 Pod/HardwareProfile에만 그 toleration을 주고, 개발 워크벤치는 기본 toleration만 가지므로 프로덕션 노드에 못 올라갑니다.[^15] OpenShift AI 3.6 HardwareProfile은 nodeSelector·toleration을 저장하는 단위이고,[^14] Kueue를 켜면 HardwareProfile이 LocalQueue를 가리켜 큐를 거칩니다.[^17]
- **누가 먼저 받나**: PriorityClass `prod-serving` > `batch` > `dev`. Kueue ClusterQueue에 MIG 프로파일을 자원으로 등록하고(`coveredResources: nvidia.com/mig-1g.20gb: 4`), `withinClusterQueue: LowerPriority`로 높은 우선순위가 같은 슬라이스를 차지한 낮은 우선순위를 suspend→재큐합니다.[^16][^17] 개발·배치 ClusterQueue는 cohort를 분리해 프로덕션 명목 할당량을 빌려 쓰지 못하게 합니다.
- **함정 두 개**: ① time-slicing 노드의 "GPU 4개"는 실제 1장이므로 Kueue·용량 계획에서 **replicas로 나눠** 센다. ② MIG 재구성·`all-balanced` 같은 혼합 조각은 팀별 요구 용량에 고정해야 조각이 남지 않습니다(실험 1의 1g.20gb×4: 4/7 SM·8/8 메모리).
- **면접 한 방**: *"GPU 분할은 기술 선택이 아니라 테넌트 계약입니다. HardwareProfile로 '어떤 슬라이스·어떤 노드·어떤 우선순위'를 한 덩어리로 묶고, Kueue 할당량과 taint로 경계를 강제합니다. 그래서 노트북은 프로덕션 슬라이스에 스케줄될 방법 자체가 없습니다."*

### ✅ 프로덕션 체크리스트

- [ ] **워크로드 등급**: SLA 2초 프로덕션 추론 = MIG(2g.20gb 이상 또는 양자화), 개발·노트북·평가 = Time-Slicing, 협력 배치 = MPS(실험적, 별도 노드).
- [ ] **슬라이스에 모델+KV가 들어가는가**: 모델 가중치 + 최대 컨텍스트 KV를 합산해 프로필 이름에 박는다(`mig-1g20-...-4k`). 초과는 그 세입자 OOM.
- [ ] **time-slicing 규칙**: Pod당 CUDA 프로세스 1개(워커 1개), `replicas`는 실측으로 정한다(4~8 시작).
- [ ] **노드 풀·taint**: `nvidia.com/gpu` + `workload=serving:NoSchedule`, 프로덕션 HardwareProfile에만 toleration.
- [ ] **우선순위·할당량**: PriorityClass(`prod-serving`>`batch`>`dev`), Kueue ClusterQueue `coveredResources`에 MIG 프로파일 명시, cohort 분리, `withinClusterQueue: LowerPriority`.
- [ ] **재구성 절차**: MIG 프로필 변경은 드레인 + 10~20분 + GitOps 라벨 변경. 프로필은 배포 단위로 고정.
- [ ] **관측·차지백**: MIG 슬라이스별 GPU 메트릭 + 앱 토큰/요청 메트릭(time-slicing은 컨테이너별 DCGM 불가).
- [ ] **벤치마크 게이트**: [02편 RAG 평가](/posts/ai-sa-02-enterprise-rag-evals/)처럼 대상 GPU·대상 모델로 p99·SLA 통과율을 배포 전에 측정.

---

## ✅ 한 줄 정리
> GPU 분할은 "한 장을 잘게 팔기"가 아니라 **격리(MIG) · 밀도(Time-Slicing) · 처리량(MPS) 중 무엇을 프로덕션 계약으로 걸 것인가**를 고르는 일이다. 프로덕션은 MIG 슬라이스 + taint/toleration + PriorityClass + Kueue 할당량으로 격리하고, 개발·평가는 Time-Slicing 노드 풀에 워커 1개 규칙으로 가둔다. 비교는 GPU 사용률이 아니라 **SLA를 만족한 요청당 비용**으로 한다.

[^1]: Red Hat Developer, "How MIG maximizes GPU efficiency on OpenShift AI" (2025-02-06) — https://developers.redhat.com/articles/2025/02/06/how-mig-maximizes-gpu-efficiency-openshift-ai
[^2]: NVIDIA, "Supported MIG Profiles — Multi-Instance GPU User Guide" (A100/H100/H200/B200 테이블) — https://docs.nvidia.com/datacenter/tesla/mig-user-guide/latest/supported-mig-profiles.html
[^3]: Google Cloud, "About GPU sharing strategies in GKE" (비교표, 2026-12 갱신) — https://docs.cloud.google.com/kubernetes-engine/docs/concepts/timesharing-gpus
[^4]: NVIDIA, "MIG Support in OpenShift Container Platform — GPU Operator" (strategy single/mixed, 라벨, 드레인, 10~20분, GPU Operator 26.3 MIG Manager) — https://docs.nvidia.com/datacenter/cloud-native/openshift/latest/mig-ocp.html
[^5]: G. Gilman, R. Walls, "Characterizing concurrency mechanisms for NVIDIA GPUs under deep learning workloads", arXiv:2110.00459 (2021) — 고정 ≈2ms 라운드로빈 퀀텀 — https://arxiv.org/abs/2110.00459
[^6]: D. Gaponcic et al., "Improving overall GPU sharing and usage efficiency with Kubernetes", EPJ Web Conf. 337, 01079 (CHEP 2024) — A100 40GB, 2 프로세스 time-slicing 154.24s → 212.71s(+37.9%), 4·8 프로세스는 추가 손실 없음 — https://doi.org/10.1051/epjconf/202533701079
[^8]: NVIDIA, "Time-Slicing GPUs in Kubernetes — GPU Operator" (격리 없음, 프로세스 공정성, replicas, 노드 라벨, DCGM 제한) — https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/latest/gpu-sharing.html
[^9]: NVIDIA, "When to Use MPS — Multi-Process Service" — https://docs.nvidia.com/deploy/mps/latest/when-to-use-mps.html
[^10]: Adufu et al., "A comprehensive evaluation of spatial co-execution on GPUs using MPS and MIG technologies", arXiv:2604.22430 (2026) — MPS +30%/−30%, MIG 격리·유연성 — https://arxiv.org/html/2604.22430
[^11]: NVIDIA MPS 문서, "Memory Protection and Error Containment" — 치명적 fault는 같은 GPU 클라이언트 전체에 보고 — https://docs.nvidia.com/deploy/mps/latest/when-to-use-mps.html
[^12]: NVIDIA, "k8s-device-plugin — Shared Access to GPUs" (time-slicing/MPS 상호 배타, MPS 실험적, MIG와 MPS 동시 불가, 클라이언트당 1/N 메모리·연산) — https://github.com/NVIDIA/k8s-device-plugin
[^13]: "Tally: Non-Intrusive Performance Isolation for Concurrent Deep Learning Workloads", arXiv:2410.07381 (2024) — 이상 단독 대비 p99 오버헤드 Time-Slicing 252.3%, MPS 345.0% — https://arxiv.org/html/2410.07381v2
[^14]: Red Hat, "Red Hat OpenShift AI 3.6 — Set up hardware profiles and accelerators" (HardwareProfile의 nodeSelector·toleration, GPU time slicing ConfigMap·ClusterPolicy·노드 라벨) — https://docs.redhat.com/en/documentation/red_hat_openshift_ai/3.6/configure-header_set_up_hardware_profiles_and_accelerators
[^15]: AI on OpenShift, "NVIDIA GPUs — taints and tolerations" — https://ai-on-openshift.io/odh-rhoai/nvidia-gpus/
[^16]: Red Hat, "Improve GPU utilization with Kueue in OpenShift AI" (2025-05-22) — cohort 빌림, PriorityClass, suspend/requeue — https://developers.redhat.com/articles/2025/05/22/improve-gpu-utilization-kueue-openshift-ai
[^17]: Red Hat Developer, "Implement GPU-as-a-Service with Kueue and NVIDIA MIG" (2026-06-29), 및 "GPU Quota Management with Kueue on Red Hat OpenShift AI" (Red Hat build of Kueue v1.3, ClusterQueue·coveredResources·LowerPriority preemption) — https://developers.redhat.com/articles/2026/06/29/implement-gpu-as-a-service-kueue , https://redhatquickcourses.github.io/kueue/kueue/1/index.html
