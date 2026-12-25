---
title: "[AI SA 실전 16] 구조화 출력(Structured Outputs) — JSON 깨짐 0%를 보장하면서 추론 품질과 지연까지 지키는 법"
date: 2026-12-26 08:00:00 +0900
categories: [Project, AI SA 실전]
tags: [StructuredOutputs, ConstrainedDecoding, FSM, xgrammar, Outlines, vLLM, JSONSchema, LLMServing, SolutionArchitect, AI]
image:
  path: /assets/img/posts/2026-12-26-ai-sa-16-structured-outputs.png
  alt: 격자 스텐실이 덮인 아치형 게이트 앞으로 토큰 큐브가 컨베이어를 타고 들어와, 틀에 맞는 큐브만 통과해 초록 큐브 타워로 정돈되고 빨간 가시 토큰은 옆 슈트로 떨어져 거부함에 쌓이는 3D 아이소메트릭 일러스트
---

*"프롬프트에 'JSON으로만 답해'라고 열 번 썼는데, 열한 번째 요청에서 모델이 "네, 아래와 같습니다:" 하고 문장을 붙였습니다. 파서가 죽고, 재시도가 붙고, 그날 밤 배치가 밀렸습니다. strict Structured Outputs를 켜면 이 문제는 끝나는 건가요? 그런데 어제는 스키마를 켠 뒤로 숫자 문제 정답률이 떨어졌다는 얘기도 들었습니다."*

[AI 기초 23] [구조화 출력: JSON 스키마로 LLM 응답을 서류 양식에 가두는 법](/posts/ai-basics-23-structured-outputs/)에서 **"부탁 → JSON 모드 → 스키마 강제 → 검증·복구"** 네 칸 사다리를 정리했습니다. 그 글은 "어떤 순서로 방어선을 쌓나"를 다뤘죠. 오늘은 세 번째 칸 — **스키마 강제(Structured Outputs)가 엔진 안에서 실제로 무슨 일을 하는가**를 파고듭니다.

[06편 vLLM 서빙 최적화](/posts/ai-sa-06-vllm-serving-optimization/)에서 **토큰은 디코드 스텝마다 샘플러가 고른다**는 것, [14편 프리픽스 캐싱](/posts/ai-sa-14-prefix-caching-routing/)에서 TTFT, [15편 추측 디코딩](/posts/ai-sa-15-speculative-decoding/)에서 **드래프트 토큰을 타겟 모델이 검증**하는 이야기를 했는데, 구조화 출력은 정확히 그 샘플러 앞에 끼어드는 장치입니다. 15편의 드래프트 토큰도 스텐실(문법)을 통과해야 수락되고요.

핵심을 먼저 말하면 이렇습니다. **프롬프트로 부탁한 JSON은 확률이고, 스키마로 강제한 JSON은 제약입니다.** 다만 그 제약에는 공짜가 아닌 대가가 두 개 붙습니다 — 스키마를 문법으로 컴파일하는 지연(캐시로 다스림), 그리고 필드 순서에 따라 사라지는 추론 공간(필드 순서 설계로 다스림)입니다.

![격자 스텐실이 덮인 아치형 게이트 앞으로 토큰 큐브가 컨베이어를 타고 들어와, 틀에 맞는 큐브만 통과해 초록 큐브 타워로 정돈되고 빨간 가시 토큰은 옆 슈트로 떨어져 거부함에 쌓이는 3D 아이소메트릭 일러스트](/assets/img/posts/2026-12-26-ai-sa-16-structured-outputs.png)
_격자 스텐실(문법 마스크)을 통과한 토큰만 남는다. 틀에 맞지 않는 토큰(빨간 가시)은 그 자리에서 선택지가 −∞가 되어 거부 슈트로 떨어지고, 통과한 큐브는 정해진 순서대로 타워가 된다_

> **이 글에서 하는 일**: 외부 패키지·GPU·API 없이 파이썬 3 표준 라이브러리만으로 도는 실습 코드 3개로 **구조화 출력의 원리와 대가**를 수치로 확인합니다.
>
> - **자유 생성 vs FSM 로짓 마스킹** (티켓 분류 스키마, 각 10,000회 샘플): 자유 생성은 **97.45%** 통과 — JSON 파싱 실패 1.26% + 스키마 위반 1.29% = 실패 **2.55%**, 성공까지 평균 **1.0262회** 시도. 로짓 마스킹은 **100.00%**(실패 0건). 평균적으로 어휘의 **6.3%**만 허용된 토큰이다.
> - **스키마 컴파일 vs 토큰당 마스크 적용** (가상 어휘 128,000개): 컴파일은 필드 1개 **6.8 µs** → 48개 **165.6 µs**로 상태 수에 비례해 커지는데, 토큰당 마스크 적용은 **0.48~0.51 µs**로 스키마 크기와 무관하게 평평하다. K=48의 컴파일 1회는 **약 323토큰어치**.
> - **`answer` 단독 스키마 vs `reasoning` 선행 스키마**: 추론 홉이 1개면 차이 **0.00pp**, 4개 **+2.02pp**, 8개 **+8.77pp**, 12개 **+18.67pp**. 필드를 `answer` **뒤**에 둔 역순 스키마는 단독 스키마와 정확도가 똑같다 — 디코딩이 왼쪽에서 오른쪽이라서다.

---

## 🍳 일상 비유: "자유 서술 답안지 vs 빈칸만 뚫린 스텐실(OMR 카드)"

### 1. 프롬프트 부탁 = 자유 서술 답안지에 "혹시 OMR처럼 써 주세요"라고 적어 둔 것
"JSON으로만 답해"라고 쓴 프롬프트는 **여백에 부탁을 적어 둔 자유 서술 답안지**입니다. 열 번 중 아홉 번은 지켜요. 그런데 여백에 `// 참고` 메모를 쓰거나(`// note`), 마크다운 코드펜스로 감싸거나, 보기 밖의 단어(`"urgent"`)를 적거나, 쉼표 자리에 다른 키를 씁니다. 그 한 번이 파서를 죽입니다. 실습 [1]에서 이 실패율이 **2.55%**였고요 — "프로덕션에서 1~3% 파싱 장애"라는 체감과 같은 자리입니다.

### 2. 스키마 강제 = 빈칸만 뚫린 **스텐실**
구조화 출력은 부탁이 아니라 **도구**입니다. 모델이 다음 토큰의 점수(로짓)를 다 계산한 **뒤**, 샘플링 직전에 **"이 자리에 들어올 수 있는 토큰"만 남기고 나머지의 로짓을 `−∞`로 덮습니다.** 확률이 0이니 아무리 뽑아도 칸 밖으로 나갈 수 없습니다. 2B 연필로 아무리 세게 칠해도 OMR 칸 밖에는 찍히지 않는 것과 같아요. 이게 **Guided/Constrained Decoding**이고, OpenAI도 공식 글에서 "스키마로 허용된 토큰만 남기고 나머지의 확률을 0으로 낮춘다"고 설명합니다.

### 3. 스텐실 도안은 어디서 오나: JSON Schema → 문법 → 오토마타
`{"category": enum(3), "priority": enum(3), "needs_human": bool}` 같은 스키마는 **문맥자유문법(CFG)** 으로 번역되고, 다시 **상태기계(오토마타)** 로 컴파일됩니다.

- `{` 다음엔 `"category"`만 → 그 다음엔 `:`만 → 그 다음엔 `"billing"`·`"tech"`·`"other"` 중 하나… → `}`에서 끝. 실습 [1]의 티켓 스키마가 **상태 14개, 토큰 13개**짜리 작은 상태기계입니다.
- 각 상태에서 "다음에 올 수 있는 토큰"을 어휘 전체(수만~십수만 개)에 대해 비트 하나씩 표시한 것이 **비트마스크**입니다. vLLM 기준 어휘 151,936개짜리 모델이면 비트마스크 **행 하나가 18,992바이트**(int32 4,748워드)입니다.
- 쓸 수 있는 토큰은 상태마다 다릅니다. `{` 다음에는 `{`가 또 오면 안 되죠. 그래서 "매 토큰마다" 현재 상태를 갱신하고 그 상태의 마스크를 새로 적용합니다 — OpenAI는 이를 **dynamic constrained decoding**이라고 부릅니다.

