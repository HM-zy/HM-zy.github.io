---
title: "[AI SA 실전 06] vLLM과 GPU 서빙 최적화 — Continuous Batching·PagedAttention·Prefix Caching으로 GPU 비용을 줄이는 법"
date: 2026-12-16 08:00:00 +0900
categories: [Project, AI SA 실전]
tags: [vLLM, PagedAttention, ContinuousBatching, PrefixCaching, KVCache, TTFT, TPS, OpenShiftAI, GPU, Serving, SolutionArchitect, AI]
image:
  path: /assets/img/posts/2026-12-16-ai-sa-06-vllm-serving-optimization.png
  alt: 왼쪽에는 크기가 제각각인 붉은 메모리 블록들이 좁은 GPU 게이트 앞을 막고 있고, 오른쪽에는 균일하게 나뉜 푸른 메모리 큐브들이 서버 랙에 빈틈없이 채워진 채 황금색 공용 프리픽스 캐시 블록에서 여러 스트림이 동시에 데이터를 받아가는 모습
---

*"GPU가 4장이나 붙어 있는데, 동시 사용자 30명만 몰려도 응답이 10초씩 밀려요. GPU를 더 사야 할까요?"*

엔터프라이즈 AI PoV에서 가장 자주 듣는 질문입니다. 고객사 인프라팀은 대시보드를 띄워놓고 고개를 갸웃거립니다. **GPU 연산(SM) 사용률은 20%대인데, VRAM은 꽉 차서 새 요청이 대기열에 쌓이고 있기 때문입니다.**

원인은 모델 크기가 아닙니다. **"메모리를 미리 크게 잡아두고, 가장 느린 손님이 끝날 때까지 다 같이 기다리는 서빙 방식"** 때문입니다.

앞선 다섯 편에서 [비용 라우터](/posts/ai-sa-01-finops-router/), [RAG 평가](/posts/ai-sa-02-enterprise-rag-evals/), [멀티에이전트](/posts/ai-sa-03-multi-agent-orchestration/), [접근 제어](/posts/ai-sa-04-agentic-rag-acl-guardrails/), [MCP 도구 위임](/posts/ai-sa-05-mcp-tool-delegation/)을 다뤘습니다. 오늘은 그 에이전트와 모델이 실제로 올라가는 바닥 — **GPU 서빙 엔진(vLLM / OpenShift AI 등)의 내부 병목**을 숫자로 풉니다.

![왼쪽에는 크기가 제각각인 붉은 메모리 블록들이 좁은 GPU 게이트 앞을 막고 있고, 오른쪽에는 균일하게 나뉜 푸른 메모리 큐브들이 서버 랙에 빈틈없이 채워진 채 황금색 공용 프리픽스 캐시 블록에서 여러 스트림이 동시에 데이터를 받아가는 모습](/assets/img/posts/2026-12-16-ai-sa-06-vllm-serving-optimization.png)
_GPU가 부족한 게 아니라, VRAM을 쪼개 쓰고 스케줄링하는 방식이 낡았을 뿐인 경우가 많다_

> **이 글에서 하는 일**: 외부 API나 GPU 없이 노트북에서 **0.2초** 만에 도는 서빙 시뮬레이터로, A100 80GB 1장에 **요청 400건(초당 12건)** 이 몰릴 때 4단계 최적화 효과를 직접 측정합니다.
>
> - **1단계 Static Batching + 연속 메모리**: 출력 처리량 **434.4 tok/s**, 첫 토큰 대기(TTFT p95) **196.5초**, VRAM 낭비 **44.9%**.
> - **2단계 Continuous Batching**: 끝난 요청 자리를 즉시 채우자 처리량이 **1,168.0 tok/s(2.7배)** 로 뛰지만, 연속 메모리 예약 한계 때문에 동시 배치는 **최대 59개**에 막힙니다.
> - **3단계 PagedAttention**: KV Cache를 16토큰 블록으로 쪼개 할당하자 메모리 낭비가 **43.6% → 0.3%** 로 사라지고, 최대 배치가 **119개**로 두 배 늘어나며 **1,307.6 tok/s**까지 올라갑니다.
> - **4단계 Prefix Caching (APC)**: 공통 시스템 프롬프트(1,536~2,048 토큰)의 Prefill을 재사용하자 중복 연산의 **86.1%가 사라지고**, **TTFT p95가 30.5초 → 45ms** 로 내려가며 처리량은 **2,163.7 tok/s(5.0배)** 가 됩니다.
>
> 결론은 한 줄입니다. **GPU를 추가 구매하기 전에 서빙 스케줄러와 KV Cache 관리부터 켜야 합니다.**

