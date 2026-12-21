---
title: "[AI SA 실전 12] 비동기 AI 배치 파이프라인 — 백프레셔·지터 백오프·DLQ로 '독성 메시지'와 '재시도 폭풍'을 견디는 법"
date: 2026-12-22 08:00:00 +0900
categories: [Project, AI SA 실전]
tags: [DLQ, Backpressure, RetryBackoff, Idempotency, AsyncBatch, Queue, Resilience, LLMOps, EnterpriseAI, SolutionArchitect, AI]
image:
  path: /assets/img/posts/2026-12-22-ai-sa-12-async-batch-dlq-backpressure.png
  alt: 문서 카드가 실린 컨베이어 벨트가 재시도 루프의 시계, 백프레셔 차단기, 유리 상자에 격리된 붉은 독성 문서 세 갈래로 나뉘고 작은 로봇 워커가 작업하는 3D 아이소메트릭 일러스트
---

*"야간에 계약서 3,000건을 LLM으로 분류해서 CRM에 넣기로 했습니다. 아침에 보니 2,780건만 들어왔고, 빠진 220건이 뭐가 실패했는지 기록이 하나도 없습니다. 같은 배치를 다시 돌렸더니 어제 성공했던 43건이 CRM에 중복으로 들어갔습니다."*

동기 API라면 이런 사고의 원인은 금방 보입니다 — `500`과 `429`가 로그에 찍히고, [08편 멀티테넌트 게이트웨이](/posts/ai-sa-08-multitenant-gateway-fairness/)에서 만든 쿼터·큐잉이 응답 코드로 알려 줍니다. 그런데 밤마다 수천 건을 몰아서 돌리는 **비동기 AI 배치 파이프라인**에서는 실패가 에러가 아니라 **'조용히 사라진 행(missing row)'**으로 나타납니다. 아무도 보지 않는 새벽 3시에, 워커는 실패한 메시지를 무한히 다시 집어 들고, 어떤 메시지는 영원히 실패하는데 다른 정상 메시지는 그 옆에서 굶고 있습니다.

[01편 FinOps 라우터](/posts/ai-sa-01-finops-router/)부터 [11편 OpenTelemetry 관측성](/posts/ai-sa-11-ai-observability-otel/)까지 "비용·격리·품질·관측"의 눈을 만들었다면, 오늘은 그 눈이 찾아낸 실패를 **어떻게 복구 설계로 받아내는가**를 다룹니다. 키워드는 네 가지 — **백프레셔(Backpressure) · 지수 백오프와 지터(Exponential Backoff & Jitter) · DLQ(Dead Letter Queue) · 멱등 원장(Idempotency Ledger)**입니다.

![문서 카드가 실린 컨베이어 벨트가 재시도 루프의 시계, 백프레셔 차단기, 유리 상자에 격리된 붉은 독성 문서 세 갈래로 나뉘고 작은 로봇 워커가 작업하는 3D 아이소메트릭 일러스트](/assets/img/posts/2026-12-22-ai-sa-12-async-batch-dlq-backpressure.png)
_컨베이어(생산자) → 작업대(워커) 사이에 정원이 있는 버퍼와 차단기가 있고, 재시도는 시계를 보며 흩어지고, 끝내 안 되는 문서는 유리 상자(격리)로 분리된다_

> **이 글에서 하는 일**: 외부 API 없이 파이썬 3 표준 라이브러리만으로 **3,000건 계약서 야간 배치**를 돌리는 시뮬레이터를 만들어, 실패 복구 정책만 바꿔 가며 세 안을 비교합니다(LLM 초당 7회 한도, 워커 12개, 야간 SLA 1시간, 호출 1회당 $0.005 가정).
>
> - **A. 즉시 재시도 · DLQ 없음**: 2,780건(**92.7%**)만 완료. 실패한 **220건은 기록 없이 사라지고**(그중 정상 문서가 **52건**), 총 6,296회 호출 중 **2,835회(45.0%)가 429** — 재시도 폭풍이 스스로 API 한도를 갉아먹어 멀쩡한 요청까지 실패로 밀어냈습니다. 비용 **$31.48**, 중복 쓰기 **43건**, LLM이 성공했는데 ack가 유실돼 결과를 잃은 문서 **12건**.
> - **B. 고정 2초 백오프 · 최대 3회 · DLQ 일괄 재생**: 2,889건(**96.3%**) 완료, DLQ에 144건 유입. 아침 일괄 재생에 265회를 더 호출했지만 33건만 회수되고 98건의 독성 문서에 196회를 헛돌았으며, **일시 장애 13건까지 독성 98건과 섞인 111건**이 그대로 남았습니다. 호출 3,782회(1.31회/건), **$18.91**, 중복 쓰기 **34건**.
> - **C. 오류 분류 · 지터 백오프 · 유한 큐 백프레셔 · 멱등 원장**: 2,897건(**96.6%**) 완료. 독성 문서 98건은 **첫 시도에서 바로 격리**(독성 재시도 490회→**98회**). DLQ에는 재시도 가능한 일시 장애 28건만 들어와 23건을 회수하고 5건은 사람 확인함으로. 호출 3,384회(**1.17회/건**), **$16.92**(A 대비 **−46.3%**), **중복 쓰기 0건**(원장이 중복 재호출 46건을 차단), 생산자는 **415초** 동안 잠시 멈춰 최대 큐 202건을 지켰습니다.

