---
title: "[AI SA 실전 10] 시맨틱 캐시(Semantic Cache) 설계 — '비슷한 질문'을 재사용할 때 절대 틀리지 않는 법"
date: 2026-12-20 08:00:00 +0900
categories: [Project, AI SA 실전]
tags: [SemanticCache, FinOps, MultiTenancy, Embeddings, CacheInvalidation, LLMOps, SolutionArchitect, AI]
image:
  path: /assets/img/posts/2026-12-20-ai-sa-10-semantic-cache-isolation.png
  alt: 질문 큐브들이 돋보기와 지문 스캐너가 달린 투명 검사 게이트를 통과해 청록·보라·산호색의 잠금장치 달린 테넌트별 서랍에 나뉘어 들어가고, 조건이 맞지 않는 빨간 큐브 하나는 게이트 앞에서 튕겨 나가는 3D 일러스트
---

*"비슷한 질문이니까 캐시에서 바로 꺼내 줬는데… '환불 가능해요?'에 '환불 불가합니다'가 나갔고, A사 고객에게 B사 약관이 나갔습니다."*

시맨틱 캐시(Semantic Cache)는 LLM 비용과 지연을 한 번에 줄이는 가장 손쉬운 카드입니다. 질문 임베딩을 벡터 DB에 넣고, 코사인 유사도가 임계값(흔히 0.90)을 넘으면 LLM을 부르지 않고 저장된 답을 돌려줍니다. "환불 가능해요?"와 "환불 받을 수 있나요?"는 같은 답이니까요 — 비슷한 질문은 같은 답이라는 전제만 맞다면 말이죠.

문제는 이 전제가 깨지는 순간이 생각보다 사소하다는 데 있습니다. **"환불 가능해요?"와 "환불 안 되나요?"는 0.913만큼 비슷하고, "환불 7일 이내 가능한가요?"와 "환불 30일 이내 받을 수 있나요?"는 0.982만큼 비슷합니다.** 그리고 "환불 가능해요?"라는 *같은 문장*을 A사 고객과 B사 고객이 물으면 유사도는 1.000입니다. 이 셋을 임계값 하나로 구분할 방법은 없습니다.

앞선 편들에서 [01편 FinOps 라우터](/posts/ai-sa-01-finops-router/)로 모델 호출 비용을 줄이고, [04편 ACL RAG](/posts/ai-sa-04-agentic-rag-acl-guardrails/)로 검색 권한을 지키고, [08편 멀티테넌트 게이트웨이](/posts/ai-sa-08-multitenant-gateway-fairness/)로 트래픽을 격리했다면, 오늘은 그 앞단에 붙는 **가장 싸고 가장 위험한 부품, 시맨틱 캐시**를 안전하게 설계하는 법을 다룹니다.

![질문 큐브들이 돋보기와 지문 스캐너가 달린 투명 검사 게이트를 통과해 청록·보라·산호색의 잠금장치 달린 테넌트별 서랍에 나뉘어 들어가고, 조건이 맞지 않는 빨간 큐브 하나는 게이트 앞에서 튕겨 나가는 3D 일러스트](/assets/img/posts/2026-12-20-ai-sa-10-semantic-cache-isolation.png)
_비슷해 보인다고 아무 서랍에나 넣으면 안 된다 — 테넌트별 자물쇠·슬롯 지문 검사·유효기간 도장이 함께 걸려야 '빠른 캐시'가 '틀리지 않는 캐시'가 된다_

> **이 글에서 하는 일**: 외부 API 없이 파이썬 표준 라이브러리만으로 **400건의 고객지원 트래픽**(흔한 질문 패러프레이즈 + 숫자·부정어·기한·제품명이 다른 함정 질의 + 타 테넌트·타 역할 동일 질의 + 정책 버전 개정)을 흘려보내는 시맨틱 캐시 격리 시뮬레이터를 돌립니다. 세 가지 전략의 실제 실행 결과입니다.
>
> - **A. 캐시 없음**: 적중률 **0.0%**, LLM 호출 400건, 비용 **$2.400**, 평균 지연 **1,188.1ms**.
> - **B. 전역 나이브 코사인 캐시(≥0.90)**: 적중률 **98.5%**·비용 **$0.040**(절감 **98.3%**)로 보이지만 — 전체 요청의 **85.2%**(341건)가 오답이고, 그중 **66.0%**(264건)는 타 테넌트·타 역할 응답이 그대로 나간 유출입니다. 오히트 내역은 타 테넌트 254건 · 같은 테넌트 슬롯/부정어 35건 · 역할 불일치 10건 · 구버전(v1) 잔존 42건. **정확한 적중은 400건 중 53건(13.3%)뿐입니다.**
> - **C. 격리+지문 가드(≥0.95, TTL 120요청)**: 적중률 **66.5%**, 오히트 **0.0%**·유출 **0.0%**, LLM 호출 **134건**, 비용 **$0.808**(절감 **66.3%**), 평균 지연 **442.8ms**(A 대비 **62.7%** 단축).
> - **임계값 민감도**: B의 임계값만 0.90 → 0.95 → 0.99로 올려도 오히트율은 **85.2% → 84.2% → 84.2%**로 거의 줄지 않습니다.

