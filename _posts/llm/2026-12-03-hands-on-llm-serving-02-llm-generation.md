---
layout: single
title: "LLM 서빙과 최적화 2장 - 토큰 생성부터 KV 캐시와 배치까지"
excerpt: "디코더 트랜스포머의 토큰 생성 과정을 따라가며 prefill과 decode, KV 캐시, 스트리밍과 배치의 운영상 의미를 살펴본다."
categories: [llm]
tags: [llm, transformer, inference, kv-cache, batching, 서빙]
toc: true
toc_sticky: true
sidebar_main: true
date: 2026-12-03 00:00:02 +0900
last_modified_at: 2026-12-03
---

사용자가 질문을 보낸 뒤 첫 글자가 나오기까지는 왜 기다려야 할까? 답이 시작된 후에도 왜 한 번에 완성되지 않을까? 이 글은 책의 2장을 바탕으로 모델 내부의 생성 과정과 서빙 기법을 연결해 정리한다.[^book]

## 이 글을 30초에 파악하기

**한 줄로:** LLM은 입력을 토큰으로 바꾸고 다음 토큰을 반복 예측하며, 서빙 시스템은 이 반복의 계산과 메모리 사용을 관리한다.

읽고 나면 attention이 문맥을 반영하는 방법, prefill과 decode가 다른 이유, KV 캐시·스트리밍·배치의 역할을 설명할 수 있다. 모델 추론을 처음 운영하거나 지연의 원인을 구분하려는 독자는 토큰 생성부터 차례로 읽으면 된다.

| 용어 | 의미 |
|---|---|
| 토큰 | 토크나이저가 텍스트를 나눈 모델 입력 단위 |
| 자기회귀 생성 | 이전 문맥과 생성 결과를 바탕으로 다음 토큰을 반복 예측하는 방식 |
| Prefill | 입력 프롬프트를 처리하고 초기 상태를 만드는 단계 |
| Decode | 생성된 토큰을 이용해 후속 토큰을 반복 생성하는 단계 |
| KV 캐시 | 이전 위치의 attention 키와 값을 보관해 재계산을 줄이는 상태 |
| 배치 | 여러 요청의 모델 연산을 함께 수행하는 방식 |

## 트랜스포머는 어떻게 다음 토큰을 만드는가

### 언어 모델의 흐름과 이 글의 범위

언어 모델은 단어 표현과 순환 신경망을 거쳐 attention을 중심으로 한 트랜스포머로 발전했다. 순환 신경망은 시간 순서대로 상태를 갱신하지만, 트랜스포머는 attention과 위치 정보를 이용해 입력 위치 사이의 관계를 계산한다. 입력을 병렬로 처리하기 유리해도, 자기회귀 출력은 이전 출력에 의존하므로 생성 단계 전체가 한 번에 병렬화되는 것은 아니다.

![언어 모델의 발전 과정을 나타낸 연대표](/assets/images/llm/hands-on-llm-serving-fig-2-1.webp)

*출처: Chi Wang, Peiheng Hu, Hands-On LLM Serving and Optimization, Figure 2-1, 인쇄 33쪽.*

그림은 임베딩, 순환 모델, 트랜스포머와 이후 언어 모델의 발전을 한 흐름으로 보여준다. 여기서는 책과 같이 다음 토큰 생성에 쓰이는 **디코더 전용 트랜스포머**에 초점을 둔다. 모든 언어 모델이 이 구조인 것은 아니다.

### 토큰화와 자기회귀 생성

프롬프트는 먼저 토크나이저를 거쳐 토큰 ID의 수열이 된다. 토큰은 반드시 단어 하나가 아니다. 언어와 토크나이저에 따라 단어의 일부나 구두점도 토큰이 된다. 따라서 글자 수가 같은 입력이라도 토큰 수와 처리 비용이 같다고 가정할 수 없다.

![생성한 토큰을 문맥에 추가하며 다음 토큰을 예측하는 자기회귀 과정](/assets/images/llm/hands-on-llm-serving-fig-2-2.webp)

*출처: Chi Wang, Peiheng Hu, Hands-On LLM Serving and Optimization, Figure 2-2, 인쇄 36쪽.*

그림처럼 첫 예측 결과를 기존 문맥에 추가한 뒤 다시 다음 결과를 예측한다. 이를 반복하다 종료 토큰이나 최대 생성 길이 같은 종료 조건에 도달하면 멈춘다. 그림의 단어 단위 표시는 설명을 위한 단순화이며 실제 토큰 경계는 모델마다 다르다.

### 임베딩, 디코더 블록, LM 헤드