---

## 🍽️ 일상 비유: 세탁소에 아침 8시, 세탁물 3,000벌이 한꺼번에 들어왔다

동네 세탁소에 야간 배치로 3,000벌이 밀려들었습니다. 세탁기 12대, 전기 용량 때문에 동시에 돌릴 수 있는 세탁기는 사실상 초당 7대꼴입니다. 옷 중에는 잘 빠지지 않는 얼룩(몇 번을 빨아도 안 되는 옷)도 3% 섞여 있습니다.

### 1. A — "안 되면 일단 바로 다시 빨자" (무한 바구니, 기록 없음)
얼룩 옷이 세탁에서 실패하면 그 즉시 세탁기 맨 앞줄에 다시 넣습니다. 최대 5번까지. 그러면 무슨 일이 생길까요?

- 얼룩 옷(98벌)이 **490번** 세탁기를 차지하고, 5번 다 실패하면 **아무 표시도 없이 쓰레기통**으로 갑니다. 아침에 "그 옷 어디 갔어?"라고 물어도 기록이 없습니다.
- 다시 빨기 요청이 몰리면서 전기 용량(초당 7회)을 넘어선 요청이 **45%나 '지금은 안 돼요(429)'**로 튕깁니다. 튕긴 요청도 5번 시도 중 하나로 세어지니, 멀쩡한 옷(정상 문서) 52벌이 429를 연달아 맞고 시도 횟수를 다 써 버려 함께 사라집니다.
- 어떤 옷은 세탁은 끝났는데 정산표(ack)가 안 붙어서 실패로 착각, 다시 세탁기로 들어가 **중복 포장**이 됩니다.

### 2. B — "3번까지만, 2분 간격으로. 실패는 사물함에" (고정 백오프 + DLQ 일괄 재생)
조금 낫습니다. 세탁기는 용량에 맞춰 돌리고(페이싱), 실패한 옷은 2분 뒤 최대 3번까지 다시 빨고, 그래도 안 되면 사물함(DLQ)에 넣습니다. 다만 아침에 **사물함 144벌을 통째로 다시 세탁기에 넣게** 됩니다.

- 사물함을 열어 보면 절반 이상(98벌)이 "빨아도 안 되는 얼룩 옷"입니다. 구분 없이 다시 돌리니 **196번의 세탁기를 헛돌리고**, 정작 사물함에 섞여 있던 일시 장애 옷 13벌은 재생 2번에도 실패해 그대로 남습니다. 사람이 사물함 111벌을 하나씩 열어 봐야 합니다.
- 고정 2분 백오프는 지터가 없어서, 같은 순간에 실패한 옷들이 **또 같은 순간에** 몰립니다.
- 정산표가 누락된 옷(ack 유실)은 번호표가 없어 이미 빨았던 옷도 다시 빨아 **중복 포장 34건**이 생깁니다.

### 3. C — "라벨 먼저 보고, 줄 세우고, 번호표 대조하고, 격리함은 따로"
- **오류 분류**: 옷 라벨을 보니 "얼룩"은 아예 빼도 안 되는 종류(비재시도 오류)입니다. 그런 옷은 **재시도하지 않고 바로 유리 격리함**으로 보냅니다 — 98벌 × 1번 = 98번이 전부입니다.
- **지터 백오프**: 재시도 가능한 실패만 1·2·4·8초 사이에서 **무작위 시점**에 다시 넣습니다. 재시도가 한 순간에 뭉치지 않습니다.
- **유한 바구니 + 백프레셔**: 대기 바구니는 최대 200벌. 가득 차면 **들어오는 트럭을 잠시 세웁니다**(총 415초). 대신 세탁실과 보관실이 넘치지 않습니다.
- **번호표(멱등 키)**: 옷마다 고유 번호가 있고, 세탁 전에 완료 장부(원장)를 대조합니다. 이미 세탁된 번호면 세탁기를 돌리지 않고 바로 완료 처리 — **중복 포장 0건**, 재호출 46건 절약.
- **아침 재생은 분류 후에**: 사물함에는 일시 장애 28벌만 들어와 있고, 재생 55번으로 **23벌을 회수**. 끝내 안 된 5벌은 격리함으로 옮겨 사람 확인 목록에 올립니다.

---

## 🔍 3분 핵심 개념: 비동기 AI 배치를 견디는 5가지 장치

