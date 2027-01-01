---
title: "[AI SA 실전 23] LLM 양자화(Quantization) — 모델을 4분의 1로 줄이면 무엇을 잃고 무엇을 아끼나: FP8·INT8·AWQ·GPTQ·KV 캐시"
date: 2027-01-02 08:00:00 +0900
categories: [Project, AI SA 실전]
tags: [Quantization, FP8, INT8, INT4, AWQ, GPTQ, KVcache, vLLM, H100, FinOps, SolutionArchitect, AI]
image:
  path: /assets/img/posts/2027-01-02-ai-sa-23-quantization-tradeoff.png
  alt: 짙은 남색 배경 위에서 호박색의 커다란 FP16 결정 블록 더미가 청록색 압축 아치를 지나 4분의 1 크기의 광택 나는 보라색 INT4 큐브로 바뀌고, 그 사이 빨간 스파이크 모양 이상치 결정 몇 개를 금색 보호 틀과 돋보기가 따로 감싸며 옆에 작은 정밀 저울이 놓인 3D 아이소메트릭 일러스트
---

*"H100 8장으로 70B 모델을 서비스하고 있습니다. FP8로 바꾸면 GPU를 절반으로 줄일 수 있다고 들었는데, 품질이 얼마나 떨어집니까? 안 떨어진다면 왜 아직 다들 FP16으로 돌리나요?"*

레드햇 SA가 고객 앞에서 가장 자주 받는 질문입니다. 답은 한 문장으로 끝나지 않습니다. **FP8은 정확도만 보면 거의 공짜에 가깝지만, 70B FP8 가중치는 70.6GB라 H100 80GB 한 장(활용 가능 72GB)에 "들어가기는" 하면서도 KV 캐시 자리가 1.4GB(4,272토큰)밖에 남지 않아 실전에서는 2장으로 돌려야 합니다.** 반대로 INT4는 37.5GB라 한 장에 KV 34.5GB가 남지만, 그 대가로 W4A16(가중치만 4비트, 연산은 FP16)이라 계산 속도는 1비트도 빨라지지 않습니다.

[06편 vLLM 서빙 최적화](/posts/ai-sa-06-vllm-serving-optimization/)가 배치·PagedAttention으로 같은 GPU를 더 알차게 쓴 이야기, [13편 멀티 LoRA](/posts/ai-sa-13-multi-lora-serving/)가 어댑터로 GPU 한 장을 나눠 쓰는 이야기, [22편 P/D 분리](/posts/ai-sa-22-pd-disaggregation/)가 프리필·디코드를 다른 GPU로 보내는 이야기였다면 — 오늘은 그 모든 것의 **바닥에 깔린 질문**입니다. "모델 자체를 작게 만들면(양자화) 용량·속도·비용이 얼마나 줄고, 품질은 얼마나 잃는가." 2026년 말 기준 vLLM·Red Hat AI Inference는 `fp8`, `awq`, `gptq`, `gptq_marlin`, `awq_marlin`, `nvfp4`, `compressed-tensors`, `modelopt` 등 20가지가 넘는 양자화 방식을 받아 주고, `--kv-cache-dtype fp8`로 KV 캐시까지 반으로 줄일 수 있습니다. 선택지가 많은 만큼 **틀리게 고르는 방법도 많습니다.**

핵심을 먼저 말하면 이렇습니다. 첫째, **정밀도 손실은 "비트 수"보다 "스케일을 얼마나 잘게 나누는가"와 "활성 이상치를 어떻게 다루는가"가 좌우합니다.** 실습 스윕에서 같은 INT8인데 per-tensor는 출력 오차 **1.72%**(top-1 일치 99.2%), per-channel은 **0.68%**였고, INT4 group-64는 **11.22%**(top-1 89.6%)까지 벌어졌는데 활성 이상치 채널을 보호하는 AWQ식 스케일링 하나로 **5.28%**(top-1 94.5%)로 줄었습니다. 둘째, **종이 위의 4배와 실제 GPU 청구서의 4배는 다릅니다.** 70B·4k 컨텍스트·H100($3/GPU·h)에서 배치 1일 때는 FP16(TP=4) $40.45 vs INT4(TP=1) $10.63로 **3.8배** 차이가 나지만, 배치 16이면 2.9배, 배치 32는 INT4 한 장에 동시 세션이 26개라 더 못 들어가고(절감 3.3배, KV까지 FP8이면 $0.49), **배치를 키우면 KV 읽기와 FP16 계산이 병목이 되어 이득이 줄어듭니다**(실험 [3]). 셋째, **용량 산수는 가중치에서 끝나지 않고 KV 캐시에서 결정됩니다.** 70B FP16은 H100 2장에 들어가지만 남는 자리가 2.8GB(8,545토큰)뿐이고, 405B는 FP16 12장·FP8 6장·INT4 3장입니다(실험 [2]).

![짙은 남색 배경 위에서 호박색의 커다란 FP16 결정 블록 더미가 청록색 압축 아치를 지나 4분의 1 크기의 광택 나는 보라색 INT4 큐브로 바뀌고, 그 사이 빨간 스파이크 모양 이상치 결정 몇 개를 금색 보호 틀과 돋보기가 따로 감싸며 옆에 작은 정밀 저울이 놓인 3D 아이소메트릭 일러스트](/assets/img/posts/2027-01-02-ai-sa-23-quantization-tradeoff.png)
_왼쪽 = FP16 가중치(16비트 결정 블록) · 가운데 = 압축 아치(양자화) · 오른쪽 = INT4 큐브(4분의 1 크기) · 빨간 스파이크 = 활성 이상치 채널, 금색 틀 = AWQ식 보호 스케일링 · 정밀 저울 = 정확도와 비용의 맞바꿈_

> **이 글에서 하는 일**: 외부 API·GPU 없이 파이썬 3 표준 라이브러리만으로 **12초 안에** 도는 양자화 랩(실험 3개)을 직접 실행하고, 2026년 12월 기준 vLLM·Red Hat AI Inference 문서와 GPTQ·AWQ·LLM.int8()·FP8 논문에 대조합니다.
>
> - **실험 [1] 레이어 오차** (64×256 선형 레이어 · 보정 512건 · 평가 512건 · 입력 5채널이 25배 큰 활성 이상치): FP8 E4M3 원소별 **2.76%** · INT8 per-tensor **1.72%** · INT8 per-channel **0.68%** · INT4 group-64 RTN **11.22%**(top-1 89.6%) · INT4 AWQ 스케일(α=0.3) **5.28%**(top-1 94.5%) · INT4 GPTQ(H 보상) 보정 오차 11.33→**10.20%**지만 새 입력에서는 **11.33%** · INT8 group-64 GPTQ **0.63%**.
> - **실험 [2] 용량** (H100 80GB의 90%=72GB 사용 가정): 8B FP16 16.1GB → 1장 · 70B FP16 **141.2GB → 2장, 남는 자리 2.8GB(8,545토큰)** · 70B FP8 **70.6GB → 1장이지만 남는 자리 1.4GB(4,272토큰)** · 70B INT4 g128 **37.5GB → 1장, 남는 자리 34.5GB(105,267토큰)** · 405B FP16 **810GB → 12장** vs FP8 6장 vs INT4 3장. 70B 32k 세션은 INT4+KV FP8(1장) **6.4개**, FP16(2장) 0.3개.
> - **실험 [3] 처리량·비용** (70B · 4k 컨텍스트 · H100 $3/GPU·h): 배치 1에서 FP16 TP=4 **$40.45** vs FP8 TP=2 **$20.39** vs INT4 TP=1 **$10.63**(3.8배) · 배치 16 **$2.83 vs $1.58 vs $0.97 vs $0.81** · 배치 32 A $1.58 · B $0.95 · INT4+KV FP8 $0.49(3.3배) · 배치 64 A $0.95(4장) vs INT4 1장은 메모리 121.8GB로 아예 못 올림. 4k 동시 세션 한도: FP16 TP4 **112** · FP8 TP2 **56** · INT4 TP1 **26** · INT4+KV FP8 **52**.
> - vLLM 플래그(`--quantization`, `--kv-cache-dtype`, `--dtype`), H100 세대별 포맷 선택표, SA 면접 방어 포인트 4가지.

---

## 🍳 일상 비유: "사진을 JPEG로 저장한다 — 얼굴은 남기고 배경은 버린다"

휴대폰 사진 한 장(FP16)은 12MB입니다. 4K 모니터에서 보고, 얼굴을 확대해도 피부 결이 보입니다. 이걸 **JPEG(INT4 양자화)**로 저장하면 1MB가 됩니다 — 4분의 1도 아니고 12분의 1입니다. 어떻게 가능할까요? 세 가지를 바꾼 겁니다.

### 1. 자릿수를 줄인다 — "비트 수"

FP16은 부호 1 + 지수 5 + 가수 10비트로 **가수 10비트**의 정밀도를 가집니다. INT8은 정수 8비트, INT4는 정수 4비트(부호 포함 −8~7, 대칭이면 −7~7)입니다. 4비트면 "표현할 수 있는 값이 고작 15개"라는 뜻입니다.

### 2. 눈금자의 간격을 어디마다 새로 그리는가 — "스케일(양자화 단위)"

4비트로 −7~7만 표현되니, 실제 가중치 0.0132를 그대로 담을 수 없습니다. **눈금자 간격(scale)을 정하고, 가중치를 눈금에 맞춰 반올림**합니다: `q = round(w / s) × s`, `s = max|w| / 7`[^1].

문제는 눈금자 간격을 **한 장 전체에 하나**만 그리느냐(per-tensor), **줄마다 하나**(per-channel), **64칸마다 하나**(per-group)냐입니다.

- **per-tensor**: 사진 전체에 자 하나. 가장 밝은 하이라이트가 노출을 결정하면, **나머지 어두운 부분은 뭉개집니다.** 실습에서 가장 큰 가중치 행 때문에 INT8 per-tensor 오차가 **1.72%**까지 나왔습니다.
- **per-channel**: 출력 뉴런(행) 하나마다 자 하나. 같은 INT8이라도 오차가 **1.72% → 0.68%**로 줄었습니다.
- **per-group(그룹 64)**: 행을 64칸씩 잘라 그 안에서만 자를 새로 그립니다. INT4인데도 오차가 11%대로 버팁니다. 대신 그룹마다 스케일(FP16 2바이트)을 같이 저장하므로 비트는 4.0 → **4.3비트**로 늘어납니다.

### 3. 무엇이 중요한지 먼저 본다 — "얼굴(이상치)은 고화질로 남긴다"

JPEG 압축도 배경 하늘은 뭉개도 얼굴은 덜 뭉개게 합니다. LLM에도 **얼굴**이 있습니다. LLM.int8() 논문은 67억 파라미터를 넘어가면 **전체 특징 차원의 0.1%에 불과한 채널이 다른 차원보다 최대 20배 큰 값**을 갖는 이상치(outlier)가 모든 레이어에 나타난다고 보고했습니다 — 이 채널들을 0으로 지우면 perplexity가 600~1000% 나빠집니다[^3]. 그런 채널에 곱해지는 가중치가 4비트로 뭉개지면, 그 가중치가 예민하게 받쳐 주던 활성값이 통째로 틀어집니다.

