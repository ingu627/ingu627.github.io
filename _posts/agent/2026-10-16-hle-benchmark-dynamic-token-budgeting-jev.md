---
layout: single
title: "HLE와 동적 추론 예산: Jev 판정으로 요청마다 토큰 예산 나누기"
excerpt: "HLE가 측정하는 능력과 추론 토큰의 의미를 살펴보고, Jev의 사전 판정으로 요청별 추론 예산을 조절하는 설계와 검증 방법을 정리한다."
categories: [agent]
tags: [agent, hle, benchmark, jev, typesafe-ai, test-time-compute, token-budget, 정리, 설명]
toc: true
toc_sticky: true
sidebar_main: true
date: 2026-10-16
last_modified_at: 2026-12-09
use_math: true
---

## 이 글을 30초에 파악하기

AI 모델이 문제를 잘 푸는지 확인하는 것과, 답을 얻기까지 얼마나 많은 계산을 쓰는지 확인하는 것은 다른 일이다. 이 글은 전문가 수준의 학술 문제를 모은 **HLE**를 살펴본 뒤, 요청마다 추론 예산을 다르게 배정하는 설계를 제안한다.

흐름은 간단하다. **요청과 문맥을 관찰 → Jev로 작업 유형과 추론 필요성을 판정 → 판정 결과에 따라 생성 모델의 예산을 선택**한다. 예산을 크게 잡을수록 반드시 정답률이 오르는 것은 아니며, 여기의 Jev 연계는 검증된 성능 결과가 아니라 실험할 설계 가설이다.

<a id="이런-분께--최신-추론형-ai를-서비스에-도입하려다-토큰-비용과-응답-지연으로-고민하는-개발자-처음-읽을-때는-22절의-토큰-폭발-실측과-31절의-2계층-아키텍처부터-살펴보고-구체적인-계산-코드가-필요할-때-4절을-보면-된다"></a>

<a id="1-swe-bench-verified의-포화와-벤치마크-패러다임-전환"></a>

## 1. SWE-bench Verified와 벤치마크의 한계

<a id="11-97-수렴과-비용-파레토cost-latency-pareto의-부상"></a>

### 1.1 점수와 비용을 함께 보기

**SWE-bench Verified**는 실제 GitHub 이슈를 해결하도록 모델에 코드를 수정하게 한 뒤 테스트 통과 여부로 평가하는 500개 과제의 집합이다.[^5] 모델 비교에서는 해결률뿐 아니라 실행 환경, 재시도 횟수, 모델 호출 비용과 지연 시간도 함께 봐야 한다. 비슷한 점수라도 이를 얻는 방법과 비용이 다를 수 있기 때문이다.

특정 리더보드의 높은 점수만으로 모든 코딩 평가가 포화되었다고 결론 내릴 수는 없다.

<a id="12-정적-문제은행의-종언과-openai의-보고-중단"></a>

### 1.2 공개 문제와 OpenAI의 보고 중단

공개된 문제와 해답이 모델의 학습 데이터에 포함되는 **데이터 오염**이 있으면, 점수가 새로운 문제 해결 능력을 얼마나 반영하는지 판단하기 어려워진다. 테스트가 올바른 수정까지 거부할 수도 있다.

OpenAI는 2026년 2월 SWE-bench Verified에 대해 두 문제를 보고하고, 자사 점수 발표를 중단하면서 SWE-bench Pro를 권장했다.[^5] 이는 OpenAI의 분석과 결정이지 모든 리더보드가 종료되었다는 뜻은 아니다. 다른 벤치마크도 과제와 채점 방식에 맞춰 해석해야 한다.

<a id="2-humanitys-last-examhle과-추론-토큰-폭발-실측"></a>

## 2. Humanity's Last Exam(HLE)과 추론 계산량

### 2.1 HLE의 데이터셋 설계와 신뢰도(Confidence) 측정

CAIS와 Scale AI가 만든 **HLE**는 수학, 자연과학, 인문학 등 전문가가 작성한 학술 문제 2,500개로 구성된다.[^1] 객관식과 정답이 정해진 단답형이 있고, 일부는 텍스트와 이미지를 함께 이해해야 한다. 빠른 검색만으로 풀기 어렵게 설계했지만 검색으로 절대 풀 수 없다는 보장은 아니다.

논문의 평가는 정답률과 함께 **보정(calibration)**을 살펴본다. 예를 들어 모델이 자신 있다고 말한 답들 중 실제 정답 비율이 그 확신도와 가까운지 확인한다. 다만 높은 HLE 점수가 곧 자율 연구나 실제 서비스 운영 능력을 입증하는 것은 아니다. 시험이 다루는 범위는 정답이 정해진 학술 문제다.[^1]

