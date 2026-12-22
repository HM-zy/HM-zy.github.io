---
title: "[AI SA 실전 13] 멀티 LoRA 서빙 — GPU 1장에 고객사 24곳의 어댑터를 얹고, 배치를 섞고, 격리하는 법"
date: 2026-12-23 08:00:00 +0900
categories: [Project, AI SA 실전]
tags: [MultiLoRA, LoRA, vLLM, SGMV, Punica, FairSharing, GPU, Serving, LLMOps, SolutionArchitect, AI]
image:
  path: /assets/img/posts/2026-12-23-ai-sa-13-multi-lora-serving.png
  alt: 투명한 GPU 챔버 안의 푸른 베이스 모델 큐브에 여러 색의 LoRA 어댑터 카드가 꽂혀 있고, 색깔 클립을 단 요청 토큰들이 하나의 컨베이어 벨트로 모여 유리 믹서 관에서 여러 색이 나란히 처리되며, 오른쪽 벽에는 상주 어댑터 카드가 걸려 있고 빨간 게이트 앞에 붉은 토큰 무리가 대기하는 3D 아이소메트릭 일러스트
---

*"고객사 24곳이 각자 자기 데이터로 파인튜닝한 모델을 따로 써야 한다고 합니다. 그럼 GPU를 24장 사야 하나요? 견적서를 어떻게 쓰죠?"*

엔터프라이즈 AI PoV에서 파인튜닝이 끝나면 반드시 이 질문이 옵니다. **"고객사마다 모델 하나"**로 그리면 GPU 24장, 서빙 파드 24개, 모델 레지스트리·모니터링·롤백 절차도 24벌이 됩니다. 그런데 정작 24개 모델은 **같은 베이스 모델 하나에서 LoRA로 뽑아낸 작은 어댑터(adapter)** 일 때가 대부분입니다. 어댑터 하나는 베이스 모델의 **0.5% 안팎** 크기입니다.

[06편 vLLM GPU 서빙](/posts/ai-sa-06-vllm-serving-optimization/)에서 Continuous Batching·PagedAttention으로 GPU 1장의 처리량을 5배 올렸다면, 오늘은 그 GPU 1장 위에 **서로 다른 파인튜닝 모델 24개**를 얹는 **멀티 LoRA 서빙(Multi-LoRA Serving)**을 다룹니다. 핵심은 세 가지 — **메모리**(어댑터는 작다), **배치 믹싱**(어댑터가 달라도 한 배치에 섞는다), **격리**(트래픽을 몰아치는 고객사에게 GPU를 다 내주지 않는다)입니다.

![투명한 GPU 챔버 안의 푸른 베이스 모델 큐브에 여러 색의 LoRA 어댑터 카드가 꽂혀 있고, 색깔 클립을 단 요청 토큰들이 하나의 컨베이어 벨트로 모여 유리 믹서 관에서 여러 색이 나란히 처리되며, 오른쪽 벽에는 상주 어댑터 카드가 걸려 있고 빨간 게이트 앞에 붉은 토큰 무리가 대기하는 3D 아이소메트릭 일러스트](/assets/img/posts/2026-12-23-ai-sa-13-multi-lora-serving.png)
_베이스 모델은 하나, 색깔 카드가 고객사별 LoRA 어댑터 — 한 배치 안에서 여러 색을 섞어 처리하고, 빨간 게이트(쿼터)가 한 고객사의 독점을 막는다_

> **이 글에서 하는 일**: 외부 API·GPU 없이 파이썬 3 표준 라이브러리만으로 **A100 80GB 1장 + 고객사 24개사 LoRA 어댑터** 서버를 시뮬레이션합니다. 5분(300초) 동안 요청 **1,430건**(입력 1,484,213토큰 · 출력 359,815토큰)이 들어오고, 32%를 차지하는 테넌트0이 120~150초에 **초당 8건 버스트**를 냅니다. 네 안을 비교합니다.
>
> - **A. 테넌트별 전용 GPU(풀 모델 복제) 24장**: 완료 302.7초, 가동률 **24.7%**, 비용 **$5.78**, p95 **23.0초**.
> - **B. 단일 GPU · 단일 어댑터 배치(한 번에 한 고객사)**: 완료 **435.3초**(300초 창을 넘김), p95 **280.6초**, 60초 내 완료 **63.2%**. 어댑터 교체는 47회·**7.1초**뿐 — 느린 진짜 이유는 교체가 아니라 **23개사가 기다리는 것**입니다.
> - **C. 단일 GPU · 혼합 어댑터 연속 배치(SGMV)**: 완료 309.6초, p95 **46.9초**, 60초 내 완료 100%, 비용 **$0.258**(A 대비 22.4분의 1). 평균 배치 **35.9 시퀀스**에 서로 다른 어댑터 **11개**가 섞여 돕니다.
> - **D. C + 테넌트 쿼터 24 + 청크 프리필 2,048**: 소형 23개사 p95 **46.5 → 16.9초**, TTFT p95 **34.5 → 1.30초**. 대신 버스트를 낸 테넌트0은 47.2 → **94.2초**로 느려집니다(60초 초과 244건 전부 테넌트0). 최장 반복(iteration) 시간도 1.46 → **0.25초**.
> - **어댑터 메모리**: rank 16(7개 모듈, fp16) **83.9MB** = 베이스 8B(16.1GB)의 **0.52%**. 24개사 어댑터를 **전부 합쳐도 2.70GB** — 80GB 한 장에 충분히 다 올라갑니다.

---

## 🍽️ 일상 비유: 주방 하나에 24개 지점의 "양념 카드"

대형 프랜차이즈 본점에 주방이 하나 있습니다. **기본 조리법(베이스 모델)** 은 모든 지점이 공유합니다. 지점마다 다른 건 **양념 카드 한 장(LoRA 어댑터)** — 카드에는 그 지점만의 비율이 적혀 있고, 주방 설비 전체 크기의 0.5%도 안 됩니다. 그런데 지점장 24명이 이렇게 말합니다. "우리 지점 전용 주방을 하나씩 주세요."