### 4. 스텐실은 **형식만** 책임진다
칸이 맞아도 칸에 적힌 숫자가 틀리면 스키마는 그대로 통과합니다. "priority가 enum 안에 있나"는 보장하지만 "priority가 맞나"는 보장하지 않아요. 그래서 [AI 기초 23]의 네 번째 칸 — **우리 코드의 검증·복구 루프** — 는 스키마 강제를 켠 뒤에도 그대로 남습니다. OpenAI 문서도 "Structured Outputs는 완료된 비거부 출력을 스키마에 묶을 뿐, 앱은 여전히 refusal·미완성 응답·API 오류를 처리하고 스키마가 표현하지 못하는 업무 규칙을 검증해야 한다"고 못 박습니다.

또 하나, **JSON 모드와 스키마 강제는 다른 층**입니다. JSON 모드는 "문법만 JSON", 스키마 강제는 "계약까지". 실습 [1]의 자유 생성 실패 2.55% 중 **1.26%는 JSON 파싱 실패**지만 **1.29%는 JSON으로는 멀쩡하되 스키마를 위반**한 출력입니다(`{"category":"billing","priority":"urgent",...}`). JSON 모드만 켜면 이 1.29%가 조용히 통과합니다.

---

## 🧱 3분 핵심 개념 3가지

### ① 로짓 마스킹: "부탁"을 "확률 0"으로

한 스텝의 샘플링을 식으로 쓰면 이렇습니다.

```text
원래 분포:   p(t)  = softmax(logits)[t]                 # 모든 어휘 토큰에 확률
마스킹 후:   p'(t) = softmax(logits + mask)[t],
             mask[t] = 0    (현재 상태에서 문법상 허용된 토큰)
             mask[t] = −∞   (그 밖의 토큰 전부 → p'(t) = 0)
```

중요한 건 **허용된 토큰끼리의 상대 순위는 그대로**라는 점입니다. 모델이 "billing이 tech보다 2배 그럴듯하다"고 봤다면 마스킹 후에도 그 비율이 유지됩니다. 스텐실은 모델의 취향을 바꾸지 않고, **칸 밖으로 나가는 선택지만 지웁니다.**

다만 이 마스크를 만드는 일 자체가 공짜는 아닙니다. 어휘 10만 개짜리 모델에서 "지금 상태에서 어느 토큰이 문법을 통과하나"를 매 토큰 검사하면 CPU가 바빠지죠. **XGrammar**(MLSys 2025)는 이 일을 영리하게 쪼갭니다.

- 어휘를 **context-independent 토큰**(어느 문맥에서나 결과가 같은 토큰 — 대부분)과 **context-dependent 토큰**(런타임에 검사해야 하는 소수)으로 나눠, 앞쪽은 컴파일 때 미리 검사해 **적응형 토큰 마스크 캐시**에 넣어 둡니다.
- CPU에서 마스크를 만드는 일을 **GPU forward와 겹쳐서(overlap)** 실행해 지연을 숨깁니다.
- 논문 실측: JSON Schema·CFG(JSON)에서 마스크 생성이 **토큰당 40 µs 미만**, Llama-3.1-8B 기준 TPOT(토큰당 출력 시간)가 **6.2 → 6.3 ms(배치 1)**, **9.0 → 9.2 ms(배치 16)** 로 사실상 0에 가까운 오버헤드. 소거 실험에서는 비트마스크 캐시 하나가 토큰당 마스크 생성 시간을 65.776 ms → 0.154 ms로 줄였습니다.

스텐실이 **못 막는 것**도 분명히 해 둡시다. OpenAI 기준으로는 ① 안전 거부(refusal — 스키마를 따르지 않고 `refusal` 필드로 온다) ② `max_tokens`에 잘려 미완성인 JSON ③ API 오류 — 이 셋은 스키마 밖입니다. vLLM에서는 `--structured-outputs-config.disable_any_whitespace`로 공백 토큰을 허용 집합에서 빼고 압축 JSON만 강제하는 옵션도 있습니다 — 실습 [1]의 티켓 스키마는 이 "공백 없음" 모드를 가정했습니다.

### ② 컴파일 오버헤드: 첫 요청은 느리고, 두 번째는 빠르다 — 캐시가 전부다

스텐실(문법)은 스키마가 **바뀔 때마다** 새로 만들어야 합니다. 이 **컴파일**이 세 진영 모두에서 첫 요청 지연으로 나타납니다.

- **OpenAI**: "새 스키마로 보내는 첫 요청은 스키마 처리 때문에 추가 지연이 있고, 같은 스키마의 이후 요청은 추가 지연이 없다." 출시 당시 안내는 "보통 스키마는 첫 요청에서 **10초 미만**, 복잡한 스키마는 **최대 1분**"이었습니다.
- **Anthropic**: 스키마를 문법으로 컴파일해 **마지막 사용 시점부터 24시간 캐시**합니다. 스키마 **구조**가 바뀌면 캐시가 무효화되지만 `description`만 바뀌면 유지됩니다(Claude 5.5 이하 문서 기준). 컴파일 **타임아웃 180초**, 너무 복잡하면 `400 Schema is too complex for compilation`, 컴파일이 몰리면 `429 schema_compilation_rate_limit_exceeded`가 납니다. strict 도구는 요청당 최대 256개.
- **vLLM(xgrammar)**: `GrammarCompiler`가 프로세스 안 LRU 캐시를 씁니다(`VLLM_XGRAMMAR_CACHE_MB`, 기본 512MB). 컴파일은 스레드 풀에서 돌고, **스케줄러가 컴파일이 끝날 때까지 그 요청을 대기열에 올리지 않습니다** → 콜드 컴파일이 그대로 TTFT에 얹힙니다. 게다가 이 캐시는 **프로세스 재시작과 함께 사라져서**, 0으로 스케일 다운되는 오토스케일 배포는 콜드 스타트마다 모든 스키마를 다시 컴파일합니다(디스크 캐시는 옵션 PR로, 기본은 꺼짐).

그래서 실습 [2]에서 물은 질문이 **"컴파일은 스키마 크기에 비례하나, 그리고 토큰당 마스크 적용도 같이 커지나?"** 입니다. 답은 **"컴파일만 커지고, 토큰당 마스크는 평평하다"** 입니다. 컴파일은 **한 번 쓰고 캐시하는 투자**, 마스크 적용은 **매 토큰 내는 세금**이되 그 세금은 어휘 크기에만 비례하고 스키마 크기와 무관합니다.

### ③ 추론 품질 함정: 스키마 필드 순서 = 사고의 순서

디코딩은 **왼쪽에서 오른쪽**으로 갑니다. 그래서 스키마에 필드를 쓴 순서가 곧 모델이 **생각을 적는 순서**입니다.