AWQ는 이 관찰에서 출발합니다 — **"가중치 중 활성값이 큰 채널에 붙은 상위 1%만 잘 지켜도 양자화 오차가 크게 줄어든다"**는 것[^2]. 가중치를 4비트로 바꾸기 전에, 활성값이 큰 채널의 가중치를 **s배 키워 주고**(추론 때 활성값을 s로 나누면 정확히 같아집니다) 그 채널이 양자화 격자에서 더 촘촘한 상대적 입자를 갖게 합니다. 실습에서 α를 0~1로 스윕해보면(보정 샘플로 고름), α=0.0(스케일링 없음) 11.33% → **α=0.3에서 5.41%** → α=1.0에서 20.59%로, **스케일을 너무 키우면 반대쪽(작은 가중치)이 먼저 망가집니다.**

### 4. 반올림한 다음 오차를 옆 칸에 넘긴다 — "GPTQ"

GPTQ는 가중치를 한 열씩 반올림하면서, **그 열에서 생긴 오차를 남은 열들을 조금씩 흔들어 상쇄**합니다. 어느 열이 출력에 얼마나 영향을 주는지(활성값의 헤시안 H = XᵀX)를 보정 데이터로 계산하고, 그 역행렬로 "오차가 아직 덜 중요한 열로 흘러가게" 합니다[^1]. 실습에서 GPTQ는 **보정 오차를 11.33% → 10.20%로 줄였지만 새 입력에서는 11.33%로 RTN(11.22%)과 같았습니다** — 보정 512건만으로 계산한 헤시안에 보상이 과하게 맞춰진 탓입니다. (보정 데이터의 품질이 알고리즘만큼 중요하다는 얘기라, 아래 면접 방어 포인트에서 다시 다룹니다.)

### 5. 그리고 반드시 따로 나오는 것 — "KV 캐시는 가중치가 아니다"

아무리 가중치를 INT4로 줄여도, **대화 중에 커지는 KV 캐시는 FP16 그대로**입니다. 70B 기준 KV는 토큰당 **320KiB**(2 × 80층 × 8 KV헤드 × 128 × 2바이트). 128k 컨텍스트 하나면 **41.9GB**입니다. 그래서 양자화는 가중치, KV, 연산 세 손잡이를 **따로** 돌려야 합니다.

---

## 🧱 3분 핵심 개념 4가지

### ① 양자화의 이득은 세 곳에서 나온다 — 용량 · 대역폭 · 연산

| 무엇이 줄어드나 | 어떻게 줄어드나 | 실제 이득 |
|---|---|---|
| **용량(GB)** | 가중치 바이트/파라미터: FP16 2.0 → FP8/INT8 1.0 → INT4 g128 0.53 | GPU 장수 ↓ — 70B FP16 141GB(2장) → INT4 37.5GB(1장), **KV 자리가 34.5GB** |
| **디코드 대역폭** | 디코드 한 스텝은 가중치 + KV를 HBM에서 읽는 시간: `(가중치 + KV) ÷ 3.35TB/s` | 작은 배치에서 토큰 간격 ↓ — 70B INT4 1장이 FP16 4장과 같은 토큰당 지연 |
| **연산(FLOPs)** | **FP8(W8A8)·INT8(W8A8)만** Tensor Core 포맷이 바뀌어 H100 기준 dense 989 → 1,979 TFLOPS(FP8)[^6] | 큰 배치에서만 — W4A16(INT4)은 역양자화 후 **FP16으로 계산**하므로 연산 이득 0 |

> **가장 헷갈리는 지점**: "INT4면 4배 빠르죠?" — 아닙니다. W4A16은 **읽는 양**이 4배 줄 뿐 계산은 FP16 그대로입니다. 그래서 **디코드가 메모리 대역폭에 묶인 작은 배치**에서만 속도가 오릅니다. 배치가 커져 계산이 병목이 되면(또는 KV가 가중치보다 커지면) 이득이 사라집니다. 실험 [3]이 이 그림을 그대로 보여줍니다.

### ② 비트보다 무서운 것은 "한 눈금자"와 "이상치" — 실험 [1] 결과

같은 가중치 행렬(W 64×256, 출력 행마다 스케일이 수 배씩 다름, 입력 5채널이 25배 큰 이상치)에 양자화 방식을 바꿔가며 출력 상대오차 `||Wx − W_fp16 x|| / ||W_fp16 x||`를 쟀습니다(평가 512건, 시드 고정).

| 방식 | 비트/파라미터 | 보정오차 | **출력 상대오차** | SQNR | top-1 일치 |
|---|---:|---:|---:|---:|---:|
| FP16 (기준) | 2.00 | 0.00% | **0.00%** | ∞ | 100.0% |
| FP8 E4M3 · 원소별(스케일 없음) | 1.00 | 2.81% | **2.76%** | 31.19dB | 97.9% |
| INT8 · per-tensor RTN | 1.00 | 1.74% | **1.72%** | 35.30dB | 99.2% |
| INT8 · per-channel RTN | 1.00 | 0.69% | **0.68%** | 43.36dB | 99.2% |
| INT4 · group64 RTN | 0.53 | 11.33% | **11.22%** | 19.00dB | 89.6% |
| INT4 · AWQ 스케일(α=0.3) | 0.53 | 5.41% | **5.28%** | 25.55dB | 94.5% |
| INT4 · GPTQ(그룹64, H 보상) | 0.53 | **10.20%** | **11.33%** | 18.92dB | 89.3% |
| INT8 · group64 GPTQ | 1.00 | 0.58% | **0.63%** | 43.95dB | 99.6% |

- **FP8 E4M3은 스케일을 하나도 안 줬는데 2.76%**입니다. 부동소수점은 지수 4비트로 값마다 표현 범위가 달라서, 이상치 채널에 곱해진 가중치를 따로 보호해 줄 필요가 덜합니다 — 대신 가수 3비트(약 6% 간격)라는 거친 입자를 가집니다[^5]. INT8 per-channel(0.68%)보다는 나쁘지만 per-tensor INT8(1.72%)보다는 조금 나쁜 정도입니다.
- **같은 8비트에서도 스케일 단위 하나가 2.5배를 만듭니다**: per-tensor 1.72% → per-channel 0.68%. 실무에서 "INT8로 하면 됩니다"라는 말은 거의 항상 이 구분을 빠뜨린 말입니다.
- **INT4는 그룹 64 RTN이 11.22%·top-1 89.6%까지 떨어지지만, 활성 인지 스케일 하나(α=0.3)로 5.28%·top-1 94.5%가 됩니다.** 같은 0.53비트/파라미터가 아니라, 같은 비트로 **무엇을 지켜 주느냐**의 차이입니다.
- **GPTQ는 이 장난감에서 이득이 없었습니다.** 보정 512건의 헤시안은 256차원 행렬을 겨우 2배로 덮는(512×256) 추정이라, GPTQ가 오차를 밀어 넣은 "보정 데이터에서 드문 방향"이 새 입력에서는 다시 크게 나왔습니다. 실제 GPTQ 논문은 C4에서 뽑은 **128개×2,048토큰(26만 토큰)**을 보정에 씁니다[^1]. 반대로 같은 조건의 INT8 그룹 64에서는 GPTQ가 0.63%로, per-channel INT8(0.68%)보다도 조금 낮았습니다.
- **참고로 실제 논문에서도 "INT4 group-128에서는 RTN이 생각만큼 나쁘지 않다"**는 말이 나옵니다. AWQ 논문의 Llama-2 7B WikiText-2 perplexity(낮을수록 좋음)는 FP16 5.47 · INT4 g128 RTN 5.73 · GPTQ 5.69 · AWQ 5.60로, **4비트·그룹 128에서는 차이가 0.13 안쪽**입니다. 반면 INT3 g128에서는 RTN 6.66 · GPTQ 6.43 · AWQ 6.24로 차이가 벌어지고, GPTQ 논문의 OPT-175B에서도 4비트 RTN은 10.54(FP16 8.34, GPTQ 8.37)까지 벌어지지만 3비트 RTN은 7.3×10³으로 붕괴합니다[^1][^2]. **"비트를 낮춰 갈수록 방법이 중요해진다"**고 읽으면 됩니다.

### ③ 용량 산수: GPU 장수는 가중치가 정하고, 실전 가능성은 KV가 정한다

H100 80GB의 90%인 72GB를 쓴다고 봤을 때(실험 [2]), 모델 크기별로 필요한 장수와 **남는 자리**는 이렇습니다.

| 모델 | 형식 | 가중치 | H100 80GB 장수 | L40S 48GB 장수 | H100 남는 자리 | 남는 자리로 수용 가능한 KV 토큰 |
|---|---|---:|---:|---:|---:|---:|
| 8B | FP16 | 16.1GB | 1 | 1 | 55.9GB | 426,788 |
| 8B | FP8/INT8 | 8.0GB | 1 | 1 | 64.0GB | 488,052 |
| 8B | INT4 g128 | 4.3GB | 1 | 1 | 67.7GB | 516,770 |
| 70B | **FP16** | 141.2GB | **2** | 4 | **2.8GB** | **8,545** |
| 70B | **FP8** | 70.6GB | **1** | 2 | **1.4GB** | **4,272** |
| 70B | INT8 | 70.6GB | 1 | 2 | 1.4GB | 4,272 |
| 70B | **INT4 g128** | 37.5GB | **1** | 1 | **34.5GB** | **105,267** |
| 405B | FP16 | 810.0GB | **12** | 19 | 54.0GB | 104,632 |
| 405B | FP8/INT8 | 405.0GB | **6** | 10 | 27.0GB | 52,316 |
| 405B | INT4 g128 | 215.2GB | **3** | 5 | 0.8GB | 1,635 |

KV 바이트/토큰 = `2(K,V) × 층 × KV헤드 × head_dim × 2B`: 8B **128KiB** · 70B **320KiB** · 405B **504KiB**.

- **70B FP8의 함정**: "70.6GB < 72GB이니 한 장"이라는 산수가 맞아떨어지지만, 남는 1.4GB로는 **KV 4,272토큰**이 전부입니다. 32k 컨텍스트 대화 하나도 못 받습니다(0.1개). 그래서 실전 70B FP8은 **TP=2**로 73.4GB가 남아 32k 세션 6.8개가 됩니다.
- **70B FP16도 2장에 물리적으로는 들어갑니다** — 하지만 남는 자리가 2.8GB(32k 세션 0.3개). 프로덕션에서 70B FP16을 4장(TP=4)에 띄우는 팀이 많은 이유가 이 표에 있습니다.
- **INT4의 진짜 상은 "1장에 70B"가 아니라 "1장에 70B + 32k 세션 3.2개"**입니다. 여기에 `--kv-cache-dtype fp8`을 더하면 KV가 토큰당 320→160KiB로 줄어 **6.4개**로 두 배가 됩니다.
- **405B는 8-GPU 노드 한 대에 들어가느냐**가 견적을 가릅니다: FP16 12장(2노드) → FP8 6장(1노드) → INT4 3장. 다만 INT4 3장은 남는 자리가 0.8GB뿐이라 실전에서는 4장(P/D 분리 [22편](/posts/ai-sa-22-pd-disaggregation/)의 프리필·디코드 배치, 또는 TP=4)으로 잡게 됩니다.