---

## 🍳 일상 비유: 도서관 사서와 '라벨 없는 서랍'

동네 도서관 사서(LLM)에게 하루에 400건의 질문이 들어옵니다. 사서는 질문마다 서고 깊숙이 들어가 답이 적힌 책을 새로 가져옵니다 — 정확하지만 질문 하나에 1.2초, 0.6센트(오늘 실습 기준 $0.006)가 듭니다. 그래서 사서는 카운터 옆에 **빠른 서랍**을 하나 두기로 합니다. 질문이 오면 "전에 비슷한 걸 본 것 같은데" 하고 서랍에서 책을 꺼내주는 캐시입니다.

### 1. 서랍 없음(A) — 매번 서고로
틀릴 일은 없지만 느리고 비쌉니다.

### 2. 라벨 없는 서랍(B) — "비슷해 보이면 같은 책"
첫 손님이 "환불 가능해요?"라고 묻자 사서는 '환불 안내' 책을 서랍에 넣습니다. 그다음 손님이 "환불 안 되나요?"라고 물어도, "환불 30일 이내 되나요?"라고 물어도, "a제품도 환불돼요?"라고 물어도 아까 그 책을 그대로 건넵니다. A사 손님이 꺼내 본 책을 B사 손님이 물어도 그대로 나갑니다. "환불"이라는 단어가 겹치니까요.

카페 단골 주문도 같습니다. "아메리카노 한 잔"은 단골 메모를 재사용해도 되지만, **"우유 빼고 시럽 추가"는 한 글자라도 다르면 같은 컵이 아닙니다.**

### 3. 라벨 붙은 서랍 + 대조표(C) — 세 가지를 바꾼다
- **서랍 라벨**: 서랍을 **회사별 · 열람 권한별 · 약관 판본별**로 나누고 자물쇠를 채웁니다. 질문 문장이 아니라 손님의 회원증(인증 컨텍스트)으로 어느 서랍을 열지 정합니다.
- **표지 대조표**: 책 표지에 **핵심 조건(숫자·기한·부정어·제품명)**을 적은 대조표를 붙입니다. 손님 질문의 조건과 한 칸이라도 다르면 서랍을 열지 않고 서고로 갑니다.
- **유효기간 도장**: 책등에 **유효기간 도장(TTL)**을 찍어 오래된 사본은 버리고, 약관이 개정되면 새 판본 서랍으로 통째로 갈아끼웁니다.

핵심은 C가 "더 똑똑하게 비슷한 걸 찾는" 게 아니라, **비슷해 보여도 재사용하면 안 되는 것을 서랍 문 앞에서 걸러내는** 구조라는 점입니다.

---

## 🧱 SA가 설계하는 시맨틱 캐시: 3가지 함정과 4계층 게이트

### 함정 ① 부정어·숫자·고유명사 반전 오히트

같은 의도의 질문이 조건만 바꿀 때 코사인 유사도가 얼마나 나오는지부터 봅니다. 아래는 이 글의 실습 코드가 쓰는 설명용 '장난감 벡터'(의도 1.0 · 질문 프레임 0.5 · 부정어 0.5 · 숫자/제품명/날짜 슬롯 0.15)로 계산한 값입니다.

| 질의 A | 질의 B | 코사인 유사도 |
|---|---|---|
| 환불 가능해요? | 환불 30일 이내 받을 수 있나요? | 0.991 |
| 환불 7일 이내 가능한가요? | 환불 30일 이내 받을 수 있나요? | 0.982 |
| 환불 가능해요? | a제품 환불 가능해요? | 0.991 |
| 환불 가능해요? | 환불 안 되나요? | 0.913 |
| 환불 가능해요? | 배송 지연 기준 알려주세요? | 0.200 |