<a id="단일-질문에-최대-88000개의-출력-토큰을-쓰는-사례가-관측된다-만약-엔터프라이즈-환경에서-모든-사용자-인바운드-쿼리를-최상위-추론-모드xhighmax로-직행시킨다면-단-며칠-만에-월간-api-예산이-바닥난다-p95-테일-레이턴시tail-latency가-30초1분-이상으로-치솟아-시스템이-마비된다"></a>
<a id="22-88만-토큰-폭발-문항당-추론-토큰-실측치"></a>

### 2.2 요청마다 달라지는 추론 토큰

**추론 토큰**은 일부 모델이 최종 답변 전에 문제를 풀기 위해 생성하는 토큰이다. 최종 답변 토큰과 별도로 집계되거나 외부에 보이지 않을 수 있으며, 계량과 과금 방식은 제공자마다 다르다. 같은 모델이라도 질문과 문맥, 추론 설정, 도구 사용에 따라 생성량과 응답 시간이 달라질 수 있다. 예산 상한은 허용량이지 실제로 반드시 소비할 양이 아니다.

HLE 논문은 평가한 추론 모델의 **전체 출력 토큰**을 길이별로 묶어 정답률을 비교했다. 해당 분석에서는 약 $2^{14}$ 토큰 부근에서 정답률이 정점에 이른 뒤 낮아지는 경향이 있었다.[^1] 이는 그 실험의 관찰이며, 모든 요청에 같은 상한이 최적이라는 인과적 증거나 일반 규칙은 아니다.

평가 기관별 수치도 조건을 살펴야 한다. 예를 들어 Artificial Analysis는 HLE의 텍스트 전용 부분집합을 평가하고, 문항당 출력 토큰을 추론과 답변으로 나누어 표시한다.[^6] 토큰 수만으로 서비스의 실제 지연이나 비용을 단정해서도 안 된다.

<a id="3-해결책-system-onejev과-하이브리드-추론의-동적-결합"></a>

## 3. 설계 제안: System One(Jev)과 동적 추론 예산

일부 생성 모델은 일반 응답과 확장 추론 중 선택하거나 추론량을 조절할 수 있다. 지원되는 방식은 모델과 API마다 다르다. **동적 예산 라우팅**은 모든 요청에 같은 한도를 주지 않고 사전 판정에 따라 설정을 달리하는 방법이다. 추론이 필요 없는 요청에 과한 예산을 배정하지 않으려는 시도이지, Jev가 모델의 토큰을 직접 제한하는 기능은 아니다.

### 3.1 2-Tier 동적 예산 할당 아키텍처

1. **관찰**: 사용자 요청과 필요한 문맥을 준비한다. 질문이 짧더라도 관련 코드나 문서가 길고 복잡할 수 있다.
2. **판정**: Jev의 `Choice`로 작업 유형, `Score`로 추론 깊이, `Noul`로 확장 추론이 유용할지에 대한 점수를 요청한다.[^2][^4] 이 값은 판정 모델의 추정치이지 정답이나 실제 필요한 토큰 수를 보장하지 않는다. 확률의 신뢰성도 서비스 데이터로 검증해야 한다.
3. **예산 분기**: 애플리케이션이 판정값을 받아 낮음·중간·높음 등의 예산을 선택하고, 대상 모델이 지원하는 설정으로 변환해 호출한다. 예를 들어 간단한 조회에는 확장 추론을 끄고, 복잡한 코드 분석에는 더 높은 한도를 시험할 수 있다.

이 구조에는 Jev 호출 비용과 지연이 추가된다. 또한 사전 판정을 잘못하거나 높은 예산이 불필요할 수 있으므로 정확도·총비용·전체 지연을 함께 측정해야 한다.

아래 그림은 비슷하게 작은 판정 모델이 먼저 평가하고 필요하면 큰 모델로 넘기는 vLLM Semantic Router의 캐스케이드다. 그림은 **모델 선택**의 예이고, 이 글의 제안은 판정값으로 **추론 예산**을 선택한다. 그림의 실험 결과를 Jev의 성능으로 해석하면 안 된다.

![2단 캐스케이드: 작은 판정 모델이 먼저 답하고 확률이 임계값을 넘지 못하면 큰 모델로 승격](/assets/images/agent/official-hle-benchmark-dynamic-token-budgeting-jev.webp)

[그림 크게 보기](/assets/images/agent/official-hle-benchmark-dynamic-token-budgeting-jev.webp)

