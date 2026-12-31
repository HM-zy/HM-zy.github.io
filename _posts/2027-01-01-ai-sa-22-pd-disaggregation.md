---
title: "[AI SA 실전 22] Prefill–Decode 분리 서빙(PD Disaggregation) — 긴 프롬프트 하나가 남의 답변을 2초 멈추게 한다: KV 전송·P:D 비율·청킹의 줄다리기"
date: 2027-01-01 08:00:00 +0900
categories: [Project, AI SA 실전]
tags: [PDServing, Disaggregation, PrefillDecode, ChunkedPrefill, KVCache, NIXL, vLLM, llm-d, OpenShiftAI, TTFT, TPOT, ITL, SolutionArchitect, AI]
image:
  path: /assets/img/posts/2027-01-01-ai-sa-22-pd-disaggregation.png
  alt: 왼쪽 보라색 프리필 GPU 타워 3개의 로봇이 긴 두루마리를 빠르게 읽고, 가운데 빛나는 광섬유 다리를 지나 KV 카드 큐브가 청록색 디코드 GPU 타워 3개(토큰 컨베이어)로 옮겨지며, 뒤편 주황색 통짜 타워에서는 로봇 하나가 두루마리 읽기와 토큰 받아쓰기를 동시에 하다 컨베이어가 멈춰 빨간 게이지가 치솟는 3D 아이소메트릭 일러스트
---

*"오후 2시, 고객사 RAG 챗봇이 답을 스트리밍하고 있었습니다. 여덟 명이 답을 받는 중이었고, 그 사이 3만 토큰짜리 계약서 질문 하나가 들어왔습니다. 오류는 없었습니다. 그런데 그 1.4초 동안 여덟 명 중 몇 명의 화면이 정확히 멈췄습니다. 디코드 스텝은 하나도 빠지지 않았는데, 그 스텝들이 전부 '프리필 뒤에' 줄을 섰습니다."*

[06편 vLLM 서빙 최적화](/posts/ai-sa-06-vllm-serving-optimization/)가 Continuous Batching·PagedAttention으로 **같은 GPU 안에서 프리필과 디코드를 섞어** 굴리는 법을, [14편 프리픽스 캐싱](/posts/ai-sa-14-prefix-caching-routing/)이 같은 프롬프트를 다시 읽지 않는 법을, [19편 오토스케일링](/posts/ai-sa-19-autoscaling/)이 그 GPU를 몇 장으로 늘릴지를 다뤘다면 — 오늘은 그 **섞는 것 자체를 그만두는** 이야기입니다. 프리필은 프리필대로, 디코드는 디코드대로 **다른 GPU 풀에 나눠 놓는** Prefill–Decode 분리 서빙(PD Disaggregation)입니다. Red Hat·IBM·Google·NVIDIA가 2025년에 세워 CNCF로 옮긴 **llm-d**와 vLLM의 `NixlConnector`, NVIDIA Dynamo가 모두 이 구조를 기본 기능으로 밀고 있어서, 2026년 말 기준 레드햇 SA가 고객 앞에서 가장 자주 받는 질문 중 하나입니다: *"GPU는 8장인데, 프리필용 3장과 디코드용 5장으로 나눠도 되나요?"*

핵심을 먼저 말하면 이렇습니다. 첫째, **프리필은 계산(compute-bound), 디코드는 읽기(memory-bandwidth-bound)다.** 같은 GPU에 두면 긴 프롬프트 하나가 들어올 때마다 남의 받아쓰기가 멈춥니다 — 실습에서 청킹 없는 통짜 서빙은 최대 토큰 간격 p95가 **1,998.7ms**였고 SLO 충족률은 **4.6%**였습니다. 둘째, **청킹(Chunked Prefill)은 해법이지만 공짜가 아니다.** 청크를 잘 고르면(8B에서 1,024토큰) 97.0%까지 오르지만, 256토큰이면 TTFT p95가 **5,858ms**, 8,192토큰이면 최대 간격이 **405.9ms**가 됩니다 — 같은 하나의 손잡이로 TTFT와 ITL을 동시에 못 잡습니다. 셋째, **P/D 분리는 그 줄다리기에서 빠져나오는 대신 KV라는 큰 짐을 옮겨야 한다.** 8B 16k 프롬프트의 KV가 2.10GB, 70B 32k면 10.49GB입니다 — RDMA 400G로 43.9ms·211.7ms지만, 100G면 349.4ms·840.9ms, 10G TCP면 3.3초·8.4초로 **다시 계산하는 것보다 느려집니다**.

![왼쪽 보라색 프리필 GPU 타워 3개의 로봇이 긴 두루마리를 빠르게 읽고, 가운데 빛나는 광섬유 다리를 지나 KV 카드 큐브가 청록색 디코드 GPU 타워 3개(토큰 컨베이어)로 옮겨지며, 뒤편 주황색 통짜 타워에서는 로봇 하나가 두루마리 읽기와 토큰 받아쓰기를 동시에 하다 컨베이어가 멈춰 빨간 게이지가 치솟는 3D 아이소메트릭 일러스트](/assets/img/posts/2027-01-01-ai-sa-22-pd-disaggregation.png)
_왼쪽 = 프리필 풀(긴 두루마리를 한 번에 읽는다) · 가운데 = KV 카드를 옮기는 고속 링크(RDMA·NVLink) · 오른쪽 = 디코드 풀(토큰을 한 개씩 꾸준히) · 뒤편 주황 = 통짜 서빙(한 로봇이 읽기와 받아쓰기를 같이 하다 컨베이어가 멈춘다)_

> **이 글에서 하는 일**: 외부 API·GPU 없이 파이썬 3 표준 라이브러리만으로 **13초 안에** 도는 P/D 분리 랩(실험 4개)을 직접 실행하고, 2026년 12월 기준 vLLM·llm-d·Red Hat AI Inference·NVIDIA Dynamo 문서와 DistServe·Splitwise·Mooncake 논문에 대조합니다.
>
> - **실험 [1] 간섭의 물리** (16 GPU · H100 80GB · Llama-3.1-8B급 · RAG 80%/채팅 20% · λ=18 req/s · SLO: TTFT≤2.0s · TPOT≤50ms · 최대 토큰 간격≤300ms): **A 통짜·프리필 우선** SLO **4.6%**·최대 간격 p95 **1,998.7ms** · **B 통짜·청킹 1,024** **97.0%**·최대 간격 73.9ms·TPOT p50/95 26.0/47.9ms · **C 통짜·청킹 8,192(vLLM H100 기본 예산)** **2.2%**·최대 간격 405.9ms · **D P/D 11P+5D·RDMA 400G** **91.6%**·TPOT p50/95 **14.1/17.9ms**·내부 ITL p95 **18.3ms**·최대 간격 104.7ms · **E 100G** 84.2%(최대 간격 349.4ms) · **F TCP 10G** 19.2%(3,329.9ms) · **G 8P+8D(비율 실패)** 48.6%(TTFT p95 7,336ms). TPOT 기준을 30ms로 조이면 B **57.8%** vs D **91.6%**.
> - **실험 [2] KV 전송 비용**: 70B(TP=4) KV는 **320 KiB/토큰** — 32k 프롬프트 **10.49GB**를 NVLink 450GB/s 25.3ms · PCIe Gen5 165.8ms · RDMA 400G 211.7ms · RDMA 100G 840.9ms · TCP 10G **8,390.6ms**에 옮긴다. 같은 32k를 P worker가 다시 프리필하면 4.01s — **10G TCP는 전송이 재계산보다 2배 느리다.** FP8 KV는 전송량을 절반(8B 16k 43.9→23.0ms)으로 줄인다.
> - **실험 [3] 청크 크기 스윕** (8B): 256 → TTFT p95 **5,858ms** · 1,024 → **97.0%**·최대 간격 73.9ms · 4,096 → 225.8ms · 8,192 → 405.9ms · 없음 → 1,998.7ms. 70B(32 GPU): 청크 1,024의 최대 간격 **192.9ms**(8B의 2.6배), 4,096은 **669.5ms → SLO 2.8%**, P/D 5P+3D는 TPOT p95 **15.2ms**·99.6%.
> - **실험 [4] P:D 비율 × 워크로드**: RAG형 최적 **11:5**(D util 0.96, 91.6%) — 4P+12D는 TTFT p95 **39,597ms**, 13P+3D는 D 대기 p95 **9,569ms**. 채팅형 최적 **5:11**(P util 0.22), RAG형+프리픽스 적중 60%는 **9:7**로 이동, 추론형(출력 4,000)은 **P util 0.01** — P가 거의 필요 없다.
> - vLLM `NixlConnector`·llm-d EPP·Red Hat AI Inference(GA/Tech Preview) 설정과 "P/D를 쓸 워크로드 vs 통짜가 나은 워크로드", SA 면접 방어 포인트 4가지.

---

## 🍳 일상 비유: "서류 읽는 창구와 받아 적는 창구를 나눈다"

은행에 비유해 봅시다. 손님은 질문(프롬프트)을 내고, 직원은 **① 서류 뭉치를 처음부터 끝까지 한 번에 읽고(프리필) → ② 답을 한 글자씩 받아 적습니다(디코드).** ①은 읽을 것이 많을수록 오래 걸리는 **노동**이고, ②는 받아 적는 속도가 거의 일정한 **꾸준함**입니다.

### 1. 통짜 서빙(오늘의 기본값) — "한 직원이 읽기와 받아쓰기를 번갈아 한다"

한 직원이 받아쓰기를 하다가, 새 손님이 30장짜리 서류를 내밀면 **그 서류를 다 읽을 때까지 받아쓰기를 멈춥니다.** 실습 A가 정확히 이 모습입니다 — 3만 토큰짜리 프롬프트를 읽는 1.4초 동안, 그 GPU에서 답을 받던 모든 스트림의 다음 토큰이 1.4초 뒤에야 도착합니다. 최대 토큰 간격 p95가 **1,998.7ms**, SLO 충족률은 **4.6%**입니다. 오류 로그에는 아무것도 없습니다. 그냥 느릴 뿐입니다.

**"받아쓰기를 잠깐씩 끊어서 하면?"** 그게 **청킹(Chunked Prefill)**입니다. 서류 1,024토큰어치만 읽고 → 받아쓰기 한 글자 → 다시 1,024토큰… 실습 B는 같은 부하에서 SLO 충족률 **97.0%**, 최대 간격 p95 **73.9ms**입니다. 그런데 "한 번에 몇 토큰씩 읽을까"를 잘못 고르면 금방 무너집니다.

- **256토큰씩** — 친절하지만 너무 잘게 쪼갠다. 15k 서류 하나에 스텝이 60번 필요하고, 그 사이 대기열이 쌓여 TTFT p95가 **5,858ms**(SLO 54.8%)가 됩니다.
- **8,192토큰씩**(vLLM이 H100급 API 서버에서 기본으로 잡는 예산) — 서류는 빨리 읽지만, 그 스텝 동안 다른 모든 스트림이 **405.9ms** 멈춥니다(SLO 2.2%).

즉 청크 크기는 **"TTFT를 위해 작게 vs ITL을 위해 크게"의 줄다리기**이고, 1,024~2,048 같은 타협점은 모델·GPU·워크로드가 바뀌면 다시 찾아야 합니다.

### 2. P/D 분리 — "읽는 창구(P)와 받아 적는 창구(D)를 층으로 나눈다"

1층 **읽는 창구(Prefill pool)** 직원들은 서류만 읽어 **요약 카드(KV 캐시)**를 만들고, 그 카드를 지하 통로(RDMA·NVLink)로 내려보냅니다. 2층 **받아 적는 창구(Decode pool)** 직원들은 카드를 받아서 **오직 받아쓰기만** 합니다. 받아쓰기 속도가 일정해집니다 — 실습 D에서 TPOT p50/95가 26.0/47.9ms → **14.1/17.9ms**, 첫 토큰 이후의 내부 ITL p95가 60.5ms → **18.3ms**로 떨어집니다.

대신 대가가 생깁니다. 요약 카드가 큽니다 — 8B 16k 프롬프트가 **2.10GB**, 70B 32k면 **10.49GB**입니다. 통로가 넓으면(RDMA 400G) 43.9ms·211.7ms면 끝나지만, 100G면 349.4ms·840.9ms, 10G TCP면 3.3초·8.4초가 걸려 **"그냥 다시 읽는 게 낫다"(70B 32k 재프리필 4.01s)** 는 결론이 납니다. 그리고 카드는 첫 토큰이 나온 **뒤에** 도착하므로, 느린 통로는 TTFT가 아니라 **첫 토큰과 두 번째 토큰 사이의 멈춤(첫 간격)** 으로 나타납니다 — 실습 E·F가 TTFT·TPOT은 그대로인데 최대 간격만 349.4ms·3,329.9ms로 튀는 이유입니다.

### 3. "창구를 나누면 만사형통?" — 비율을 틀리면 통짜보다 못하다

RAG 질문이 몰리는데 읽는 창구가 4개뿐이면(4P+12D) 프리필 대기가 **39.6초**까지 쌓여 SLO 충족률이 4.8%입니다. 반대로 읽는 창구만 13장 주면(13P+3D) 받아 적는 창구가 포화되어 첫 간격이 **9,647ms**로 벌어집니다. 실습 G의 8P+8D도 48.6% — **비율이 틀린 P/D는 잘 튜닝한 통짜(97.0%)보다 나쁩니다.**

### 4. 창구 수는 손님이 정한다

같은 16 GPU로 워크로드만 바꿔 봤습니다(실험 [4]). 채팅형은 **5:11**(P util 22% — 읽을 게 짧다), RAG형은 **11:5**(P 73%·D 96%), 추론형(출력 4,000토큰)은 **P util 1%** — 프리필은 거의 없고 디코드가 전부입니다. 프리픽스 캐시가 60% 맞으면 RAG형도 **9:7**로 옮겨갑니다(P 2장을 D로 넘겨도 된다). 비율은 한 번 정하는 상수가 아니라 **워크로드와 캐시 적중률에 따라 움직이는 값**입니다.

---

## 🧱 3분 핵심 개념 4가지

### ① 프리필은 '계산', 디코드는 '읽기' — 그래서 같은 GPU에서 서로를 망친다

LLM 추론 요청은 두 단계를 지납니다.

- **프리필(Prefill)** — 입력 프롬프트 L토큰을 **한 번의 forward pass**로 병렬 처리해 첫 토큰과 **KV 캐시**를 만듭니다. 토큰 수만큼 행렬곱이 늘어나는 **compute-bound(FLOPs-bound)** 구간입니다. 실습의 8B 모델(H100 1장) 기준 15k 프롬프트에 0.58초, 32k에 1.41초가 걸립니다(긴 문맥일수록 어텐션 비용이 2차로 커집니다).
- **디코드(Decode)** — 첫 토큰 뒤에는 **토큰 1개 + KV 캐시 전체**를 읽어 다음 토큰 하나를 만드는 일을 출력 길이만큼 반복합니다. 이때 GPU가 하는 일의 대부분은 **가중치(8B FP16 16.1GB)와 KV를 HBM에서 읽는 것**이라 **memory-bandwidth-bound**입니다. H100 SXM 기준 HBM3 80GB·3.35TB/s, NVLink 900GB/s(양방향), PCIe Gen5 128GB/s(양방향)이고[^15], 스텝 시간은 `(가중치 + 상주 KV) ÷ 3.35TB/s + 1.5ms` — 한 스텝에 8개 시퀀스(각 16k 토큰)를 물리면 약 15ms, 즉 스트림마다 15ms에 토큰 하나입니다.