### ④ 처리량·비용: 가중치를 줄여도 KV와 계산이 남는다 — 실험 [3]

70B · 4k 컨텍스트 · H100 80GB · $3.00/GPU·h · HBM 3.35TB/s · BF16 dense 989TFLOPS(MFU 40%) · FP8 dense 1,979TFLOPS(MFU 35%)[^6] · 스텝 오버헤드 1.5ms로 모델링했습니다. 디코드 한 스텝은 `max(가중치 읽기 + KV 읽기, 2×P×B ÷ (TP×유효 FLOPS)) + 1.5ms`입니다.

**A. FP16 · TP=4** (가중치 141.2GB, KV FP16)

| 배치 B | 메모리(GB) | 탑재 | 메모리 ms | 계산 ms | 스텝 ms | tok/s (전체) | 병목 | $/1M 출력 토큰 |
|---:|---:|:---:|---:|---:|---:|---:|:---:|---:|
| 1 | 37.1 | OK | 10.64 | 0.09 | 12.14 | 82 | 메모리 | **$40.45** |
| 4 | 38.1 | OK | 10.93 | 0.36 | 12.43 | 322 | 메모리 | $10.36 |
| 16 | 42.0 | OK | 12.10 | 1.43 | 13.60 | 1,176 | 메모리 | $2.83 |
| 32 | 47.3 | OK | 13.67 | 2.86 | 15.17 | 2,110 | 메모리 | $1.58 |
| 64 | 57.8 | OK | 16.80 | 5.71 | 18.30 | 3,498 | 메모리 | **$0.95** |
| 128 | 78.7 | ✗ | 23.06 | 11.42 | 24.56 | — | — | — |

**B. FP8 W8A8 · TP=2** (가중치 70.6GB, KV FP16)

| 배치 B | 메모리(GB) | 탑재 | 메모리 ms | 계산 ms | 스텝 ms | tok/s | 병목 | $/1M 출력 토큰 |
|---:|---:|:---:|---:|---:|---:|---:|:---:|---:|
| 1 | 37.5 | OK | 10.73 | 0.10 | 12.23 | 82 | 메모리 | **$20.39** |
| 4 | 39.4 | OK | 11.32 | 0.41 | 12.82 | 312 | 메모리 | $5.34 |
| 16 | 47.3 | OK | 13.67 | 1.63 | 15.17 | 1,055 | 메모리 | $1.58 |
| 32 | 57.8 | OK | 16.80 | 3.26 | 18.30 | 1,749 | 메모리 | **$0.95** |
| 64 | 78.7 | ✗ | — | — | — | — | — | — |

**C. INT4 W4A16 · TP=1** (가중치 36.4GB, KV FP16)

| 배치 B | 메모리(GB) | 탑재 | 메모리 ms | 계산 ms | 스텝 ms | tok/s | 병목 | $/1M 출력 토큰 |
|---:|---:|:---:|---:|---:|---:|---:|:---:|---:|
| 1 | 39.2 | OK | 11.26 | 0.36 | 12.76 | 78 | 메모리 | **$10.63** |
| 4 | 43.1 | OK | 12.43 | 1.43 | 13.93 | 287 | 메모리 | $2.90 |
| 16 | 58.9 | OK | 17.13 | 5.71 | 18.63 | 859 | 메모리 | **$0.97** |
| 32 | 79.8 | ✗ | — | — | — | — | — | — |

**D. INT4 + KV FP8 · TP=1** (가중치 36.4GB, KV FP8)

| 배치 B | 메모리(GB) | 탑재 | 메모리 ms | 계산 ms | 스텝 ms | tok/s | 병목 | $/1M 출력 토큰 |
|---:|---:|:---:|---:|---:|---:|---:|:---:|---:|
| 1 | 38.6 | OK | 11.06 | 0.36 | 12.56 | 80 | 메모리 | **$10.47** |
| 4 | 40.5 | OK | 11.65 | 1.43 | 13.15 | 304 | 메모리 | $2.74 |
| 16 | 48.4 | OK | 14.00 | 5.71 | 15.50 | 1,032 | 메모리 | $0.81 |
| 32 | 58.9 | OK | 17.13 | 11.42 | 18.63 | 1,718 | 메모리 | **$0.49** |

**배치별 $/1M 출력 토큰 — A(FP16 TP=4) 기준 절감 배율** (탑재 OK인 칸만)

| B | A FP16 (4장) | B FP8 (2장) | C INT4 (1장) | D INT4+KV FP8 (1장) | A 대비 절감 |
|---:|---:|---:|---:|---:|---|
| 1 | $40.45 | $20.39 | $10.63 | $10.47 | B 2.0× · C 3.8× · D 3.9× |
| 4 | $10.36 | $5.34 | $2.90 | $2.74 | B 1.9× · C 3.6× · D 3.8× |
| 16 | $2.83 | $1.58 | $0.97 | $0.81 | B 1.8× · C 2.9× · D 3.5× |
| 32 | $1.58 | $0.95 | ✗ (79.8GB) | $0.49 | B 1.7× · D 3.3× |
| 64 | $0.95 | ✗ (78.7GB) | ✗ (121.8GB) | ✗ (79.8GB) | — |

- **배치 1에서 INT4 1장은 FP16 4장과 같은 토큰당 지연(12.76ms vs 12.14ms)을 4분의 1 GPU로 냅니다** — $40.45 → $10.63, **3.8배**. 가중치 읽기(141GB/4장=35.3GB/장 vs 36.4GB/1장)가 비슷하기 때문입니다.
- **배치가 커지면 이득이 줄어듭니다**: 배치 16에서 2.9배, 32에서 3.3배(단 KV까지 FP8). INT4 한 장의 동시 세션 한도는 4k 컨텍스트에서 **26개**(남는 자리 34.5GB ÷ 1.31GB), KV FP8이면 **52개**입니다. FP16 TP=4는 112개, FP8 TP=2는 56개입니다. **"동시 사용자 50명"**이 요구되면 INT4 단독(26개)은 탈락하고 D(52개) 또는 TP=2 INT4가 필요합니다.
- **D의 배치 32행을 보세요**: 계산 시간이 11.42ms로 메모리 17.13ms에 바짝 따라붙습니다. 128에서 (탑재만 된다면) 결국 **계산 병목**으로 뒤집힙니다 — W4A16은 계산을 줄여 주지 않으니, KV까지 줄여 메모리를 비워도 결국 FP16 Tensor Core의 벽에 부딪힙니다. **배치가 큰(수백 동시 세션) 서비스에서는 FP8 W8A8이나 더 나은 하드웨어(Blackwell의 FP4)가 정답**입니다.
- B(FP8 TP=2)는 A의 **절반 GPU로 같은 지연**을 냅니다(배치 1: 82 tok/s, $20.39). 배치 16·32에서는 A보다 1.7~1.8배 쌉니다($1.58 vs $0.95, $2.83 vs $1.58). **품질 손실이 거의 없다면 가장 먼저 시도할 카드**입니다.

---

## 💻 5분 파이썬 실습: 양자화 랩

외부 패키지·GPU·API 없이 **파이썬 3 표준 라이브러리만으로** 세 가지 질문에 답합니다. 전체 실행은 **12초**이고, 시드(20270102)가 고정이라 누가 언제 돌려도 같은 숫자가 나옵니다.

1. **실험 [1] 레이어 오차** — 64×256 선형 레이어(W)에 출력 행별로 다른 스케일(수 배), 입력 5채널은 25배 큰 이상치를 넣고, FP8 E4M3 원소별 · INT8 per-tensor/per-channel · INT4 group-64 RTN · AWQ 스윕 · GPTQ(헤시안 보정)의 출력 오차와 top-1 일치율을 잽니다.
2. **실험 [2] 용량** — 8B·70B·405B를 FP16/FP8/INT8/INT4 g128로 담을 때의 가중치 GB, H100/L40S 장수, 남는 자리로 수용 가능한 KV 토큰과 32k 동시 세션 수.
3. **실험 [3] 처리량·비용** — 70B·4k 컨텍스트·H100에서 FP16 TP=4 · FP8 W8A8 TP=2 · INT4 W4A16 TP=1 · INT4+KV FP8 TP=1의 배치별 tok/s와 $/1M 출력 토큰(탑재 가능 여부 포함).

> **체감 포인트**: ① `q_int_sym`의 한 줄 `round(v/s)*s`가 모든 균일 양자화의 전부이고, `s`의 단위가 per-tensor/per-channel/group을 가릅니다. ② `awq_group`은 `W' = W × s`로 양자화한 뒤 `s`로 되돌리는 게 전부입니다 — α만 바꿔 스윕합니다. ③ `gptq_group`의 핵심은 `err = (w − q) / Hinv[j][j]`를 남은 열에 `Hinv[j, k]`로 밀어 넣는 세 줄입니다. ④ 실험 [3]의 스텝 시간은 `max(메모리, 계산) + 1.5ms` 한 줄이고, 탑재 여부는 `가중치/TP + KV/TP + 1.5GB ≤ 72GB`로 판정합니다.

````python
#!/usr/bin/env python3
"""
[AI SA 실전 23] LLM 양자화(Quantization) 랩 — 파이썬 3 표준 라이브러리만 사용.
[1] 레이어 오차 — 활성 이상치(outlier) 조건에서 RTN/AWQ/GPTQ 비교
[2] 용량 — 8B/70B/405B · FP16/FP8/INT8/INT4 가중치·GPU 장수·KV 자리
[3] 처리량·비용 — 70B 4k 컨텍스트에서 배치별 tok/s · $/1M 토큰 · 손익분기
"""
import math
import random
import time

SEED = 20270102

# ============================================================================
# 실험 [1] 레이어 하나를 INT8/INT4로 줄이면 출력이 얼마나 틀어지나
#   y = W x  · W(64 x 256) · 보정 샘플 512개 · 평가 샘플 512개
#   - 출력 행별 스케일이 수 배씩 다르다 (채널별 스케일이 없으면 망한다는 뜻)
#   - 입력 채널 상위 2%(5개)가 25배 큰 이상치 (LLM 활성 이상치 흉내)
# ============================================================================
OUT, IN = 64, 256
GROUP = 64
N_CAL, N_TEST = 512, 512
CLIP_QMAX = {8: 127, 4: 7}


def gen_data(seed):
    rng = random.Random(seed)
    # 출력(클래스) 방향마다 스케일이 다르다: 0.25 ~ 4배
    row_scale = [math.exp(rng.gauss(0.0, 0.6)) for _ in range(OUT)]
    W = [[rng.gauss(0.0, 1.0) * row_scale[i] / math.sqrt(IN) for _ in range(IN)]
         for i in range(OUT)]
    # 입력 채널 스케일: 대부분 1, 5개 채널이 25배
    act_scale = [1.0] * IN
    outliers = rng.sample(range(IN), 5)
    for j in outliers:
        act_scale[j] = 25.0
    X = [[rng.gauss(0.0, 1.0) * act_scale[j] for j in range(IN)] for _ in range(N_CAL + N_TEST)]
    return W, X, outliers


W_FP, X_ALL, OUTLIERS = gen_data(SEED)
X_CAL, X_TEST = X_ALL[:N_CAL], X_ALL[N_CAL:]