토큰 ID는 임베딩 층에서 벡터로 바뀐다. 여러 디코더 블록은 각 위치의 표현에 앞선 문맥을 반영하고, 마지막 위치의 은닉 상태는 LM 헤드로 전달된다. LM 헤드는 어휘별 점수인 로짓을 만든다. 이 점수를 확률로 변환한 뒤 가장 높은 후보를 선택하거나 샘플링할 수 있다. 로짓 자체는 확률이 아니다.

![토크나이저와 임베딩, 디코더 블록, LM 헤드로 구성된 모델 구조](/assets/images/llm/hands-on-llm-serving-fig-2-3.webp)

*출처: Chi Wang, Peiheng Hu, Hands-On LLM Serving and Optimization, Figure 2-3, 인쇄 38쪽.*

그림의 세 부분을 구분하면 입력 길이, 모델 계산, 출력 선택을 따로 살펴볼 수 있다. 실제 배포 전에는 모델의 레이어 수, 은닉 차원, attention 헤드 수와 최대 문맥 길이를 확인해야 메모리와 배치 계획을 세울 수 있다.

## Attention은 이전 문맥을 어떻게 활용하는가

### 블록과 Q·K·V

디코더 블록의 주요 구성 요소는 self-attention과 피드포워드 신경망(FFN)이다. attention은 다른 위치의 정보를 섞고, FFN은 각 위치의 표현을 변환한다. 여러 블록을 거치면서 표현이 순차적으로 갱신된다.

![Self-attention과 피드포워드 계층으로 구성된 트랜스포머 디코더 블록](/assets/images/llm/hands-on-llm-serving-fig-2-4.webp)

*출처: Chi Wang, Peiheng Hu, Hands-On LLM Serving and Optimization, Figure 2-4, 인쇄 41쪽.*

이 구조에서 attention은 각 토큰의 표현으로 질의(Q), 키(K), 값(V)을 만든다. 현재 위치의 Q와 접근 가능한 위치들의 K를 비교하고, 점수를 스케일링한 뒤 softmax로 가중치를 구한다. 그 가중치로 V를 합치면 문맥이 반영된 표현이 된다. 디코더의 인과적 마스킹은 미래 위치를 참조하지 못하게 한다.

### 여러 attention 헤드

하나의 관계만 계산하는 대신 여러 헤드가 서로 다른 투영을 통해 attention을 계산할 수 있다. 각 결과를 합쳐 출력 투영에 전달한다. 서로 다른 헤드가 서로 다른 관계에 반응할 수 있지만 특정 헤드가 언제나 특정 의미만 담당한다고 단정할 수는 없다.

![여러 attention 헤드의 계산 결과를 결합하는 개념도](/assets/images/llm/hands-on-llm-serving-fig-2-5.webp)

*출처: Chi Wang, Peiheng Hu, Hands-On LLM Serving and Optimization, Figure 2-5, 인쇄 44쪽.*

그림은 같은 입력에서 여러 attention 계산이 병렬로 이뤄지는 개념을 보여준다. 모델의 실제 헤드 구성과 K·V 공유 방식은 아키텍처에 따라 달라진다.

![Qwen 모델의 한 레이어에서 capital 토큰과 다른 토큰 사이의 attention 시각화](/assets/images/llm/hands-on-llm-serving-fig-2-6.webp)

*출처: Chi Wang, Peiheng Hu, Hands-On LLM Serving and Optimization, Figure 2-6, 인쇄 45쪽.*

책의 시각화에서 선 색은 헤드를, 선의 두께는 attention 가중치를 나타낸다. 특정 레이어에서 `capital`과 다른 입력 토큰의 연결을 관찰할 수 있지만, 가중치 하나만으로 모델의 판단 이유 전체를 확정해서는 안 된다.

## 생성 루프와 KV 캐시

### 매번 전체 문맥을 다시 처리하면

프롬프트를 토큰화하고 모델에 넣으면 마지막 위치의 로짓을 얻는다. 다음 토큰을 선택해 입력 수열에 붙이고 다시 모델을 실행하는 것이 가장 단순한 생성 루프다. 종료 조건에 도달하면 토큰 ID를 텍스트로 되돌린다.

![모델 호출과 토큰 선택, 입력 수열 갱신을 반복하는 생성 흐름](/assets/images/llm/hands-on-llm-serving-fig-2-7.webp)

*출처: Chi Wang, Peiheng Hu, Hands-On LLM Serving and Optimization, Figure 2-7, 인쇄 48쪽.*

이 흐름은 이해하기 쉽지만, 이전 수열 전체를 매번 다시 넣는 구현은 이미 계산한 위치도 반복 처리한다. 책은 Qwen 2.5 예제로 이 비효율을 관찰한다. 수치는 해당 실험의 역사적 결과이며 다른 장비나 설정의 성능을 보장하지 않는다.