- `{"answer": ..., "reasoning": ...}` 순서라면? 모델은 `answer`를 쓸 때 **이미 결론을 내려야** 하고, 뒤에 오는 `reasoning` 필드는 이미 늦습니다. 스키마가 "계산 과정을 적지 말고 바로 답부터 써라"라고 강제하는 셈입니다.
- 이건 추측이 아닙니다. **Tam 외(EMNLP 2024 Industry, "Let Me Speak Freely?")** 는 JSON-mode에서 **GPT-3.5 Turbo의 응답 100%가 `"answer"` 키를 `"reason"` 키보다 먼저** 배치해 zero-shot 직접 답변으로 바뀌었고, 추론 과제(Last Letter Concatenation 등) 성능이 크게 떨어졌다고 보고합니다. 스키마 제약을 붙이면 **Claude 3 Haiku의 GSM8K가 86.99% → 23.44%** 로 꺾였습니다. 반대로 분류 과제에서는 JSON-mode가 **도움**이 됐습니다(선택지가 좁아져 오답이 줄어듦 — Gemini 1.5 Flash의 DDXPlus). 저자들의 결론은 **"필드 순서와 추론의 분리(decoupling)"** 가 핵심이라는 것.
- 또 하나, 저자들은 성능 격차의 주범이 **파싱 오류가 아니라고** 분석합니다: LLaMA-3-8B의 Last Letter JSON 파싱 오류는 0.148%인데 성능 격차는 38.15%p. 즉 **형식은 멀쩡한데 내용이 나빠진 것**입니다.

해법은 두 갈래입니다. ① **`reasoning` 필드를 `answer` 앞에** 둔다(실습 [3]). ② **모델의 thinking 모드를 활용**한다 — Anthropic 문서는 "응답 스키마는 Claude의 직접 출력에만 적용되고 thinking에는 적용되지 않는다(thinking은 자유롭게, 최종 응답만 스키마로)"고 설명하고, vLLM도 reasoning parser를 설정하면 **모델이 생각을 끝낸 뒤에야 grammar mask를 켭니다**(추론 안에서까지 문법을 강제하는 `enable_in_reasoning` 옵션은 기본 꺼짐). 다만 스키마 순서를 바꾸는 ①이 thinking 유무와 무관하게 항상 안전한 기본값입니다.

---

## 🧱 실무 수치와 도구: 2026년 12월 기준 세 진영 비교

| 항목 | OpenAI Structured Outputs | Anthropic 구조화 출력 | vLLM (xgrammar) |
|---|---|---|---|
| **켜는 법** | `text.format`에 `type: "json_schema"`, `strict: true` (Chat Completions는 `response_format.json_schema`) | JSON outputs `output_config.format`(구 beta `output_format` + 헤더 `structured-outputs-2025-11-13`), strict tool use `strict: true` | `response_format`의 json_schema 또는 `structured_outputs` 필드. `--structured-outputs-config.backend` 기본 `auto`(xgrammar → guidance → outlines 순 폴백) |
| **스키마 제약** | 일부 JSON Schema만: 모든 필드 `required`, `additionalProperties: false`, 루트는 object, `allOf`·`not`·`if/then/else` 불가 | 일부만: `oneOf`·`not`·재귀 `$defs`·숫자 범위(`minimum` 등) 불가, `additionalProperties: false` 필수, `minItems`는 0 또는 1만 | 백엔드가 받는 만큼. xgrammar가 거부하는 스키마는 guidance/outlines로 폴백 |
| **컴파일·캐시** | 새 스키마 첫 요청만 추가 지연(통상 10초 미만, 복잡한 스키마 최대 1분), 이후 캐시 | 스키마를 문법으로 컴파일해 **마지막 사용 후 24시간 캐시**. 구조가 바뀌면 무효화, `description`만 바뀌면 유지. 컴파일 타임아웃 180초 | 프로세스 안 LRU 캐시(`VLLM_XGRAMMAR_CACHE_MB`, 기본 512MB). 컴파일이 끝나야 스케줄러가 요청을 올림 → 콜드 컴파일이 TTFT에 직접 |
| **실패 모드** | `refusal` 필드(안전 거부), `max_tokens`에 잘린 미완성 JSON, API 오류 — 앱이 처리 | 스키마가 너무 복잡하면 400, 컴파일 타임아웃 180초, 429 `schema_compilation_rate_limit_exceeded` | 컴파일 실패 시 요청 에러. 마스크는 (reasoning parser 설정 시) thinking이 끝난 뒤 시작 |
| **필드 순서** | 스키마에 쓴 순서대로 키 방출 | 스키마 순서대로(Claude 5.5 이하); thinking은 스키마 밖 | reasoning parser 설정 시 thinking 종료 후 마스크 시작 |

몇 가지 실무 메모를 덧붙입니다.

- **vLLM + 추측 디코딩(15편)**: 드래프트 토큰을 문법으로 먼저 검사해 **문법에 맞는 최장 접두만 남기고** 나머지는 무효(패딩) 처리하며, 문법 matcher는 `num_speculative_tokens`만큼 롤백합니다. 15편의 "드래프트가 타겟 분포와 같아야 수락"에 문법이라는 관문이 하나 더 붙는 셈이죠.
- **구형 `guided_json` 계열 주의**: 2026년 10월 vLLM 코드(커밋 3e44c0d)를 뜯어본 분석에 따르면 `guided_json`·`guided_regex`·`guided_choice`·`guided_grammar`·`guided_decoding_backend`는 더 이상 요청 필드가 아니어서 **HTTP 200으로 응답하면서 경고만 한 번 남기고 무시**됩니다(비제약 출력). 최신 버전으로 올린 뒤 구조화 출력이 "왜 안 걸리지?" 하면 로그의 경고부터 보세요 — `response_format`이나 `structured_outputs`로 옮겨야 합니다.
- **배치가 커지면 CPU 쪽이 병목**: XGrammar 논문은 Outlines 기반 vLLM에서 배치가 커질수록 TPOT 악화가 뚜렷해진다고 짚습니다("배치가 커지면 처리량이 올라가 CPU 쪽 문법 처리에 압박이 간다"). 스트리밍으로 부분 JSON을 받아 파싱하는 파이프라인이라면 그 파서가 부분 JSON을 견디는지도 별도 확인이 필요합니다.

---

## 💻 5분 파이썬 실습: 로짓 마스킹 시뮬레이터

외부 패키지 없이 파이썬 3 표준 라이브러리만으로 세 가지 질문에 답합니다.

1. **자유 생성 vs FSM 로짓 마스킹** — 티켓 분류 스키마(토큰 13개, 상태 14개)를 두 방식으로 10,000번씩 생성해 JSON 파싱 실패율과 스키마 위반율을 비교.
2. **스키마 컴파일 vs 토큰당 마스크** — 필드 수를 1→48로 키우며(중첩 객체 포함) 컴파일 시간과 토큰당 마스크 적용 시간을 측정(가상 어휘 128,000개, 상태별 비트마스크 16,000바이트).
3. **`answer` 단독 vs `reasoning` 선행 스키마** — 홉 수(H)에 따른 다단계 추론 정확도를 수식과 몬테카를로(20만 회)로 비교.

````python
#!/usr/bin/env python3
"""구조화 출력(Structured Outputs) 3부 실습 — 파이썬 3 표준 라이브러리만 사용.

[1] 자유 생성 vs FSM 로짓 마스킹: 문법 유효율 / 파싱 실패율 비교 (티켓 분류 스키마, 10,000회 샘플)
[2] 스키마 복잡도(필드 수)에 따른 컴파일 지연(1회) vs 토큰당 마스크 적용 지연 (V=128,000 가상 어휘)
[3] `answer` 단독 스키마 vs `reasoning` 선행 스키마: 다단계 추론 정확도 시뮬레이션 + 몬테카를로 검증
"""
import json
import math
import random
import statistics
import time
from collections import Counter

# ============================================================================
# [1] 자유 생성 vs FSM 로짓 마스킹
# ============================================================================

# 토큰 어휘: 스키마가 쓰는 "깨끗한" 토큰 15개 + 모델이 흘릴 법한 잡음 토큰 7개
CLEAN = ['{', '"category"', ':', '"billing"', '"tech"', '"other"', ',',
         '"priority"', '"high"', '"medium"', '"low"', '"needs_human"',
         'true', 'false', '}']
