---
layout: single
title: "Jev System One 결정 모델: 선택적 제어부터 API 프리미티브와 평가 한계까지"
excerpt: "Jev로 고객 문의를 분류하는 예제를 따라가며, API 사용법과 모델이 반환한 확률을 어디까지 믿을 수 있는지 살펴본다."
categories: [agent]
tags: [agent, jev, typesafe-ai, system-one, evaluation, llm-as-a-judge, agent-routing, api-contract, prompt-engineering, 정리]
toc: true
toc_sticky: true
sidebar_main: true
date: 2026-10-10
last_modified_at: 2026-12-09
redirect_from:
  - /agent/jev-primitives-deep-dive/
use_math: true
---

## 이 글을 30초에 파악하기

고객 문의를 담당 부서로 보내거나 에이전트의 응답이 근거에 맞는지 확인해야 한다고 해보자. 답변을 새로 작성할 필요 없이 정해진 선택지나 예·아니오만 판단하면 되는 단계가 있다. **Jev**는 이런 제한된 판단에 대해 결과와 확률을 반환하는 모델이다. 결과를 실제 행동으로 옮길지는 애플리케이션 코드가 정한다.

이 글에서는 문의 원문을 판단 대상인 `state`로 보내고, 담당 부서와 교환 요청 여부를 `questions`로 묻는다. 이어서 세 가지 질문 타입, 확률 해석, 사람의 검토가 필요한 경우를 살펴본다. 공식 API 문서와 평가 실험을 바탕으로 정리했으며, 실험 결과를 모든 업무의 성능으로 일반화하지 않는다[^1][^2][^3][^4].

## 1. System One: 생성 대신 제한된 판단

### 1.1 생성형 모델과의 역할 구분

생성형 LLM은 답변 작성이나 복잡한 추론에 유연하지만 텍스트를 순차적으로 생성한다. 분류에만 사용하더라도 프롬프트와 결과 처리에 시간과 비용이 든다. 구조화 출력 기능을 쓰면 정해진 형식으로 답을 받을 수 있지만, 결과 내용의 정확성은 별도로 검증해야 한다.

심리학자 대니얼 카너먼의 System 1과 System 2는 빠른 직관과 신중한 사고를 설명하는 비유다. TypeSafe의 **System One**은 이 비유에서 이름을 따온 모델 계열이다. Jev는 주어진 내용을 읽고 선택이나 점수 같은 타입화된 결과와 확률을 반환하며, 답변 문장이나 판단 근거를 생성하지 않는다[^5].

예를 들어 Jev가 `exchange`를 선택하면 호스트 코드가 그 결과를 보고 교환팀에 보낼지 정한다. 코드는 같은 입력값에 같은 규칙을 적용하도록 작성할 수 있지만, **그 분기가 결정론적이라는 사실은 모델의 판단이 정확하거나 매번 같다는 뜻이 아니다.** 생성형 모델을 호출하던 일부 단계를 이런 판정으로 바꾸는 접근을 `jevify`라고 부르기도 한다.

### 1.2 RLCD와 확률 보정

TypeSafe는 **RLCD(Reinforcement Learning for Calibrated Decisions)**를 결과와 예측 확률이 잘 맞도록 모델을 학습하는 방식으로 설명한다[^1]. 여기서 **보정**은 여러 판정을 모아 확률과 실제 빈도를 비교하는 것이다. 예를 들어 참일 확률이 0.8로 예측된 사례들의 약 80%가 실제로 참이라면 그 묶음은 잘 보정된 것이다.

그렇다고 0.8이 나온 개별 판정이 정답이라는 보장은 없다. 질문, 언어, 업무나 입력 데이터가 달라지면 보정 상태도 달라질 수 있다. 결과가 지정된 형식으로 반환되더라도 내용이 맞는지는 따로 확인해야 한다.

<a id="jev-api-contract"></a>

## 2. HTTP API: 상태와 질문을 분리하기

고객이 잘못 배송된 상품의 교환을 요청한다고 하자. 문의 원문은 매번 달라지지만 담당 부서를 고르는 기준은 재사용할 수 있다. `state`는 판단 대상인 문의이고, `questions`는 그 문의에 대해 물을 질문과 선택 기준이다.

### 2.1 요청과 응답의 기본 계약

