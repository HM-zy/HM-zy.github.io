---
title: "[AI SA 실전 18] 엔터프라이즈 AI 게이트웨이 — 토큰 기반 레이트 리미팅(TPM)·자동 폴백·PII 마스킹"
date: 2026-12-28 08:00:00 +0900
categories: [Project, AI SA 실전]
tags: [AIGateway, LLMGateway, RateLimiting, TokenBucket, TPM, RPM, CircuitBreaker, Fallback, PIIMasking, DataPrivacy, LiteLLM, EnvoyAIGateway, Kong, APIM, FinOps, SolutionArchitect, AI]
image:
  path: /assets/img/posts/2026-12-28-ai-sa-18-ai-gateway.png
  alt: 파란 유리 AI 게이트웨이 아치로 큐브가 파이프를 타고 들어오고, 왼쪽 아래 투명 유리 토큰 버킷에 작은 큐브가 쌓여 있으며 빨간 밸브가 큰 큐브 하나를 막고, 가운데 세 서버 탑 중 큰 탑에 빨간 경보등과 열린 회로 차단기 레버가 켜져 있어 로봇들이 중간·작은 탑으로 우회하고, 오른쪽 유리 가림막 앞 컨베이어에서 봉투와 신분증 카드가 가림판으로 덮였다가 다시 벗겨지는 3D 아이소메트릭 일러스트
---

*"우리 팀은 API 키 하나로 여러 모델을 같이 씁니다. 어느 날 야간 배치가 3만 토큰짜리 문서를 수십 건 던지자 아침에 챗봇이 429로 죽어 있었고, 주 모델이 장애를 낸 3분 동안 재시도가 계속 그 죽은 문을 두드렸으며, 상담 로그에는 고객 주민등록번호가 그대로 찍혀 있었습니다. 게이트웨이를 두라고 하는데 — 그 게이트웨이가 정확히 뭘 해 주는 거죠?"*

[01편 FinOps 라우터](/posts/ai-sa-01-finops-router/)는 **어느 모델로 보낼지**를, [07편 프롬프트 인젝션 방어](/posts/ai-sa-07-prompt-injection-guardrails/)는 **들어오는 입력을 검사하는 일**을, [08편 멀티테넌트 게이트웨이 공정성](/posts/ai-sa-08-multitenant-gateway-fairness/)은 **누가 먼저 처리될지**를, [11편 관측성](/posts/ai-sa-11-ai-observability-otel/)은 **무슨 일이 있었는지 남기는 일**을 다뤘습니다. 오늘은 이 조각들을 하나의 제품 범주로 묶는 **엔터프라이즈 AI 게이트웨이(AI Gateway)** 이며, 이 글에서 다루는 세 가지 계약 — **① 토큰 기반 레이트 리미팅(TPM) ② 서킷 브레이커와 자동 폴백 ③ PII 마스킹과 복원** — 을 직접 만든 시뮬레이터의 실측 수치로 확인합니다.

핵심을 먼저 말하면 이렇습니다. AI 게이트웨이는 모델 앞에 세운 **'말을 세는 안내 데스크'** 입니다. 요청 1건을 똑같이 1로 세는 순간 세 가지가 한꺼번에 망가집니다 — 30토큰짜리 분류 호출과 3만 토큰짜리 문서 요약이 같은 무게가 되고, 고장 난 모델의 문을 재시도로 계속 두드리게 되고, 개인정보를 그대로 외부 모델에 넘기게 됩니다. 게이트웨이의 일은 **모델에게 넘기기 전에 리소스(토큰)·실패(폴백)·데이터(PII)의 계약을 명시적으로 정하는 것**입니다.

![파란 유리 AI 게이트웨이 아치로 큐브가 파이프를 타고 들어오고, 왼쪽 아래 투명 유리 토큰 버킷에 작은 큐브가 쌓여 있으며 빨간 밸브가 큰 큐브 하나를 막고, 가운데 세 서버 탑 중 큰 탑에 빨간 경보등과 열린 회로 차단기 레버가 켜져 있어 로봇들이 중간·작은 탑으로 우회하고, 오른쪽 유리 가림막 앞 컨베이어에서 봉투와 신분증 카드가 가림판으로 덮였다가 다시 벗겨지는 3D 아이소메트릭 일러스트)](/assets/img/posts/2026-12-28-ai-sa-18-ai-gateway.png)
_왼쪽 = 토큰 버킷(요청 수가 아니라 토큰으로 세고, 빨간 밸브가 큰 요청 하나를 막는다), 가운데 = 서킷 브레이커(빨간 경보등이 켜진 주 모델을 건너뛰어 작은 모델로 폴백), 오른쪽 = PII 마스킹(가림판으로 번호를 가렸다가 응답에서 되돌린다)_

> **이 글에서 하는 일**: 외부 API도 GPU도 없이 파이썬 3 표준 라이브러리만으로 **0.04초**에 도는 AI 게이트웨이 시뮬레이터(실험 3개)를 직접 실행하고, 2026년 12월 기준 오픈소스·게이트웨이 제품 문서와 대조합니다.
>
> - **실험 [1] RPM vs TPM** (같은 한도 RPM 60 · TPM 60,000, 4분): **긴 프롬프트 쏠림**(요청은 47 RPM으로 한도 78%인데 토큰은 102.3k TPM으로 171%)에서 RPM만 보는 정책은 187건을 통과시켜 **33건이 업체 429·통과 토큰 409,300(한도+버스트 260,000의 1.6배)**; **짧은 호출 폭주**(142 RPM·8.2k TPM)에서 TPM만 보는 정책은 569건을 통과시켜 **320건이 업체 429**. **분 경계 버스트**에서는 고정 창 RPM이 90건·340,352토큰을 통과시켜 **업체 429 72건·성공 18건** vs TPM 버킷 18건 통과·업체 429 0건. 성공률의 천장은 세 정책 모두 같고(82.4 / 43.8 / 20.0%), 게이트웨이 정책이 바꾸는 것은 **429가 어디서 오는가·업체 호출 낭비·통과 토큰 초과분 · 고정 창의 폭주 실패(실험 B: 고정 창 성공 141 vs 버킷 249)**.
> - **실험 [2] 서킷 브레이커 + 자동 폴백** (600초 · 1.5 rps · 904건, Primary → Fallback → Lite): 직접 호출 **성공 63.2% · 장애 구간 15.3%** → 주 모델만 재시도 **74.2% · p99 10,200ms · 주 모델 호출 1,476(실패 805)** → 브레이커만 **58.4%(빠른 실패)** → 폴백 체인만 **100% · p95 4,414ms · p99 7,649ms · 주 모델 호출 904(실패 315)** → 브레이커+폴백 **99.7% · p95 2,531ms · p99 3,687ms · 주 모델 호출 559(실패 38, 장애 구간 28회)**. 대신 장애 구간에 **Fallback 429 → Lite 강등 144건(15.9%)** 이라는 부작용.
> - **실험 [3] PII 마스킹 → 복원**: 샘플 8건의 PII 16건 **100% 마스킹 · 업체 전송문에 원문 0건 · 태그 16/16 복원**; 정형·변형 형식 15/15 탐지(미탐지 3유형: `+82` 국가번호, 음독, `at/dot` 이메일 표기 — 이름·주소 같은 비정형은 NER 필요); 모델이 태그 900개 중 39개(4.3%)를 변형·누락해 돌려줘도 1차 복원 95.7% → 사후 검사+2차 정규화 **99.8%(898/900)**, 통째 누락 2건은 원문 태그 수 대조로 검출.
> - 제품 비교표(LiteLLM · Envoy AI Gateway · Kong AI Gateway · Azure API Management), LiteLLM 설정 예시, SA 면접 방어 포인트 3가지.

---

## 🍳 일상 비유: "안내 데스크의 세 가지 일"

회사 빌딩에 안내 데스크가 하나 있습니다. 사람들이 건물(모델)에 들어가려고 하면 데스크를 거칩니다. 데스크가 하는 일이 오늘의 세 실험 그대로입니다.

### 1. 방문자 수가 아니라 "말의 양"을 센다 — 토큰 버킷

문을 하루 100번 열어 준다는 규칙만 있으면, 1분 동안 "안녕하세요" 한 마디 하고 나가는 사람 100명과, 한 번 들어와서 세 시간짜리 회의를 하는 사람 100명이 똑같이 100번입니다. 08편에서 말한 **노이지 네이버**가 바로 이 상황입니다. 데스크는 두 가지를 같이 봅니다 — **몇 번 왔는가(RPM: 분당 요청)** 와 **몇 마디를 했는가(토큰 수, TPM: 분당 토큰)**. 그리고 '말의 쿠폰' 상자를 쥐여 줍니다: 1초에 1,000장씩 채워지고 최대 20,000장까지 쌓이는 상자(**토큰 버킷**). 큰 회의를 하려는 사람은 쿠폰 4,000장을 한 번에 내야 합니다. 상자에 없으면 "쿠폰이 찰 때까지 기다리세요"를 받습니다. 상자는 일정한 속도로만 채워지니 한꺼번에 몰려도 1초 만에 쿠폰 4,000장이 쏟아지지 않습니다. 대신 **언제 다시 올 수 있는지(Retry-After)를 정확히 말해 줄 수 있습니다.**

### 2. 담당자가 안 받으면 "회로를 끊고" 다음 사람에게 — 서킷 브레이커 + 폴백

주 담당자(주 모델)의 문이 고장 났습니다. 사람들은 문 앞에서 6초씩 기다렸다가 다시 노크하고(재시도), 다시 기다립니다. 안내 데스크가 할 일은 셋입니다. **① 재시도**는 같은 담당자에게 한 번 더 노크하는 것, **② 폴백**은 옆 담당자(다른 모델)에게 안내를 넘기는 것, **③ 회로 차단기(서킷 브레이커)** 는 "이 담당자는 지금 안 된다"고 판단되면 문을 아예 닫아 두고, 예약된 시간이 지난 뒤 몰래 한 명만 보내 확인(반열림 프로브)하는 것입니다. 회로를 끊는 이유는 단순합니다 — 골키퍼에게 더 슛을 던져서 골을 넣는 게 아니라, **더 이상 그 죽은 문을 두드리지 않게 하려는 것**입니다. 그리고 마지막 안내원(Lite 모델)은 빠르지만 "간이 답변"입니다. 성공률은 지켜 주지만 답의 질은 내려갑니다 — 그래서 **몇 명까지 보낼지 계약**이 있어야 합니다.

### 3. 신분증은 가리고, 번호표로 바꿔서 — PII 마스킹과 복원