![캐시 없이 토큰을 생성한 예제의 토큰별 처리 시간 분포](/assets/images/llm/hands-on-llm-serving-fig-2-8.webp)

*출처: Chi Wang, Peiheng Hu, Hands-On LLM Serving and Optimization, Figure 2-8, 인쇄 50쪽.*

그림의 예제에서는 첫 토큰 이후 처리 시간이 대체로 증가한다. 수열이 길어질 때 전체 입력을 재처리하는 비용이 반복되는 상황을 보여주는 관찰이지, 모든 구현에서 같은 모양이 나온다는 뜻은 아니다.

![새 토큰마다 늘어난 전체 입력을 다시 처리하는 캐시 없는 생성](/assets/images/llm/hands-on-llm-serving-fig-2-9.webp)

*출처: Chi Wang, Peiheng Hu, Hands-On LLM Serving and Optimization, Figure 2-9, 인쇄 51쪽.*

그림에서는 이미 처리한 토큰들이 다음 호출에서도 다시 계산된다. 이전 위치의 결과를 기억하면 이 중복을 줄일 수 있다.

### 이전 키와 값을 기억하기

KV 캐시는 각 레이어에서 과거 토큰에 대해 계산한 키와 값을 보관한다. 최초 입력을 처리한 뒤에는 새 토큰을 모델에 넣고 저장된 K·V를 함께 사용한다. 새 위치의 K·V도 캐시에 추가한다. 과거 토큰의 K·V를 다시 만들지는 않지만, 새 질의가 과거 K·V를 읽는 attention 연산은 여전히 필요하다.

![이전 토큰의 키와 값을 보관하고 새 토큰만 추가 처리하는 KV 캐시](/assets/images/llm/hands-on-llm-serving-fig-2-10.webp)

*출처: Chi Wang, Peiheng Hu, Hands-On LLM Serving and Optimization, Figure 2-10, 인쇄 52쪽.*

그림에서 반복 처리 범위는 새 토큰으로 줄고, 과거 문맥은 캐시로 전달된다. 모델에 넘기는 새 토큰과 별도로 전체 결과 토큰을 보관해야 최종 응답을 구성할 수 있다.

![KV 캐시 적용 전후 토큰 생성 시간 비교 그래프](/assets/images/llm/hands-on-llm-serving-fig-2-11.webp)

*출처: Chi Wang, Peiheng Hu, Hands-On LLM Serving and Optimization, Figure 2-11, 인쇄 53쪽.*

책의 비교에서는 캐시를 사용한 쪽의 반복 생성 시간이 더 낮고 안정적이다. 그러나 캐시는 공짜가 아니다. 요청 수와 문맥 길이가 늘면 보관할 상태도 커져 GPU 메모리를 차지한다. 같은 메모리에서 동시에 수용할 수 있는 요청 수와 계산 절약 사이에 균형이 필요하다.

## Prefill과 decode는 서로 다른 병목을 만든다

### 첫 토큰과 후속 토큰

**Prefill**에서는 입력 프롬프트의 토큰을 처리해 각 레이어의 초기 KV 상태를 만든다. 마지막 위치의 출력에서 첫 응답 토큰을 선택한다. **Decode**에서는 그 토큰과 저장된 상태를 이용해 다음 토큰을 만들고 이 과정을 반복한다.

![프롬프트를 한꺼번에 처리하는 prefill과 후속 토큰을 반복 생성하는 decode](/assets/images/llm/hands-on-llm-serving-fig-2-12.webp)

*출처: Chi Wang, Peiheng Hu, Hands-On LLM Serving and Optimization, Figure 2-12, 인쇄 55쪽.*

그림의 첫 구간은 입력 전체에 대한 처리이고, 그다음 구간은 이미 생성한 토큰에 의존하는 반복이다. 구현에 따라 프롬프트 처리를 여러 조각으로 나눌 수 있어 실제 실행 단위가 반드시 그림의 한 덩어리와 같지는 않다.

![KV 캐시를 사용한 예제에서 첫 토큰과 후속 토큰 처리 시간을 비교한 그래프](/assets/images/llm/hands-on-llm-serving-fig-2-13.webp)

*출처: Chi Wang, Peiheng Hu, Hands-On LLM Serving and Optimization, Figure 2-13, 인쇄 56쪽.*

책의 예제에서 첫 막대는 프롬프트 처리 비용을 포함하고 나머지는 캐시를 이용한 후속 생성이다. 긴 입력은 첫 토큰 지연에, 긴 출력은 반복 decode의 누적 시간에 영향을 주기 쉽다. 다만 실제 지연에는 대기열, 토큰화, 네트워크와 스케줄링도 포함된다.