def matvec(W, x):
    return [sum(w * v for w, v in zip(row, x)) for row in W]


def outputs(W, X):
    return [matvec(W, x) for x in X]


def rel_err(W, ref_outs, X):
    """상대 L2 오차(%) = ||Wx - W_ref x|| / ||W_ref x||"""
    num = den = 0.0
    for yq, yr, x in zip(outputs(W, X), ref_outs, X):
        for a, b in zip(yq, yr):
            num += (a - b) ** 2
            den += b * b
    return math.sqrt(num / den) * 100.0


def top1_agree(W, ref_classes, X):
    ok = 0
    for x, c in zip(X, ref_classes):
        y = matvec(W, x)
        if max(range(OUT), key=lambda i: y[i]) == c:
            ok += 1
    return ok / len(X) * 100.0


# ---------- 양자화 --------------
def q_int_sym(vals, bits):
    """대칭 균일 양자화: scale = max|v| / (2^(b-1)-1)"""
    qmax = CLIP_QMAX[bits]
    s = max(abs(v) for v in vals) / qmax
    if s == 0:
        return [0.0] * len(vals), 0.0
    return [max(-qmax, min(qmax, round(v / s))) * s for v in vals], s


def rtn_pertensor(W, bits):
    flat = [w for row in W for w in row]
    _, s = q_int_sym(flat, bits)
    return [[max(-CLIP_QMAX[bits], min(CLIP_QMAX[bits], round(w / s))) * s for w in row] for row in W]


def rtn_perchannel(W, bits):
    return [q_int_sym(row, bits)[0] for row in W]


def rtn_group(W, bits, group=GROUP):
    out = []
    for row in W:
        qrow = []
        for g0 in range(0, IN, group):
            qg, _ = q_int_sym(row[g0:g0 + group], bits)
            qrow.extend(qg)
        out.append(qrow)
    return out


def awq_scale(W, alpha, act_scale_est):
    """AWQ식 활성 인지 스케일: 큰 활성 채널의 가중치를 s만큼 키워 양자화 오차를 덜어 준다.
    s_j = mean|x_j|^alpha · W'_j = W_j * s_j (추론 시 x_j / s_j)"""
    s = [max(act_scale_est[j], 1e-6) ** alpha for j in range(IN)]
    return [[W[i][j] * s[j] for j in range(IN)] for i in range(OUT)], s


def awq_group(W, bits, alpha, act_scale_est, group=GROUP):
    Ws, s = awq_scale(W, alpha, act_scale_est)
    Q = rtn_group(Ws, bits, group)
    return [[Q[i][j] / s[j] for j in range(IN)] for i in range(OUT)]


def cholesky_inverse(H):
    """H(양의 정부호)의 역행렬 — 촐레스키 L L^T = H → H^-1 = L^-T L^-1"""
    n = len(H)
    L = [[0.0] * n for _ in range(n)]
    for i in range(n):
        for j in range(i + 1):
            s = H[i][j] - sum(L[i][k] * L[j][k] for k in range(j))
            if i == j:
                L[i][j] = math.sqrt(max(s, 1e-12))
            else:
                L[i][j] = s / L[j][j]
    # Linv = L^-1 (하삼각)
    Linv = [[0.0] * n for _ in range(n)]
    for i in range(n):
        Linv[i][i] = 1.0 / L[i][i]
        for j in range(i):
            Linv[i][j] = -sum(L[i][k] * Linv[k][j] for k in range(j, i)) / L[i][i]
    # Hinv = Linv^T @ Linv
    Hinv = [[0.0] * n for _ in range(n)]
    for i in range(n):
        for j in range(i + 1):
            s = sum(Linv[k][i] * Linv[k][j] for k in range(max(i, j), n))
            Hinv[i][j] = Hinv[j][i] = s
    return Hinv


def hessian(X):
    n = len(X)
    H = [[0.0] * IN for _ in range(IN)]
    for x in X:
        for i in range(IN):
            xi = x[i]
            if xi == 0.0:
                continue
            Hi = H[i]
            for j in range(IN):
                Hi[j] += xi * x[j]
    return [[H[i][j] / n for j in range(IN)] for i in range(IN)]


def fp8_e4m3(v):
    """FP8 E4M3(지수 4비트·가수 3비트) 반올림 — 스케일 없이 원소마다 표현 범위가 있어 이상치에 강하다."""
    a = abs(v)
    if a == 0.0:
        return 0.0
    if a >= 448.0:
        return 448.0 if v > 0 else -448.0
    if a < 2 ** -9:
        return 0.0
    e = int(math.floor(math.log2(a)))
    step = 2.0 ** (max(e, -6) - 3)          # 서브노멀은 2^-9 간격
    q = round(v / step) * step
    return max(-448.0, min(448.0, q))


def rtn_fp8(W):
    return [[fp8_e4m3(w) for w in row] for row in W]


def gptq_group(W, bits, H, damp=0.1, group=GROUP):
    """GPTQ(Frantar et al., 2022) — 그룹별 양자화 + 헤시안 기반 오차 보상.
    열 j를 반올림한 뒤 생긴 오차를 H^-1로 뒤쪽 열에 나눠 얹어 출력 오차를 최소화한다."""
    Wc = [row[:] for row in W]
    D = len(H)
    mean_diag = sum(H[i][i] for i in range(D)) / D
    Hd = [[H[i][j] + (damp * mean_diag if i == j else 0.0) for j in range(D)] for i in range(D)]
    Hinv = cholesky_inverse(Hd)
    Q = [[0.0] * D for _ in range(OUT)]
    for g0 in range(0, D, group):
        g1 = min(D, g0 + group)
        # 그룹 스케일은 이 그룹에 들어오는 시점의 가중치로, 출력 채널(행)마다 따로 정한다
        s = [max(abs(Wc[i][j]) for j in range(g0, g1)) / CLIP_QMAX[bits] for i in range(OUT)]
        Err = [[0.0] * (g1 - g0) for _ in range(OUT)]   # Err1 = (w - q) / d, 뒤쪽 그룹 전파용
        for j in range(g0, g1):
            w = [Wc[i][j] for i in range(OUT)]
            q = [(max(-CLIP_QMAX[bits], min(CLIP_QMAX[bits], round(w[i] / s[i]))) * s[i]) if s[i] > 0 else 0.0
                 for i in range(OUT)]
            d = Hinv[j][j]
            err = [(w[i] - q[i]) / d for i in range(OUT)]
            for i in range(OUT):
                Q[i][j] = q[i]
                Err[i][j - g0] = err[i]
                if err[i] == 0.0:
                    continue
                row = Wc[i]
                hrow = Hinv[j]
                for k in range(j + 1, g1):
                    row[k] -= err[i] * hrow[k]
        # 이 그룹의 잔차(Err1)를 뒤쪽 그룹에 전파: W[:, g1:] -= Err1 @ Hinv[g0:g1, g1:]
        if g1 < D:
            for i in range(OUT):
                row = Wc[i]
                e = Err[i]
                for k in range(g1, D):
                    row[k] -= sum(e[j - g0] * Hinv[j][k] for j in range(g0, g1))
    return Q


def run_experiment1():
    t0 = time.perf_counter()
    ref = outputs(W_FP, X_TEST)
    ref_cls = [max(range(OUT), key=lambda i: y[i]) for y in ref]
    act_scale_est = [sum(abs(x[j]) for x in X_CAL) / N_CAL for j in range(IN)]
    H = hessian(X_CAL)

    rows = []
    cal_ref2 = outputs(W_FP, X_CAL)

    def add(name, Wq, bytes_per_param):
        e = rel_err(Wq, ref, X_TEST)
        e_cal = rel_err(Wq, cal_ref2, X_CAL)
        acc = top1_agree(Wq, ref_cls, X_TEST)
        rows.append((name, e, acc, bytes_per_param, e_cal))

    rows.append(("FP16 (기준)", 0.0, 100.0, 2.0, 0.0))
    add("FP8 E4M3 · 원소별(스케일 없음)", rtn_fp8(W_FP), 1.0)
    add("INT8 · per-tensor RTN", rtn_pertensor(W_FP, 8), 1.0)
    add("INT8 · per-channel RTN", rtn_perchannel(W_FP, 8), 1.0)
    add("INT4 · group64 RTN", rtn_group(W_FP, 4), 0.5 + 2 / GROUP)
    # AWQ: alpha 스윕 (보정 샘플로만 고름)
    cal_ref = outputs(W_FP, X_CAL)
    best = None
    print("[1] AWQ alpha 스윕 (보정 샘플 오차 기준):")
    for a_i in range(0, 11):
        alpha = a_i / 10.0
        Wq = awq_group(W_FP, 4, alpha, act_scale_est)
        e_cal = rel_err(Wq, cal_ref, X_CAL)
        print(f"    alpha={alpha:.1f}  보정 오차 {e_cal:6.2f}%")
        if best is None or e_cal < best[1]:
            best = (alpha, e_cal, Wq)
    alpha_star, _, W_awq = best
    add(f"INT4 · AWQ 스케일(α={alpha_star:.1f})", W_awq, 0.5 + 2 / GROUP)
    add("INT4 · GPTQ(그룹64, H보정)", gptq_group(W_FP, 4, H), 0.5 + 2 / GROUP)
    # INT8 + GPTQ도
    add("INT8 · group64 GPTQ", gptq_group(W_FP, 8, H), 1.0)

    print(f"\n=== [1] 레이어 오차 | W {OUT}x{IN} · 보정 {N_CAL}건 · 평가 {N_TEST}건 · 활성 이상치 {len(OUTLIERS)}채널 x25배 ===")
    print(f"{'방식':<30} | {'보정오차':>8} | {'출력 상대오차':>12} | {'SQNR(dB)':>8} | {'top-1 일치':>9} | {'B/param':>7}")
    for name, e, acc, bpp, e_cal in rows:
        if e == 0.0:
            print(f"{name:<30} | {e_cal:7.2f}% | {'0.00%':>12} | {'inf':>8} | {acc:8.1f}% | {bpp:7.2f}")
        else:
            print(f"{name:<30} | {e_cal:7.2f}% | {e:11.2f}% | {-20*math.log10(e/100):8.2f} | {acc:8.1f}% | {bpp:7.2f}")
    print(f"실행 {time.perf_counter()-t0:.1f}s")
    return rows


# ============================================================================
# 실험 [2] 용량 — 가중치 · GPU 장수 · KV 자리
# ============================================================================
MODELS = {
    "8B":   dict(params=8.03e9,  layers=32,  kv_heads=8, head_dim=128),
    "70B":  dict(params=70.6e9,  layers=80,  kv_heads=8, head_dim=128),
    "405B": dict(params=405.0e9, layers=126, kv_heads=8, head_dim=128),
}
FORMATS = {
    "FP16":      dict(bpp=2.0),
    "FP8":       dict(bpp=1.0),
    "INT8":      dict(bpp=1.0),
    "INT4 g128": dict(bpp=0.5 + 2 / 128 + 2 / 128),  # 4bit + FP16 scale + FP16 zero
}
H100_GB = 80.0
H100_USABLE = 0.90
L40S_GB = 48.0
L40S_USABLE = 0.90