NOISE = ['```json\n', 'Here is the JSON: ', '// note\n', '"urgency":', '"urgent"', 'null', '1']
VOCAB = CLEAN + NOISE
V = len(VOCAB)

# 모델의 "원래" 로짓: 허용된 토큰은 0 근처, 잡음 토큰은 낮게.
BASE_LOGIT = {
    '{': 0.0, '"category"': 0.0, ':': 0.0, '"billing"': 0.0, '"tech"': -0.4, '"other"': -0.8,
    ',': 0.0, '"priority"': 0.0, '"high"': 0.0, '"medium"': -0.3, '"low"': -0.6,
    '"needs_human"': 0.0, 'true': 0.0, 'false': -0.3, '}': 0.0,
}
# 잡음 토큰 로짓 (가정값)
SLIP_LOGIT = -9.7          # 그냥 어휘에서 흘러나온 잡음 토큰 (백틱, 주석, 사설 등)
VALUE_SUB_LOGIT = -5.9     # 값 자리에 그럴듯하게 끼어드는 토큰 ("urgent", null, 1)
VALUE_SUBSTITUTES = {'"urgent"', 'null', '1'}


def build_ticket_dfa():
    """티켓 분류 스키마의 DFA.
    {"category": enum(3), "priority": enum(3), "needs_human": bool}  (콤팩트 JSON, 토큰 13개)
    """
    trans = []

    def new():
        trans.append({})
        return len(trans) - 1

    start = new()
    s = new()
    trans[start]['{'] = s
    fields = [
        ('"category"', ['"billing"', '"tech"', '"other"']),
        ('"priority"', ['"high"', '"medium"', '"low"']),
        ('"needs_human"', ['true', 'false']),
    ]
    value_states = set()
    for i, (key, choices) in enumerate(fields):
        s1 = new(); trans[s][key] = s1
        s2 = new(); trans[s1][':'] = s2
        s3 = new(); value_states.add(s2)
        for c in choices:
            trans[s2][c] = s3
        s = s3
        if i < len(fields) - 1:
            s4 = new(); trans[s][','] = s4
            s = s4
    accept = new(); trans[s]['}'] = accept
    return trans, value_states


TICKET_TRANS, TICKET_VALUE_STATES = build_ticket_dfa()
TICKET_ACCEPT = len(TICKET_TRANS) - 1


def softmax_sample(logits, rng):
    m = max(logits)
    ws = [math.exp(x - m) for x in logits]
    r = rng.random() * sum(ws)
    acc = 0.0
    for i, w in enumerate(ws):
        acc += w
        if r <= acc:
            return i
    return len(ws) - 1


def step_logits(state):
    """상태 하나에서의 전체 어휘 로짓 벡터."""
    allowed = TICKET_TRANS[state]
    in_value_slot = state in TICKET_VALUE_STATES
    logits = []
    for tok in VOCAB:
        if tok in allowed:
            logits.append(BASE_LOGIT[tok])
        elif in_value_slot and tok in VALUE_SUBSTITUTES:
            logits.append(VALUE_SUB_LOGIT)   # 값 자리에서만 "urgent" 같은 그럴듯한 대체 값이 높다
        else:
            logits.append(SLIP_LOGIT)
    return logits


def generate_free(rng, max_steps=40):
    """자유 생성: 어휘 전체에서 샘플링. 문법 위반 토큰이 나와도 계속 생성한다."""
    state = 0
    out = []
    for _ in range(max_steps):
        if state == TICKET_ACCEPT:
            break
        i = softmax_sample(step_logits(state), rng)
        tok = VOCAB[i]
        out.append(tok)
        if tok in TICKET_TRANS[state]:
            state = TICKET_TRANS[state][tok]
        elif tok in VALUE_SUBSTITUTES and state in TICKET_VALUE_STATES:
            state += 1          # 값 자리를 "엉뚱한 값"으로 채웠다 (문법은 통과, 스키마는 위반)
        # 그 밖의 잡음은 삽입된 잉여 텍스트로 본다 (상태는 그대로)
    return ''.join(out)


def generate_masked(rng, max_steps=40):
    """FSM 로짓 마스킹: 현재 상태에서 허용된 토큰만 남기고 나머지를 -inf로."""
    state = 0
    out = []
    for _ in range(max_steps):
        if state == TICKET_ACCEPT:
            break
        allowed = TICKET_TRANS[state]
        toks = list(allowed.keys())
        logits = [BASE_LOGIT[t] for t in toks]
        i = softmax_sample(logits, rng)
        tok = toks[i]
        out.append(tok)
        state = allowed[tok]
    return ''.join(out)


def validate_ticket(text):
    try:
        obj = json.loads(text)
    except json.JSONDecodeError:
        return 'parse_fail'
    if not isinstance(obj, dict) or set(obj) != {'category', 'priority', 'needs_human'}:
        return 'schema_fail'
    if obj['category'] not in ('billing', 'tech', 'other'):
        return 'schema_fail'
    if obj['priority'] not in ('high', 'medium', 'low'):
        return 'schema_fail'
    if type(obj['needs_human']) is not bool:
        return 'schema_fail'
    return 'pass'


def experiment_1(n=10_000):
    print('=' * 78)
    print('[1] 자유 생성 vs FSM 로짓 마스킹 — 티켓 분류 스키마 (샘플 %s회)' % f'{n:,}')
    print('=' * 78)

    # 어휘·상태 통계
    allowed_counts = [len(TICKET_TRANS[s]) for s in range(TICKET_ACCEPT)]
    avg_allowed = sum(allowed_counts) / len(allowed_counts)
    print(f'어휘 {V}개, DFA 상태 {len(TICKET_TRANS)}개(수용 상태 포함), 정답 토큰 {len(allowed_counts)}개')
    print(f'단계별 허용 토큰 수: {allowed_counts}')
    print(f'평균 허용 비율: {avg_allowed:.2f}/{V} = {avg_allowed / V * 100:.1f}%')
    print(f'가정: 허용 토큰 로짓 0, 잡음 토큰 {SLIP_LOGIT}, 값 자리 대체 토큰 {VALUE_SUB_LOGIT}')

    # 이론상 한 단계 미끄러짐 확률 (허용 토큰 1개인 상태 기준)
    p_slip_1 = (V - 1) * math.exp(SLIP_LOGIT) / (1 + (V - 1) * math.exp(SLIP_LOGIT))
    print(f'허용 토큰 1개 상태에서 한 단계 잡음 샘플 확률: {p_slip_1 * 100:.3f}%')

    rng = random.Random(20261226)
    free_outcomes = Counter()
    free_examples = {}
    for _ in range(n):
        text = generate_free(rng)
        verdict = validate_ticket(text)
        free_outcomes[verdict] += 1
        if verdict != 'pass' and verdict not in free_examples:
            free_examples[verdict] = text

    rng = random.Random(20261226)
    masked_outcomes = Counter()
    for _ in range(n):
        masked_outcomes[validate_ticket(generate_masked(rng))] += 1

    print()
    print(f"{'방식':<26} | {'통과':>10} | {'JSON 파싱 실패':>14} | {'스키마 위반':>12} | {'첫 시도 통과율':>10}")
    for name, c in [('자유 생성 (프롬프트만)', free_outcomes), ('FSM 로짓 마스킹', masked_outcomes)]:
        pass_rate = c['pass'] / n
        print(f"{name:<26} | {c['pass']:>6}건({pass_rate*100:5.2f}%) | {c['parse_fail']:>6}건({c['parse_fail']/n*100:5.2f}%) | "
              f"{c['schema_fail']:>5}건({c['schema_fail']/n*100:5.2f}%) | {pass_rate*100:8.2f}%")

    print()
    print('자유 생성 실패 예시:')
    for k, v in free_examples.items():
        print(f'  [{k}] {v!r}')
    print()
    p_pass = free_outcomes['pass'] / n
    print(f'자유 생성: 첫 시도 통과율 {p_pass*100:.2f}% → 성공까지 평균 시도 횟수 {1/p_pass:.4f}회 '
          f'(실패 요청 {100 - p_pass*100:.2f}%는 LLM을 다시 부르는 재시도 비용)')
    print(f'FSM 마스킹: 통과율 {masked_outcomes["pass"]/n*100:.2f}% (구조적 실패 0건)')