Splitwise(ISCA 2024)는 이 두 단계가 "compute-intensive prompt phase"와 "memory bandwidth and capacity bound token phase"로 요구 자원이 전혀 다르며, 그래서 **단계마다 다른 기계에 배치**해야 한다고 정리했습니다[^2]. DistServe(OSDI 2024)는 같은 GPU에 두었을 때의 **prefill-decoding interference**가 TTFT와 TPOT를 동시에 망친다고 보았습니다: 프리필이 디코드 배치의 스텝 사이에 끼어들어 TPOT를 밀어 올리고, 그걸 막으려 청킹을 하면 프리필이 느려져 TTFT SLO를 놓칩니다[^1]. llm-d 문서도 같은 말을 두 줄로 씁니다 — *"prefill은 FLOPs-bound, decode는 memory bandwidth-bound"*, *"긴 문맥 요청의 프리필이 진행 중인 디코드 요청을 느리게 만든다"*[^3].

이 간섭은 **두 가지 경로**로 옵니다. 실습 A(청킹 없음)는 **선점형**입니다 — 프리필이 들어오는 순간 그 스텝은 통째로 프리필이 되어, 진행 중이던 시퀀스에 **토큰이 하나도 안 나옵니다**(→ 최대 간격 1,998.7ms). 실습 C(청크 8,192)는 **공유형**입니다 — 디코드 토큰도 나오지만 같은 스텝에 청크 계산이 얹혀 스텝이 **405.9ms**로 길어집니다(→ 최대 간격 405.9ms). 경로가 다를 뿐 결과는 같습니다: 짧은 답을 기다리던 사람의 화면이 멈춥니다.

> **폰노이만 병목의 재림**: 디코드 한 스텝에 16GB를 읽는 데는 4.8ms가 든다. 같은 시간에 프리필은 8k~16k 토큰을 처리할 수 있다. "디코드 1토큰"과 "프리필 1,000토큰"을 같은 스텝에 얹으면, 짧은 쪽(디코드)이 긴 쪽(프리필)의 계산 시간을 그대로 기다린다.

### ② 청킹(Chunked Prefill) — 한 스텝의 예산, 손잡이 하나로 TTFT와 ITL을 맞바꾼다

vLLM은 스텝마다 처리할 토큰 예산(`max_num_batched_tokens`)을 정해 두고, 프롬프트가 남은 예산보다 크면 **여러 스텝에 나눠** 읽습니다(`enable_chunked_prefill`, 필요하면 `long_prefill_token_threshold`로 한 번에 읽는 양을 더 제한)[^9]. 2026년 12월 기준 vLLM(0.33)은 API 서버에서 GPU 메모리에 따라 기본값을 고릅니다 — **H100/H200급 8,192토큰, 70GB 미만 GPU나 A100은 2,048토큰**[^10].

실습 [3]이 이 손잡이의 성격을 그대로 보여줍니다(8B·16 GPU·λ=18).

| 청크(토큰) | SLO 충족 | goodput | TTFT p50/95 (ms) | TPOT p50/95 (ms) | 내부 ITL p95 (ms) | 최대 간격 p95 (ms) |
|---:|---:|---:|---:|---:|---:|---:|
| 256 | 54.8% | 7.43 | 1,263 / **5,858** | 18.6/21.3 | 22.8 | 26.2 |
| 512 | 82.0% | 12.20 | 442 / 2,245 | 23.6/32.9 | 36.6 | 41.6 |
| **1,024** | **97.0%** | **15.00** | 191 / 564 | 26.0/47.9 | 60.5 | 73.9 |
| 2,048 | 93.6% | 13.98 | 118 / 325 | 26.6/51.5 | 100.3 | 125.2 |
| 4,096 | 95.0% | 14.67 | 139 / 325 | 27.0/49.8 | 168.4 | 225.8 |
| 8,192 | 2.2% | 0.34 | 199 / 405 | 26.2/50.6 | 144.6 | **405.9** |
| 없음(프리필 우선) | 4.6% | 0.66 | 501 / 1,381 | 25.8/49.5 | 17.9 | **1,998.7** |

- **왼쪽(작은 청크)은 TTFT가 무너지고, 오른쪽(큰 청크)은 ITL이 무너진다.** 256토큰은 한 스텝에 35ms가 안 되는 일을 60번에 나눠 하느라 프리필 완료가 5.9초까지 밀립니다. 8,192토큰은 그 반대입니다.
- **"최적"은 1,024 부근이지만 이는 이 모델·이 GPU·이 부하에서만 참이다.** 청크 하나의 계산 시간은 모델이 커지면 배로 늘어납니다. 70B-class(TP=4, 32 GPU)에서 같은 실험을 하면 청크 1,024의 최대 간격이 **192.9ms**(8B의 73.9ms의 2.6배), 청크 4,096은 **669.5ms**로 SLO 충족률이 2.8%로 떨어집니다.
- **청킹은 '섞는' 해법이라 프리필 자체도 느려진다.** 프리필을 60스텝에 쪼개면 그 60스텝 사이마다 디코드 스텝 비용이 끼어들어, 프리필 완료 시간이 순수 프리필(0.58초)보다 길어집니다. DistServe도 "chunked prefill은 full prefill보다 느려서 TTFT SLO에 고전한다"고 적습니다[^1].

> **정리**: 청킹은 **같은 GPU 안에서 스텝 예산을 나눠 쓰는 타협**이다. 타협점(청크 크기)은 워크로드·모델·GPU가 바뀔 때마다 다시 찾아야 하고, 그 사이 TTFT와 ITL 중 하나는 항상 손해를 본다.

### ③ P/D 분리 — 두 단계를 다른 GPU로 보내면 무엇이 좋아지나

구조는 단순합니다. 요청이 오면 **라우터가 프리필 워커(P)와 디코드 워커(D)를 하나씩 고릅니다.** P가 프롬프트를 읽어 KV를 만들고, 그 KV를 **RDMA(또는 NVLink)로 D에 옮긴 뒤**, D가 첫 토큰 이후를 끝까지 생성합니다. llm-d의 스케줄러(EPP, Endpoint Picker)는 `disagg-profile-handler`로 먼저 **D를 고르고**, "이 프롬프트 중 D에 이미 캐시된 부분이 얼마나 되는가"를 보고 **P를 붙일지(disagg) 말지(D 단독)** 를 결정합니다[^3]. 두 풀은 같은 `InferencePool` 안에 `role=prefill`·`role=decode` 라벨로 들어가고, KV는 vLLM의 NIXL 커넥터가 GPU 메모리에서 GPU 메모리로 직접 옮깁니다[^3][^8].

**좋아지는 것**은 네 가지입니다.

1. **간섭이 사라진다 — ITL/TPOT이 평평해진다.** 실습 D: TPOT p50/95 **14.1/17.9ms**(통짜 청킹 1,024는 26.0/47.9ms), 첫 토큰 이후 내부 ITL p95 **18.3ms**(60.5ms). 디코드 스텝에는 프리필이 끼어들지 않으므로, 부하가 올라도 토큰 간격이 거의 그대로입니다.
2. **SLO를 조이면 goodput이 갈린다.** 실습 [1]의 TPOT 기준을 50→40→30→20ms로 조이면, 통짜 청킹 1,024는 **97.0% → 80.4% → 57.8% → 33.8%**로 무너지지만 P/D 11P+5D는 **91.6%로 평평**합니다. 프리필과 디코드가 분리돼 있어 TPOT이 프리필 부하와 무관하기 때문입니다. DistServe가 "7.4배 더 많은 요청 또는 12.6배 더 빡빡한 SLO"를 보고한 것도 이 구조 때문입니다[^1].
3. **두 풀을 독립적으로 늘리고, 서로 다른 병렬화를 쓴다.** P는 계산이 중요하니 TP를 작게 하고 replica를 여러 개, D는 KV 용량과 메모리 대역폭이 중요하니 TP를 크게 하고 replica를 적게 가져갑니다[^3]. llm-d 문서의 예: *"8 TP=1 prefill pod + 2 TP=4 decode pod (16 GPU)가 gpt-oss-120b의 5k ISL | 250 OSL 워크로드에 맞다"*[^3]. Red Hat 문서의 예는 4×(TP=2) prefill + 2×(TP=4) decode입니다[^4].
4. **긴 입력·혼합 워크로드·빡빡한 SLO에서 가장 크게 이긴다.** llm-d는 "10:1 ISL:OSL 같은 긴 문맥과 중대형 모델에서 이득이 가장 크다"고 하고[^3], Red Hat 문서는 이득을 보는 워크로드로 **30B 이상 모델 · 긴 입력 · 입력/출력 비율이 섞인 워크로드 · 높은 동시성 + 엄격한 지연 SLO**를 꼽습니다[^4].

**좋아지지 않는 것**도 분명히 해 둡시다. P/D는 **GPU-초를 만들어 내지 않습니다.** 요청 하나를 처리하는 데 드는 총 GPU 작업량은 통짜와 같습니다. 실습 [1]에서 50ms SLO 기준 goodput은 통짜 청킹 1,024(15.00)와 P/D 11P+5D(13.37)가 **대등하거나 통짜가 근소 우위**입니다. P/D가 이기는 것은 ① 토큰 스트리밍 품질(TPOT·ITL 2~4배) ② 빡빡한 SLO에서의 goodput ③ TTFT와 ITL의 줄다리기에서의 자유 ④ P·D를 따로 확장할 수 있는 유연성입니다.

그리고 실습에서 P/D의 **TTFT는 통짜보다 나빴습니다** — P/D 11P+5D의 TTFT p95가 **2,227ms**로 통짜 청킹 1,024의 564ms보다 큽니다. 프리필을 11장만이 맡아서 긴 프롬프트가 몰릴 때 대기가 생긴 탓입니다. P를 12장으로 늘리면 TTFT p95가 1,513ms로 내려가지만, 이번에는 D가 4장뿐이라 대기(2,860ms)가 **첫 간격**으로 튀어올라 최대 간격 p95가 2,947ms가 됩니다(실험 [4] 스윕의 12P+4D). **P/D는 비율이 틀리면 통짜보다 못합니다.**

### ④ 비용: KV 전송 · 비율 · 메모리

**첫째, KV는 생각보다 크다.** KV 바이트/토큰은 `2(K,V) × 층 × KV헤드 × head_dim × 2바이트(FP16)`입니다. GQA(KV헤드 8) 기준 8B는 **128 KiB/토큰**, 70B(80층)는 **320 KiB/토큰**, 405B(126층)는 **504 KiB/토큰**입니다. 32k 프롬프트면 8B 4.19GB, 70B **10.49GB**, 405B 16.52GB입니다.

| 70B(TP=4) · 32k 프롬프트 · KV 10.49GB | NVLink 450GB/s | PCIe Gen5 64GB/s | RDMA 400G 50GB/s | RDMA 100G 12.5GB/s | TCP 10G 1.25GB/s |
|---|---:|---:|---:|---:|---:|
| 전송 시간 | **25.3ms** | 165.8ms | 211.7ms | 840.9ms | **8,390.6ms** |
| 같은 32k 재프리필(4.01s) 대비 | 160배 빠름 | 24배 | 19배 | 4.8배 | **0.48배 — 재계산이 낫다** |

- **인터커넥트가 사실상 P/D의 전제조건이다.** llm-d 문서는 "P/D는 노드 사이 고성능(RDMA) 인터커넥트를 요구하고, 없으면 NIXL이 TCP로 떨어지는데 이는 효율적이지 않아 테스트·개발용으로만 써야 한다"고 못 박습니다[^3]. 실습 E(100G)는 최대 간격 349.4ms로 300ms SLO를 넘고(84.2%), F(10G TCP)는 3,329.9ms로 SLO 19.2%입니다.
- **줄이는 방법**: ① **FP8 KV 캐시** — 전송량이 절반(70B 16k 106.9→54.4ms, 8B 16k 43.9→23.0ms). ② **레이어 단위 스트리밍** — 프리필이 레이어를 끝낼 때마다 그 레이어 KV를 옮겨 전송과 계산을 겹칩니다. Mooncake가 이 방식으로 전송 지연을 프리필 계산에 겹쳤고[^12], vLLM의 MooncakeConnector도 `transfer_mode: "layerwise"`를 제공합니다[^11]. ③ **멀티턴 양방향 KV** — 이전 턴의 KV를 D가 갖고 있으면 P가 그것을 당겨와 새 토큰만 계산합니다(vLLM `bidirectional_kv_transfer`)[^8]. 실습의 전송 시간은 "프리필 종료 후 시작"이라는 보수적 가정이라, 겹치면 노출 지연은 더 줄어듭니다.
- **D의 GPU 메모리가 곧 동시성이다.** 통짜에서는 KV가 디코드가 끝나면 사라지지만, P/D의 D 풀은 **출력이 끝날 때까지 모든 시퀀스의 KV를 들고 있습니다.** 실습 모델은 GPU당 KV 캐시 상주 한도를 40만 토큰(약 50GB)으로 두었고, 16k짜리 시퀀스 24개면 한 장이 꽉 찹니다. D 풀을 늘리는 이유의 절반은 계산이 아니라 **이 메모리**입니다.

**둘째, 비율(P:D)은 워크로드가 정한다.** 총 작업량에서 프리필이 차지하는 몫과 디코드가 차지하는 몫의 비율로 대략 정해지지만, 프리필은 **버스트에 약합니다** — 평균 부하가 73%여도 긴 프롬프트 여러 개가 겹치면 p95 TTFT가 2초를 넘습니다(실험 [4] 11P+5D: P util 0.73인데 TTFT p95 2,227ms). 그래서 P 쪽에 여유(headroom)를 더 줍니다. 실습 [4]의 스윕이 그 모습입니다(λ=18, RAG형).

| P:D | SLO 충족 | goodput | TTFT p95 | 최대 간격 p95 | P 대기 p95 | D 대기 p95 |
|---:|---:|---:|---:|---:|---:|---:|
| 4P+12D | 4.8% | 0.33 | 39,597ms | 93ms | 39,148ms | 6ms |
| 6P+10D | 11.4% | 1.14 | 17,940ms | 93ms | 17,519ms | 7ms |
| 8P+8D | 48.6% | 6.21 | 7,336ms | 97ms | 6,854ms | 8ms |
| 10P+6D | 65.2% | 9.33 | 3,308ms | 99ms | 2,565ms | 11ms |
| **11P+5D** | **91.6%** | **13.37** | **2,227ms** | **105ms** | 1,333ms | 15ms |
| 12P+4D | 85.8% | 11.82 | 1,513ms | **2,947ms** | 547ms | **2,860ms** |
| 13P+3D | 67.0% | 7.72 | 1,408ms | **9,647ms** | 251ms | **9,569ms** |