`POST https://api.typesafe.ai/v1/systemone`은 Bearer API 키와 JSON 본문을 받는다[^6]. `state`는 문자열, JSON 객체 또는 배열이다. `questions`는 개발자가 붙인 질문 ID와 질문 내용을 연결한 객체다. 응답의 `answers`에도 같은 ID가 있으므로 질문과 답을 짝지을 수 있다.

```json
{
  "model": "jev-1.13.0",
  "state": "배송된 신발 사이즈가 잘못 왔습니다. 교환해주세요.",
  "questions": {
    "department": {
      "type": "choice",
      "instructions": "어느 부서에서 처리해야 하는가?",
      "criteria": {
        "exchange": "물품 하자, 교환, 환불 접수",
        "delivery": "배송 지연 또는 택배사 문의"
      }
    },
    "is_exchange": {
      "type": "noul",
      "instructions": "고객이 교환을 요청하는가?"
    }
  }
}
```

아래는 **응답 형식 설명을 위한 가상 값**이다. 실제 호출 결과가 아니다. 두 질문의 답은 각각 `department`와 `is_exchange` 아래에서 찾는다. 예제는 `usage`를 생략했으며 실제 응답에는 모델 ID와 `usage.input_tokens`, `usage.output_tokens`도 포함된다[^6].

```json
{
  "model": "jev-1.13.0",
  "answers": {
    "department": {
      "type": "choice",
      "choice": "exchange",
      "confidence": 0.4,
      "probabilities": {"exchange": 0.7, "delivery": 0.3}
    },
    "is_exchange": {"type": "noul", "noul": 0.8}
  }
}
```

여기서 `department`는 교환팀을 선택했고, `is_exchange`의 0.8은 교환 **요청이 있다는 질문**에 대한 참의 예측 확률이다. 이 값들이 실제로 얼마나 잘 맞는지는 업무 데이터로 검증해야 한다. 여러 질문을 한 요청에 넣으면 같은 `state`를 바탕으로 병렬 평가한다. 앞 질문의 답을 다음 질문에 전달하는 대화 방식은 아니다.

호스트 코드는 결과를 받아 검증된 임계값과 실행 조건을 확인한다. 조건을 충족하지 못하면 담당자에게 문의를 보여주거나 생성형 모델에 위임할 수 있다. 아래 그림은 이 흐름을 나타낸다.

![state와 questions를 Jev로 판정해 choice·score·noul 확률을 받고, 호스트가 임계값으로 실행·모델 위임·사람 검토를 나누는 흐름](/assets/images/agent/jev-system-one-decision-model.webp)

[그림 크게 보기](/assets/images/agent/jev-system-one-decision-model.webp)

*그림: 직접 작성한 SVG 도식(원본 `assets/images/agent/jev-system-one-decision-model.svg`)*

이 글은 세 텍스트 판정 프리미티브에 집중한다. 현재 공식 모델 문서에는 Jev 1.14의 이미지 위치 지정용 **Box**도 별도로 명시되어 있다[^12].

### 2.2 세 질문 타입의 요청과 결과

| 타입 | 무엇을 묻나 | `answers.<id>`의 주요 필드 |
|---|---|---|
| **Choice** | 정해진 선택지 중 하나: “어느 부서인가?” | 선택된 `choice`, 라벨별 `probabilities`, `confidence` |
| **Score** | 순서가 있는 단계: “긴급도가 어느 정도인가?” | 기대값 `score`, 단계별 `probabilities`, `confidence`, 단계 설명 `legend` |
| **Noul** | 예·아니오 질문: “교환을 요청했는가?” | 참일 확률 `noul`; 별도 `confidence`는 없음 |

**Choice**의 `criteria`는 라벨과 설명의 맵이다. 가장 높은 확률의 라벨이 선택되며 최대 255개까지 넣을 수 있다. 업무 분류에서는 각 라벨의 경계를 설명하고, 이름만으로 충분한 선택지는 설명을 `null`로 둘 수 있다[^7]. 어떤 선택지도 맞지 않을 수 있다면 `other`를 넣거나 적합한 선택지가 있는지 Noul로 따로 확인한다. 두 방법도 실제 데이터로 검증해야 한다.