*출처: vLLM Semantic Router, [System One Auto — Cascade](https://github.com/vllm-project/semantic-router/blob/a548c21818f120dcad8ce17e3e11aa2f39b7ceeb/website/static/img/blog/system-one-auto/cascade.svg) · [Apache-2.0](https://github.com/vllm-project/semantic-router/blob/a548c21818f120dcad8ce17e3e11aa2f39b7ceeb/LICENSE) · WebP 변환*

---

## 4. 구현 쿡북: TypeSafe Jev 루브릭과 동적 예산 계산기

다음 코드는 흐름을 보여주는 **설계 예제**다. `typesafe-sdk` 설치와 `TYPESAFE_API_KEY` 설정이 필요하다.[^2] 추론 예산 값과 분기 기준은 설명을 위한 임의의 값이며, 아직 정확도나 절감 효과를 검증한 값이 아니다. 예제는 Jev만 호출하고 생성 모델은 호출하지 않는다.

### 4.1 Jev 평가 루브릭 정의 (Python SDK)

루브릭은 판정에 사용할 기준이다. `Score`는 0부터 순서대로 정의한 각 수준의 확률을 반영한 **실수 기대값**을 반환하므로 정수와 정확히 일치하는지 비교하지 않는다.[^2]

```python
from typesafe_sdk import AsyncTypeSafeClient, Choice, Score, Noul

BUDGET_ROUTING_RUBRIC = {
    "task_nature": Choice(
        instructions="사용자 요청의 주요 작업 유형을 선택하세요.",
        criteria={
            "factual_retrieval": "사실 확인이나 문서 검색",
            "code_syntax_edit": "코드 수정",
            "multi_step_reasoning": "여러 조건을 고려하는 분석이나 문제 해결",
            "open_ended_creative": "창작이나 아이디어 제안",
        },
    ),
    "reasoning_depth": Score(
        instructions="요청과 문맥을 고려해 필요한 추론 깊이를 평가하세요.",
        criteria=[
            "단순 확인이나 조회",
            "소수의 조건을 확인하는 간단한 분석",
            "여러 조건이나 구성 요소를 함께 살피는 분석",
            "복잡한 가설을 검토하고 반례를 확인하는 분석",
        ],
    ),
    "requires_extended_thinking": Noul(
        instructions="이 요청을 해결할 때 확장 추론이 유용한가요?"
    ),
}
```

### 4.2 동적 사고 예산 계산 및 라우팅 코드

이 예제에서는 `Score`의 실수 구간과 `Noul` 값을 함께 사용한다. 작업 유형은 관측용으로 반환하며, 예를 들어 창작이나 사실 확인이라고 해서 무조건 쉬운 요청으로 취급하지 않는다.

```python
async def calculate_dynamic_thinking_budget(user_prompt: str) -> dict:
    async with AsyncTypeSafeClient() as client:
        result = await client.system_one(
            state={"query": user_prompt},
            questions=BUDGET_ROUTING_RUBRIC,
        )

    depth = result.scores["reasoning_depth"].score
    thinking_prob = result.nouls["requires_extended_thinking"].noul
    task_type = result.choices["task_nature"].choice

    # 예시 정책: 숫자와 경계는 실제 평가에 맞춰 조정한다.
    if depth < 0.5 and thinking_prob < 0.5:
        budget = 0  # 이 예제에서만 확장 추론을 끄라는 뜻
    elif depth < 1.5:
        budget = 1024
    elif depth < 2.5:
        budget = int(4096 + (16384 - 4096) * thinking_prob)
    else:
        budget = int(16384 + (65536 - 16384) * thinking_prob)

    return {
        "thinking_budget": budget,
        "task_type": task_type,
        "depth_score": depth,
        "extended_thinking_score": thinking_prob,
    }
```

예를 들어 깊이 `2.1`과 `Noul` 값 `0.5`가 반환되면 중간 구간에서 **10,240**이라는 예산을 선택한다. 이는 계산을 보여주는 가상 입력일 뿐 해당 요청의 적정 예산이나 효과를 실측한 결과가 아니다. 실제 사용에서는 질문과 관련 문맥을 함께 전달하고, 반환값을 대상 모델의 설정으로 변환해야 한다.

예를 들어 Claude의 수동 확장 추론을 지원하는 모델에서는 활성화할 때 `thinking.type`을 `enabled`로, `budget_tokens`를 선택한 양으로 설정한다. 이 모드에서 예산은 최소 1,024이며 일반적으로 `max_tokens`보다 작아야 한다. `0`은 이 예제 내부의 **확장 추론 비활성화 선택**이지 `budget_tokens: 0`을 전송하라는 뜻이 아니다. 모델에 따라 수동 예산 대신 `adaptive`나 `effort`를 사용하거나 비활성화할 수 없으므로, 해당 모델의 최신 API 문서와 출력 한도를 확인해야 한다.[^7]

---

<a id="5-정량적-실측-비교-the-receipts"></a>

## 5. 제안한 라우팅은 어떻게 검증할까?

이 설계의 비용·속도·정확도 개선은 아직 확인되지 않았다.

검증하려면 실제 업무를 대표하는 요청과 정답 또는 평가 기준을 마련하고, 같은 모델·문맥·데이터에서 **고정 추론 설정**, **낮은 추론 설정**, **Jev 기반 동적 설정**을 비교한다. 수학, 코드 수정, 일반 질의처럼 유형별 결과도 나눠 보면 어느 요청에서 이득이나 손실이 나는지 알 수 있다.

- **품질**: 전체 성공률뿐 아니라 어려운 요청에서 예산을 적게 잡아 실패한 비율을 확인한다.
- **비용**: 생성 모델의 입력·출력·추론 토큰과 Jev 호출, 재시도 비용을 모두 포함한다. 요금과 과금 항목은 제공자별로 다르다.
- **지연**: Jev부터 최종 응답까지의 전체 지연을 측정한다. 평균뿐 아니라 느린 요청을 보는 p95(전체 요청 중 95%가 이 시간 이내에 완료되는 값)도 비교한다.

이 결과가 있어야 해당 워크로드에서 절감 효과가 있는지, 품질 손실이 허용 가능한지 판단할 수 있다.

---

## 6. 엔지니어링 한계와 트레이드오프

1. **사전 판정의 오버헤드**: Jev 호출이 추가 비용과 지연을 만든다. 반복 요청에는 앞단 캐시를 고려할 수 있지만, 오래되었거나 권한이 다른 답을 재사용하지 않도록 캐시 조건을 설계해야 한다.[^3]
2. **예산 과소평가**: 짧아 보이는 요청도 실제로 복잡할 수 있다. 답변 품질 검사나 출력 잘림을 확인해 더 높은 설정으로 제한적으로 재시도하는 정책을 고려한다. `stop_reason: max_tokens`는 전체 출력 한도에 도달했다는 신호이지 추론 예산만 소진했다는 증거는 아니다.[^7] 재시도 횟수와 총비용에도 상한을 둔다.
3. **모델별 설정 차이**: 예제의 숫자가 모든 모델에서 유효하지는 않다. 예산의 최소·최대 범위, 추론 비활성화 가능 여부, 최종 답변을 위한 출력 공간을 모델별로 확인한다.
4. **보안과 판정 오류**: 사전 판정에 보낼 문맥에 민감한 정보가 있는지 확인하고 서비스의 데이터 처리 정책을 적용한다. 판정 확률을 정답 보증으로 취급하지 말고 평가 데이터에서 보정과 오분류를 확인한다.

## References

[^1]: Center for AI Safety, Scale AI, HLE Contributors Consortium, [*A benchmark of expert-level academic questions to assess AI capabilities*](https://www.nature.com/articles/s41586-025-09962-4), *Nature* (2026).
[^2]: TypeSafe AI, [Python SDK 및 예제](https://github.com/typesafe-ai/typesafe-sdk-python), [Score 문서](https://docs.typesafe.ai/go/score).
[^3]: ingu627.github.io: *추론 라우팅과 요청 캐스케이딩: 2-Tier 게이트웨이와 시맨틱 캐싱* (2026). [/llm/inference-routing-cascading/](/llm/inference-routing-cascading/)
[^4]: ingu627.github.io: *Jev System One 결정 모델: 선택적 제어부터 API 프리미티브와 평가 한계까지* (2026). [/agent/jev-system-one-decision-model/](/agent/jev-system-one-decision-model/)
[^5]: OpenAI, [*Why we no longer evaluate SWE-bench Verified*](https://openai.com/index/why-we-no-longer-evaluate-swe-bench-verified/) (2026).
[^6]: Artificial Analysis, [*Humanity's Last Exam Benchmark*](https://artificialanalysis.ai/evaluations/humanitys-last-exam).
[^7]: Anthropic, [*Extended thinking*](https://platform.claude.com/docs/en/build-with-claude/extended-thinking) 및 [*Thinking*](https://platform.claude.com/docs/en/build-with-claude/thinking).