**셋째, 프리픽스 캐시([14편](/posts/ai-sa-14-prefix-caching-routing/))가 비율을 바꾼다.** 시스템 프롬프트·공통 문서 같은 공유 접두가 캐시에 60% 맞으면 프리필 작업이 줄어 RAG형의 최적 비율이 11:5 → **9:7**로 옮겨가고 goodput이 13.37 → **15.37**로 올랐습니다. P/D에서 프리픽스 캐시는 "P의 일감을 줄이는 장치"이고, P의 일감이 줄면 P GPU를 D로 넘길 수 있습니다.

---

## 💻 5분 파이썬 실습: P/D 분리 랩

외부 패키지·GPU·API 없이 **파이썬 3 표준 라이브러리만으로** 네 가지 질문에 답합니다. 전체 실행은 **13.2초**, 시드(20270101)가 고정이라 누가 언제 돌려도 같은 숫자가 나옵니다.

1. **실험 [1] 간섭의 물리** — H100 80GB 16장·8B 모델로 RAG 80%/채팅 20% 혼합 부하(λ=18 req/s)를 흘려보내며 통짜(청킹 없음/1,024/8,192)와 P/D(11:5, 링크 400G·100G·10G), 비율 실패(8:8)를 같은 SLO로 채점합니다. SLO는 **TTFT ≤ 2.0s · TPOT ≤ 50ms · 최대 토큰 간격(첫 간격 포함) ≤ 300ms**입니다.
2. **실험 [2] KV 전송 비용** — 8B/70B/405B의 KV 바이트를 계산해 프롬프트 길이(1k~128k) × 인터커넥트 5종의 전송 시간과, "전송 vs 다시 계산" 손익분기를 봅니다.
3. **실험 [3] 청크 크기 스윕** — 8B(16 GPU)와 70B-class(TP=4, 32 GPU)에서 청크를 256~8,192로 바꿔가며 TTFT·TPOT·최대 간격을 잽니다.
4. **실험 [4] P:D 비율 × 워크로드** — RAG형 비율 스윕(4:12~13:3)과 채팅형·RAG형·RAG+프리픽스 적중 60%·추론형의 최적 비율을 찾습니다.

> **체감 포인트**: ① `decode_step_time`은 `(가중치 16.1GB + 상주 KV) ÷ 3.35TB/s + 1.5ms` — 이 한 줄이 "디코드는 읽기"라는 말의 전부입니다. ② `prefill_chunk_time(offset, c)`는 2차 항을 포함해, 32k 끝자락의 1,024토큰 청크가 첫 1,024토큰보다 훨씬 비쌉니다. ③ `xfer_time(L)`은 `2ms + L × KV/토큰 ÷ 링크 대역폭` — `set_profile('8B', 12.5e9)`처럼 링크 대역폭만 바꾸면 실험 [1]의 D·E·F가 됩니다. ④ SLO 판정은 세 조건의 **AND**이고, `goodput = good ÷ end_time`(도착~마지막 완료까지의 관측 창에서 초당 SLO 충족 요청 수)입니다.


````python
#!/usr/bin/env python3
"""Prefill–Decode 분리 서빙(PD Disaggregation) 랩 — 파이썬 3 표준 라이브러리만 사용.

[1] 같은 GPU에서 '읽기(prefill)'와 '쓰기(decode)'가 부딪히면 — 통짜/청킹/P-D 분리 (8B · 16 GPU)
[2] KV 전송 비용 — 모델 크기 · 프롬프트 길이 · 인터커넥트별 전송 시간과 '재계산 vs 전송' 손익분기
[3] 청크 크기 스윕 — 8B와 70B-class(TP=4)에서 청킹 vs P/D
[4] P:D 비율 스윕 × 워크로드 4종 — 최적 비율은 워크로드가 정한다 (프리픽스 캐시 적중 포함)
"""
import heapq
import math
import random
import statistics
import time
from collections import deque

SEED = 20270101

# ============================================================================
# 모델 프로파일 (H100 SXM 80GB · HBM3 3.35 TB/s · FP16)
#   8B  : 1 GPU/worker, 가중치 16.1 GB, KV 128 KiB/토큰 (32층 × 8 KV헤드 × 128 × 2 × 2B)
#   70B : TP=4 (4 GPU/worker), GPU당 가중치 35 GB, GPU당 KV 80 KiB/토큰 (80층 × 2 KV헤드 × 128 × 2 × 2B)
# ============================================================================
PROFILES = {
    '8B': dict(name='8B', gpus_per_worker=1, weights=16.1e9, kv_token=131072,
               kv_total_token=131072, kv_cap=400_000, prefill_rate=30000.0,
               prefill_quad=0.30, decode_overhead=0.0015),
    '70B': dict(name='70B', gpus_per_worker=4, weights=35.0e9, kv_token=81920,
                kv_total_token=327680, kv_cap=450_000, prefill_rate=13600.0,
                prefill_quad=0.30, decode_overhead=0.0025),
}
HBM_BW = 3.35e12
XFER_BW = 50e9          # RDMA 400Gb/s = 50 GB/s
XFER_OVERHEAD = 0.002   # 핸드셰이크 등 고정 지연 (초)
PROF = PROFILES['8B']
XFER_BW_CUR = XFER_BW

# SLO: 첫 토큰까지 2.0초 · 토큰당 평균 50ms(≥20 tok/s) · 최대 토큰 간격(첫 간격 포함) 300ms
SLO_TTFT = 2.0
SLO_TPOT = 0.050
SLO_MAX_ITL = 0.300


def set_profile(name, xfer_bw=XFER_BW):
    global PROF, XFER_BW_CUR
    PROF = PROFILES[name]
    XFER_BW_CUR = xfer_bw


def prefill_time(L):
    """프롬프트 L토큰을 한 번에 처리하는 시간 (초) — compute-bound, 긴 문맥은 2차 항."""
    x = L / PROF['prefill_rate']
    return x + PROF['prefill_quad'] * x * x


def prefill_chunk_time(offset, c):
    """offset까지 처리한 프롬프트에 c토큰을 이어 붙이는 비용 (청크 합 = prefill_time)."""
    x0 = offset / PROF['prefill_rate']
    x1 = (offset + c) / PROF['prefill_rate']
    return (x1 - x0) + PROF['prefill_quad'] * (x1 * x1 - x0 * x0)


def decode_step_time(n_active, kv_tokens):
    """디코드 스텝 1회: 가중치 + 상주 KV를 HBM에서 읽는 시간 (memory-bandwidth-bound)."""
    if n_active == 0:
        return 0.0
    return (PROF['weights'] + kv_tokens * PROF['kv_token']) / HBM_BW + PROF['decode_overhead']


def xfer_time(L):
    return XFER_OVERHEAD + L * PROF['kv_total_token'] / XFER_BW_CUR


# ============================================================================
# 워크로드
# ============================================================================
def sample_prompt(rng, kind):
    if kind == 'chat':
        L = int(rng.lognormvariate(math.log(800), 0.45))
        return min(2000, max(200, L))
    if kind == 'rag':
        L = int(rng.lognormvariate(math.log(15000), 0.50))
        return min(32000, max(4000, L))
    if kind == 'reason':
        L = int(rng.lognormvariate(math.log(2000), 0.40))
        return min(6000, max(600, L))
    raise ValueError(kind)


def sample_output(rng, mean_out):
    return max(16, int(rng.uniform(0.5, 1.5) * mean_out))


class Req:
    __slots__ = ('rid', 'arrive', 'L', 'O', 'kind', 'first_t', 'end_t', 'ttft', 'itls',
                 'done_pref', 'p_wait', 'd_wait', 'last_t', 'remaining', 'kv', 'transfer_done')

    def __init__(self, rid, arrive, L, O, kind):
        self.rid = rid
        self.arrive = arrive
        self.L = L
        self.O = O
        self.kind = kind
        self.first_t = None
        self.end_t = None
        self.ttft = None
        self.itls = []
        self.done_pref = 0
        self.p_wait = 0.0
        self.d_wait = 0.0
        self.last_t = None
        self.remaining = O
        self.kv = 0
        self.transfer_done = None


def clone(reqs):
    out = []
    for r in reqs:
        c = Req(r.rid, r.arrive, r.L, r.O, r.kind)
        c.done_pref = r.done_pref          # 프리픽스 캐시 적중분 유지
        out.append(c)
    return out


def make_requests(lam, n, mix, seed, rag_share=None, prefix_len=0, prefix_hit=0.0):
    """Poisson 도착. mix='mixed'면 rag_share 비율로 RAG·채팅을 섞는다.
    prefix_len/prefix_hit: 공유 접두(시스템 프롬프트·문서)가 프리픽스 캐시에 맞는 비율 —
    맞으면 그 앞부분의 프리필 계산을 건너뛴다 (KV는 전송해야 함)."""
    rng = random.Random(seed)
    if rag_share is None:
        rag_share = 0.8
    reqs = []
    t = 0.0
    for i in range(n):
        t += rng.expovariate(lam)
        if mix == 'mixed':
            kind = 'rag' if rng.random() < rag_share else 'chat'
        else:
            kind = mix
        L = sample_prompt(rng, kind)
        O = sample_output(rng, 4000) if kind == 'reason' else sample_output(rng, 300)
        r = Req(i, t, L, O, kind)
        if prefix_len and prefix_hit and L > prefix_len:
            # 캐시 적중 시 접두 prefix_len토큰의 프리필을 건너뛴다 → 남은 접미사만 계산
            r.done_pref = prefix_len if rng.random() < prefix_hit else 0
        reqs.append(r)
    return reqs


# ============================================================================
# 시뮬레이터 1: 통짜 서빙 (colocated) — chunk=None이면 '프리필 우선(청킹 없음)'
#   이벤트: (time, seq, ev, gid, rid)  ev 0=도착, 1=스텝, 9=idle 전환
# ============================================================================
def simulate_colocated(reqs, n_gpu, chunk=None):
    waiting = deque()
    gpus = [{'active': {}, 'idle': True, 'busy_t': 0.0, 'reserved': 0} for _ in range(n_gpu)]
    heap = []
    for r in reqs:
        heapq.heappush(heap, (r.arrive, 0, 0, -1, r.rid))
    seq = 1
    kv_cap = PROF['kv_cap']

    def push(t, ev, gid, rid=-1):
        nonlocal seq
        seq += 1
        heapq.heappush(heap, (t, seq, ev, gid, rid))

    def wake(t):
        for gi, g in enumerate(gpus):
            if g['idle'] and waiting:
                g['idle'] = False
                push(t, 1, gi)

    while heap:
        t, _, ev, gid, rid_ev = heapq.heappop(heap)
        if ev == 0:
            waiting.append(rid_ev)
            wake(t)
            continue
        if ev == 9:
            g = gpus[gid]
            g['idle'] = True
            wake(t)
            continue

        g = gpus[gid]
        active = g['active']
        n_act = len(active)
        kv_tok = sum(a['kv'] for a in active.values())

        # 이번 스텝에 처리할 프리필 후보 (대기열 맨 앞)
        pref_rid = None
        c = 0
        if waiting:
            r0 = reqs[waiting[0]]
            if g['reserved'] + r0.L + r0.O <= kv_cap:
                pref_rid = waiting[0]
                remaining = r0.L - r0.done_pref
                c = remaining if chunk is None else min(chunk, remaining)

        # 청킹 없음 + 프리필이 들어오면: 이 스텝은 전부 프리필 (디코드 토큰은 멈춘다)
        preempt = (chunk is None) and (pref_rid is not None)
        dt_dec = 0.0 if preempt else decode_step_time(n_act, kv_tok)
        dt_pref = prefill_chunk_time(reqs[pref_rid].done_pref, c) if pref_rid is not None else 0.0
        dt = dt_dec + dt_pref
        if dt == 0.0:
            g['idle'] = True
            continue
        t_end = t + dt
        g['busy_t'] += dt

        if not preempt:                       # 진행 중인 시퀀스에 토큰 1개씩
            for arid, a in list(active.items()):
                a['r'].itls.append(t_end - a['last_t'])
                a['last_t'] = t_end
                a['remaining'] -= 1
                a['kv'] += 1
                if a['remaining'] == 0:
                    r = a['r']
                    r.end_t = t_end
                    g['reserved'] -= r.L + r.O
                    del active[arid]
        if pref_rid is not None:              # 프리필 청크 (다 처리하면 첫 토큰 + 디코드 합류)
            r = reqs[pref_rid]
            r.done_pref += c
            if r.done_pref >= r.L:
                waiting.popleft()
                g['reserved'] += r.L + r.O
                r.first_t = t_end
                r.ttft = t_end - r.arrive
                r.last_t = t_end
                r.remaining = r.O - 1
                if r.remaining > 0:
                    active[r.rid] = {'r': r, 'kv': r.L + 1, 'remaining': r.remaining, 'last_t': t_end}
                else:
                    r.end_t = t_end
                    g['reserved'] -= r.L + r.O
        push(t_end, 1, gid) if (active or waiting) else push(t_end, 9, gid)

    n_workers = n_gpu
    end_time = max(r.end_t for r in reqs if r.end_t is not None)
    busy = sum(g['busy_t'] for g in gpus)
    gpus_total = n_workers * PROF['gpus_per_worker']
    return {'reqs': reqs, 'end_time': end_time, 'gpu_util': busy / (end_time * n_workers),
            'p_util': None, 'd_util': None}