방문자가 신분증(주민번호·전화번호·이메일)을 내밀면, 데스크는 그걸 그대로 담당자에게 넘기지 않습니다. **번호표 `[EMAIL_1]`로 바꿔서** 넘기고, 진짜 값은 데스크 서랍(요청 범위 태그맵)에만 보관합니다. 담당자가 답을 쓰면서 번호표를 인용하면, 데스크가 돌아오는 길에 진짜 값으로 바꿔 돌려줍니다(**복원**). 같은 사람이 두 번 나오면 같은 번호표를 씁니다(같은 이메일 → 같은 `[EMAIL_1]`). 담당자는 진짜 개인정보를 한 글자도 본 적이 없습니다.

---

## 🧱 3분 핵심 개념 3가지

### ① RPM(요청 수)이 아니라 TPM(토큰 수) — 토큰 버킷과 "정산 시점" 문제

**요청 수는 약한 단위입니다.** 한 요청이 30토큰일 수도, 30,000토큰일 수도 있습니다. 공급자도 한 축으로만 세지 않습니다 — OpenAI 문서는 RPM(분당 요청)·RPD(일 요청)·TPM(분당 토큰)·TPD(일 토큰)·IPM(분당 이미지) 중 **먼저 닿는 것**에 걸린다고 설명하고, 응답 헤더(`x-ratelimit-limit-tokens`·`x-ratelimit-remaining-tokens`·`x-ratelimit-reset-tokens`)로 남은 양을 알려 줍니다.[^8] 또 표시된 분 한도라도 **더 짧은 구간(예: 1초)으로 강제**될 수 있어, 평균은 한도 아래인데 짧은 버스트에 429가 나기도 합니다.[^9] 그래서 한도를 "60/분"으로 구현할 때 **분 경계에서 60건이 리셋되는 고정 창(fixed window)** 을 쓰면, 매 분 첫 0.1초에 60건이 쏟아집니다 — 실험 [1]의 C가 정확히 그 사고입니다.

**토큰 버킷(token bucket)** 은 이 문제를 두 파라미터로 풉니다. `rate`(초당 보충량 = 분당 한도 ÷ 60)와 `cap`(순간 버스트 허용량). 요청이 오면 비용만큼 토큰을 꺼내고, 모자라면 거절합니다. 429 본문에 "어느 한도에 걸렸는지"와 `Retry-After`(또는 남은 토큰 헤더)를 붙이면 클라이언트가 스스로 속도를 줄일 수 있습니다. LiteLLM은 키·팀·조직·모델별 `rpm_limit`·`tpm_limit`을 두고, 입력/출력 토큰을 따로 세는 ITPM/OTPM과 `token_rate_limit_type`(`input`·`output`·`total`)까지 제공합니다.[^1]

**그런데 TPM에는 고유한 함정이 있습니다: 토큰 수는 응답이 끝나야 정확히 압니다.** 그래서 실제 제품은 어떻게 정산하는지가 다릅니다.

| 제품 | 토큰을 세는 시점 | 실무에 남는 결과 |
|---|---|---|
| **LiteLLM** | 요청 전에 **추정치를 예약**하고 응답 후 실사용으로 대체. `max_tokens`가 없으면 입력 추정과 1,024토큰 중 큰 값을 출력으로 예약[^1] | RPM은 정확한 hard limit, **TPM은 best-effort** — "이미 한도를 넘은 상태면 다음 요청부터 막는다"[^11] |
| **Envoy AI Gateway** | 응답이 완료된 뒤 응답의 usage를 차감(`llmRequestCosts`: InputToken·CachedInputToken·OutputToken·TotalToken·CEL)[^3] | **스트리밍은 이미 허용한 응답을 끊지 않는다** — 한도를 넘겨도 그 응답은 끝까지 나가고 다음 요청부터 429[^3] |
| **Kong AI Rate Limiting Advanced** | 응답의 `usage`로 차감(`total_tokens`·`prompt_tokens`·`completion_tokens`·`cost` 중 선택)[^4] | 비용이 **다음 요청부터** 반영되고, 동시 요청은 한도를 넘을 수 있다[^4] |
| **Azure API Management** | `llm-token-limit` 정책 + `estimate-prompt-tokens`로 **프롬프트 토큰을 사전 계산**, 분당 한도와 기간별 quota 지원[^6] | 입력 초과는 요청 전에 차단 가능 |

- **실무 공식**: ① 입력 토큰은 요청 시점에 세고(사전 계산), 출력은 `max_tokens`·기본 추정으로 **예약**한 뒤 응답 usage로 정산 — 그래서 TPM은 "이미 초과하면 다음 요청부터 차단"이 업계 공통 동작입니다.[^1][^3][^4] ② 동시 요청 여유분을 두고 **게이트웨이 한도를 업체 한도의 90~95%** 로 낮게 잡습니다. 업체가 429를 낼 지점을 게이트웨이가 먼저 알려 주는 게 목적입니다. ③ 게이트웨이의 **클라이언트별 사용량 한도**(usage-based)와 **업체 예산**(Envoy의 QuotaPolicy)은 다른 정책이므로 둘 다 둡니다.[^3]

### ② 재시도 · 폴백 · 서킷 브레이커는 서로 다른 세 도구다

이름이 비슷해서 다 같은 줄 알기 쉽지만, LiteLLM 문서는 셋을 **다른 범위(scope)** 로 구분합니다.[^2]

| 도구 | 하는 일 | 범위 | 문서 기준 동작 |
|---|---|---|---|
| **재시도(retry)** | 같은 모델 그룹(= 같은 `model_name`의 다른 배포)에서 다시 고른다 | 요청 하나 | `num_retries` 기본 2. 건강한 배포가 남아 있으면 **대기 0초**로 다른 배포에 다시 던진다. 아니면 `Retry-After`(최대 60초) 또는 0.5→8초 지수 백오프 + 최대 0.75초 지터[^2] |
| **폴백(fallback)** | **다른 모델 그룹**으로 옮긴다 (`fallbacks: [{"primary": ["fallback", "lite"]}]`) | 요청 하나 | 폴백도 자기 재시도 루프를 갖고, 최대 `max_fallbacks`(기본 5)단계까지 걷는다[^2] |
| **쿨다운 / 서킷 브레이커** | 배포 하나를 **모든 요청의 후보에서** 잠시 뺀다 | 팀 전체 | LiteLLM: `cooldown_time` 기본 5초, `allowed_fails` 기본 3회. 429·401·404는 즉시 쿨다운. Azure APIM: 서킷 브레이커가 **`Retry-After` 헤더로 열림 시간을 동적으로 정한다**[^2][^6] |

- **오류 종류가 처방을 정한다**: LiteLLM은 context window·content policy 오류면 같은 모델 재시도 없이 `context_window_fallbacks`·`content_policy_fallbacks`로 바로 보내고, 401·403·408·409·429 외의 4xx는 재시도하지 않습니다.[^2] Azure APIM은 백엔드 풀에서 `priority`(숫자가 작을수록 먼저)·`weight`로 트래픽을 나누고, 멤버가 429·503을 내면 **자동으로 다음 멤버로** 넘기며, 브레이커가 뺀 멤버는 건너뜁니다.[^6][^7] 모델 alias로 **공급자를 넘나드는 폴백**(Foundry → Bedrock → Gemini)도 지원합니다.[^7]
- **스트리밍의 제약**: 응답 스트림이 시작된 뒤에는 본문이 이미 클라이언트로 나갔으므로 **첫 토큰 전까지만** 폴백이 가능합니다.[^7] 스트리밍 UX와 자동 폴백을 함께 설계하려면 이 지점을 먼저 못 박아야 합니다.
- **부작용을 아는 것이 SA의 일**: 폴백 체인의 마지막에 두는 소형 `lite` 모델은 지연과 가용성을 얻는 대신 **답의 품질을 지불**합니다. 그래서 정책은 "폴백 = 같은 등급의 타 리전·타 공급자", "Lite = 품질 강등을 허용한 요청만"(복잡 추론·코드 생성·계약 요약은 Lite로 보내지 않음), "**강등률을 지표로 감시**"까지 세트로 가야 합니다.

### ③ PII 마스킹과 복원 — "가명 태그" 계약

프롬프트에 주민등록번호·전화번호·이메일·카드번호가 들어가면 ① 외부 모델 제공자에게 개인정보가 전송되고, ② 11편의 관측성 파이프라인·로그·트레이스·시맨틱 캐시 키([10편](/posts/ai-sa-10-semantic-cache-isolation/))에 원문이 남습니다. 마스킹 방식은 목적에 따라 다릅니다.

| 방식 | 예 | 복원 | 쓰는 곳 |
|---|---|---|---|
| 삭제(redact) / 마스킹(mask) | `<PHONE_NUMBER>` · `010-****-5678` | 불가 | 로그·분석용 원문 보관 금지 |
| **가명 태그(placeholder)** | `[EMAIL_1]` · Kong `PLACEHOLDER{i}` (같은 값 → 같은 자리표시자)[^5] | **가능** | 대화 맥락 유지 + 응답에서 원문 복원 |
| 합성 값(synthetic) | 그럴듯한 다른 이름·번호[^5] | 불가(의미만 유지) | 모델이 형식·패턴을 써야 하는 분석·요약 |
| 암호화·해시 | Presidio `encrypt`/`decrypt`(AES), `hash`(솔트 SHA-256)[^10] | 암호화는 키로 복호화, 해시는 불가 | 저장·참조 무결성(같은 값 → 같은 해시) |

복원 가능한 마스킹의 계약은 6가지입니다. ① **탐지**(정규식 + NER), ② **태그 스키마**(타입+번호, 같은 값은 같은 태그), ③ **태그맵은 요청 범위·짧은 TTL**로만 보관하고 로그·트레이스·캐시 키에는 **원문 금지**, ④ **복원**은 응답에서 태그를 만나면 원문으로, ⑤ **사후 검증**(남은 태그 정규식 + 원문 태그 수 대조), ⑥ 입력만이 아니라 **출력·로그에도** 적용(상담봇처럼 모델이 개인정보를 다시 만들어 낼 수 있으니 Kong의 `OUTPUT`/`BOTH` 모드처럼 양방향 검사[^5]).

- **트레이드오프 1 — 스트리밍**: Kong 문서는 출력 마스킹(`OUTPUT`·`BOTH`)이나 복원(`recover_redacted`)을 켜면 **스트리밍을 비활성화**합니다. 전체 응답이 있어야 마스킹·복원이 가능하기 때문입니다.[^5] 스트리밍을 유지하려면 입력만 마스킹하고 복원은 클라이언트에서 하거나, 스트리밍을 포기합니다.
- **트레이드오프 2 — 품질**: `010-1234-5678` → `[PHONE_1]`이면 지역·번호 체계 정보가 사라져 모델 추론이 달라질 수 있습니다. 합성 값은 형식을 유지합니다.[^5] 마스킹 전후 답변 품질을 [02편 RAG 평가](/posts/ai-sa-02-enterprise-rag-evals/) 방식으로 비교해야 합니다.
- **트레이드오프 3 — 법·계약**: 마스킹은 "전송하는 개인정보를 최소화하는 기술적 조치"이지 법적 판단을 대신하지 않습니다. **무엇을 어떤 방식으로**(주민번호·카드·이메일·전화·계좌·여권…), 태그맵을 어디에 얼마나 보관할지, 예외(마스킹하면 답이 불가능한 요청)를 둘지를 고객의 DPO·법무와 함께 정책 파일로 확정합니다.