### 1. A — "지점마다 별도 주방 24개" (전용 GPU)
주방이 24개라 서로 안 겹치고 빠릅니다(p95 23.0초). 하지만 지점마다 주문량이 달라서, 작은 지점 주방은 하루 종일 불을 꺼 두는 시간이 대부분입니다. **24개 주방의 평균 가동률이 24.7%** — 들어간 돈은 $5.78입니다. 버스트가 난 테넌트0의 주방만 그 순간 바빠 p95 26.1초, 나머지는 3.5초입니다.

### 2. B — "주방 1개, 양념 카드는 한 번에 한 장만" (단일 어댑터 배치)
주방을 하나로 줄이고 양념 카드를 벽에 하나만 걸어 둡니다. 카드를 바꿔 끼우는 일(교체)이 귀하니까 **"지금 걸린 카드의 주문을 다 처리할 때까지"** 그 카드만 씁니다. 걸려 있는 카드로 들어온 주문이 없어지면, 그 순간 가장 많이 밀린 지점의 카드로 바꿉니다.

문제는 카드 교체가 아닙니다 — 전체 435초 중 교체는 **47회, 7.1초(1.6%)** 뿐입니다. 진짜 문제는 **카드가 걸리지 않은 23개 지점이 줄을 서서 기다리는 것**입니다. 지분 32%로 가장 큰 테넌트0의 카드가 한참 걸려 있는 동안, 다른 23개사 주문은 카드가 바뀔 때까지 멈춰 있습니다. **나머지 23개사 p95 318.8초**, 전체 기준 60초 안에 끝난 주문은 **63.2%**, 300초 창 안에 다 못 끝내 435.3초에야 마무리됩니다.

> 이게 vLLM의 `--max-loras` **기본값이 1**인 상태와 같습니다. "LoRA 서빙 켰으니 된다"고 하고 기본값을 그대로 두면 이 구조가 됩니다.

### 3. C — "양념 카드 24장을 벽에 다 걸어 두고, 한 솥에서 여러 접시를" (혼합 배치 + SGMV)
24장 카드를 전부 벽에 걸어 둡니다(합쳐서 2.7GB, 공간 걱정 없음). 그리고 한 번에 여러 테이블의 주문을 **한 솥(배치)에 올렸다가**, 접시마다 자기 접시에 해당하는 카드의 양념만 얹어 내보냅니다. 기본 조리는 한 번, 양념만 접시별로 — 이게 **SGMV(Segmented Gather Matrix-Vector) 커널**입니다.

결과는 GPU 가동률 **99.9%**, 평균 배치 **35.9 시퀀스 안에 어댑터 11개가 섞여**서 돌고, 비용은 **$0.258**로 떨어집니다. p95는 46.9초, 60초 내 완료는 100%입니다.

### 4. D — "한 지점이 양념을 독점하지 못하게, 긴 주문은 잘게 썰어" (쿼터 + 청크 프리필)
C의 "100%"에는 착시가 있습니다. 테넌트0이 버스트를 내는 30초 동안, C의 줄(FIFO)에는 테넌트0 주문이 먼저 가득 차고 그 뒤에 선 작은 지점들이 함께 기다립니다. **나머지 23개사의 TTFT p95가 34.5초** — 첫 글자를 받기까지 34초 걸린 겁니다.

D는 두 가지를 겁니다. ① **테넌트 쿼터**: 한 고객사가 동시에 차지할 수 있는 배치 자리를 24개(64석의 37.5%)로 제한하고, 빈 자리는 테넌트 간 라운드로빈으로 채웁니다. ② **청크 프리필**: 계약서처럼 3,000토큰짜리 긴 프롬프트는 한 번에 다 읽지 않고 한 반복에 2,048토큰씩만 읽습니다(그동안 다른 접시의 디코드가 계속 흐릅니다).

→ **소형 23개사 p95 46.5 → 16.9초, TTFT 34.5 → 1.30초**. 60초를 넘긴 244건은 **전부 테넌트0**이고, 나머지 23개사 819건은 최대 20.7초 안에 끝났습니다. 대신 테넌트0은 p95 94.2초로 느려집니다. 공정성은 공짜가 아닙니다 — 표를 어디에 그을지는 계약의 문제입니다.

---

## 🔍 3분 핵심 개념: 멀티 LoRA 서빙의 5가지 장치

### 1. LoRA = 베이스 가중치는 얼리고, 작은 델타 행렬만 학습한다
LoRA(저랭크 적응)는 원래 가중치 `W`는 그대로 두고, 두 개의 작은 행렬 `A`(r×d_in), `B`(d_out×r)만 학습해 `W + (α/r)·B·A`로 계산합니다. rank `r`은 보통 8~64입니다.

Llama-3-8B급(32층 · hidden 4096 · KV 1024 · FFN 14336)의 어텐션·FFN 7개 모듈에 rank 16 LoRA를 붙이면 학습 파라미터는 **4,194만 개 = 전체 8.03B의 0.52%**, fp16으로 **83.9MB**입니다.

| rank | 어댑터 1개(fp16) | 베이스 16.1GB 대비 |
|---|---|---|
| 8 | 41.9MB | 0.26% |
| 16 | **83.9MB** | **0.52%** |
| 64 | 335.5MB | 2.09% |

24개사(21곳 rank 16 + 3곳 rank 64) 어댑터를 다 합쳐도 **2.70GB** — 베이스 16.1GB의 17.2%입니다. A100 80GB에서 베이스(16.1GB) + 어댑터(2.7GB) + 여유(2GB)를 빼면 **59.6GB**가 남고, 토큰당 KV 캐시(0.125MB)로 **약 488,000토큰**을 담을 수 있습니다. "LoRA 24개 = 모델 24개"가 아닙니다. (KServe 문서 기준 어댑터 1개는 보통 **50~500MB**로 안내합니다.)

단, LoRA는 **지식 주입이 아니라 행동·형식·도메인 어조의 조정**입니다. 새로운 사실 지식은 RAG의 일이고([02편 RAG & Evals](/posts/ai-sa-02-enterprise-rag-evals/)), LoRA와 RAG는 둘 중 하나가 아니라 함께 씁니다.