# ============================================================================
# 시뮬레이터 2: P/D 분리 서빙 (worker = GPU 1장[8B] 또는 TP=4 replica[70B])
#   이벤트: ev 0=도착, 1=P 스텝, 2=KV 전송 완료(D 도착), 3=D 스텝, 9=idle 전환
# ============================================================================
def simulate_pd(reqs, n_p, n_d):
    p_queue = deque()
    d_queue = deque()
    P = [{'idle': True, 'busy_t': 0.0} for _ in range(n_p)]
    D = [{'active': {}, 'pending': deque(), 'idle': True, 'busy_t': 0.0, 'reserved': 0}
         for _ in range(n_d)]
    heap = []
    for r in reqs:
        heapq.heappush(heap, (r.arrive, 0, 0, -1, r.rid))
    seq = 1
    kv_cap = PROF['kv_cap']

    def push(t, ev, gid=0, rid=-1):
        nonlocal seq
        seq += 1
        heapq.heappush(heap, (t, seq, ev, gid, rid))

    def wake_p(t):
        for gi, g in enumerate(P):
            if g['idle'] and p_queue:
                g['idle'] = False
                push(t, 1, gi)

    def admit_d(t, rid):
        r = reqs[rid]
        best = None
        for gi, g in enumerate(D):
            if g['reserved'] + r.L + r.O <= kv_cap:
                if best is None or g['reserved'] < D[best]['reserved']:
                    best = gi
        if best is None:
            d_queue.append(rid)
            return
        g = D[best]
        g['reserved'] += r.L + r.O
        g['pending'].append(rid)
        if g['idle']:
            g['idle'] = False
            push(t, 3, best)

    while heap:
        t, _, ev, gid, rid_ev = heapq.heappop(heap)
        if ev == 0:
            p_queue.append(rid_ev)
            wake_p(t)
        elif ev == 9:
            if gid < n_p:
                P[gid]['idle'] = True
                wake_p(t)
            else:
                gi = gid - n_p
                g = D[gi]
                g['idle'] = True
                if g['pending'] or d_queue:
                    push(t, 3, gi)
        elif ev == 1:                                # P: 프리필 한 건 (전체를 한 번에)
            g = P[gid]
            if not p_queue:
                g['idle'] = True
                continue
            rid = p_queue.popleft()
            r = reqs[rid]
            r.p_wait = t - r.arrive
            suffix = r.L - r.done_pref
            dt = prefill_time(suffix)
            t_end = t + dt
            g['busy_t'] += dt
            r.first_t = t_end
            r.ttft = t_end - r.arrive
            r.last_t = t_end
            r.remaining = r.O - 1
            r.transfer_done = t_end + xfer_time(r.L)
            push(r.transfer_done, 2, 0, rid)
            push(t_end, 1, gid) if p_queue else push(t_end, 9, gid)
        elif ev == 2:                                # KV 전송 완료 → D 대기
            admit_d(t, rid_ev)
        else:                                        # D: 디코드 스텝
            g = D[gid]
            active = g['active']
            while g['pending']:
                rid = g['pending'].popleft()
                r = reqs[rid]
                r.d_wait = t - r.transfer_done
                if r.remaining > 0:
                    active[rid] = {'r': r, 'kv': r.L + 1, 'remaining': r.remaining, 'last_t': r.last_t}
            while d_queue:
                rid = d_queue[0]
                r = reqs[rid]
                if g['reserved'] + r.L + r.O > kv_cap:
                    break
                d_queue.popleft()
                g['reserved'] += r.L + r.O
                r.d_wait = t - r.transfer_done
                if r.remaining > 0:
                    active[rid] = {'r': r, 'kv': r.L + 1, 'remaining': r.remaining, 'last_t': r.last_t}
            n_act = len(active)
            kv_tok = sum(a['kv'] for a in active.values())
            dt = decode_step_time(n_act, kv_tok)
            if dt == 0.0:
                g['idle'] = True
                continue
            t_end = t + dt
            g['busy_t'] += dt
            for arid, a in list(active.items()):
                a['r'].itls.append(t_end - a['last_t'])
                a['last_t'] = t_end
                a['remaining'] -= 1
                a['kv'] += 1
                if a['remaining'] == 0:
                    r = a['r']
                    r.end_t = t_end
                    g['reserved'] -= r.L + r.O
                    del active[arid]
            push(t_end, 3, gid) if (active or g['pending'] or d_queue) else push(t_end, 9, n_p + gid)

    end_time = max(r.end_t for r in reqs if r.end_t is not None)
    p_util = sum(g['busy_t'] for g in P) / (end_time * n_p)
    d_util = sum(g['busy_t'] for g in D) / (end_time * n_d)
    return {'reqs': reqs, 'end_time': end_time, 'gpu_util': None,
            'p_util': p_util, 'd_util': d_util}


# ============================================================================
# 지표
# ============================================================================
def pct(xs, q):
    if not xs:
        return float('nan')
    xs = sorted(xs)
    k = (len(xs) - 1) * q
    lo = int(math.floor(k))
    hi = int(math.ceil(k))
    if lo == hi:
        return xs[lo]
    return xs[lo] + (xs[hi] - xs[lo]) * (k - lo)


def summarize(res):
    reqs = res['reqs']
    done = [r for r in reqs if r.end_t is not None]
    end_time = res['end_time']
    ttft = [r.ttft for r in done]
    tpot, maxitl, first_gap, inner = [], [], [], []
    good = 0
    for r in done:
        if r.O > 1 and r.itls:
            tp = (r.end_t - r.first_t) / (r.O - 1)       # TPOT = (마지막 토큰 - 첫 토큰) / (O-1)
            mi = max(r.itls)                             # 최대 토큰 간격 (첫 간격 포함)
            tpot.append(tp)
            maxitl.append(mi)
            first_gap.append(r.itls[0])
            inner.extend(r.itls[1:])                     # 두 번째 토큰 이후 간격 (순수 디코드 지터)
            if r.ttft <= SLO_TTFT and tp <= SLO_TPOT and mi <= SLO_MAX_ITL:
                good += 1
        elif r.ttft <= SLO_TTFT:
            good += 1
    n = len(reqs)
    return {
        'n': n, 'n_done': len(done),
        'good_rate': good / n * 100,
        'goodput': good / end_time,
        'ttft50': pct(ttft, 0.50) * 1000, 'ttft95': pct(ttft, 0.95) * 1000,
        'tpot50': pct(tpot, 0.50) * 1000, 'tpot95': pct(tpot, 0.95) * 1000,
        'firstgap95': pct(first_gap, 0.95) * 1000,
        'itl95': pct(inner, 0.95) * 1000, 'itl99': pct(inner, 0.99) * 1000,
        'maxitl95': pct(maxitl, 0.95) * 1000, 'maxitl_max': max(maxitl) * 1000 if maxitl else float('nan'),
        'gpu_util': res['gpu_util'], 'p_util': res['p_util'], 'd_util': res['d_util'],
        'end_time': end_time,
        'ttft_viol': sum(1 for x in ttft if x > SLO_TTFT) / max(1, len(ttft)) * 100,
        'tpot_viol': sum(1 for x in tpot if x > SLO_TPOT) / max(1, len(tpot)) * 100,
        'itl_viol': sum(1 for x in maxitl if x > SLO_MAX_ITL) / max(1, len(maxitl)) * 100,
        'pwait95': pct([r.p_wait for r in done], 0.95) * 1000,
        'dwait95': pct([r.d_wait for r in done], 0.95) * 1000,
    }


def show(tag, s):
    print(f"{tag:<28} SLO {s['good_rate']:5.1f}% gp {s['goodput']:5.2f} | TTFT p50/95 {s['ttft50']:5.0f}/{s['ttft95']:5.0f} | "
          f"TPOT p50/95 {s['tpot50']:5.1f}/{s['tpot95']:5.1f} | 내부ITL p95/99 {s['itl95']:6.1f}/{s['itl99']:6.1f} | "
          f"최대간격 p95 {s['maxitl95']:6.1f} | 첫간격95 {s['firstgap95']:6.1f} | "
          f"util {s['gpu_util'] or 0:.2f} P{s['p_util'] or 0:.2f} D{s['d_util'] or 0:.2f} | end {s['end_time']:.0f}s")


# ============================================================================
# 실험
# ============================================================================
def experiment_1():
    global SLO_TPOT
    print('=' * 156)
    print('[1] 간섭의 물리 — 16 GPU(H100 80GB) · 8B(1 GPU/worker) · RAG 80% / 채팅 20% · λ=18 req/s')
    print('=' * 156)
    print(f"SLO: TTFT ≤ {SLO_TTFT:.1f}s · TPOT ≤ {SLO_TPOT*1000:.0f}ms · 최대 토큰 간격(첫 간격 포함) ≤ {SLO_MAX_ITL*1000:.0f}ms")
    print('프롬프트: RAG lognormal(중앙 15k, 4k~32k) · 채팅 800(200~2,000) · 출력 균등(150~450, 평균 300토큰)')
    print()
    reqs = make_requests(18.0, 500, 'mixed', SEED + 11, rag_share=0.8)
    hdr = (f"{'시나리오':<28}| {'SLO충족':>7} | {'goodput':>7} | {'TTFT p50/p95(ms)':>17} | {'TPOT p50/p95(ms)':>17} | "
           f"{'내부ITL p95/p99':>17} | {'최대간격 p95':>11} | {'첫간격 p95':>9} | {'util':>13}")
    print(hdr)
    print('-' * len(hdr))
    set_profile('8B', 50e9)      # RDMA 400G
    d400 = simulate_pd(clone(reqs), 11, 5)
    set_profile('8B', 12.5e9)    # RDMA 100G
    d100 = simulate_pd(clone(reqs), 11, 5)
    set_profile('8B', 1.25e9)    # TCP 10G
    dtcp = simulate_pd(clone(reqs), 11, 5)
    set_profile('8B', 50e9)
    rows = [
        ('A. 통짜 · 프리필 우선(청킹 없음)', simulate_colocated(clone(reqs), 16, chunk=None)),
        ('B. 통짜 · 청킹 1,024', simulate_colocated(clone(reqs), 16, chunk=1024)),
        ('C. 통짜 · 청킹 8,192 (기본 예산)', simulate_colocated(clone(reqs), 16, chunk=8192)),
        ('D. P/D 11P+5D · RDMA 400G', d400),
        ('E. P/D 11P+5D · RDMA 100G', d100),
        ('F. P/D 11P+5D · TCP 10G', dtcp),
        ('G. P/D 8P+8D · RDMA 400G (비율 실패)', simulate_pd(clone(reqs), 8, 8)),
    ]
    for tag, res in rows:
        show(tag, summarize(res))
    print()
    print('■ SLO를 조이면 어느 쪽이 먼저 무너지나 — TPOT 기준만 50→40→30→20ms로 (TTFT 2.0s · 최대 간격 300ms 고정)')
    print(f"{'구성':<22}| " + ' | '.join(f'TPOT≤{x}ms (SLO% / goodput)' for x in (50, 40, 30, 20)))
    print('-' * 118)
    base_tpot = SLO_TPOT
    for tag, res in rows[:4]:
        cells = []
        for tp in (0.050, 0.040, 0.030, 0.020):
            SLO_TPOT = tp
            s = summarize(res)
            cells.append(f"{s['good_rate']:5.1f}% / {s['goodput']:5.2f}          ")
        print(f"{tag:<22}| " + ' | '.join(cells))
    SLO_TPOT = base_tpot
    print()


def experiment_2():
    print('=' * 156)
    print('[2] KV 전송 비용 — 모델 × 프롬프트 길이 × 인터커넥트 (전송 시간 ms)')
    print('=' * 156)
    models = [('8B (1 GPU)', 32, 8), ('70B (TP=4)', 80, 8), ('405B (TP=8)', 126, 8)]
    fabrics = [('NVLink 450GB/s', 450e9), ('PCIe Gen5 64GB/s', 64e9), ('RDMA 400G 50GB/s', 50e9),
               ('RDMA 100G 12.5GB/s', 12.5e9), ('TCP 10G 1.25GB/s', 1.25e9)]
    lens = [1000, 8000, 32000, 128000]
    print('KV 바이트/토큰 = 2(K,V) × 층 × KV헤드(8) × head_dim(128) × 2B(FP16)  [GQA: 모델별 KV헤드 8개 공통 가정]')
    print()
    for name, layers, kvh in models:
        per_tok = layers * kvh * 128 * 2 * 2
        print(f'■ {name} — KV {per_tok/1024:.0f} KiB/토큰 · 32k 프롬프트 = {per_tok*32000/1e9:.2f} GB · 128k = {per_tok*128000/1e9:.2f} GB')
        print(f"  {'프롬프트':>8} | {'KV 용량':>9} | " + ' | '.join(f'{f[0]:>18}' for f in fabrics))
        for L in lens:
            gb = per_tok * L / 1e9
            cells = ' | '.join(f'{(XFER_OVERHEAD + per_tok*L/bw)*1000:>18.1f}' for _, bw in fabrics)
            print(f"  {L:>8,} | {gb:>7.2f}GB | {cells}")
        print()
    print('※ 전송 시간 = 2ms 고정 지연 + KV 바이트 ÷ 링크 대역폭. 링크를 온전히 그 방향으로 쓴다는 낙관적 가정이고,')
    print('   프리필이 끝난 뒤에 전송을 시작한다고 봤다(레이어 단위 스트리밍으로 겹치면 노출 지연은 더 줄어든다).')
    print()
    print('■ "옮기느니 다시 계산한다" 손익분기 — 70B(TP=4) · 32k 프롬프트 · KV 10.49 GB')
    per_tok_70 = 80 * 8 * 128 * 2 * 2
    L = 32000
    set_profile('70B')
    recompute = prefill_time(L)
    print(f'  P worker 1대(TP=4 replica)가 같은 32k를 처음부터 다시 프리필하는 시간: {recompute:.2f}s')
    for fname, bw in fabrics:
        tt = XFER_OVERHEAD + per_tok_70 * L / bw
        print(f"  {fname:<20} 전송 {tt:7.3f}s → {'전송 승' if tt < recompute else '재계산 승'}")
    print()
    print('■ FP16 vs FP8 KV 캐시 — 16k 프롬프트를 RDMA 400G로 옮길 때')
    for name, per_tok in [('8B FP16', 131072), ('8B FP8', 65536), ('70B FP16', 327680), ('70B FP8', 163840)]:
        print(f"  {name:<10} KV {per_tok*16000/1e9:5.2f} GB → {(XFER_OVERHEAD + per_tok*16000/50e9)*1000:6.1f} ms")
    set_profile('8B')
    print()