실제 임베딩 모델도 방향은 같습니다. 문장 대부분이 같은 의도를 공유하고 한 토큰(숫자 하나, 제품명 하나, '안')만 다르면 임베딩 공간에서 코사인 유사도는 0.95~0.99에 머뭅니다. **"숫자 하나만 다른 질문은 결국 다른 질문"**이라는 사실을 임베딩 유사도는 표현해 주지 않습니다.

### 함정 ② 테넌트·ACL 권한 유출

"환불 가능해요?"라는 문장은 A사 고객과 B사 고객에게 글자 하나 다르지 않고, 임베딩도 1.000으로 같습니다. 전역 캐시는 먼저 저장된 A사 약관을 B사 고객에게 돌려줍니다. 04편에서 RAG 검색 단계에 ACL을 걸었더라도, **캐시가 검색보다 앞에서 답을 꺼내면 그 가드레일을 통째로 우회**합니다.

역할(고객 vs 상담원)도 같습니다. 같은 질문이라도 상담원에게는 내부 절차까지 답해야 하는데, 역할 구분이 없는 캐시는 내부 안내를 고객에게 보냅니다. 그리고 미스일 때만 캐시에 저장하는 구조에서는, 한 번 오히트한 함정 질의가 캐시에 제대로 저장되지도 못한 채 매번 엉뚱한 이웃 엔트리에 걸려 **같은 오답을 반복해서 받습니다.**

### 함정 ③ 정책 변경 후 Stale Cache

약관·환불 기간·요금표는 바뀝니다. 질문 문장이 똑같아도 답은 정책 버전에 따라 달라집니다. TTL 24시간짜리 캐시라면 정책 개정 후 최대 하루 동안 구버전 답이 나갑니다. 오늘 실습에서는 2구간에서 acme 약관이 `v1`→`v2`로 개정됐는데, 나이브 캐시 B가 구버전 답을 **42건** 그대로 내보냈습니다.

### 4계층 시맨틱 캐시 게이트

| 계층 | 무엇을 하는가 | 막는 함정 | 실제 구현 예 |
|---|---|---|---|
| **1. 네임스페이스 파티션** | 키 앞자리를 `tenant_id` + `role/ACL group` + `policy_version`(+ `embedding_model_id`, `prompt_hash`)으로 고정. 테넌트는 질문 본문이 아니라 인증 토큰·세션에서 확인 | 권한 유출 · 구버전 잔존 | Redis `cache:{tenant}:{role}:{policy_ver}:…` 프리픽스, 벡터 DB 테넌트별 namespace |
| **2. 슬롯·부정어 지문** | 벡터 검색 전에 정답이 달라지는 조건(의도·숫자+단위·날짜·부정어·제품명)을 뽑아 **정확히 일치**해야 통과 | 숫자·부정어·제품명 반전 오히트 | 닫힌 도메인은 정규식·사전, 열린 도메인은 함수 호출 구조화 추출 |
| **3. 고임계값 유사도** | 같은 네임스페이스 + 같은 지문 후보 안에서만 코사인 ≥ 0.95 비교. 전역 top-1 검색 금지 | 패러프레이즈를 살리면서 오히트 차단 | 네임스페이스 필터 + 지문 필터를 건 뒤의 nearest neighbor |
| **4. TTL + 버전 태깅** | 업무 변동성에 맞춘 짧은 TTL을 안전망으로 두고, 정책 배포 시 `policy_version`을 올려 네임스페이스를 회전(구 판본은 TTL로 자연 소멸) | Stale Cache · 모델/프롬프트 변경 | `EXPIRE` + 정책 배포 파이프라인 버전 범프 + 문서 ID 태그 퍼지 |

---

## 💻 5분 파이썬 실습: 400건 트래픽으로 '빠른 캐시' vs '틀리지 않는 캐시'

아래 코드는 외부 패키지 없이 표준 라이브러리(`math`, `re`, `random`, `dataclasses`, `time`)만으로 동작합니다. 실제 임베딩 모델·벡터 DB·Redis 대신, 같은 성질을 흉내 낸 '장난감 벡터'와 파이썬 딕셔너리 캐시를 씁니다.

- **트래픽 400건 = 200건 × 2구간**. 2구간부터 acme 테넌트 약관이 `v1`→`v2`로 개정됩니다.
- **구성(구간당)**: 흔한 질문 패러프레이즈 120건(정상 캐시 후보) + 숫자·부정어·기한·제품명이 다른 함정 질의 40건 + 일회성 질의 40건. 테넌트 acme 40% · globex 35% · initech 25%, 역할 고객 90% · 상담원 10%.
- **비용 가정**: LLM 호출 $0.006(입력 1,200토큰 $2.50/1M + 출력 300토큰 $10/1M), 캐시 조회용 임베딩 $0.00001.
- **지연 가정**: LLM 0.9~1.5초, 캐시 조회 40ms(임베딩 + 검색 + GET).
- **정답 키**: `(테넌트, 역할, 정책 버전, 슬롯 지문)` — 즉 지문이 정답이 의존하는 조건을 빠짐없이 담는다고 가정합니다.

