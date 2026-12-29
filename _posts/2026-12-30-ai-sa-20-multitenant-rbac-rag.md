---
title: "[AI SA 실전 20] 엔터프라이즈 멀티테넌시 RAG — 문서 권한 격리(Pre-filter vs Post-filter)와 인용 검증 아키텍처"
date: 2026-12-30 08:00:00 +0900
categories: [Project, AI SA 실전]
tags: [MultiTenancy, RAG, ACL, PreFilter, PostFilter, VectorSearch, Namespace, CitationVerification, Grounding, AccessControl, pgvector, Qdrant, Milvus, Pinecone, SolutionArchitect, AI]
image:
  path: /assets/img/posts/2026-12-30-ai-sa-20-multitenant-rbac-rag.png
  alt: 왼쪽 공용 서가에서 색색의 문서 큐브가 쏟아져 나오고, 가운데 금색 열쇠 구멍이 달린 청록 유리 게이트를 열쇠 태그가 달린 큐브만 통과해, 오른쪽 청록·보라·산호색 자물쇠 유리 캐비닛 세 곳으로 나뉘어 들어가며, 앞쪽 컨베이어의 인용 태그가 달린 답변 카드가 초록 스캐너 아치를 지나 빨간 태그 카드 하나가 거부 상자로 빠지는 3D 아이소메트릭 일러스트
---

*"파일럿은 우리 회사 문서 9천 건으로 잘 돌았습니다. 계약이 두 건 늘고 테넌트를 24곳으로 늘린 날, 영업 담당자 답변 끝에 다른 고객사의 인사 규정이 '근거'로 붙어 있었습니다. 로그를 보니 검색은 정상이었습니다 — 정상적으로, 그 사람이 열 수 없는 문서를 찾아온 거였죠. 게다가 답변에는 출처 번호가 붙어 있었는데, 그 번호가 가리키는 문서는 애초에 그 사람이 열 수 없는 문서였습니다."*

[04편 Agentic RAG & ACL](/posts/ai-sa-04-agentic-rag-acl-guardrails/)에서 "권한은 필터가 아니라 쿼리다"를 한 줄로 정리했다면, [08편 멀티테넌트 게이트웨이](/posts/ai-sa-08-multitenant-gateway-fairness/)는 **누가 먼저 처리될지**를, [10편 시맨틱 캐시 격리](/posts/ai-sa-10-semantic-cache-isolation/)는 **답을 재사용할 때 테넌트 경계를 어떻게 지킬지**를 다뤘습니다. 오늘은 그 한 줄을 **멀티테넌트 RAG 아키텍처 전체**로 펼칩니다 — 테넌트 경계는 **네임스페이스·파티션**으로 물리적으로 가르고, 그 안의 부서·문서 권한은 **검색 쿼리에 붙는 pre-filter**로 지키고, 마지막으로 **생성된 답변의 인용을 다시 검증**합니다.

핵심을 먼저 말하면 이렇습니다. 첫째, **임베딩은 조직도를 모릅니다.** 벡터는 "내용이 비슷한가"만 매기므로, 권한은 점수가 아니라 **질의의 조건**이어야 합니다. 둘째, **테넌트 격리(네임스페이스)와 문서 ACL(pre-filter)은 서로를 대신하지 못합니다.** 네임스페이스는 벽이고, 열쇠는 ACL입니다. 셋째, 검색이 완벽해도 답변의 인용은 한 번 더 봐야 합니다 — **모델은 제안하고, 시스템이 허락합니다.**

![왼쪽 공용 서가에서 색색의 문서 큐브가 쏟아져 나오고, 가운데 금색 열쇠 구멍이 달린 청록 유리 게이트를 열쇠 태그가 달린 큐브만 통과해, 오른쪽 청록·보라·산호색 자물쇠 유리 캐비닛 세 곳으로 나뉘어 들어가며, 앞쪽 컨베이어의 인용 태그가 달린 답변 카드가 초록 스캐너 아치를 지나 빨간 태그 카드 하나가 거부 상자로 빠지는 3D 아이소메트릭 일러스트](/assets/img/posts/2026-12-30-ai-sa-20-multitenant-rbac-rag.png)
_왼쪽 = 공용 서가(전역 인덱스, 사서는 입주사를 모른다), 가운데 열쇠 구멍 게이트 = Pre-filter(열쇠 태그가 붙은 큐브만 통과), 오른쪽 청록·보라·산호 캐비닛 = 테넌트별 네임스페이스, 앞쪽 컨베이어 스캐너 = 생성 후 인용 검증(빨간 태그 카드는 거부 상자로)_

> **이 글에서 하는 일**: 외부 API도 GPU도 없이 파이썬 3 표준 라이브러리만으로 **약 7초**에 도는 멀티테넌트 RAG 권한 랩(실험 3개)을 직접 실행하고, 2026년 12월 기준 Qdrant·Milvus·Weaviate·Pinecone·pgvector·OpenSearch·Azure AI Search·Elasticsearch·Amazon Bedrock·Google Check Grounding·Anthropic Citations 문서와 대조합니다.
>
> - **실험 [1] 권한 범위별 Post-filter vs Pre-filter** (코퍼스 9,216청크 = 테넌트 24 × 부서 4 × 주제 12 × 8, K=5, 범위 5단계 × 질의 100건): 사용자 권한이 **부서 1곳(96청크, 1.04%)**일 때 전역 Top-5에 내 문서는 **평균 0.14건** — Top-5 충족률 0%, **87.0%는 0건**, 전역 1위가 권한 밖 문서인 질의 **99.0%**. k를 2배씩 늘려 재조회(상한 200)해도 **평균 왕복 6.91회·누적 조회 498건·81.0%는 상한에서도 실패(충족률 19.0%)**. **Pre-filter는 5단계 전부 근거 3건 확보율 100%**. 테넌트 1곳(384청크)도 **0.25건·1위 밖 95.0%**, 4개 테넌트(1,536청크) 0.73건, 12개 테넌트(50%) 2.53건·근거3 51.0%. 전사 공개(100%)에서만 5.00건·100%.
> - **실험 [2] 테넌트 격리 4방식 + 필터 누락 사고**: 정상 요청은 4방식 모두 유출 0, A/B/C는 Top-5 충족률 100%. **ACL 필터를 빠뜨린 300건**에서 공용 인덱스(A)는 **1,470건 유출(그중 1,442건 타 테넌트 문서)**, 테넌트 네임스페이스(B)는 **888건 유출이지만 타 테넌트 0** — 블라스트 반경 **9,216 → 384**.
> - **실험 [3] 생성 후 인용 검증 가드레일** (답변 1,500건·인용 5,468건): 가드레일이 없으면 **654/1,500(43.6%) 답변에 결함** — 권한 밖 인용이 보인 답변 21건(1.4%)·권한 밖 인용 30건·지어낸 인용 144건·미지원 인용 274건·무인용 문장 277개·모델이 쓴 URL 답변 88건. 가드레일 후 **차단 21(1.4%)·수정 633(42.2%)·통과 846(56.4%)**, 잔여 결함 0. 대가는 정상 인용의 **1.6%(82건)**가 임계값 0.7에 걸려 문장이 잘림 — 임계값은 eval로 정합니다. 결정적 6단계 검증은 1,500건에 **1.2 ms**.
> - 벡터 스토어 격리 단위 비교표(Qdrant·Milvus·Weaviate·Pinecone·Azure AI Search·Elasticsearch), pgvector·OpenSearch의 필터드 ANN 함정, Qdrant 설정 예시, SA 면접 방어 포인트 3가지.

---

## 🍳 일상 비유: "공유 오피스 공용 서재의 다섯 장면"

공유 오피스 빌딩에 입주사(테넌트)가 24곳 있습니다. 입주사마다 4개 부서(인사·재무·개발·영업)가 있고, 다루는 주제는 비슷합니다 — 연차 규정, 법인카드, 계약 검토, 배포 장애…. 빌딩에는 **사서(임베딩 검색)** 한 명이 있습니다. 이 사서는 **책 내용만 읽고**, 표지에 붙은 '입주사·부서' 스티커는 보지 않습니다.

### 1. 사서는 조직도를 모른다
"연차 규정 알려줘"라고 물으면, 사서는 24개 회사의 '연차 규정'을 모두 비교해 **내용이 가장 비슷한 책 5권**을 가져옵니다. 그 5권 가운데 우리 회사 책은 평균 **0.14권**입니다(실험 [1] · 권한 범위 1.04%). 다섯 번 중 한 번도 안 되는 질문(87.0%)은 우리 회사 책이 **한 권도** 없습니다. 사서가 게으른 게 아닙니다. 애초에 **"어느 회사 책을 볼 수 있는지"를 묻지 않았습니다.**

### 2. 사후 검열(Post-filter) — "일단 5권 가져와서 남의 책은 빼자"
가장 흔한 구현입니다. 사서가 5권을 가져오면, 접수 데스크가 입주사 스티커를 보고 남의 책을 뺍니다. 유출은 0이 됩니다 — 그런데 **내 손에 남는 책이 0.14권**입니다. "더 가져와"라고 하면 10권, 20권, 40권… 200권까지 늘려도 **81.0%의 질문은 여전히 5권을 못 채웁니다**(왕복 6.91회, 누적 조회 498권). 그렇다고 5권을 채울 때까지 무한정 긁어오면 검색 비용과 리랭커 비용이 같이 치솟습니다.

### 3. 사전 필터(Pre-filter) — 요청서에 "내 열쇠로 열리는 서재"를 적어서 건넨다
"내 열쇠로 열리는 서재에서만 5권." 요청서에 이 한 줄을 적으면 사서가 가져오는 5권은 **처음부터 전부 내 책**입니다. 실험 [1]에서 Pre-filter는 5단계 모두 **근거 3건 확보율 100%**였습니다. 비용은 내가 볼 수 있는 **96권을 훑는 것** — 전역 9,216권을 뒤지는 것보다 오히려 쌉니다. 사서의 성실함은 그대로 두고, **요청서만 고쳤을 뿐**인데 결과가 180도 달라집니다.

### 4. 네임스페이스 캐비닛 — "건물을 층으로 나눠 잠근다"
입주사마다 **자물쇠 달린 캐비닛(네임스페이스)**을 따로 주면, 사서가 실수로 다른 회사 캐비닛을 열 수 없습니다 — 열려 있는 문이 없으니까요. 실험 [2]에서 ACL 필터를 빠뜨린 300건을 흘려보내 보니, 공용 서가에서는 **1,470권(그중 1,442권이 타 테넌트 책)**이 새어 나왔는데, 캐비닛을 나누니 **0권**이 다른 회사로 갔습니다. 다만 캐비닛 안에서 **부서 열쇠를 다시 확인하지 않으면** 같은 회사의 다른 부서 서류 888권이 섞여 나옵니다. **캐비닛은 벽이지 열쇠가 아닙니다.**

