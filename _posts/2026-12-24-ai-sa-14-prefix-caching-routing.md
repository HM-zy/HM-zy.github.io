---
title: "[AI SA 실전 14] 프리픽스 캐싱과 스티키 라우팅 — 매 턴 16,000토큰을 다시 읽지 않는 법"
date: 2026-12-24 08:00:00 +0900
categories: [Project, AI SA 실전]
tags: [PrefixCaching, KVCache, PromptCaching, ConsistentHashing, vLLM, SGLang, FinOps, TTFT, SolutionArchitect, AI]
image:
  path: /assets/img/posts/2026-12-24-ai-sa-14-prefix-caching-routing.png
  alt: 길게 이어진 파란색 정적 프리픽스 블록 기차 끝에 작은 노란색 동적 질문 큐브가 붙어 있고, 중앙의 프리즘 라우터가 색깔 태그에 맞춰 오른쪽 투명 서버 랙 4대로 요청을 보내 KV 캐시를 재사용하는 3D 아이소메트릭 일러스트
---

*"사내 위키랑 MCP 도구 정의만 프롬프트에 넣어도 16,000토큰이 넘어요. 질문은 50토큰인데 매번 16,000토큰 요금을 다 내고, 첫 글자(TTFT)도 0.4초 넘게 기다려야 하나요?"*

엔터프라이즈 AI를 구축할 때 가장 먼저 부딪히는 비용·지연 벽입니다. [10편 시맨틱 캐시](/posts/ai-sa-10-semantic-cache-isolation/)에서 **비슷한 질문의 최종 답변을 재사용**하는 법을 다뤘다면, 오늘은 질문이 매번 달라도 **앞부분(Prefix)의 연산을 건너뛰는 프리픽스 캐싱(KV Prefix Caching / Prompt Caching)** 을 다룹니다.

핵심은 단순합니다. LLM은 요청이 들어오면 입력 토큰 전체의 Key·Value(KV) 행렬을 계산(Prefill)한 뒤 첫 토큰을 만듭니다. 앞부분 16,000토큰(시스템 프롬프트 + 도구 스키마 + 프로젝트 매뉴얼)이 이전 요청과 똑같다면, **이미 계산해 둔 KV 캐시를 그대로 이어 쓰고 마지막 200토큰만 계산**하면 됩니다. 하지만 실무에서는 두 가지 함정 때문에 캐시 히트율이 0~20%대에 머무르는 경우가 흔합니다.

1. **캐시 버스팅(Cache Busting)**: 시스템 프롬프트 맨 앞에 `현재 시각`이나 `request_id`를 넣어 매번 첫 블록부터 해시가 깨지는 실수
2. **캐시 스래싱(Cache Thrashing)**: 서버는 4대인데 라운드 로빈으로 요청을 흩뿌려, 모든 서버가 모든 고객사를 들고 있으려다 서로를 밀어내는 문제

![길게 이어진 파란색 정적 프리픽스 블록 기차 끝에 작은 노란색 동적 질문 큐브가 붙어 있고, 중앙의 프리즘 라우터가 색깔 태그에 맞춰 오른쪽 투명 서버 랙 4대로 요청을 보내 KV 캐시를 재사용하는 3D 아이소메트릭 일러스트](/assets/img/posts/2026-12-24-ai-sa-14-prefix-caching-routing.png)
_긴 파란색 정적 프리픽스 뒤에 노란색 동적 질문을 붙이고, 프리즘 라우터가 같은 색 태그 요청을 같은 서버 랙으로 보내 KV 캐시를 살린다_

> **이 글에서 하는 일**: 외부 API·GPU 없이 파이썬 3 표준 라이브러리만으로 **사내 40개 프로젝트(각 고정 프리픽스 16,000토큰, 전체 640k 토큰)** · **200개 세션 × 5턴 = 1,000건 요청** · **GPU 워커 4대(워커당 KV 캐시 슬롯 250k 토큰)** 환경을 시뮬레이션합니다.
>
> - **A. 노캐시(No Cache)**: 히트율 **0.0%**, 비용 **$52.200**, 평균 TTFT **433.2ms**
> - **B. 캐시 버스팅(동적 헤더 앞배치)**: 히트율 **0.0%**, 축출(Eviction) 16,000회, 비용 **$52.200**, 평균 TTFT **433.2ms**
> - **C. 정적 프리픽스 + 라운드 로빈(4노드)**: 히트율 **27.4%**, 축출 11,028회, 비용 **$39.316**, 평균 TTFT **353.0ms**
> - **D. 정적 프리픽스 + Prefix-Aware 스티키 라우팅(4노드)**: 히트율 **87.5%**, 축출 **741회**, 비용 **$11.076**(노캐시 대비 **78.8% 절감**), 평균 TTFT **177.3ms**(59.1% 단축)