**Score**의 `criteria`는 낮은 단계부터 나열한 2~10개 설명이다. 배열의 첫 단계는 0, 다음은 1로 번호가 붙는다[^8]. 예를 들어 0·1·2단계의 확률이 각각 0.00·0.12·0.88이면 `score`는 $0×0+1×0.12+2×0.88=1.88$이다. 점수는 최빈 단계인 정수 2가 아니라 각 단계 번호의 **확률 가중 평균**이다. HTTP의 단계 키는 문자열이며 Python SDK에서는 정수 키를 사용한다.

**Noul**은 Boolean을 직접 반환하지 않는다. `noul: 0.8`은 질문에 대한 참의 예측 확률이고, 코드가 이를 어떻게 사용할지 정한다[^9]. 예를 들어 참으로 처리할 범위, 거짓으로 처리할 범위, 그 사이의 사람 검토 범위를 둘 수 있다. `instructions`만 쓰거나 참과 거짓의 의미를 설명하는 선택적 `criteria`를 추가할 수 있다.

## 3. probability와 confidence는 다르다

위 가상 응답에서 교환팀의 `probabilities`는 0.7이고 `confidence`는 0.4다. 두 값은 같은 뜻이 아니다. `probabilities`는 각 후보에 대한 모델의 예측 확률이고, `confidence`는 그 분포를 정해진 방식으로 요약한 값이다[^10]. 어느 쪽도 개별 답의 정답을 보장하지 않는다.

### 3.1 Choice와 Score의 신뢰도

Choice에서는 가장 높은 확률을 선택지 개수에 맞춰 0~1 범위의 confidence로 변환한다. 두 후보의 확률이 0.7과 0.3이면 최고 확률은 0.7이지만 confidence는 0.4다. 확률이 0.5와 0.5로 같으면 confidence는 0이고, 한 후보에 모두 몰리면 1이다. 공식 문서의 계산식은 다음과 같다[^10].

$$\text{confidence} = \frac{p_{\max} - \frac{1}{n}}{1 - \frac{1}{n}}$$

여기서 $n$은 후보 수이고 $p_{\max}$는 가장 높은 확률이다. 같은 최고 확률이라도 후보 수가 다르면 confidence가 달라진다. 또 이 공식은 최고 확률만 사용하므로 2위 후보와의 차이는 직접 반영하지 않는다. 실제 행동의 위험을 따질 때는 **행동할 선택지의 확률**과 나머지 분포를 함께 살펴보자.

Score의 confidence는 가장 확률이 높은 단계에서 다른 단계들이 얼마나 떨어져 있는지도 반영한다. 확률이 멀리 떨어진 단계로 분산되면 더 낮아진다[^10]. 같은 `score`라도 하나의 단계에 집중된 경우와 양 끝에 나뉜 경우가 있을 수 있으므로 분포도 함께 봐야 한다.

### 3.2 Noul과 보정의 범위

Noul의 값은 참의 확률이지 별도의 confidence가 아니다. 0.8은 참 쪽, 0.1은 거짓 쪽으로 기운 판정이고, 0.5 근처는 두 가능성이 비슷하다. 별도의 confidence가 필요하면 $|2p-1|$을 계산할 수 있지만 이는 API 반환값이 아니라 0.5에서의 거리를 나타내는 변환값이다[^10]. 예를 들어 $p=0.1$의 변환값도 0.8이므로 참의 확률과 혼동하면 안 된다.

확률이나 confidence를 자동화 기준으로 쓰려면 해당 질문·언어·데이터에서 사람의 정답 라벨과 비교해야 한다. Noul과 예·아니오 Choice, 질문과 그 부정문은 표현이 비슷해도 같은 임계값을 자동으로 공유하지 않는다[^3].

## 4. Python SDK와 질문 설계

아래 예제는 하나의 고객 문의에 담당 부서, 긴급도, 불량 언급 여부를 함께 묻는다. 앞의 HTTP 예제를 Python SDK로 확장한 것이다.

### 4.1 세 프리미티브를 한 번에 호출

공식 Python SDK는 `pip install typesafe-sdk`로 설치하고 `TYPESAFE_API_KEY` 환경 변수를 사용한다[^13]. 모델 ID와 0.80 임계값은 예시다. 실제 운영 전에는 사용하는 모델 버전과 한국어 데이터에서 질문별 임계값을 검증해야 한다.