### 2. 배치 믹싱 — 어댑터가 달라도 한 배치에서 한 번에: SGMV
디코드 1스텝은 메모리 대역폭에 묶여 있어(8B fp16 16GB를 매 스텝 읽음) **배치 안에 요청이 몇 개 있든 기본 가중치 읽기(8ms)는 똑같습니다.** 그런데 어댑터가 다르면 "어느 요청에 어느 어댑터를 적용할지"가 필요합니다. 여기서 나온 게 **Punica: Multi-Tenant LoRA Serving**(MLSys 2024)의 **SGMV 커널**입니다.

- **기본 항 `W·x`** 는 배치 전체에 한 번의 큰 행렬곱으로 처리합니다.
- **어댑터 항 `B·(A·x)`** 는 요청마다 다른 어댑터 가중치를 **세그먼트 단위로 모아(gather)** 계산하고 결과를 제자리로 **흩어놓는(scatter)** 방식으로 한 커널에서 처리합니다.

그래서 **한 배치에 서로 다른 고객사 어댑터가 섞여도** GPU가 놀지 않습니다. 오늘 시뮬레이션 C·D는 섞인 배치에 **5% 커널 오버헤드**를 가정했는데도(공정한 가정을 일부러 넣었습니다) 단일 어댑터 배치(B)와 비교하면 **p95가 6배 짧고(46.9 vs 280.6초), 60초 내 완료율은 100% vs 63.2%** 입니다. B는 300초 창 안에 끝내지도 못해 435.3초에야 마무리됐습니다.

**vLLM에서의 설정** (공식 문서 기준):
- `--enable-lora`: LoRA 서빙 켜기
- `--lora-modules name=path name2=path2` (또는 JSON으로 `base_model_name` 지정): 기동 시 어댑터 등록. 요청은 OpenAI API의 `model` 파라미터에 **어댑터 이름**을 넣어 보내면 됩니다 → `/v1/models`에 베이스와 어댑터가 같이 보입니다.
- `--max-loras` (**기본값 1**): 한 배치에 동시에 넣는 어댑터 수. 여기를 1로 두면 오늘의 B가 됩니다. 뜨거운 어댑터 수만큼 올리세요.
- `--max-lora-rank` (**기본값 16**): 어댑터 최대 rank. 가장 큰 어댑터의 rank로 맞추고 과하게 크게 잡지 않습니다.
- `--max-cpu-loras`: CPU 메모리에 대기시킬 어댑터 수(≥ max_loras)
- 런타임 로딩: `VLLM_ALLOW_RUNTIME_LORA_UPDATING=True`일 때 `POST /v1/load_lora_adapter`·`/v1/unload_lora_adapter`로 동적 로드/해제. 문서가 **보안 경고**(격리된 신뢰 환경에서만)를 붙여 두었으니, 외부 입력으로 어댑터 경로를 바꿀 수 있게 두면 안 됩니다([07편 가드레일](/posts/ai-sa-07-prompt-injection-guardrails/)의 신뢰 경계).

### 3. 어댑터가 수십~수천 개가 되면: 계층 캐시와 페이징
24개는 다 VRAM에 올라가지만, 고객사가 수백~수천 곳이면 어댑터도 VRAM보다 커집니다. 이때의 해법이 **S-LoRA**(MLSys 2024, 수천 개 동시 어댑터를 1장 GPU에) · **LoRAX**(Predibase) 같은 시스템입니다. 공통 원리는 **모델 가중치와 같은 페이징 기법을 어댑터 가중치에도 적용**하고, 자주 쓰는 어댑터는 GPU(핫 셋), 나머지는 CPU RAM(`--max-cpu-loras`), 차가운 것은 스토리지에 두는 계층 캐시입니다. 운영 포인트는 **핫 셋 크기(max_loras)를 실제 트래픽 분포에 맞추고**, 어댑터 스왑이 잦지 않게 라우팅하는 것입니다.

### 4. 라우팅과 격리 — LoRA도 테넌트다
어댑터를 한 GPU에 얹는 순간, [08편 멀티테넌트 게이트웨이](/posts/ai-sa-08-multitenant-gateway-fairness/)의 문제가 GPU 안으로 들어옵니다.
- **라우팅**: 요청 → 어댑터 이름 매핑은 게이트웨이/프록시에서 합니다. LiteLLM 같은 프록시에 **semantic router**를 붙여 질문 내용에 맞는 어댑터로 보내는 구성도 Red Hat OpenShift AI 블로그에서 소개됩니다. [01편 FinOps 라우터](/posts/ai-sa-01-finops-router/)의 라우팅·비용 귀속과도 이어집니다.
- **격리**: 공유 GPU에서 한 테넌트가 배치·KV를 독점하면 다른 테넌트의 꼬리 지연이 터집니다(오늘 C→D). 테넌트 쿼터·가중치 공정 분배·우선순위로 완화합니다.
- **프리필 청크**: 긴 프롬프트 한 건이 배치 전체의 디코드를 멈추는 것을 막습니다(vLLM의 chunked prefill). 오늘 C의 최장 반복 1.46초 → D 0.25초.
- **접근 제어**: "A고객사 요청이 B고객사 어댑터로 라우팅"되는 일도 권한 문제입니다. 어댑터 이름은 게이트웨이가 인증된 테넌트 컨텍스트로 결정하고, 사용자 입력에서 받지 않습니다([04편 RAG ACL](/posts/ai-sa-04-agentic-rag-acl-guardrails/)·[07편](/posts/ai-sa-07-prompt-injection-guardrails/)).
- **관측·비용 분배**: [11편 OpenTelemetry](/posts/ai-sa-11-ai-observability-otel/)의 스팬에 `adapter_name`·rank·토큰 수를 붙이면, GPU 1장 비용을 고객사별로 정확히 쪼갤 수 있습니다.