---

## 💻 5분 파이썬 실습: AI 게이트웨이 시뮬레이터

외부 패키지 없이 파이썬 3 표준 라이브러리만으로 세 가지 질문에 답합니다. 실행 시간은 약 0.04초이고, 시드(20261228)가 고정이라 **누가 언제 돌려도 같은 숫자**가 나옵니다.

1. **RPM vs TPM** — 같은 분당 한도(RPM 60 · TPM 60,000)를 네 정책(고정 창 RPM · 버킷 RPM · 버킷 TPM · 둘 다)으로 강제하고, 세 가지 트래픽(긴 프롬프트 쏠림 · 짧은 호출 폭주 · 분 경계 버스트)에 흘려보냅니다. 업체도 같은 한도를 자체 버킷으로 강제하므로, 게이트웨이가 놓친 초과분은 "업체 429"로 실패합니다.
2. **서킷 브레이커 + 자동 폴백** — 600초·1.5 rps(904건)에 Primary 장애 2개(180~360초 과부하 503·타임아웃 / 430~500초 429 스로틀, `Retry-After: 8초`)를 넣고 5가지 전략을 비교합니다: S0 직접 호출 · S1 주 모델만 재시도 2회 · S2 브레이커만 · S3 폴백 체인만 · S4 브레이커+폴백.
3. **PII 마스킹 → 복원** — 정규식으로 주민번호·전화번호·이메일·카드번호를 `[TYPE_n]` 태그로 바꾸고, 업체로 나간 문장에 원문이 남았는지 검사하고, 모델이 태그를 그대로/변형해서 돌려줄 때 복원률과 사후 검사가 잡는 양을 셉니다.

> **체감 포인트**: 코드를 읽기 전에 이 세 가지만 기억하세요. ① 실험 [1]은 `TokenBucket.take(now, cost)` 한 줄이 **요청이면 cost=1, 토큰이면 cost=tokens** 로 바뀌는 것뿐입니다. ② 실험 [2]는 `CircuitBreaker.allow()`가 `False`를 돌려주면 체인에서 그 백엔드를 **건너뛰는 것**이 전부입니다. ③ 실험 [3]은 `mask_text()`가 만든 `mapping`을 응답에 역적용(`restore`)하는 것이고, 나머지는 "빠뜨린 게 없는지" 검사하는 코드입니다.

````python
#!/usr/bin/env python3
"""엔터프라이즈 AI 게이트웨이 시뮬레이터 — 파이썬 3 표준 라이브러리만 사용.

[1] RPM(요청 수) vs TPM(토큰 수) 레이트 리미팅 — 고정 창 RPM · 버킷 RPM · 버킷 TPM · 둘 다
[2] 서킷 브레이커 + 자동 폴백(Primary → Fallback → Lite) — 5가지 전략 비교
[3] PII 마스킹 → 복원 — 정규식 탐지·가명 태그·복원 누락 점검
"""
import heapq
import math
import random
import re
import statistics
from collections import deque

SEED = 20261228


def pct(values, p):
    if not values:
        return float('nan')
    s = sorted(values)
    k = min(len(s) - 1, max(0, int(math.ceil(p / 100 * len(s))) - 1))
    return s[k]


def lognormal(rng, mean, sigma):
    mu = math.log(mean) - sigma * sigma / 2
    return math.exp(rng.gauss(mu, sigma))


# ============================================================================
# 실험 1: RPM vs TPM — 토큰 버킷 레이트 리미팅
# ============================================================================

H1_HORIZON = 240.0          # 4분
RPM_LIMIT = 60              # 분당 요청 60건
TPM_LIMIT = 60_000          # 분당 토큰 60,000개
REQ_RATE = RPM_LIMIT / 60.0        # 1.0 건/초
TOK_RATE = TPM_LIMIT / 60.0        # 1,000 토큰/초
REQ_CAP = 10                # 요청 버킷 버스트: 10초 분량(10건)
TOK_CAP = 20_000            # 토큰 버킷 버스트: 20초 분량


class TokenBucket:
    """고전 토큰 버킷: 일정 속도로 채워지고, cap을 넘지 않는다. 비용을 낼 수 있을 때만 통과."""

    def __init__(self, rate, cap):
        self.rate, self.cap = rate, cap
        self.tokens, self.t = cap, 0.0

    def refill(self, now):
        if now > self.t:
            self.tokens = min(self.cap, self.tokens + (now - self.t) * self.rate)
            self.t = now

    def take(self, now, cost):
        self.refill(now)
        if self.tokens >= cost:
            self.tokens -= cost
            return True
        return False


def gen_stream(parts, horizon, seed):
    """parts: [(라벨, 초당 도착률, 평균 토큰)] → 시간순 정렬된 [(도착 시각, 토큰 수)]"""
    reqs = []
    for k, (_label, rate, mean_tok) in enumerate(parts):
        rng = random.Random(seed + 17 * k)
        t = 0.0
        while True:
            t += rng.expovariate(rate)
            if t >= horizon:
                break
            tok = max(1, int(round(lognormal(rng, mean_tok, 0.35))))
            reqs.append((t, tok))
    reqs.sort()
    return reqs


MIXES = [
    ('A. 긴 프롬프트 쏠림', [('long', 0.35, 4000), ('small', 0.30, 300)]),
    ('B. 짧은 호출 폭주', [('tiny', 2.00, 30), ('small', 0.20, 300)]),
    ('C. 분 경계 버스트', 'burst'),
]


def gen_burst():
    """매 분 경계(60·120·180초) 직후 0.1초 안에 긴 요청 30건이 몰린다."""
    rng = random.Random(SEED + 999)
    reqs = []
    for minute in (1, 2, 3):
        for _ in range(30):
            reqs.append((minute * 60.0 + rng.uniform(0, 0.1), int(round(lognormal(rng, 4000, 0.35)))))
    reqs.sort()
    return reqs