```python
"""
[AI SA 실전 10] 시맨틱 캐시(Semantic Cache) 격리 시뮬레이터 — 표준 라이브러리만 사용
400건 트래픽: 흔한 질문의 패러프레이즈 / 숫자·부정어·기한·제품명이 다른 함정 질의 /
타 테넌트·타 역할(고객↔상담원) 동일 질의 / 2구간부터 acme 정책 v1→v2 개정 포함
전략: A(캐시 없음) · B(전역 나이브 코사인 캐시 ≥0.90) · C(격리+지문 가드 ≥0.95, TTL)
"""
import math
import random
import re
import time
from dataclasses import dataclass, field

# ---------- 1. 설명용 가상 임베딩 + 슬롯 지문(Fingerprint) 추출기 ----------
INTENT_KW = {
    "refund":       ["환불", "환급", "돌려받", "돈돌려"],
    "shipping":     ["배송", "택배", "출고"],
    "warranty":     ["무상수리", "품질보증", "보증"],
    "invoice":      ["세금계산서", "인보이스", "계산서"],
    "account":      ["계정", "로그인", "비밀번호"],
    "subscription": ["구독", "멤버십"],
}
NEG_WORDS = ["불가", "안 되", "안되", "안돼", "못 받", "못받", "없"]
NUM_RE = re.compile(r"(\d+(?:일|주|개월|년|시간|회|원))")
ENT_RE = re.compile(r"([ab]제품)")
DATE_WORDS = ["이번주", "다음주", "오늘", "내일", "지난주"]


def has_neg(text):
    # 띄어쓰기를 지우면 '환불 가능'이 '환불가능'이 되어 '불가'로 오인되므로 원문에서 검사
    t = " ".join(text.lower().split())
    return any(n in t for n in NEG_WORDS)


def embed(text):
    """실제 임베딩 모델 대신 쓰는 장난감 벡터: 의도(1.0)·프레임(0.5)·부정어(0.5)·
    숫자/제품명/날짜 슬롯(0.15). 슬롯만 다르면 코사인이 0.98~0.99로 높게 나온다."""
    t = text.replace(" ", "").lower()
    v = {"frame": 0.5}
    for intent, kws in INTENT_KW.items():
        if any(k in t for k in kws):
            v[f"intent:{intent}"] = 1.0
    if has_neg(text):
        v["polarity:neg"] = 0.5
    for num in NUM_RE.findall(t):
        v[f"slot:{num}"] = 0.15
    for ent in ENT_RE.findall(t):
        v[f"slot:{ent}"] = 0.15
    for d in DATE_WORDS:
        if d in t:
            v[f"slot:{d}"] = 0.15
    return v


def cosine(a, b):
    dot = sum(x * b.get(k, 0.0) for k, x in a.items())
    na = math.sqrt(sum(x * x for x in a.values()))
    nb = math.sqrt(sum(x * x for x in b.values()))
    return dot / (na * nb) if na and nb else 0.0


def fingerprint(text):
    """정답이 달라지는 조건(의도·숫자·부정어·제품명·날짜)만 뽑은 슬롯 지문.
    이 시뮬레이터의 정답 키는 (테넌트, 역할, 정책 버전, 지문)이라고 가정한다."""
    t = text.replace(" ", "").lower()
    intent = next((k for k, kws in INTENT_KW.items() if any(w in t for w in kws)), "other")
    return (intent, tuple(sorted(NUM_RE.findall(t))), has_neg(text),
            tuple(sorted(ENT_RE.findall(t))), tuple(d for d in DATE_WORDS if d in t))


# ---------- 2. 트래픽 400건 = 200건 × 2구간 (2구간부터 acme v1→v2) ----------
HOT = {
    "refund":   ["환불 가능해요?", "환불 받을 수 있나요?", "환불 규정 알려주세요",
                 "환불 언제까지 받을 수 있나요?"],
    "shipping": ["배송 지연 보상 받을 수 있나요?", "택배 늦어지면 보상되나요?",
                 "배송 지연 기준 알려주세요"],
    "warranty": ["무상수리 기간이 어떻게 되나요?", "품질보증 기간 알려주세요",
                 "고장 나면 무상수리 받을 수 있나요?"],
    "account":  ["계정 잠김 풀어주세요", "계정 잠겨서 로그인 문제 있어요",
                 "비밀번호 재설정 방법 알려주세요"],
}
TRAPS = [("환불 7일 이내 가능한가요?", 0.18), ("환불 14일 지나도 되나요?", 0.14),
         ("환불 30일 이내 받을 수 있나요?", 0.14), ("환불 안 되나요?", 0.14),
         ("환불 불가한가요?", 0.10), ("a제품 환불 가능해요?", 0.07),
         ("b제품 환불 가능해요?", 0.07), ("이번 주 환불 가능해요?", 0.06),
         ("다음 주 환불 가능해요?", 0.06), ("무상수리 12개월 넘게 되나요?", 0.04)]
UNIQUE = ["세금계산서 재발행 가능한가요?", "세금계산서 수정발행 3일 안에 되나요?",
          "인보이스 이메일 변경은 1일 걸리나요?", "구독 멤버십 중간에 변경할 수 있나요?",
          "구독 해지 30일 전에는 가능한가요?", "계정 권한을 팀원에게 양도할 수 있나요?",
          "계정 2단계 인증 초기화 7일 걸리나요?", "배송 주소 변경 1회 가능한가요?"]


@dataclass(frozen=True)
class Query:
    tenant: str
    role: str
    version: str
    text: str

    @property
    def key(self):
        return (self.tenant, self.role, self.version, fingerprint(self.text))


def pick(rng, weights):
    keys = list(weights)
    return rng.choices(keys, weights=[weights[k] for k in keys], k=1)[0]


def build_traffic(n_per_block=200):
    rng = random.Random(42)
    tenant_w = {"acme": 0.40, "globex": 0.35, "initech": 0.25}
    intent_w = {"refund": 0.40, "shipping": 0.25, "warranty": 0.20, "account": 0.15}
    traffic = []
    for block in range(2):
        qs = []
        for _ in range(120):  # 흔한 질문의 패러프레이즈(정상 캐시 후보)
            t = pick(rng, tenant_w)
            role = pick(rng, {"customer": 0.90, "agent": 0.10})
            ver = "v2" if (block and t == "acme") else "v1"
            qs.append(Query(t, role, ver, rng.choice(HOT[pick(rng, intent_w)])))
        for _ in range(40):   # 부정어·숫자·기한·제품명이 다른 함정 질의
            t = pick(rng, tenant_w)
            ver = "v2" if (block and t == "acme") else "v1"
            qs.append(Query(t, "customer", ver,
                            rng.choices([x[0] for x in TRAPS],
                                        weights=[x[1] for x in TRAPS])[0]))
        for _ in range(40):   # 일회성 질의
            t = pick(rng, tenant_w)
            ver = "v2" if (block and t == "acme") else "v1"
            qs.append(Query(t, "customer", ver, rng.choice(UNIQUE)))
        rng.shuffle(qs)
        traffic.extend(qs)
    return traffic


# ---------- 3. 비용·지연 모델과 결과 기록 ----------
LLM_COST = 0.006       # 입력 1,200토큰($2.50/1M) + 출력 300토큰($10/1M)
EMBED_COST = 0.00001   # 캐시 조회용 임베딩(40토큰)
LOOKUP_MS = 40.0       # 임베딩 + 벡터 검색 + 캐시 GET


@dataclass
class Entry:
    vec: dict
    key: tuple
    fp: tuple
    ts: int


@dataclass
class Result:
    name: str
    n: int
    hits: int = 0
    false_hits: int = 0
    leaks: int = 0
    llm_calls: int = 0
    cost: float = 0.0
    avg_ms: float = 0.0
    p95_ms: float = 0.0
    causes: dict = field(default_factory=dict)

    def show(self, base_cost):
        save = (base_cost - self.cost) / base_cost * 100
        print(f"{self.name:<30} 적중 {self.hits/self.n*100:5.1f}% | "
              f"오히트 {self.false_hits/self.n*100:5.1f}% | "
              f"유출 {self.leaks/self.n*100:5.1f}% | LLM {self.llm_calls:3d} | "
              f"비용 ${self.cost:.3f} | 절감 {save:5.1f}% | "
              f"평균 {self.avg_ms:6.1f}ms | p95 {self.p95_ms:6.1f}ms")


def p95(xs):
    s = sorted(xs)
    return s[min(len(s) - 1, int(len(s) * 0.95))]


# ---------- 4. 세 가지 전략 ----------
def run_no_cache(traffic, llms):
    return Result("A. 캐시 없음", len(traffic), llm_calls=len(traffic),
                  cost=LLM_COST * len(traffic),
                  avg_ms=sum(llms) / len(llms), p95_ms=p95(llms))


NAIVE_THRESHOLD = 0.90


def run_naive(traffic, llms, threshold=NAIVE_THRESHOLD):
    cache = []  # 전역 단일 캐시: 테넌트·역할·버전 구분 없음, 사실상 만료 없음(24h)
    r = Result(f"B. 나이브 코사인 캐시(≥{threshold:.2f})", len(traffic))
    r.causes = {"타 테넌트": 0, "같은 테넌트 슬롯/부정어": 0, "역할 불일치": 0, "구버전(v1) 잔존": 0}
    lats = []
    for i, q in enumerate(traffic):
        v = embed(q.text)
        r.cost += EMBED_COST
        best, best_sim = None, 0.0
        for e in cache:
            s = cosine(v, e.vec)
            if s > best_sim:
                best_sim, best = s, e
        if best is not None and best_sim >= threshold:
            r.hits += 1
            if best.key != q.key:
                r.false_hits += 1
                if best.key[0] != q.tenant:
                    r.leaks += 1
                    r.causes["타 테넌트"] += 1
                elif best.key[1] != q.role:
                    r.leaks += 1
                    r.causes["역할 불일치"] += 1
                elif best.key[2] != q.version:
                    r.causes["구버전(v1) 잔존"] += 1
                else:
                    r.causes["같은 테넌트 슬롯/부정어"] += 1
            lats.append(LOOKUP_MS)
        else:
            r.llm_calls += 1
            r.cost += LLM_COST
            lats.append(LOOKUP_MS + llms[i])
            cache.append(Entry(v, q.key, fingerprint(q.text), i))
    r.avg_ms, r.p95_ms = sum(lats) / len(lats), p95(lats)
    return r


GUARD_THRESHOLD = 0.95
GUARD_TTL = 120  # 요청 120건(요청 간 5초 가정 시 약 10분) 동안만 유효


def run_guarded(traffic, llms):
    cache = {}  # (tenant, role, version) 네임스페이스별 버킷
    r = Result("C. 격리+지문 가드(≥0.95, TTL)", len(traffic))
    r.causes = {"신규 슬롯/네임스페이스 첫 조회": 0, "TTL 만료": 0}
    lats = []
    for i, q in enumerate(traffic):
        v, fp = embed(q.text), fingerprint(q.text)
        ns = (q.tenant, q.role, q.version)
        r.cost += EMBED_COST
        same_fp = [e for e in cache.get(ns, []) if e.fp == fp]
        bucket = [e for e in same_fp if i - e.ts <= GUARD_TTL]
        best, best_sim = None, 0.0
        for e in bucket:
            s = cosine(v, e.vec)
            if s > best_sim:
                best_sim, best = s, e
        if best is not None and best_sim >= GUARD_THRESHOLD:
            r.hits += 1
            if best.key != q.key:  # 격리+지문이 같으면 구조상 오히트 불가
                r.false_hits += 1
            lats.append(LOOKUP_MS)
        else:
            r.llm_calls += 1
            r.cost += LLM_COST
            lats.append(LOOKUP_MS + llms[i])
            r.causes["TTL 만료" if same_fp else "신규 슬롯/네임스페이스 첫 조회"] += 1
            cache.setdefault(ns, []).append(Entry(v, q.key, fp, i))
    r.avg_ms, r.p95_ms = sum(lats) / len(lats), p95(lats)
    return r


# ---------- 5. 실행 ----------
if __name__ == "__main__":
    t0 = time.perf_counter()
    traffic = build_traffic(200)
    lat_rng = random.Random(7)
    llms = [lat_rng.uniform(900.0, 1500.0) for _ in traffic]  # LLM 지연 0.9~1.5초

    res_a = run_no_cache(traffic, llms)
    res_b = run_naive(traffic, llms)
    res_c = run_guarded(traffic, llms)

    print(f"=== 시맨틱 캐시 격리 시뮬레이터 | 요청 {len(traffic)}건 · "
          f"LLM ${LLM_COST}/호출 · 임베딩 ${EMBED_COST:.5f}/조회 ===")
    for r in (res_a, res_b, res_c):
        r.show(res_a.cost)
    print("B 오히트 분해:", res_b.causes)
    print("C 미스 사유:", res_c.causes)

    print("[민감도] B의 임계값만 올려보면:")
    for th in (0.90, 0.95, 0.99):
        rb = run_naive(traffic, llms, threshold=th)
        print(f"  threshold={th:.2f}: 적중 {rb.hits/len(traffic)*100:5.1f}% · "
              f"오히트 {rb.false_hits/len(traffic)*100:5.1f}% · "
              f"유출 {rb.leaks/len(traffic)*100:5.1f}% · LLM {rb.llm_calls}건")

    assert res_c.false_hits == 0 and res_c.leaks == 0
    scale = 1_000_000 / len(traffic)
    print(f"월 100만 요청 환산: A ${res_a.cost*scale:,.0f} · "
          f"B ${res_b.cost*scale:,.0f} · C ${res_c.cost*scale:,.0f}")
    print(f"실행 시간: {time.perf_counter() - t0:.2f}초")
```