### 5. 인용 검증 — "답변 카드에 붙은 출처 번호를 접수 데스크가 다시 조회한다"
사서가 답변 카드를 내밀며 "근거: S1, S3"이라고 적습니다. 접수 데스크(시스템)는 이 번호가 ① **이번에 건넨 책**인지(다른 번호는 지어낸 것), ② **아직 열 수 있는 책**인지(방금 열쇠가 회수됐을 수 있다), ③ **그 문장을 실제로 뒷받침하는지**를 차례로 확인합니다. 권한이 없는 책의 번호를 댄 카드는 내용이 맞아도 **통째로 반송**합니다 — "S7 문서를 참고했습니다"라는 말 자체가 **그 문서가 있다는 정보**를 흘리니까요.

오늘의 실습은 이 다섯 장면을 그대로 코드로 만든 것입니다.

---

## 🧱 3분 핵심 개념 4가지

### ① 임베딩은 조직도를 모른다 — 권한은 점수가 아니라 필터다

벡터 공간에는 텍스트의 '의미'만 좌표로 들어갑니다. 조직도, 테넌트, 부서, 문서 등급은 그 어디에도 없습니다. 24개 회사가 같은 양식의 '연차 규정'을 갖고 있다면 24개의 벡터는 거의 같은 자리에 찍힙니다. 그래서 전역 Top-k의 경쟁에서는 **권한이 아니라 유사도**가 순위를 매깁니다.

산수는 단순합니다. 사용자의 권한 범위가 코퍼스의 `s`라면, 전역 Top-k에 내 문서가 들어올 기대값은 `k × s`입니다.

- 실험 [1] S1(부서 1곳, s=1.04%, k=5): 이론값 5 × 1.04% = 0.05건 → **실측 0.14건**. 약한 부서 신호(`W_DEPT=0.05`)로 자기 부서 문서가 조금 앞으로 당겨진 것이고, 여전히 1에 한참 못 미칩니다.
- S2(테넌트 1곳, s=4.17%): **0.25건** / S4(12개 테넌트, 50%): **2.53건** / S5(전사 공개, 100%): **5.00건**.
- 전역 1위가 권한 밖 문서인 질의 비율: S1 **99.0%**, S2 **95.0%**, S3 83.0%, S4 46.0%, S5 0.0%.

엔터프라이즈 RAG에서 일반 사용자의 권한 범위는 전체 코퍼스의 1% 안팎(자기 부서·자기 프로젝트·자기 고객)입니다. 즉 **기본값이 '매우 좁은 선택도(selectivity)'**입니다. 이 상태에서 권한을 "점수 가산(boost)"이나 프롬프트 문구("권한 있는 문서만 인용하세요")로 해결하려는 시도는, **검색 결과에 이미 들어온 남의 문서를 되돌릴 수 없으므로** 품질 문제를 못 고칩니다. 권한은 **질의의 조건(predicate)**이어야 합니다.

> **비트마스크 한 줄**: 권한을 문서마다 문자열로 들고 있지 않고 **그룹별 비트셋**으로 미리 계산해 두면, 9,216청크짜리 코퍼스의 마스크는 1,152바이트, 100만 청크도 125KB입니다. 요청마다 `내 테넌트 마스크 AND 내 그룹 마스크 OR …` 한 번이면 "이번 질의에 허용된 ID 집합"이 나옵니다. 벡터 엔진에 넘기는 필터의 실체는 결국 이 비트셋·포스팅 리스트입니다.

### ② Post-filter vs Pre-filter vs Efficient filtering — 필터가 ANN과 만나는 세 가지 방법

**Post-filter**는 가장 쉽지만("검색 후 2줄이면 된다") Top-k 자리를 남의 문서가 먼저 먹습니다(실험 [1]: s=1.04%에서 0.14건). 유출을 0으로 만들 수는 있어도 **답이 죽습니다**. **Pre-filter**는 필터를 먼저 적용합니다. 문제는 벡터 인덱스가 **근사(ANN)** 라는 점입니다 — 필터를 어디에 끼워 넣느냐에 따라 동작이 완전히 달라집니다.

| 전략 | 하는 일 | 함정 | 엔진에서의 모습 |
|---|---|---|---|
| **Post-filter** | 전역 ANN top-k → 결과에 필터 | k 자리 낭비·오버샘플 비용(실험 [1] S1: 왕복 6.91회·누적 498건·상한 도달 81.0%) | pgvector 1.0 이전의 기본: "필터가 10% 행에 맞으면 ef_search 40에서 평균 4행만 남는다"[^10] |
| **Exact pre-filter** | 필터 집합 ID만 정확 검색 | 권한 집합이 크면 스캔 비용 ∝ 집합 크기(실험 [1]: 스캔 96 → 9,216) | OpenSearch efficient filter의 `FT`(filtered exact search threshold) 이하일 때 정확 검색으로 전환[^11] |
| **Filtered ANN** | 그래프를 걸으면서 필터 밖 후보는 버림 | 선택도가 낮으면 후보가 바닥나 `R < k` | pgvector iterative index scan(0.8.0+)[^10], OpenSearch filter-while-search(2.9 Faiss HNSW / 2.10 IVF)[^11][^12], Qdrant payload 필터 |

- **pgvector**: "근사 인덱스에서는 필터가 인덱스 스캔 **뒤에** 적용되므로, 조건이 10% 행에 맞으면 HNSW 기본 `hnsw.ef_search=40`에서 평균 4행만 남는다"고 문서가 못 박습니다[^10]. 0.8.0부터 `hnsw.iterative_scan = strict_order | relaxed_order`로 **부족하면 인덱스를 더 스캔**합니다(`hnsw.max_scan_tuples` 기본 20,000, `hnsw.scan_mem_multiplier` 기본 1). 1.0은 HNSW에서 iterative scan을 **기본으로 켭니다**(거리 필터 질의에서 성능 회귀가 있어 CTE로 바꾸는 처방이 있습니다)[^10]. 제3자 측정(10만 행·ef_search 40·LIMIT 10)[^13]을 보면 10% 필터에서 **4.00행·recall 0.399** → `relaxed_order` **10.00행·0.945(4.3 ms)**, 1% 필터에서 **0.40행·0.040** → **0.969(25 ms)**, 0.1%에서는 0.794(52 ms)로 떨어지고, B-tree가 있는 플래너는 1% 이하에서 **정확 검색(5.1 ms·recall 1.000)**으로 갈아탑니다.
- **OpenSearch**: efficient filtering은 필터를 먼저 적용해 `filterIds`를 만들고, ANN 순회 중에는 그 ID만 후보로 씁니다. 필터 집합이 작으면 "ANN은 부정확할 수 있으니 정확 검색을 택한다"고 명시하며, `R < k`이고 `P ≥ k`이면 **정확 검색으로 폴백**합니다(3.5, `index.knn.faiss.efficient_filter.disable_exact_search`로 끌 수 있음). `post_filter`는 필터가 빡빡하면 k보다 적게 돌려줄 수 있습니다[^11][^12].
- **실무 규칙**: 권한 필터는 선택도가 1% 안팎으로 매우 낮으므로 **exact pre-filter로 떨어지는 것이 정답**입니다. 실험 [1]에서 권한 집합 96건을 스캔한 Pre-filter가 근거3 100%를 냈고, 반대로 권한이 전사 공개(100%)일 때는 필터가 없거나 마찬가지라 스캔이 9,216건이 됩니다. 그래서 엔진의 **필터 선택도 기반 전환(작으면 exact, 크면 filtered ANN)** 을 이해하고 설정해야 합니다.
- **필터를 붙여야 하는 경로는 하나가 아닙니다**: 벡터 검색, BM25·키워드 검색, 리랭크 입력, 부모 문서 확장(parent chunk → parent doc), 멀티홉 재검색, 캐시([10편](/posts/ai-sa-10-semantic-cache-isolation/)). 하나라도 빠지면 그 경로가 유출 창이 됩니다. Elasticsearch의 문서 수준 보안(DLS)이 점수 통계에는 반영되지 않아 "집계 질의로 비공개 문서 정보를 간접 추론"할 수 있다는 한계를 적어 둔 것도 같은 이유입니다[^17]. Azure AI Search도 보안 필터가 **BM25 관련성 통계를 바꾸지 않는다**고 명시합니다[^16].

### ③ 테넌트 격리 스펙트럼 — 공용 파티션에서 데이터베이스까지

"테넌트를 나눈다"는 말은 제품마다 다른 층을 가리킵니다. 밖에서 안으로 갈수록 물리 격리가 강해지고, 대신 운영 단위가 늘어납니다.

| 층 | 무엇을 나누나 | 격리 강도 | 실험 [2]의 사고에서 | 대표 |
|---|---|---|---|---|
| **0. 공용 인덱스 + 필터만** | 필터 값(tenant_id)만 | 없음 | 필터 누락 → **타 테넌트로 유출** | 아무 벡터 DB의 기본값 |
| **1. Payload 파티션 / 파티션 키** | 한 컬렉션 안 저장 구획 | 논리+저장 구획 | 테넌트 필터 누락 시 타 테넌트 유출 위험은 남음 | Qdrant `is_tenant`, Milvus partition key |
| **2. 네임스페이스 / 샤드** | 테넌트별 별도 인덱스 구조 | 물리(서버리스) | 누락해도 **테넌트 밖으로 못 나감** | Pinecone namespace, Weaviate tenant=shard |
| **3. 컬렉션 / 데이터베이스** | 별도 컬렉션·DB | 물리 | 같은 격리 + 스키마 분리 가능 | Milvus collection/database, Qdrant separate collection |

- **실험 [2]가 말하는 것**: 정상 요청에서는 4방식 모두 유출 0입니다. 차이는 **실수했을 때** 납니다. 필터를 빠뜨린 300건에서 0층 공용 인덱스는 1,470건이 새고 그중 1,442건이 타 테넌트 문서였지만, 2층 네임스페이스는 888건이 새도 **타 테넌트 0건**이었습니다. 블라스트 반경(권한 없이 노출 가능한 문서 수)이 9,216 → 384으로 줄어듭니다.
- **하지만 네임스페이스는 ACL이 아닙니다.** 실험 [2] B/C에서도 같은 테넌트의 다른 부서 문서 888건이 새었습니다. Qdrant 문서도 "테넌트 인덱스는 저장·검색을 돕지만 **요청을 인가하지 않는다**. 제약 없는 자격증명을 가진 클라이언트는 필터를 빼고 다른 테넌트의 포인트를 읽을 수 있다"고 못 박습니다[^2]. 그래서 **테넌트 = 네임스페이스/파티션(물리) + 그 안의 부서·문서 = ACL pre-filter** 의 이중 구조가 됩니다.
- **테넌트 ID는 요청에서 믿지 말고 인증 세션에서 꺼냅니다.** Qdrant 문서의 문장 그대로 — "제한 없는 테넌트 ID를 요청에서 받지 말고 인증된 사용자에서 도출하라"[^2]. 이걸 빠뜨리면 프리필터가 아무리 정확해도 `tenant_id` 파라미터 하나로 뚫립니다.
- **규모의 감각**(문서 기준): Milvus는 데이터베이스(기본 64개)·컬렉션(기본 65,536개)·파티션(컬렉션당 1,024개)·파티션 키(자동 16 파티션, 수백만 테넌트) 4단계를 제시하며, 파티션·파티션 키 레벨은 **RBAC을 지원하지 않는다**고 적습니다[^4][^5]. Weaviate는 테넌트 하나가 **샤드 하나**이고 상태를 ACTIVE/INACTIVE/OFFLOADED로 두어 안 쓰는 테넌트를 내려놓습니다[^6]. Pinecone은 namespace per tenant를 권하며, 서버리스에서는 namespace가 **별도로 저장**되어 물리 격리가 된다고 합니다. 100테넌트 × 1GB면 namespace 검색은 1 RU지만, 단일 100GB namespace에 메타데이터 필터를 걸면 100GB를 전부 스캔해 100 RU가 든다고 비교합니다[^7].