---

## 🍳 일상 비유: 주방 4곳의 "밑준비(양파 다지기)"

레스토랑 4개 주방이 손님 주문을 받습니다. 메뉴 40종류마다 기본 소스(양파 16kg 다지기 = **16,000토큰 Prefill**)가 같고, 손님마다 마지막 고명(200g = **새 질문**)만 다릅니다. 주방마다 냉장고 크기가 **250kg**으로 제한되어 있습니다.

### 1. B — "주문서 맨 위에 현재 초(sec)를 적어 넣는 실수" (Cache Busting)
레시피 카드 맨 첫 줄에 `주문시각: 08:01:23`을 인쇄합니다. 주방에서는 첫 줄부터 이전 카드와 글자가 다르다고 판단해 **미리 다져 둔 양파를 못 쓰고 매번 16kg을 새로 다집니다**. API로 치면 시스템 프롬프트 맨 위에 `{{now}}`나 `user_id`를 넣은 상태로, 돈과 GPU를 100% 낭비합니다.

### 2. C — "밑준비는 했는데 주문을 1~4번 주방에 번갈아 던지기" (Round Robin)
레시피 맨 앞은 똑같이 고정했습니다. 그런데 홀 매니저(로드밸런서)가 손님 주문을 1→2→3→4번 주방에 순서대로 보냅니다. 각 주방 냉장고는 250kg뿐인데 40개 메뉴(640kg)가 사방으로 다 들어오니, **10번 메뉴를 꺼내 쓰기도 전에 35번 메뉴가 들어와 10번 밑준비를 버리게 됩니다**. 이게 분산 서빙에서 가장 흔한 **캐시 스래싱(Thrashing)** 입니다.

### 3. D — "메뉴별로 담당 주방을 정해 주기" (Prefix-Aware Consistent Hashing)
홀 매니저가 주문서 맨 앞의 메뉴 태그(프리픽스 해시)를 보고 **1~10번 메뉴는 1번 주방, 11~20번 메뉴는 2번 주방**으로만 보냅니다. 이제 주방 1곳이 맡은 메뉴는 10개(160kg)뿐이라 **250kg 냉장고 안에 쏙 들어갑니다**. 밑준비는 하루에 딱 한 번만 하고, 나머지 90% 주문은 마지막 고명만 얹어 0.17초 만에 나갑니다.

---

## 🧱 설계 원칙 2가지: Static-First & Prefix-Aware Routing

### 1) 프롬프트 계층화: 변하지 않는 순서대로 쌓기
KV 캐시는 **앞에서부터 한 글자라도 달라지면 그 뒤는 전부 무효화(Longest Common Prefix)** 됩니다. 따라서 프롬프트는 반드시 변동 빈도가 낮은 순서대로 배치해야 합니다.

| 계층 | 내용 | 변동 빈도 | 배치 위치 |
|---|---|---|---|
| **1. System & Tools** | 페르소나, 출력 규칙, MCP 도구 JSON 스키마 | 배포 시 변경 | **최상단 (0~)** |
| **2. Tenant / KB** | 프로젝트 매뉴얼, 사내 규정, 고정 Few-shot | 시간/일 단위 | **상단** |
| **3. Session History** | 턴마다 뒤에 이어 붙는 이전 대화 (수정 금지) | 턴 단위 append | **중단** |
| **4. Dynamic Context** | `현재 시각`, `user_id`, 매 턴 바뀌는 RAG 검색 청크, 새 질문 | 매 요청 변경 | **최하단 (꼬리)** |

> **주의할 점**: RAG 검색 결과를 매 턴 유사도 순으로 정렬해 상단에 넣으면 순서가 바뀔 때마다 프리픽스가 깨집니다. 고정된 매뉴얼은 2번 계층에 두고, 매 턴 바뀌는 검색 청크는 반드시 4번 계층(사용자 질문 직전)에 넣어야 합니다.

### 2) 10편 시맨틱 캐시와 무엇이 다를까?
- **시맨틱 캐시(10편)**: "연차 신청 방법 알려줘" ↔ "휴가 어떻게 써?"처럼 **질문 의도가 같을 때** LLM 호출 자체를 0원으로 건너뜁니다.
- **프리픽스 캐싱(오늘)**: 매 턴 질문이 완전히 달라도(예: 1턴 계약서 검토 → 2턴 위약금 조항 수정 → 3턴 영문 메일 초안) **앞쪽 16,000토큰의 KV 연산을 90% 할인**받습니다. 둘을 앞뒤로 붙이면 중복 FAQ는 시맨틱 캐시가 막고, 나머지 신규/멀티턴 질의는 프리픽스 캐시가 방어합니다.