def gpus_needed(weights_gb, usable_gb):
    return max(1, math.ceil(weights_gb / usable_gb))


def run_experiment2():
    print("\n=== [2] 용량 | 가중치 GB · GPU 장수(H100 80GB·L40S 48GB, 사용률 90%) · 남는 자리 ===")
    hdr = f"{'모델':<5} {'형식':<10} | {'가중치':>7}GB | {'H100':>4}장 | {'L40S':>4}장 | {'H100 남는 메모리':>14} | {'KV 토큰(남는 자리)':>16}"
    print(hdr)
    out = {}
    for mname, m in MODELS.items():
        kv16 = 2 * m["layers"] * m["kv_heads"] * m["head_dim"] * 2  # bytes/token FP16
        for fname, f in FORMATS.items():
            wgb = m["params"] * f["bpp"] / 1e9
            n_h = gpus_needed(wgb, H100_GB * H100_USABLE)
            n_l = gpus_needed(wgb, L40S_GB * L40S_USABLE)
            per_gpu = wgb / n_h
            free = n_h * (H100_GB * H100_USABLE) - wgb          # 전체 GPU 합산 남는 자리
            kv_tok = max(0.0, free * 1e9 / kv16)
            out[(mname, fname)] = dict(wgb=wgb, n_h=n_h, n_l=n_l, free=free, kv_tok=kv_tok, kv16=kv16)
            print(f"{mname:<5} {fname:<10} | {wgb:7.1f} | {n_h:4d} | {n_l:4d} | {free:11.1f} GB | {kv_tok:14,.0f}")
    print("\nKV 바이트/토큰: " + " · ".join(f"{k} {2*v['layers']*v['kv_heads']*v['head_dim']*2//1024} KiB" for k, v in MODELS.items()))
    print("\n[2-b] 70B · 32k 컨텍스트 동시 세션 수 (H100 80GB, KV 상주 자리 기준)")
    m = MODELS["70B"]
    for fname in FORMATS:
        wgb = m["params"] * FORMATS[fname]["bpp"] / 1e9
        n_h = gpus_needed(wgb, H100_GB * H100_USABLE)
        for kvname, kvb in (("KV FP16", 2), ("KV FP8", 1)):
            kv_tok_bytes = 2 * m["layers"] * m["kv_heads"] * m["head_dim"] * kvb
            # 총 남는 자리 = n_h * 72GB - weights; KV는 TP로 나뉘어 저장되므로 총량 기준으로 계산
            free_total = n_h * H100_GB * H100_USABLE - wgb
            conc = max(0.0, free_total * 1e9 / (kv_tok_bytes * 32768))
            print(f"  {fname:<10} {kvname:<8} | GPU {n_h}장 | 남는 자리 {free_total:6.1f} GB | 32k 세션 {conc:5.1f}개 "
                  f"| KV/토큰 {kv_tok_bytes//1024:3d} KiB")
    return out


# ============================================================================
# 실험 [3] 처리량 · 비용 — 70B · 4k 컨텍스트 · H100 80GB · $3.00/GPU·h
#   디코드 스텝 시간 = max(가중치 읽기 + KV 읽기 / HBM 대역폭, 2·P·B / (TP · 유효 FLOPS)) + 1.5ms
# ============================================================================
HBM_BW = 3.35e12           # H100 SXM HBM3 3.35 TB/s
PEAK_BF16 = 989e12         # H100 SXM BF16 dense TFLOPS(스파시티 제외)
PEAK_FP8 = 1979e12         # H100 SXM FP8 dense(스파시티 제외)
MFU_BF16 = 0.40
MFU_FP8 = 0.35
STEP_OVERHEAD = 0.0015
GPU_HR = 3.00
CTX = 4000


def simulate_config(P, layers, kv_heads, head_dim, w_bpp, kv_bytes, tp, eff_flops, batch_list):
    w_gb = P * w_bpp / 1e9
    kv_tok = 2 * layers * kv_heads * head_dim * kv_bytes       # 전체 모델 기준 bytes/token
    usable = 72.0                                              # 80GB x 0.90
    res = []
    for B in batch_list:
        kv_gb = B * CTX * kv_tok / 1e9
        mem_gb = w_gb / tp + kv_gb / tp + 1.5                  # 1.5GB 런타임·활성 여유
        fits = mem_gb <= usable
        mem_time = (w_gb / tp * 1e9 + B * CTX * kv_tok / tp) / HBM_BW
        comp_time = 2.0 * P * B / (tp * eff_flops)
        step = max(mem_time, comp_time) + STEP_OVERHEAD
        tps = B / step
        cost = tp * GPU_HR / (tps * 3600) * 1e6
        res.append(dict(B=B, fits=fits, mem_gb=mem_gb, mem_ms=mem_time * 1000,
                        comp_ms=comp_time * 1000, step_ms=step * 1000, tps=tps, cost=cost,
                        bound=("메모리" if mem_time >= comp_time else "계산")))
    return res


def run_experiment3():
    m = MODELS["70B"]
    batches = [1, 4, 16, 32, 64, 128]
    configs = [
        ("A. FP16 · TP=4",          2.0,   2, 4, PEAK_BF16 * MFU_BF16),
        ("B. FP8 W8A8 · TP=2",      1.0,   2, 2, PEAK_FP8 * MFU_FP8),
        ("C. INT4 W4A16 · TP=1",    0.515625, 2, 1, PEAK_BF16 * MFU_BF16),
        ("D. INT4 + KV FP8 · TP=1", 0.515625, 1, 1, PEAK_BF16 * MFU_BF16),
    ]
    print("\n=== [3] 70B · 4k 컨텍스트 · H100 80GB($3/GPU·h) — 배치별 디코드 처리량(tok/s)과 $/1M 출력 토큰 ===")
    all_res = {}
    for name, wbpp, kvb, tp, eff in configs:
        r = simulate_config(m["params"], m["layers"], m["kv_heads"], m["head_dim"], wbpp, kvb, tp, eff, batches)
        all_res[name] = r
        print(f"\n{name}  (가중치 {m['params']*wbpp/1e9:.1f}GB, KV {'FP8' if kvb==1 else 'FP16'})")
        print(f"  {'배치':>4} | {'메모리(GB)':>10} | {'탑재':>4} | {'메모리 ms':>9} | {'계산 ms':>8} | {'스텝 ms':>8} | {'tok/s':>8} | {'병목':>5} | {'$/1M tok':>9}")
        for x in r:
            print(f"  {x['B']:4d} | {x['mem_gb']:10.1f} | {'OK' if x['fits'] else 'X':>4} | {x['mem_ms']:9.2f} | "
                  f"{x['comp_ms']:8.2f} | {x['step_ms']:8.2f} | {x['tps']:8.0f} | {x['bound']:>5} | ${x['cost']:8.2f}")
    # 배치별 비용 배율 (A = FP16 TP4 기준)
    print("\n■ 배치별 $/1M 출력 토큰 — A(FP16 TP=4) 기준 절감 배율")
    print(f"  {'B':>3} | {'A FP16':>9} | {'B FP8':>9} | {'C INT4':>9} | {'D INT4+KVFP8':>12}")
    for i, B in enumerate(batches):
        a = all_res["A. FP16 · TP=4"][i]
        b = all_res["B. FP8 W8A8 · TP=2"][i]
        c = all_res["C. INT4 W4A16 · TP=1"][i]
        d = all_res["D. INT4 + KV FP8 · TP=1"][i]
        print(f"  {B:3d} | ${a['cost']:7.2f} | ${b['cost']:7.2f} | ${c['cost']:7.2f} | ${d['cost']:10.2f}   "
              f"(A 대비 절감 C {a['cost']/c['cost']:.1f}x · D {a['cost']/d['cost']:.1f}x · B {a['cost']/b['cost']:.1f}x)")
    return all_res


if __name__ == "__main__":
    t0 = time.perf_counter()
    run_experiment1()
    run_experiment2()
    run_experiment3()
    print(f"\ntotal elapsed {time.perf_counter()-t0:.1f} s")
````

실행 결과(`seed=20270102`, 실행 시간 11.7초):