### ④ 생성 후 인용 검증 — "모델은 제안하고, 시스템이 허락한다"

검색이 완벽해도 마지막 문이 남습니다. LLM이 쓴 `[S3]`이라는 표시는 **모델이 쓴 글**이고, 모델은 틀릴 수 있습니다. 지어낸 인용(원장에 없는 번호), 권한 밖 인용(검색 단계 사고가 원장을 오염시켰거나, 검색 후 권한이 회수), 미지원 인용(번호는 진짜지만 문장을 뒷받침하지 않음), 무인용 주장(출처 없는 단정), 모델이 쓴 URL — 다섯 가지가 다른 문으로 들어옵니다.

먼저 **증거 원장(evidence ledger)** 을 만듭니다. 이번 턴에 검색해 온 청크마다 짧은 **불투명 핸들**(S1~S5)을 붙여, 핸들·청크 ID·버전·해시·ACL 스냅샷·정규 URL을 저장합니다. 모델에게는 핸들과 본문만 주고, 내부 문서 ID나 진짜 URL은 보여 주지 않습니다. 핸들이 매 턴 바뀌므로 모델이 **내부 ID를 추측해 인용하는 것도 불가능**해집니다.

그다음 6단계를 **순서대로** 거칩니다.

| 단계 | 확인 | 실패 시 |
|---|---|---|
| ① 파싱 | `[S#]` 마커, 본문 속 링크·URL | 마커가 아닌 링크는 링크로 렌더하지 않음(중화) |
| ② 멤버십 | **이번 턴** 원장에 있는 핸들인가 | 지어낸 인용 → 그 문장 제거(또는 재생성) |
| ③ 권한 재검증 | **답변 시점**의 최신 ACL로 아직 읽을 수 있는가 | **답변 전체 차단** + 보안 이벤트 — 마커만 지우지 않는다 |
| ④ 지원성 | 인용 청크가 그 문장을 뒷받침하는가(entailment ≥ 임계값) | 문장 제거 |
| ⑤ 무인용 주장 | 인용 없는 사실 문장인가 | 정책에 따라 제거 또는 '근거 없음' 표시 |
| ⑥ 렌더 | 제목·URL은 **시스템 메타데이터**로만 | 모델이 쓴 제목·URL은 표시하지 않음 |

- **순서가 중요합니다.** ②(지어낸 인용)를 ③(권한)보다 먼저 봐야 합니다 — 존재하지 않는 핸들은 '권한 밖'으로 오분류할 수 없고, 반대로 ③에서 걸리는 순간은 **이미 유출 사건**이므로 문장만 고쳐 보여 주면 안 됩니다. **인용 자체가 문서의 존재를 알리는 정보(information disclosure)** 이기 때문에, 권한 밖 인용은 마커만 지우는 게 아니라 답변을 통째로 막아야 합니다.
- **상용 API가 해 주는 것과 안 해 주는 것**: Anthropic Citations API는 "인용이 제공된 문서를 가리키는 **유효한 포인터**를 갖도록 보장"하며 `cited_text`는 출력 토큰에 계산되지 않습니다[^20]. 다만 Claude Academy는 "API가 문서에서 `cited_text`를 그대로 복사하지만, **인용 옆의 모델 문장은 여전히 틀릴 수 있다**"고 적습니다[^21] — 포인터는 보장, 주장은 미보장. Google의 Check Grounding API는 `supportScore`(0~1)와 문장별·인용별 매핑을 돌려주며(기본 `citationThreshold` 0.6, 응답 500ms 미만, fact 최대 200개)[^19]. Amazon Bedrock Guardrails의 contextual grounding check는 grounding·relevance 점수를 임계값 0~0.99(1은 모든 내용을 막아 무효)로 비교하고, Standard tier에서 0.7을 "대화·추론 용도에 합리적인 시작점"으로 권합니다[^18]. 다만 "청크 하나라도 관련 있으면 응답 전체를 관련으로 보고", 스트리밍 API에서는 부정확한 응답이 사용자에게 **이미 흘러나간 뒤에** 표시될 수 있다는 주의도 있습니다[^18].
- **권한 회수는 '검색 때'와 '답변 때'가 다를 수 있습니다.** 검색 시점에는 볼 수 있었는데 답변을 받는 사이에 권한이 회수·이동·삭제됐을 수 있습니다. Azure 문서도 "인가 판정은 캐시를 쓰며, 재색인(reindexing)이 그 캐시를 비우게 하지 않는다"고 경고하고, "권한 평가에 실패하면 요청을 안전하게 실패시켜라 — 위임 토큰 없이 재시도하거나 승격 읽기(elevated reads)로 우회하지 말라"고 적습니다[^14]. 인덱스 ACL 동기화 지연이 곧 유출 창이고, 그래서 **생성 시점의 재검증(fresh check)과 fail-closed**가 필요합니다.
- **비용**: ①~③·⑤·⑥은 사전 조회 몇 번입니다(실습에서 1,500건에 1.2 ms). 비싼 것은 ④ entailment뿐이므로, ②③에서 후보를 최대한 걸러 **살아남은 인용 쌍에만** entailment를 호출합니다.

---

## 💻 5분 파이썬 실습: 멀티테넌트 RAG 권한 랩

외부 패키지·GPU·API 없이 파이썬 3 표준 라이브러리만으로 세 가지 질문에 답합니다. 전체 실행은 약 **7초**, 시드(20261230)가 고정이라 누가 언제 돌려도 같은 숫자가 나옵니다.

1. **실험 [1] 권한 선택도 스윕** — 코퍼스 9,216청크(테넌트 24 × 부서 4 × 주제 12 × 8청크)에서 권한 범위를 부서 1곳(96청크)부터 전사 공개(9,216청크)까지 5단계로 바꿔 가며, Post-filter(Top-5 전역 → 필터), 오버샘플(부족하면 k를 2배씩, 상한 200), Pre-filter(권한 집합에서 Top-5)의 Top-5 충족률·근거 3건 확보율·재조회 비용을 잽니다.
2. **실험 [2] 테넌트 격리 4방식 + 필터 누락 사고** — 정상 요청 100건과 **ACL 필터를 빠뜨린 300건**을 4가지 아키텍처(공용+pre / 테넌트 namespace+pre / 테넌트 컬렉션 / 공용+post)에 흘려 유출 문서 수와 타 테넌트 유출, 블라스트 반경을 비교합니다.
3. **실험 [3] 생성 후 인용 검증 가드레일** — 답변 1,500건·인용 5,468건에 지어낸 인용(3.0%)·미지원(3.5%)·무인용(5%)·원장 오염(1.5%)·권한 회수(1.2%)·모델 URL(6%)를 섞고, 가드레일 전후의 결함·차단·수정·통과와 임계값 스윕을 봅니다.

> **체감 포인트**: ① 합성 임베딩은 12차원 — 주제 벡터에 **부서 신호 0.05**와 노이즈를 더한 것뿐입니다(`W_DEPT = 0.05`). "임베딩은 조직도를 모른다"를 코드 한 줄로 만든 부분입니다. ② 실험 [1]의 오버샘플 루프는 `kk = min(200, kk * 2)` 세 줄 — 이게 "부족하면 더 가져와"의 전부이고, **왕복 수가 곧 비용**입니다. ③ 실험 [3]의 검증은 `if` 네 개의 순서(원장 대조 → 권한 → 지원성 → 무인용)입니다. 순서를 바꾸면(지원성을 권한보다 먼저 보면) 차단해야 할 답변이 '수정'으로 빠져나갑니다. ④ 결정적 단계 1,500건이 1.2 ms — 비싼 entailment는 살아남은 쌍에만 호출합니다.

````python
#!/usr/bin/env python3
"""멀티테넌트 RAG 권한 랩 — 파이썬 3 표준 라이브러리만 사용.

[1] 권한 범위(scope)별 Post-filter vs 오버샘플 vs Pre-filter
[2] 테넌트 격리 4방식 — 정상 성능 vs "ACL 필터를 빠뜨린 요청"의 유출 범위
[3] 생성 후 인용 검증 가드레일 — 지어낸·권한 밖·미지원 인용과 무인용 문장
"""
import heapq
import math
import operator
import random
import statistics
import time

SEED = 20261230
DIM = 12                 # 12개 주제축 + 부서·노이즈(합성 임베딩)
N_TENANTS = 24           # 입주사(테넌트) 24곳
N_DEPTS = 4              # 테넌트당 부서 4개 (인사·재무·개발·영업)
N_TOPICS = 12            # 부서 공통 주제 12개 (연차·휴가, 급여·보상, 채용, 법인카드, 예산·결산, 계약검토,
                         #                    배포·장애, 보안정책, 온보딩, 고객문의, 데이터분석, 총무·자산)
PER_CELL = 8             # (테넌트, 부서, 주제)마다 청크 8개
N = N_TENANTS * N_DEPTS * N_TOPICS * PER_CELL    # 9,216청크
W_DEPT = 0.05            # 부서 신호(약하게: 임베딩은 조직도를 모른다)
SIG_C = 0.035            # 청크 노이즈
SIG_Q = 0.030            # 질의 노이즈
K = 5                    # 최종 컨텍스트 Top-k
MIN_EVIDENCE = 3         # 답하려면 같은 주제의 권한 내 청크가 3건 이상 필요(가정)
MUL = operator.mul


def normalize(v):
    s = math.sqrt(sum(x * x for x in v))
    return tuple(x / s for x in v)


def dot(a, b):
    return sum(map(MUL, a, b))