def exp1_run(reqs, policy):
    rq_b, tk_b = TokenBucket(REQ_RATE, REQ_CAP), TokenBucket(TOK_RATE, TOK_CAP)
    u_rq, u_tk = TokenBucket(REQ_RATE, REQ_CAP), TokenBucket(TOK_RATE, TOK_CAP)
    minute_cnt, minute_id = 0, 0
    st = dict(total=len(reqs), gw_pass=0, ok=0, gw_429=0, up_429=0, pass_tokens=0)
    for t, tok in reqs:
        # --- 게이트웨이 입구 정책 ---
        if policy == 'fixed_rpm':                       # 고정 창: 분이 바뀌면 60건 리셋
            mid = int(t // 60.0)
            if mid != minute_id:
                minute_id, minute_cnt = mid, 0
            ok = minute_cnt < RPM_LIMIT
            if ok:
                minute_cnt += 1
        elif policy == 'bucket_rpm':                    # 버킷 RPM만
            ok = rq_b.take(t, 1)
        elif policy == 'bucket_tpm':                    # 버킷 TPM만
            ok = tk_b.take(t, tok)
        else:                                           # 둘 다: 둘 다 통과할 때만 함께 차감
            rq_b.refill(t); tk_b.refill(t)
            ok = rq_b.tokens >= 1 and tk_b.tokens >= tok
            if ok:
                rq_b.tokens -= 1; tk_b.tokens -= tok
        if not ok:
            st['gw_429'] += 1
            continue
        st['gw_pass'] += 1
        st['pass_tokens'] += tok
        # --- 업체(프로바이더)의 자체 한도: 같은 RPM·TPM을 버킷으로 강제 ---
        u_rq.refill(t); u_tk.refill(t)
        if u_rq.tokens >= 1 and u_tk.tokens >= tok:
            u_rq.tokens -= 1; u_tk.tokens -= tok
            st['ok'] += 1
        else:
            st['up_429'] += 1
    return st


def experiment_1():
    print('=' * 108)
    print('[1] RPM(요청 수) vs TPM(토큰 수) — 같은 분당 한도(RPM 60 · TPM 60,000)를 네 가지 정책으로 강제')
    print('=' * 108)
    print(f'가정: 버킷 RPM = 초당 1건 보충·버스트 {REQ_CAP}건 / 버킷 TPM = 초당 {TOK_RATE:,.0f}토큰 보충·버스트 {TOK_CAP:,}토큰 / 고정 창 RPM = 분마다 60건 리셋')
    print('업체도 같은 한도(RPM 60·TPM 60,000)를 자체 버킷으로 강제한다 — 게이트웨이가 놓친 초과분은 "업체 429"로 실패한다.')
    policies = [('fixed_rpm', '고정 창 RPM'), ('bucket_rpm', '버킷 RPM만'), ('bucket_tpm', '버킷 TPM만'), ('both', 'RPM+TPM 둘 다')]
    for name, spec in MIXES:
        reqs = gen_burst() if spec == 'burst' else gen_stream(spec, H1_HORIZON, SEED + 10)
        horizon = 180.0 if spec == 'burst' else H1_HORIZON
        tot_tok = sum(tok for _, tok in reqs)
        print()
        print(f'--- {name} — 요청 {len(reqs)}건 · 총 {tot_tok:,}토큰 ({horizon:.0f}초) · 평균 {tot_tok/len(reqs):,.0f}토큰/건 ---')
        if spec != 'burst':
            print(f'    요청률 {len(reqs)/horizon*60:.0f} RPM(한도 60) · 토큰률 {tot_tok/horizon*60/1000:.1f}k TPM(한도 60k)')
        hdr = f"{'정책':<14}| {'통과':>6} | {'성공 200':>8} | {'게이트웨이 429(즉시)':>18} | {'업체 429(늦게)':>13} | {'성공률':>7} | {'통과 토큰':>10}"
        print(hdr); print('-' * len(hdr))
        for key, label in policies:
            st = exp1_run(reqs, key)
            print(f"{label:<14}| {st['gw_pass']:>6} | {st['ok']:>8} | {st['gw_429']:>18} | {st['up_429']:>13} | "
                  f"{st['ok']/st['total']*100:>6.1f}% | {st['pass_tokens']:>10,}")


# ============================================================================
# 실험 2: 서킷 브레이커 + 자동 폴백(Primary → Fallback → Lite)
# ============================================================================

H2_HORIZON = 600.0
ARRIVAL_RATE = 1.5
OUTAGE = (180.0, 360.0)       # Primary 장애(과부하 503 + 타임아웃) 3분
THROTTLE = (430.0, 500.0)     # Primary 스로틀(429, Retry-After: 8초) 70초
TIMEOUT_S = 6.0


class CircuitBreaker:
    """닫힘 → (최근 10초 실패율 ≥ 50%, 최소 8건) → 열림(cooldown) → 반열림(프로브 1건) → 닫힘/열림"""

    def __init__(self, min_calls=8, fail_ratio=0.5, window=10.0, cooldown=20.0):
        self.min_calls, self.fail_ratio = min_calls, fail_ratio
        self.window, self.cooldown = window, cooldown
        self.state = 'closed'
        self.outcomes = deque()
        self.trip_time = 0.0
        self.open_until = 0.0
        self.open_total = 0.0
        self.trips = 0
        self.skipped = 0

    def allow(self, now):
        if self.state == 'closed':
            return True, False
        if self.state == 'open' and now >= self.open_until:
            self.state = 'half_open'          # 프로브 1건만 통과
            return True, True
        self.skipped += 1
        return False, False

    def record(self, now, ok, retry_after=None, is_probe=False):
        if self.state == 'half_open' and is_probe:
            if ok:
                self.state = 'closed'
                self.outcomes.clear()
                self.open_total += now - self.trip_time
            else:
                self.state = 'open'
                self.open_until = now + max(self.cooldown, retry_after or 0.0)
            return
        if self.state != 'closed':
            return
        self.outcomes.append((now, ok))
        while self.outcomes and now - self.outcomes[0][0] > self.window:
            self.outcomes.popleft()
        fails = sum(1 for _, o in self.outcomes if not o)
        total = len(self.outcomes)
        if not ok and retry_after:            # 429 + Retry-After는 그 시간만큼 즉시 연다
            self.state, self.trip_time, self.trips = 'open', now, self.trips + 1
            self.open_until = now + min(retry_after, 60.0)
            return
        if total >= self.min_calls and fails / total >= self.fail_ratio:
            self.state, self.trip_time, self.trips = 'open', now, self.trips + 1
            self.open_until = now + self.cooldown


def call_primary(rng, now):
    if OUTAGE[0] <= now < OUTAGE[1]:
        r = rng.random()
        if r < 0.70:
            return False, 503, 1.8, None
        if r < 0.82:
            return False, 'timeout', TIMEOUT_S, None
        return True, 200, lognormal(rng, 0.9, 0.45), None
    if THROTTLE[0] <= now < THROTTLE[1]:
        return False, 429, 0.4, 8.0
    if rng.random() < 0.01:
        return False, 503, 1.2, None
    return True, 200, lognormal(rng, 0.9, 0.45), None


def call_fallback(rng, now):
    busy = OUTAGE[0] <= now < OUTAGE[1]
    if rng.random() < (0.04 if busy else 0.02):
        return False, 503, 1.0, None
    if busy and rng.random() < 0.06:
        return False, 429, 0.4, 4.0
    return True, 200, lognormal(rng, 1.8 if busy else 1.1, 0.4), None


def call_lite(rng, now):
    if rng.random() < 0.01:
        return False, 503, 0.4, None
    return True, 200, lognormal(rng, 0.35, 0.35), None


CALLS = {'primary': call_primary, 'fallback': call_fallback, 'lite': call_lite}

STRATEGIES = [
    ('S0', '직접 호출 (재시도·폴백 없음)', ['primary'], False, 1),
    ('S1', '주 모델만 재시도 2회 (0.2·0.4초)', ['primary'], False, 3),
    ('S2', '서킷 브레이커만 (폴백 없음)', ['primary'], True, 1),
    ('S3', '폴백 체인만 (브레이커 없음)', ['primary', 'fallback', 'lite'], False, 1),
    ('S4', '서킷 브레이커 + 폴백 체인', ['primary', 'fallback', 'lite'], True, 1),
]


def simulate(s_idx, chain, use_cb, max_tries, arrivals):
    rng = random.Random(SEED + 1000 + s_idx)
    cb = {b: CircuitBreaker() for b in ('primary', 'fallback')} if use_cb else {}
    heap, seq = [], 0
    for i, a in enumerate(arrivals):
        heapq.heappush(heap, (a, seq, 0, i, None, None)); seq += 1

    req = {}
    done = []          # (성공여부, 최종 지연, 최종 백엔드, 도착 시각)
    calls = {'primary': 0, 'fallback': 0, 'lite': 0}
    fail_calls = {'primary': 0, 'fallback': 0, 'lite': 0}
    final_backend = {'primary': 0, 'fallback': 0, 'lite': 0, 'none': 0}
    win_calls = {'outage': {'primary': 0, 'fallback': 0, 'lite': 0},
                 'throttle': {'primary': 0, 'fallback': 0, 'lite': 0}}

    def schedule(t, kind, rid, b, payload):
        nonlocal seq
        heapq.heappush(heap, (t, seq, kind, rid, b, payload)); seq += 1

    def finish(t, rid, ok, backend):
        r = req[rid]
        done.append((ok, t - r['arr'], backend, r['arr']))
        final_backend[backend or 'none'] += 1

    def advance(t, rid):
        r = req[rid]
        while True:
            if r['idx'] >= len(chain):
                finish(t, rid, False, None); return
            b = chain[r['idx']]
            is_probe = False
            if b in cb and r['tries'] == 0:
                allowed, is_probe = cb[b].allow(t)
                if not allowed:
                    r['idx'] += 1; r['tries'] = 0
                    continue
            ok, _status, lat, ra = CALLS[b](rng, t)
            r['tries'] += 1
            if OUTAGE[0] <= t < OUTAGE[1]:
                win_calls['outage'][b] += 1
            elif THROTTLE[0] <= t < THROTTLE[1]:
                win_calls['throttle'][b] += 1
            schedule(t + lat, 1, rid, b, (ok, ra, is_probe))
            return

    while heap:
        t, _seq, kind, rid, b, payload = heapq.heappop(heap)
        if kind == 0:                                   # 도착
            req[rid] = {'arr': t, 'idx': 0, 'tries': 0}
            advance(t, rid)
        elif kind == 2:                                 # 같은 백엔드 재시도 (백오프 후)
            advance(t, rid)
        else:                                           # 완료
            ok, ra, is_probe = payload
            calls[b] += 1
            r = req[rid]
            if b in cb:
                if not ok:
                    fail_calls[b] += 1
                cb[b].record(t, ok, ra, is_probe)
            elif not ok:
                fail_calls[b] += 1
            if ok:
                finish(t, rid, True, b); continue
            if max_tries > 1 and r['tries'] < max_tries:
                backoff = 0.2 * (2 ** (r['tries'] - 1))
                schedule(t + backoff, 2, rid, None, None)
                continue
            r['idx'] += 1; r['tries'] = 0
            advance(t, rid)

    return done, calls, fail_calls, final_backend, cb, win_calls


def experiment_2():
    print()
    print('=' * 108)
    print('[2] 서킷 브레이커 + 자동 폴백 — 600초 · 1.5 rps(약 900건), Primary → Fallback → Lite')
    print('=' * 108)
    print('장애 ① 180~360초 Primary 과부하(503 70%·타임아웃 12%·성공 18%) / 장애 ② 430~500초 Primary 429 스로틀(Retry-After 8초)')
    print('서킷 브레이커: 최근 10초에 최소 8건·실패율 ≥ 50% → 20초 열림 / 429+Retry-After → 그 시간 열림 / 반열림이면 프로브 1건')
    arr_rng = random.Random(SEED + 3)
    arrivals, t = [], 0.0
    while True:
        t += arr_rng.expovariate(ARRIVAL_RATE)
        if t >= H2_HORIZON:
            break
        arrivals.append(t)
    n_tot = len(arrivals)
    n_out = sum(1 for a in arrivals if OUTAGE[0] <= a < OUTAGE[1])
    print(f'도착 {n_tot}건 (장애 ① 구간 {n_out}건, 장애 ② 구간 {sum(1 for a in arrivals if THROTTLE[0] <= a < THROTTLE[1])}건)')
    print()
    hdr = (f"{'전략':<32}| {'성공률':>7} | {'장애①성공':>8} | {'평균(ms)':>8} | {'p95(ms)':>8} | {'p99(ms)':>8} | "
           f"{'폴백':>5} {'Lite':>5} | {'Primary호출':>10} | {'CB열림(초)':>8}")
    print(hdr); print('-' * len(hdr))
    for s_idx, (code, name, chain, use_cb, max_tries) in enumerate(STRATEGIES):
        done, calls, fail_calls, final_b, cb, win_calls = simulate(s_idx, chain, use_cb, max_tries, arrivals)
        lats = [d[1] * 1000 for d in done]
        ok_all = sum(1 for d in done if d[0]) / len(done) * 100
        out_done = [d for d in done if OUTAGE[0] <= d[3] < OUTAGE[1]]
        ok_out = sum(1 for d in out_done if d[0]) / max(len(out_done), 1) * 100
        thr_done = [d for d in done if THROTTLE[0] <= d[3] < THROTTLE[1]]
        ok_thr = sum(1 for d in thr_done if d[0]) / max(len(thr_done), 1) * 100
        open_s = sum(c.open_total for c in cb.values())
        for c in cb.values():
            if c.state == 'open':
                open_s += H2_HORIZON - c.trip_time
        print(f"{code} {name:<29}| {ok_all:>6.1f}% | {ok_out:>7.1f}% | {statistics.fmean(lats):>8.0f} | "
              f"{pct(lats, 95):>8.0f} | {pct(lats, 99):>8.0f} | {final_b['fallback']:>5} {final_b['lite']:>5} | "
              f"{calls['primary']:>10} | {open_s:>8.0f}")
        detail = (f"    호출 수 Primary {calls['primary']}(실패 {fail_calls['primary']}) · Fallback {calls['fallback']}(실패 {fail_calls['fallback']}) · "
                  f"Lite {calls['lite']}(실패 {fail_calls['lite']}) · 브레이커 trips "
                  + (', '.join(f"{k}={v.trips}" for k, v in cb.items()) if cb else '없음')
                  + f" · 장애① 구간 호출 P/F/L = {win_calls['outage']['primary']}/{win_calls['outage']['fallback']}/{win_calls['outage']['lite']}"
                  + f" · 장애②(429) 구간 호출 P/F/L = {win_calls['throttle']['primary']}/{win_calls['throttle']['fallback']}/{win_calls['throttle']['lite']}"
                  + f" · 장애② 성공 {ok_thr:.1f}%")
        print(detail)


# ============================================================================
# 실험 3: PII 마스킹 → 복원
# ============================================================================

PATTERNS = [
    ('CARD', re.compile(r'(?<!\d)(\d{4})[-\s]?(\d{4})[-\s]?(\d{4})[-\s]?(\d{4})(?!\d)')),
    ('RRN', re.compile(r'(?<!\d)(\d{6})[-\s]?([1-8]\d{6})(?!\d)')),
    ('PHONE', re.compile(r'(?<!\d)(01[016789])[-.\s]?(\d{3,4})[-.\s]?(\d{4})(?!\d)')),
    ('EMAIL', re.compile(r'[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}')),
]
PLACEHOLDER = re.compile(r'\[(CARD|RRN|PHONE|EMAIL)_(\d+)\]')
ANY_TAG = re.compile(r'\[?\b(CARD|RRN|PHONE|EMAIL)_(\d+)\b\]?', re.IGNORECASE)


def find_pii(text):
    found = []
    for name, pat in PATTERNS:
        for m in pat.finditer(text):
            found.append((m.start(), m.end(), name, m.group(0)))
    found.sort(key=lambda x: (x[0], -(x[1] - x[0])))
    chosen, last_end = [], -1
    for s, e, name, val in found:
        if s >= last_end:
            chosen.append((s, e, name, val)); last_end = e
    return chosen


def mask_text(text):
    chosen = find_pii(text)
    mapping = {}
    counters = {}
    out, pos = [], 0
    for s, e, name, val in chosen:
        key = (name, val)
        if key not in mapping:
            counters[name] = counters.get(name, 0) + 1
            mapping[key] = f'[{name}_{counters[name]}]'
        out.append(text[pos:s]); out.append(mapping[key]); pos = e
    out.append(text[pos:])
    return ''.join(out), {v: k[1] for k, v in mapping.items()}, len(chosen)


def restore(text, mapping):
    for ph, orig in mapping.items():
        text = text.replace(ph, orig)
    return text


SAMPLE_MESSAGES = [
    '안녕하세요, 주민등록번호 900101-1234567 로 본인인증하려다 실패했어요. 연락처는 010-1234-5678 입니다.',
    '결제가 두 번 됐어요. 카드번호 4111-1111-1111-1111, 영수증은 minji.kim@example.com 으로 보내주세요.',
    '가입 이메일 minji.kim@example.com 을 다른 주소로 바꾸고 싶어요. 휴대폰 010.9876.5432 로 인증 문자 부탁해요.',
    '보호자 연락처 010 2222 3333 이고, 환자 등록번호 확인용 주민번호는 850505-2234567 입니다.',
    '법인카드 5555 4444 3333 2222 로 결제했는데 취소가 안 됐어요. 담당자 메일 ops.team@example.co.kr 로 회신 주세요.',
    '아이 계정이라서 제 번호 01012345678 로 인증했어요. 아이 주민번호는 120304-3234567 이에요.',
    '비밀번호 재설정 링크를 support@example.com 에서 받았는데 열리지 않아요. 다른 메일은 help.me+1@example.org 입니다.',
    '송금 계좌 확인차 다시 연락드려요. 제 번호는 010-5555-6666, 신분증 번호는 950718-1234567 입니다.',
]


def experiment_3():
    print()
    print('=' * 108)
    print('[3] PII 마스킹 → 복원 — 정규식 탐지, 가명 태그, 업체 전송문 검사, 모델 응답 복원')
    print('=' * 108)
    total_items, leaked, restored_ok, leftover = 0, 0, 0, 0
    print('--- 샘플 2건: 원문 → 마스킹 → (모델이 태그를 그대로 돌려줬다고 가정) → 복원 ---')
    for msg in SAMPLE_MESSAGES[:2]:
        masked, mapping, n = mask_text(msg)
        print('  원문  :', msg)
        print('  마스킹:', masked)
        print('  태그맵:', mapping)
        fake_model_out = f'확인했습니다. {masked} 관련 안내드립니다.'
        back = restore(fake_model_out, mapping)
        print('  복원  :', back)
        print('  원문 포함 정확 복원:', msg in back)
        print()
    for msg in SAMPLE_MESSAGES:
        masked, mapping, n = mask_text(msg)
        total_items += n
        leaked += len(find_pii(masked))                      # 업체로 나간 문장에 원문 PII가 남았나
        fake_out = f'안내드립니다. {masked}'
        back = restore(fake_out, mapping)
        leftover += len(PLACEHOLDER.findall(back))
        if all(orig in back for orig in mapping.values()):
            restored_ok += len(mapping)
    print(f'샘플 {len(SAMPLE_MESSAGES)}건: 탐지·마스킹 {total_items}건 · 업체 전송문에 남은 원문 PII {leaked}건 · '
          f'태그 {restored_ok}/{total_items} 복원 · 복원 후 남은 태그 {leftover}건')

    # --- 3a. 형식 변형 탐지율 ---
    print()
    print('--- 3a. 형식 변형별 탐지 (정규식 하나가 어디까지 잡나) ---')
    variants = [
        ('PHONE', '010-1234-5678', True), ('PHONE', '010 1234 5678', True),
        ('PHONE', '010.1234.5678', True), ('PHONE', '01012345678', True),
        ('PHONE', '+82 10-1234-5678', False),
        ('RRN', '900101-1234567', True), ('RRN', '900101 1234567', True),
        ('RRN', '9001011234567', True), ('RRN', '900101-5234567', True),
        ('RRN', '구공공일공일 일이삼사567', False),
        ('EMAIL', 'minji.kim@example.com', True), ('EMAIL', 'help.me+1@example.org', True),
        ('EMAIL', 'ops.team@example.co.kr', True), ('EMAIL', 'minji at example dot com', False),
        ('CARD', '4111-1111-1111-1111', True), ('CARD', '4111 1111 1111 1111', True),
        ('CARD', '4111111111111111', True), ('CARD', '4111-1111-1111-1111 (신한)', True),
    ]
    hit, exp, missed = 0, 0, []
    for typ, text, expected in variants:
        det = [(n, v) for _, _, n, v in find_pii(text)]
        got = len(det) > 0
        if expected:
            exp += 1
            hit += got
        if got != expected:
            missed.append(f'{typ} {text!r} → 기대 {expected}, 실제 {got}')
        if expected and not got:
            missed.append(f'{typ} {text!r} → 미탐지')
    print(f'  정형·변형 형식(공백·점·붙임·외국인번호·플러스태그): {hit}/{exp} 탐지')
    print(f'  의도한 미탐지 예시(정규식 한계): {[t for ty, t, ex in variants if not ex]}')
    print('  → 정규식은 "정해진 모양"만 잡는다. 국가번호(+82) 표기·음성/난독 표기·이름/주소 같은 비정형은 NER(예: Presidio Analyzer) 필요')

    # --- 3b. 모델이 태그를 그대로 돌려주지 않을 때 ---
    print()
    print('--- 3b. 모델 응답의 태그 900개(300요청×3개): 그대로 95%·소문자 3%·괄호 누락 1.5%·통째 누락 0.5% ---')
    rng = random.Random(SEED + 5)
    tag_pool = {'[EMAIL_1]': '원본이메일', '[PHONE_1]': '원본전화', '[RRN_1]': '원본주민번호'}
    tags = [list(tag_pool)[i % 3] for i in range(900)]
    counts = {'그대로': 0, '소문자': 0, '괄호 누락': 0, '통째 누락': 0}
    outs = []
    for tag in tags:
        r = rng.random()
        if r < 0.95:
            counts['그대로'] += 1; outs.append(f'{tag} 관련 안내입니다.')
        elif r < 0.98:
            counts['소문자'] += 1; outs.append(f'{tag.lower()} 관련 안내입니다.')
        elif r < 0.995:
            counts['괄호 누락'] += 1; outs.append(f'{tag.strip("[]")} 관련 안내입니다.')
        else:
            counts['통째 누락'] += 1; outs.append('관련 안내입니다.')
    first_pass, caught, recovered, dropped = 0, 0, 0, 0
    for o in outs:
        back = restore(o, tag_pool)
        if ANY_TAG.search(back):                              # 복원 후 남은 태그 → 사후 검사
            caught += 1
            norm = re.sub(r'\[?\b(CARD|RRN|PHONE|EMAIL)_(\d+)\b\]?',
                          lambda m: f'[{m.group(1).upper()}_{m.group(2)}]', back, flags=re.IGNORECASE)
            if any(v in restore(norm, tag_pool) for v in tag_pool.values()):
                recovered += 1
        elif any(v in back for v in tag_pool.values()):
            first_pass += 1
        else:
            dropped += 1
    n_tags = len(tags)
    print(f"  태그 {n_tags}개 중: 그대로 {counts['그대로']} · 소문자 {counts['소문자']} · 괄호 누락 {counts['괄호 누락']} · 통째 누락 {counts['통째 누락']}")
    print(f'  1차 정확 일치 복원 성공: {first_pass}/{n_tags} ({first_pass/n_tags*100:.1f}%)')
    print(f'  복원 후 남은 태그로 사후 검사에 걸린 수: {caught}건 → 2차 정규화 복원 성공 {recovered}건')
    print(f'  최종 복원: {first_pass+recovered}/{n_tags} ({(first_pass+recovered)/n_tags*100:.1f}%) · 응답에 태그가 아예 없어 누락으로 남은 수: {dropped}건')
    print('  → 통째 누락은 정규식으로 못 찾는다. "원문 태그 수 vs 응답 태그 수" 대조로 사람 검토 큐에 보낼 수 있다.')


if __name__ == '__main__':
    experiment_1()
    experiment_2()
    experiment_3()
````

### 실제 실행 결과 (`python3 ai_gateway_lab.py`)

```text
============================================================================================================
[1] RPM(요청 수) vs TPM(토큰 수) — 같은 분당 한도(RPM 60 · TPM 60,000)를 네 가지 정책으로 강제
============================================================================================================
가정: 버킷 RPM = 초당 1건 보충·버스트 10건 / 버킷 TPM = 초당 1,000토큰 보충·버스트 20,000토큰 / 고정 창 RPM = 분마다 60건 리셋
업체도 같은 한도(RPM 60·TPM 60,000)를 자체 버킷으로 강제한다 — 게이트웨이가 놓친 초과분은 "업체 429"로 실패한다.

--- A. 긴 프롬프트 쏠림 — 요청 187건 · 총 409,300토큰 (240초) · 평균 2,189토큰/건 ---
    요청률 47 RPM(한도 60) · 토큰률 102.3k TPM(한도 60k)
정책            |     통과 |   성공 200 |      게이트웨이 429(즉시) |    업체 429(늦게) |     성공률 |      통과 토큰
---------------------------------------------------------------------------------------------
고정 창 RPM      |    187 |      154 |                  0 |            33 |   82.4% |    409,300
버킷 RPM만       |    187 |      154 |                  0 |            33 |   82.4% |    409,300
버킷 TPM만       |    154 |      154 |                 33 |             0 |   82.4% |    255,743
RPM+TPM 둘 다   |    154 |      154 |                 33 |             0 |   82.4% |    255,743

--- B. 짧은 호출 폭주 — 요청 569건 · 총 32,953토큰 (240초) · 평균 58토큰/건 ---
    요청률 142 RPM(한도 60) · 토큰률 8.2k TPM(한도 60k)
정책            |     통과 |   성공 200 |      게이트웨이 429(즉시) |    업체 429(늦게) |     성공률 |      통과 토큰
---------------------------------------------------------------------------------------------
고정 창 RPM      |    240 |      141 |                329 |            99 |   24.8% |     13,884
버킷 RPM만       |    249 |      249 |                320 |             0 |   43.8% |     12,793
버킷 TPM만       |    569 |      249 |                  0 |           320 |   43.8% |     32,953
RPM+TPM 둘 다   |    249 |      249 |                320 |             0 |   43.8% |     12,793

--- C. 분 경계 버스트 — 요청 90건 · 총 340,352토큰 (180초) · 평균 3,782토큰/건 ---
정책            |     통과 |   성공 200 |      게이트웨이 429(즉시) |    업체 429(늦게) |     성공률 |      통과 토큰
---------------------------------------------------------------------------------------------
고정 창 RPM      |     90 |       18 |                  0 |            72 |   20.0% |    340,352
버킷 RPM만       |     30 |       18 |                 60 |            12 |   20.0% |    113,231
버킷 TPM만       |     18 |       18 |                 72 |             0 |   20.0% |     58,605
RPM+TPM 둘 다   |     18 |       18 |                 72 |             0 |   20.0% |     58,605

============================================================================================================
[2] 서킷 브레이커 + 자동 폴백 — 600초 · 1.5 rps(약 900건), Primary → Fallback → Lite
============================================================================================================
장애 ① 180~360초 Primary 과부하(503 70%·타임아웃 12%·성공 18%) / 장애 ② 430~500초 Primary 429 스로틀(Retry-After 8초)
서킷 브레이커: 최근 10초에 최소 8건·실패율 ≥ 50% → 20초 열림 / 429+Retry-After → 그 시간 열림 / 반열림이면 프로브 1건
도착 904건 (장애 ① 구간 262건, 장애 ② 구간 108건)

전략                              |     성공률 |    장애①성공 |   평균(ms) |  p95(ms) |  p99(ms) |    폴백  Lite |  Primary호출 |  CB열림(초)
---------------------------------------------------------------------------------------------------------------------------
S0 직접 호출 (재시도·폴백 없음)            |   63.2% |    15.3% |     1179 |     1800 |     6000 |     0     0 |        904 |        0
    호출 수 Primary 904(실패 333) · Fallback 0(실패 0) · Lite 0(실패 0) · 브레이커 trips 없음 · 장애① 구간 호출 P/F/L = 262/0/0 · 장애②(429) 구간 호출 P/F/L = 108/0/0 · 장애② 성공 0.0%
S1 주 모델만 재시도 2회 (0.2·0.4초)      |   74.2% |    51.1% |     2312 |    10200 |    10200 |     0     0 |       1476 |        0
    호출 수 Primary 1476(실패 805) · Fallback 0(실패 0) · Lite 0(실패 0) · 브레이커 trips 없음 · 장애① 구간 호출 P/F/L = 610/0/0 · 장애②(429) 구간 호출 P/F/L = 318/0/0 · 장애② 성공 2.8%
S2 서킷 브레이커만 (폴백 없음)             |   58.4% |     3.1% |      624 |     1800 |     2399 |     0     0 |        581 |      229
    호출 수 Primary 581(실패 53) · Fallback 0(실패 0) · Lite 0(실패 0) · 브레이커 trips primary=5, fallback=0 · 장애① 구간 호출 P/F/L = 49/0/0 · 장애②(429) 구간 호출 P/F/L = 6/0/0 · 장애② 성공 0.0%
S3 폴백 체인만 (브레이커 없음)             |  100.0% |   100.0% |     1676 |     4414 |     7649 |   298    17 |        904 |        0
    호출 수 Primary 904(실패 315) · Fallback 315(실패 17) · Lite 17(실패 0) · 브레이커 trips 없음 · 장애① 구간 호출 P/F/L = 262/200/14 · 장애②(429) 구간 호출 P/F/L = 108/106/1 · 장애② 성공 100.0%
S4 서킷 브레이커 + 폴백 체인              |   99.7% |    98.9% |     1038 |     2531 |     3687 |   236   144 |        559 |      347
    호출 수 Primary 559(실패 38) · Fallback 255(실패 19) · Lite 147(실패 3) · 브레이커 trips primary=3, fallback=13 · 장애① 구간 호출 P/F/L = 28/134/142 · 장애②(429) 구간 호출 P/F/L = 6/108/1 · 장애② 성공 100.0%

============================================================================================================
[3] PII 마스킹 → 복원 — 정규식 탐지, 가명 태그, 업체 전송문 검사, 모델 응답 복원
============================================================================================================
--- 샘플 2건: 원문 → 마스킹 → (모델이 태그를 그대로 돌려줬다고 가정) → 복원 ---
  원문  : 안녕하세요, 주민등록번호 900101-1234567 로 본인인증하려다 실패했어요. 연락처는 010-1234-5678 입니다.
  마스킹: 안녕하세요, 주민등록번호 [RRN_1] 로 본인인증하려다 실패했어요. 연락처는 [PHONE_1] 입니다.
  태그맵: {'[RRN_1]': '900101-1234567', '[PHONE_1]': '010-1234-5678'}
  복원  : 확인했습니다. 안녕하세요, 주민등록번호 900101-1234567 로 본인인증하려다 실패했어요. 연락처는 010-1234-5678 입니다. 관련 안내드립니다.
  원문 포함 정확 복원: True

  원문  : 결제가 두 번 됐어요. 카드번호 4111-1111-1111-1111, 영수증은 minji.kim@example.com 으로 보내주세요.
  마스킹: 결제가 두 번 됐어요. 카드번호 [CARD_1], 영수증은 [EMAIL_1] 으로 보내주세요.
  태그맵: {'[CARD_1]': '4111-1111-1111-1111', '[EMAIL_1]': 'minji.kim@example.com'}
  복원  : 확인했습니다. 결제가 두 번 됐어요. 카드번호 4111-1111-1111-1111, 영수증은 minji.kim@example.com 으로 보내주세요. 관련 안내드립니다.
  원문 포함 정확 복원: True

샘플 8건: 탐지·마스킹 16건 · 업체 전송문에 남은 원문 PII 0건 · 태그 16/16 복원 · 복원 후 남은 태그 0건

--- 3a. 형식 변형별 탐지 (정규식 하나가 어디까지 잡나) ---
  정형·변형 형식(공백·점·붙임·외국인번호·플러스태그): 15/15 탐지
  의도한 미탐지 예시(정규식 한계): ['+82 10-1234-5678', '구공공일공일 일이삼사567', 'minji at example dot com']
  → 정규식은 "정해진 모양"만 잡는다. 국가번호(+82) 표기·음성/난독 표기·이름/주소 같은 비정형은 NER(예: Presidio Analyzer) 필요

--- 3b. 모델 응답의 태그 900개(300요청×3개): 그대로 95%·소문자 3%·괄호 누락 1.5%·통째 누락 0.5% ---
  태그 900개 중: 그대로 861 · 소문자 22 · 괄호 누락 15 · 통째 누락 2
  1차 정확 일치 복원 성공: 861/900 (95.7%)
  복원 후 남은 태그로 사후 검사에 걸린 수: 37건 → 2차 정규화 복원 성공 37건
  최종 복원: 898/900 (99.8%) · 응답에 태그가 아예 없어 누락으로 남은 수: 2건
  → 통째 누락은 정규식으로 못 찾는다. "원문 태그 수 vs 응답 태그 수" 대조로 사람 검토 큐에 보낼 수 있다.
```

_원 출력의 `CB열림(초)`는 서킷 브레이커가 열려 있던 시간의 합입니다(S4는 primary+fallback 두 브레이커의 합). `장애① 성공`은 180~360초 구간에 도착한 262건 기준, `장애②(429)`는 430~500초 구간 108건 기준입니다._

### 결과 읽기 3가지

| 항목 | 실험 [1] · RPM vs TPM | 실험 [2] · 서킷 브레이커 + 폴백 | 실험 [3] · PII 마스킹 → 복원 |
|---|---|---|---|
| **핵심 표** | A(긴 프롬프트, 47 RPM·102.3k TPM): RPM만 → 통과 187 · **업체 429 33** · 통과 토큰 **409,300** vs TPM → 게이트웨이 429 33 · 업체 429 0 · 통과 255,743. B(짧은 호출, 142 RPM·8.2k TPM): TPM만 → 통과 569 · **업체 429 320** vs 버킷 RPM → 통과 249 · 게이트웨이 429 320 · 업체 429 0; **고정 창은 통과 240이지만 업체 429 99 → 성공 141(버킷 249)**. C(분 경계 버스트, 90건·340,352토큰): 고정 창 90건 통과 → **업체 429 72·성공 18** vs TPM 버킷 18건 통과·업체 429 0 | S0 **63.2%** / 장애① **15.3%** / p99 6,000ms / 주 모델 904. S1 재시도 **74.2%** / 51.1% / p99 **10,200ms** / 주 모델 **1,476**(실패 805). S2 브레이커만 **58.4%** / 3.1% / 평균 624ms. S3 폴백만 **100%** / p95 **4,414ms**·p99 **7,649ms** / 주 모델 904(실패 315). S4 브레이커+폴백 **99.7%** / 98.9% / p95 **2,531ms**·p99 **3,687ms** / 주 모델 **559**(실패 38) | 샘플 8건: PII **16건 100% 마스킹** · 업체 전송문 **원문 0건** · **16/16 복원** · 잔여 태그 0. 정형·변형 형식 **15/15 탐지**, 미탐지 3유형(+82·음독·`at/dot` 이메일). 태그 900개: 그대로 861 · 소문자 22 · 괄호 누락 15 · 통째 누락 2 → 1차 복원 **95.7%** → 사후 검사 37건 → 2차 정규화 복원 → **898/900(99.8%)**, 통째 누락 2건 검출 |
| **왜** | 세 정책의 **성공률 천장은 같다**(82.4 / 43.8 / 20.0%) — 토큰을 만들어 낼 수 없어서 업체 한도가 진짜 상한이다. 게이트웨이 정책이 바꾸는 것은 **어디서(즉시 vs 왕복 1~2초 뒤)·무엇이 거절되는가**, **헛된 업체 호출**, **업체로 나간 초과 토큰**, **고정 창의 폭주 실패**다 | 재시도는 같은 그룹에 **정상 배포가 있을 때만** 값을 하고(단일 배포면 대기만 10.2초), 브레이커는 "빠른 실패"로 **성공률을 깎는다**(58.4% < 직접 호출 63.2%). 폴백은 성공률을 지키지만 **언제나 고장 난 문을 먼저 두드린 뒤**라 느리다(S3 p99 7.6초). 셋을 합치면 장애 구간 주 모델 호출이 **262→28회(9.4배↓)** 로 줄고 p99가 **7,649→3,687ms** 로 내려간다 | 태그를 정확히 그대로 돌려주면 복원은 100%지만, 현실의 모델은 소문자·괄호 누락·통째 누락을 섞는다(4.3%). **잔여 태그 정규식**이 37건(4.1%)을 잡아 2차 정규화로 되돌리고, **원문 태그 수 대조**가 통째 누락 2건을 찾는다. 정규식은 정형만 잡고 국가번호·음독·이름·주소는 NER이 필요하다 |
| **실무 결론** | 한도는 **RPM+TPM 둘 다**, 버킷으로(고정 창 금지), 게이트웨이 한도 < 업체 한도. 429에 `Retry-After`·남은 토큰 헤더. TPM은 응답 후 정산이라 **best-effort** — 입력 사전 계산 + `max_tokens` 예약[^1][^3][^6] | 재시도(1~2회) → 폴백(같은 등급 타 공급자·리전) → Lite(허용 요청만)의 **3단 계층** + 모든 백엔드에 서킷 브레이커 + 429는 `Retry-After`만큼 연다. 스트리밍은 첫 토큰 전까지만 폴백[^7]. **강등률**(Lite 15.9%)·브레이커 열림 시간·호출 수를 대시보드에[^11] | 마스킹 → 태그맵(요청 범위·TTL) → 복원 → **사후 검증**(잔여 태그 + 태그 수 대조)까지가 한 묶음. 복원을 켜면 스트리밍이 막힐 수 있고[^5], NER·합성 값 선택·정책 범위는 법무·DPO와 계약으로 정한다 |

> **시뮬레이터 가정의 한계**: 실험 [1]의 한도(RPM 60·TPM 60,000)·버킷 버스트(요청 10건·토큰 20,000)·토큰 분포(로그노말)는 **가정값**입니다. 실험 [2]의 지연(주 모델 평균 0.9초·대체 1.1초·Lite 0.35초)·장애 확률(503 70%·타임아웃 12%·성공 18%)·과부하 대체 모델(평균 1.8초·429 6%)·브레이커 임계(10초 8건·실패율 50%·20초)는 문헌·문서의 동작 원리를 단순화한 장난감 파라미터입니다. 실험 [3]의 형식 변형·태그 변형 비율(그대로 95%·소문자 3%·괄호 누락 1.5%·통째 누락 0.5%)은 모델에 따라 크게 다르므로, 절대값이 아니라 **"어느 순간 무엇이 먼저 무너지고, 어떤 정책이 무엇을 바꾸는가"** 의 구조와 상대 비교만 읽어 주세요. 실제 결정은 대상 모델·대상 공급자로 직접 부하·장애 시험을 한 뒤 내려야 합니다.

---

## 🧱 실무 수치와 도구: 2026년 12월 기준 게이트웨이 4종 비교

| 기능 | LiteLLM Proxy | Envoy AI Gateway | Kong AI Gateway | Azure API Management |
|---|---|---|---|---|
| **토큰/요청 한도** | 키·팀·조직·모델별 `rpm_limit`·`tpm_limit`, ITPM/OTPM 분리[^1] | Global rate limit(사용자×모델), `llmRequestCosts`(입력·캐시·출력·합계·CEL 가중치)[^3] | AI Rate Limiting Advanced: `total_tokens`·`prompt_tokens`·`completion_tokens`·`cost`[^4] | `llm-token-limit` 정책: 분당 토큰 + 기간 quota, 구독 키·IP 등 임의 counter-key, 프롬프트 토큰 사전 계산[^6] |
| **계상 시점** | 추정 예약 → 응답 후 실사용 대체. TPM은 best-effort[^1][^11] | 응답 완료 후 차감. 스트리밍은 끝까지 허용 후 다음 요청부터 429[^3] | 응답 usage 차감, 다음 요청부터 반영 — 동시 요청은 초과 가능[^4] | `estimate-prompt-tokens`로 입력 사전 계산[^6] |
| **폴백·장애** | `fallbacks`·`num_retries`·`cooldown_time`·`allowed_fails`·`Retry-After` 존중[^2] | Envoy Gateway 정책 계층(이 글에서 확인한 문서 범위 밖) | AI Proxy Advanced | 백엔드 풀 priority·weight·retry, circuit breaker(`Retry-After`로 열림 시간), 모델 alias 크로스 프로바이더 폴백[^6][^7] |
| **PII 마스킹** | 미들웨어로 조합(이 글에서 확인한 범위 밖) | 이 글에서 확인한 범위 밖 | AI PII Sanitizer: placeholder·synthetic·custom·복원[^5] | 이 글에서 확인한 범위 밖 |
| **숨은 함정** | 모델별 한도(`model_tpm_limit`)를 넘으면 fallback이 있으면 폴백으로 200을 주지만, 키·팀 단위 `tpm_limit`은 폴백도 막는다[^1] | 캐시 토큰·추론 토큰까지 CEL로 가중할 수 있어 "어떤 토큰을 셀지" 정책 결정이 필요[^3] | 복원(OUTPUT/BOTH) 켜면 스트리밍 비활성화[^5] | 스트리밍은 첫 토큰 전까지만 폴백 가능[^7] |

> 표의 "확인한 문서 범위 밖"은 그 제품에 그 기능이 없다는 단언이 아니라, 이 글에서 참조한 문서에서 확인하지 못했다는 뜻입니다. 도입 전에는 각 제품의 최신 문서를 다시 확인하세요.

**LiteLLM 설정 예시** — 필드 이름은 문서 기준, 모델 이름·숫자는 자리표시입니다.

```yaml
# LiteLLM Proxy — 토큰 한도 + 자동 폴백 + 쿨다운 (개념 예시)
model_list:
  - model_name: primary
    litellm_params:
      model: openai/<주모델>
      api_key: os.environ/PRIMARY_API_KEY
      rpm: 500
      tpm: 400000            # 배포 단위 한도(라우팅 판단용)
  - model_name: fallback
    litellm_params:
      model: anthropic/<대체모델>
      api_key: os.environ/FALLBACK_API_KEY
      rpm: 300
      tpm: 250000
  - model_name: lite
    litellm_params:
      model: openai/<소형모델>
      api_key: os.environ/LITE_API_KEY

router_settings:
  fallbacks: [{"primary": ["fallback", "lite"]}]
  num_retries: 1
  allowed_fails: 3           # 쿨다운 전 허용 실패 수
  cooldown_time: 20          # 기본 5초. 429의 Retry-After가 있으면 그 값을 우선

general_settings:
  token_rate_limit_type: total   # input | output | total (기본 total)
```

- **키(클라이언트) 단위 한도**는 `/key/generate`의 `rpm_limit`·`tpm_limit`(또는 `model_tpm_limit` 맵)으로 따로 겁니다.[^1] 배포 단위 `tpm`은 기본적으로 **라우팅 판단용**이고, `enforce_model_rate_limits`를 켜야 hard limit이 됩니다.[^11]
- 인증서·비밀 키는 환경변수(`os.environ/...`)로만 참조하고, 로그·트레이스에는 **마스킹된 프롬프트**만 남기는 미들웨어를 같은 파이프라인에 둡니다.

---

## 🎯 SA 면접 방어 포인트 3가지

### 1. "TPM/RPM 한도를 설계해 보세요. 요청 수 기준이면 충분하지 않나요?"

**"요청 한 건의 무게가 수천 배 차이 나서 RPM만으로는 부족합니다. 같은 한도에서도 긴 프롬프트 쏠림엔 TPM이, 짧은 호출 폭주엔 RPM이 먼저 뚫립니다. 그래서 RPM·TPM을 둘 다 토큰 버킷으로 걸고, TPM은 응답 후 정산되는 best-effort라는 점을 전제로 설계합니다."**

- **숫자로 말하기**: 실험 [1] A에서 요청은 47 RPM(한도 60의 78%)인데 토큰은 102.3k TPM(171%) — RPM만 보는 게이트웨이는 187건을 다 통과시켜 **33건이 업체 429**, 통과 토큰 **409,300**(한도+버스트 260,000의 1.6배). B에서는 토큰이 8.2k TPM(14%)으로 한참 남았는데 요청이 142 RPM(237%) — TPM만 보는 게이트웨이는 569건을 통과시켜 **320건이 업체 429**.
- **고정 창을 쓰면 안 되는 이유**: C에서 분 경계마다 30건이 몰리자 고정 창은 90건·340,352토큰을 한꺼번에 통과시켜 **업체 429 72건·성공 18건**이었습니다. 토큰 버킷(초당 보충+버스트 cap)은 18건 통과·업체 429 0건. B에서도 고정 창은 순간 버스트가 업체의 버스트 용량을 넘겨 **성공 141건**에 그쳤습니다(버킷 249건).
- **정산 시점까지 말하면**: 토큰은 응답이 끝나야 정확히 압니다 — LiteLLM은 추정 예약 후 실사용 대체(TPM best-effort),[^1] Envoy AI Gateway는 응답 완료 후 차감이라 스트리밍은 끝까지 허용하고 다음 요청부터 막습니다.[^3] 그래서 ① 입력은 사전 계산([^6] `estimate-prompt-tokens`), 출력은 `max_tokens` 예약, ② **게이트웨이 한도를 업체 한도의 90~95%** 로, ③ 429에 `Retry-After`·남은 토큰 헤더, ④ 한도는 키·팀·모델 단위로.
- **한 줄**: *"토큰 리미터는 처리량을 늘리는 장치가 아니라, 초과분을 게이트웨이에서 예측 가능한 429로 받아 클라이언트에 기다리라고 말하거나 다른 모델로 보내게(폴백) 만드는 장치입니다. 성공률의 천장은 업체 쿼터가 정하고, 게이트웨이는 그 천장에 부딪히는 방식을 정합니다."*

### 2. "모델이 죽었을 때 성공률과 지연을 어떻게 지키시겠어요?"

**"재시도·폴백·서킷 브레이커는 서로 다른 세 도구로 조합합니다. 재시도는 같은 그룹 안에서, 폴백은 다른 모델로, 브레이커는 고장 난 백엔드를 후보에서 빼는 일입니다. 셋을 합친 전략만이 성공률과 p99를 동시에 지킵니다."**

- **실측 비교**: 직접 호출 **63.2%·장애 구간 15.3%** → 재시도만 **74.2%·p99 10,200ms·주 모델 호출 1,476(절반 이상 실패)** → 브레이커만 **58.4%**(빠른 실패는 성공이 아닙니다) → 폴백만 **100%지만 p95 4,414ms·p99 7,649ms·주 모델 904회 헛호출** → 브레이커+폴백 **99.7%·p95 2,531ms·p99 3,687ms·주 모델 호출 559, 장애 구간 262→28회**.
- **오류 종류별 처방**: 429·5xx·타임아웃은 재시도(같은 모델 그룹에 정상 배포가 남아 있을 때만 대기 0초로) 후 폴백, context window·content policy는 재시도 없이 전용 폴백, 400·401은 즉시 실패.[^2] 429 + `Retry-After`는 그 시간만큼 브레이커를 엽니다(APIM circuit breaker의 동적 열림 시간, LiteLLM 쿨다운).[^2][^6]
- **스트리밍 제약**: 스트림이 시작되면 첫 토큰 전까지만 폴백할 수 있습니다.[^7] 스트리밍이 중요한 요청은 "첫 토큰 타임아웃"을 짧게 잡아 폴백 여지를 남깁니다.
- **부작용까지 말하기**: 실험 [2]의 S4는 폴백 모델이 과부하로 429를 내면 `Retry-After: 4초`만큼 폴백 브레이커가 열려(13회) 그동안 요청이 **Lite로 강등**됩니다 — 장애 구간에서 **Lite 호출 142회**, 전체 Lite 최종 144건(15.9%). 그래서 "어떤 요청은 Lite로 보내지 않는다"는 **품질 계약**, 폴백 모델의 용량·쿨다운 튜닝, **강등률 지표**가 필요합니다.
- **한 줄**: *"브레이커는 폴백과 짝을 이룰 때만 사용자 성공률을 지킵니다. 그리고 마지막 폴백 모델은 지연과 가용성을 얻고 답의 품질을 지불하는 곳이라, 강등률을 SLO로 감시합니다."*

### 3. "PII 마스킹은 어떻게 설계하고, 복원은 왜 필요하죠?"

**"원문을 외부 모델에 보내지 않으면서도 대화 맥락을 유지하려면, 개인정보를 가명 태그로 바꾸고 응답에서 되돌리는 복원 가능한 마스킹을 씁니다. 단, 태그맵은 요청 범위·짧은 TTL로만 두고 로그·트레이스·캐시에는 태그만 남깁니다."**

- **실측**: 샘플 8건에서 PII 16건을 100% 마스킹, 업체 전송문에 남은 원문 **0건**, 태그 16/16 복원, 복원 후 잔여 태그 0건. 정형·변형 형식은 **15/15 탐지**했지만 `+82 10-1234-5678`·음독·"minji at example dot com" 3유형은 놓쳤습니다 — 정규식은 "정해진 모양"만 잡으므로 **NER(Presidio Analyzer 등)** 를 함께 씁니다.[^10]
- **복원은 생각보다 잘 깨진다**: 모델이 태그 900개 중 39개(4.3%)를 소문자·괄호 누락·통째 누락으로 돌려줬을 때 1차 정확 일치 복원은 **95.7%(861/900)**. 복원 후 남은 태그를 정규식으로 검사해 37건을 잡아 2차 정규화 복원 → **99.8%(898/900)**, 통째 누락 2건은 "원문 태그 수 vs 응답 태그 수" 대조로 검토 큐에 보냅니다.
- **방식 선택**: `[EMAIL_1]` 가명 태그(복원 가능), 합성 값(synthetic: 형식·패턴 유지, 복원 불필요), AES `encrypt`/`decrypt`(Presidio 연산자),[^10] 해시+솔트(같은 값 같게, 복원 불가 — 참조 무결성이 필요할 때만 솔트 보관). Kong AI PII Sanitizer는 placeholder·synthetic·custom·복원을 제공하고, 출력 마스킹·복원을 켜면 **스트리밍이 비활성화**됩니다.[^5]
- **경계**: 마스킹은 전송 개인정보를 최소화하는 기술적 조치이지 법적 판단의 대체가 아닙니다 — 마스킹 대상 항목·방식·예외·태그맵 보관 기간을 고객 DPO·법무와 계약으로 정합니다.
- **한 줄**: *"마스킹은 탐지 → 태그 → 복원 → 사후 검증(잔여 태그 + 태그 수 대조)까지가 한 묶음이고, 개인정보가 흐르는 곳(프롬프트 입력·응답·로그·트레이스·캐시 키)마다 같은 정책을 겁니다."*

### ✅ 프로덕션 체크리스트

- [ ] **한도 정의**: RPM + TPM(입력/출력 분리 가능) 둘 다, 키·팀·모델 단위. 게이트웨이 한도는 업체 한도의 90~95%.
- [ ] **버킷 파라미터**: 초당 보충(한도÷60) + 버스트 cap, 고정 창 금지. 429 본문에 어느 한도인지 + `Retry-After` + 남은 토큰 헤더.
- [ ] **정산 전제**: TPM은 응답 후 정산(best-effort) — 입력 사전 계산, `max_tokens` 예약, 스트리밍 초과 허용 정책 명시.
- [ ] **오류 분류**: 429·5xx·타임아웃 → 재시도(1~2회, 백오프+지터) → 폴백 / 400·401·content-policy → 즉시 실패 / context-window → 전용 폴백.
- [ ] **브레이커**: 최소 호출 수·실패율·쿨다운(기본 5~20초, 429의 `Retry-After` 존중)·반열림 프로브 1건. **모든 폴백 백엔드에도** 건다.
- [ ] **폴백 체인**: Primary → Fallback(같은 등급의 타 공급자·리전) → Lite(강등 허용 요청만). 스트리밍은 첫 토큰 전까지만 폴백. Lite 품질은 evals로 확인.
- [ ] **지표**: 폴백률·**Lite 강등률**·브레이커 열림 시간·백엔드별 호출·실패 수를 11편 관측성(OTel) 대시보드에, 강등률을 SLO로.
- [ ] **PII**: 탐지(NER+정규식) → 태그 스키마(`[TYPE_n]`, 같은 값 같은 태그) → 요청 범위 태그맵·짧은 TTL·로그 금지 → 복원 → 사후 검증(잔여 태그 + 태그 수 대조). 출력·로그·캐시·트레이스에도 같은 정책. 스트리밍과 복원의 충돌 여부 결정.
- [ ] **카오스 테스트**: 공급자 503·타임아웃·429(`Retry-After`)·과부하 폴백 모델을 주입해 p95/p99·강등률·브레이커 동작을 배포 전에 측정.

---

## ✅ 한 줄 정리
> 엔터프라이즈 AI 게이트웨이는 모델 앞의 **안내 데스크**다 — 요청이 아니라 **토큰으로 세고(TPM 토큰 버킷)**, 고장 난 모델은 **회로를 끊어 건너뛰고(브레이커+폴백)**, 개인정보는 **가명 태그로 바꿔 내보낸 뒤 돌아오면 되돌린다(PII 마스킹·복원)**. 세 기능은 결국 같은 원칙 위에 있다: **모델에게 넘기기 전에 리소스·실패·데이터의 계약을 게이트웨이에서 명시적으로 정한다.** 비교는 성공률 하나가 아니라 **성공률 · p95/p99 · 강등률 · 업체 호출 수** 세트로 한다.

[^1]: LiteLLM, "Rate limits" — 키·팀·조직·모델별 `rpm_limit`·`tpm_limit`, ITPM/OTPM, `token_rate_limit_type`, 추정 예약→실사용 대체, TPM best-effort, 429 `retry-after`·`x-ratelimit-*` 헤더, 모델별 한도와 폴백 — https://docs.litellm.ai/docs/proxy/rate_limits
[^2]: LiteLLM, "Retries, fallbacks and cooldowns" — 재시도·폴백·쿨다운의 scope 차이, 오류 종류별 재시도 여부, `max_fallbacks` 기본 5, `cooldown_time` 기본 5초, `allowed_fails` 기본 3, `Retry-After` 최대 60초, 백오프 0.5→8초 + 지터 — https://docs.litellm.ai/docs/router/learn/reliability
[^3]: Envoy AI Gateway, "Usage-based Rate Limiting" — 응답 완료 후 토큰 차감, 스트리밍은 끊지 않고 다음 요청부터 429, `llmRequestCosts`(InputToken·CachedInputToken·OutputToken·TotalToken·CEL), QuotaPolicy와의 차이 — https://aigateway.envoyproxy.io/docs/0.1/capabilities/usage-based-ratelimiting/
[^4]: Kong, "AI Rate Limiting Advanced" — `total_tokens`·`prompt_tokens`·`completion_tokens`·`cost` 토큰 계상 전략, 응답 후 다음 요청부터 반영, 동시 요청이 한도를 넘을 수 있음 — https://developer.konghq.com/plugins/ai-rate-limiting-advanced/
[^5]: Kong, "AI PII Sanitizer" — `PLACEHOLDER{i}`·synthetic·custom·credentials 마스킹, 동일 값 동일 자리표시자, 복원(`recover_redacted`), OUTPUT/BOTH·복원 시 스트리밍 비활성화 — https://developer.konghq.com/plugins/ai-sanitizer/
[^6]: Microsoft Learn, "AI gateway capabilities in Azure API Management" — `llm-token-limit` 정책(TPM·기간 quota·counter-key·`estimate-prompt-tokens`), 백엔드 풀 로드 밸런서(round-robin·weighted·priority·session-aware), `Retry-After` 기반 동적 circuit breaker — https://learn.microsoft.com/en-us/azure/api-management/genai-gateway-capabilities
[^7]: Microsoft, "AI Landing Zones — AI gateway resiliency" — priority(낮을수록 우선)·weight, 429/503 시 다음 멤버, 모델 alias 크로스 프로바이더 폴백, **스트리밍은 첫 토큰 전까지만** 폴백 — https://azure.github.io/AI-Landing-Zones/ai-gateway-landing-zone/resiliency/resiliency/
[^8]: OpenAI, "Rate limits" — RPM·RPD·TPM·TPD·IPM 중 먼저 닿는 한도, `x-ratelimit-limit-tokens`·`x-ratelimit-remaining-tokens`·`x-ratelimit-reset-tokens` 헤더, `slow_down`·`server_is_overloaded` — https://developers.openai.com/api/docs/guides/rate-limits
[^9]: OpenAI Help Center, "Troubleshooting API rate limits and 429 errors" — 표시된 간격보다 짧은 구간(예: 60 RPM을 1초 단위)으로 강제될 수 있어 짧은 버스트에 429가 날 수 있음 — https://help.openai.com/en/articles/5955604-troubleshooting-api-rate-limits-and-429-errors
[^10]: Microsoft Presidio, "Presidio Anonymizer" — replace·redact·mask·hash(솔트)·encrypt/decrypt 연산자, 참조 무결성을 위한 솔트 관리 주의 — https://github.com/microsoft/presidio/blob/main/docs/anonymizer/index.md
[^11]: LiteLLM, "Proxy — Load Balancing" — `enforce_model_rate_limits`, RPM은 hard limit·TPM/TPD는 best-effort("이미 한도를 넘은 상태면 차단"), 한도 초과 시 같은 그룹 재시도·그룹 폴백 — https://docs.litellm.ai/docs/proxy/load_balancing