### 5. 실무에서는 어디에 있나
- **vLLM**: `--enable-lora` + `--lora-modules` + `--max-loras`가 표준 조합. 오늘 실습의 C가 이 구조입니다.
- **Red Hat OpenShift AI / KServe**: `LLMInferenceService` CR에 `spec.model.lora.adapters`(이름·URI), `maxAdapters`(→ `--max-loras`), `maxRank`(→ `--max-lora-rank`), `maxCpuAdapters`(→ `--max-cpu-loras`)를 선언합니다. Red Hat AI Inference 3.6 문서에서는 LoRA 어댑터 서빙이 **Developer Preview**로 표시되어 있고, OpenShift AI 위에 vLLM + LoRA + LiteLLM semantic router를 얹는 레퍼런스 구성이 공개되어 있습니다.
- 그 밖에 **Hugging Face TGI**(`LORA_ADAPTERS`), **LoRAX**, **TensorRT-LLM**도 멀티 LoRA를 지원합니다.

---

## 🎯 실습 전 체감 포인트 — 코드를 보기 전에 이 네 숫자만

1. **GPU 24장의 대가는 지연이 아니라 돈이다**: A(p95 23.0초, $5.78) vs C(p95 46.9초, $0.258) — 지연은 2배 차이인데 비용은 **22.4배** 차이. A의 GPU 가동률은 24.7%였습니다.
2. **기본값 `max_loras=1`의 세계(B)는 교체가 아니라 HoL(head-of-line)로 무너진다**: 교체 7.1초 vs p95 280.6초.
3. **C의 "100% 완료" 뒤에는 소형 고객사 34.5초 TTFT 대기가 숨어 있다**: D의 쿼터로 소형사 TTFT 1.30초·p95 16.9초. 대신 버스트를 낸 테넌트0은 94.2초로 느려진다.
4. **배치 35.9개 안에 어댑터 11개가 섞여 돈다**: 이게 SGMV가 없으면 불가능한 숫자다.

---

## 💻 5분 파이썬 실습: Multi-LoRA 서빙 시뮬레이터

외부 패키지 없이 파이썬 3 표준 라이브러리만으로 반복(iteration) 단위 시뮬레이션을 돌립니다. 모델 비용 구조는 간단합니다 — **디코드 1스텝 = 가중치 읽기 8ms + 시퀀스당 0.17ms**, **프리필 = 9,000토큰/초**, **어댑터 교체 = 0.15초**, **A100 80GB = $3.0/시간**을 가정했습니다. 요청은 Zipf 롱테일(24개사, 1위 32%·상위 4개사 61.9%·상위 8개사 77.3%)로 초당 4건이 300초간 들어오고, 테넌트0이 120~150초에 초당 8건을 더 쏩니다. 2번 고객사는 계약서 검토라 40%가 2,800~3,600토큰짜리 긴 프롬프트입니다.