```text
[1] AWQ alpha 스윕 (보정 샘플 오차 기준):
    alpha=0.0  보정 오차  11.33%
    alpha=0.1  보정 오차   8.07%
    alpha=0.2  보정 오차   6.19%
    alpha=0.3  보정 오차   5.41%
    alpha=0.4  보정 오차   5.50%
    alpha=0.5  보정 오차   6.73%
    alpha=0.6  보정 오차   8.82%
    alpha=0.7  보정 오차  11.70%
    alpha=0.8  보정 오차  14.94%
    alpha=0.9  보정 오차  17.83%
    alpha=1.0  보정 오차  20.59%

=== [1] 레이어 오차 | W 64x256 · 보정 512건 · 평가 512건 · 활성 이상치 5채널 x25배 ===
방식                             |     보정오차 |      출력 상대오차 | SQNR(dB) |  top-1 일치 | B/param
FP16 (기준)                      |    0.00% |        0.00% |      inf |    100.0% |    2.00
FP8 E4M3 · 원소별(스케일 없음)         |    2.81% |        2.76% |    31.19 |     97.9% |    1.00
INT8 · per-tensor RTN          |    1.74% |        1.72% |    35.30 |     99.2% |    1.00
INT8 · per-channel RTN         |    0.69% |        0.68% |    43.36 |     99.2% |    1.00
INT4 · group64 RTN             |   11.33% |       11.22% |    19.00 |     89.6% |    0.53
INT4 · AWQ 스케일(α=0.3)          |    5.41% |        5.28% |    25.55 |     94.5% |    0.53
INT4 · GPTQ(그룹64, H보정)         |   10.20% |       11.33% |    18.92 |     89.3% |    0.53
INT8 · group64 GPTQ            |    0.58% |        0.63% |    43.95 |     99.6% |    1.00
실행 11.7s

=== [2] 용량 | 가중치 GB · GPU 장수(H100 80GB·L40S 48GB, 사용률 90%) · 남는 자리 ===
모델    형식         |     가중치GB | H100장 | L40S장 |    H100 남는 메모리 |     KV 토큰(남는 자리)
8B    FP16       |    16.1 |    1 |    1 |        55.9 GB |        426,788
8B    FP8        |     8.0 |    1 |    1 |        64.0 GB |        488,052
8B    INT8       |     8.0 |    1 |    1 |        64.0 GB |        488,052
8B    INT4 g128  |     4.3 |    1 |    1 |        67.7 GB |        516,770
70B   FP16       |   141.2 |    2 |    4 |         2.8 GB |          8,545
70B   FP8        |    70.6 |    1 |    2 |         1.4 GB |          4,272
70B   INT8       |    70.6 |    1 |    2 |         1.4 GB |          4,272
70B   INT4 g128  |    37.5 |    1 |    1 |        34.5 GB |        105,267
405B  FP16       |   810.0 |   12 |   19 |        54.0 GB |        104,632
405B  FP8        |   405.0 |    6 |   10 |        27.0 GB |         52,316
405B  INT8       |   405.0 |    6 |   10 |        27.0 GB |         52,316
405B  INT4 g128  |   215.2 |    3 |    5 |         0.8 GB |          1,635

KV 바이트/토큰: 8B 128 KiB · 70B 320 KiB · 405B 504 KiB

[2-b] 70B · 32k 컨텍스트 동시 세션 수 (H100 80GB, KV 상주 자리 기준)
  FP16       KV FP16  | GPU 2장 | 남는 자리    2.8 GB | 32k 세션   0.3개 | KV/토큰 320 KiB
  FP16       KV FP8   | GPU 2장 | 남는 자리    2.8 GB | 32k 세션   0.5개 | KV/토큰 160 KiB
  FP8        KV FP16  | GPU 1장 | 남는 자리    1.4 GB | 32k 세션   0.1개 | KV/토큰 320 KiB
  FP8        KV FP8   | GPU 1장 | 남는 자리    1.4 GB | 32k 세션   0.3개 | KV/토큰 160 KiB
  INT8       KV FP16  | GPU 1장 | 남는 자리    1.4 GB | 32k 세션   0.1개 | KV/토큰 320 KiB
  INT8       KV FP8   | GPU 1장 | 남는 자리    1.4 GB | 32k 세션   0.3개 | KV/토큰 160 KiB
  INT4 g128  KV FP16  | GPU 1장 | 남는 자리   34.5 GB | 32k 세션   3.2개 | KV/토큰 320 KiB
  INT4 g128  KV FP8   | GPU 1장 | 남는 자리   34.5 GB | 32k 세션   6.4개 | KV/토큰 160 KiB

=== [3] 70B · 4k 컨텍스트 · H100 80GB($3/GPU·h) — 배치별 디코드 처리량(tok/s)과 $/1M 출력 토큰 ===

A. FP16 · TP=4  (가중치 141.2GB, KV FP16)
    배치 |    메모리(GB) |   탑재 |    메모리 ms |    계산 ms |    스텝 ms |    tok/s |    병목 |  $/1M tok
     1 |       37.1 |   OK |     10.64 |     0.09 |    12.14 |       82 |   메모리 | $   40.45
     4 |       38.1 |   OK |     10.93 |     0.36 |    12.43 |      322 |   메모리 | $   10.36
    16 |       42.0 |   OK |     12.10 |     1.43 |    13.60 |     1176 |   메모리 | $    2.83
    32 |       47.3 |   OK |     13.67 |     2.86 |    15.17 |     2110 |   메모리 | $    1.58
    64 |       57.8 |   OK |     16.80 |     5.71 |    18.30 |     3498 |   메모리 | $    0.95
   128 |       78.7 |    X |     23.06 |    11.42 |    24.56 |     5212 |   메모리 | $    0.64

B. FP8 W8A8 · TP=2  (가중치 70.6GB, KV FP16)
    배치 |    메모리(GB) |   탑재 |    메모리 ms |    계산 ms |    스텝 ms |    tok/s |    병목 |  $/1M tok
     1 |       37.5 |   OK |     10.73 |     0.10 |    12.23 |       82 |   메모리 | $   20.39
     4 |       39.4 |   OK |     11.32 |     0.41 |    12.82 |      312 |   메모리 | $    5.34
    16 |       47.3 |   OK |     13.67 |     1.63 |    15.17 |     1055 |   메모리 | $    1.58
    32 |       57.8 |   OK |     16.80 |     3.26 |    18.30 |     1749 |   메모리 | $    0.95
    64 |       78.7 |    X |     23.06 |     6.52 |    24.56 |     2606 |   메모리 | $    0.64
   128 |      120.7 |    X |     35.58 |    13.05 |    37.08 |     3452 |   메모리 | $    0.48

C. INT4 W4A16 · TP=1  (가중치 36.4GB, KV FP16)
    배치 |    메모리(GB) |   탑재 |    메모리 ms |    계산 ms |    스텝 ms |    tok/s |    병목 |  $/1M tok
     1 |       39.2 |   OK |     11.26 |     0.36 |    12.76 |       78 |   메모리 | $   10.63
     4 |       43.1 |   OK |     12.43 |     1.43 |    13.93 |      287 |   메모리 | $    2.90
    16 |       58.9 |   OK |     17.13 |     5.71 |    18.63 |      859 |   메모리 | $    0.97
    32 |       79.8 |    X |     23.39 |    11.42 |    24.89 |     1286 |   메모리 | $    0.65
    64 |      121.8 |    X |     35.91 |    22.84 |    37.41 |     1711 |   메모리 | $    0.49
   128 |      205.7 |    X |     60.95 |    45.69 |    62.45 |     2050 |   메모리 | $    0.41

D. INT4 + KV FP8 · TP=1  (가중치 36.4GB, KV FP8)
    배치 |    메모리(GB) |   탑재 |    메모리 ms |    계산 ms |    스텝 ms |    tok/s |    병목 |  $/1M tok
     1 |       38.6 |   OK |     11.06 |     0.36 |    12.56 |       80 |   메모리 | $   10.47
     4 |       40.5 |   OK |     11.65 |     1.43 |    13.15 |      304 |   메모리 | $    2.74
    16 |       48.4 |   OK |     14.00 |     5.71 |    15.50 |     1032 |   메모리 | $    0.81
    32 |       58.9 |   OK |     17.13 |    11.42 |    18.63 |     1718 |   메모리 | $    0.49
    64 |       79.8 |    X |     23.39 |    22.84 |    24.89 |     2572 |   메모리 | $    0.32
   128 |      121.8 |    X |     35.91 |    45.69 |    47.19 |     2713 |    계산 | $    0.31

■ 배치별 $/1M 출력 토큰 — A(FP16 TP=4) 기준 절감 배율
    B |    A FP16 |     B FP8 |    C INT4 | D INT4+KVFP8
    1 | $  40.45 | $  20.39 | $  10.63 | $     10.47   (A 대비 절감 C 3.8x · D 3.9x · B 2.0x)
    4 | $  10.36 | $   5.34 | $   2.90 | $      2.74   (A 대비 절감 C 3.6x · D 3.8x · B 1.9x)
   16 | $   2.83 | $   1.58 | $   0.97 | $      0.81   (A 대비 절감 C 2.9x · D 3.5x · B 1.8x)
   32 | $   1.58 | $   0.95 | $   0.65 | $      0.49   (A 대비 절감 C 2.4x · D 3.3x · B 1.7x)
   64 | $   0.95 | $   0.64 | $   0.49 | $      0.32   (A 대비 절감 C 2.0x · D 2.9x · B 1.5x)
  128 | $   0.64 | $   0.48 | $   0.41 | $      0.31   (A 대비 절감 C 1.6x · D 2.1x · B 1.3x)

total elapsed 11.7 s
```

### 결과 읽기 3가지

| 항목 | 실험 [1] · 레이어 오차 | 실험 [2] · 용량 | 실험 [3] · 처리량·비용 |
|---|---|---|---|
| **핵심 표** | FP8 E4M3 **2.76%** · INT8 per-tensor **1.72%** vs per-channel **0.68%** · INT4 g64 RTN **11.22%**(top-1 89.6%) → AWQ(α=0.3) **5.28%**(94.5%) · GPTQ 보정 10.20%지만 새 입력 11.33% · INT8 g64 GPTQ **0.63%** | 70B FP16 141.2GB → 2장·남는 자리 **2.8GB**(8,545토큰) · 70B FP8 70.6GB → 1장이지만 **1.4GB**(4,272토큰) · 70B INT4 37.5GB → 1장·**34.5GB**(105,267토큰) · 405B 12장 → 6장 → 3장 | 배치 1: A $40.45 · B $20.39 · C **$10.63** · D $10.47 · 배치 16: $2.83/$1.58/$0.97/$0.81 · 배치 32: A $1.58 · B $0.95 · D **$0.49** · 4k 세션 A 112 / B 56 / C 26 / D 52 |
| **왜** | 같은 8비트라도 눈금자 단위가 2.5배 차이. INT4는 이상치 채널의 가중치가 먼저 망가지고, 활성 크기로 스케일한 AWQ가 이를 막는다. GPTQ 보상은 보정 헤시안 추정이 충분해야 새 입력에서도 통한다 | 가중치는 KV가 쓰고 남은 자리를 뺏는다. 70B FP8은 물리적으로 1장이지만 KV 자리가 없고, INT4는 34.5GB를 남긴다. KV를 FP8로 줄이면 같은 자리에 세션이 2배 | 디코드가 메모리 대역폭(작은 배치)에 묶여 있는 동안은 가중치 4배 압축이 그대로 속도가 된다. 배치가 커지면 읽어야 할 KV가 가중치를 넘어서고, W4A16은 계산도 줄이지 않는다 |
| **실무 결론** | "INT8/INT4 한다"가 아니라 **어느 포맷·어느 그룹·어느 보정으로** 하는지를 정하고, 고객 트래픽으로 보정한 뒤 골든셋으로 검증한다 | 견적표는 `가중치 ÷ 72GB`가 아니라 **`(가중치 + KV(B×컨텍스트)) ÷ 72GB`**로 쓴다. 70B FP8은 TP=2, 70B INT4는 TP=1+KV FP8이 시작점 | "4배 빠르다"는 배치 1 얘기. 고객 동시 세션 수와 컨텍스트 길이를 받아 배치별 비용 곡선을 그려야 한다. 대배치·좁은 SLO는 FP8 W8A8 |

> **시뮬레이터 가정의 한계**: 모델은 Llama-3.1-70B급(파라미터 70.6B·80층·KV헤드 8·head_dim 128), 8B(32층), 405B(126층)이고, **HBM 3.35TB/s · BF16 989TFLOPS(MFU 40%) · FP8 1,979TFLOPS(MFU 35%) · 스텝 고정 오버헤드 1.5ms · GPU 가격 $3/GPU·h · 컨텍스트 4,000토큰 · 80GB의 90%(72GB) 사용**은 문서·가정값입니다. 실험 [1]의 레이어·이상치는 합성 장난감(활성 이상치 5채널 ×25배, 64×256)이라 실제 모델의 perplexity를 대신하지 못합니다. 실험 [3]의 KV 읽기는 배치 전체가 매 스텝 KV를 읽는다고 본 보수적 모델이고, TP 통신 비용·프리픽스 캐시 적중·P/D 분리([22편](/posts/ai-sa-22-pd-disaggregation/))의 이득은 넣지 않았습니다. 절대값이 아니라 **"무엇이 무엇과 맞바꿔지고, 어디서 순서가 뒤집히는가"**의 구조만 읽어 주세요. 도입 판단은 고객 GPU·모델·실제 로그·고객 데이터로 측정한 품질로 해야 합니다.

---

## 🧰 실무 설정: vLLM 플래그와 하드웨어별 포맷 선택 (2026년 12월~2027년 1월 기준)