### 지표와 자원 계획

일반적인 attention의 prefill 계산량은 입력 길이에 민감하다. 반면 decode는 작은 단위의 반복 연산과 모델 가중치·KV 상태를 읽는 비용이 중요해지기 쉽다. 이는 워크로드와 배치 크기에 따른 경향이지 언제나 한 단계가 순수하게 연산 또는 메모리에만 묶인다는 법칙은 아니다.

긴 문서 요약에서는 입력 토큰 수와 첫 토큰까지의 시간을, 긴 답변 생성에서는 출력 토큰 수와 토큰 간 지연을 함께 관찰한다. GPU 메모리 부족 시에는 가중치뿐 아니라 동시 요청의 KV 캐시와 기타 실행 메모리도 살펴봐야 한다.

## 서빙 프레임워크, 스트리밍과 배치

### 모델 실행에서 서비스 운영으로

책은 Qwen 모델을 직접 호출하는 방식과 vLLM을 이용하는 방식을 나란히 소개한다. 직접 구현은 토큰 루프와 캐시의 동작을 이해하기 좋다. 서빙 프레임워크는 여러 요청의 스케줄링과 캐시 관리 등 운영에 필요한 기능을 다룬다. 다만 라이브러리의 설정과 API는 버전에 따라 달라지므로 책의 예제 인자를 현재 버전에 그대로 적용하기 전 해당 버전의 문서를 확인해야 한다.

책에는 프레임워크 간 시간 비교도 실려 있다. 모델·하드웨어·생성 길이·측정 경계가 충분히 같은지 확인할 수 없는 비교를 일반적인 속도 배수로 옮기지 않는다. 자체 환경에서 동일한 요청 분포와 종료 조건으로 처리량과 지연을 함께 측정하는 편이 낫다.

### 스트리밍: 완료 전부터 전달하기

모델이 내부적으로 토큰을 순차 생성하더라도 호출 결과를 끝까지 모아 반환하면 사용자는 전체 생성이 끝날 때까지 기다린다. 스트리밍은 생성 중 결과를 토큰 또는 더 큰 청크로 전달한다. 첫 결과를 일찍 볼 수 있지만, 그 자체가 모델의 총 생성 시간을 반드시 줄이는 것은 아니다.

클라이언트가 연결을 끊거나 요청을 취소하면 서버도 해당 생성 작업을 중단하고 관련 자원을 반환해야 한다. 청크가 증분 텍스트인지 누적 텍스트인지 인터페이스 계약을 확인하지 않으면 이미 표시한 내용이 중복될 수 있다. 중간에 오류가 발생할 때도 부분 응답과 완료 여부를 구분해야 한다.

### 배치: 여러 요청을 함께 실행하기

문서 요약 요청 여러 개가 도착할 때 하나가 끝난 다음에야 다른 하나를 시작하면 GPU를 충분히 활용하지 못할 수 있다. 배치는 여러 시퀀스의 연산을 함께 수행해 가중치 사용과 병렬 실행의 이점을 얻는다.

![여러 입력 시퀀스를 묶어 병렬로 출력 시퀀스를 생성하는 배치 추론](/assets/images/llm/hands-on-llm-serving-fig-2-14.webp)

*출처: Chi Wang, Peiheng Hu, Hands-On LLM Serving and Optimization, Figure 2-14, 인쇄 62쪽.*

그림은 서로 다른 입력이 한 번에 처리되는 개념을 보여준다. 실제 요청은 입력·출력 길이와 도착 시점이 다르다. 고정 배치는 긴 요청 때문에 다른 요청이 기다릴 수 있고, 연속 배치는 완료된 자리에 새 요청을 넣어 활용도를 높이려 한다.

배치 크기를 무조건 키우는 것도 정답이 아니다. 요청을 모으는 대기 시간과 늘어나는 KV 메모리는 개별 지연이나 수용량을 악화할 수 있다. 대화형 서비스는 첫 토큰과 토큰 간 지연을, 오프라인 대량 처리는 처리량과 완료 시간을 함께 고려해 배치 정책을 정한다.

## References

[^book]: Chi Wang, Peiheng Hu, *Hands-On LLM Serving and Optimization*, 2장, O’Reilly. [도서 원문](https://www.oreilly.com/library/view/hands-on-llm-serving/9798341621480/), [저자 예제 코드](https://github.com/orca3/llm-model-inference).

- 이전 글: [1장 - 모델 서빙의 기초](/llm/hands-on-llm-serving-01-model-serving-foundations/)
- 다음 글: [3장 - 서빙 시스템 설계](/llm/hands-on-llm-serving-03-serving-system-design/)