# ============================================================================
# [2] 스키마 컴파일 지연 vs 토큰당 마스크 적용 지연
# ============================================================================

SIM_VOCAB = 128_000
BITMASK_BYTES = (SIM_VOCAB + 7) // 8   # 어휘 128,000개 → 상태당 16,000바이트 비트마스크
MAX_STATES = 256
BITMASK_POOL = [bytearray(BITMASK_BYTES) for _ in range(MAX_STATES)]  # 엔진이 미리 잡아 두고 재사용하는 행
ZEROS = bytes(BITMASK_BYTES)


def build_dfa(spec):
    """spec: [(field_name, ('enum', (..)) | ('bool',) | ('object', sub_spec)), ...]
    반환: (trans, value_states). trans[state] = {token_text: next_state}
    """
    trans = []
    value_states = set()

    def new():
        trans.append({})
        return len(trans) - 1

    def emit_fields(fields, cur):
        for i, (name, tspec) in enumerate(fields):
            key = '"%s"' % name
            s1 = new(); trans[cur][key] = s1
            s2 = new(); trans[s1][':'] = s2
            if tspec[0] == 'enum':
                s3 = new(); value_states.add(s2)
                for ch in tspec[1]:
                    trans[s2]['"%s"' % ch] = s3
                cur = s3
            elif tspec[0] == 'bool':
                s3 = new(); value_states.add(s2)
                trans[s2]['true'] = s3
                trans[s2]['false'] = s3
                cur = s3
            elif tspec[0] == 'object':
                cur = emit_object(tspec[1], s2)
            else:
                raise ValueError(tspec)
            if i < len(fields) - 1:
                s4 = new(); trans[cur][','] = s4
                cur = s4
        return cur

    def emit_object(fields, cur):
        s_open = new(); trans[cur]['{'] = s_open
        after_fields = emit_fields(fields, s_open)
        s_close = new(); trans[after_fields]['}'] = s_close
        return s_close

    start = new()
    emit_object(spec, start)   # 마지막 상태가 수용(accept) 상태 — 나가는 전이가 없다
    return trans, value_states


def compile_schema(spec):
    """장난감 컴파일러: DFA 구성 → 상태별 허용 토큰 id 목록 → 상태별 비트마스크 사전 계산.
    비트마스크 행은 미리 잡아 둔 풀(BITMASK_POOL)에 채운다 — 실제 엔진처럼 버퍼를 재사용.
    반환: (trans, allowed_ids)
    """
    trans, value_states = build_dfa(spec)
    token_ids = {}
    for st in trans:
        for tok in st:
            if tok not in token_ids:
                token_ids[tok] = len(token_ids)
    allowed_ids = [[token_ids[t] for t in trans[s]] for s in range(len(trans))]
    for st, ids in enumerate(allowed_ids):
        row = BITMASK_POOL[st]
        row[:] = ZEROS
        for tid in ids:
            row[tid >> 3] |= 1 << (tid & 7)
    return trans, allowed_ids


def flat_spec(k):
    return [
        ('field%02d' % i,
         ('enum', ('alpha', 'beta', 'gamma')) if i % 2 == 0 else ('bool',))
        for i in range(k)
    ]


def nested_spec(k_top, k_sub):
    spec = flat_spec(k_top)
    spec.append(('detail', ('object', flat_spec(k_sub))))
    return spec


def bench_compile(spec, reps=40, warmup=3):
    import gc
    for _ in range(warmup):
        result = compile_schema(spec)
    gc.disable()
    try:
        times = []
        for _ in range(reps):
            t0 = time.perf_counter()
            result = compile_schema(spec)
            times.append((time.perf_counter() - t0) * 1e6)
    finally:
        gc.enable()
    return result, statistics.median(times)


def bench_per_token(trans, allowed_ids, tokens=20_000, seed=11):
    """엔진 코어가 토큰 1개마다 하는 일: 현재 상태의 비트마스크 행 채우기 + 다음 상태 전이."""
    import gc
    rng = random.Random(seed)
    path = []
    state = 0
    for _ in range(tokens):
        items = list(trans[state].items())
        tok, nxt = items[rng.randrange(len(items))]
        path.append((state, tok, nxt))
        state = nxt if trans[nxt] else 0
    ZEROS_ROW = ZEROS
    row = BITMASK_POOL[0]
    gc.disable()
    try:
        t0 = time.perf_counter()
        for st, tok, nxt in path:
            row[:] = ZEROS_ROW                     # 비트마스크 행 초기화 (엔진의 zero_())
            for tid in allowed_ids[st]:
                row[tid >> 3] |= 1 << (tid & 7)  # 허용 토큰 비트 세우기
            state = trans[st][tok]                # 샘플된 토큰으로 상태 전이
        elapsed = time.perf_counter() - t0
    finally:
        gc.enable()
    return elapsed / tokens * 1e6


def experiment_2():
    print()
    print('=' * 78)
    print(f'[2] 스키마 복잡도별 컴파일(1회) vs 토큰당 마스크 적용 지연 (가상 어휘 V={SIM_VOCAB:,})')
    print('=' * 78)
    print(f'비트마스크 행 1개 = {BITMASK_BYTES:,}바이트. 컴파일 = DFA 구성 + 상태별 허용 id 목록 + 상태별 비트마스크 사전 계산.')
    print()
    header = f"{'스키마 (필드 수)':<22} | {'상태':>4} | {'전이':>4} | {'컴파일(중앙값)':>12} | {'비트마스크 메모리':>11} | {'토큰당 마스크':>10} | {'200토큰 답변 총 마스크':>14}"
    print(header)
    print('-' * len(header))

    cases = [('flat K=1', flat_spec(1)), ('flat K=3 (티켓)', flat_spec(3)), ('flat K=6', flat_spec(6)),
             ('flat K=12', flat_spec(12)), ('flat K=24', flat_spec(24)), ('flat K=48', flat_spec(48)),
             ('nested 4+3', nested_spec(4, 3)), ('nested 8+6', nested_spec(8, 6))]

    results = {}
    for name, spec in cases:
        (trans, allowed_ids), compile_us = bench_compile(spec)
        n_states = len(trans)
        n_trans = sum(len(t) for t in trans)
        mem_kb = n_states * BITMASK_BYTES / 1024
        per_token_us = bench_per_token(trans, allowed_ids)
        results[name] = (n_states, compile_us, per_token_us)
        print(f"{name:<22} | {n_states:>4} | {n_trans:>4} | {compile_us:>9.1f} µs | {mem_kb:>8.1f} KB | "
              f"{per_token_us:>7.2f} µs | {per_token_us * 200:>11.1f} µs")

    # 컴파일 1회 비용이 몇 토큰 생성에 해당하는가 (같은 장난감 코드 기준)
    st48, comp48, per48 = results['flat K=48']
    print()
    print(f'flat K=48: 컴파일 1회 {comp48:.1f} µs ÷ 토큰당 마스크 {per48:.2f} µs = '
          f'약 {comp48 / per48:.0f}토큰어치. → 한 번 컴파일해 캐시하면 답변 길이(수십~수백 토큰)보다 앞선 투자다.')

    # 컴파일을 매 요청마다 하는 설정(캐시 미스) vs 캐시 적중: 응답 100토큰 기준 추가 지연 비율
    print()
    print('같은 장난감 코드 기준, 캐시 미스로 매 요청 컴파일할 때의 마스크 계열 추가 비용 (100토큰 응답):')
    for name in ['flat K=3 (티켓)', 'flat K=12', 'flat K=48']:
        st, comp, per = results[name]
        total_miss = comp + per * 100
        total_hit = per * 100
        print(f'  {name:<16}: 캐시 미스 {total_miss:8.1f} µs | 캐시 적중 {total_hit:7.1f} µs | 배수 {total_miss/total_hit:5.1f}x')