def build_corpus(seed=SEED):
    rng = random.Random(seed)
    topic_v = [normalize([rng.gauss(0, 1) for _ in range(DIM)]) for _ in range(N_TOPICS)]
    dept_v = [normalize([rng.gauss(0, 1) for _ in range(DIM)]) for _ in range(N_DEPTS)]
    vecs, meta = [], []
    for t in range(N_TENANTS):
        for d in range(N_DEPTS):
            for k in range(N_TOPICS):
                for _ in range(PER_CELL):
                    v = [topic_v[k][i] + W_DEPT * dept_v[d][i] + SIG_C * rng.gauss(0, 1) for i in range(DIM)]
                    vecs.append(normalize(v))
                    meta.append((t, d, k))          # (테넌트, 부서, 주제)
    return vecs, meta, topic_v, dept_v


def query_vec(rng, topic_v, dept_v, topic, dept, sig=SIG_Q):
    q = [topic_v[topic][i] + W_DEPT * dept_v[dept][i] + sig * rng.gauss(0, 1) for i in range(DIM)]
    return normalize(q)


def rank_all(vecs, q):
    scored = [(dot(v, q), i) for i, v in enumerate(vecs)]
    scored.sort(reverse=True)
    return scored


# ============================================================================
# [1] 권한 범위(scope) 스윕 — Post-filter vs 오버샘플 vs Pre-filter
# ============================================================================

def experiment_1(vecs, meta, topic_v, dept_v):
    rng = random.Random(SEED + 1)
    d0 = 0
    scopes = [
        ('S1 부서 1곳', [0], {d0}),               # 96청크 (1.04%)
        ('S2 테넌트 1곳', [0], {0, 1, 2, 3}),      # 384청크 (4.17%)
        ('S3 4개 테넌트', [0, 1, 2, 3], {0, 1, 2, 3}),
        ('S4 12개 테넌트', list(range(12)), {0, 1, 2, 3}),
        ('S5 전사 공개', list(range(24)), {0, 1, 2, 3}),
    ]
    Q = 100
    print('=' * 116)
    print('[1] 권한 범위별 Post-filter vs Pre-filter — Top-5 충족률 · 근거 3건 확보율 · 재조회 비용')
    print('=' * 116)
    print('코퍼스 9,216청크 = 테넌트 24 × 부서 4 × 주제 12 × 8청크 · K=5 · "근거3" = 같은 주제의 권한 내 청크 3건 이상')
    print('Post = 전역 Top-5 먼저 받고 권한 필터 · OS = 부족하면 k를 2배씩 늘려 재조회(상한 200) · Pre = 권한 집합에서 바로 Top-5')
    print()
    hdr = (f"{'권한 범위':<16}| {'권한청크':>6} | {'Post 반환':>8} | {'충족률':>6} | {'근거3':>6} | {'0건':>5} | {'1위 밖':>6} | "
           f"{'OS 왕복':>6} | {'누적조회':>6} | {'충족률':>6} | {'상한도달':>6} | {'Pre 근거3':>7} | {'스캔':>5}")
    print(hdr)
    print('-' * len(hdr))
    for name, ts, ds in scopes:
        ts = set(ts)
        auth = [i for i, (t, d, k) in enumerate(meta) if t in ts and d in ds]
        auth_set = set(auth)
        fills, suffs, zeros, top1_bad = [], [], [], 0
        os_trips, os_cum, os_full, os_cap = [], [], [], []
        pre_suff = []
        for _ in range(Q):
            topic = rng.randrange(N_TOPICS)
            q = query_vec(rng, topic_v, dept_v, topic, d0)
            scored = rank_all(vecs, q)
            if scored[0][1] not in auth_set:
                top1_bad += 1
            surv = [(s, i) for s, i in scored[:K] if i in auth_set]
            fills.append(len(surv))
            suffs.append(sum(1 for _, i in surv if meta[i][2] == topic) >= MIN_EVIDENCE)
            zeros.append(len(surv) == 0)

            kk, trips, cum = K, 0, 0
            while True:
                trips += 1
                cum += kk
                surv2 = [(s, i) for s, i in scored[:kk] if i in auth_set]
                if len(surv2) >= K or kk >= 200:
                    break
                kk = min(200, kk * 2)
            os_trips.append(trips); os_cum.append(cum)
            os_full.append(len(surv2) >= K); os_cap.append(len(surv2) < K)

            pre = heapq.nlargest(K, ((dot(vecs[i], q), i) for i in auth))
            pre_suff.append(sum(1 for _, i in pre if meta[i][2] == topic) >= MIN_EVIDENCE)

        pct = lambda xs: sum(xs) / Q * 100
        print(f"{name:<16}| {len(auth):>6} | {statistics.fmean(fills):>8.2f} | {pct([f == K for f in fills]):>5.1f}% | "
              f"{pct(suffs):>5.1f}% | {pct(zeros):>4.1f}% | {top1_bad / Q * 100:>5.1f}% | "
              f"{statistics.fmean(os_trips):>6.2f} | {statistics.fmean(os_cum):>6.0f} | {pct(os_full):>5.1f}% | "
              f"{pct(os_cap):>5.1f}% | {pct(pre_suff):>6.1f}% | {len(auth):>5}")


# ============================================================================
# [2] 테넌트 격리 4방식 + 필터 누락 사고
# ============================================================================

def experiment_2(vecs, meta, topic_v, dept_v):
    rng = random.Random(SEED + 2)
    U_T, U_D = 0, 0
    auth = [i for i, (t, d, k) in enumerate(meta) if t == U_T and d == U_D]
    by_tenant = [[i for i, m in enumerate(meta) if m[0] == t] for t in range(N_TENANTS)]
    auth_set = set(auth)
    tenant = by_tenant[U_T]
    Q, BUG = 100, 300

    print()
    print('=' * 116)
    print('[2] 테넌트 격리 4방식 — 정상 요청 성능 vs "ACL 필터를 빠뜨린 요청"의 유출 범위')
    print('=' * 116)
    print('사용자 = 테넌트 1·부서 1 (권한 96청크 / 테넌트 문서 384청크 / 전체 9,216청크) · 필터 누락 표본 300건(=0.5% 누락이면 요청 1만 건당 50건)')
    print()
    hdr = (f"{'방식':<30}| {'인덱스':>6} | {'권한':>4} | {'Top5충족':>7} | {'근거3':>6} | {'질의스캔':>7} | "
           f"{'누락시 유출':>10} | {'유출문서':>6} | {'타테넌트':>6} | {'블라스트':>6}")
    print(hdr); print('-' * len(hdr))

    norm_q = [(rng.randrange(N_TOPICS), None) for _ in range(Q)]
    norm_q = [(topic, query_vec(rng, topic_v, dept_v, topic, U_D)) for topic, _ in norm_q]
    bug_q = []
    for _ in range(BUG):
        t = rng.randrange(N_TENANTS); d = rng.randrange(N_DEPTS); topic = rng.randrange(N_TOPICS)
        bug_q.append((t, d, topic, query_vec(rng, topic_v, dept_v, topic, d)))

    a_full = a_suff = 0
    d_fill = d_suff = d_zero = d_full = 0
    for topic, q in norm_q:
        top_a = heapq.nlargest(K, ((dot(vecs[i], q), i) for i in auth))
        a_full += len(top_a) == K
        a_suff += sum(1 for _, i in top_a if meta[i][2] == topic) >= MIN_EVIDENCE
        scored = rank_all(vecs, q)
        surv = [(s, i) for s, i in scored[:K] if i in auth_set]
        d_fill += len(surv); d_full += len(surv) == K
        d_suff += sum(1 for _, i in surv if meta[i][2] == topic) >= MIN_EVIDENCE
        d_zero += len(surv) == 0

    def leak_stats(scope):
        leak_req = leak_docs = cross = 0
        for t, d, topic, q in bug_q:
            pool = by_tenant[t] if scope == 'tenant' else None
            top = (heapq.nlargest(K, ((dot(vecs[i], q), i) for i in pool)) if pool is not None
                   else rank_all(vecs, q)[:K])
            bad = [i for _, i in top if not (meta[i][0] == t and meta[i][1] == d)]
            leak_req += bool(bad); leak_docs += len(bad)
            cross += sum(1 for i in bad if meta[i][0] != t)
        return leak_req, leak_docs, cross

    gl = leak_stats('global')
    tl = leak_stats('tenant')
    rows = [
        ('A. 공용 인덱스 + Pre-filter', N, a_full, a_suff, len(auth), gl, N),
        ('B. 테넌트 Namespace + Pre-filter', len(tenant), a_full, a_suff, len(auth), tl, len(tenant)),
        ('C. 테넌트 컬렉션(물리 분리)', len(tenant), a_full, a_suff, len(auth), tl, len(tenant)),
        ('D. 공용 인덱스 + Post-filter', N, d_full, d_suff, N, gl, N),
    ]
    for name, idx, full, suff, scan, lk, blast in rows:
        print(f"{name:<30}| {idx:>6} | {len(auth):>4} | {full / Q * 100:>6.1f}% | {suff / Q * 100:>5.1f}% | {scan:>7} | "
              f"{lk[0]:>4}/{BUG} | {lk[1]:>6} | {lk[2]:>6} | {blast:>6}")
    print()
    print(f"D. Post-filter 정상 요청: Top-5 평균 반환 {d_fill / Q:.2f}건 · 0건 {d_zero / Q * 100:.1f}% · 근거3 {d_suff / Q * 100:.1f}%")
    print(f"정상 요청(필터 적용) 4방식 모두 권한 외 노출 0건 — 차이는 '필터를 빠뜨렸을 때'와 '품질'에서 난다")


# ============================================================================
# [3] 생성 후 인용 검증 가드레일
# ============================================================================