```python
from typesafe_sdk import TypeSafeClient, Choice, Score, Noul

with TypeSafeClient() as client:
    response = client.system_one(
        model="jev-1.13.0",
        state=(
            "주문 ID: #4092\n"
            "고객: 신발 밑창이 뜯어져서 왔습니다. "
            "48시간 이내에 출국하니 교환해주세요!"
        ),
        questions={
            "department": Choice(
                instructions="어느 부서에서 처리해야 하는가?",
                criteria={
                    "exchange": "물품 하자, 교환, 환불 관련 접수",
                    "delivery": "배송 지연, 택배사 문의",
                    "general": "일반 상품 문의",
                },
            ),
            "urgency": Score(
                instructions="문의의 긴급도를 평가하시오.",
                criteria=[
                    "긴급하지 않음 - 일반 일정",
                    "보통 - 통상적 처리 기한 내 대응",
                    "매우 긴급 - 48시간 이내 특정 마감일 존재",
                ],
            ),
            "defect_mentioned": Noul(
                instructions="고객이 제품의 파손 또는 불량을 언급했는가?",
            ),
        },
    )

    dept = response.choices["department"]
    urgency = response.scores["urgency"]
    defect = response.nouls["defect_mentioned"]
    print(f"부서: {dept.choice}, 신뢰도: {dept.confidence}")
    print(f"부서별 확률: {dept.probabilities}")
    print(f"긴급도 기대값: {urgency.score}, 신뢰도: {urgency.confidence}")
    print(f"불량 언급 확률: {defect.noul}")
    print(f"모델: {response.model}, 사용량: {response.usage}")

    # 예시 임계값: Choice의 confidence와 Noul의 확률은 따로 검증한다.
    if dept.confidence >= 0.80 and defect.noul >= 0.80:
        print(f"자동 라우팅 후보: {dept.choice}")
    else:
        print("담당자 검토 필요")
```

이 코드는 판정과 분기 결과를 **출력만 하는 예제**다. 실제로 문의를 배정하거나 검토 대기열에 넣지 않고, 주문 변경이나 환불도 하지 않는다. 운영 코드에서는 `else`에서 원문과 판정 결과를 담당자에게 전달하는 경로를 구현해야 한다. 낮은 불량 언급 확률은 배송 문의일 수도 있으므로, 모든 종류의 문의에 이 두 조건을 그대로 적용할지 별도 검토가 필요하다. 고객이 불량을 **언급했는지**만 판단할 뿐 실제 불량 여부를 확인하는 것도 아니다. Score 점수로 남은 시간을 역산해서도 안 된다[^11].

### 4.2 질문을 원자적으로 만들기

공식 모델 한계 문서와 프리미티브 문서는 다음 설계 원칙을 제시한다[^7][^8][^9][^11].

1. **한 질문에 한 판단**: “마감일이 명시되어 있는가?”처럼 좁게 묻는다. “최적의 대응 계획을 세워라”는 여러 단계의 추론과 생성을 요구한다.
2. **필요한 맥락 제공**: 선택지 경계를 판단하는 데 필요한 정보를 `state`와 질문에 명시한다. 빠진 사실을 모델이 알아서 찾아낼 수는 없다.
3. **Score의 각 단계 설명**: “우회 경로가 있는 기능 장애”처럼 각 단계를 독립적으로 설명한다. “이전 단계보다 심각함”은 비교 대상이 없어 모호하다.
4. **상태와 규칙 분리**: 바뀌는 데이터는 보통 `state`, 재사용할 판단 기준은 `instructions`와 `criteria`에 둔다. 필요한 정보는 넣되 관련 없는 긴 문맥은 걸러낸다.

정확한 날짜 비교, 계산과 횟수 집계는 코드에서 수행한다. 선택지 순서나 질문 표현이 결과에 영향을 줄 수 있으므로 경계 사례와 순서 변경도 시험한다[^11].

## 5. 선택적 제어와 평가: 실험이 보여준 범위