# ============================================================================
# [3] answer 단독 vs reasoning 선행 스키마 — 다단계 추론 정확도 시뮬레이션
# ============================================================================

EPS = 0.01      # 가정: 추론 필드(스크래치패드)에 단계를 적으면 홉당 오류 확률 1%
LAMBDA = 0.35   # 가정: 추론 필드 없이 j번째 홉을 한 번에 처리할 때 앞선 결과를 암기해야 하는 부담 (홉마다 선형 증가)


def acc_answer_first(h, eps=EPS, lam=LAMBDA):
    """answer 필드가 먼저(=유일)인 스키마: j번째 홉 오류 = eps * (1 + lam * j)"""
    p = 1.0
    for j in range(h):
        p *= (1.0 - eps * (1.0 + lam * j))
    return p


def acc_reasoning_first(h, eps=EPS):
    """reasoning 필드가 answer 앞에 있는 스키마: 홉마다 결과를 적어 두므로 오류 = eps (일정)"""
    return (1.0 - eps) ** h


def mc_answer_first(h, trials, rng, eps=EPS, lam=LAMBDA):
    ok = 0
    for _ in range(trials):
        for j in range(h):
            if rng.random() >= 1.0 - eps * (1.0 + lam * j):
                break
        else:
            ok += 1
    return ok / trials


def mc_reasoning_first(h, trials, rng, eps=EPS):
    ok = 0
    for _ in range(trials):
        for _j in range(h):
            if rng.random() >= 1.0 - eps:
                break
        else:
            ok += 1
    return ok / trials


def experiment_3():
    print()
    print('=' * 78)
    print('[3] answer 단독 스키마 vs reasoning 선행 스키마 — 다단계 추론 정확도 시뮬레이션')
    print('=' * 78)
    print(f'가정: 추론 단계를 스크래치패드(reasoning 필드)에 적으면 홉당 오류 {EPS*100:.1f}%,')
    print(f'      추론 필드가 없으면 j번째 홉(0-based) 오류 = {EPS*100:.1f}% × (1 + {LAMBDA} × j) — 앞선 결과를 암기해야 하는 부담')
    print()
    header = f"{'홉 수 H':>6} | {'answer 단독':>11} | {'reasoning 선행':>13} | {'차이(pp)':>8} | {'answer→reasoning(역순)':>20}"
    print(header)
    print('-' * len(header))
    for h in [1, 2, 3, 4, 6, 8, 12]:
        d = acc_answer_first(h)
        r = acc_reasoning_first(h)
        print(f"{h:>6} | {d*100:>10.2f}% | {r*100:>12.2f}% | {(r-d)*100:>7.2f} | {d*100:>19.2f}%")

    print()
    print('몬테카를로 검증 (H=4, H=8, 각 200,000회, seed=42):')
    rng = random.Random(42)
    for h in [4, 8]:
        d_f, r_f = acc_answer_first(h), acc_reasoning_first(h)
        d_mc = mc_answer_first(h, 200_000, rng)
        r_mc = mc_reasoning_first(h, 200_000, rng)
        print(f'  H={h} answer 단독     : 수식 {d_f*100:.2f}% | 몬테카를로 {d_mc*100:.2f}% | 오차 {abs(d_f-d_mc)*100:.2f}pp')
        print(f'  H={h} reasoning 선행 : 수식 {r_f*100:.2f}% | 몬테카를로 {r_mc*100:.2f}% | 오차 {abs(r_f-r_mc)*100:.2f}pp')

    print()
    print('민감도: 홉 부담 계수 LAMBDA를 바꿔 본 차이(pp) — reasoning 선행이 항상 유리한 것은 당연, 폭이 얼마나 커지나')
    print(f"{'LAMBDA':>8} | {'H=2':>8} | {'H=4':>8} | {'H=8':>8} | {'H=12':>8}")
    for lam in [0.15, 0.35, 0.60]:
        row = []
        for h in [2, 4, 8, 12]:
            row.append((acc_reasoning_first(h) - acc_answer_first(h, lam=lam)) * 100)
        print(f"{lam:>8.2f} | {row[0]:>7.2f} | {row[1]:>7.2f} | {row[2]:>7.2f} | {row[3]:>7.2f}")


if __name__ == '__main__':
    experiment_1()
    experiment_2()
    experiment_3()
````

### 실제 실행 결과 (`python3 structured_output_lab.py`)

```text
==============================================================================
[1] 자유 생성 vs FSM 로짓 마스킹 — 티켓 분류 스키마 (샘플 10,000회)
==============================================================================
어휘 22개, DFA 상태 14개(수용 상태 포함), 정답 토큰 13개
단계별 허용 토큰 수: [1, 1, 1, 3, 1, 1, 1, 3, 1, 1, 1, 2, 1]
평균 허용 비율: 1.38/22 = 6.3%
가정: 허용 토큰 로짓 0, 잡음 토큰 -9.7, 값 자리 대체 토큰 -5.9
허용 토큰 1개 상태에서 한 단계 잡음 샘플 확률: 0.129%

방식                         |         통과 |     JSON 파싱 실패 |       스키마 위반 |   첫 시도 통과율
자유 생성 (프롬프트만)              |   9745건(97.45%) |    126건( 1.26%) |   129건( 1.29%) |    97.45%
FSM 로짓 마스킹                 |  10000건(100.00%) |      0건( 0.00%) |     0건( 0.00%) |   100.00%

자유 생성 실패 예시:
  [parse_fail] '{"category":"tech","priority":"low","category""needs_human":false}'
  [schema_fail] '{"category":"billing","priority":"urgent","needs_human":true}'

자유 생성: 첫 시도 통과율 97.45% → 성공까지 평균 시도 횟수 1.0262회 (실패 요청 2.55%는 LLM을 다시 부르는 재시도 비용)
FSM 마스킹: 통과율 100.00% (구조적 실패 0건)

==============================================================================
[2] 스키마 복잡도별 컴파일(1회) vs 토큰당 마스크 적용 지연 (가상 어휘 V=128,000)
==============================================================================
비트마스크 행 1개 = 16,000바이트. 컴파일 = DFA 구성 + 상태별 허용 id 목록 + 상태별 비트마스크 사전 계산.

스키마 (필드 수)             |   상태 |   전이 |     컴파일(중앙값) |   비트마스크 메모리 |    토큰당 마스크 | 200토큰 답변 총 마스크
-----------------------------------------------------------------------------------------------
flat K=1               |    6 |    7 |       6.8 µs |     93.8 KB |    0.48 µs |        95.8 µs
flat K=3 (티켓)          |   14 |   18 |      12.9 µs |    218.8 KB |    0.48 µs |        96.3 µs
flat K=6               |   26 |   34 |      21.2 µs |    406.2 KB |    0.48 µs |        95.7 µs
flat K=12              |   50 |   67 |      40.7 µs |    781.2 KB |    0.50 µs |        99.3 µs
flat K=24              |   98 |  133 |      84.7 µs |   1531.2 KB |    0.49 µs |        98.1 µs
flat K=48              |  194 |  265 |     165.6 µs |   3031.2 KB |    0.51 µs |       102.7 µs
nested 4+3             |   34 |   44 |      28.9 µs |    531.2 KB |    0.50 µs |        99.4 µs
nested 8+6             |   62 |   82 |      51.8 µs |    968.8 KB |    0.48 µs |        96.5 µs

flat K=48: 컴파일 1회 165.6 µs ÷ 토큰당 마스크 0.51 µs = 약 323토큰어치. → 한 번 컴파일해 캐시하면 답변 길이(수십~수백 토큰)보다 앞선 투자다.

같은 장난감 코드 기준, 캐시 미스로 매 요청 컴파일할 때의 마스크 계열 추가 비용 (100토큰 응답):
  flat K=3 (티켓)   : 캐시 미스     61.0 µs | 캐시 적중    48.1 µs | 배수   1.3x
  flat K=12       : 캐시 미스     90.4 µs | 캐시 적중    49.6 µs | 배수   1.8x
  flat K=48       : 캐시 미스    216.9 µs | 캐시 적중    51.3 µs | 배수   4.2x

==============================================================================
[3] answer 단독 스키마 vs reasoning 선행 스키마 — 다단계 추론 정확도 시뮬레이션
==============================================================================
가정: 추론 단계를 스크래치패드(reasoning 필드)에 적으면 홉당 오류 1.0%,
      추론 필드가 없으면 j번째 홉(0-based) 오류 = 1.0% × (1 + 0.35 × j) — 앞선 결과를 암기해야 하는 부담

 홉 수 H |   answer 단독 |  reasoning 선행 |   차이(pp) | answer→reasoning(역순)
----------------------------------------------------------------------
     1 |      99.00% |        99.00% |    0.00 |               99.00%
     2 |      97.66% |        98.01% |    0.35 |               97.66%
     3 |      96.00% |        97.03% |    1.03 |               96.00%
     4 |      94.04% |        96.06% |    2.02 |               94.04%
     6 |      89.25% |        94.15% |    4.89 |               89.25%
     8 |      83.50% |        92.27% |    8.77 |               83.50%
    12 |      69.97% |        88.64% |   18.67 |               69.97%

몬테카를로 검증 (H=4, H=8, 각 200,000회, seed=42):
  H=4 answer 단독     : 수식 94.04% | 몬테카를로 94.08% | 오차 0.04pp
  H=4 reasoning 선행 : 수식 96.06% | 몬테카를로 96.13% | 오차 0.07pp
  H=8 answer 단독     : 수식 83.50% | 몬테카를로 83.45% | 오차 0.06pp
  H=8 reasoning 선행 : 수식 92.27% | 몬테카를로 92.25% | 오차 0.02pp

민감도: 홉 부담 계수 LAMBDA를 바꿔 본 차이(pp) — reasoning 선행이 항상 유리한 것은 당연, 폭이 얼마나 커지나
  LAMBDA |      H=2 |      H=4 |      H=8 |     H=12
    0.15 |    0.15 |    0.87 |    3.85 |    8.48
    0.35 |    0.35 |    2.02 |    8.77 |   18.67
    0.60 |    0.59 |    3.45 |   14.61 |   29.79
```