```python
"""
[AI SA 실전 13] Multi-LoRA 서빙 시뮬레이터
- A100 80GB 1장, Llama-3-8B급 베이스(8B, fp16) + 고객사(테넌트) 24개사 전용 LoRA 어댑터
- 5분(300초) 트래픽: 기본 초당 4건(Zipf 롱테일 24개사) + 테넌트0이 120~150초에 초당 8건 버스트
- 비교 정책:
  A. 테넌트별 전용 GPU(풀 모델 복제 24장)
  B. 단일 GPU + 단일 어댑터 배치(한 번에 한 고객사만, 교체 시 0.15초)
  C. 단일 GPU + 혼합 어댑터 연속 배치(SGMV), 어댑터 24개 전부 VRAM 상주
  D. C + 테넌트 동시 시퀀스 쿼터(24) + 청크 프리필(2,048토큰)
"""
import math
import random
from collections import Counter, deque

SEED = 42
N_TENANTS = 24
ZIPF_S = 1.15
SPAN = 300.0
REQ_RATE = 4.0
BURST_TENANT, BURST_START, BURST_END, BURST_RATE = 0, 120.0, 150.0, 8.0
LONG_TENANT = 2          # 2번 고객사는 계약서 검토라 긴 프롬프트가 40%

MAX_SEQS = 64            # iteration당 최대 동시 시퀀스
STEP_BASE = 0.008        # A100 80GB·8B fp16 디코드 1스텝 고정 시간(가중치 16GB 읽기, 2TB/s)
STEP_PER_TOK = 0.00017   # 스텝당 시퀀스 1개 추가 시 증가하는 연산 시간
PREFILL_TPS = 9000.0     # 프리필 처리율(토큰/초)
SWAP_S = 0.15            # 어댑터 1개 GPU 적재 비용(전송+배치 메타 갱신) 가정
QUOTA = 24               # D: 테넌트별 동시 시퀀스 상한
CHUNK_PREFILL = 2048     # D: iteration당 프리필 토큰 예산
SGMV_OVERHEAD = 1.05     # 혼합 어댑터 배치 커널 오버헤드 5% 가정
GPU_HOUR = 3.0           # A100 80GB 시간당 비용($)


def make_requests(seed=SEED):
    rng = random.Random(seed)
    w = [1.0 / (i + 1) ** ZIPF_S for i in range(N_TENANTS)]
    shares = [x / sum(w) for x in w]

    raw = []  # (arrive, tenant)
    t = 0.0
    while True:
        t += rng.expovariate(REQ_RATE)
        if t > SPAN:
            break
        raw.append((t, rng.choices(range(N_TENANTS), weights=shares)[0]))
    t = BURST_START
    while True:
        t += rng.expovariate(BURST_RATE)
        if t >= BURST_END:
            break
        raw.append((t, BURST_TENANT))
    raw.sort()

    reqs = []
    for i, (arr, ten) in enumerate(raw):
        p_long = 0.40 if ten == LONG_TENANT else 0.08
        prompt = rng.randint(2800, 3600) if rng.random() < p_long else rng.randint(500, 1100)
        reqs.append({"id": i, "tenant": ten, "prompt": prompt,
                     "out": rng.randint(100, 400), "arrive": arr})
    return reqs, shares


REQS, SHARES = make_requests()


def pct(values, q):
    v = sorted(values)
    return v[min(len(v) - 1, max(0, math.ceil(len(v) * q) - 1))]


def simulate(mode, reqs=REQS):
    """mode: 'dedicated'(전용 GPU 1장) | 'single' | 'mixed' | 'quota'(공유 GPU 1장)"""
    n = len(reqs)
    pref_left = [r["prompt"] for r in reqs]
    gen = [0] * n
    first_at = [None] * n
    done_at = [None] * n
    t = idx = 0.0
    idx = 0
    waiting = deque()
    wt = [deque() for _ in range(N_TENANTS)]
    rr = 0
    running = []
    active_adapter = None
    swaps = 0
    busy = swap_time = max_iter = 0.0
    decode_iters = decoded = 0
    mix = []                      # 배치별 서로 다른 어댑터 수

    def pending():
        return bool(waiting) or any(wt)

    while idx < n or running or pending():
        if not running and not pending():
            t = max(t, reqs[idx]["arrive"])
        while idx < n and reqs[idx]["arrive"] <= t:
            if mode == "quota":
                wt[reqs[idx]["tenant"]].append(idx)
            else:
                waiting.append(idx)
            idx += 1

        # ---------- 배치 입장 ----------
        swap_this = 0.0
        if mode == "single":
            if not running:                       # 현재 어댑터 요청이 다 빠졌으면 교체
                has_active = any(reqs[j]["tenant"] == active_adapter for j in waiting)
                if not has_active and waiting:
                    cnt = Counter(reqs[j]["tenant"] for j in waiting)
                    active_adapter = max(cnt, key=cnt.get)
                    swaps += 1
                    swap_this = SWAP_S
            if active_adapter is not None:
                keep = deque()
                while waiting and len(running) < MAX_SEQS:
                    j = waiting.popleft()
                    (running if reqs[j]["tenant"] == active_adapter else keep).append(j)
                keep.extend(waiting)
                waiting = keep
        elif mode in ("dedicated", "mixed"):
            while waiting and len(running) < MAX_SEQS:
                running.append(waiting.popleft())
        else:                                     # quota: 테넌트 라운드로빈 + 쿼터
            cnt = Counter(reqs[j]["tenant"] for j in running)
            progressed = True
            while len(running) < MAX_SEQS and progressed:
                progressed = False
                for k in range(N_TENANTS):
                    ten = (rr + k) % N_TENANTS
                    if len(running) >= MAX_SEQS:
                        break
                    if wt[ten] and cnt[ten] < QUOTA:
                        running.append(wt[ten].popleft())
                        cnt[ten] += 1
                        progressed = True
                rr = (rr + 1) % N_TENANTS
        if not running:
            continue

        # ---------- 프리필(긴 프롬프트는 D에서만 2,048토큰씩 잘라서) ----------
        prefill = 0
        budget = CHUNK_PREFILL if mode == "quota" else 10 ** 12
        for j in running:
            if pref_left[j] > 0 and budget > 0:
                take = min(pref_left[j], budget)
                pref_left[j] -= take
                prefill += take
                budget -= take

        # ---------- 디코드(어댑터가 섞인 배치는 SGMV 커널 5% 오버헤드) ----------
        decoders = [j for j in running if pref_left[j] == 0]
        step = 0.0
        if decoders:
            tok_cost = STEP_PER_TOK * len(decoders)
            if mode in ("mixed", "quota") and len({reqs[j]["tenant"] for j in decoders}) > 1:
                tok_cost *= SGMV_OVERHEAD
            step = STEP_BASE + tok_cost

        it_time = max(prefill / PREFILL_TPS + step + swap_this, 1e-6)
        t += it_time
        busy += it_time
        swap_time += swap_this
        max_iter = max(max_iter, it_time)
        if decoders:
            decode_iters += 1
            decoded += len(decoders)
            mix.append(len({reqs[j]["tenant"] for j in decoders}))
        for j in decoders:
            gen[j] += 1
            if first_at[j] is None:
                first_at[j] = t
            if gen[j] == reqs[j]["out"]:
                done_at[j] = t
        running = [j for j in running if done_at[j] is None]

    return {
        "makespan": t, "busy": busy, "swaps": swaps, "swap_time": swap_time,
        "decoded": decoded, "decode_iters": decode_iters, "max_iter": max_iter,
        "lat": [done_at[i] - reqs[i]["arrive"] for i in range(n)],
        "ttft": [first_at[i] - reqs[i]["arrive"] for i in range(n)],
        "mix": mix, "ids": [r["id"] for r in reqs],
    }


def report(name, r, gpus, gpu_s=None, id_list=None):
    """r: simulate() 결과(또는 테넌트별 전용 GPU 결과를 합친 것). gpu_s: 총 GPU·초."""
    id_list = id_list or r["ids"]
    lat, ttft = r["lat"], r["ttft"]
    small = [x for x, i in zip(lat, id_list) if REQS[i]["tenant"] != 0]
    small_ttft = [x for x, i in zip(ttft, id_list) if REQS[i]["tenant"] != 0]
    t0 = [x for x, i in zip(lat, id_list) if REQS[i]["tenant"] == 0]
    if gpu_s is None:            # 공유 GPU: makespan × GPU 수
        gpu_s = r["makespan"] * gpus
    cost = gpu_s / 3600 * GPU_HOUR
    util = r["busy"] / gpu_s * 100
    sla = sum(1 for x in lat if x <= 60.0) / len(lat) * 100
    avg_batch = r["decoded"] / max(1, r["decode_iters"])
    avg_mix = sum(r["mix"]) / max(1, len(r["mix"]))
    print(f"\n=== {name} ===")
    print(f"GPU {gpus}장 | 완료까지 {r['makespan']:.1f}초 | GPU 가동률 {util:.1f}% | 비용 ${cost:.3f} (요청 1,000건당 ${cost/len(lat)*1000:.2f})")
    print(f"종단 지연 p50 {pct(lat,.5):.1f}s · p95 {pct(lat,.95):.1f}s · 최대 {max(lat):.1f}s | TTFT p95 {pct(ttft,.95):.2f}s | 60초 내 완료 {sla:.1f}%")
    print(f"평균 배치 {avg_batch:.1f} 시퀀스 · 서로 다른 어댑터 {avg_mix:.1f}개 | 최장 iteration {r['max_iter']:.2f}s | 어댑터 교체 {r['swaps']}회 · 교체 대기 {r['swap_time']:.1f}s")
    print(f"테넌트0 p95 {pct(t0,.95):.1f}s | 나머지 23개사 p95 {pct(small,.95):.1f}s · TTFT p95 {pct(small_ttft,.95):.2f}s")


n_req = len(REQS)
print(f"요청 {n_req}건 · 총 입력 {sum(r['prompt'] for r in REQS):,}토큰 · 총 출력 {sum(r['out'] for r in REQS):,}토큰")
print(f"테넌트0 비중 {SHARES[0]*100:.1f}% · 상위 4개사 {sum(SHARES[:4])*100:.1f}% · 상위 8개사 {sum(SHARES[:8])*100:.1f}%")

# ---------- A: 테넌트별 전용 GPU 24장 (각 GPU는 자기 고객사 요청만 처리) ----------
A = {"lat": [], "ttft": [], "ids": [], "busy": 0.0, "decoded": 0, "decode_iters": 0,
     "swaps": 0, "swap_time": 0.0, "max_iter": 0.0, "mix": [], "makespan": 0.0}
A_gpu_s, A_ids = 0.0, []
for ten in range(N_TENANTS):
    sub = [r for r in REQS if r["tenant"] == ten]
    r = simulate("dedicated", sub)
    A_gpu_s += r["makespan"]
    A["makespan"] = max(A["makespan"], r["makespan"])
    for k in ("lat", "ttft", "mix", "ids"):
        A[k] += r[k]
    for k in ("busy", "decoded", "decode_iters", "swaps", "swap_time"):
        A[k] += r[k]
    A["max_iter"] = max(A["max_iter"], r["max_iter"])
report("A. 테넌트별 전용 GPU (풀 모델 복제 24장)", A, 24, gpu_s=A_gpu_s, id_list=A_ids)

B = simulate("single")
C = simulate("mixed")
D = simulate("quota")
report("B. 단일 GPU · 단일 어댑터 배치 (한 번에 한 고객사)", B, 1)
report("C. 단일 GPU · 혼합 어댑터 연속 배치(SGMV)", C, 1)
report(f"D. C + 테넌트 쿼터 {QUOTA} + 청크 프리필 {CHUNK_PREFILL:,}", D, 1)

# ---------- LoRA 어댑터 메모리 계산 (Llama-3-8B급 32층: hidden 4096, KV 1024, FFN 14336, 7개 모듈, fp16) ----------
def adapter_mb(rank, hidden=4096, kv=1024, inter=14336, layers=32):
    per_layer = rank * (2 * (hidden * 2) + (hidden + kv) * 2 + (hidden + inter) * 3)
    return per_layer * layers * 2 / 1e6

print("\n=== LoRA 어댑터 메모리 (Llama-3-8B급 7개 모듈, fp16) ===")
for rk in (8, 16, 64):
    print(f"rank {rk:>2}: {adapter_mb(rk):6.1f} MB  (베이스 8B fp16 16,060 MB의 {adapter_mb(rk)/16060*100:.2f}%)")
total_ad = sum(adapter_mb(64 if i >= 21 else 16) for i in range(N_TENANTS))
print(f"24개사 어댑터 합계: {total_ad:.1f} MB ({total_ad/1024:.2f} GB) — 베이스 16.1 GB 대비 {total_ad/16060*100:.1f}%")
kv_mb = 32 * 8 * 128 * 2 * 2 / 1024 / 1024    # 토큰당 KV 캐시(MB)
free = 80 * 1024 - 16060 - total_ad - 2048
print(f"토큰당 KV {kv_mb:.3f} MB → 남은 {free/1024:.1f} GB로 약 {free/kv_mb:,.0f}토큰 KV 캐시")
```