---

## 💻 5분 파이썬 실습: 4가지 전략 시뮬레이션

외부 패키지 없이 파이썬 3 표준 라이브러리만으로 40개 프로젝트 × 200개 세션 × 5턴(총 1,000건) 트래픽을 돌려 **캐시 히트율, 축출(Eviction) 횟수, API 비용, 평균/p95 TTFT**를 비교합니다.

```python
import hashlib
import random
from collections import OrderedDict

random.seed(42)

NUM_WORKERS = 4
MAX_BLOCKS_PER_WORKER = 250   # 워커당 250k 토큰 KV 캐시 슬롯 (전체 4대 = 1,000k)
NUM_PROJECTS = 40             # 사내 40개 프로젝트 (정적 프리픽스 합계 640k > 단일 워커 250k)
BASE_TOKENS = 16000           # 프로젝트당 고정 시스템프롬프트 + 도구 + 매뉴얼 (16k)
COST_PER_1M_PREFILL = 3.00    # $3.00 / 1M uncached input tokens
COST_PER_1M_CACHED = 0.30     # $0.30 / 1M cached read tokens (90% 할인)
BASE_OVERHEAD_MS = 120.0
PREFILL_MS_PER_1K = 18.0
CACHE_READ_MS_PER_1K = 1.2

# 200개 세션(프로젝트당 5개), 각 5턴 = 총 1,000 요청
sessions = [{"id": s, "proj": s % NUM_PROJECTS} for s in range(200)]
requests = []
for turn in range(5):
    shuffled = sessions[:]
    random.shuffle(shuffled)
    for s in shuffled:
        requests.append((s["id"], s["proj"], turn))


def simulate(mode: str) -> None:
    worker_caches = [OrderedDict() for _ in range(NUM_WORKERS)]
    total_input_tokens = 0
    total_cached_tokens = 0
    evictions = 0
    ttfts = []

    for idx, (s_id, proj, turn) in enumerate(requests):
        hist_tokens = turn * 600
        query_tokens = 200
        req_total = BASE_TOKENS + hist_tokens + query_tokens
        total_input_tokens += req_total

        if mode == "no_cache":
            blocks = []
        elif mode == "cache_busting":
            # 안티패턴: 맨 앞 블록에 timestamp/request_id가 들어가 매번 해시 불일치
            blocks = [f"bust:{idx}:{b}" for b in range(req_total // 1000)]
        else:
            # 정적 프리픽스(Static-first) + 세션 이력(Dynamic-last)
            blocks = [f"proj:{proj}:b{b}" for b in range(BASE_TOKENS // 1000)]
            for hb in range(hist_tokens // 1000):
                blocks.append(f"sess:{s_id}:hb{hb}")

        # 워커 라우팅
        if mode in ("no_cache", "cache_busting", "round_robin"):
            w = idx % NUM_WORKERS
        else:
            # Prefix-Aware Consistent Hashing
            route_key = f"proj:{proj}"
            w = int(hashlib.md5(route_key.encode()).hexdigest(), 16) % NUM_WORKERS

        cache = worker_caches[w]
        hit_blocks = 0
        if mode != "no_cache":
            for b in blocks:
                if b in cache:
                    hit_blocks += 1
                    cache.move_to_end(b)
                else:
                    break  # 한 번 끊기면 뒤쪽 프리픽스는 전부 재계산
            for b in blocks:
                if b in cache:
                    cache.move_to_end(b)
                else:
                    cache[b] = True
                    if len(cache) > MAX_BLOCKS_PER_WORKER:
                        cache.popitem(last=False)
                        evictions += 1

        cached_tok = hit_blocks * 1000
        uncached_tok = req_total - cached_tok
        total_cached_tokens += cached_tok

        ttft = (
            BASE_OVERHEAD_MS
            + (uncached_tok / 1000.0) * PREFILL_MS_PER_1K
            + (cached_tok / 1000.0) * CACHE_READ_MS_PER_1K
        )
        ttfts.append(ttft)

    uncached_total = total_input_tokens - total_cached_tokens
    cost = (uncached_total / 1e6) * COST_PER_1M_PREFILL + (
        total_cached_tokens / 1e6
    ) * COST_PER_1M_CACHED
    hit_rate = (total_cached_tokens / total_input_tokens) * 100
    ttfts_sorted = sorted(ttfts)
    avg_ttft = sum(ttfts) / len(ttfts)
    p95_ttft = ttfts_sorted[int(len(ttfts) * 0.95)]
    print(
        f"{mode:15s} | hit={hit_rate:5.1f}% | evict={evictions:5d} "
        f"| cost=${cost:6.3f} | avg_TTFT={avg_ttft:5.1f}ms | p95_TTFT={p95_ttft:5.1f}ms"
    )


if __name__ == "__main__":
    for m in ["no_cache", "cache_busting", "round_robin", "prefix_aware"]:
        simulate(m)
```

