---
layout: single
title: "엔터프라이즈 AI 플랫폼 설계 (2): 장애 격리와 프로덕션 운영화(LLMOps)"
excerpt: "GPU 메모리 부족, 느린 응답, 노드 간 통신 장애에 대비하는 서킷 브레이커, 드레인, 단계적 배포와 헤지 요청을 살펴보고 운영상 한계와 비용을 정리한다."
categories: [agent]
tags: [agent, llmops, fault-tolerance, high-availability, circuit-breaker, failover, slo, 정리, 설명]
toc: true
toc_sticky: true
sidebar_main: true
date: 2026-10-20
last_modified_at: 2026-12-09
use_math: true
---

## 이 글을 30초에 파악하기

LLM 서버 한 대가 멈추거나 느려지면 다른 서버로 요청을 보낼 수 있다. 하지만 이미 시작된 응답이 복구된다는 뜻은 아니고, 남은 서버의 용량도 필요하다. 이 글은 **장애를 발견해 격리하고, 진행 중인 요청을 처리하며, 안전하게 교체하는 방법**과 그 대가를 살펴본다.

<a id="이런-분께--llm-서비스를-운영에-올렸거나-올리기-직전이라-gpu가-죽으면-어떻게-되지가-궁금한-엔지니어-처음-읽을-때는-1장과-2장만-봐도-전체-구조가-잡히고-45장은-실제-코드와-측정값이-필요할-때-찾아보면-된다"></a>

앞 글[^3]에서 프라이빗 인프라와 분산 서빙을 다뤘다면, 이번에는 서비스를 배포한 뒤 장애와 변경을 다루는 운영을 살펴본다. 모델 가중치와 요청별 KV 캐시가 GPU 메모리를 차지하고, 긴 입력이나 출력은 처리 시간을 늘릴 수 있다. 새 서버가 모델을 준비하는 동안 남은 서버에 요청이 몰릴 수도 있다.

여기서 **p99 지연 시간**은 관측한 요청 지연의 99백분위수다. 예를 들어 p99가 3초라면 측정 구간에서 대략 99%의 요청이 그 시간 이내에 끝났다는 뜻이지, 가장 느린 요청이 3초라는 뜻은 아니다. 평균만 보면 소수 사용자의 긴 대기가 가려질 수 있어 함께 살핀다. 서비스마다 응답 완료 시간뿐 아니라 첫 토큰이 나오기까지 걸리는 시간도 따로 측정해야 한다.

---

## 1. 프로덕션 AI 서빙 클러스터의 3대 장애 모드

다음은 실제 측정 결과가 아니라, 운영에서 대비할 수 있는 장애 시나리오다. 증상과 원인은 서빙 엔진, 하드웨어, 요청 구성에 따라 달라진다.

### 1.1 GPU 메모리 단편화와 비정상 OOM(Out of Memory) 스파이크

**OOM(Out of Memory)**은 필요한 메모리를 확보하지 못하는 상황이다. 예를 들어 긴 입력 여러 건이 동시에 들어오면 요청별 KV 캐시가 커져 GPU 메모리가 부족해질 수 있다. 사용 가능한 메모리가 남아 있어도 할당 방식에 따른 단편화가 영향을 줄 수 있다. 엔진에 따라 요청이 거절되거나 실패할 수도, 워커가 종료될 수도 있다.

대응하려면 입력 길이와 동시 요청 수를 제한하고, 메모리 사용량과 대기열을 관찰하며 여유 용량을 확보한다. PagedAttention 같은 메모리 관리 기법도 도움이 될 수 있지만 OOM을 없애지는 않는다.

### 1.2 헤드 오브 라인 블로킹(Head-of-Line, HoL)과 롱테일 지연