### 실제 실행 결과 (Python 3, 고정 시드 — 그대로 재현됩니다)

```text
요청 1430건 · 총 입력 1,484,213토큰 · 총 출력 359,815토큰
테넌트0 비중 32.0% · 상위 4개사 61.9% · 상위 8개사 77.3%

=== A. 테넌트별 전용 GPU (풀 모델 복제 24장) ===
GPU 24장 | 완료까지 302.7초 | GPU 가동률 24.7% | 비용 $5.784 (요청 1,000건당 $4.04)
종단 지연 p50 2.8s · p95 23.0s · 최대 29.2s | TTFT p95 12.41s | 60초 내 완료 100.0%
평균 배치 1.9 시퀀스 · 서로 다른 어댑터 1.0개 | 최장 iteration 0.74s | 어댑터 교체 0회 · 교체 대기 0.0s
테넌트0 p95 26.1s | 나머지 23개사 p95 3.5s · TTFT p95 0.39s

=== B. 단일 GPU · 단일 어댑터 배치 (한 번에 한 고객사) ===
GPU 1장 | 완료까지 435.3초 | GPU 가동률 99.9% | 비용 $0.363 (요청 1,000건당 $0.25)
종단 지연 p50 33.1s · p95 280.6s · 최대 387.9s | TTFT p95 277.57s | 60초 내 완료 63.2%
평균 배치 14.3 시퀀스 · 서로 다른 어댑터 1.0개 | 최장 iteration 8.35s | 어댑터 교체 47회 · 교체 대기 7.1s
테넌트0 p95 36.9s | 나머지 23개사 p95 318.8s · TTFT p95 315.59s

=== C. 단일 GPU · 혼합 어댑터 연속 배치(SGMV) ===
GPU 1장 | 완료까지 309.6초 | GPU 가동률 99.9% | 비용 $0.258 (요청 1,000건당 $0.18)
종단 지연 p50 22.1s · p95 46.9s · 최대 55.3s | TTFT p95 34.46s | 60초 내 완료 100.0%
평균 배치 35.9 시퀀스 · 서로 다른 어댑터 11.0개 | 최장 iteration 1.46s | 어댑터 교체 0회 · 교체 대기 0.0s
테넌트0 p95 47.2s | 나머지 23개사 p95 46.5s · TTFT p95 34.54s

=== D. C + 테넌트 쿼터 24 + 청크 프리필 2,048 ===
GPU 1장 | 완료까지 317.4초 | GPU 가동률 99.9% | 비용 $0.264 (요청 1,000건당 $0.18)
종단 지연 p50 11.3s · p95 88.5s · 최대 104.9s | TTFT p95 78.31s | 60초 내 완료 82.9%
평균 배치 32.7 시퀀스 · 서로 다른 어댑터 10.6개 | 최장 iteration 0.25s | 어댑터 교체 0회 · 교체 대기 0.0s
테넌트0 p95 94.2s | 나머지 23개사 p95 16.9s · TTFT p95 1.30s

=== LoRA 어댑터 메모리 (Llama-3-8B급 7개 모듈, fp16) ===
rank  8:   41.9 MB  (베이스 8B fp16 16,060 MB의 0.26%)
rank 16:   83.9 MB  (베이스 8B fp16 16,060 MB의 0.52%)
rank 64:  335.5 MB  (베이스 8B fp16 16,060 MB의 2.09%)
24개사 어댑터 합계: 2768.2 MB (2.70 GB) — 베이스 16.1 GB 대비 17.2%
토큰당 KV 0.125 MB → 남은 59.6 GB로 약 488,350토큰 KV 캐시
```