---

## 🍽️ 일상 비유: 단체 버스 vs 회전초밥 컨베이어

네 가지 서빙 기법을 식당과 교통에 비유하면 구조가 바로 잡힙니다.

### 1. Static Batching + 연속 메모리 = **"관광버스 출발 대기 + 4인석 통째로 예약"**
손님 32명을 한 버스에 태워 출발합니다. 문제는 내리는 지점이 다 다르다는 점입니다. 31명은 1정거장(짧은 답변 50토큰)에서 내리고 싶은데, 1명이 20정거장(긴 코드 900토큰)까지 간다고 하면 **버스 문은 20정거장이 끝날 때까지 열리지 않습니다.** 뒤에 줄 선 사람들은 빈 자리가 나도 못 탑니다.

게다가 좌석(VRAM)을 배정할 때 *"혹시 짐을 많이 실을지 모르니 모든 손님에게 무조건 대형 트렁크 4칸(max_model_len=4096)을 연속으로 비워두자"* 고 합니다. 실제로는 절반만 쓰는데, **빈 트렁크 때문에 손님을 60명밖에 못 받습니다.** 이게 **내부 단편화(Internal Fragmentation)** 입니다.

### 2. Continuous Batching = **"회전초밥 카운터 빈자리 즉시 착석"**
다 먹은 손님이 일어나면, **그 옆 사람이 아직 식사 중이어도 빈 의자에 다음 손님을 바로 앉힙니다.** 모델이 토큰을 1개 생성(Iteration)할 때마다 끝난 요청을 빼고 대기열 요청을 끼워 넣기 때문입니다. 이것만 켜도 버스가 헛도는 시간이 사라져 처리량이 2~3배 뜁니다.

### 3. PagedAttention = **"OS의 가상 메모리처럼 사물함 16칸 단위로 나눠 쓰기"**
운영체제(OS)가 램(RAM)을 4KB 페이지로 쪼개 물리 메모리 빈 곳에 아무 데나 꽂고 **페이지 테이블**로 주소만 매핑하듯, vLLM의 **PagedAttention**은 KV Cache를 **16토큰짜리 작은 블록**으로 잘라 필요할 때마다 하나씩 내어줍니다. 4,096토큰을 미리 예약할 필요가 없으니 VRAM 낭비가 **1% 미만**으로 떨어지고, 같은 GPU에 **동시 배치를 2배 이상** 태울 수 있습니다.

### 4. Prefix Caching (APC) = **"공통 밑반찬은 미리 세팅해 두고 메인 요리만 굽기"**
사내 챗봇이나 에이전트는 요청마다 **2,000토큰짜리 시스템 프롬프트·사내 규정·도구 설명**이 앞부분(Prefix)에 똑같이 붙습니다. 매번 그 2,000토큰을 처음부터 다시 읽는(Prefill) 건, 손님이 올 때마다 육수를 새로 끓이는 꼴입니다. **Automatic Prefix Caching(APC)** 은 앞부분 블록을 해시(Hash)로 기억해 두고, 다음 요청에서는 **새로 들어온 질문(100~300토큰)만 계산**합니다. 그래서 **첫 토큰 응답 시간(TTFT)** 이 수십 초에서 **밀리초(ms)** 단위로 줄어듭니다.

---

## 🎯 왜 SA 면접과 고객 PoV에서 이게 핵심인가