**선택적 제어**는 모든 판단을 자동 실행하는 대신, 실행할 수 있는 판단을 고르고 나머지는 다른 처리 경로로 넘기는 방식이다. 예를 들어 부서 선택은 Jev에 묻되, 결과가 불확실하거나 답변 작성이 필요하면 사람이나 생성형 모델에 넘긴다. 자동 실행의 기준은 실제 업무에서 검증해야 한다.

### 5.1 REFLEX의 강한 모델 호출 절감

**REFLEX** 연구는 제한된 선택을 Jev에 맡기고, 신뢰도가 낮거나 생성이 필요한 경우 강한 생성형 모델로 넘기는 구조를 조사했다[^2].

논문의 고정된 REFLEX-Sim 100개 과제에서 `jev-1.13.0`, 신뢰도 임계값 0.5인 REFLEX는 성공률 95%, 과제당 강한 모델 호출 1.12회를 기록했다. 강한 모델만 사용한 기준선은 성공률 **88%**, 호출 4.10회였다. 호출 수 기준 절감은 **72.7%**다[^2]. 이는 95%를 기준선과 동일하게 유지한 결과가 아니라 해당 실험에서 88%와 비교한 결과다.

별도의 BFCL 평가에서 논문은 도구 선택 정확도 98.4%와 도구 호출 필요성 판정 정확도 52.0%를 보고했다. 어느 도구를 고를지와 **지금 호출할 필요가 있는지**는 별개 문제다. 외부 다중 턴 평가에서는 저렴한 생성형 모델이 스스로 강한 모델에 넘기는 방식도 경쟁력이 있었다. 신뢰도가 높더라도 실행 권한이나 안전성이 보장되지는 않는다[^2].

### 5.2 평가 비용과 반복성은 정확도와 다르다

LangChain은 날씨 에이전트의 고정된 응답 5개를 각각 100회 평가했다. 이 제한된 실험에서 Jev의 평균 지연은 0.44초, 호출당 비용은 약 $0.00035였다[^4]. 사람의 라벨과 이진 판정을 비교했지만 서로 다른 사례는 다섯 개뿐이고 Jev 서비스 버전도 실험 메타데이터에 없었다. 같은 입력에서 결과가 덜 달라지는 **반복성**은 정확도와 다르다. 일관되게 틀릴 수도 있다.

2026년 11월 기준 TypeSafe 공시 가격은 입력 100만 토큰당 $0.042이며 출력 토큰은 과금하지 않는다[^12]. TypeSafe가 제시한 70~500ms는 벤더의 지연 수치다[^1]. 이 가격과 지연을 자신의 운영 결과로 받아들이지 말고 입력량, 네트워크와 워크로드를 반영해 다시 측정해야 한다.

평가자는 입력에 없는 사건을 확인할 수 없다. 예를 들어 “담당자에게 연결했다”는 답변만으로 실제 이관이 발생했다고 판정할 수 없다. 해당 도구 호출이나 업무 시스템의 상태를 함께 제공하고 사람의 라벨과 비교해야 한다[^3].

## 6. 도입 전 운영 기준

자동 분기의 임계값을 0.8로 적는 것은 쉽지만, 잘못 분기했을 때의 비용은 업무마다 다르다. 담당자가 정답을 붙인 데이터로 질문과 임계값을 조정하고, 조정에 쓰지 않은 **홀드아웃** 데이터로 정밀도·재현율과 보정을 확인한다. 예를 들어 교환 문의 분류에서 정밀도는 교환 문의라고 판단한 사례 중 실제 교환 문의의 비율이고, 재현율은 실제 교환 문의 중 모델이 찾아낸 비율이다.

검토 경로는 낮은 확률만 처리해서 끝나지 않는다. 모델이 높은 확률로 틀릴 수도 있으므로 자동 처리된 문의도 일부 표본 검토하고, 담당자가 잘못 배정된 문의를 고치거나 되돌릴 수 있어야 한다. 오류 사례는 질문과 기준을 개선할 때 사용하되, 바꾼 뒤에는 별도의 데이터로 다시 평가한다.

### 6.1 버전, 언어와 보안