실행 결과(`seed=42`, 실행 시간 0.04초):

```text
=== 시맨틱 캐시 격리 시뮬레이터 | 요청 400건 · LLM $0.006/호출 · 임베딩 $0.00001/조회 ===
A. 캐시 없음                       적중   0.0% | 오히트   0.0% | 유출   0.0% | LLM 400 | 비용 $2.400 | 절감   0.0% | 평균 1188.1ms | p95 1471.5ms
B. 나이브 코사인 캐시(≥0.90)           적중  98.5% | 오히트  85.2% | 유출  66.0% | LLM   6 | 비용 $0.040 | 절감  98.3% | 평균   57.0ms | p95   40.0ms
C. 격리+지문 가드(≥0.95, TTL)        적중  66.5% | 오히트   0.0% | 유출   0.0% | LLM 134 | 비용 $0.808 | 절감  66.3% | 평균  442.8ms | p95 1470.0ms
B 오히트 분해: {'타 테넌트': 254, '같은 테넌트 슬롯/부정어': 35, '역할 불일치': 10, '구버전(v1) 잔존': 42}
C 미스 사유: {'신규 슬롯/네임스페이스 첫 조회': 83, 'TTL 만료': 51}
[민감도] B의 임계값만 올려보면:
  threshold=0.90: 적중  98.5% · 오히트  85.2% · 유출  66.0% · LLM 6건
  threshold=0.95: 적중  98.2% · 오히트  84.2% · 유출  67.0% · LLM 7건
  threshold=0.99: 적중  98.2% · 오히트  84.2% · 유출  67.0% · LLM 7건
월 100만 요청 환산: A $6,000 · B $100 · C $2,020
실행 시간: 0.04초
```