### 1. 동기 API와 실패의 모양이 다르다 — "에러가 아니라 빠진 행"
동기 챗봇은 실패가 `429`·`500` 응답으로 즉시 사용자에게 보입니다. 비동기 배치는 다릅니다. 프로듀서(예: Salesforce 야간 익스포트)가 큐에 3,000건을 넣고 끝나면, 워커(LLM 호출자)가 뒤에서 하나씩 꺼내 처리합니다. 이 구조에서 실패는 **"아침에 CRM을 열었더니 220건이 없다"**로 나타납니다. 그래서 비동기 설계의 목표는 "에러를 안 내는 것"이 아니라 **"실패를 잃어버리지 않고, 분류하고, 되돌릴 수 있게 남기는 것"**입니다.

전체 지도는 5단계입니다: `Producer → Bounded Queue → Worker Pool → (LLM API) → Result Sink(CRM/DB)` 사이에 **Retry Queue(백오프 대기)** 와 **DLQ(Dead Letter Queue)** 가 붙습니다. [11편](/posts/ai-sa-11-ai-observability-otel/)의 트레이스(`trace_id`)가 이 전 구간을 하나로 묶어 줍니다.

### 2. 백프레셔(Backpressure) — "큐는 완충기가 아니라 거울이다"
큐를 무한히 크게 잡으면 겉으로는 에러가 안 납니다. 대신 **대기시간이 조용히 늘고, 메모리가 차고, 결국 한꺼번에 터집니다**(OOM·타임아웃·프로듀서 무응답). 큐가 가득 찼을 때 할 수 있는 일은 셋뿐입니다:
- **막는다(block / pause producer)**: 유입 속도를 처리 속도에 맞춘다 — 오늘 시뮬레이터의 C.
- **떨어뜨린다(drop / 429)**: 프로듀서에게 "지금은 받을 수 없다"고 돌려보낸다 — 프로듀서가 재시도할 수 있을 때만 유효.
- **줄인다(degrade / shed load)**: [08편](/posts/ai-sa-08-multitenant-gateway-fairness/)의 우아한 강등처럼 더 싼 모델·더 짧은 답으로 처리량을 늘린다.