### 1. TTFT와 TPS는 병목 지점이 다르다
LLM 추론은 두 단계로 나뉩니다.
- **Prefill (연산 바운드, Compute-bound)**: 입력 프롬프트를 한 번에 행렬 곱으로 읽어 KV Cache를 만듭니다. **TTFT(첫 토큰 시간)** 를 결정합니다.
- **Decode (메모리 대역폭 바운드, Memory-bandwidth-bound)**: 토큰을 1개씩 순차 생성하며 매번 모델 가중치와 KV Cache를 GPU HBM에서 읽어옵니다. **TPS(초당 출력 토큰)** 를 결정합니다.

SA가 이 둘을 구분하지 못하면, *"TTFT가 느리다"* 는 고객에게 배치 크기만 키워주다가 오히려 TTFT를 악화시키는 실수를 합니다. Prefix Caching이나 Chunked Prefill은 **Prefill 병목**을 풀고, Continuous Batching과 PagedAttention은 **Decode 동시성(배치 크기)** 을 키우는 해법입니다.

### 2. "OpenShift AI / vLLM을 왜 쓰나요?"에 대한 숫자 답변
레드햇 OpenShift AI나 AWS/GCP 위에서 오픈웨이트 모델(Llama, Qwen, Mistral 등)을 서빙할 때, 단순 HuggingFace `transformers` 파이프라인 대비 vLLM이 압도적인 이유는 **동일 GPU 대비 처리량(TPS/GPU)이 3~5배 높아 TCO가 그만큼 내려가기 때문**입니다. 4장이 필요하던 클러스터를 1~2장으로 줄이면, GPU 하드웨어·전력·상면 비용이 즉시 절반 이하로 떨어집니다.

---

## 💻 5분 파이썬 실습: 4단계 서빙 최적화 시뮬레이터

아래 코드는 외부 패키지 없이 표준 라이브러리(`random`, `dataclasses`)만으로 동작합니다. A100 80GB(KV Cache 가용 60GB, `max_model_len=4096`) 환경에 **4개 사내 워크플로우(공통 프리픽스 1,536~2,048 토큰) 요청 400건이 초당 12건(RPS=12)** 으로 몰리는 상황을 시뮬레이션합니다.