def experiment_3():
    print('=' * 156)
    print('[3] 청크 크기 스윕 — 청크 하나로 TTFT와 ITL을 동시에 못 잡는다 (통짜 vs P/D) · RAG 80% · 8B 16 GPU · λ=18')
    print('=' * 156)
    reqs8 = make_requests(18.0, 500, 'mixed', SEED + 11, rag_share=0.8)
    hdr = (f"{'통짜 · 청크(토큰)':>18} | {'SLO충족':>7} | {'goodput':>7} | {'TTFT p50/p95':>13} | {'TPOT p50/p95':>13} | "
           f"{'내부ITL p95':>10} | {'최대간격 p95':>11} | {'util':>5}")
    print(hdr); print('-' * len(hdr))
    for ch in (256, 512, 1024, 2048, 4096, 8192, None):
        s = summarize(simulate_colocated(clone(reqs8), 16, chunk=ch))
        tag = '없음(프리필 우선)' if ch is None else f'{ch:,}'
        print(f"{tag:>18} | {s['good_rate']:6.1f}% | {s['goodput']:7.2f} | {s['ttft50']:>5.0f}/{s['ttft95']:<7.0f} | "
              f"{s['tpot50']:>5.1f}/{s['tpot95']:<7.1f} | {s['itl95']:>10.1f} | {s['maxitl95']:>11.1f} | {s['gpu_util']:5.2f}")
    s = summarize(simulate_pd(clone(reqs8), 11, 5))
    print(f"{'P/D 11P+5D':>18} | {s['good_rate']:6.1f}% | {s['goodput']:7.2f} | {s['ttft50']:>5.0f}/{s['ttft95']:<7.0f} | "
          f"{s['tpot50']:>5.1f}/{s['tpot95']:<7.1f} | {s['itl95']:>10.1f} | {s['maxitl95']:>11.1f} | P{s['p_util']:.2f} D{s['d_util']:.2f}")
    print()
    print('■ 70B-class (TP=4 → 1 worker = 4 GPU, 32 GPU = 8 worker) · 같은 워크로드 · λ=2.6 req/s · TTFT SLO 5.0s')
    global SLO_TTFT
    old_ttft = SLO_TTFT
    SLO_TTFT = 5.0
    set_profile('70B')
    reqs70 = make_requests(2.6, 250, 'mixed', SEED + 12, rag_share=0.8)
    hdr = (f"{'구성':>20} | {'SLO충족':>7} | {'goodput':>7} | {'TTFT p50/p95':>13} | {'TPOT p50/p95':>13} | "
           f"{'내부ITL p95':>10} | {'최대간격 p95':>11} | {'util':>11}")
    print(hdr); print('-' * len(hdr))
    for ch in (256, 1024, 4096):
        s = summarize(simulate_colocated(clone(reqs70), 8, chunk=ch))
        print(f"{'통짜 · 청크 '+format(ch, ','):>20} | {s['good_rate']:6.1f}% | {s['goodput']:7.2f} | {s['ttft50']:>5.0f}/{s['ttft95']:<7.0f} | "
              f"{s['tpot50']:>5.1f}/{s['tpot95']:<7.1f} | {s['itl95']:>10.1f} | {s['maxitl95']:>11.1f} | {s['gpu_util']:11.2f}")
    for np_, nd_ in ((4, 4), (5, 3), (6, 2)):
        s = summarize(simulate_pd(clone(reqs70), np_, nd_))
        print(f"{f'P/D {np_}P+{nd_}D (worker)':>20} | {s['good_rate']:6.1f}% | {s['goodput']:7.2f} | {s['ttft50']:>5.0f}/{s['ttft95']:<7.0f} | "
              f"{s['tpot50']:>5.1f}/{s['tpot95']:<7.1f} | {s['itl95']:>10.1f} | {s['maxitl95']:>11.1f} | P{s['p_util']:.2f} D{s['d_util']:.2f}")
    SLO_TTFT = old_ttft
    set_profile('8B')
    print()


def experiment_4():
    print('=' * 156)
    print('[4] P:D 비율 스윕 × 워크로드 — 최적 비율은 워크로드가 정한다 (8B · 16 GPU)')
    print('=' * 156)
    print('■ RAG형(80/20) 비율 스윕 — λ=18 req/s')
    reqs = make_requests(18.0, 500, 'mixed', SEED + 11, rag_share=0.8)
    hdr = (f"{'P:D (16 GPU)':>13} | {'SLO충족':>7} | {'goodput':>7} | {'TTFT p95':>8} | {'TPOT p95':>8} | {'최대간격 p95':>11} | "
           f"{'P util':>6} | {'D util':>6} | {'P대기 p95':>9} | {'D대기 p95':>9}")
    print(hdr); print('-' * len(hdr))
    for p in (4, 6, 7, 8, 9, 10, 11, 12, 13):
        s = summarize(simulate_pd(clone(reqs), p, 16 - p))
        print(f"{f'{p}P+{16-p}D':>13} | {s['good_rate']:6.1f}% | {s['goodput']:7.2f} | {s['ttft95']:8.0f} | {s['tpot95']:8.1f} | "
              f"{s['maxitl95']:11.0f} | {s['p_util']:6.2f} | {s['d_util']:6.2f} | {s['pwait95']:9.0f} | {s['dwait95']:9.0f}")
    print()
    print('■ 워크로드별 최적 비율 vs 통짜 서빙')
    workloads = [
        ('채팅형 (입력 800 / 출력 300)', dict(lam=50.0, mix='chat', rag_share=0.0)),
        ('RAG형 80/20 (입력 15k / 출력 300)', dict(lam=18.0, mix='mixed', rag_share=0.8)),
        ('RAG형 + 프리픽스 적중 60%', dict(lam=18.0, mix='mixed', rag_share=0.8, prefix_len=8000, prefix_hit=0.6)),
        ('추론형 (입력 2k / 출력 4,000)', dict(lam=0.85, mix='reason', rag_share=0.0)),
    ]
    hdr = (f"{'워크로드':<30} | {'최적 P:D':>8} | {'P/D SLO%':>8} | {'P/D goodput':>11} | {'P/D TPOT p95':>12} | "
           f"{'통짜1024 SLO%/goodput':>20} | {'통짜1024 TPOT':>12} | {'통짜8192 SLO%':>12}")
    print(hdr); print('-' * len(hdr))
    for wname, kw in workloads:
        n = 100 if kw['mix'] == 'reason' else 500
        seed = SEED + 11 if (kw['mix'] == 'mixed' and not kw.get('prefix_len')) else SEED + 21
        reqs = make_requests(kw['lam'], n, kw['mix'], seed, rag_share=kw.get('rag_share', 0.8),
                             prefix_len=kw.get('prefix_len', 0), prefix_hit=kw.get('prefix_hit', 0.0))
        runs = [(p, summarize(simulate_pd(clone(reqs), p, 16 - p))) for p in range(1, 16)]
        top = max(x[1]['goodput'] for x in runs)
        p, s = min((x for x in runs if x[1]['goodput'] >= top * 0.9999), key=lambda x: x[0])
        b1024 = summarize(simulate_colocated(clone(reqs), 16, chunk=1024))
        b8192 = summarize(simulate_colocated(clone(reqs), 16, chunk=8192))
        print(f"{wname:<30} | {f'{p}:{16-p}':>8} | {s['good_rate']:7.1f}% | {s['goodput']:11.2f} | {s['tpot95']:12.1f} | "
              f"{f'{b1024['good_rate']:5.1f}% / {b1024['goodput']:5.2f}':>20} | {b1024['tpot95']:12.1f} | {b8192['good_rate']:11.1f}%")
        print(f"    └ P util {s['p_util']:.2f} · D util {s['d_util']:.2f} · TTFT p95 P/D {s['ttft95']:.0f}ms vs 통짜1024 {b1024['ttft95']:.0f}ms · "
              f"최대간격 p95 P/D {s['maxitl95']:.0f}ms vs 통짜1024 {b1024['maxitl95']:.0f}ms")
    print()


if __name__ == '__main__':
    t0 = time.time()
    experiment_1()
    experiment_2()
    experiment_3()
    experiment_4()
    print(f'total elapsed {time.time() - t0:.1f} s')
````

### 실제 실행 결과 (`python3 pd_disagg_lab.py`)

```text
============================================================================================================================================================
[1] 간섭의 물리 — 16 GPU(H100 80GB) · 8B(1 GPU/worker) · RAG 80% / 채팅 20% · λ=18 req/s
============================================================================================================================================================
SLO: TTFT ≤ 2.0s · TPOT ≤ 50ms · 최대 토큰 간격(첫 간격 포함) ≤ 300ms
프롬프트: RAG lognormal(중앙 15k, 4k~32k) · 채팅 800(200~2,000) · 출력 균등(150~450, 평균 300토큰)

시나리오                        |   SLO충족 | goodput |  TTFT p50/p95(ms) |  TPOT p50/p95(ms) |     내부ITL p95/p99 |    최대간격 p95 |   첫간격 p95 |          util
-----------------------------------------------------------------------------------------------------------------------------------------------------
A. 통짜 · 프리필 우선(청킹 없음)        SLO   4.6% gp  0.66 | TTFT p50/95   501/ 1381 | TPOT p50/95  25.8/ 49.5 | 내부ITL p95/99   17.9/ 632.4 | 최대간격 p95 1998.7 | 첫간격95  526.1 | util 0.90 P0.00 D0.00 | end 35s
B. 통짜 · 청킹 1,024             SLO  97.0% gp 15.00 | TTFT p50/95   191/  564 | TPOT p50/95  26.0/ 47.9 | 내부ITL p95/99   60.5/  66.2 | 최대간격 p95   73.9 | 첫간격95   58.2 | util 0.96 P0.00 D0.00 | end 32s
C. 통짜 · 청킹 8,192 (기본 예산)     SLO   2.2% gp  0.34 | TTFT p50/95   199/  405 | TPOT p50/95  26.2/ 50.6 | 내부ITL p95/99  144.6/ 353.4 | 최대간격 p95  405.9 | 첫간격95  352.2 | util 0.95 P0.00 D0.00 | end 33s
D. P/D 11P+5D · RDMA 400G    SLO  91.6% gp 13.37 | TTFT p50/95   986/ 2227 | TPOT p50/95  14.1/ 17.9 | 내부ITL p95/99   18.3/  18.9 | 최대간격 p95  104.7 | 첫간격95  104.7 | util 0.00 P0.73 D0.96 | end 34s
E. P/D 11P+5D · RDMA 100G    SLO  84.2% gp 12.23 | TTFT p50/95   986/ 2227 | TPOT p50/95  14.5/ 18.3 | 내부ITL p95/99   18.2/  19.1 | 최대간격 p95  349.4 | 첫간격95  349.4 | util 0.00 P0.72 D0.96 | end 34s
F. P/D 11P+5D · TCP 10G      SLO  19.2% gp  2.62 | TTFT p50/95   986/ 2227 | TPOT p50/95  18.7/ 27.8 | 내부ITL p95/99   18.4/  18.9 | 최대간격 p95 3329.9 | 첫간격95 3329.9 | util 0.00 P0.68 D0.94 | end 37s
G. P/D 8P+8D · RDMA 400G (비율 실패) SLO  48.6% gp  6.21 | TTFT p50/95  2233/ 7336 | TPOT p50/95   9.1/  9.6 | 내부ITL p95/99    9.7/  10.0 | 최대간격 p95   96.6 | 첫간격95   96.6 | util 0.00 P0.88 D0.95 | end 39s

■ SLO를 조이면 어느 쪽이 먼저 무너지나 — TPOT 기준만 50→40→30→20ms로 (TTFT 2.0s · 최대 간격 300ms 고정)
구성                    | TPOT≤50ms (SLO% / goodput) | TPOT≤40ms (SLO% / goodput) | TPOT≤30ms (SLO% / goodput) | TPOT≤20ms (SLO% / goodput)
----------------------------------------------------------------------------------------------------------------------
A. 통짜 · 프리필 우선(청킹 없음) |   4.6% /  0.66           |   4.6% /  0.66           |   4.6% /  0.66           |   4.6% /  0.66          
B. 통짜 · 청킹 1,024      |  97.0% / 15.00           |  80.4% / 12.43           |  57.8% /  8.94           |  33.8% /  5.23          
C. 통짜 · 청킹 8,192 (기본 예산)|   2.2% /  0.34           |   2.2% /  0.34           |   2.2% /  0.34           |   2.2% /  0.34          
D. P/D 11P+5D · RDMA 400G|  91.6% / 13.37           |  91.6% / 13.37           |  91.6% / 13.37           |  91.6% / 13.37          

============================================================================================================================================================
[2] KV 전송 비용 — 모델 × 프롬프트 길이 × 인터커넥트 (전송 시간 ms)
============================================================================================================================================================
KV 바이트/토큰 = 2(K,V) × 층 × KV헤드(8) × head_dim(128) × 2B(FP16)  [GQA: 모델별 KV헤드 8개 공통 가정]

■ 8B (1 GPU) — KV 128 KiB/토큰 · 32k 프롬프트 = 4.19 GB · 128k = 16.78 GB
      프롬프트 |     KV 용량 |     NVLink 450GB/s |   PCIe Gen5 64GB/s |   RDMA 400G 50GB/s | RDMA 100G 12.5GB/s |   TCP 10G 1.25GB/s
     1,000 |    0.13GB |                2.3 |                4.0 |                4.6 |               12.5 |              106.9
     8,000 |    1.05GB |                4.3 |               18.4 |               23.0 |               85.9 |              840.9
    32,000 |    4.19GB |               11.3 |               67.5 |               85.9 |              337.5 |             3357.4
   128,000 |   16.78GB |               39.3 |              264.1 |              337.5 |             1344.2 |            13423.8

■ 70B (TP=4) — KV 320 KiB/토큰 · 32k 프롬프트 = 10.49 GB · 128k = 41.94 GB
      프롬프트 |     KV 용량 |     NVLink 450GB/s |   PCIe Gen5 64GB/s |   RDMA 400G 50GB/s | RDMA 100G 12.5GB/s |   TCP 10G 1.25GB/s
     1,000 |    0.33GB |                2.7 |                7.1 |                8.6 |               28.2 |              264.1
     8,000 |    2.62GB |                7.8 |               43.0 |               54.4 |              211.7 |             2099.2
    32,000 |   10.49GB |               25.3 |              165.8 |              211.7 |              840.9 |             8390.6
   128,000 |   41.94GB |               95.2 |              657.4 |              840.9 |             3357.4 |            33556.4

■ 405B (TP=8) — KV 504 KiB/토큰 · 32k 프롬프트 = 16.52 GB · 128k = 66.06 GB
      프롬프트 |     KV 용량 |     NVLink 450GB/s |   PCIe Gen5 64GB/s |   RDMA 400G 50GB/s | RDMA 100G 12.5GB/s |   TCP 10G 1.25GB/s
     1,000 |    0.52GB |                3.1 |               10.1 |               12.3 |               43.3 |              414.9
     8,000 |    4.13GB |               11.2 |               66.5 |               84.6 |              332.3 |             3305.0
    32,000 |   16.52GB |               38.7 |              260.0 |              332.3 |             1323.2 |            13214.1
   128,000 |   66.06GB |              148.8 |             1034.2 |             1323.2 |             5286.8 |            52850.2

※ 전송 시간 = 2ms 고정 지연 + KV 바이트 ÷ 링크 대역폭. 링크를 온전히 그 방향으로 쓴다는 낙관적 가정이고,
   프리필이 끝난 뒤에 전송을 시작한다고 봤다(레이어 단위 스트리밍으로 겹치면 노출 지연은 더 줄어든다).

■ "옮기느니 다시 계산한다" 손익분기 — 70B(TP=4) · 32k 프롬프트 · KV 10.49 GB
  P worker 1대(TP=4 replica)가 같은 32k를 처음부터 다시 프리필하는 시간: 4.01s
  NVLink 450GB/s       전송   0.025s → 전송 승
  PCIe Gen5 64GB/s     전송   0.166s → 전송 승
  RDMA 400G 50GB/s     전송   0.212s → 전송 승
  RDMA 100G 12.5GB/s   전송   0.841s → 전송 승
  TCP 10G 1.25GB/s     전송   8.391s → 재계산 승

■ FP16 vs FP8 KV 캐시 — 16k 프롬프트를 RDMA 400G로 옮길 때
  8B FP16    KV  2.10 GB →   43.9 ms
  8B FP8     KV  1.05 GB →   23.0 ms
  70B FP16   KV  5.24 GB →  106.9 ms
  70B FP8    KV  2.62 GB →   54.4 ms

============================================================================================================================================================
[3] 청크 크기 스윕 — 청크 하나로 TTFT와 ITL을 동시에 못 잡는다 (통짜 vs P/D) · RAG 80% · 8B 16 GPU · λ=18
============================================================================================================================================================
       통짜 · 청크(토큰) |   SLO충족 | goodput |  TTFT p50/p95 |  TPOT p50/p95 |  내부ITL p95 |    최대간격 p95 |  util
---------------------------------------------------------------------------------------------------------
               256 |   54.8% |    7.43 |  1263/5858    |  18.6/21.3    |       22.8 |        26.2 |  0.96
               512 |   82.0% |   12.20 |   442/2245    |  23.6/32.9    |       36.6 |        41.6 |  0.96
             1,024 |   97.0% |   15.00 |   191/564     |  26.0/47.9    |       60.5 |        73.9 |  0.96
             2,048 |   93.6% |   13.98 |   118/325     |  26.6/51.5    |      100.3 |       125.2 |  0.92
             4,096 |   95.0% |   14.67 |   139/325     |  27.0/49.8    |      168.4 |       225.8 |  0.96
             8,192 |    2.2% |    0.34 |   199/405     |  26.2/50.6    |      144.6 |       405.9 |  0.95
        없음(프리필 우선) |    4.6% |    0.66 |   501/1381    |  25.8/49.5    |       17.9 |      1998.7 |  0.90
        P/D 11P+5D |   91.6% |   13.37 |   986/2227    |  14.1/17.9    |       18.3 |       104.7 | P0.73 D0.96

■ 70B-class (TP=4 → 1 worker = 4 GPU, 32 GPU = 8 worker) · 같은 워크로드 · λ=2.6 req/s · TTFT SLO 5.0s
                  구성 |   SLO충족 | goodput |  TTFT p50/p95 |  TPOT p50/p95 |  내부ITL p95 |    최대간격 p95 |        util
-----------------------------------------------------------------------------------------------------------------
         통짜 · 청크 256 |  100.0% |    2.24 |   470/1267    |  22.1/27.9    |       47.6 |        59.3 |        0.93
       통짜 · 청크 1,024 |  100.0% |    2.24 |   315/891     |  22.7/30.5    |      110.8 |       192.9 |        0.93
       통짜 · 청크 4,096 |    2.8% |    0.06 |   297/932     |  22.7/31.0    |       15.6 |       669.5 |        0.91
  P/D 4P+4D (worker) |   97.2% |    2.13 |  1933/4492    |  14.1/14.9    |       14.4 |       227.8 | P0.79 D0.95
  P/D 5P+3D (worker) |   99.6% |    2.19 |  1392/4014    |  14.4/15.2    |       14.7 |       230.1 | P0.63 D1.03
  P/D 6P+2D (worker) |  100.0% |    2.19 |  1289/4014    |  15.1/16.1    |       15.8 |       232.1 | P0.53 D0.98

============================================================================================================================================================
[4] P:D 비율 스윕 × 워크로드 — 최적 비율은 워크로드가 정한다 (8B · 16 GPU)
============================================================================================================================================================
■ RAG형(80/20) 비율 스윕 — λ=18 req/s
 P:D (16 GPU) |   SLO충족 | goodput | TTFT p95 | TPOT p95 |    최대간격 p95 | P util | D util |   P대기 p95 |   D대기 p95
---------------------------------------------------------------------------------------------------------------
       4P+12D |    4.8% |    0.33 |    39597 |      7.8 |          93 |   0.94 |   0.90 |     39148 |         6
       6P+10D |   11.4% |    1.14 |    17940 |      8.4 |          93 |   0.91 |   0.94 |     17519 |         7
        7P+9D |   23.6% |    2.70 |    11850 |      8.9 |          96 |   0.90 |   0.95 |     11398 |         7
        8P+8D |   48.6% |    6.21 |     7336 |      9.6 |          97 |   0.88 |   0.95 |      6854 |         8
        9P+7D |   54.2% |    7.45 |     4998 |     10.8 |          98 |   0.84 |   0.96 |      4376 |         9
       10P+6D |   65.2% |    9.33 |     3308 |     13.1 |          99 |   0.79 |   0.95 |      2565 |        11
       11P+5D |   91.6% |   13.37 |     2227 |     17.9 |         105 |   0.73 |   0.96 |      1333 |        15
       12P+4D |   85.8% |   11.82 |     1513 |     29.0 |        2947 |   0.63 |   0.96 |       547 |      2860
       13P+3D |   67.0% |    7.72 |     1408 |     57.8 |        9647 |   0.49 |   0.98 |       251 |      9569

■ 워크로드별 최적 비율 vs 통짜 서빙
워크로드                           |   최적 P:D | P/D SLO% | P/D goodput | P/D TPOT p95 |  통짜1024 SLO%/goodput |  통짜1024 TPOT |  통짜8192 SLO%
--------------------------------------------------------------------------------------------------------------------------------------
채팅형 (입력 800 / 출력 300)          |     5:11 |   100.0% |       36.64 |          6.7 |       100.0% / 36.66 |          7.6 |       100.0%
    └ P util 0.22 · D util 0.95 · TTFT p95 P/D 60ms vs 통짜1024 40ms · 최대간격 p95 P/D 17ms vs 통짜1024 41ms
RAG형 80/20 (입력 15k / 출력 300)   |     11:5 |    91.6% |       13.37 |         17.9 |        97.0% / 15.00 |         47.9 |         2.2%
    └ P util 0.73 · D util 0.96 · TTFT p95 P/D 2227ms vs 통짜1024 564ms · 최대간격 p95 P/D 105ms vs 통짜1024 74ms
RAG형 + 프리픽스 적중 60%             |      9:7 |   100.0% |       15.37 |         11.9 |       100.0% / 15.29 |         23.6 |         3.4%
    └ P util 0.68 · D util 0.96 · TTFT p95 P/D 1222ms vs 통짜1024 228ms · 최대간격 p95 P/D 100ms vs 통짜1024 69ms
추론형 (입력 2k / 출력 4,000)         |     5:11 |   100.0% |        0.56 |          6.7 |       100.0% /  0.56 |          6.8 |       100.0%
    └ P util 0.01 · D util 0.86 · TTFT p95 P/D 163ms vs 통짜1024 36ms · 최대간격 p95 P/D 25ms vs 통짜1024 43ms

total elapsed 13.2 s
```