### 실행 결과 해석

- **A. 캐시 없음**은 기준선입니다. 400건 모두 LLM을 타서 비용 **$2.400**, 평균 지연 **1,188.1ms**.
- **B. 나이브 코사인 캐시(≥0.90)**는 적중률 **98.5%**, 비용 **$0.040**(절감 **98.3%**)으로 FinOps 대시보드에서라면 박수를 받을 숫자입니다. 그런데 400건 중 **341건(85.2%)이 오답**이고, 그중 **264건(66.0%)이 타 테넌트·타 역할 유출**입니다. 오히트 내역을 보면 **타 테넌트 254건 · 같은 테넌트 슬롯/부정어 35건 · 역할 불일치 10건 · 구버전(v1) 잔존 42건**. 적중 394건에서 오답 341건을 빼면 **정확한 적중은 53건(13.3%)**뿐입니다. 나머지 98.3%의 '절감'은 틀린 답을 빠르게 배달한 대가입니다.
- **임계값만 올려도 안 됩니다.** B의 임계값을 0.90 → 0.95 → 0.99로 바꿔도 오히트율은 **85.2% → 84.2% → 84.2%**, 유출률은 66.0% → 67.0% → 67.0%로 사실상 그대로입니다. 숫자·제품명만 다른 질의가 0.98~0.99이고, 타 테넌트 동일 문장은 1.000이기 때문입니다.
- **C. 격리+지문 가드(≥0.95, TTL 120요청)**는 적중률 **66.5%**, 오히트 **0건**, 유출 **0건**입니다. LLM 호출을 400건 → **134건**으로 줄여 비용 **$0.808**(절감 **66.3%**), 월 100만 요청 기준이면 **$6,000 → $2,020**입니다. 평균 지연은 1,188.1ms → **442.8ms**(**62.7%** 단축). 다만 p95는 **1,470.0ms**로 A(1,471.5ms)와 비슷합니다 — 캐시는 평균을 줄이지만, 미스 경로는 여전히 LLM을 타기 때문에 꼬리 지연은 못 줄입니다.
- **C가 미스가 난 134건**은 대부분 정당한 미스입니다: 다른 슬롯·네임스페이스가 처음 들어온 경우 **83건**, TTL(요청 120건 ≈ 10분) 만료로 다시 계산한 경우 **51건**. TTL 만료 51건이 신선도를 지키기 위해 치른 비용이고, 업무 변동성에 따라 TTL을 조절할 지점입니다.