**① vLLM — 무엇을 킬 수 있나.** vLLM은 `--quantization`(또는 모델 설정의 `quantization_config`)으로 이미 양자화된 체크포인트를 읽거나, `fp8`처럼 **로딩 시 온라인으로** 가중치를 양자화할 수 있습니다. Red Hat AI Inference Server의 vLLM 인자 목록에 올라와 있는 값은 `awq`, `gptq`, `gptq_marlin`, `awq_marlin`, `fp8`, `fbgemm_fp8`, `compressed-tensors`, `modelopt`, `nvfp4`, `marlin`, `bitsandbytes`, `gguf`, `quark`, `aqlm`, `hqq`, `experts_int8`, `moe_wna16` 등입니다[^7]. KV 캐시는 `--kv-cache-dtype`으로 `auto / fp8 / fp8_e4m3 / fp8_e5m2`를 받고, CUDA 11.8+에서 `fp8`은 `fp8_e4m3`과 같으며 ROCm은 `fp8_e4m3`을 지원합니다[^7]. vLLM 소스의 `CacheDType`에는 이 밖에 `nvfp4`, `fp8_ds_mla`, `turboquant_*`, `int4_per_token_head` 같은 값도 있습니다[^8].

```bash
# 1) FP8 온라인 양자화(가중치+활성) — Hopper/Ada/Blackwell에서 FP8 Tensor Core 사용
vllm serve <MODEL> --quantization fp8 --dtype bfloat16

# 2) AWQ INT4(W4A16) 체크포인트 — AWQ는 --dtype half를 권장
vllm serve <AWQ-MODEL> --quantization awq --dtype half --gpu-memory-utilization 0.90

# 3) KV 캐시만 FP8로 — 가중치 포맷과 별개. 32k 세션 수를 2배로
vllm serve <MODEL> --kv-cache-dtype fp8 --max-model-len 32768

# 4) 70B FP8 실전: TP=2로 KV 자리를 만든다
vllm serve <MODEL> --quantization fp8 --tensor-parallel-size 2 --max-model-len 32768
```

- **KV 캐시 FP8만 켜는 것의 주의점**: vLLM 문서는 어텐션 커널이 FP8 KV를 직접 읽어야 이득이 난다고 보고합니다. FlashAttention 백엔드 계열에서 지원하는 dtype이 다르고(FA2는 FP16/BF16만, FA3·FlashInfer·Triton은 fp8 계열), `fp8_e5m2`를 요청하면 다른 커널로 옮겨 가기도 합니다[^7][^8]. KV 스케일은 체크포인트에 보정값이 없으면 1.0으로 동작하므로, 품질이 예민한 모델은 보정된 스케일을 함께 넣거나 `--kv-cache-dtype-skip-layers`로 민감한 레이어를 FP16으로 남깁니다[^8].
- **어느 포맷을 고를지 — GPU 세대별 출발점** (실습 [1]·[3]과 vLLM 문서[^7][^8] 종합)

| GPU | 먼저 시도할 가중치 포맷 | KV 캐시 | 왜 |
|---|---|---|---|
| H100 / H200 (Hopper) | **FP8 W8A8**(`--quantization fp8`) — 품질이 예민하면 **AWQ/GPTQ INT4 + `awq_marlin`/`gptq_marlin`** | `fp8_e4m3` | Hopper는 FP8 Tensor Core 네이티브(BF16 dense 989 → FP8 dense 1,979 TFLOPS)[^6][^7] |
| A100 (Ampere) | INT8(GEMM) 또는 INT4 weight-only | FP8 못 씀(가중치만) | A100에는 FP8 Tensor Core가 없다 — FP8 경로는 Hopper·Ada·Blackwell부터 |
| L40S / RTX (Ada, 48GB) | AWQ/GPTQ INT4 — 70B가 한 장에 들어간다(37.5GB) | fp8 계열 가능 | 48GB·GDDR6 대역폭의 한계로 **가중치가 먼저 터진다** — INT4 1장이 70B를 가능하게 한다 |
| B200 / B300 (Blackwell) | NVFP4·MXFP4, 또는 FP8 | fp8_e4m3 / nvfp4 | 네이티브 FP4 Tensor Core — 실험 [3]의 "배치가 크면 W4A16은 계산 병목" 문제를 하드웨어로 푼다[^8] |

**② 품질 검증 — "perplexity 한 줄"로 끝내지 않는다.** 양자화 논문들이 보고하는 이득과 손실은 WikiText-2 perplexity(Wiki2) 기준입니다[^1][^2]. 고객 서비스에서는 ① **골든셋(고객 도메인 300~1,000문항)**의 정답률·인용일치율·거부율, ② **고객 트래픽으로 보정했는지**(보정 프롬프트는 실제 사용자 질의 분포와 최대한 같아야 한다), ③ **민감한 슬라이스**(환불·법률·숫자 계산·멀티턴 32k)에서의 회귀, ④ **128k 같은 최대 컨텍스트에서 KV FP8의 영향**을 봅니다. [09편 카나리 배포·슬라이스 회귀 게이트](/posts/ai-sa-09-canary-rollout-regression-gate/)의 구조를 그대로 양자화 카나리에 씁니다.

**③ 도입 순서 (PoV 2주 플랜)**
1. **기준선**: 원본 FP16을 vLLM으로 올려 TTFT·TPOT·tok/s·동시 세션·$/1M 토큰을 잰다([11편 관측성](/posts/ai-sa-11-ai-observability-otel/) 대시보드).
2. **용량 산수**: 고객의 p95 컨텍스트·피크 동시 세션으로 `(가중치 + KV) ÷ 72GB`를 계산 → 포맷 후보 1~2개로 좁힌다.
3. **품질**: FP8을 먼저(W8A8, 회귀가 가장 작음), 민감하면 INT4 그룹 128 체크포인트. 고객 도메인 보정 데이터 + 골든셋 + 슬라이스별 회귀.
4. **비용**: 배치별 tok/s·$/1M 곡선을 실측으로 다시 그리고, KV FP8·프리픽스 캐시([14편](/posts/ai-sa-14-prefix-caching-routing/))·P/D 분리([22편](/posts/ai-sa-22-pd-disaggregation/))를 함께 얹는다.
5. **운영**: 포맷별로 `vllm serve` 설정·체크포인트를 버전 관리하고, 카나리에서 품질·지연을 비교한 뒤 트래픽을 옮긴다.

---

## 🎯 SA 면접 방어 포인트 4가지

### 1. "FP8이나 INT4로 바꾸면 정확도 손실이 얼마나 됩니까? 어떻게 검증하시겠습니까?"

**"손실은 '비트 수'가 아니라 '스케일 단위'와 '이상치 처리'가 정합니다. 실습에서 같은 INT8이라도 per-tensor 1.72% vs per-channel 0.68%였고, INT4 group-64는 11.22%(top-1 89.6%)까지 떨어졌는데 활성 인지 스케일링(AWQ α=0.3) 하나로 5.28%(94.5%)가 됐습니다. FP8 E4M3은 스케일 없이 원소별로 2.76%였습니다. 그래서 검증은 ① 고객 트래픽 분포로 보정했는지 확인하고 ② 도메인 골든셋 정답률·인용 일치·거부율을 FP16 기준선과 슬라이스별로 비교하고 ③ 환불·숫자·멀티턴 32k처럼 예민한 슬라이스의 회귀를 카나리 게이트로 막고 ④ 최대 컨텍스트에서 KV FP8의 영향을 따로 봅니다. perplexity 한 줄(Wiki2)만 보고 배포하지 않습니다."**

- **숫자로**: 실험 [1] 표(INT8 per-tensor 1.72 ↔ per-channel 0.68 ↔ INT4 g64 11.22 ↔ AWQ 5.28 ↔ FP8 2.76). 실제 논문: AWQ Llama-2 7B INT4 g128 PPL FP16 5.47 / RTN 5.73 / GPTQ 5.69 / AWQ 5.60, INT3 g128 RTN 6.66 / GPTQ 6.43 / AWQ 6.24[^2]; GPTQ OPT-175B 4비트 RTN 10.54 vs GPTQ 8.37(FP16 8.34), 3비트 RTN 붕괴[^1].
- **이유**: LLM.int8()은 6.7B 이상에서 0.1% 특징 차원이 20배 큰 이상치를 갖는다고 보고[^3]. AWQ는 활성값 큰 채널의 상위 1% 가중치를 지켜 주는 것만으로 오차가 크게 줄어든다고 보고[^2]. SmoothQuant는 이 이상치를 가중치 쪽으로 옮겨 W8A8을 가능하게 했습니다[^4].
- **한 줄**: *"양자화 품질은 알고리즘 이름이 아니라 보정 데이터와 슬라이스별 회귀로 증명합니다. 트래픽 분포를 모르면 보정이 과적합되고, 그건 카나리 슬라이스에서 먼저 터집니다."*

### 2. "INT4로 줄이면 속도도 4배, 비용도 4분의 1 아닙니까?"

**"아닙니다. W4A16은 가중치를 읽는 양만 4배 줄이고 계산은 FP16 그대로입니다. 그래서 디코드가 메모리 대역폭에 묶인 작은 배치에서만 이득이 크고, 배치가 커지면 KV 읽기와 FP16 계산이 병목이 됩니다. 실습에서 70B·4k·H100 기준 배치 1은 FP16 TP=4 $40.45 vs INT4 TP=1 $10.63로 3.8배였지만, 배치 16은 2.9배($0.97 vs $2.83), 배치 32는 INT4 1장의 4k 동시 세션 한도가 26개라 더 못 올려서 KV까지 FP8로 줄여야 3.3배($0.49 vs $1.58)였습니다. 동시 세션 50명이면 INT4 단독은 탈락입니다. 그리고 배치가 아주 크면 W4A16은 계산 병목으로 뒤집히므로 FP8 W8A8(연산 2배)이나 Blackwell FP4로 가야 합니다."**

- **숫자로**: 실험 [3]의 A·B·C·D 표와 절감 배율(3.8× → 2.9× → 3.3× KV FP8). 4k 동시 세션: A 112 / B 56 / C 26 / D 52.
- **이유**: 디코드 스텝 = `(가중치 + KV) ÷ 3.35TB/s` vs `2×P×B ÷ (TP×유효 FLOPS)`. INT4는 전자만 줄인다. KV는 별도다 — `--kv-cache-dtype fp8`으로 절반([8편 멀티테넌트 게이트웨이](/posts/ai-sa-08-multitenant-gateway-fairness/)의 동시성 산수와 같은 결).
- **한 줄**: *"INT4의 값은 GPU 값이 아니라 '한 장에 몇 세션'으로 계산합니다. 배치·컨텍스트를 받아 $(배치) 곡선을 그려야 하고, 큰 배치에서는 FP8 W8A8이 낫습니다."*

### 3. "70B FP8이 H100 한 장에 들어간다던데, 왜 2장으로 쓰나요?"

**"가중치 70.6GB만 보면 80GB(활용 72GB) 한 장에 들어갑니다. 하지만 남는 자리가 1.4GB뿐이라 KV가 4,272토큰 — 32k 컨텍스트 대화 하나도 못 받습니다. 실전에서는 TP=2로 73.4GB를 남겨 32k 세션 6.8개를 확보합니다. 같은 이유로 70B FP16도 2장에 들어가 보이지만 남는 자리 2.8GB(32k 0.3개)뿐이라 프로덕션에서는 TP=4(남는 자리 146.8GB, 4k 세션 112개)로 갑니다. 반면 70B INT4는 한 장에 34.5GB가 남아 32k 세션 3.2개, KV FP8이면 6.4개입니다."**