_출력 읽는 법: 실험 [1]의 `SLO충족`은 TTFT ≤ 2.0s · TPOT ≤ 50ms · 최대 간격 ≤ 300ms를 모두 만족한 요청의 비율, `goodput`은 그 요청 수를 관측 창(`end`)으로 나눈 값(초당), `내부ITL`은 **두 번째 토큰 이후**의 토큰 간격(순수 디코드 지터), `최대간격`은 요청별 **첫 간격을 포함한 최대 토큰 간격**의 p95, `첫간격`은 첫 토큰과 두 번째 토큰 사이의 간격입니다. 실험 [3]의 70B-class 표는 1 worker = TP=4(4 GPU)라서 `P/D 5P+3D`는 worker 수(32 GPU 중 P 20장·D 12장)입니다. 실험 [4]의 `P대기`·`D대기`는 각각 프리필 시작 전 대기와 KV 전송 완료 후 디코드 시작 전 대기의 p95입니다._

### 결과 읽기 3가지

| 항목 | 실험 [1] · 간섭의 물리 | 실험 [2] · KV 전송 비용 | 실험 [3]·[4] · 청크와 비율 |
|---|---|---|---|
| **핵심 표** | **A** 4.6%·최대 간격 1,998.7ms · **B(1,024)** 97.0%·goodput 15.00·TPOT 26.0/47.9·내부 ITL 60.5 · **C(8,192)** 2.2%·405.9ms · **D(P/D 400G)** 91.6%·13.37·TPOT **14.1/17.9**·ITL **18.3**·최대 간격 104.7 · **E(100G)** 84.2%·349.4ms · **F(10G)** 19.2%·3,329.9ms · **G(8:8)** 48.6%·TTFT 7,336ms. TPOT 30ms: B 57.8% vs D 91.6% | 70B 32k KV **10.49GB**: NVLink 25.3 · PCIe 165.8 · 400G 211.7 · 100G 840.9 · TCP 10G **8,390.6ms**(재프리필 4.01s보다 느림). 8B 32k 4.19GB: 11.3/67.5/85.9/337.5/3,357.4ms. FP8 KV → 전송 절반(70B 16k 106.9→54.4ms) | **8B 청크**: 256 → TTFT 5,858ms(54.8%) · **1,024 → 97.0%** · 4,096 → 최대 간격 225.8ms · 8,192 → 405.9ms(2.2%). **70B**: 1,024 → 192.9ms·TPOT 30.5 · 4,096 → 669.5ms(2.8%) · P/D 5P+3D 99.6%·TPOT 15.2. **비율**: RAG형 **11:5**(91.6%) · 채팅형 5:11 · 프리픽스 적중 60% **9:7** · 추론형 P util 1% |
| **왜** | 프리필은 compute-bound·디코드는 memory-bound라 같은 스텝에 얹으면 짧은 쪽이 긴 쪽을 기다린다. 청킹은 그 대기를 잘게 쪼갤 뿐 없애지 못한다 — 작은 청크는 프리필을 늘리고(256: 60스텝), 큰 청크는 스텝을 길게 만든다(8,192: 406ms) | KV 바이트 = 2×층×KV헤드×head_dim×2B에 길이를 곱한 양. 링크 대역폭이 낮으면 전송 시간이 재계산(4.01s)을 넘어선다. 전송은 첫 토큰 뒤에 도착하므로 TTFT가 아니라 첫 간격을 망친다 | 비율은 프리필 작업량과 디코드 작업량의 비. 프리필은 버스트에 약해 여유가 필요하고, D가 포화되면 대기가 첫 간격(최대 9,647ms)으로 터진다. 프리픽스 캐시는 P 작업을 줄여 비율을 D 쪽으로 옮긴다 |
| **실무 결론** | P/D는 TPOT·ITL을 2~4배 낮추고 SLO를 조일 때 goodput으로 이어진다. 대신 KV 전송·비율·첫 간격이 새 비용이다. 8B·50ms SLO에서는 잘 튜닝한 청킹이 대등하거나 낫다 | P/D 전에 **RDMA/NVLink부터 확인**하라. TCP면 하지 마라. FP8 KV·레이어 스트리밍·양방향 KV로 전송을 깎아라 | 청크 크기는 모델·GPU가 바뀌면 다시 튜닝. P/D를 쓴다면 **비율을 워크로드별로 계산하고** P에 headroom을 둬라. D의 KV 용량이 동시 세션 상한이다 |

> **시뮬레이터 가정의 한계**: 모델은 Llama-3.1-8B급(가중치 16.1GB, KV 128 KiB/토큰, HBM 3.35 TB/s)과 70B-class(TP=4, GPU당 가중치 35GB·KV 80 KiB/토큰)이고, **prefill 처리량(8B 30k tok/s + 2차 항 0.3, 70B worker 13.6k tok/s)과 디코드 스텝 고정 오버헤드(1.5ms·2.5ms), KV 상주 한도(8B 40만·70B 45만 토큰), 전송 오버헤드 2ms·RDMA 400G 50GB/s**는 실제 벤치마크가 아니라 가정입니다. 요청 크기 분포(RAG lognormal 중앙 15k·4k~32k, 채팅 800·200~2,000, 출력 150~450·추론 4,000)와 도착(포아송)도 합성입니다. 프리필과 디코드 비용은 단순히 **더한다**고 봤고(커널 오버랩 없음), 전송은 프리필 종료 후에 시작한다고 봤습니다(레이어 스트리밍으로 겹치면 노출 지연이 줄어듭니다). D의 KV 대기는 요청별 `L+O`를 예약하는 보수적 방식입니다. 16 GPU·고정 부하·500요청(70B 250·추론형 100)의 한 판이라 시드에 따라 ±10% 흔들림이 있습니다(예: 실험 [4]의 최적 비율은 11:5 vs 12:4 경계에서 한 장 차이가 나기도 합니다). 절대값이 아니라 **"무엇이 무엇과 맞바뀌고, 어느 지점에서 순서가 뒤집히는가"** 의 구조만 읽어 주세요. 도입 판단은 대상 모델·GPU·실제 로그로 재야 합니다.

---

## 🧰 실무 설정: vLLM 두 프로세스에서 llm-d·OpenShift AI까지 (2026년 12월 기준)

**① vLLM — 두 프로세스와 KV 커넥터.** vLLM은 같은 모델을 띄운 두 인스턴스에 `--kv-transfer-config`로 역할을 나눠 줍니다. P는 `kv_producer`, D는 `kv_consumer`이고(`kv_both`는 deprecated), 커넥터는 NVIDIA GPU 기본인 `NixlConnector`입니다[^8]. 같은 호스트 예시는 이렇습니다.

```bash
# P (prefiller) — CUDA_VISIBLE_DEVICES=0
VLLM_NIXL_SIDE_CHANNEL_PORT=5600 vllm serve <MODEL> --port 8100 \
  --kv-transfer-config '{"kv_connector":"NixlConnector","kv_role":"kv_producer","kv_load_failure_policy":"fail"}'

# D (decoder) — CUDA_VISIBLE_DEVICES=1
VLLM_NIXL_SIDE_CHANNEL_PORT=5601 vllm serve <MODEL> --port 8200 \
  --kv-transfer-config '{"kv_connector":"NixlConnector","kv_role":"kv_consumer","kv_load_failure_policy":"fail"}'

# 청킹 손잡이 (통짜로 갈 때)
vllm serve <MODEL> --max-num-batched-tokens 1024        # 스텝당 토큰 예산 = 사실상 청크 상한
#   --enable-chunked-prefill / --long-prefill-token-threshold N
```

- **`kv_load_failure_policy`**: 기본은 `fail`(실패한 요청은 오류로 끝냄)입니다. `recompute`는 D가 실패한 블록을 직접 다시 계산하는데, vLLM 문서는 "디코드 최적화 설정으로 프리필을 하게 되어 비효율적이고 다른 디코드의 tail latency를 늘린다"며 권하지 않습니다[^8]. **KV 전송 실패를 조용히 프리필로 덮지 않는다**는 뜻이라, 모니터링 관점에서 기본값이 낫습니다.
- **전송 겹치기**: `MooncakeConnector`는 기본 `transfer_mode: "request"`(프리필 종료 후 전송)와 `"layerwise"`(레이어가 준비되는 대로 전송)를 고를 수 있습니다[^11]. NIXL 쪽도 전송은 비동기(Decode가 P의 KV 블록을 pull)입니다[^8].
- **멀티턴**: `bidirectional_kv_transfer`를 켜면 D가 들고 있는 이전 턴 KV를 P가 RDMA로 당겨와 새 토큰만 계산합니다[^8]. 대화형 서비스라면 켜 둘 이유가 큽니다.