### 결과 읽기 3가지

| 항목 | 실험 1 · 자유 vs 마스킹 | 실험 2 · 컴파일 vs 토큰당 마스크 | 실험 3 · 필드 순서 |
|---|---|---|---|
| **핵심 표** | 자유 **97.45%**(파싱 실패 1.26% + 스키마 위반 1.29%) → 마스킹 **100.00%**; 평균 시도 **1.0262회** | 컴파일 K=1 **6.8 µs** → K=48 **165.6 µs**(상태 6→194개); 토큰당 마스크 **0.48~0.51 µs**로 평평 | H=4 **+2.02pp** · H=8 **+8.77pp** · H=12 **+18.67pp**; 역순 배치는 단독과 동일 |
| **왜** | 허용 토큰 1개뿐인 상태(10개)에서 한 단계 미끄러질 확률이 0.129%, 값 자리 3곳은 더 높다 → 13단계 누적 실패 2.55%. 마스킹은 이 확률을 구조적으로 0으로. | 컴파일은 상태 수에 선형(≈0.85 µs/상태). 반면 마스크 행 채우기는 어휘 크기(16KB 행 memset)에만 비례하고 **상태 수와 무관**. | 추론 필드 없이 j번째 홉을 처리할 때 앞선 결과를 암기해야 하는 부담이 1.0%×(1+0.35j)로 커진다. `reasoning`에 적어 두면 홉당 1.0%로 일정. |
| **실무 결론** | "프롬프트 부탁"만 쓰면 요청 40건당 1건꼴로 재시도·예외 처리 비용. 스키마가 한도 안이면 strict를 켠다. | 컴파일은 캐시하라(스키마 고정·워밍업). 캐시 미스가 매 요청이면 100토큰 답변에서 K=48은 **4.2배**(216.9 vs 51.3 µs). 절대값은 µs지만 실제 컴파일은 초 단위다. | 다단계 추론·판정이 있는 스키마는 `reasoning`을 최상단에. 사용자 응답에선 제거, 로그·감사용으로만. |

> **시뮬레이터 가정의 한계**: 어휘 22개와 로짓 −9.7/−5.9는 "프로덕션에서 1~3% 실패"라는 체감에 맞춘 **가정값**이고, 128,000 어휘·16,000바이트 비트마스크는 가상의 크기입니다. 실험 2의 µs는 파이썬 dict/bytearray 기준의 상대 비교라, C++/CUDA로 짜인 xgrammar의 실측(JSON Schema 토큰당 40 µs 미만)과 절대값이 다릅니다. 실험 3의 EPS=1%·LAMBDA=0.35도 가정값 — **절대 정확도가 아니라 "홉이 늘수록 필드 순서의 영향이 커진다"는 구조**만 읽어 주세요. 실제 모델 수치는 Tam 외(2024)와 XGrammar(MLSys 2025) 논문을 보세요.

---

## 🎯 SA 면접 방어 포인트 3가지

### 1. "Structured Outputs를 켜면 JSON 파싱 장애는 0인가요?"
**"형식은 0에 가까워지지만, 계약 전체는 0이 아닙니다. 보장 범위 밖을 세 개 꼽을 수 있어야 합니다."**
- **보장 밖 ① — 거부·잘림·오류**: OpenAI 문서 표현 그대로 "완료된 비거부(non-refusal) 출력"만 스키마에 묶입니다. 안전 거부는 `refusal` 필드로 오고, `max_tokens`에 걸린 응답은 미완성 JSON이며, API 오류는 당연히 스키마 밖입니다. Anthropic도 "드물게 스키마와 맞지 않을 수 있다"고 남겨 둡니다. → `refusal`·`finish_reason=length`를 분기 처리하고, 잘림을 막을 `max_tokens` 여유를 잡습니다.
- **보장 밖 ② — 값의 정오**: 스키마는 `priority`가 enum 안에 있는지만 보장합니다. 실습 [1]에서 스키마 위반 1.29%는 **JSON 모드로는 걸러지지 않는** 위반이었고, 스키마 강제가 막는 건 형식뿐입니다. 금액·날짜·교차 필드 규칙은 **우리 코드의 도메인 검증**이 책임집니다.
- **보장 밖 ③ — 폴백 모델·벤더 교체**: strict를 지원하지 않는 모델로 폴백하는 순간([AI 기초 24] [게이트웨이 폴백](/posts/ai-basics-24-gateway-fallback-circuit-breaker/)) 보장이 사라집니다. [02편 RAG 평가](/posts/ai-sa-02-enterprise-rag-evals/)의 회귀 게이트에 "구조화 출력 통과율"을 지표로 넣고, [AI 기초 23]의 검증 계층 + 재시도 1~2회 상한 + 에스컬레이션 큐로 마무리합니다.
- **숫자로 말하기**: 자유 생성 첫 시도 통과율 97.45%, 실패 2.55% → 성공까지 평균 1.0262회 시도. 재시도 1회로 잔존 실패를 0.0255² ≈ 0.07%까지 떨어뜨릴 수는 있지만, 그 2.55%의 요청은 **호출 두 번·지연 두 배·비용 두 배**를 냅니다. "후처리로 고친다"보다 "애초에 확률을 0으로 만든다"가 싸게 먹히는 구간이 있고, 그게 strict 스키마입니다.