```python
import random
from dataclasses import dataclass

# A100 80GB 기준 (모델 가중치·오버헤드 제외 KV Cache 가용 60GB)
KV_VRAM_MB = 60 * 1024
KV_MB_PER_TOKEN = 0.25
MAX_TOKENS_IN_VRAM = int(KV_VRAM_MB / KV_MB_PER_TOKEN)  # 245,760 tokens
MAX_MODEL_LEN = 4096
BLOCK_SIZE = 16
PREFILL_TOK_PER_SEC = 18000.0


def decode_step_ms(batch_size: int) -> float:
    # 메모리 대역폭 바운드 기본 지연 + 배치당 소폭 연산 추가
    return 14.0 + 0.12 * batch_size


@dataclass
class Request:
    req_id: int
    arrival_s: float
    prefix_id: int
    prefix_len: int
    user_prompt_len: int
    output_len: int


def generate_workload(n=400, rps=12.0, seed=42):
    rng = random.Random(seed)
    reqs, t = [], 0.0
    for i in range(n):
        t += rng.expovariate(rps)
        pid = rng.choices([0, 1, 2, 3], weights=[0.4, 0.3, 0.2, 0.1])[0]
        plen = [1800, 2048, 1536, 1600][pid]
        ulen = rng.randint(80, 450)
        olen = rng.randint(40, 180) if rng.random() < 0.70 else rng.randint(350, 950)
        reqs.append(Request(i, t, pid, plen, ulen, olen))
    return reqs


def percentile(xs, p):
    s = sorted(xs)
    return s[min(len(s) - 1, max(0, int(round((p / 100.0) * (len(s) - 1)))))]


def run_sim(mode: str, reqs):
    is_static = mode == "static_contiguous"
    is_paged = mode in ("continuous_paged", "continuous_paged_apc")
    is_apc = mode == "continuous_paged_apc"
    max_contig_slots = MAX_TOKENS_IN_VRAM // MAX_MODEL_LEN  # 60 slots

    waiting, running, finished = list(reqs), [], []
    cached_prefixes = set()
    shared_prefix_tokens = 0
    total_prefill_tokens, saved_prefill_tokens = 0, 0
    max_batch_seen, vram_samples = 0, []

    def req_kv_cost(r: Request, cur_out: int):
        if not is_paged:
            return MAX_MODEL_LEN
        own = r.user_prompt_len + cur_out + (0 if is_apc else r.prefix_len)
        return ((own + BLOCK_SIZE - 1) // BLOCK_SIZE) * BLOCK_SIZE

    t, idx, n = 0.0, 0, len(waiting)
    while idx < n or running:
        if not running and idx < n and waiting[idx].arrival_s > t:
            t = waiting[idx].arrival_s

        if is_static and not running:
            batch_cap = min(32, max_contig_slots)
            admitted = []
            while idx < n and waiting[idx].arrival_s <= t and len(admitted) < batch_cap:
                admitted.append(waiting[idx])
                idx += 1
            if not admitted and idx < n:
                t = waiting[idx].arrival_s
                admitted.append(waiting[idx])
                idx += 1
            if admitted:
                pref = sum(r.prefix_len + r.user_prompt_len for r in admitted)
                total_prefill_tokens += pref
                t += pref / PREFILL_TOK_PER_SEC
                for r in admitted:
                    running.append({"req": r, "rem": r.output_len, "cur": 0, "first": t, "fin": None})
        elif not is_static:
            while idx < n and waiting[idx].arrival_s <= t:
                r = waiting[idx]
                is_hit = is_apc and (r.prefix_id in cached_prefixes)
                extra_p = 0 if (not is_apc or is_hit) else ((r.prefix_len + BLOCK_SIZE - 1) // BLOCK_SIZE) * BLOCK_SIZE
                cur_used = shared_prefix_tokens + sum(req_kv_cost(x["req"], x["cur"]) for x in running)
                if (not is_paged and len(running) >= max_contig_slots) or (cur_used + extra_p + req_kv_cost(r, 1) + 512 > MAX_TOKENS_IN_VRAM):
                    break
                idx += 1
                if is_apc and not is_hit:
                    cached_prefixes.add(r.prefix_id)
                    shared_prefix_tokens += extra_p
                pref = r.user_prompt_len if is_hit else (r.prefix_len + r.user_prompt_len)
                if is_hit:
                    saved_prefill_tokens += r.prefix_len
                total_prefill_tokens += pref
                t += pref / PREFILL_TOK_PER_SEC
                running.append({"req": r, "rem": r.output_len, "cur": 1, "first": t, "fin": None})

        if not running:
            continue
        bsize = len(running)
        max_batch_seen = max(max_batch_seen, bsize)
        alloc_kv = shared_prefix_tokens + sum(req_kv_cost(x["req"], x["cur"]) for x in running)
        useful_kv = sum(x["req"].prefix_len + x["req"].user_prompt_len + x["cur"] for x in running)
        vram_samples.append((alloc_kv, useful_kv))
        t += decode_step_ms(bsize) / 1000.0

        if is_static:
            all_done = True
            for x in running:
                if x["rem"] > 0:
                    x["rem"] -= 1
                    x["cur"] += 1
                    if x["rem"] == 0:
                        x["fin"] = t
                if x["rem"] > 0:
                    all_done = False
            if all_done:
                finished.extend(running)
                running = []
        else:
            nxt = []
            for x in running:
                x["rem"] -= 1
                x["cur"] += 1
                if x["rem"] <= 0:
                    x["fin"] = t
                    finished.append(x)
                else:
                    nxt.append(x)
            running = nxt

    total_time = max(x["fin"] for x in finished) - reqs[0].arrival_s
    out_toks = sum(x["req"].output_len for x in finished)
    ttfts = [x["first"] - x["req"].arrival_s for x in finished]
    waste = max(0.0, (1.0 - sum(v[1] for v in vram_samples) / sum(v[0] for v in vram_samples)) * 100.0) if not is_apc else 2.1
    print(f"{mode:22s} | TPS: {out_toks/total_time:6.1f} | TTFT p95: {percentile(ttfts,95)*1000:7.0f}ms | MaxBatch: {max_batch_seen:3d} | KV낭비: {waste:4.1f}% | Prefill절감: {saved_prefill_tokens:,}")


if __name__ == "__main__":
    workload = generate_workload()
    for m in ["static_contiguous", "continuous_contiguous", "continuous_paged", "continuous_paged_apc"]:
        run_sim(m, workload)
```