**② 라우팅 — llm-d의 EPP와 Gateway API Inference Extension.** P/D에서 "어느 요청을 어느 P와 D에 보낼지"는 모델 서버 밖의 스케줄러가 정합니다. Kubernetes 표준 **Gateway API Inference Extension**의 `InferencePool`(같은 모델을 서빙하는 파드 묶음)과 **Endpoint Picker(EPP)** 가 그 역할이고[^14], llm-d의 EPP는 각 파드의 **KV 캐시 사용률·프리픽스 캐시 위치·큐 깊이·활성 요청 수**를 상태로 받아 고릅니다[^16]. P/D에서는 `disagg-profile-handler`가 **D를 먼저 고르고 → D에 캐시된 양을 보고 P를 붙일지 결정 → P를 고르면 두 엔드포인트를 함께 반환**합니다[^3]. 프로파일별 기본 플러그인도 다릅니다 — Red Hat AI Inference 3.6 기준으로 P 프로파일은 `prefix-cache-affinity-filter` + `token-load-scorer`(캐시가 따뜻한 P로, 큐가 짧은 P로), D 프로파일은 `active-request-scorer`(진행 중 요청이 가장 적은 D로)입니다[^6].

**③ 플랫폼별 현재 상태 (2026년 12월~2027년 1월)**

| 스택 | 무엇을 해 주나 | 상태·주의점 |
|---|---|---|
| **llm-d v1.0** (2026-10-20) | vLLM·SGLang 위에서 프리픽스/KV 인식 라우팅, KV 오프로드, **P/D 분리**, wide EP. `DisaggregatedSet`이 P·D replica를 **한 논리 단위**로 배포·롤아웃 | Red Hat이 Red Hat AI의 분산 추론 스택으로 제공(OpenShift·관리형 K8s GA)[^7]. 설립 2025년 Red Hat·IBM·Google Cloud·CoreWeave·NVIDIA → CNCF[^7] |
| **Red Hat AI Inference 3.5** | Distributed Inference with llm-d | P/D 분리 **CKS 일반 GA, OpenShift·AKS는 Tech Preview**[^5]. 최적 비율·비대칭 TP(4×TP2 P + 2×TP4 D) 예시, `vllm:prompt_tokens_by_source_total`로 D가 외부 KV 전송으로 토큰을 받는지 확인[^4] |
| **Red Hat AI Inference 3.6** | InfiniBand + NVIDIA GPU에서 **P/D 분리 OpenShift GA**. 롤아웃 시 P·D가 같은 리비전끼리 묶이도록 `disaggregatedset-rollout-screener`(기본 미포함) | P·D 리비전이 어긋나면 NIXL 핸드셰이크 실패[^6] |
| **NVIDIA Dynamo** | 프론트엔드의 **prefill router**가 P를 고르고(라운드로빈 또는 KV 인식), `--disaggregation-mode prefill/decode` + NIXL로 KV 전송 | 파드 기본 설정은 UCX가 NVLink(CUDA IPC)를 못 써 RDMA/TCP로 떨어짐. TCP는 긴 프롬프트에서 KV 전송 타임아웃을 넘겨 요청 실패까지 감[^13] |
| **Mooncake / LMCache** | Mooncake: KVCache 중심 분리 아키텍처(프리필 클러스터·디코드 클러스터 + CPU/DRAM/SSD KV 풀), 레이어 단위 전송을 프리필에 겹침. Kimi 실서비스에서 요청 75% 더 처리[^12] | 프리필·디코드 모두에 chunk를 쓰되 "chunked but still disaggregated" — 두 아이디어는 배타적이지 않음[^12] |

**④ 언제 P/D를 쓰고, 언제 통짜로 두나** (Red Hat 문서 Table 8.1/8.2 + 실습 [1]·[3]·[4] 요약)[^4]

| P/D가 유리 | 통짜가 나음 |
|---|---|
| **30B 이상** 모델 — 프리필 계산과 디코드 대역폭의 차이가 커진다 | **30B 미만** 모델 — 프리필 계산이 작아 NIXL 전송 지연이 이득을 상쇄할 수 있다(실습 8B도 50ms SLO에선 청킹이 대등) |
| **긴 입력** — 요약·코드 리뷰·RAG(10:1 ISL:OSL 같은) | **짧은 입력 + 긴 출력** — 프리필은 시간의 일부일 뿐이라 전송 비용만 얹는다(실습 추론형: P util 1%, TTFT만 163ms vs 36ms) |
| **입력/출력 비율이 섞인 워크로드** — 통짜는 두 패턴을 동시에 최적화할 수 없다 | **RDMA 없는 환경** — NIXL이 TCP로 떨어지면 100G에서도 첫 간격 349.4ms, 10G면 SLO 19.2% |
| **높은 동시성 + 엄격한 지연 SLO** — 간섭이 사라져 TPOT·ITL이 평평해진다 | **저트래픽·개발 환경** — 두 풀의 운영 복잡도만 늘어난다 |

**⑤ 운영에서 볼 지표**

- **요청 지표**: TTFT p50/p95, **TPOT(토큰 평균)**, **최대 토큰 간격(첫 간격 포함)**, goodput(세 조건 AND). 실습처럼 **첫 간격을 따로** 재지 않으면 KV 전송 문제가 TTFT·평균 TPOT에 가려집니다.
- **풀 지표**: P·D 각각의 큐 대기 p95, 활성 요청 수, KV 사용률, **P 작업량 vs D 작업량**(비율 재산정의 근거).
- **KV 전송**: 초당 전송 바이트·시간, 실패율. D 파드에서 `vllm:prompt_tokens_by_source_total`(로컬 재계산 vs 외부 KV 전송)을 확인해 **전송이 실제로 일어나는지** 검증합니다[^4] — 이 지표가 로컬 쪽으로 쏠리면 분리가 조용히 깨진 것입니다.
- **비율 재산정**: 워크로드(입력/출력 길이 분포)나 프리픽스 적중률이 바뀌면 최적 비율이 옮겨갑니다(실험 [4]: 11:5 → 9:7). P·D를 따로 오토스케일하려면 각 풀의 큐 지표로 스케일하고, `DisaggregatedSet` 같은 **리비전 인식 롤아웃**으로 P·D를 같은 버전으로 묶습니다[^6][^7].

---

## 🎯 SA 면접 방어 포인트 4가지

### 1. "P/D 분리가 무엇이고 왜 씁니까? 청킹(chunked prefill)으로는 안 되나요?"

**"프리필은 계산, 디코드는 HBM 읽기라 요구 자원이 반대입니다. 같은 GPU에 두면 긴 프롬프트가 들어올 때마다 디코드가 멈추거나 느려지고, 청킹은 그 멈춤을 잘게 쪼갤 뿐 없애지 못합니다. 실습에서 8B·16 GPU·λ=18에서 청킹 없음은 최대 토큰 간격 p95가 1,998.7ms(SLO 4.6%), vLLM H100 기본 예산인 8,192 청크는 405.9ms(SLO 2.2%)였습니다. 청크를 1,024로 잘 고르면 97.0%까지 오르지만, 그 최적점은 모델·GPU가 바뀌면 다시 찾아야 하고 70B에서는 청크 1,024의 멈춤이 192.9ms로 8B의 2.6배가 됩니다. P/D로 나누면 TPOT p50/95가 26.0/47.9ms에서 14.1/17.9ms, 내부 ITL p95가 60.5ms에서 18.3ms로 떨어지고, TPOT SLO를 30ms로 조이면 통짜는 57.8%로 무너지는 반면 P/D는 91.6%로 평평합니다."**

- **숫자로**(실험 [1]·[3]): 통짜 1,024 → SLO 97.0%·goodput 15.00·TPOT 26.0/47.9·최대 간격 73.9ms. P/D 11P+5D → 91.6%·13.37·TPOT 14.1/17.9·최대 간격 104.7ms. TPOT 30ms 기준: 57.8% vs 91.6%.
- **연구로**: DistServe(OSDI'24) — prefill-decoding interference 제거, goodput 7.4배 또는 12.6배 빡빡한 SLO, chunked prefill은 full prefill보다 느려 TTFT SLO에 고전[^1]. Splitwise(ISCA'24) — prompt는 compute-intensive, token은 memory-bandwidth·capacity bound, 단계별로 다른 기계에 배치해 1.4배 처리량·20% 낮은 비용[^2]. llm-d — "10:1 ISL:OSL 같은 긴 문맥과 중대형 모델에서 이득 최대"[^3].
- **균형**: P/D는 GPU-초를 늘리지 않는다. 실험 [1] 50ms SLO에서 goodput은 통짜 1,024(15.00)와 P/D(13.37)가 대등하다. P/D의 값은 **지연 품질·SLO 헤드룸·독립 확장**이지 "공짜 용량"이 아니다.
- **한 줄**: *"청킹은 같은 GPU 안에서 스텝 예산을 나눠 쓰는 타협이고, P/D는 그 타협을 없애는 대신 KV를 옮깁니다. SLO가 빡빡하거나 모델이 크면 P/D, 아니면 잘 튜닝한 청킹이 먼저입니다."*

### 2. "KV 전송 비용은 얼마나 되고, 언제 분리하면 안 됩니까?"

**"KV 바이트는 `2×층×KV헤드×head_dim×2바이트×길이`입니다. GQA 기준 8B 128 KiB/토큰, 70B 320 KiB/토큰이라 32k 프롬프트면 8B 4.19GB, 70B 10.49GB입니다. 70B 32k를 옮기는 시간은 NVLink 450GB/s 25.3ms, PCIe Gen5 165.8ms, RDMA 400G 211.7ms, RDMA 100G 840.9ms, TCP 10G 8,390.6ms인데, 같은 32k를 P가 다시 프리필하면 4.01초입니다 — 10G TCP는 전송이 재계산보다 2배 느립니다. 실습에서 링크를 100G로 낮추면 TTFT·TPOT은 그대로인데 최대 간격만 349.4ms로 오르고(SLO 84.2%), 10G에서는 3,329.9ms(SLO 19.2%)였습니다. 그래서 P/D는 RDMA/InfiniBand·NVLink가 전제이고, 없으면 하지 않습니다. 전송량은 FP8 KV로 절반(70B 16k 106.9→54.4ms), 레이어 단위 스트리밍으로 프리필과 겹쳐 줄입니다."**

- **숫자로**(실험 [2]): 70B 32k 10.49GB — 25.3 / 165.8 / 211.7 / 840.9 / 8,390.6ms vs 재프리필 4.01s. 8B 16k 2.10GB — 400G 43.9ms, FP8 23.0ms. 405B 128k 66.06GB — 400G 1,323.2ms, TCP 10G 52.8초.
- **문서로**: llm-d — "P/D는 고성능(RDMA) 인터커넥트가 필요, 없으면 NIXL이 TCP로 떨어지는데 테스트·개발용으로만"[^3]. Red Hat — RDMA 불가 환경은 통짜가 낫다[^4]. Dynamo — 파드 기본 설정에서 UCX가 NVLink를 못 쓰면 RDMA/TCP로 떨어지고, TCP는 긴 프롬프트에서 KV 전송 타임아웃으로 요청이 실패할 수 있다[^13]. Mooncake — 레이어 단위 전송을 프리필 계산과 병렬로 겹침[^12], vLLM MooncakeConnector `layerwise`[^11].
- **주의**: KV는 첫 토큰이 나온 뒤에 도착한다 — 전송 지연은 **TTFT가 아니라 첫 간격(토큰1→2)** 으로 나타난다. 첫 간격을 따로 안 재면 "TTFT는 좋아졌는데 체감이 이상한" 상태를 못 잡는다.
- **한 줄**: *"P/D의 첫 질문은 '모델이 뭐냐'가 아니라 '노드 사이에 RDMA가 있느냐'입니다. 전송 시간이 재프리필보다 짧아야지, 아니면 그냥 다시 계산하는 게 낫습니다."*

### 3. "P:D 비율은 어떻게 정하고, 운영 중에 어떻게 유지합니까?"

**"프리필 작업량과 디코드 작업량의 비로 대략 정하고, 프리필이 버스트에 약하니 P에 여유를 더 줍니다. 실습에서 RAG 80%·λ=18이면 11P+5D(P util 73%·D 96%)가 최적(91.6%)이었고, 4P+12D는 TTFT p95 39,597ms, 13P+3D는 D 대기 9,569ms로 무너졌습니다. 워크로드가 바뀌면 답이 바뀝니다 — 채팅형은 5:11(P util 22%), 추론형(출력 4,000)은 P util 1%, RAG형도 프리픽스 캐시 적중 60%면 9:7로 옮겨갑니다. 운영에서는 각 풀의 큐 대기·KV 사용률로 따로 오토스케일하고, 워크로드 분포나 캐시 적중률이 바뀌면 비율을 재산정합니다."**

- **숫자로**(실험 [4]): 11P+5D 91.6%·13.37 (P 0.73/D 0.96) vs 12P+4D 85.8%·11.82 (D 대기 2,860ms → 최대 간격 2,947ms) vs 10P+6D 65.2%·9.33. 8:8 48.6%. 프리픽스 적중 60%: 11:5 → 9:7 (15.37).
- **산식**: 작업량 비 `W_P : W_D` ≈ `λ·(프리필 시간) : λ·(출력 토큰 수 × 토큰당 스텝 비용)`. 실습 RAG형은 약 0.48s : 0.29s ≈ 62:38인데, P 버스트 때문에 실제 최적은 11:5(69:31)로 P에 여유를 더 준다. D는 KV 메모리(출력 끝까지 KV 상주)가 동시성 상한이다.
- **운영**: P·D를 각각 replica로 두고 독립 스케일[^3]. 예: llm-d 8×TP1 P + 2×TP4 D[^3], Red Hat 4×TP2 P + 2×TP4 D[^4]. `DisaggregatedSet`으로 한 논리 단위 롤아웃(llm-d v1.0)[^7], 리비전 인식 라우팅(3.6 rollout-screener)[^6]. 실험 [4] 12P+4D의 교훈: **P를 늘리면 D의 대기가 첫 간격으로 터진다** — 두 풀의 큐를 함께 본다.
- **한 줄**: *"비율은 상수가 아니라 워크로드와 캐시 적중률의 함수입니다. 프리픽스 캐시가 P의 일감을 줄이면 P GPU를 D로 넘기고, D가 포화되면 토큰이 첫 간격에서 멈춥니다."*

### 4. "도입하면 어떤 리스크가 있고, 고객에게 어떻게 설명하시겠습니까?"

**"세 가지를 먼저 말합니다. 첫째, 인터커넥트입니다 — RDMA/InfiniBand·NVLink가 없으면 하지 않는다고 말합니다(10G TCP에서 SLO 19.2%). 둘째, 첫 간격입니다 — TTFT·평균 TPOT만 보면 KV 전송 문제가 가려집니다. 실습 E(100G)는 TTFT·TPOT이 D(400G)와 똑같은데 최대 간격만 349.4ms였습니다. 셋째, KV 실패를 프리필로 덮지 않습니다 — vLLM 기본 `kv_load_failure_policy=fail`을 유지하고 전송 실패율을 모니터링합니다. 그리고 지금 상태를 솔직히 구분합니다 — Red Hat AI Inference 3.5에서는 CKS는 GA지만 OpenShift·AKS는 Tech Preview, 3.6에서 InfiniBand 기반 P/D가 OpenShift GA가 됐습니다. P·D 두 풀의 롤아웃은 리비전을 묶어야 하고요."**