원리는 **리틀의 법칙(Little's Law)** 하나입니다. `평균 대기시간 = 큐 길이 ÷ 처리율`. 큐 상한 200건, 처리율 7건/초라면 최악의 대기시간은 약 **28.6초**입니다. (오늘 2,400건이 t=0에 한꺼번에 몰린 시뮬레이션에서는 2,400 ÷ 7 ≈ 343초의 대기 자체가 p95를 결정했습니다 — 큐 상한은 **대기시간을 줄이는 도구가 아니라 시스템을 터지지 않게 하는 도구**입니다.) Kafka·SQS처럼 브로커가 버퍼를 대신 들고 있는 경우에는, 큐 상한 대신 **컨슈머 동시성·배치 크기·쿼터**로 같은 역할을 합니다.

### 3. 재시도 4원칙 — 재시도는 공짜가 아니다
1. **재시도해도 되는 오류만 재시도한다.** `429`(한도 초과) · `500/502/503/504` · 타임아웃 · 연결 끊김은 재시도 가능(retryable). `400`(맥락 길이 초과 · 잘못된 JSON · 스키마 오류) · `401/403`(권한) · `413`(크기 초과) · `422` · **안전 필터 차단**은 재시도해도 100% 같은 결과입니다. 오늘 시뮬레이션에서 독성 문서 98건에 A는 490번, C는 98번을 썼습니다 — 이 차이만으로도 비용과 워커 시간이 줄어듭니다. 이런 메시지를 계속 재시도하는 것이 **독성 메시지(Poison Message)** 이고, 워커를 잡아먹는 **헤드 오브 라인 블로킹(Head-of-Line Blocking)** 의 주범입니다.
2. **지수 백오프 + 지터(Jitter)를 붙인다.** 1초 → 2초 → 4초 → 8초(상한 30초). 지터 없이 모두가 같은 간격으로 재시도하면, 같은 순간에 실패한 수백 건이 **또 같은 순간에** 몰려 **썬더링 허드(Thundering Herd)** 를 만듭니다. AWS의 권장 방식인 **full jitter**는 `대기 = random(0, min(상한, 기본 × 2^시도횟수))` — 대기 구간 전체에 무작위로 흩어 놓습니다.
3. **상한을 둔다.** 최대 시도 횟수 + **전체 데드라인**(예: "야간 배치 창이 끝나면 더 이상 재시도하지 않는다"). 상한 없는 재시도는 실패를 복구하는 게 아니라 실패를 증식시킵니다.
4. **`429`의 `Retry-After` 헤더를 존중한다.** 서버가 "N초 뒤에 오세요"라고 말했으면 그보다 먼저 다시 두드리지 않습니다. 그리고 클라이언트 쪽에서 **페이싱(초당 호출 한도에 맞춰 보내기)** 을 하면 429 자체를 대부분 없앨 수 있습니다.

### 4. DLQ는 쓰레기통이 아니라 '미해결 업무함'이다
DLQ(Dead Letter Queue)는 **"여러 번 시도해도 끝내 처리하지 못한 메시지"** 를 모아 두는 곳입니다. 넣을 때 반드시 함께 남겨야 하는 것: 원본 메시지 ID · 오류 코드/메시지 · 시도 횟수 · 마지막 시도 시각 · `trace_id`([11편](/posts/ai-sa-11-ai-observability-otel/)). 이게 없으면 DLQ는 그냥 쓰레기통이고, 사람이 열어도 아무것도 알 수 없습니다.

운영 원칙은 **"분류 후 재생(Classified Replay)"** 입니다:
- 재시도 가능 오류만 모아 **재생(replay)** 한다 — 배치로 다시 돌리고 성공하면 DLQ에서 제거.
- 비재시도 오류와 재생에도 실패한 건은 **격리(quarantine)** 해서 사람 확인 큐·알림으로 넘긴다.
- DLQ에는 프롬프트·문서 원문 같은 PII가 그대로 들어가기 쉽습니다. DLQ도 **보관 기한·접근 권한·마스킹**([AI 기초 27 PII 마스킹과 제로 데이터 보존](/posts/ai-basics-27-ai-governance-pii-zdr/))의 적용 대상입니다.

### 5. 멱등성(Idempotency) — "exactly-once"가 아니라 "효과는 한 번만"
큐는 **최소 한 번(at-least-once)** 전달입니다. 워커가 LLM 호출을 마치고 CRM에 쓰기 직전에 죽으면, 그 메시지는 다시 배달되고 **같은 작업이 두 번** 실행됩니다. LLM 호출 자체가 두 번 과금되고, CRM에는 같은 문서가 두 줄 들어갑니다.

해법은 "정확히 한 번 전달"을 만드는 게 아니라 **결과가 한 번만 반영되게(effectively-once)** 만드는 것입니다:
- 메시지마다 **멱등 키**(문서 ID + 처리 유형, 또는 프로듀서가 발급한 UUID)를 붙인다.
- 작업을 시작하기 전에 **완료 원장(Ledger)** 에서 키를 조회한다 — 이미 완료됐으면 LLM을 다시 부르지 않고 완료 처리. (오늘 C가 `ledger_hit 46건`으로 막은 것이 정확히 이 경우입니다.)
- 결과 저장과 원장 기록은 **한 트랜잭션**으로 묶는다(또는 Outbox 패턴). 안 그러면 "CRM에는 썼는데 원장에는 안 남은" 순간에 또 중복이 생깁니다.

### 6. 실무에서는 어디에 있나
- **AWS SQS**: redrive policy(`maxReceiveCount`)로 N번 실패 시 DLQ로 이동. **Kafka**: Dead Letter Topic(DLT). **Azure Service Bus**: DLQ + `DeadLetterReason`(MaxDeliveryCountExceeded, TTLExpired 등). **Google Pub/Sub**: `dead_letter_policy`.
- **Red Hat OpenShift 환경**: 메시징은 AMQ Streams(Kafka) 또는 AMQ Broker, 부하에 따른 워커 오토스케일은 KEDA, 이벤트 구동은 Knative Eventing, 모델 서빙은 OpenShift AI가 맡는 구성이 일반적입니다.
- **대량·비긴급이면 배치 API**: OpenAI Batch API·Anthropic Message Batches API는 24시간 내 완료를 조건으로 약 50% 할인 단가를 제공합니다. "야간에 3,000건"처럼 흐름이 배치라면 동기 API 재시도보다 **비동기 배치 API + 폴링**이 먼저 검토 대상입니다([AI 기초 26 스트리밍 vs 배치](/posts/ai-basics-26-streaming-vs-batch/)).

---

## 💻 5분 파이썬 실습: 3,000건 야간 배치 시뮬레이터

외부 패키지 없이 파이썬 3 표준 라이브러리만으로 `Producer → Queue → 12 Workers → Rate Limit(7 req/s) → Result Sink` 파이프라인을 0.25초 단위로 시뮬레이션합니다. 메시지는 네 종류 — **정상 84% · 일시 장애 10% · 느린 문서 3% · 독성(항상 실패) 3%**(실제 98건). 성공 후에도 1.5% 확률로 **ack 응답이 유실**된다고 가정합니다(성공했는데 실패로 착각해 재시도하는 현실의 흔한 사고).

```python
"""
[AI SA 실전 12] 비동기 AI 배치 파이프라인 시뮬레이터
- 3,000건 계약서 야간 배치(2,400건은 t=0에 몰리고 600건은 10분간 유입)
- LLM API 한도: 초당 7회(버스트 16), 워커 12개, SLA 창 1시간(3,600초)
- 세 정책: A(즉시 재시도·DLQ 없음) / B(고정 백오프·일괄 DLQ 재생) / C(오류 분류·지터 백오프·유한 큐·멱등 원장)
"""
import heapq
import math
import random
from collections import defaultdict, deque

TOTAL, WINDOW, DT = 3000, 3600, 0.25
WORKERS, RATE, BURST, MAX_QUEUE = 12, 7.0, 16.0, 200
PRICE = 0.005  # 호출 1회당 평균 토큰 비용($)

# 메시지 4종: 정상 84% · 일시 장애 10% · 느린 문서 3% · 독성(항상 실패) 3%
CLASSES = ["normal", "transient", "slow", "poison"]
PROBS = [0.84, 0.10, 0.03, 0.03]
P_FAIL = {"normal": 0.02, "transient": 0.55, "slow": 0.10, "poison": 1.00}
DUR = {"normal": (0.6, 1.8), "transient": (0.6, 2.0), "slow": (4.0, 7.0), "poison": (0.8, 2.0)}
P_ACK_LOSS = 0.015  # 성공 후 CRM 쓰기 응답 유실율


def make_messages(seed=42):
    rng = random.Random(seed)
    msgs = []
    for i in range(TOTAL):
        cls = rng.choices(CLASSES, PROBS)[0]
        arrive = 0.0 if i < 2400 else rng.uniform(0, 600)
        msgs.append({"id": i, "cls": cls, "arrive": arrive})
    return sorted(msgs, key=lambda m: m["arrive"])


def simulate(policy):
    rng = random.Random(7)
    msgs = make_messages()
    n = len(msgs)
    st = [{"attempts": 0, "ok": 0, "done_at": None, "status": "new"} for _ in range(n)]
    ready, delayed, dlq = deque(), [], []
    ledger = set()                      # C: 성공한 메시지 ID 원장(멱등 키)
    seq = 0
    tokens = BURST
    nxt = 0
    paused = peak_q = attempts = c429 = dup_writes = paid_lost = quarantine = ledger_hit = 0
    by_cls = defaultdict(int)

    def max_attempts(cls):
        return 5 if policy == "naive" else (3 if policy == "fixed" else 4)

    def retry_later(mid, t, cls):
        nonlocal seq
        a = st[mid]["attempts"]
        if policy == "naive":                      # 즉시, 맨 앞으로 (백오프·지터 없음)
            st[mid]["status"] = "queued"
            ready.appendleft(mid)
        elif policy == "fixed":                    # 고정 2초, 지터 없음
            seq += 1
            heapq.heappush(delayed, (t + 2.0, seq, mid))
            st[mid]["status"] = "delayed"
        else:                                      # 지수 백오프 + full jitter
            seq += 1
            cap = min(30.0, 1.0 * (2 ** (a - 1)))
            heapq.heappush(delayed, (t + rng.uniform(0, cap), seq, mid))
            st[mid]["status"] = "delayed"

    def settle(mid, t, ok, ack_lost):
        nonlocal dup_writes, paid_lost, quarantine
        s, cls = st[mid], msgs[mid]["cls"]
        if ok:
            s["ok"] += 1
            if s["ok"] >= 2:
                dup_writes += 1
            if policy == "hardened":
                ledger.add(mid)
            if not ack_lost:
                s["done_at"], s["status"] = t, "done"
                return
        if not ok and cls == "poison" and policy == "hardened":
            s["status"] = "quarantined"            # 비재시도 오류(400류)는 즉시 격리
            quarantine += 1
            return
        if s["attempts"] >= max_attempts(cls):
            if policy == "naive":                  # DLQ 없음 → 흔적 없이 유실
                s["status"] = "lost"
                paid_lost += 1 if s["ok"] >= 1 else 0
            else:
                s["status"] = "dlq"
                dlq.append(mid)
            return
        retry_later(mid, t, cls)

    workers = [None] * WORKERS
    t = 0.0
    while t < WINDOW:
        while nxt < n and msgs[nxt]["arrive"] <= t:
            if policy == "hardened" and len(ready) + len(delayed) >= MAX_QUEUE:
                paused += 1                        # 유한 큐 → 생산자 일시정지(백프레셔)
                break
            st[nxt]["status"] = "queued"
            ready.append(nxt)
            nxt += 1
        peak_q = max(peak_q, len(ready) + len(delayed))
        tokens = min(BURST, tokens + RATE * DT)
        while delayed and delayed[0][0] <= t:
            _, _, mid = heapq.heappop(delayed)
            st[mid]["status"] = "queued"
            ready.append(mid)
        for w, job in enumerate(workers):          # 완료된 작업 처리
            if job and job[1] <= t:
                workers[w] = None
                settle(job[0], t, job[2], job[3])
        for w in range(WORKERS):                   # 빈 워커에 새 작업 배정
            if workers[w] is not None:
                continue
            if not ready:
                break
            mid = ready[0]
            s, cls = st[mid], msgs[mid]["cls"]
            if policy == "hardened" and mid in ledger:   # 멱등 원장 히트 → 재호출 없음
                ready.popleft()
                ledger_hit += 1
                s["done_at"], s["status"] = t, "done"
                continue
            if tokens < 1.0:
                if policy == "naive":              # 페이싱 없음 → 바로 호출해 429
                    ready.popleft()
                    s["attempts"] += 1
                    attempts += 1
                    by_cls[cls] += 1
                    c429 += 1
                    workers[w] = (mid, t + 0.05, False, False)
                else:
                    break                          # 페이싱: 토큰 생길 때까지 대기
                continue
            ready.popleft()
            tokens -= 1.0
            s["attempts"] += 1
            attempts += 1
            by_cls[cls] += 1
            ok = rng.random() >= P_FAIL[cls]
            ack_lost = ok and rng.random() < P_ACK_LOSS
            lo, hi = DUR[cls]
            workers[w] = (mid, t + rng.uniform(lo, hi), ok, ack_lost)
        t += DT
        if nxt >= n and not ready and not delayed and all(w is None for w in workers):
            break

    # ---- 배치 창 종료 후 DLQ 재생 ----
    replay = {"attempted": 0, "recovered": 0, "still": 0}
    if policy != "naive":
        rounds = 2 if policy == "fixed" else 3
        still = []
        for mid in dlq:
            s, cls = st[mid], msgs[mid]["cls"]
            if policy == "hardened" and mid in ledger:
                ledger_hit += 1
                s["done_at"] = WINDOW
                s["status"], replay["recovered"] = "done", replay["recovered"] + 1
                continue
            ok_now = False
            for _ in range(rounds):
                replay["attempted"] += 1
                attempts += 1
                by_cls[cls] += 1
                if rng.random() >= P_FAIL[cls]:
                    ok_now = True
                    s["ok"] += 1
                    if s["ok"] >= 2:
                        dup_writes += 1
                    if policy == "hardened":
                        ledger.add(mid)
                    s["done_at"] = WINDOW
                    s["status"], replay["recovered"] = "done", replay["recovered"] + 1
                    break
            if not ok_now:
                replay["still"] += 1
                if policy == "hardened":
                    s["status"], quarantine = "quarantined", quarantine + 1
                else:
                    still.append(mid)
        dlq = still

    done = [i for i in range(n) if st[i]["status"] == "done"]
    lat = sorted(st[i]["done_at"] - msgs[i]["arrive"] for i in done)
    p95 = lat[min(len(lat) - 1, math.ceil(len(lat) * 0.95) - 1)]
    lost_cls = defaultdict(int)
    for i in range(n):
        if st[i]["status"] != "done":
            lost_cls[msgs[i]["cls"]] += 1
    return dict(done=len(done), lost=lost_cls, lost_total=n - len(done), pay_lost=paid_lost,
                quar=quarantine, dlq=len(dlq), attempts=attempts, c429=c429,
                by_cls=dict(by_cls), cost=attempts * PRICE, dup=dup_writes,
                p95=p95, peak_q=peak_q, paused=paused, replay=replay, ledger_hit=ledger_hit)


LABEL = {
    "naive": "A. 즉시 재시도 · DLQ 없음",
    "fixed": "B. 고정 2초 백오프 · 최대 3회 · 일괄 DLQ 재생",
    "hardened": "C. 오류 분류 · 지터 백오프 · 유한 큐 · 멱등 원장",
}

for name in ["naive", "fixed", "hardened"]:
    r = simulate(name)
    print(f"\n=== {LABEL[name]} ===")
    print(f"완료 {r['done']}/{TOTAL} ({r['done']/TOTAL*100:.1f}%) | 미완료 {r['lost_total']}건 {dict(r['lost'])}")
    print(f"호출 {r['attempts']}회 (성공 1건당 {r['attempts']/r['done']:.2f}회) | 429 {r['c429']}회 | 비용 ${r['cost']:.2f}")
    print(f"격리 {r['quar']}건 | DLQ 잔여 {r['dlq']}건 | DLQ 재생 {r['replay']}")
    print(f"중복 쓰기 {r['dup']}건 | 원장으로 막은 재호출 {r['ledger_hit']}건 | 과금만 되고 버려진 문서 {r['pay_lost']}건")
    print(f"완료 p95 {r['p95']:.1f}초 | 최대 큐 {r['peak_q']}건 | 생산자 정지 {r['paused']*DT:.1f}초 | 클래스별 호출 {dict(r['by_cls'])}")
```

### 실제 실행 결과 (Python 3, 고정 시드 — 그대로 재현됩니다)

```
=== A. 즉시 재시도 · DLQ 없음 ===
완료 2780/3000 (92.7%) | 미완료 220건 {'poison': 98, 'transient': 67, 'normal': 52, 'slow': 3}
호출 6296회 (성공 1건당 2.26회) | 429 2835회 | 비용 $31.48
격리 0건 | DLQ 잔여 0건 | DLQ 재생 {'attempted': 0, 'recovered': 0, 'still': 0}
중복 쓰기 43건 | 원장으로 막은 재호출 0건 | 과금만 되고 버려진 문서 12건
완료 p95 372.8초 | 최대 큐 2400건 | 생산자 정지 0.0초 | 클래스별 호출 {'normal': 4739, 'transient': 860, 'slow': 207, 'poison': 490}

=== B. 고정 2초 백오프 · 최대 3회 · 일괄 DLQ 재생 ===
완료 2889/3000 (96.3%) | 미완료 111건 {'poison': 98, 'transient': 13}
호출 3782회 (성공 1건당 1.31회) | 429 0회 | 비용 $18.91
격리 0건 | DLQ 잔여 111건 | DLQ 재생 {'attempted': 265, 'recovered': 33, 'still': 111}
중복 쓰기 34건 | 원장으로 막은 재호출 0건 | 과금만 되고 버려진 문서 0건
완료 p95 380.5초 | 최대 큐 2400건 | 생산자 정지 0.0초 | 클래스별 호출 {'normal': 2609, 'transient': 566, 'slow': 117, 'poison': 490}

=== C. 오류 분류 · 지터 백오프 · 유한 큐 · 멱등 원장 ===
완료 2897/3000 (96.6%) | 미완료 103건 {'transient': 5, 'poison': 98}
호출 3384회 (성공 1건당 1.17회) | 429 0회 | 비용 $16.92
격리 103건 | DLQ 잔여 0건 | DLQ 재생 {'attempted': 55, 'recovered': 23, 'still': 5}
중복 쓰기 0건 | 원장으로 막은 재호출 46건 | 과금만 되고 버려진 문서 0건
완료 p95 366.8초 | 최대 큐 202건 | 생산자 정지 415.2초 | 클래스별 호출 {'normal': 2571, 'transient': 602, 'slow': 113, 'poison': 98}
```

### 한 표로 비교

| 항목 | A. 즉시 재시도 · DLQ 없음 | B. 고정 백오프 · 일괄 DLQ | C. 분류 · 지터 · 유한 큐 · 원장 |
|---|---|---|---|
| 완료 | 2,780 (92.7%) | 2,889 (96.3%) | **2,897 (96.6%)** |
| 실패의 처리 | **220건 기록 없이 유실** (정상 52건 포함) | DLQ 111건(독성 98 + 일시 장애 13)이 섞여 남음 | **전부 격리 103건** — 독성 98 + 재생 3회에도 실패한 5건 |
| 총 호출 | 6,296회 (2.26회/건) | 3,782회 (1.31회/건) | **3,384회 (1.17회/건)** |
| 429 | **2,835회 (45.0%)** | 0회 | 0회 |
| 비용 | $31.48 | $18.91 | **$16.92 (−46.3% vs A)** |
| 독성 문서에 쓴 호출 | 490회 ($2.45) | 490회 ($2.45) | **98회 ($0.49)** |
| 중복 쓰기 | 43건 | 34건 | **0건** (원장 차단 46건) |
| 생산자 정지(백프레셔) | 0초 · 최대 큐 2,400 | 0초 · 최대 큐 2,400 | **415.2초 · 최대 큐 202** |
| 완료 p95 | 372.8초 | 380.5초 | 366.8초 |

### 결과에서 반드시 짚어야 할 5가지
1. **A의 진짜 피해자는 정상 문서다.** 429로 튕긴 2,835회가 시도 횟수를 갉아먹어 normal 52건·slow 3건이 독성과 함께 사라졌습니다. 재시도 폭풍이 스스로 용량을 먹는 구조라, "정상 장애율 2%"인데 5% 넘게 실패한 것처럼 보입니다.
2. **DLQ를 만들어도 "분류"를 안 하면 절반만 해결된다.** B는 손실을 0건으로 막았지만(모두 DLQ에 남음), DLQ 144건 중 98건이 독성이라 일괄 재생 265회 중 196회가 헛돌았고, 정작 회수 가능했던 일시 장애 13건은 독성과 섞여 남았습니다.
3. **오류 분류만으로 독성 비용이 5분의 1이 된다.** C는 독성을 첫 호출에서 격리해 독성 호출이 490 → 98회, 독성에 쓴 비용이 $2.45 → $0.49로 줄었습니다.
4. **멱등 원장이 중복을 0으로 만든다.** ack 유실 1.5%로 A는 43건, B는 34건의 중복 쓰기가 났지만, C는 이미 성공한 메시지를 원장에서 먼저 걸러 재호출 46건을 줄이고 중복 쓰기를 0으로 만들었습니다.
5. **p95는 세 안 모두 6분대다.** 2,400건이 t=0에 몰린 구조에서 완료 p95는 큐가 아니라 **초기 물량 ÷ 처리율**이 지배합니다. 백프레셔(C)의 목적은 지연 개선이 아니라 **최대 큐를 2,400 → 202건으로 묶어 메모리·다운스트림을 지키는 것**입니다.

### 이 시뮬레이터가 일부러 모델링하지 않은 것
- **다운스트림(CRM) 쓰기 지연·실패**는 단순화했습니다. 실제로는 결과 저장소가 병목이 되면 원장 기록과 저장의 원자성이 더 중요해집니다.
- **메시지 순서·중복 배달**을 직접 시뮬레이션하지는 않았고, ack 유실로 중복 재실행이 생기는 것만 모델링했습니다.
- **429 외의 장애(리전 장애·모델 다운·토큰 한도 초과)** 는 클래스별 실패 확률로 뭉쳐 표현했습니다. 서킷 브레이커로 연쇄 실패를 끊는 설계는 개념으로만 언급했습니다.
- **토큰 비용 $0.005/호출**은 가정값입니다. 실제 단가는 모델·입력 길이에 따라 다릅니다.

---

## 🛡️ SA 면접 방어 포인트 3가지

### Q1. "SQS나 Kafka 큐에 다 넣고 재시도하면 되지 않나요? DLQ·백프레셔가 왜 필요하죠?"
> **답변 방향**: "큐는 버퍼이지 해결책이 아닙니다. 무한 큐는 실패를 숨기고 지연·메모리 문제로 돌아옵니다. 실패에는 세 종류가 있어서 — 재시도로 풀리는 일시 장애, 재시도해도 절대 안 되는 오류(맥락 초과·스키마·권한), 그리고 몇 번 시도 후에는 사람이 봐야 하는 건 — 이걸 한 통에 넣으면 안 됩니다. 그래서 ① 재시도 가능한 오류만 지수 백오프+지터로 다시 넣고, ② 상한을 넘으면 DLQ로 보내 ③ DLQ는 오류 코드로 분류해 재생 가능한 것만 재생하고 나머지는 격리·알림하며, ④ 유입 속도는 유한 큐와 페이싱으로 처리 속도에 맞춥니다. 오늘 시뮬레이션에서 그냥 즉시 재시도한 A는 2,835회의 429로 정상 문서 52건까지 잃었고, 분류한 C는 같은 장애에서 비용 46%를 줄였습니다."

### Q2. "재시도 횟수와 백오프는 어떻게 정하시겠어요? 무조건 3회인가요?"
> **답변 방향**: "숫자는 SLA에서 거꾸로 계산합니다. 배치 창이 1시간이고 p99 작업 시간이 3초라면, 한 메시지가 쓸 수 있는 총 시간은 몇 분 남짓입니다. 그 안에 1·2·4·8·16초(상한 30초, full jitter)로 대략 4~5회가 들어옵니다. 그리고 반드시 두 가지를 함께 겁니다: ① 오류 코드별 정책 — 429/5xx/타임아웃만 재시도, 400류는 즉시 DLQ, ② 메시지 생성 시각 기준 **전체 데드라인**을 두고 창이 끝나면 남은 건은 전부 DLQ로 넘겨 다음 날 재생합니다. 재시도 횟수를 늘리는 건 해법이 아닙니다 — A처럼 폭풍이 되면 용량을 먹어서 정상 요청을 죽입니다. 클라이언트 페이싱과 `Retry-After` 존중이 오히려 429 자체를 없앱니다."

### Q3. "중복 실행은 어떻게 막나요? exactly-once가 가능한가요?"
> **답변 방향**: "전달 자체는 at-least-once가 현실이고, exactly-once 전달은 분산 시스템에서 사실상 불가능합니다. 대신 **효과를 한 번만 반영(effectively-once)** 하도록 설계합니다. 메시지에 멱등 키(문서 ID + 처리 유형)를 붙이고, 작업 전에 완료 원장을 조회해 이미 성공한 키면 LLM을 다시 부르지 않고 완료 처리합니다. 결과 저장과 원장 기록은 같은 트랜잭션(또는 Outbox 패턴)으로 묶습니다. 오늘 시뮬레이션에서도 성공 후 ack 유실이 1.5% 있어 즉시재시도는 43건, 고정백오프는 34건이 중복 쓰기로 났는데, 원장을 둔 C는 0건이었고 재호출 46건도 절약했습니다. 이건 비용 절감과 데이터 정합성을 동시에 잡는 장치입니다."

---

## 📌 오늘의 한 줄 요약
**비동기 AI 배치는 실패를 '에러'가 아니라 '빠진 행'으로 숨긴다 — 오류를 분류하고(재시도 가능 vs 불가능), 지터를 붙여 다시 시도하고(지수 백오프), 유한 큐로 흐름을 멈추고(백프레셔), DLQ는 분류 후 재생하며(격리), 멱등 원장으로 결과가 한 번만 반영되게(Idempotency) 만들어야 3,000건이 아침에 3,000건으로 남는다.**