**HoL 블로킹**은 앞선 작업이나 공유 자원을 차지한 작업 때문에 다른 작업이 기다리는 현상이다. 예를 들어 긴 생성 요청과 짧은 요청이 GPU 자원을 놓고 경쟁하면 짧은 요청의 대기 시간도 늘 수 있다. 다만 긴 요청이 같은 배치의 모든 요청을 반드시 끝까지 막는 것은 아니며, 연속 배치 같은 스케줄링 방식에 따라 영향이 다르다.

입력·출력 길이별 지연과 대기열을 확인하고 요청 크기 제한, 스케줄링, 용량 조정을 검토한다. p99를 낮추는 목표는 세울 수 있지만, 특정 조치가 항상 효과를 내는 것은 아니다.

### 1.3 노드 간 패브릭 플래핑(Flapping)과 부분 장애

모델을 여러 GPU에 나누어 실행할 때 GPU 사이 통신에 오류가 생기면 추론이 멈추거나 시간 초과가 날 수 있다. 프로세스와 HTTP 포트는 살아 있어도 실제 추론이 진행되지 않는 이른바 **좀비 파드**가 될 수 있다. 쿠버네티스의 `Running` 상태만으로 추론 가능 여부를 알 수는 없다.

짧은 테스트 추론에 시간 제한을 걸고 통신 오류와 큐 지표를 함께 관찰한다. 프로브 자체도 자원을 쓰며 일시적인 과부하에 실패할 수 있으므로, 한 번의 실패만으로 모든 파드를 동시에 재시작하지 않도록 기준을 정해야 한다.

---

<a id="2-무중단-고가용성ha을-위한-4계층-회복성-아키텍처"></a>

## 2. 고가용성(HA)을 위한 4계층 회복성 아키텍처

네 가지 대응을 조합할 수 있다. 각각은 다른 문제를 다루며 **무중단이나 특정 SLO 달성을 보장하지 않는다**. SLO(서비스 수준 목표)는 예를 들어 일정 기간 요청 성공률이나 지연 시간에 대해 팀이 정하는 목표다.

### 2.1 계층 1: 슬라이딩 윈도우 적응형 서킷 브레이커 (Adaptive Circuit Breaker)

**서킷 브레이커**는 반복해서 실패하거나 지나치게 느린 서버로 새 요청을 보내는 일을 잠시 중단하는 장치다. 최근 일정 시간의 오류율이나 지연을 보는 **슬라이딩 윈도우**를 쓰면 오래된 장애보다 최근 상태에 집중할 수 있다.

정상 상태에서는 요청을 보내고(`Closed`), 기준을 넘으면 해당 서버를 격리한다(`Open`). 일정 시간이 지난 뒤 제한된 시험 요청을 보내고(`Half-Open`), 결과에 따라 복구하거나 다시 차단한다. 기준은 서비스의 실제 트래픽과 SLO를 보고 정하며, 요청 수가 적을 때는 지표가 불안정할 수 있다.

격리하면 해당 서버의 처리 용량도 사라진다. 공통 장애로 모든 서버가 느려진 상황에서는 차단과 재시도가 오히려 나머지 서버를 압박할 수 있다.

### 2.2 계층 2: 그레이스풀 워커 드레인 (Graceful Draining)

**드레인(draining)**은 서버를 종료하거나 교체하기 전에 새 요청을 받지 않도록 하고 이미 처리 중인 요청을 마칠 시간을 주는 절차다. 예를 들어 모델을 교체할 때 파드를 라우팅 대상에서 제외하고, 진행 중인 스트림이 끝나기를 종료 유예 시간 동안 기다린다.

이때 라우팅 변경이 전파되는 시간과 애플리케이션의 종료 처리, 로드 밸런서의 동작을 함께 고려해야 한다. 유예 시간이 끝나거나 노드가 갑자기 죽으면 진행 중인 요청은 끊길 수 있다. 서킷을 열었다고 반드시 파드를 종료해야 하는 것도 아니다.