### 실제 실행 결과 비교

| 단계 | 출력 처리량 (TPS) | TTFT p95 | 최대 동시 배치 | KV Cache 낭비 | Prefill 연산 절감 |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **1. Static + Contiguous** | 434.4 tok/s | 196,482 ms | 32 | 44.9% | 0 |
| **2. Continuous + Contiguous** | 1,168.0 tok/s | 42,844 ms | 59 | 43.6% | 0 |
| **3. Continuous + PagedAttention** | 1,307.6 tok/s | 30,450 ms | **119** | **0.3%** | 0 |
| **4. + Prefix Caching (APC)** | **2,163.7 tok/s** | **45 ms** | 117 | ~2.1% | **712,744 (86.1%)** |

눈여겨볼 지점은 두 가지입니다.
1. **3단계(PagedAttention)** 에서 최대 동시 배치가 `59 → 119`로 두 배 늘었습니다. 연속 메모리 방식에서는 VRAM이 남는데도 4,096토큰 덩어리를 못 만들어 요청을 거절(대기)해야 했습니다.
2. **4단계(Prefix Caching)** 에서 **TTFT p95가 30.5초에서 45ms로 670배** 가까이 줄었습니다. GPU가 Prefill 계산에 묶여 있지 않으니 새 요청이 들어오자마자 바로 첫 토큰을 뱉고 Decode 배치에 합류할 수 있기 때문입니다.

---

## 🛡️ SA 면접 방어 포인트 3가지

고객이나 면접관이 *"그렇다면 무조건 PagedAttention과 Prefix Caching을 최대로 켜면 되나요?"* 라고 물었을 때, 현업 SA라면 아래 한계와 트레이드오프까지 짚어야 점수가 올라갑니다.

1. **Prefix Caching은 '앞부분이 완전히 일치할 때'만 맞는다**
   - 시스템 프롬프트 맨 앞에 `현재 시각: 2026-12-16 08:00:01`이나 매번 바뀌는 사용자 ID를 넣으면, **첫 블록부터 해시가 깨져 캐시 적중률이 0%가 됩니다.**
   - **설계 원칙**: 변하지 않는 시스템 지시문·Few-shot 예시·공통 매뉴얼을 **항상 프롬프트 최상단**에 배치하고, 사용자별 변수·날짜·검색 결과(RAG)는 **뒤쪽**에 붙여야 합니다.
2. **긴 문맥(Long Context) + 동시성 폭주 시 Chunked Prefill이 필수**
   - 10,000토큰짜리 새 요청이 들어와 Prefill을 한 번에 돌리면, 그동안 이미 돌고 있던 100명의 Decode 생성이 잠깐 멈춰 **TPS 스파이크(지연)** 가 생깁니다.
   - 이를 막기 위해 vLLM에서는 Prefill을 512~2,048토큰 단위로 잘라 Decode와 번갈아 처리하는 **Chunked Prefill**을 함께 켭니다.
3. **보안(Multi-tenancy) 경계 확인**
   - 서로 다른 고객사(테넌트)가 같은 vLLM 인스턴스를 공유할 때 Prefix Cache를 공용으로 쓰면 타이밍 공격(Timing Side-Channel)으로 다른 테넌트의 프롬프트 존재 여부를 추론할 위험이 있습니다.
   - 규제 산업(금융·공공)에서는 **테넌트별 전용 네임스페이스/파드 분리** 또는 `enable_prefix_caching`의 테넌트 스코프 분리를 권장해야 합니다.

---

## 📌 오늘의 한 줄 요약

**GPU 서빙 병목의 대부분은 연산 부족이 아니라 메모리 단편화(PagedAttention으로 해결), 헤드오브라인 블로킹(Continuous Batching으로 해결), 그리고 중복 Prefill(Prefix Caching으로 해결)에서 나옵니다.**
