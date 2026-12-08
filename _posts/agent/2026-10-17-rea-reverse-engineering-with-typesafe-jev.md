---
layout: single
title: "바이너리에서 런타임까지: REA와 TypeSafe Jev로 역공학 증거 살펴보기"
excerpt: "REA가 수집한 역공학 증거를 Jev로 분류하는 가상의 통합 설계를 살펴보고, 모델의 판정과 사람이 확인해야 할 사실을 구분한다."
categories: [agent]
tags: [agent, rea, reverse-engineering, mcp, typesafe-ai, jev, system-one, rubric, 정리, 설명]
toc: true
toc_sticky: true
sidebar_main: true
date: 2026-10-17
last_modified_at: 2026-12-09
use_math: true
---

## 이 글을 30초에 파악하기

소스코드가 없는 프로그램을 분석할 때는 먼저 **어떤 코드가 관련 있는지** 찾아야 한다. REA는 디컴파일 결과와 호출 관계 같은 증거를 모으고, Jev는 그 일부를 주어진 기준에 따라 분류하는 데 쓸 수 있다. 다만 분류 결과가 곧 사실은 아니다. 사람이 원본 증거와 빠진 맥락을 다시 확인해야 한다.

예를 들어 요청 서명 기능을 찾는다고 하자. REA가 어떤 함수에서 `BCryptGenerateSymmetricKey` 호출을 발견하면 이는 **암호화 API 호출의 증거**다. Jev는 이 함수를 암호화 관련 후보로 분류할 수 있다. 하지만 대칭키 생성이 곧 요청 서명을 뜻하지는 않는다. 실제로 무엇을 서명하는지는 호출자, 데이터 흐름, 필요하다면 안전하게 관찰한 실행 결과까지 확인해야 한다.

REA와 Jev는 각각 존재하는 도구지만, **둘을 연결하는 것은 이 글에서 제안하는 가상의 설계**다. 공식 통합 기능이나 검증된 실무 배포 사례를 설명하는 글은 아니다. 먼저 분석할 권한을 확인하고, 기업 내부 코드나 민감한 정보가 외부 모델로 전송되는지도 살펴봐야 한다.

<a id="이런-분께--소스가-없는-앱이나-바이너리를-ai-에이전트로-분석해-보려다-토큰-비용과-환각에-부딪힌-분께-맞습니다-처음-읽을-때는-2장에서-병목을-확인한-뒤-3장의-루브릭-설계와-5장의-실측-수치를-이어서-보면-흐름이-잡힙니다"></a>

---

역공학은 프로그램이 어떻게 동작하는지 기존 바이너리나 실행 결과에서 단서를 찾아 이해하는 작업이다. 예를 들어 문서가 부족한 레거시 프로그램의 통신 방식을 파악하거나 Electron 앱의 기능이 어디에서 처리되는지 추적할 수 있다. 분석 대상이 커지면 함수와 모듈도 많아져, 모든 결과를 한꺼번에 생성형 AI에 전달하기보다 먼저 후보를 좁히고 근거를 보존하는 편이 유용할 수 있다.

**REA(Reverse Engineer Anything)**[^1]는 역공학 도구를 MCP(Model Context Protocol: AI 도구가 외부 기능을 호출하는 표준 인터페이스)와 CLI로 이용할 수 있게 묶는다. **Jev**[^2][^3]는 입력과 질문을 받아 분류나 점수를 반환하는 TypeSafe의 판정 모델이다. 이 글에서는 REA의 관찰 결과를 Jev의 입력으로 넘기는 방법을 생각해 본다.

---

<a id="1-rea-아키텍처와-증거-원장evidenceledger의-본질"></a>

## 1. REA가 수집하는 증거

<a id="11-멀티-모달리티-역공학-엔진의-통합"></a>

### 1.1 여러 분석 도구를 한곳에서 사용하기

REA는 `morluto/rea`의 MCP 서버 겸 CLI다. 네이티브 바이너리, JavaScript·Electron 앱, 웹사이트, Android 앱 등 서로 다른 대상을 다룬다. 예를 들어 바이너리에서는 디컴파일(기계어를 읽기 쉬운 의사코드로 변환) 결과와 호출 관계를, Electron 앱에서는 모듈과 IPC 관계를 살펴볼 수 있다.