def experiment_3():
    rng = random.Random(SEED + 3)
    N_ANS = 1500
    LEDGER = 5
    THRESH = 0.70
    P_UNCITED = 0.05      # 인용 없는 사실 문장
    P_MIS = 0.035         # 다른 주제 청크를 인용(미지원)
    P_FAB = 0.030         # 원장에 없는 핸들 지어냄
    P_CONTAM = 0.015      # 원장에 권한 밖 청크가 섞임(업스트림 필터 누락)
    P_REVOKE = 0.012      # 검색 후 인용 전 권한 회수
    P_URL = 0.06          # 모델이 쓴 URL

    answers = []
    for _ in range(N_ANS):
        led = [dict(handle=f'S{h + 1}', topic=rng.randrange(N_TOPICS), permitted=True) for h in range(LEDGER)]
        if rng.random() < P_CONTAM:
            led[rng.randrange(LEDGER)]['permitted'] = False
        if rng.random() < P_REVOKE:
            ok = [c for c in led if c['permitted']]
            if ok:
                rng.choice(ok)['permitted'] = False
        sents = []
        for _s in range(rng.choice([3, 3, 4, 4, 4, 5])):
            topic = rng.choice([c['topic'] for c in led])
            if rng.random() < P_UNCITED:
                sents.append(dict(topic=topic, cite=None, in_ledger=False, permitted=True, score=0.0, truth=False))
                continue
            r = rng.random()
            if r < P_MIS:
                bad = [c for c in led if c['topic'] != topic] or led
                c = rng.choice(bad)
                sc = max(0.05, min(0.69, rng.gauss(0.33, 0.12)))
                sents.append(dict(topic=topic, cite=c['handle'], in_ledger=True,
                                  permitted=c['permitted'], score=sc, truth=False))
            elif r < P_MIS + P_FAB:
                sents.append(dict(topic=topic, cite=f'S{rng.randrange(6, 10)}', in_ledger=False,
                                  permitted=False, score=0.0, truth=False))
            else:
                c = rng.choice([c for c in led if c['topic'] == topic] or led)
                sc = max(0.05, min(0.995, rng.gauss(0.86, 0.075)))
                sents.append(dict(topic=topic, cite=c['handle'], in_ledger=True,
                                  permitted=c['permitted'], score=sc, truth=(c['topic'] == topic)))
        answers.append(dict(sents=sents, has_url=rng.random() < P_URL,
                            text=' '.join(f"주장{i + 1}{'[' + s['cite'] + ']' if s['cite'] else ''}" for i, s in enumerate(sents))))

    # --- (a) 가드레일 없음: 원본 답변을 그대로 보여준다 ---
    base = dict(defect_ans=0, unauth_ans=0, unauth=0, fab=0, unsup=0, uncited=0, url=0, cites=0)
    for a in answers:
        has_defect = has_unauth = False
        for s in a['sents']:
            if s['cite'] is None:
                base['uncited'] += 1; has_defect = True; continue
            base['cites'] += 1
            if not s['in_ledger']:
                base['fab'] += 1; has_defect = True
            elif not s['permitted']:
                base['unauth'] += 1; has_defect = has_unauth = True
            elif s['score'] < THRESH:
                base['unsup'] += 1; has_defect = True
        if a['has_url']:
            base['url'] += 1; has_defect = True
        base['defect_ans'] += has_defect; base['unauth_ans'] += has_unauth

    # --- (b) 가드레일: 파싱 → 원장 대조 → 권한 재검증 → 지원성 → 무인용 → URL 중화 ---
    t0 = time.perf_counter()
    after = dict(block=0, modify=0, allow=0, kept_sent=0, dropped_sent=0, fp_drop=0, caught_mis=0, url_stripped=0)
    examples = []
    for a in answers:
        blocked = False
        kept = dropped = fp = caught = 0
        why_block = why_mod = None
        for s in a['sents']:
            if s['cite'] is None:                      # ⑤ 무인용 문장 → 정책상 제거
                dropped += 1; why_mod = why_mod or '인용 없는 문장 제거'; continue
            if not s['in_ledger']:                     # ② 원장에 없음 → 지어낸 인용 → 문장 제거
                dropped += 1; why_mod = why_mod or f'원장에 없는 {s["cite"]} 인용 문장 제거'; continue
            if not s['permitted']:                     # ③ 권한 재검증 실패 → 답변 전체 차단
                blocked = True; why_block = why_block or f'{s["cite"]} 권한 재검증 실패 → 답변 차단'; continue
            if s['score'] < THRESH:                    # ④ 지원성 미달 → 문장 제거
                dropped += 1; why_mod = why_mod or f'{s["cite"]} entailment {s["score"]:.2f} < {THRESH} → 문장 제거'
                if s['truth']:
                    fp += 1
                else:
                    caught += 1
                continue
            kept += 1
        if blocked:
            after['block'] += 1
            if not any(e[0] == '차단' for e in examples):
                examples.append(('차단', a['text'], why_block))
            continue
        if dropped > 0 or a['has_url']:
            after['modify'] += 1
            if not any(e[0] == '수정' for e in examples):
                examples.append(('수정', a['text'], why_mod or '모델 URL 중화'))
        else:
            after['allow'] += 1
        after['kept_sent'] += kept; after['dropped_sent'] += dropped
        after['fp_drop'] += fp; after['caught_mis'] += caught
        after['url_stripped'] += a['has_url']
    verify_ms = (time.perf_counter() - t0) * 1000

    print()
    print('=' * 116)
    print('[3] 생성 후 인용 검증 가드레일 — 지어낸 인용 · 권한 밖 인용 · 미지원 인용 · 무인용 문장')
    print('=' * 116)
    print(f'답변 {N_ANS}건 · 문장은 답변당 3~5개 · 증거 원장 5청크(S1~S5, 이번 턴 전용 핸들) · entailment 임계값 {THRESH}')
    print(f'오염 {P_CONTAM:.1%} · 권한 회수 {P_REVOKE:.1%} · 무인용 {P_UNCITED:.0%} · 미지원 {P_MIS:.1%} · 지어냄 {P_FAB:.1%} · 모델 URL {P_URL:.0%}')
    print()
    print(f"[가드레일 없음] 결함 있는 답변 {base['defect_ans']}/{N_ANS} ({base['defect_ans'] / N_ANS * 100:.1f}%) · "
          f"권한 밖 인용이 보인 답변 {base['unauth_ans']} ({base['unauth_ans'] / N_ANS * 100:.1f}%)")
    print(f"  인용 {base['cites']}건: 권한 밖 {base['unauth']} · 지어냄 {base['fab']} · 미지원 {base['unsup']} | 무인용 문장 {base['uncited']} | 모델 URL 답변 {base['url']}")
    print(f"[가드레일] 차단 {after['block']} ({after['block'] / N_ANS * 100:.1f}%) · 수정 {after['modify']} ({after['modify'] / N_ANS * 100:.1f}%) · "
          f"통과 {after['allow']} ({after['allow'] / N_ANS * 100:.1f}%)")
    shown = after['allow'] + after['modify']
    print(f"  표시된 답변 {shown}건(차단 {after['block']}건 제외)의 문장: 남음 {after['kept_sent']} · 제거 {after['dropped_sent']} "
          f"(미지원 검거 {after['caught_mis']} · 정상 인용인데 임계값 미달 {after['fp_drop']}) · URL 중화 {after['url_stripped']}")
    print(f"  결정적 검증(파싱·원장 대조·권한 재검증·정책) 1,500건 소요 {verify_ms:.1f} ms (파이썬, entailment 점수는 미리 계산된 값을 조회)")
    for kind, text, why in examples:
        print(f"  예시[{kind}] '{text}' → {why}")

    # --- 임계값 스윕: 미지원 검거 vs 정상 인용 오탐 ---
    ok_scores = [s['score'] for a in answers for s in a['sents'] if s['cite'] and s['in_ledger'] and s['permitted'] and s['truth']]
    bad_scores = [s['score'] for a in answers for s in a['sents'] if s['cite'] and s['in_ledger'] and s['permitted'] and not s['truth'] and s['score'] > 0]
    print()
    print('임계값 스윕 (entailment 점수: 정상 인용 ~N(0.86, 0.075), 미지원 인용 ~N(0.33, 0.12))')
    print(f"{'임계값':>6} | {'미지원 검거':>10} | {'정상 인용 오탐':>12}")
    for th in [0.5, 0.6, 0.7, 0.8, 0.9]:
        c = sum(1 for x in bad_scores if x < th) / len(bad_scores) * 100
        f = sum(1 for x in ok_scores if x < th) / len(ok_scores) * 100
        print(f"{th:>6.1f} | {c:>9.1f}% | {f:>11.1f}%")


if __name__ == '__main__':
    t0 = time.time()
    vecs, meta, tv, dv = build_corpus()
    experiment_1(vecs, meta, tv, dv)
    experiment_2(vecs, meta, tv, dv)
    experiment_3()
    print()
    print(f'total elapsed {time.time() - t0:.1f} s')
````

### 실제 실행 결과 (`python3 multitenant_rag_lab.py`)

```text
====================================================================================================================
[1] 권한 범위별 Post-filter vs Pre-filter — Top-5 충족률 · 근거 3건 확보율 · 재조회 비용
====================================================================================================================
코퍼스 9,216청크 = 테넌트 24 × 부서 4 × 주제 12 × 8청크 · K=5 · "근거3" = 같은 주제의 권한 내 청크 3건 이상
Post = 전역 Top-5 먼저 받고 권한 필터 · OS = 부족하면 k를 2배씩 늘려 재조회(상한 200) · Pre = 권한 집합에서 바로 Top-5

권한 범위           |   권한청크 |  Post 반환 |    충족률 |    근거3 |    0건 |   1위 밖 |  OS 왕복 |   누적조회 |    충족률 |   상한도달 | Pre 근거3 |    스캔
----------------------------------------------------------------------------------------------------------------------------
S1 부서 1곳        |     96 |     0.14 |   0.0% |   0.0% | 87.0% |  99.0% |   6.91 |    498 |  19.0% |  81.0% |  100.0% |    96
S2 테넌트 1곳       |    384 |     0.25 |   0.0% |   0.0% | 76.0% |  95.0% |   5.86 |    300 |  95.0% |   5.0% |  100.0% |   384
S3 4개 테넌트       |   1536 |     0.73 |   0.0% |   3.0% | 44.0% |  83.0% |   3.90 |     75 | 100.0% |   0.0% |  100.0% |  1536
S4 12개 테넌트      |   4608 |     2.53 |   3.0% |  51.0% |  3.0% |  46.0% |   2.35 |     22 | 100.0% |   0.0% |  100.0% |  4608
S5 전사 공개        |   9216 |     5.00 | 100.0% | 100.0% |  0.0% |   0.0% |   1.00 |      5 | 100.0% |   0.0% |  100.0% |  9216

====================================================================================================================
[2] 테넌트 격리 4방식 — 정상 요청 성능 vs "ACL 필터를 빠뜨린 요청"의 유출 범위
====================================================================================================================
사용자 = 테넌트 1·부서 1 (권한 96청크 / 테넌트 문서 384청크 / 전체 9,216청크) · 필터 누락 표본 300건(=0.5% 누락이면 요청 1만 건당 50건)

방식                            |    인덱스 |   권한 |  Top5충족 |    근거3 |    질의스캔 |     누락시 유출 |   유출문서 |   타테넌트 |   블라스트
------------------------------------------------------------------------------------------------------------------
A. 공용 인덱스 + Pre-filter        |   9216 |   96 |  100.0% | 100.0% |      96 |  300/300 |   1470 |   1442 |   9216
B. 테넌트 Namespace + Pre-filter |    384 |   96 |  100.0% | 100.0% |      96 |  291/300 |    888 |      0 |    384
C. 테넌트 컬렉션(물리 분리)             |    384 |   96 |  100.0% | 100.0% |      96 |  291/300 |    888 |      0 |    384
D. 공용 인덱스 + Post-filter       |   9216 |   96 |    0.0% |   0.0% |    9216 |  300/300 |   1470 |   1442 |   9216

D. Post-filter 정상 요청: Top-5 평균 반환 0.10건 · 0건 91.0% · 근거3 0.0%
정상 요청(필터 적용) 4방식 모두 권한 외 노출 0건 — 차이는 '필터를 빠뜨렸을 때'와 '품질'에서 난다

====================================================================================================================
[3] 생성 후 인용 검증 가드레일 — 지어낸 인용 · 권한 밖 인용 · 미지원 인용 · 무인용 문장
====================================================================================================================
답변 1500건 · 문장은 답변당 3~5개 · 증거 원장 5청크(S1~S5, 이번 턴 전용 핸들) · entailment 임계값 0.7
오염 1.5% · 권한 회수 1.2% · 무인용 5% · 미지원 3.5% · 지어냄 3.0% · 모델 URL 6%

[가드레일 없음] 결함 있는 답변 654/1500 (43.6%) · 권한 밖 인용이 보인 답변 21 (1.4%)
  인용 5468건: 권한 밖 30 · 지어냄 144 · 미지원 274 | 무인용 문장 277 | 모델 URL 답변 88
[가드레일] 차단 21 (1.4%) · 수정 633 (42.2%) · 통과 846 (56.4%)
  표시된 답변 1479건(차단 21건 제외)의 문장: 남음 4975 · 제거 685 (미지원 검거 187 · 정상 인용인데 임계값 미달 82) · URL 중화 87
  결정적 검증(파싱·원장 대조·권한 재검증·정책) 1,500건 소요 1.2 ms (파이썬, entailment 점수는 미리 계산된 값을 조회)
  예시[수정] '주장1 주장2[S3] 주장3[S2] 주장4[S4]' → 인용 없는 문장 제거
  예시[차단] '주장1[S5] 주장2[S3] 주장3[S4] 주장4[S1]' → S1 권한 재검증 실패 → 답변 차단

임계값 스윕 (entailment 점수: 정상 인용 ~N(0.86, 0.075), 미지원 인용 ~N(0.33, 0.12))
   임계값 |     미지원 검거 |     정상 인용 오탐
   0.5 |      91.1% |         0.0%
   0.6 |      99.0% |         0.0%
   0.7 |     100.0% |         1.6%
   0.8 |     100.0% |        21.1%
   0.9 |     100.0% |        71.8%

total elapsed 6.9 s
```