- **모델 버전**: `jev-latest`는 새 버전을 가리킬 수 있다. 검증한 버전 ID를 고정하고 응답의 `model`을 기록하며, 업그레이드 전에 같은 데이터로 다시 평가한다[^12].
- **한국어와 CJK**: 영어 자료에서 얻은 정확도나 보정을 한국어에 그대로 적용하지 않는다. 한국어 경계 사례와 실제 도메인 데이터로 별도 검증한다. 확인한 모델 문서만으로 학습 언어 구성이나 한국어 성능을 단정할 수는 없다.
- **프롬프트 주입**: 적대적 입력은 판정을 유도할 수 있다. Jev 하나를 미검증 보안 관문으로 쓰지 않고 권한 검사, 정적 규칙과 별도의 방어 계층을 함께 설계한다[^11].
- **설명과 시뮬레이션**: Jev는 판정의 자연어 근거를 생성하지 않는다. 수학·시간 계산과 심층 추론, 최종 답변 작성은 코드 또는 적합한 생성형 모델에 맡긴다.

### 6.2 언제 쓸 것인가

| 상황 | 접근 | 판단 기준 |
|---|---|---|
| 제한된 선택지의 상태 라우팅 | Jev 후보 + 검토 경로 | 실측한 정확도·보정·오류 비용 |
| 대량 트레이스의 의미 평가 | 원자적 Jev 질문 + 사람 라벨 검증 | 입력 증거의 충분성, 정확도와 반복성 |
| 권한 확인과 보안 차단 | 결정론적 권한 검사 + 다층 방어 | 확률이나 스키마만으로 실행을 허용하지 않음 |
| 자유 형식 작성·다단계 추론 | 생성형 모델 또는 코드 | 설명과 생성 또는 정확한 계산이 필요한지 |

Jev는 모든 생성 모델을 대체하기보다 제한된 판단을 분리하는 도구다. 선택지가 명확하고 반복 호출이 많은지, 분기 오류를 어떻게 감지할지, 더 단순한 생성형 모델 캐스케이드와 비교해 이점이 있는지를 함께 판단해야 한다.

## References

[^1]: TypeSafe AI. (2026). *Introducing System One Models and Jev*. [typesafe.ai/blog/introducing-system-one-models-and-jev](https://typesafe.ai/blog/introducing-system-one-models-and-jev)
[^2]: Wu, T. & Lim, W. Y. B. (2026). *REFLEX with Jev for Efficient Selective Control in LLM Agents*. [arXiv:2609.26532](https://arxiv.org/html/2609.26532)
[^3]: HoneyHive. (2026). *How to Use TypeSafe AI's Jev as an LLM Judge*. [honeyhive.ai/blog/how-to-use-typesafe-ais-jev-as-an-llm-judge](https://www.honeyhive.ai/blog/how-to-use-typesafe-ais-jev-as-an-llm-judge)
[^4]: LangChain Blog. (2026). *Jev Agent Evals in LangSmith*. [langchain.com/blog/jev-agent-evals-langsmith](https://www.langchain.com/blog/jev-agent-evals-langsmith)
[^5]: TypeSafe AI Docs. *System One*. [docs.typesafe.ai/concepts/system-one](https://docs.typesafe.ai/concepts/system-one)
[^6]: TypeSafe AI Docs. *API Reference: POST /v1/systemone*. [docs.typesafe.ai/api](https://docs.typesafe.ai/api)
[^7]: TypeSafe AI Docs. *Choice*. [docs.typesafe.ai/primitives/choice](https://docs.typesafe.ai/primitives/choice)
[^8]: TypeSafe AI Docs. *Score*. [docs.typesafe.ai/primitives/score](https://docs.typesafe.ai/primitives/score)
[^9]: TypeSafe AI Docs. *Noul*. [docs.typesafe.ai/primitives/noul](https://docs.typesafe.ai/primitives/noul)
[^10]: TypeSafe AI Docs. *Confidence*. [docs.typesafe.ai/confidence](https://docs.typesafe.ai/confidence)
[^11]: TypeSafe AI Docs. *Model Jaggedness & Question Design*. [docs.typesafe.ai/model-jaggedness/jev-1.13](https://docs.typesafe.ai/model-jaggedness/jev-1.13)
[^12]: TypeSafe AI Docs. *Models*. [docs.typesafe.ai/models](https://docs.typesafe.ai/models)
[^13]: TypeSafe AI Docs. *Python SDK*. [docs.typesafe.ai/sdk/python](https://docs.typesafe.ai/sdk/python)