### 한 표로 비교

| 항목 | A. 전용 GPU 24장 | B. 단일 GPU · 단일 어댑터 배치 | C. 단일 GPU · 혼합 배치(SGMV) | D. C + 쿼터 24 + 청크 프리필 |
|---|---|---|---|---|
| GPU | 24장 | 1장 | 1장 | 1장 |
| 완료까지 | 302.7초 | **435.3초** (300초 창 초과) | 309.6초 | 317.4초 |
| GPU 가동률 | 24.7% | 99.9% | 99.9% | 99.9% |
| 비용 (요청 1,000건당) | $5.78 ($4.04) | $0.363 ($0.25) | **$0.258 ($0.18)** | $0.264 ($0.18) |
| 종단 지연 p50 / p95 | 2.8 / 23.0초 | 33.1 / **280.6초** | 22.1 / 46.9초 | 11.3 / 88.5초 |
| 나머지 23개사 p95 · TTFT p95 | 3.5초 · 0.39초 | 318.8초 · 315.6초 | 46.5초 · 34.5초 | **16.9초 · 1.30초** |
| 테넌트0 p95 | 26.1초 | 36.9초 | 47.2초 | 94.2초 |
| 60초 내 완료 | 100% | 63.2% | 100% | 82.9% (초과 244건 전부 테넌트0) |
| 평균 배치 · 어댑터 종류 | 1.9 · 1.0 | 14.3 · 1.0 | **35.9 · 11.0** | 32.7 · 10.6 |
| 최장 반복(iteration) | 0.74초 | 8.35초 | 1.46초 | **0.25초** |
| 어댑터 교체 | 0회 | 47회 · 7.1초 | 0회 | 0회 |

### 결과에서 반드시 짚어야 할 5가지

1. **A의 24장은 4분의 3이 놀았다.** 가동률 24.7% — 작은 고객사 20여 곳은 배치가 1~2개짜리라 GPU가 매 스텝 가중치 16GB만 읽고 끝났습니다. 비용은 C의 22.4배($5.78 vs $0.258)인데 p95는 2배(23.0 vs 46.9초)입니다. "전용 GPU면 무조건 빠르다"는 비용을 안 본 말입니다.

2. **B를 망친 건 어댑터 교체가 아니라 대기다.** 교체는 47회·7.1초(전체 시간의 1.6%)에 불과했지만, 나머지 23개사 819건 중 **512건이 60초를 넘겼고**(p95 318.8초), 300초 안에 다 끝나지도 못했습니다(435.3초). 배치 평균이 14.3으로 그럭저럭 보이는 건 1위 테넌트0이 32%를 차지해 그 카드가 오래 걸려 있기 때문 — 1위의 지분이 조금만 낮았어도 배치는 더 잘게 쪼개졌을 겁니다. **vLLM 기본값 `--max-loras 1`이 바로 이 상태**입니다.

3. **C는 배치 믹싱만으로 GPU 1장이 24장의 일을 한다.** 배치 35.9개 안에 어댑터 11개가 섞여도 5% 커널 오버헤드 가정을 넣고 GPU 가동률 99.9%, p95 46.9초, 비용 $0.258. A와 비교하면 비용은 22분의 1, 지연은 2배 — SA가 고객에게 먼저 제안해야 하는 표가 이 표입니다.

4. **C의 "60초 내 완료 100%"는 소형 고객사가 낸 것이다.** 테넌트0 버스트가 FIFO 큐를 채우는 30여 초 동안, 나머지 23개사의 TTFT p95가 34.5초까지 올라갑니다. D는 쿼터 24 + 청크 프리필로 소형 23개사 p95를 16.9초(−64%), TTFT를 1.30초(−96%)로 낮췄고 60초 초과는 0건(최대 20.7초)이 됩니다. 대신 테넌트0 p95는 47.2 → 94.2초. **"공정성 쿼터는 전체 평균 p95를 오히려 나쁘게 보이게 만든다"** — 그 숫자는 버스트를 낸 고객사의 것이고, 지켜진 쪽은 23개사입니다. 계약서가 누구의 SLO를 보장하는지에 따라 C와 D 중 무엇을 기본으로 할지가 갈립니다.

5. **긴 프롬프트 한 건이 배치 전체를 1.46초 멈춘다.** C의 최장 반복은 1.46초(그 순간 계약서 3,000토큰 프롬프트 여러 개가 한꺼번에 프리필됨) — 그 시간 동안 같은 배치의 다른 스트림들은 토큰을 하나도 못 받습니다. D는 프리필을 2,048토큰씩 잘라 최장 반복을 **0.25초**로 낮췄습니다. TTFT만 보는 모니터링으로는 안 보이는, **토큰 간 지연(ITL)** 을 지키는 장치입니다.