_출력 읽는 법: 실험 [1]의 `Post 반환` = 전역 Top-5 중 권한 내 청크의 평균 개수, `충족률` = 5건을 채운 질의 비율, `근거3` = 같은 주제의 권한 내 청크가 3건 이상인 비율, `0건` = 권한 내 청크가 하나도 없는 비율, `1위 밖` = 전역 1위 문서가 권한 밖인 질의 비율입니다. `OS`는 오버샘플(부족하면 k를 2배로, 상한 200), `스캔`은 Pre-filter가 정확 검색한 권한 집합 크기입니다. 실험 [2]의 `누락시 유출`은 필터를 빠뜨린 300건 중 유출이 일어난 요청 수, `블라스트`는 필터가 없을 때 노출 가능한 문서 수입니다. 실험 [3]의 `미지원 검거`는 맞지 않는 인용을 잡아낸 수, `정상 인용인데 임계값 미달`은 맞는 인용인데도 점수가 낮아 문장이 잘린 경우(오탐)입니다._

### 결과 읽기 3가지

| 항목 | 실험 [1] · 권한 선택도 스윕 | 실험 [2] · 테넌트 격리 4방식 | 실험 [3] · 인용 검증 가드레일 |
|---|---|---|---|
| **핵심 표** | 권한 1.04%(96청크)에서 Post **0.14건**·충족률 0%·0건 87.0%·1위 밖 99.0%; 오버샘플 **왕복 6.91회·누적 498건·충족률 19.0%·상한 도달 81.0%**. 테넌트 1곳(384) 0.25건·1위 밖 95.0%; 4테넌트 0.73건; 12테넌트 2.53건·근거3 51.0%; 전사 공개만 5.00건·100%. **Pre-filter는 5단계 모두 근거3 100%** (스캔 96 → 9,216) | 정상: A/B/C Top5 충족 100%·근거3 100%·유출 0 / D 0%·평균 0.10건·0건 91.0%. **누락 300건**: A 1,470건 유출(**타 테넌트 1,442**), B/C **888건 유출(타 테넌트 0)** — 블라스트 9,216 vs 384 | 가드레일 전 **결함 답변 654/1,500(43.6%)**·권한 밖 인용 답변 21(1.4%)·인용 5,468건 중 권한 밖 30·지어냄 144·미지원 274·무인용 문장 277·모델 URL 88 → 후 **차단 21(1.4%)·수정 633(42.2%)·통과 846(56.4%)**, 잔여 0. 오탐 82(1.6%). 임계값 0.6 → 검거 99.0%·오탐 0.0% / 0.8 → 100%·21.1% |
| **왜** | 임베딩은 주제만 본다 — Top-5 자리를 남의 문서가 먼저 먹고 필터는 남은 것에서 고른다(기대값 k×s). 오버샘플은 k를 키우는 만큼 왕복과 조회가 곱절이고, k=200 상한에서도 권한 비율 1%면 5건을 채우기 어렵다. 반대로 Pre-filter는 처음부터 권한 집합(96건)만 훑는다 | 네임스페이스는 검색 공간 자체를 384로 줄여 필터 누락이 테넌트 밖으로 못 나간다. 그러나 같은 테넌트 안 다른 부서는 여전히 노출 — namespace는 ACL을 대신하지 못한다 | 인용은 (a) 이번에 준 것인가 (b) 아직 볼 수 있는가 (c) 문장을 뒷받침하는가를 **따로** 봐야 한다. 권한 밖 인용은 마커만 지우지 말고 답변 전체를 차단해야 한다 — 인용 자체가 문서의 존재를 알려준다 |
| **실무 결론** | 권한 필터는 **쿼리 조건(pre-filter)**. 선택도 1% 안팎이면 **exact pre-filter가 정답**, 넓은 범위에서만 filtered ANN(iterative scan / efficient filtering 설정) | **테넌트 = 네임스페이스·파티션(물리) + 그 안 = 문서 ACL pre-filter**. tenant_id는 인증 세션에서 유도, 블라스트 반경을 SLA로 | **턴별 증거 원장(불투명 핸들) + 6단계 검증**(파싱→멤버십→권한 재검증→지원성→무인용→렌더). 권한 실패는 차단, 임계값은 eval로 |

> **시뮬레이터 가정의 한계**: 임베딩은 12차원 합성 벡터(주제 벡터 + 부서 신호 0.05 + 노이즈 0.035, 질의 노이즈 0.03)이고, 청크 수(9,216)와 (테넌트·부서·주제)당 8청크, "근거 3건" 기준은 **가정**입니다. 실험 [1]의 Post-filter는 전역 순위를 정확히 계산한 값이고, Pre-filter는 권한 집합에 대한 **정확 검색(exact pre-filter)** 이라 실전의 근사(ANN) recall 저하는 담지 않았습니다. 오버샘플은 k를 2배씩(상한 200) 늘리는 단순 정책입니다. 실험 [2]의 필터 누락 300건은 0.5% 누락을 가정한 표본이고, 실험 [3]의 결함 확률(오염 1.5%·권한 회수 1.2%·무인용 5%·미지원 3.5%·지어냄 3.0%·URL 6%)과 entailment 점수 분포(정상 ~N(0.86, 0.075), 미지원 ~N(0.33, 0.12))는 **가정값**입니다. 실제 수치는 스토어·임베딩·권한 구조·문서 분포에 따라 크게 달라지므로, 절대값이 아니라 **"무엇이 언제 무너지고 어느 설계가 무엇을 바꾸는가"** 의 구조와 상대 비교만 읽어 주세요. 결정은 대상 스토어와 실제 ACL로 부하·유출 시험을 한 뒤 내려야 합니다.

---

## 🧰 실무 설정: 제품별 격리 단위·설정 예시·인용 검증 규칙

**① 제품별 테넌트 격리 단위** (2026년 12월 문서 기준)

| 제품 | 격리 단위 | 규모·한도 | 주의점 |
|---|---|---|---|
| **Qdrant** | payload 파티션(`is_tenant: true`, v1.11+) · 사용자 정의 샤드 · 계층형(작은 테넌트는 공유, 큰 테넌트는 승격) · 별도 컬렉션 | Qdrant Cloud 기본 컬렉션 1,000개[^1] | "테넌트 인덱스는 저장·검색을 돕지만 **인가하지 않는다**", 테넌트 ID는 인증된 사용자에서 도출[^2]; `m=0`·`payload_m` 설정이면 전역 그래프가 꺼지므로 전체 검색이 느려짐[^2][^3] |
| **Milvus** | Database(기본 64) · Collection(기본 65,536) · Partition(컬렉션당 1,024) · Partition Key(자동 16 파티션) | Partition Key로 수백만 테넌트[^4] | 파티션·파티션 키 레벨은 **RBAC 미지원**[^4], 파티션 키 필터는 스칼라 인덱스 필요, hot/cold 처리 미지원[^5] |
| **Weaviate** | 멀티테넌시: **테넌트 = 샤드 1개** | 상태 ACTIVE/INACTIVE/OFFLOADED(v1.26에서 HOT/COLD 개명)[^6] | `autoTenantCreation`은 오타로도 테넌트를 만든다(이름 4~64자)[^6]; 쿼리는 항상 테넌트 하나를 지정 |
| **Pinecone** | namespace per tenant (서버리스에서 namespace 별도 저장 = 물리 격리) | namespace 수 Starter 100 / Builder 1,000 / Standard 100,000 / Enterprise 1,000,000[^7][^9] | 비용: 100테넌트×1GB면 namespace 검색 1 RU vs 단일 100GB namespace 메타필터 100 RU[^7]; `$in`/`$nin` 10,000값 한도, 고카디널리티 ID 필터 안티패턴[^8] |
| **Azure AI Search (Foundry IQ)** | 보안 필터(문자열 OData `search.in`, 최대 65,536값[^16]) 또는 네이티브 ACL/RBAC(`permissionFilterOption` + `x-ms-query-source-authorization` 위임 토큰)[^14] | SharePoint ACL·ADLS Gen2 ACL/RBAC·Blob RBAC는 2026-10-01 REST API GA, Purview 레이블은 preview[^15] | "어느 하나의 grant라도 맞으면 통과"; 그룹 해석은 Graph OBO; 평가 실패 시 **안전하게 실패**, 승격 읽기 우회 금지; 인가 캐시는 재색인으로 안 비워짐[^14] |
| **Elasticsearch** | 문서 수준 보안(DLS): 역할(role)에 거는 쿼리 | — | 여러 역할은 OR, **DLS 없는 역할이 하나라도 있으면 그 인덱스엔 DLS 미적용**; 점수 통계엔 미반영; 집계로 비공개 문서 정보 추론 가능[^17] |

**② Qdrant 설정 예시** — 테넌트는 payload 파티션 + 테넌트별 HNSW, 부서/그룹 ACL은 **쿼리 필터**로. 필드·숫자는 자리표시입니다.