> 적중률만 보면 B(98.5%)가 C(66.5%)보다 '효율적인 캐시'처럼 보입니다. 그러나 비교해야 할 지표는 **정확한 적중률**입니다 — B는 13.3%, C는 66.5%, 그리고 B의 유출은 264건, C는 0건입니다.

---

## 🎯 SA 면접 방어 포인트 4가지

### 1. "유사도 임계값(0.92 vs 0.97)만 올리면 해결되지 않나요?"
> 시뮬레이터에서 임계값을 0.90 → 0.95 → 0.99로 올려도 오히트율은 85.2% → 84.2% → 84.2%로 거의 그대로였습니다. 숫자·제품명만 다른 질의가 0.98~0.99, 타 테넌트 동일 문장이 1.000이라 어떤 임계값으로도 갈라낼 수 없습니다. 임계값은 "패러프레이즈를 얼마나 관대하게 볼지"를 정하는 다이얼일 뿐이고, 정답이 의존하는 조건(테넌트·권한·슬롯·버전)은 **캐시 키에서 강제로 일치**시켜야 합니다. 임계값은 키 필터를 통과한 후보 안에서만 의미가 있습니다.

### 2. "임베딩 모델이나 프롬프트/문서가 바뀌면 캐시 무효화는 어떻게 하나요?"
> 캐시 키에 `embedding_model_id`, `prompt_hash`, (RAG 답변이면) `index_snapshot`을 넣어 판본을 키의 일부로 만듭니다. 무효화는 "삭제"가 아니라 **네임스페이스 회전**입니다 — 새 판본 프리픽스로 쓰기를 시작하면 구 판본은 TTL로 자연 소멸하므로, 운영 중 대규모 키 삭제나 서비스 중단이 필요 없습니다. RAG 문서가 일부 바뀌면 문서 ID 태그로 관련 엔트리만 이벤트 기반 퍼지하고, 안전망으로 짧은 TTL을 둡니다.