### 이 시뮬레이터가 일부러 모델링하지 않은 것
- **어댑터가 수십 개를 넘어 수백·수천 개**가 되면 24개 전부 상주는 불가능합니다. C·D는 "24개는 다 VRAM에 올라간다"는 가정이고, LRU 스왑·CPU 캐시(`--max_cpu_loras`)·S-LoRA식 페이징은 다루지 않았습니다.
- **B의 정책은 교체를 최소화하는 쪽**("한 고객사를 다 처리한 뒤 교체")으로 두었습니다. 반복마다 어댑터를 바꾸는 구현은 교체 비용만으로 더 나쁩니다.
- **어댑터는 모두 같은 베이스 모델·아키텍처에서 나왔고 rank ≤ 64**라고 가정했습니다. 베이스가 다르면 모델을 따로 떠야 합니다.
- 상수(가중치 16GB·2TB/s → 8ms, 시퀀스당 0.17ms, 프리필 9,000토큰/초, SGMV 오버헤드 5%, 교체 0.15초, $3.0/GPU·시간)는 **A100 80GB·8B fp16 기준의 가정치**입니다. GPU·모델·rank·양자화가 바뀌면 다시 계산해야 합니다.
- KV 캐시 상한(약 488,000토큰)은 이 트래픽 규모(최대 동시 64 시퀀스)에서 병목이 아니어서 계산만 하고 제한을 걸지 않았습니다.
- 어댑터별 **품질·평가**(어댑터가 정말 그 고객사에 맞는 답을 하는지)는 [02편 Evals](/posts/ai-sa-02-enterprise-rag-evals/)의 영역으로 남겨 두었습니다.

---

## 🛡️ SA 면접 방어 포인트 3가지

### Q1. "고객사 24곳이 각자 파인튜닝 모델을 원합니다. GPU 24장을 견적에 넣을까요?"
> **답변 방향**: "먼저 24개가 **같은 베이스 모델에서 LoRA로 뽑은 어댑터**인지 확인합니다. 그렇다면 전용 GPU 24장을 먼저 제안할 이유가 없습니다. rank 16 어댑터 하나가 베이스 8B의 0.52%(83.9MB)이고 24개를 합쳐도 2.7GB라서, A100 80GB 1장에 베이스 16.1GB + 어댑터 2.7GB를 올리고 KV 캐시로 60GB를 남길 수 있습니다. vLLM 멀티 LoRA로 `--max-loras`를 뜨거운 어댑터 수만큼 올리면 한 배치에 고객사 어댑터를 섞어 처리합니다. 오늘 시뮬레이션에서 24장(가동률 24.7%, $5.78, p95 23.0초)과 1장 혼합 배치($0.258, p95 46.9초)를 비교했을 때 비용은 22분의 1, 지연은 2배였습니다. 다만 두 가지를 함께 말씀드립니다: ① 규제·계약상 완전한 물리 격리가 요구되는 고객사는 전용 GPU로 떼고, ② 공유 GPU에서는 테넌트 쿼터·SLO를 계약해야 합니다. 베이스 모델이 서로 다른 어댑터(예: 8B와 70B)는 GPU도 나눠야 합니다. 그리고 LoRA는 **행동·형식**을 맞추는 것이지 새 지식을 넣는 게 아니어서, 지식은 RAG로 붙입니다."

### Q2. "어댑터가 섞인 배치가 성능이 떨어지지 않나요? `max_loras`는 어떻게 잡죠?"
> **답변 방향**: "섞인 배치에는 커널 오버헤드가 있습니다. Punica의 SGMV처럼 기본 가중치 행렬곱은 배치 전체가 공유하고, 어댑터별 항만 세그먼트 단위로 gather/scatter 하기 때문에 오버헤드는 수% 수준입니다 — 저는 5%로 보수적으로 잡고 계산했는데도 혼합 배치(C)는 단일 어댑터 배치(B)보다 p95가 6배 짧고(46.9 vs 280.6초), 60초 내 완료가 100% vs 63.2%, 300초 창 안에 끝났습니다(B는 435.3초). `max_loras`는 **동시에 뜨거운 어댑터 수**로 잡습니다. vLLM 기본값이 1이라 그대로 두면 배치가 어댑터 하나에 묶여서 B처럼 됩니다 — 오늘 B는 교체 시간은 7초뿐인데도 23개사가 318초를 기다렸고 300초 창을 못 지켰습니다. `max_lora_rank`는 실제 어댑터 중 최대 rank(예: 64)까지만 잡아 메모리 낭비를 막고, 차가운 어댑터는 `max_cpu_loras`·계층 캐시로 둡니다. 설정 후에는 **어댑터별 p95와 배치당 어댑터 수**를 지표로 봅니다."

### Q3. "한 고객사가 트래픽을 몰아치면 다른 고객사는 어떻게 보호하나요?"
> **답변 방향**: "공유 GPU에서 공정성은 **배치 자리와 프리필 시간** 두 곳에서 깨집니다. 먼저 FIFO 그대로 두면(오늘 C) 버스트를 낸 테넌트0 뒤에 줄이 서서, 겉으로는 전 요청 60초 내 완료 100%인데 **나머지 23개사의 TTFT p95가 34.5초**였습니다. 테넌트별 동시 시퀀스 쿼터(배치 64석 중 24석 상한)와 테넌트 간 라운드로빈 입장을 넣으면(D) 소형 23개사 p95 16.9초·TTFT 1.30초, 60초 초과 0건이 되고, 대신 버스트를 낸 테넌트0은 94.2초로 느려집니다. 두 번째는 긴 프롬프트입니다 — 계약서 3,000토큰 한 건이 반복 하나를 1.46초 멈췄고 그동안 다른 스트림이 멈춥니다. 프리필을 2,048토큰씩 청크로 잘라 최장 반복을 0.25초로 줄였습니다. 정리하면 ① 테넌트 쿼터·가중 공정 분배, ② 청크 프리필, ③ 어댑터별·테넌트별 p95와 TTFT·ITL을 SLO로 계약 — 이 세 가지를 표준 템플릿에 넣고, 고객사별 전용 GPU를 원하면 그 가격을 따로 제시합니다."

---

## 📌 오늘의 한 줄 요약
**고객사 24곳의 파인튜닝 모델은 GPU 24장이 아니라 베이스 모델 1장 + 어댑터 2.7GB로 충분하다 — 단, `max_loras`를 1(기본값)로 두면 23개사가 기다리고(교체 7초가 아니라 HoL이 318초를 만든다), 어댑터를 섞는 SGMV 배치와 테넌트 쿼터·청크 프리필까지 있어야 소형 고객사의 TTFT가 34.5초에서 1.3초로 내려온다.**