아래 그림은 **종료 중인 파드의 한 상태**를 보여 준다. `ready`는 false이고 `serving`은 true일 수 있다. 실제 트래픽 처리는 이를 사용하는 프록시와 인그레스의 구현 및 설정에 달려 있다.

![종료 중인 파드의 EndpointSlice 조건: ready false, serving true, terminating true](/assets/images/agent/official-enterprise-ai-platform-fault-tolerance-operations.webp)

[그림 크게 보기](/assets/images/agent/official-enterprise-ai-platform-fault-tolerance-operations.webp)

*출처: Kubernetes Authors, [Advancements in Kubernetes Traffic Engineering — Figure 6](https://kubernetes.io/blog/2022/12/30/advancements-in-kubernetes-traffic-engineering/) · [CC BY 4.0](https://github.com/kubernetes/website/blob/38552b318453cbf9e282f36262a6f163bb7a8017/LICENSE) · WebP 변환*

<a id="23-계층-3-제로-다운타임-가중치-롤아웃-canary--blue-green-shift"></a>

### 2.3 계층 3: 단계적 모델 롤아웃 (Canary & Blue-Green Shift)

새 모델이 가중치를 불러오고 테스트 추론을 마친 뒤 트래픽을 보낸다. **카나리 배포**는 처음에 일부 요청만 새 버전으로 보내 결과를 확인한 뒤 비율을 늘리는 방법이다. **블루-그린 배포**는 기존 환경과 새 환경을 별도로 준비하고 트래픽을 전환하는 방법이다.

오류와 지연이 악화되면 이전 버전으로 되돌릴 수 있도록 준비한다. 두 버전을 동시에 유지할 GPU 용량이 필요하고, 라우팅 전파나 진행 중인 요청 때문에 전환과 롤백이 즉시 끝나거나 중단이 없다고 단정할 수는 없다.

### 2.4 계층 4: p99 테일 레이턴시 방어 (Speculative Hedged Requests)

**헤지 요청(hedged request)**은 첫 요청의 응답이 일정 시간 늦으면 다른 복제본에도 같은 요청을 보내고, 먼저 성공한 응답을 채택하는 방법이다.[^1] LLM 스트리밍에서는 예를 들어 첫 토큰까지 걸리는 시간인 **TTFT(Time To First Token)**를 기준으로 백업 요청을 시작하는 설계를 생각할 수 있다.

첫 토큰을 사용자에게 보내기 전에 승자를 고르고 나머지를 취소하더라도, 취소가 서버에 반영되기 전까지 중복 연산과 비용이 발생할 수 있다. 첫 토큰이 빨랐던 서버가 끝까지 빠르다는 보장도 없다. 이미 사용자에게 스트림을 보낸 뒤에는 다른 응답으로 단순히 이어 붙일 수 없다. 두 복제본이 같은 과부하나 네트워크 문제를 겪으면 헤징 효과도 작아진다.

---

## 3. TypeSafe System One(Jev) 기반 지능형 헬스 프로브

HTTP 포트가 열렸는지 확인하는 것과 실제 추론이 가능한지 확인하는 것은 다르다. 기본적으로 시간 제한이 있는 테스트 추론과 오류·메모리 지표를 수집하고, 정해진 규칙으로 대응하는 편이 출발점으로 단순하다.

추가로 TypeSafe의 **Jev**[^2]에 관측된 상태와 질문을 전달해 구조화된 판단을 받는 방식을 검토할 수 있다. 다만 Jev가 GPU를 직접 검사하는 것은 아니다. 관측값이 빠지거나 틀리면 판단도 영향을 받으며, 모델 응답의 불확실성, 호출 지연과 비용, 장애 시 대체 경로도 고려해야 한다. 자동 격리의 유일한 근거로 쓰기 전에 실제 장애 데이터로 검증하고, 민감한 로그를 외부로 전송해도 되는지 확인한다.

### 3.1 헬스체크 평가 루브릭 (Python SDK)

아래는 공식 Python SDK의 질문 형식을 활용한 **가상의 관측값 예제**다. `typesafe-sdk` 설치와 API 키가 필요하며, 이 코드가 프로브 실행이나 트래픽 격리를 수행하지는 않는다. `Score`와 `Noul`은 확정적인 참·거짓이 아니라 점수 또는 확률을 반환한다.[^2]

```python
from typesafe_sdk import Choice, Noul, Score, TypeSafeClient

# 예시 입력: 실제 운영에서는 프로브와 모니터링 시스템에서 수집한다.
state = {
    "probe": "timed out",
    "recent_errors": "increased",
    "gpu_memory": "high usage",
}

with TypeSafeClient(model="jev-latest") as client:
    result = client.system_one(
        state=state,
        questions={
            "node_status": Choice(
                instructions="What serving status do the observations suggest?",
                criteria={
                    "healthy": "The probe succeeds without observed errors.",
                    "degraded": "The probe succeeds but errors or delays are observed.",
                    "unresponsive": "The inference probe times out.",
                },
            ),
            "memory_pressure": Score(
                instructions="How severe is the reported GPU memory pressure?",
                criteria=["Low usage", "High usage", "Memory exhausted"],
            ),
            "probe_timed_out": Noul(
                instructions="The reported inference probe timed out."
            ),
        },
    )

print(result.choices["node_status"].choice)
print(result.scores["memory_pressure"].score)
print(result.nouls["probe_timed_out"].noul)
```

---

## 4. 호스트 레벨 장애 격리 쿡북

다음 코드는 개념을 보여 주는 **비스트리밍 헤지 요청 예제**다. 응답 전체를 기다리므로 TTFT를 측정하지 않는다. 두 워커는 동일한 요청을 처리할 수 있고, 호출은 중복 실행해도 안전하다고 가정한다. `httpx`가 필요하며 URL과 지연 시간은 설명용이다. 서킷 브레이커, 인증, 전체 요청 시간 제한, 재시도 예산, 지표 수집은 포함하지 않은 코드이므로 운영에 그대로 사용하지 않는다.

```python
import asyncio
import httpx

WORKER_A = "http://worker-a.internal:8000/v1/completions"
WORKER_B = "http://worker-b.internal:8000/v1/completions"


async def call_worker(client, url, payload):
    response = await client.post(url, json=payload, timeout=30.0)
    response.raise_for_status()
    return response.json()


async def call_with_hedging(client, payload, hedge_after=0.8):
    tasks = [asyncio.create_task(call_worker(client, WORKER_A, payload))]
    pending = set(tasks)
    try:
        # 첫 응답을 잠시 기다리고, 실패하거나 늦으면 백업을 시작한다.
        done, pending = await asyncio.wait(pending, timeout=hedge_after)
        for task in done:
            try:
                return task.result()
            except (httpx.HTTPError, ValueError):
                pass

        backup = asyncio.create_task(call_worker(client, WORKER_B, payload))
        tasks.append(backup)
        pending.add(backup)

        while pending:
            done, pending = await asyncio.wait(
                pending, return_when=asyncio.FIRST_COMPLETED
            )
            for task in done:
                try:
                    return task.result()
                except (httpx.HTTPError, ValueError):
                    continue  # 한 워커가 실패해도 다른 워커의 결과를 기다린다.
        raise RuntimeError("Both inference requests failed")
    finally:
        for task in tasks:
            if not task.done():
                task.cancel()
        await asyncio.gather(*tasks, return_exceptions=True)
```

이 예제는 설명을 위해 모든 HTTP 실패를 동일하게 취급한다. 실제로는 잘못된 요청 같은 재시도해도 소용없는 오류와 일시적 오류를 구분해야 한다. 로컬 태스크 취소도 서버의 GPU 연산 중단을 보장하지 않는다. 실제 스트리밍 구현은 첫 토큰을 받기 전의 경쟁, 승자 선택 후 단일 스트림 전달, 연결 종료와 서버 측 취소를 별도로 구현해야 한다.

---

<a id="5-정량적-실측-비교-the-receipts"></a>

## 5. 효과를 측정하는 방법

아래는 **측정 계획**이지 실측 결과가 아니다.

동일한 모델, 요청 길이 분포, 부하, GPU 구성에서 기준 구성과 회복성 구성을 비교한다. 노드 종료, 통신 장애, 메모리 부족을 각각 주입하고 정상 트래픽으로 복구될 때까지 관찰한다. 부하 테스트와 SLO 설정의 기본 흐름은 관련 글[^4]을 참고할 수 있다.

| 확인할 항목 | 살펴볼 내용 |
|---|---|
| 사용자 영향 | 성공률, 오류율, 타임아웃과 중간에 끊긴 스트림 |
| 지연 | 첫 토큰까지의 시간과 전체 응답 시간의 p50·p95·p99, 측정 구간과 표본 수 |
| 복구 | 장애 감지부터 격리와 정상 용량 회복까지 걸린 시간 |
| 비용 | 추가 요청 수, 실제 GPU 사용량, 취소 후에도 진행된 연산 |

실험에서 성공률이나 p99가 개선되더라도 그 결과는 해당 부하와 장애 조건에 한정된다. 장애 주입은 격리된 환경에서 시작하고, 운영에 적용한다면 영향 범위와 중단 기준을 먼저 정한다.

---

## 6. 엔지니어링 한계와 운영 비용 분석

1. **헤지와 재시도의 비용**: 같은 요청을 여러 번 처리하면 GPU 연산과 과금이 늘 수 있다. 과부하 상태에서는 중복 요청이 대기열을 더 키울 수도 있으므로 백업 요청 비율과 동시성에 상한을 두고 실제 비용을 측정한다. 재시도 횟수·전체 시간에도 예산을 두고, 일시적 오류에는 간격을 늘리고 무작위성을 더해 동시 재시도 쏠림을 줄인다.
2. **멱등성과 스트리밍**: 멱등성은 같은 작업을 여러 번 실행해도 결과적인 부작용이 한 번 실행한 것과 같다는 성질이다. 결제, 메시지 발송, 에이전트의 도구 실행처럼 부작용이 있는 작업은 단순히 복제하거나 재시도하면 중복 실행될 수 있다. 작업별 중복 방지 키와 서버 측 처리가 필요하며, 스트림이 일부 전달된 뒤의 재시도는 사용자에게 중복 또는 다른 답을 보여 줄 수 있다.
3. **콜드 스타트와 여유 용량**: 새 워커가 모델을 불러와 준비되는 동안 남은 워커가 부하를 감당해야 한다. 대기 중인 복제본이나 추가 노드가 도움이 될 수 있지만 필요한 수와 준비 시간은 모델 크기, 저장소, GPU 용량과 장애 범위를 기준으로 측정해 정한다.

---

## References

[^1]: Jeffrey Dean and Luiz André Barroso, [*The Tail at Scale*](https://research.google/pubs/the-tail-at-scale/) (2013). 일반적인 분산 시스템의 헤지 요청 연구이며, LLM 서빙의 효과를 보장하지 않는다.
[^2]: TypeSafe AI, [Introduction](https://docs.typesafe.ai/introduction.md), [Python quick start](https://docs.typesafe.ai/introduction/quickstart.md), [Score](https://docs.typesafe.ai/primitives/score.md).
[^3]: ingu627.github.io: [엔터프라이즈 AI 플랫폼: 프라이빗 경계와 분산 서빙](/llm/enterprise-ai-platform-disaggregated-serving-kvcache-gaie/) (2026).
[^4]: ingu627.github.io: [부하 테스트로 검증하는 오토스케일링: Azure Load Testing과 p95 SLO](/azure/azure-load-testing-slo/) (2026).