대상과 기능에 따라 필요한 도구가 다르다. 네이티브 심층 분석에는 Ghidra, Hopper, IDA 등 호환되는 분석 엔진이 필요하고, Android APK 분석에는 JADX와 JDK가 필요하다. 지원 범위와 운영체제별 조건은 [REA 지원 대상 문서](https://github.com/morluto/rea/blob/d41d1032d959733c731b61020f16a3f9f2f6dbd0/docs/reference/supported-targets.md)를 확인하자.

REA는 에이전트의 질문을 분석 도구에 전달하고 결과를 **Evidence**(증거 기록)로 남긴다. 증거를 읽은 에이전트는 추가 질문을 하거나 설명과 구현·테스트를 만들 수 있다. 다음 그림은 이 조사 흐름을 보여준다.

![REA 조사 흐름: 질문, CLI와 MCP 검사·추적, 증거 읽기, 학습 활용과 후속 질문의 순환](/assets/images/agent/official-rea-reverse-engineering-with-typesafe-jev.webp)

[그림 크게 보기](/assets/images/agent/official-rea-reverse-engineering-with-typesafe-jev.webp)

*출처: morluto, [REA investigation flow](https://github.com/morluto/rea/blob/d41d1032d959733c731b61020f16a3f9f2f6dbd0/website/public/assets/figures/rea-investigation-flow.svg) · [MIT](https://github.com/morluto/rea/blob/d41d1032d959733c731b61020f16a3f9f2f6dbd0/LICENSE) · WebP 변환*

<a id="12-정규화된-evidence-레코드와-불확실성unknowns의-명시"></a>

### 1.2 증거와 관찰하지 못한 범위

REA에서는 증거가 없다는 것과 관찰하지 못했다는 것을 구분해야 한다. 예를 들어 분석 엔진이 호출자 목록을 제공하지 못했다면, 빈 목록만 보고 호출자가 없다고 결론 내릴 수 없다.[^4]

증거를 반환하는 MCP 도구는 정규화된 결과를 `structuredContent.normalized_result`에, 해당 기록의 식별자를 `structuredContent.evidence_id`에 담는다. 결과에 따라 `limitations`나 `residual_unknowns`에 관찰 범위와 남은 의문도 기록한다. 함수의 전체 분석 결과에서는 `facet_availability`로 의사코드나 호출 관계 등 각 항목의 관찰 가능 여부를 표시할 수 있다.

`analyze_function`은 기본적으로 전체 함수 분석 결과 대신 요약을 반환하며, 그 요약의 `parent_evidence_id`로 보관된 전체 결과를 가리킨다. 자세한 내용은 `inspect_analysis_view`로 살펴보거나 필요할 때 전체 결과를 요청한다. **도구 버전과 제공자에 따라 결과와 사용 가능한 항목이 다르므로** 실제 호출 시 해당 도구의 계약을 확인해야 한다.[^4] 증거 기록이 있다고 해서 해석까지 자동으로 검증되는 것은 아니다.

---

<a id="2-생성형-에이전트의-역공학-병목과-jev화jevify-필요성"></a>

## 2. 후보를 먼저 분류하는 이유

<a id="21-디컴파일-코드-폭증과-컨텍스트-오염-the-autoregressive-trap"></a>

### 2.1 모든 코드를 한꺼번에 분석하면

Electron 앱의 번들이나 네이티브 바이너리를 분석하면 많은 모듈과 함수가 나올 수 있다. 디컴파일 결과를 모두 생성형 모델에 반복해서 보내면 입력량과 비용이 늘고, 모델이 중요한 맥락을 놓치거나 없는 내용을 추측할 위험도 있다. 실제 비용과 시간은 대상의 크기, 모델, 호출 방식, 요금에 따라 달라진다.

<a id="22-시스템-1jev과-시스템-2frontier-llm의-역할-분리"></a>

### 2.2 후보 분류와 깊은 분석 나누기

모든 함수에 긴 설명이나 코드 생성을 요청하기 전에, 좁은 질문으로 후보를 분류하는 방법을 생각해 볼 수 있다. 예를 들어 "이 코드 조각에 암호화 API 호출이 보이는가?"라는 질문으로 후보를 찾고, 이후 필요한 함수만 깊게 조사하는 식이다.

Jev는 `state`(판정할 입력)와 `questions`(질문)를 받아 구조화된 답을 반환한다. 텍스트를 생성해 설명하는 대신 Choice는 선택지와 확률, Score는 점수와 분포, Noul은 참일 확률을 제공한다.[^2] 여기서 '시스템 1'은 빠른 판정에 초점을 둔 TypeSafe의 용어이며, 추가 추론이나 구현이 필요하면 사람이나 생성형 모델 같은 다른 단계가 필요하다.

단, 후보를 잘못 제외하면 중요한 함수를 놓칠 수 있다. 따라서 Jev는 **우선순위를 정하는 보조 수단**으로 사용하고, 증거가 부족하거나 분류가 애매한 항목도 별도로 검토해야 한다. 병렬 호출도 가능하지만 속도나 절감률은 실제 환경에서 따로 측정해야 한다.

---

<a id="3-typesafe-jev-루브릭-설계-5대-원칙-준수"></a>

## 3. Jev에 질문하기 위한 기준 만들기

루브릭은 모델에 줄 질문과 선택 기준이다. 아래는 REA 증거를 분류하기 위한 **예시 설계**로, REA나 TypeSafe에서 제공하는 공식 역공학 루브릭은 아니다.

<a id="31-5대-질문-설계-원칙-적용"></a>

### 3.1 질문을 작고 구체적으로 만들기

1. 한 질문에는 한 가지 판단을 담는다. 복잡한 알고리즘을 복원하라고 요구하지 않는다.
2. "중요한가?"보다 코드 조각에서 관찰할 수 있는 역할을 구체적으로 묻는다.
3. 분석 결과는 `state`에, 판정 기준은 `questions`에 넣는다.
4. Score 단계는 막연한 좋고 나쁨이 아니라 입력에서 확인할 수 있는 상태로 설명한다.
5. 선택지에 맞지 않거나 정보가 부족한 경우도 남긴다. 한 함수에 여러 역할이 섞일 수 있음을 고려한다.

다음 예시에서 `crypto`는 암호화 관련 후보일 뿐 서명 기능의 증거가 아니다. 안티 분석 징후가 낮게 나와도 안전하다는 뜻은 아니다. 어떤 판단이든 제공된 코드 조각의 범위를 벗어나 확정할 수 없다.

<a id="32-http-api-페이로드-json-계약"></a>

### 3.2 HTTP 요청 예시

다음은 TypeSafe의 `POST https://api.typesafe.ai/v1/systemone` 요청 형식을 따른 **가상 입력**이다. 실제 호출에는 API 키를 Bearer 인증으로 전달해야 한다. Score의 `criteria`는 낮은 단계부터 순서대로 적는 배열이다.[^2]

```json
{
  "model": "jev-latest",
  "state": "Function: sub_14002a910\nDisassembly snippet:\n  call BCryptOpenAlgorithmProvider\n  call BCryptGenerateSymmetricKey",
  "questions": {
    "subsystem": {
      "type": "choice",
      "instructions": "이 코드 조각에서 가장 직접적으로 보이는 역할은 무엇인가?",
      "criteria": {
        "crypto": "암호화 API 또는 키 관련 처리",
        "network": "네트워크 연결 또는 요청 전송",
        "storage": "파일 또는 데이터베이스 접근",
        "other_or_unclear": "다른 역할이거나 조각만으로 알 수 없음"
      }
    },
    "evidence_fidelity": {
      "type": "score",
      "instructions": "제공된 코드 조각에서 역할을 파악할 단서가 어느 정도 보이는가?",
      "criteria": [
        "의미를 추정할 만한 호출이나 이름이 보이지 않음",
        "일부 호출이나 이름이 보이지만 역할을 판단하기 어려움",
        "역할과 직접 관련된 호출이나 이름이 보임"
      ]
    },
    "anti_analysis": {
      "type": "noul",
      "instructions": "제공된 조각에 안티 디버깅이나 무결성 검사 징후가 보인다."
    }
  }
}
```

Score는 각 단계의 확률을 반영한 위치라 소수일 수 있다. 이 점수는 입력 조각에 대한 모델 판단이지, REA의 실제 관찰 범위나 디컴파일 완전성을 보증하지 않는다. 그 정보는 원래 Evidence의 가용성과 한계에서 확인한다.

### 3.3 Python SDK 선언

[공식 Python SDK](https://docs.typesafe.ai/introduction/quickstart.md)는 `typesafe-sdk` 패키지의 `typesafe_sdk` 모듈을 사용한다. Python 3.10 이상, 패키지 설치, `TYPESAFE_API_KEY` 환경변수가 필요하다. 아래는 위와 같은 가상 조각에 질의하는 예시다. **실제 REA 결과를 가져오거나 연결하지 않는다.**

```python
from typesafe_sdk import Choice, Noul, Score, TypeSafeClient

state = (
    "Function: sub_14002a910\n"
    "Disassembly snippet:\n"
    "  call BCryptOpenAlgorithmProvider\n"
    "  call BCryptGenerateSymmetricKey"
)
questions = {
    "subsystem": Choice(
        instructions="이 코드 조각에서 가장 직접적으로 보이는 역할은 무엇인가?",
        criteria={
            "crypto": "암호화 API 또는 키 관련 처리",
            "network": "네트워크 연결 또는 요청 전송",
            "storage": "파일 또는 데이터베이스 접근",
            "other_or_unclear": "다른 역할이거나 조각만으로 알 수 없음",
        },
    ),
    "evidence_fidelity": Score(
        instructions="제공된 코드 조각에서 역할을 파악할 단서가 어느 정도 보이는가?",
        criteria=[
            "의미를 추정할 만한 호출이나 이름이 보이지 않음",
            "일부 호출이나 이름이 보이지만 역할을 판단하기 어려움",
            "역할과 직접 관련된 호출이나 이름이 보임",
        ],
    ),
    "anti_analysis": Noul(
        instructions="제공된 조각에 안티 디버깅이나 무결성 검사 징후가 보인다."
    ),
}

with TypeSafeClient(model="jev-latest") as client:
    response = client.system_one(state=state, questions=questions)

subsystem = response.choices["subsystem"]
print(subsystem.choice, subsystem.probabilities)
print(response.scores["evidence_fidelity"].score)
print(response.nouls["anti_analysis"].noul)
```

전송한 `state`는 외부 API에 전달된다. 실제 증거를 쓰기 전에는 코드, 경로, 토큰과 개인정보를 검토하고 조직 정책과 제공자의 데이터 처리 조건을 확인하자.

---

<a id="4-결정론적-호스트-제어와-라우팅-쿡북"></a>

## 4. 검토 우선순위를 정하는 예시

호스트 코드가 분기 규칙을 갖고, Jev에는 제한된 질문만 맡기는 설계다. **같은 판정값에 같은 규칙을 적용하는 분기**는 정해져 있지만, 입력 수집이나 모델 판정의 정확성까지 결정론적으로 보장되는 것은 아니다.[^5]

아래는 앞 절의 SDK 응답이 이미 준비되었다고 가정한 **개념 예시**다. REA에서 증거를 가져오는 실제 MCP 클라이언트, 호출 제한과 예외 처리는 포함하지 않는다. REA의 요약과 전체 증거를 연결하고 필요한 패싯을 조회하는 코드는 사용하는 도구 계약에 맞춰 별도로 작성해야 한다.

```python
def prioritize_for_review(evidence_id, response):
    subsystem = response.choices["subsystem"]
    crypto_probability = subsystem.probabilities.get("crypto", 0.0)

    # 예시 임계값: 검증된 정확도나 안전 기준이 아니다.
    if subsystem.choice == "crypto" and crypto_probability >= 0.80:
        priority = "first"
    else:
        priority = "later"  # 제외가 아니라 이후 검토 대상으로 보관

    return {
        "evidence_id": evidence_id,
        "priority": priority,
        "choice": subsystem.choice,
        "probabilities": subsystem.probabilities,
        "anti_analysis_probability": response.nouls["anti_analysis"].noul,
    }
```

사람은 우선순위가 높은 후보부터 원본 Evidence, 호출자와 데이터 흐름을 살펴보고, 낮은 후보에서도 놓친 사례가 없는지 확인한다. 필요하면 생성형 모델에 구현 초안을 요청할 수 있지만 원본과 동등한지 테스트해야 한다. **안티 분석 확률이 낮다는 이유로 대상 실행이나 후킹을 자동 승인해서는 안 된다.**

REA의 정적 분석은 파일을 읽지만 런타임 관찰은 대상을 실행하거나 상호작용할 수 있다. 특히 [프로세스 캡처](https://github.com/morluto/rea/blob/d41d1032d959733c731b61020f16a3f9f2f6dbd0/docs/guides/runtime/process-capture.md)는 현재 사용자 권한과 환경으로 실행되며 샌드박스가 아니다. 승인된 대상만 격리된 환경에서 다루고, 파일·네트워크 접근과 비밀정보 노출을 제한하자.

---

<a id="5-정량적-실측-비교-the-receipts"></a>
<a id="the-receipts"></a>
## 5. 시간과 비용을 비교하는 방법

<a id="51-22개-계약-모듈-jevify-실측-결과"></a>
<a id="jevify--"></a>
### 5.1 후보 분류의 품질 확인

분류를 도입하기 전에 분석 대상에서 사람이 확인한 정답 집합을 준비하자. 암호화 관련 후보를 얼마나 정확히 찾았는지뿐 아니라, 실제 관련 함수 중 얼마나 놓쳤는지도 살펴봐야 한다. 전자는 **정밀도**, 후자는 **재현율**로 점검할 수 있다. 함수별 정답과 근거, 분석하지 못한 영역을 함께 기록해야 수치를 해석할 수 있다.

<a id="52-전수-생성형-호출-vs-rea--jev-하이브리드-비교"></a>

### 5.2 전체 분석과 후보 선별 비교

동일한 대상과 목표로 전체 생성형 분석과 후보 선별 방식을 비교하되, REA 분석·Jev 호출·후속 생성·사람의 검토 시간을 모두 포함한다. 요청 수, 입력·출력 토큰, 실제 적용 요금, 오류와 재시도, 놓친 후보를 함께 기록하자. 선별이 빨라도 필요한 함수를 자주 놓치면 좋은 결과라고 할 수 없다.

실행 기록이나 정답 검증이 없는 절감률·지연 시간·오류율은 의사결정의 근거로 삼지 않아야 한다.

---

<a id="6-엔지니어링-한계와-트레이드오프-honest-tradeoffs"></a>

## 6. 도입 전 확인할 한계

<a id="61-비생성형-모델의-본질적-한계"></a>

### 6.1 Jev가 맡을 수 없는 작업

Jev는 질문에 대한 구조화된 판정에 쓰인다. C++ 어셈블리를 Python 코드로 재구성하는 작업이나 긴 추론을 필요로 하는 분석은 별도의 도구나 사람이 맡아야 한다. 생성형 모델이 구현 초안을 만들 수 있지만 그것만으로 정확성이 보장되지는 않는다.

복잡한 분기 조건을 체계적으로 검토하려면 Z3나 angr 같은 제약 해결·심볼릭 실행 도구가 도움이 될 수 있다. 도구마다 지원 범위와 한계가 있으므로 결과는 별도로 검증해야 한다.

<a id="62-타입-안정성과-판정-무오류성의-분리"></a>

### 6.2 정해진 형식은 정답을 보장하지 않는다

**타입이 맞는 응답도 틀릴 수 있다.** 예를 들어 Jev가 `crypto`에 높은 확률을 주더라도, 해당 함수가 요청 서명에 쓰인다는 뜻은 아니다. 확률은 모델의 판단이지 정답 보증이 아니며, Choice의 `confidence`는 확률 분포에서 계산되는 별도 값이다.

예시의 `0.80`은 운영 기준이 아니다. 대상별로 사람이 검토한 별도의 평가 데이터에서 정밀도와 재현율을 측정하고, 놓친 후보와 불확실한 답을 검토할 절차를 마련해야 한다.

<a id="63-정적-증거와-동적-런타임의-불일치"></a>

### 6.3 정적 분석과 실행 관찰은 서로 다르다

정적 분석은 파일에서 관찰한 내용이고, 런타임 관찰은 특정 조건에서 실제 실행하며 본 내용이다. 둘은 서로를 보완하지만 어느 한쪽이 모든 실행을 대변하지는 않는다. 패킹이나 난독화로 정적 결과가 불완전하다면, 권한과 격리 환경을 확보한 뒤 필요한 범위에서 동작을 관찰하고 조건과 한계를 기록하자.

---

## 7. 정리하며

역공학 결과를 더 신뢰할 수 있게 하려면 증거 수집, 후보 선별, 검증의 역할을 나누는 것이 중요하다.

- **REA**는 분석 도구를 연결하고 관찰 결과와 한계를 Evidence로 남긴다.
- **Jev**는 제공된 조각에 대한 분류와 확률을 반환할 수 있지만, 통합은 별도로 구현해야 한다.
- **사람**은 원본 증거와 누락된 맥락을 확인하고, 실행 관찰이나 재구성이 필요할 때 권한과 안전을 검토한다.

호스트 코드가 판정 결과를 어떻게 사용할지 정할 수는 있어도, 모델의 판단이나 재구성 결과의 정확성을 대신 보증하지는 않는다.

---

## References

[^1]: morluto/rea GitHub Repository: *REA — Reverse Engineer Anything with agents, from app behavior down to native binaries* (2026). [https://github.com/morluto/rea](https://github.com/morluto/rea)
[^2]: TypeSafe AI, [Quick start](https://docs.typesafe.ai/introduction/quickstart.md), [Score](https://docs.typesafe.ai/primitives/score.md), [Confidence](https://docs.typesafe.ai/confidence.md).
[^3]: ingu627.github.io: *Jev System One 결정 모델: 선택적 제어부터 API 프리미티브와 평가 한계까지*. [/agent/jev-system-one-decision-model/](/agent/jev-system-one-decision-model/)
[^4]: REA, [MCP runtime contracts](https://github.com/morluto/rea/blob/d41d1032d959733c731b61020f16a3f9f2f6dbd0/docs/reference/mcp-contracts.md).
[^5]: TypeSafe AI, [How to build with System One](https://docs.typesafe.ai/concepts/how-to-build-with-system-one.md).