- **숫자로**: 실험 [2] 표. 70B: FP16 141.2GB → 2장·2.8GB·8,545토큰 / FP8 70.6GB → 1장·1.4GB·4,272토큰 / INT4 37.5GB → 1장·34.5GB·105,267토큰. 405B: 810GB 12장 vs 405GB 6장 vs 215.2GB 3장.
- **문서로**: vLLM `--kv-cache-dtype fp8`(CUDA 11.8+ `fp8_e4m3`)로 KV를 절반으로[^7], `--max-model-len`을 줄이면 그만큼 배치를 늘릴 수 있지만 고객 요구 컨텍스트를 자르는 건 다른 문제. H100 HBM3 80GB·3.35TB/s[^6].
- **한 줄**: *"견적표의 분모는 GPU 메모리가 아니라 (가중치 + KV + 런타임 여유)입니다. 가중치만 보고 '한 장이면 되겠네'라고 하면 배포 첫날 KV OOM이나 배치 1로 끝납니다."*

### 4. "AWQ·GPTQ·SmoothQuant 중 무엇을 추천하고, 보정 데이터는 어떻게 준비합니까?"

**"① 품질이 예민하지 않은 대부분의 H100 고객은 FP8 W8A8을 먼저 추천합니다 — 품질 손실이 가장 작고 H100 FP8 Tensor Core의 연산 이득까지 봅니다. ② 용량이 먼저 터지는 L40S·48GB 환경이나 품질을 더 지켜야 하는 INT4는 AWQ(활성 인지 스케일, 보정 데이터에 덜 과적합)나 GPTQ(marlin 커널) 체크포인트를 씁니다. 실습에서 AWQ는 11.22% → 5.28%였고, GPTQ는 보정 512건에서는 보정 오차만 10.20%로 줄이고 새 입력은 11.33%였습니다 — 보정 추정이 부족하면 보상이 보정 셋에만 맞아떨어집니다. ③ 보정 데이터는 고객 트래픽에서 뽑습니다: 최소 수백~수천 샘플, 최대 컨텍스트까지 포함, 32k 장문·한국어·도메인 용어·드문 슬라이스를 골고루. GPTQ 논문도 128×2,048토큰(26만 토큰)을 보정에 씁니다. ④ 보정 후에는 양자화 전후로 골든셋·슬라이스 회귀를 돌립니다."**

- **비교**: FP8 E4M3(원소별·스케일 없음) — 이상치에 강하고 Tensor Core 이득, 가수 3비트의 거친 입자[^5]. SmoothQuant — 이상치를 활성→가중치로 옮겨 W8A8[^4]. AWQ — 상위 1% 활성 채널 보호, 보정 데이터에 과적합하지 않는 스케일[^2]. GPTQ — 헤시안 근사 2차 보상, 175B ~4 GPU시간, 3~4비트, 3비트에서 RTN 대비 가장 큰 이득[^1].
- **주의**: "양자화 체크포인트를 그대로 받으면 됩니다"라는 말에 그치지 않는다 — **체크포인트를 만든 보정 데이터가 고객 도메인과 같은가**를 묻는다. 다른 도메인 데이터(C4·일반 영어)로 만든 INT4 체크포인트는 한국어 고객 서비스에서 다른 결과를 낼 수 있다.
- **한 줄**: *"첫 카드는 FP8 W8A8, 용량이 이기면 AWQ/GPTQ INT4 + KV FP8. 그리고 보정 데이터가 고객 트래픽을 닮았는지가 알고리즘의 이름보다 중요합니다."*

### ✅ 프로덕션 체크리스트

- [ ] **용량 산수**: `(가중치÷TP) + (KV×B×컨텍스트÷TP) + 1.5GB ≤ GPU메모리×0.9`. KV 바이트/토큰 = `2×층×KV헤드×head_dim×2B`(70B 320KiB, FP8이면 160KiB).
- [ ] **동시 세션 한도**: 고객 p95 컨텍스트 기준으로 남는 자리 ÷ (컨텍스트×KV/토큰)을 계산 — 70B INT4 1장 4k 26세션·32k 3.2세션(KV FP8이면 52·6.4).
- [ ] **포맷**: H100 → FP8 W8A8부터, 품질 예민/용량 한계 → AWQ·GPTQ INT4(g128, marlin 커널). A100은 FP8 불가.
- [ ] **KV 캐시**: `--kv-cache-dtype fp8`(+ `--max-model-len`)으로 동시성 2배. 어텐션 백엔드가 그 dtype을 지원하는지, 보정 스케일이 있는지 확인.
- [ ] **보정 데이터**: 고객 도메인 트래픽에서 수백~수천 샘플, 최대 컨텍스트 포함, 한국어·드문 슬라이스 포함.
- [ ] **품질 게이트**: 도메인 골든셋·인용 일치·거부율 + 슬라이스 회귀(환불·숫자·멀티턴·32k)를 FP16 기준선과 비교, 카나리로 배포.
- [ ] **비용 곡선**: 고객의 배치·컨텍스트로 실측 tok/s·$/1M 토큰을 다시 그린다(가정값 3.8×를 표에 적지 않는다).
- [ ] **알고 계신 것**: W4A16은 연산 이득 0, 큰 배치에서는 FP8 W8A8 또는 Blackwell FP4. P/D 분리·프리픽스 캐시와 함께 조합.
- [ ] **모니터링**: 실제 하드웨어 메모리 사용량, KV 캐시 사용률, 양자화 전후 응답 품질 샘플링, `--gpu-memory-utilization`으로 OOM 여유 확보.

---

## ✅ 한 줄 정리
> LLM 양자화는 "비트를 깎는 일"이 아니라 **용량·대역폭·연산 세 손잡이를 따로 돌리는 일**이다 — 실습에서 같은 INT8도 per-tensor 1.72% vs per-channel 0.68%, INT4 g64 RTN 11.22%가 활성 인지 스케일 하나로 5.28%(top-1 89.6→94.5%)가 됐고, FP8 E4M3은 스케일 없이 2.76%였다. 70B·4k·H100에서 배치 1의 INT4 1장은 FP16 4장 대비 **3.8배**(`$10.63` vs `$40.45`) 쌌지만, 4k 동시 세션 26개가 한도라 배치 32부터는 KV FP8로 52개를 만들고(3.3배), 배치가 더 커지면 **W4A16은 계산 이득이 없어** FP8 W8A8·FP4로 넘어가야 한다. 그리고 70B FP8이 H100 한 장에 "들어가 보이는" 것은 가중치 70.6GB만 본 산수다 — 남는 자리 1.4GB(4,272토큰)를 보면 실전은 TP=2, INT4+KV FP8부터다.

[^1]: Frantar et al., "GPTQ: Accurate Post-Training Quantization for Generative Pre-trained Transformers" (ICLR 2023; arXiv:2210.17323) — approximate second-order one-shot weight quantization, 175B 파라미터를 약 4 GPU시간에 3~4비트로, 보정 데이터는 C4에서 뽑은 128개×2,048토큰, OPT-175B Wiki2 PPL FP16 8.34 / RTN 4비트 10.54 / GPTQ 4비트 8.37 / RTN 3비트 7.3×10³ / GPTQ 3비트 8.68, 고급 GPU(A100) 약 3.25배·A6000 약 4.5배 end-to-end 속도 향상은 메모리 이동 감소에서 나오며 계산 감소는 아니라고 명시 — https://arxiv.org/abs/2210.17323
[^2]: Lin et al., "AWQ: Activation-aware Weight Quantization for On-Device LLM Compression and Acceleration" (MLSys 2024 Best Paper; arXiv:2306.00978) — 가중치는 똑같이 중요하지 않으며 **상위 1%의 활성 채널 가중치를 지켜 주는 것**만으로 양자화 오차가 크게 줄어든다는 관찰, 활성 크기로 찾은 per-channel 스케일(α 그리드 서치), group size 128, Llama-2 7B Wiki2 PPL INT4 g128: FP16 5.47 / RTN 5.73 / GPTQ 5.69 / AWQ 5.60, INT3 g128: RTN 6.66 / GPTQ 6.43 / AWQ 6.24, TinyChat 3배 이상 속도 향상 — https://arxiv.org/abs/2306.00978 ; https://proceedings.mlsys.org/paper_files/paper/2024/file/42a452cbafa9dd64e9ba4aa95cc1ef21-Paper-Conference.pdf
[^3]: Dettmers et al., "LLM.int8(): 8-bit Matrix Multiplication for Transformers at Scale" (NeurIPS 2022; arXiv:2208.07339) — 6.7B 파라미터 부근에서 이상치 특징(outlier features)이 모든 레이어에 나타나며 다른 차원보다 최대 20배 큰 값, 전체 입력 특징의 약 0.1%(전체 변환기에 걸쳐 소수 차원에 집중)를 0으로 두면 top-1 attention 확률이 20% 이상 줄고 validation perplexity가 600~1000% 나빠짐, 이상치 차원만 16비트로 계산하는 mixed-precision decomposition — https://proceedings.neurips.cc/paper_files/paper/2022/file/c3ba4962c05c49636d4c6206a97e9c8a-Paper-Conference.pdf
[^4]: Xiao et al., "SmoothQuant: Accurate and Efficient Post-Training Quantization for Large Language Models" (ICML 2023; arXiv:2211.10438) — 활성 이상치를 가중치 쪽으로 옮기는 채널 단위 스케일링으로 W8A8 양자화를 가능하게 함 — https://arxiv.org/abs/2211.10438
[^5]: Micikevicius et al., "FP8 Formats for Deep Learning" (arXiv:2209.05433) — E4M3(지수 4·가수 3비트, 448까지)와 E5M2(지수 5·가수 2비트) 두 FP8 형식 제안 — https://arxiv.org/abs/2209.05433
[^6]: NVIDIA, "NVIDIA H100 Tensor Core GPU" Datasheet — H100 SXM: HBM3 80GB·3.35TB/s, BF16 Tensor Core 1,979 TFLOPS(스파시티 포함, dense 989), FP8 Tensor Core 3,958 TFLOPS(스파시티 포함, dense 1,979) — https://www.nvidia.com/en-us/data-center/h100/
[^7]: Red Hat, "Red Hat AI Inference Server 3.0 — vLLM server arguments" — `--quantization` 선택 값(awq, gptq, gptq_marlin, awq_marlin, fp8, fbgemm_fp8, compressed-tensors, modelopt, nvfp4, marlin, bitsandbytes, gguf, quark, aqlm 등), `--kv-cache-dtype`(auto/fp8/fp8_e4m3/fp8_e5m2, CUDA 11.8+ `fp8`=`fp8_e4m3`, ROCm `fp8_e4m3`), `--dtype half` AWQ 권장 — https://docs.redhat.com/en/documentation/red_hat_ai_inference_server/3.0/html-single/vllm_server_arguments/index
[^8]: vLLM 소스 `vllm/config/cache.py`(CacheDType: fp8, fp8_e4m3, fp8_e5m2, fp8_inc, fp8_ds_mla, nvfp4, int4_per_token_head 등, `--kv-cache-dtype` 설명), vLLM 엔진 인자와 어텐션 백엔드별 FP8 KV 지원 표(FA2 제외, FA3·FlashInfer·Triton 등), `--kv-cache-dtype-skip-layers` — https://github.com/vllm-project/vllm/blob/main/vllm/config/cache.py