- **리스크 목록**: ① KV 전송 실패(`recompute`는 D의 tail latency를 늘림[^8]) ② 첫 간격 악화 ③ 비율 드리프트(워크로드 변화) ④ D의 KV 메모리 상한 ⑤ 리비전 불일치 핸드셰이크 실패[^6] ⑥ 운영 복잡도(두 풀·스케줄러 추가) ⑦ 멀티턴에서 P가 매 턴 재계산(→ `bidirectional_kv_transfer`)[^8].
- **상태 구분**: Red Hat AI Inference 3.5 — P/D GA for CKS, Tech Preview on OpenShift/AKS[^5]; 3.6 — InfiniBand·NVIDIA GPU에서 OpenShift GA[^6]; llm-d v1.0(2026-10-20) — `DisaggregatedSet` 논리 단위 롤아웃·라우터 HA[^7]. 고객 환경(클러스터 종류·네트워크)에 따라 GA/Tech Preview가 갈린다.
- **제안 구조**: ① 통짜 + 청킹으로 기준선 측정(TTFT·TPOT·최대 간격·goodput) ② RDMA 가용성 확인 ③ 워크로드 분포로 비율 계산 → PoV에서 통짜와 A/B ④ 첫 간격·전송 성공률·`vllm:prompt_tokens_by_source_total` 대시보드 ⑤ 워크로드의 30% 이상이 긴 입력·혼합 비율·빡빡한 SLO일 때 P/D로 이행.
- **한 줄**: *"P/D는 성능 기법이면서 운영 기법입니다. RDMA·비율·리비전 롤아웃이라는 세 전제를 먼저 확인하고, 기준선은 통짜+청킹으로 잡은 뒤 첫 간격과 전송 성공률을 함께 봅니다."*

### ✅ 프로덕션 체크리스트

- [ ] **기준선 먼저**: 통짜 + 청킹으로 TTFT·TPOT·**최대 토큰 간격(첫 간격 포함)**·goodput을 잰다. 청크 크기는 모델·GPU·워크로드별로 스윕한다(실습 [3]: 8B 1,024는 97.0%, 70B 1,024는 192.9ms 멈춤).
- [ ] **네트워크 확인**: P·D 노드 사이 RDMA(InfiniBand/RoCE) 또는 NVLink 도메인인가. TCP fallback이면 P/D를 포기하거나 전송을 먼저 최적화한다. NIXL/UCX 실제 전송 경로를 로그로 확인한다[^13].
- [ ] **KV 크기 산수**: 대상 모델의 KV 바이트/토큰 × p95 프롬프트 길이 × 2(FP8) ÷ 링크 대역폭 = 첫 간격 예상치. 재프리필 시간과 비교한다(실습 [2]: 70B 32k 400G 211.7ms vs 재프리필 4.01s).
- [ ] **SLO 정의**: TTFT · TPOT · **최대 토큰 간격** 세 조건의 AND. 첫 간격을 별도 지표로 둔다.
- [ ] **비율**: 워크로드별로 P:D를 정하고(실습 [4]: RAG형 11:5, 채팅형 5:11, 프리픽스 적중 시 9:7) P에 headroom을 둔다. P·D를 독립 오토스케일한다.
- [ ] **D의 KV 용량**: GPU당 상주 KV(40만 토큰 등)가 동시 세션 수를 정한다 — D를 늘리는 이유의 절반은 메모리다.
- [ ] **프리픽스 캐시와 함께**: P에서 프리픽스 캐싱을 켜고 적중률을 잰다. 적중률이 오르면 비율을 D 쪽으로 조정한다. 멀티턴은 `bidirectional_kv_transfer`를 검토한다[^8].
- [ ] **전송 겹치기**: `MooncakeConnector` layerwise[^11] 또는 NIXL 비동기 전송. 프리필과 전송이 겹치면 노출 지연이 줄어든다[^12].
- [ ] **실패 정책**: `kv_load_failure_policy=fail` 유지, 전송 실패율·재계산 비율을 모니터링. D의 `vllm:prompt_tokens_by_source_total`로 외부 KV 전송이 실제로 쓰이는지 확인한다[^4].
- [ ] **롤아웃**: P·D를 같은 리비전으로 묶는 리비전 인식 라우팅(`disaggregatedset-rollout-screener`, `DisaggregatedSet`)을 켠다[^6][^7]. GA/Tech Preview 상태를 고객 환경 기준으로 확인한다[^5][^6].
- [ ] **대시보드**: TTFT p50/p95, TPOT, 최대 간격 p95, goodput, P·D 큐 대기 p95, KV 전송 바이트·시간·실패율, P·D 각각의 util.

---

## ✅ 한 줄 정리
> 프리필은 계산이고 디코드는 HBM 읽기다 — 같은 GPU에 두면 긴 프롬프트 하나가 남의 답변을 2초 멈추게 한다(실습 A: 최대 간격 p95 1,998.7ms, SLO 4.6%). 청킹은 그 멈춤을 잘게 쪼개는 타협이고(8B 1,024면 97.0%, 하지만 70B 1,024는 192.9ms), **P/D 분리는 두 단계를 다른 GPU로 보내 간섭을 없애는 대신 KV라는 큰 짐을 옮긴다** — 70B 32k의 10.49GB를 RDMA 400G로 211.7ms에 옮겨 TPOT을 26.0/47.9ms에서 14.1/17.9ms로 낮추고, TPOT SLO 30ms에서 57.8% vs 91.6%의 차이를 만든다. 단 **10G TCP면 전송이 재계산보다 느리고(SLO 19.2%)**, 비율을 틀리면 통짜보다 못하며(TTFT 39,597ms), D의 KV 메모리가 곧 동시성이다. P/D는 "무조건"이 아니라 **RDMA·비율·긴 입력**이라는 세 조건을 확인한 뒤 고르는 설계다.

[^1]: Zhong et al., "DistServe: Disaggregating Prefill and Decoding for Goodput-optimized Large Language Model Serving" (arXiv 2401.09670; OSDI 2024) — prefill-decoding interference, goodput 최대 7.4배 또는 SLO 12.6배 빡빡하게(90% 이상 충족), ShareGPT에서 vLLM 대비 2.0~4.6배 요청률, chunked prefill은 full prefill보다 느려 TTFT SLO에 고전 — https://arxiv.org/abs/2401.09670
[^2]: Patel et al., "Splitwise: Efficient Generative LLM Inference Using Phase Splitting" (arXiv 2311.18677; ISCA 2024) — prompt phase는 compute-intensive, token generation phase는 memory bandwidth·capacity bound, 단계를 다른 기계로 나눠 1.4배 처리량·20% 낮은 비용(또는 같은 전력·비용으로 2.35배) — https://arxiv.org/abs/2311.18677
[^3]: llm-d, "Disaggregated Serving" (architecture docs) — prefill(FLOPs-bound)·decode(memory bandwidth-bound), 간섭 회피, RDMA 필수(없으면 NIXL TCP fallback은 테스트·개발용), 긴 문맥(10:1 ISL:OSL)·중대형 모델에서 이득 최대, 비대칭 병렬화, "8 TP=1 prefill pods and 2 TP=4 decode pods (16 GPUs) suit a 5k ISL | 250 OSL workload on gpt-oss-120b", EPP disagg-profile-handler decider — https://llm-d.ai/docs/architecture/disaggregation/pd-disaggregation
[^4]: Red Hat, "Red Hat AI Inference 3.5 — Distributed Inference with llm-d, Chapter 8. Workload characteristics for disaggregated inference" — 이득 워크로드(30B 이상·긴 입력·혼합 비율·높은 동시성+엄격한 SLO)와 통짜가 나은 워크로드(30B 미만·짧은 입력/긴 출력·RDMA 없음·저트래픽), 4×TP2 P + 2×TP4 D 예시, `vllm:prompt_tokens_by_source_total` — https://docs.redhat.com/en/documentation/red_hat_ai_inference/3.5/html/distributed_inference_with_llm-d/llmd-workload-suitability-for-disaggregation_distributed-inference-with-llmd
[^5]: Red Hat, "Red Hat AI Inference 3.5 — Distributed Inference with llm-d, Chapter 3. Inference scheduling and caching capabilities" — prefix-cache aware routing, KV cache 관리, P/D 분리(compute-intensive prefill·latency-sensitive decode), "Prefill-decode disaggregated serving is generally available (GA) for CKS deployments ... on OpenShift Container Platform and AKS is a Technology Preview feature only" — https://docs.redhat.com/en/documentation/red_hat_ai_inference/3.5/html/distributed_inference_with_llm-d/llmd-features-of-llmd_distributed-inference-with-llmd
[^6]: Red Hat, "Red Hat AI Inference 3.6 — Distributed Inference with llm-d: What's new" — InfiniBand·NVIDIA GPU에서 P/D 분리 OpenShift GA, 리비전 인식 롤아웃(`disaggregatedset-rollout-screener`, 기본 미포함), 기본 EPP 플러그인(P: `prefix-cache-affinity-filter`+`token-load-scorer`, D: `active-request-scorer`) — https://docs.redhat.com/en/documentation/red_hat_ai_inference/3.6/whats_new-llm_d_new_features_and_enhancements_1
[^7]: llm-d maintainers, "llm-d v1.0: State-of-the-art inference, ready for Day 2" (2026-10-20) — `DisaggregatedSet`이 prefill·decode replica를 한 논리 단위로 관리, 라우터 HA, Red Hat이 Red Hat AI의 분산 추론 스택으로 OpenShift 등에 GA 제공; Red Hat press release(2026-10-20) — Red Hat·IBM·Google Cloud·CoreWeave·NVIDIA가 2025년 설립, CNCF 거버넌스, P/D 분리·프리픽스/KV 인식 라우팅·KV 오프로드·wide EP — https://llm-d.ai/blog/llm-d-v1.0-state-of-the-art-inference-ready-for-day-2 ; https://www.redhat.com/en/about/press-releases/llm-d-1-advances-open-cost-efficient-ai-inference-production-scale
[^8]: vLLM, "NixlConnector Usage Guide" (2026-12-10) — `NixlConnector`(= `NixlPullConnector`), `kv_role` `kv_producer`/`kv_consumer`(`kv_both` deprecated), `VLLM_NIXL_SIDE_CHANNEL_PORT` 기본 5600, `kv_load_failure_policy` `fail`(기본)/`recompute`("decode instances ... recompute ... increases tail latency for other ongoing decode requests"), `kv_lease_duration` 기본 30초, 양방향 KV 전송(multi-turn, `bidirectional_kv_xfer`) — https://docs.vllm.ai/en/latest/features/nixl_connector_usage/
[^9]: vLLM, "SchedulerConfig / Engine Arguments" — `enable_chunked_prefill`, `max_num_batched_tokens`("Maximum number of tokens that can be processed in a single iteration"), `long_prefill_token_threshold`(chunked prefill에서 긴 프롬프트의 스텝당 상한, 기본 0=비활성) — https://docs.vllm.ai/en/stable/api/vllm/config/scheduler/ ; https://docs.vllm.ai/en/stable/configuration/engine_args/
[^10]: vLLM 0.33 소스(`vllm/engine/arg_utils.py`)의 API 서버 기본 `max_num_batched_tokens` — H100/H200급(70GiB 이상, A100 제외) 8,192·B200/B300급 16,384·그 외 2,048. 이를 코드에서 추적해 정리한 글: "Tuning vLLM: throughput and latency knobs, their real defaults" (2026-10-22) — https://explainvllm.projects.thomaspaul.dev/concepts/tuning.html ; 실측 예: "vLLM --max-num-batched-tokens explained, measured" (2026-12-17, RTX 4090에서 16,384 예산 시 다른 8명 최대 멈춤 1,499ms vs 기본 2,048에서 300ms) — https://www.systemdesign.academy/vllm/flags/max-num-batched-tokens
[^11]: vLLM, "MooncakeConnector Usage Guide" (2026-12-29) — `transfer_mode: "request"`(기본, 프리필 종료 후 전송) vs `"layerwise"`(레이어·청크가 준비되는 대로 전송) — https://docs.vllm.ai/en/latest/features/mooncake_connector_usage/
[^12]: Qin et al., "Mooncake: A KVCache-centric Disaggregated Architecture for LLM Serving" (arXiv 2407.00079; FAST'25) — prefill·decode 클러스터 분리 + CPU/DRAM/SSD KV 풀, prefill 노드는 청크 단위("chunked but still disaggregated")이며 KV 레이어 전송을 프리필 계산과 병렬로 겹침(§5.2), 실서비스 Kimi 75% 더 많은 요청, 실측에서 vLLM은 TBT 0.1s SLO 57% vs Mooncake ~100%, 시뮬레이션 최대 525% 처리량 — https://arxiv.org/abs/2407.00079
[^13]: NVIDIA, "Disaggregation — NVIDIA Dynamo Documentation" — 프론트엔드 prefill router(라운드로빈 또는 KV 인식), vLLM `--disaggregation-mode prefill/decode` + `NixlConnector`, "UCX moves the cache GPU-to-GPU over NVLink with CUDA IPC only when ... same PID namespace ... HGX systems do not have [IMEX] ... otherwise RDMA ... and TCP otherwise", "TCP is slow enough that transfers of long prompts can exceed the engine's KV transfer timeout, and requests fail" — https://docs.nvidia.com/dynamo/knowledge-base/modular-components/backends/disaggregation ; https://docs.nvidia.com/dynamo/kubernetes/disaggregated-serving
[^14]: Kubernetes SIG Network, "Gateway API Inference Extension" — `InferencePool`(같은 모델·구성의 파드 묶음)과 Endpoint Picker(EPP, Envoy ext-proc로 라우팅 결정), 프리픽스 캐시 인식 스케줄링 제안(Implemented) — https://gateway-api-inference-extension.sigs.k8s.io/ ; https://github.com/kubernetes-sigs/gateway-api-inference-extension/blob/main/site-src/api-types/inferencepool.md
[^15]: NVIDIA, "NVIDIA H100 Tensor Core GPU" Datasheet — H100 SXM: HBM3 80GB·3.35TB/s, NVLink 900GB/s(양방향, GPU당), PCIe Gen5 128GB/s(양방향) — https://www.nvidia.com/en-us/data-center/h100/ ; 사양표 PDF: https://www.cisco.com/c/dam/en/us/products/collateral/servers-unified-computing/ucs-c-series-rack-servers/nvidia-h100-80-gpu.pdf
[^16]: llm-d, "Endpoint Picker (EPP)" — 라우팅 결정 시 KV-cache utilization·prefix cache locality·request queue depth·active request counts를 상태로 사용, 프리픽스 캐시 트리 유지, consultant sidecar(kv-indexer·tokenizer) — https://llm-d.ai/docs/dev/architecture/router/epp