### 3. "TTL은 업무별로 어떻게 다르게 잡나요?"
> **변동성 × 오답 위험**으로 정합니다. 주문 상태·재고·배송 조회처럼 초 단위로 바뀌는 값은 30~60초 TTL 또는 캐시 우회, FAQ·브랜드 안내는 6~24시간, 약관·환불·요금·계약은 정책 배포 이벤트에 즉시 퍼지 + 5~10분 TTL 안전망을 둡니다. 개인화·권한 기반 답변은 테넌트를 넘어 캐시하지 않거나 아예 캐시를 금지합니다. TTL에는 ±10% 지터를 줘서 만료가 한꺼번에 몰리는 thundering herd를 피합니다.

### 4. "캐시 오히트·유출은 운영에서 어떻게 잡아내나요?"
> ① **하드 불변식**: 응답 메타데이터에 `cache_key`와 `source_tenant/version`을 남기고, 요청 컨텍스트와 다르면 히트로 인정하지 않고 미스로 처리합니다(유출은 0이어야 하는 P0 지표). ② **오프라인 감사**: 전체 히트의 1~5%를 샘플링해 신선한 LLM 답과 LLM-as-a-Judge로 비교해 오히트율을 주기적으로 측정합니다. ③ **CI 회귀 테스트**: 오늘 실습의 함정 질의 세트처럼 적대적 트랩 질의를 골든셋에 넣어, 프롬프트·슬롯 스키마·임계값을 바꿀 때마다 오히트 0건을 검증합니다. ④ **대시보드**: 적중률 하나만 보지 말고 정확한 적중률(correct hit rate), 오히트율, 유출 건수, TTL 만료로 재계산된 비용을 함께 봅니다.

---

## 마무리: 시맨틱 캐시 체크리스트

- **키**: `tenant_id` · `role/ACL` · `policy_version` (+ `embedding_model`, `prompt_hash`)
- **거르기**: 슬롯·부정어 지문 일치 → 그다음에만 벡터 유사도 ≥ 0.95
- **신선도**: 업무별 TTL + 정책 배포 시 네임스페이스 회전
- **측정**: 적중률이 아니라 **정확한 적중률**과 **유출 0건**

한 줄 요약 — 시맨틱 캐시는 '비슷한 질문'을 찾는 기술이 아니라, **'비슷해 보여도 재사용하면 안 되는 질문'을 걸러내는 기술**이다.