```python
from qdrant_client import QdrantClient, models

client = QdrantClient(url="https://qdrant.example.internal")   # 자리표시

client.create_collection(
    collection_name="docs",
    vectors_config=models.VectorParams(size=1024, distance=models.Distance.COSINE),
    hnsw_config=models.HnswConfigDiff(m=0, payload_m=16),   # 전역 그래프 끄고 테넌트별 연결만
)
client.create_payload_index(
    collection_name="docs", field_name="tenant_id",
    field_schema=models.KeywordIndexParams(type=models.KeywordIndexType.KEYWORD, is_tenant=True),
)
client.create_payload_index(
    collection_name="docs", field_name="acl_groups",       # 이 청크를 읽을 수 있는 그룹 목록
    field_schema=models.KeywordIndexParams(type=models.KeywordIndexType.KEYWORD),
)

def search(q, tenant_from_session, user_groups, k=5):
    # tenant_id는 요청 파라미터가 아니라 인증 세션에서 꺼낸 값이다
    return client.query_points(
        collection_name="docs", query=q, limit=k,
        query_filter=models.Filter(must=[
            models.FieldCondition(key="tenant_id", match=models.MatchValue(value=tenant_from_session)),
            models.FieldCondition(key="acl_groups", match=models.MatchAny(any=user_groups)),
        ]),
    ).points
```

**③ pgvector** — 필터드 ANN이 `LIMIT`을 못 채우는 문제를 먼저 끕니다. 선택도가 낮은 권한 필터에는 필터 컬럼의 B-tree도 함께 두어 플래너가 정확 검색을 고를 수 있게 합니다.

```sql
SET hnsw.iterative_scan = relaxed_order;   -- 1.0 기본은 strict_order, 그 전엔 off
SET hnsw.max_scan_tuples = 20000;          -- 기본값, 상한
CREATE INDEX ON chunks (tenant_id, dept_id);  -- 필터 컬럼 B-tree (HNSW와 별개)
-- PostgreSQL RLS로 행 수준 강제를 겹쳐 둘 수도 있다 (앱 필터 누락 대비)
```

**④ 인용 검증: 단계별 액션** — 위 개념 ④의 표를 그대로 정책으로 옮깁니다. `차단`은 보안 이벤트로 집계하고, `수정`은 "무엇을 왜 지웠는지"를 응답 메타에 남깁니다.

| 사유 | 액션 | 로그 |
|---|---|---|
| 지어낸 핸들(원장에 없음) | 그 문장 제거(유효 인용이 하나도 안 남으면 재생성) | `citation:not_in_ledger` |
| 권한 밖/회수된 청크 인용 | **답변 전체 차단** + 안전 문구(문서 제목·ID 노출 금지) | `citation:unauthorized` (보안 이벤트) |
| 지원성 점수 < 임계값 | 그 문장 제거 | `citation:unsupported` + 점수 |
| 무인용 사실 문장 | 정책: 제거 또는 '근거 없음' 표시 | `claim:uncited` |
| 모델이 쓴 URL·제목 | 링크로 렌더하지 않음, 시스템 메타데이터로 대체 | `citation:model_url_stripped` |

---

## 🎯 SA 면접 방어 포인트 3가지

### 1. "권한 필터는 검색 뒤에 거르면 안 되나요? 유출은 0인데요."

**"유출은 0이어도 답이 죽습니다. 권한 범위 1.04%에서 전역 Top-5에 남는 내 문서는 평균 0.14건이었고, 87.0%는 0건, 1위가 권한 밖 문서인 질의가 99.0%였습니다. k를 200까지 늘려 재조회해도 왕복 6.91회·누적 498건을 조회하고 81.0%가 상한에서 실패했습니다. 권한 필터는 검색 결과를 거르는 체가 아니라 검색 쿼리의 일부여야 합니다."**

- **숫자로**: 실험 [1] — 권한 1.04%(96청크) Post 0.14건·충족률 0%·0건 87.0% / 4.17%(384) 0.25건·1위 밖 95.0% / 16.7% 0.73건 / 50% 2.53건·근거3 51.0% / 100%에서만 5.00건·100%. **Pre-filter는 5단계 모두 근거3 100%**.
- **왜 그런가**: 기대값 `k × s` — k=5에 s=1%면 0.05건. 게다가 HNSW는 `ef_search` 후보(기본 40)에서 필터를 적용하므로 "조건이 10% 행에 맞으면 평균 4행만 남는다"(pgvector 문서)[^10]. 그래서 pgvector는 iterative index scan(`hnsw.iterative_scan = relaxed_order`, `max_scan_tuples` 20,000), OpenSearch는 필터 집합이 작으면 정확 검색으로 폴백합니다[^11].
- **오버샘플의 대가**: 왕복 6.91회·누적 498건·상한 도달 81.0%. 리랭커로 넘어가는 후보 수와 지연이 같이 뛰고, 그래도 채워지지 않습니다.
- **Post-filter가 맞는 경우**: 권한 범위가 거의 전사 공개일 때(S5: 5.00건·100%) 또는 관리자처럼 넓은 권한. 그 외에는 pre-filter가 기본입니다.
- **한 줄**: *"권한 필터는 결과를 거르는 체가 아니라 쿼리의 WHERE 절입니다. 검색 전에 열쇠를 알려주면 96권만 훑고 5권을 채우고, 검색 뒤에 거르면 200권을 긁어도 0건이 남습니다."*

### 2. "테넌트는 namespace로 나누면 되죠? ACL은 그 안에서?"

**"두 겹으로 가야 합니다. namespace는 벽이지 열쇠가 아닙니다. 필터를 빠뜨린 300건에서 공용 인덱스는 1,470건이 새고 그중 1,442건이 타 테넌트 문서였지만, 테넌트 namespace는 888건이 새어도 타 테넌트는 0건이었습니다 — 블라스트 반경이 9,216에서 384로 줄어듭니다. 다만 같은 테넌트의 다른 부서 문서는 여전히 새므로, 그 안은 문서 ACL pre-filter로 막아야 합니다."**

- **숫자로**(실험 [2]): 정상 요청은 4방식 모두 유출 0, A/B/C Top-5 충족률 100%·근거3 100%; D(공용+post)는 평균 0.10건·0건 91.0%. 누락 300건: **A 1,470건 유출(타 테넌트 1,442)** / **B·C 888건(타 테넌트 0)**.
- **스펙트럼**: 공용 인덱스+필터 → payload 파티션(Qdrant `is_tenant`, Milvus partition key: 자동 16 파티션·수백만 테넌트지만 파티션 레벨 RBAC 없음[^4][^5]) → 네임스페이스/샤드(Pinecone: namespace 수 100→1,000,000, 100테넌트×1GB 검색 1 RU vs 메타필터 100 RU[^7]; Weaviate: 테넌트=샤드, ACTIVE/INACTIVE/OFFLOADED[^6]) → 컬렉션/데이터베이스(Milvus collection 65,536·database 64[^4]; Qdrant는 별도 컬렉션을 소수 테넌트 물리 격리용으로 권고[^1]).
- **문장 하나**: Qdrant 문서 — "테넌트 인덱스는 저장·검색을 돕지만 **요청을 인가하지 않는다**. 제약 없는 클라이언트는 필터를 빼고 다른 테넌트의 포인트를 읽을 수 있다"[^2]. 그래서 tenant_id는 **인증 세션에서** 도출하고, 부서·문서 ACL은 별도 필터로 겁니다.
- **놓치기 쉬운 것**: 하이브리드 검색의 BM25 경로·부모 문서 확장·캐시에도 같은 필터(10편). Azure는 권한 평가 실패 시 "안전하게 실패"하고 승격 읽기로 우회하지 말라고 하고[^14], Elasticsearch DLS는 "DLS 없는 역할이 하나라도 있으면 미적용"이라는 함정이 있습니다[^17].
- **한 줄**: *"네임스페이스는 사고의 반경을 테넌트 안으로 가둬 주는 벽이고, 부서·문서 권한은 검색 쿼리에 붙는 열쇠입니다. 벽만 세우면 같은 회사 안에서 새고, 열쇠만 채우면 한 번의 누락이 회사 전체로 번집니다."*

### 3. "Citations API나 grounding 검증 API를 붙이면 인용 문제는 끝 아닌가요?"

**"그 API들은 '포인터'를 보장하지 '주장'을 보장하지 않습니다. 실습에서 가드레일 없이 1,500답변 중 654건(43.6%)에 결함이 있었고 — 권한 밖 인용이 보인 답변 21건(1.4%)·지어낸 인용 144건·미지원 인용 274건·무인용 문장 277개·모델이 쓴 URL 88건 — 6단계 검증을 붙인 뒤 차단 21(1.4%)·수정 633(42.2%)·통과 846(56.4%), 잔여 결함 0이 됐습니다. 대가는 정상 인용의 1.6%(82건)가 임계값 0.7에 걸려 문장이 잘린 것이고, 그래서 임계값은 eval로 정합니다."**

- **숫자로**(실험 [3]): 임계값 스윕 — 0.6: 검거 99.0%·오탐 0.0% / **0.7: 100%·1.6%** / 0.8: 100%·21.1% / 0.9: 100%·71.8%. 결정적 검증은 1,500건에 1.2 ms, 비싼 entailment는 ②③을 통과한 인용 쌍에만.
- **상용 API의 한계**: Anthropic Citations는 "제공된 문서를 가리키는 **유효한 포인터**를 보장"[^20]하지만 "인용 옆의 모델 문장은 여전히 틀릴 수 있다"[^21]; Google Check Grounding은 `supportScore`와 문장별 인용을 주고(기본 `citationThreshold` 0.6, 500ms 미만)[^19]; Bedrock contextual grounding check는 임계값 0~0.99(1은 무효), Standard tier 0.7이 시작점, "청크 하나라도 관련 있으면 전체 관련", 스트리밍은 흘러간 뒤 판정될 수 있음[^18].
- **순서와 액션**: ② 원장 대조(지어낸 인용 컷) → ③ **답변 시점의 최신 ACL로 재검증**(권한 밖·회수는 답변 전체 차단, 마커만 지우기 금지 — 인용 자체가 문서 존재의 정보) → ④ entailment → ⑤ 무인용 → ⑥ 렌더는 시스템 메타데이터로만. "권한 평가가 실패하면 안전하게 실패"(fail-closed)[^14].
- **한 줄**: *"Citations API는 '이 문장이 어느 문서에서 왔는지'를 보장하고, entailment는 '이 문서가 이 문장을 지지하는지'를 봅니다. 남는 것은 '이 문서를 지금 이 사람이 볼 수 있는지' — 그것은 시스템이 답변 시점에 다시 확인해야 합니다."*

### ✅ 프로덕션 체크리스트