### 실행 결과 비교

```text
no_cache        | hit=  0.0% | evict=    0 | cost=$52.200 | avg_TTFT=433.2ms | p95_TTFT=454.8ms
cache_busting   | hit=  0.0% | evict=16000 | cost=$52.200 | avg_TTFT=433.2ms | p95_TTFT=454.8ms
round_robin     | hit= 27.4% | evict=11028 | cost=$39.316 | avg_TTFT=353.0ms | p95_TTFT=454.8ms
prefix_aware    | hit= 87.5% | evict=  741 | cost=$11.076 | avg_TTFT=177.3ms | p95_TTFT=411.6ms
```

| 전략 | 캐시 히트율 | 캐시 축출(Evict) | 1,000건 비용 | 평균 TTFT |
|---|---:|---:|---:|---:|
| **A. 노캐시** | 0.0% | 0 | $52.200 | 433.2ms |
| **B. 캐시 버스팅 (동적 헤더)** | 0.0% | 16,000 | $52.200 | 433.2ms |
| **C. 정적 프리픽스 + 라운드 로빈** | 27.4% | 11,028 | $39.316 | 353.0ms |
| **D. 정적 프리픽스 + 스티키 라우팅** | **87.5%** | **741** | **$11.076** | **177.3ms** |

라운드 로빈(C)에서는 40개 프로젝트가 워커 4대를 모두 훑고 지나가면서 **11,028번이나 캐시가 밀려나(Eviction)** 히트율이 27.4%에 그쳤습니다. 반면 `prefix_aware`(D)에서는 각 워커가 담당 프로젝트(약 10개)만 붙들고 있어 캐시 축출이 1/15로 줄고, **비용은 78.8%($52.20 → $11.08), 평균 TTFT는 59.1%(433ms → 177ms)** 내려갑니다.

---

## 🎯 SA 면접 방어 포인트 3가지

### 1. "우리 회사는 매 요청마다 유저 정보와 현재 시각을 넣어야 하는데요?"
**"넣되, 위치만 맨 뒤로 내리시면 됩니다."**
정적 영역(시스템 지침·도구 스키마·고정 사내 규정)을 최상단에 두고, `Current Time: 2026-12-24 08:00`, `User Role: Sales`, 동적 RAG 검색 청크는 **사용자 메시지 바로 위(꼬리)** 로 내리면 앞쪽 90% 토큰의 KV 캐시가 그대로 살아납니다.

### 2. "특정 부서(대형 테넌트)로 트래픽이 몰리면 1번 서버만 터지지 않나요?"
**Bounded-Load Consistent Hashing** 으로 방어합니다.
기본은 프리픽스 해시로 1번 서버에 붙이되, 1번 서버의 대기 큐나 활성 요청이 평균의 일정 배수(예: 1.25배)를 넘으면 해시 링의 다음 예비 서버로 넘깁니다([08편 공정 큐잉·멀티테넌트 게이트웨이](/posts/ai-sa-08-multitenant-gateway-fairness/)와 결합). 캐시 히트율을 일부 양보하더라도 Tail Latency(p95/p99) 폭발을 막는 게 운영의 정석입니다.

### 3. "자체 호스팅(vLLM / SGLang)에서도 똑같이 되나요?"
네, 오픈소스 서빙 엔진도 모두 지원합니다.
- **vLLM**: `--enable-prefix-caching` (Automatic Prefix Caching, PagedAttention 블록 해시 재사용)
- **SGLang**: **RadixAttention** (기수 트리 구조로 멀티턴 대화와 공통 프리픽스 자동 공유)
- **라우터 계층**: Kubernetes 환경이라면 **vLLM Production Stack**이나 **LLM-d / Envoy AI Gateway**처럼 Prefix-aware 라우팅을 지원하는 게이트웨이를 앞단에 두어야 다중 파드에서도 히트율이 유지됩니다.

---

## ✅ 한 줄 정리
> 프리픽스 캐싱은 **API 옵션을 켜는 것만으로 끝나지 않는다**. **정적 요소 앞배치(Static-first)** 로 해시가 깨지지 않게 만들고, **Prefix-Aware 스티키 라우팅** 으로 같은 요청이 같은 GPU 메모리를 만나게 해야 80% 이상의 비용·지연 절감이 실제로 나타난다.