### 2. "스키마를 켰더니 추론 문제 정답률이 떨어졌다는 말이 있는데요?"
**"필드 순서 문제일 수 있습니다. 디코딩이 왼쪽에서 오른쪽이라 스키마가 곧 사고의 순서입니다."**
- **원인**: `answer`가 먼저면 모델은 답을 쓸 때 이미 결론을 내려야 합니다. Tam 외(2024)는 JSON-mode에서 답 키가 추론 키보다 먼저 온 비율이 100%였고, 스키마 제약을 붙이면 Claude 3 Haiku의 GSM8K가 86.99% → 23.44%까지 꺾인 사례를 보였습니다. 반대로 분류 과제에서는 선택지 제한이 이득이 되기도 했습니다 — **과제 유형에 따라 부호가 뒤집힙니다**.
- **처방**: ① `reasoning`(또는 `explanation`, `evidence`) 필드를 **맨 앞에** 두고 `answer`·`label`·`score`를 뒤에. 실습 [3] 시뮬레이션에서는 홉 4개 +2.02pp, 8개 +8.77pp, 12개 +18.67pp였고, `answer` 뒤에 `reasoning`을 둔 역순 스키마는 단독 스키마와 정확도가 같았습니다. ② thinking/reasoning 모드를 지원하는 모델이면 thinking은 스키마 밖에서 자유롭게 하고 최종 JSON만 가둡니다(Anthropic 문서, vLLM의 reasoning parser). ③ 자유 텍스트로 추론한 뒤 두 번째 호출에서 JSON으로 바꾸는 NL-to-Format은 자유 텍스트와 거의 같은 성능이지만 호출이 두 배입니다(Tam 외).
- **부작용 관리**: `reasoning` 필드는 출력 토큰을 늘립니다 → 사용자 응답·다운스트림에는 `answer` 계열만 내보내고 reasoning은 감사 로그로만 보관합니다. 필드 설명에 "단계당 한 줄"처럼 길이 지침을 주면 비용을 줄일 수 있습니다.
- **검증**: 과제 유형별로 스키마 순서 A/B를 [02편](/posts/ai-sa-02-enterprise-rag-evals/)의 eval 셋으로 비교하세요. "스키마를 켜면 무조건 좋아진다"가 아니라 "추출·분류는 좋아지고, 다단계 추론은 순서 설계가 필요하다"가 정직한 답입니다.

### 3. "스키마 컴파일·캐시와, 언제 구조화 출력 대신 다른 수단을 쓰는지 운영 기준은?"
**"스키마 세트를 적게, 고정하고, 버전을 붙입니다. 컴파일은 워밍업하고, 요청마다 스키마를 조립하지 않습니다."**
- **컴파일 운영**: ① 스키마를 코드 한 곳에서 정의([AI 기초 23])하고 버전 태그를 붙여 **변형을 최소화**합니다. 요청마다 필드를 조건부로 붙이면 캐시 키가 매번 달라져 캐시 적중률이 0이 됩니다. ② Anthropic은 `description`만 바꾸면 캐시가 유지되지만 **구조**를 바꾸면 무효화됩니다 — 구조 변경은 배포 단위로 묶고, 배포 직후 대표 스키마로 **워밍업 요청**(짧은 `max_tokens`)을 보냅니다. ③ vLLM은 캐시가 프로세스 안에만 있어 재시작·스케일 아웃 때마다 컴파일이 다시 납니다 → 콜드 스타트 직후 **TTFT p99**를 따로 모니터링하고, 0으로 스케일 다운되는 환경이면 디스크 캐시 옵션을 검토합니다. ④ OpenAI 10초~1분, Anthropic 180초 타임아웃·`429 schema_compilation_rate_limit_exceeded`처럼 **컴파일 자체가 rate limit과 타임아웃을 가진 자원**이라는 점을 용량 계획에 넣습니다. ⑤ 중첩·`anyOf`·strict 도구 수(최대 256개) 같은 **복잡도 상한**을 배포 전 린트로 검사합니다.
- **토큰당 오버헤드는?** XGrammar 실측으로 JSON Schema에서 토큰당 40 µs 미만, TPOT 6.2→6.3 ms(배치 1) — forward에 비해 무시할 수준입니다. 다만 배치가 커지면 CPU 쪽 마스크 생성이 병목이 될 수 있다는 지적이 있어, **마스크 오버헤드는 스키마별·배치별로 한 번 재 봅니다**.
- **언제 Guided Decoding을 안 쓰나**:
  - **tool calling(strict)** — 모델이 "도구를 부를지 말지" 스스로 판단해야 하는 에이전트 루프라면 tool의 `input_schema` 쪽이 맞습니다(Anthropic: strict tool use도 같은 문법 파이프라인; OpenAI: strict function calling). 응답이 항상 정해진 형식이면 JSON outputs.
  - **경량 후처리** — 자유 텍스트가 본질인 창의적 생성 + 형식이 단순(한 줄 요약, 번호 매기기)이면 정규식·파서가 더 쌉니다.
  - **few-shot + 검증 + 재시도** — 스키마가 너무 커서 컴파일 한도에 걸리거나(Anthropic 400 "too complex"), 한 필드짜리 짧은 분류면 enum 하나로 충분할 때.
  - **단계 분리** — 긴 계산은 자유 텍스트(또는 thinking)로, 마지막 변환만 JSON으로.
- **면접 한 방**: *"구조화 출력은 샘플링 계층에서 형식을 0으로 만드는 장치입니다. SA의 일은 세 가지를 정하는 것입니다 — 스키마를 어떻게 컴파일·캐시할지, 필드 순서로 추론 공간을 어떻게 남길지, 그리고 어떤 요청은 구조화 출력 없이 tool calling·검증 루프로 보낼지."*

### ✅ 프로덕션 체크리스트

- [ ] **스키마는 코드 한 곳에서** 정의하고 버전 태그를 붙인다. 요청마다 스키마를 조립·변형하지 않는다(캐시 키가 바뀐다).
- [ ] **필드 순서**: `reasoning` → `answer`. 사용자 응답에는 `answer`만 내보내고 `reasoning`은 감사 로그로.
- [ ] **strict 스키마 문법**: 모든 필드 `required`, 선택 값은 `null` 유니언, `additionalProperties: false`, 지원하지 않는 키워드(`allOf` 등) 안 쓰기.
- [ ] **잘림·거부 처리**: `max_tokens` 여유, `refusal`·`finish_reason` 분기.
- [ ] **검증 계층**: `json.loads` → 스키마 → 도메인 룰. 재시도 1~2회 상한, 에스컬레이션 큐.
- [ ] **컴파일 운영**: 워밍업 요청, 캐시 크기(`VLLM_XGRAMMAR_CACHE_MB`), 콜드 스타트 TTFT p99, 오토스케일 정책.
- [ ] **계기판**: `parse_fail` · `schema_fail` · `retry_rate` · 첫 요청 지연(컴파일) · TPOT 오버헤드.

---

## ✅ 한 줄 정리
> 구조화 출력은 프롬프트의 부탁을 **샘플링 순간의 −∞ 마스킹**으로 바꿔 JSON 깨짐을 구조적으로 0으로 만드는 장치다. 대가는 둘 — **스키마 컴파일 지연**(캐시·워밍업·스키마 고정으로 다스린다)과 **필드 순서에 따른 추론 공간 손실**(reasoning-first와 thinking으로 다스린다). 이 두 손잡이와 검증 계층을 계약·운영 기준으로 말할 수 있으면 SA 답이 된다.