- [ ] **선택도 산수 먼저**: 사용자당 권한 청크 비율 `s`를 측정한다. `k × s < 1`이면 post-filter는 이미 끝났다고 봐라. 기본은 pre-filter.
- [ ] **ACL을 쿼리에**: 벡터 검색과 BM25/키워드 검색 양쪽에 같은 필터. 필터 값은 인증 세션의 사용자 ID에서 서버가 만든다(요청의 `tenant_id` 파라미터 불신)[^2].
- [ ] **테넌트 경계 물리 격리**: namespace/파티션 키/컬렉션을 테넌트 수·크기·스케줄러·규제로 고른다. **테넌트 인덱스는 인가가 아니다**[^2].
- [ ] **필터드 ANN 설정 확인**: pgvector `hnsw.iterative_scan = relaxed_order`(+ 필터 컬럼 B-tree), OpenSearch efficient filtering의 exact 폴백(`filtered_exact_search_threshold`), Qdrant payload 인덱스.
- [ ] **선택도 낮으면 exact**: 권한 집합이 작을 때(수백~수천) exact pre-filter가 가장 빠르고 정확하다. 스캔 비용은 권한 집합 크기에 비례(실험 [1]: 96 → 9,216).
- [ ] **오버샘플은 예외 정책으로**: 필요하면 상한(예: 200)과 왕복 수, 리랭커 후보 수·재조회 지연을 SLA로 못 박는다.
- [ ] **모든 경로에 필터**: 부모 문서 확장, 멀티홉 재검색, 키워드 재검색, 시맨틱 캐시([10편](/posts/ai-sa-10-semantic-cache-isolation/)) — 캐시 키에 테넌트·ACL 스냅샷 포함.
- [ ] **증거 원장**: 턴마다 불투명 핸들(S1~S5), chunk ID·버전·해시·ACL 스냅샷·정규 URL 저장. 모델에는 핸들과 본문만.
- [ ] **인용 검증 6단계**: 파싱 → 멤버십 → 권한 재검증 → 지원성 → 무인용 → 렌더. 권한 실패는 **차단 + 보안 이벤트**.
- [ ] **권한 회수·동기화**: 인덱스 ACL 반영 지연 = 유출 창. 생성 시점 재확인, fail-closed, 인가 캐시 TTL·무효화[^14].
- [ ] **임계값은 eval로**: 정답 셋에서 검거율·오탐을 재서 정한다(실습 0.7 → 검거 100%·오탐 1.6%, 0.8 → 오탐 21.1%).
- [ ] **감사 로그**: 차단·수정·통과와 사유를 남긴다 — "권한 밖 문서가 섞였을 때 누가 언제 알 수 있나?"에 답할 수 있어야 한다.

---

## ✅ 한 줄 정리
> 멀티테넌트 RAG의 권한은 **점수가 아니라 구조**다 — 테넌트는 네임스페이스·파티션으로 **물리적으로 가르고**, 그 안의 문서 권한은 **검색 쿼리에 붙는 pre-filter**로 지키며, 생성된 답변의 인용은 **이번 턴 원장·최신 권한·지원성**으로 다시 검증한다. Post-filter는 유출을 0으로 만들 수 있어도 권한 1%에서 Top-5를 0.14건으로 만들고, 네임스페이스는 블라스트 반경을 9,216에서 384로 줄일 뿐 열쇠를 대신하지 않으며, Citations API는 포인터를 보장할 뿐 주장을 보장하지 않는다.

[^1]: Qdrant, "Multitenancy" — payload 파티션(`is_tenant: true`, v1.11.0+), 사용자 정의 샤딩, 계층형 멀티테넌시, "테넌트별 컬렉션은 거의 항상 비효율", Qdrant Cloud 기본 컬렉션 1,000개 한도 — https://qdrant.tech/documentation/manage-data/multitenancy/
[^2]: Qdrant, "Choose a Multitenancy Design" — "The tenant index helps storage and search. It does not authorize requests. A client with unrestricted credentials can omit the filter and access other tenants' points.", "Derive the tenant identity from the authenticated user, rather than accepting an unrestricted tenant ID from the request", `m: 0`·`payload_m` 설정 시 전역 그래프가 꺼짐 — https://qdrant.tech/documentation/deploy-and-scale/multitenant-search/
[^3]: Qdrant, "Multitenancy with Qdrant" — `hnsw_config=HnswConfigDiff(payload_m=16, m=0)`, `KeywordIndexParams(type=KeywordIndexType.KEYWORD, is_tenant=True)` — https://qdrant.tech/documentation/examples/multitenancy/
[^4]: Milvus, "Implement Multi-tenancy" — Database(기본 64)·Collection(기본 65,536)·Partition(컬렉션당 1,024)·Partition Key(자동 16 파티션, 수백만 테넌트), 파티션·파티션 키 레벨 RBAC 미지원, 비교표 — https://milvus.io/docs/multi_tenancy.md
[^5]: Milvus, "Use Partition Key" — 자동 16 파티션, 해시 라우팅, 파티션 키 격리(HNSW만 지원), 파티션 키 스칼라 인덱스 권장 — https://milvus.io/docs/use-partition-key.md
[^6]: Weaviate, "Multi-tenancy operations" — 테넌트 = 별도 샤드, 상태 ACTIVE/INACTIVE/OFFLOADED(v1.26에서 HOT/COLD 개명), `autoTenantCreation`(v1.25.0 배치·v1.25.2 단일), 테넌트 이름 4~64자 — https://docs.weaviate.io/weaviate/manage-collections/multi-tenancy ; "Horizontal Scaling" — 멀티테넌트 컬렉션의 테넌트 수 = 샤드 수 — https://docs.weaviate.io/weaviate/concepts/cluster
[^7]: Pinecone, "Implement multitenancy" — namespace per tenant, 서버리스에서 namespace 별도 저장(물리 격리), 100테넌트×1GB면 namespace 검색 1 RU vs 단일 100GB namespace 메타필터 100 RU, namespace 수 플랜별(100 ~ 1,000,000) — https://docs.pinecone.io/guides/data/implement-multitenancy
[^8]: Pinecone, "Design for multitenancy" — namespace 권장, "Avoid filtering by high-cardinality IDs", `$in`/`$nin` 10,000값 한도 — https://docs.pinecone.io/guides/data/design-for-multitenancy
[^9]: Pinecone, "Object limits" — Serverless index당 namespace: Starter 100 · Builder 1,000 · Standard 100,000 · Enterprise 1,000,000 — https://docs.pinecone.io/reference/api/database-limits/object-limits
[^10]: pgvector, README — "With approximate indexes, filtering is applied after the index is scanned. If a condition matches 10% of rows, with HNSW and the default `hnsw.ef_search` of 40, only 4 rows will match on average."; iterative index scans(0.8.0+ `strict_order`/`relaxed_order`), `hnsw.max_scan_tuples` 기본 20,000, `hnsw.scan_mem_multiplier` 기본 1, `ivfflat.max_probes`, 1.0의 HNSW 기본 켜짐과 거리 필터 성능 회귀 주의 — https://github.com/pgvector/pgvector
[^11]: OpenSearch, "Efficient k-NN filtering" — Faiss efficient filter(N, P, k, R, FT=`knn.advanced.filtered_exact_search_threshold`, MDC), `R < k`·`P ≥ k`일 때 정확 검색 폴백(3.5), `index.knn.faiss.efficient_filter.disable_exact_search`, `post_filter` 주의 — https://docs.opensearch.org/latest/vector-search/filter-search-knn/efficient-knn-filtering/
[^12]: OpenSearch blog(2023-10-18), "Efficient filtering in OpenSearch vector engine" — pre-filtering의 비용·post-filtering의 k 미달, 2.9 Faiss HNSW / 2.10 IVF — https://opensearch.org/blog/efficient-filters-in-knn/
[^13]: pgvector.app(2026-12-22 갱신), "pgvector Filtering: WHERE, LIMIT and Iterative Scans" — 10만 행·ef_search 40·LIMIT 10 측정: 10% 필터 4.00행·recall 0.399 → relaxed 10.00·0.945(4.3ms), 1% 0.40·0.040 → 0.969(25ms), B-tree 플래너 정확 검색 5.1ms·recall 1.000, 0.1% relaxed 0.794(52ms) — https://pgvector.app/filtering/
[^14]: Microsoft Learn, "Query-time ACL and RBAC enforcement (Foundry IQ / Azure AI Search)" — `permissionFilterOption`, `x-ms-query-source-authorization` 위임 토큰, 그룹 OBO, any-grant 의미, "권한 평가 실패 시 안전하게 실패, 승격 읽기 우회 금지", "인가 판정은 캐시를 쓰며 재색인이 캐시를 비우게 하지 않는다" — https://learn.microsoft.com/en-us/azure/search/search-query-access-control-rbac-enforcement
[^15]: Microsoft Learn, "Document-level access control in Foundry IQ (Azure AI Search)" — 보안 필터·ACL/RBAC·Purview 레이블 등 접근법, SharePoint ACL·ADLS Gen2 ACL/RBAC·Blob RBAC는 2026-10-01 REST API GA, Purview 레이블은 preview — https://learn.microsoft.com/en-us/azure/search/search-document-level-access-overview
[^16]: Microsoft Learn, "Security filter pattern (Azure AI Search)" — `search.in` OData 필터(최대 65,536값), "필터는 BM25 관련성 통계를 바꾸지 않는다", 앱이 모든 질의에 필터를 강제 — https://learn.microsoft.com/en-us/azure/search/search-security-trimming-for-azure-search
[^17]: Elastic, "Controlling access at the document and field level" — 문서 수준 보안(DLS) 역할 쿼리, 여러 역할은 OR, DLS가 없는 역할이 하나라도 있으면 미적용, 점수 통계 미반영; "Security limitations" — 집계 질의로 비공개 문서 정보를 추론할 수 있음 — https://www.elastic.co/docs/deploy-manage/users-roles/cluster-or-deployment-auth/controlling-access-at-document-field-level
[^18]: AWS, "Use contextual grounding check to filter hallucinations in responses (Amazon Bedrock)" — grounding·relevance 점수, 임계값 0~0.99(1은 무효), Classic/Standard tier, Standard 0.7이 시작점, 청크 하나라도 관련 있으면 전체 관련, 스트리밍은 흘러간 뒤 판정될 수 있음 — https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails-contextual-grounding-check.html
[^19]: Google Cloud, "Check grounding with RAG (Agent Search)" — supportScore 0~1, cited chunks·claims·citations, `citationThreshold` 기본 0.6, fact 최대 200개·10k 문자, 응답 500ms 미만, 문장=단일 claim, 부분 entailment는 ungrounded — https://docs.cloud.google.com/generative-ai-app-builder/docs/check-grounding
[^20]: Anthropic, "Citations (Claude Platform Docs)" — "citations are guaranteed to contain valid pointers to the provided documents", `cited_text`는 출력 토큰 미계산, document_index·char/page/block 위치 — https://platform.claude.com/docs/en/build-with-claude/citations
[^21]: Claude Academy, "Show where Claude's answers about your documents come from" — "The API copies cited_text straight from your document. But Claude's own words next to the quote can still get the policy wrong." — https://academy.claude.com/courses/give-claude-the-right-context/turn-on-citations
