---
layout: single
title: "KServe로 Kubernetes에 LLM 서빙하기: 모델 선언부터 GPU 워크로드와 추론 게이트웨이까지"
excerpt: "KServe와 vLLM의 역할, 두 모델 서비스 API와 요청 경로를 공식 그림으로 이해하고 Qwen3.8을 단일 GPU에 선언하는 예제를 살펴본다."
categories: [k8s]
tags: [kubernetes, k8s, kserve, llm, vllm, inference, gateway-api, gpu, serving, 정리, 설명]
toc: true
toc_sticky: true
sidebar_main: true
date: 2026-12-08
---

## 이 글을 30초에 파악하기

> **한 줄로** — vLLM이 모델을 실행하는 엔진이라면, KServe는 Kubernetes에서 모델 선언을 받아 실행 환경과 접근 경로를 관리하는 플랫폼이다.

**읽고 나면 알게 되는 것**

- 일반 모델 API인 `InferenceService`와 LLM 전용 `LLMInferenceService`가 어디에서 갈라지는지
- 모델 URI와 GPU 요구량을 적은 선언이 워크로드와 게이트웨이 경로로 연결되는 과정
- 최신 Qwen3.8 모델을 단일 GPU에 선언하는 예제와 실행 전 확인할 의존성, 비용, 보안 및 진단 방법

**용어 먼저 보기**

| 용어 | 한 줄 설명 | 이 글에서의 역할 |
|---|---|---|
| CRD | Kubernetes에 사용자 정의 리소스 종류를 추가하는 정의 | 모델 서비스 선언의 API |
| 컨트롤러 | 선언된 상태와 실제 리소스의 차이를 조정하는 프로그램 | 모델 선언을 워크로드와 경로로 변환 |
| vLLM | LLM 추론 서버와 실행 엔진 | GPU에서 모델을 불러 요청을 처리 |
| Gateway API | 게이트웨이와 HTTP 라우팅을 선언하는 Kubernetes API | 서비스의 진입점과 경로 |
| InferencePool | 추론 대상 파드 집합을 나타내는 게이트웨이 확장 리소스 | 선택 가능한 추론 엔드포인트 묶음 |
| EPP | Endpoint Picker. 요청을 처리할 엔드포인트를 선택하는 구성요소 | 게이트웨이의 선택 판단을 보조 |

**이런 분께** — Kubernetes에 직접 Deployment와 Service를 만들던 개발자나 플랫폼 운영자 중, 여러 모델의 배포와 라우팅을 선언적으로 관리하고 싶은 분. 먼저 1~3절에서 경계를 이해하고 4절의 전제조건을 읽은 뒤 예제를 검토하면 된다.

이 글은 **2026-12-08 기준 공식 문서와 KServe v0.21.0 릴리스 샘플을 읽고 작성한 학습용 정리**다. 예제는 실제 클러스터에 설치하거나 호출하지 않았다. 성공 응답, 성능, GPU 적합성 또는 보안을 실측한 결과가 아니다.

---

## 1. KServe와 vLLM은 서로 대체하는 제품이 아니다

vLLM을 컨테이너로 실행하면 모델을 메모리에 올리고 토큰 생성 요청을 받을 수 있다. 그 컨테이너를 몇 개 띄울지, 어떤 GPU를 할당할지, 외부 요청을 어느 복제본으로 보낼지는 별도의 배포 문제다. KServe는 이 Kubernetes 쪽 문제에 선언형 API와 컨트롤러를 제공한다.[^1][^2]

| 구분 | vLLM | KServe |
|---|---|---|
| 주된 역할 | 모델 로딩, 토큰 생성 및 추론 API 제공 | 모델 서비스의 선언, 워크로드 조정, 접근 경로 구성 |
| 실행 위치 | 추론 서버 컨테이너 | 컨트롤러와 생성되는 Kubernetes 리소스 |
| 관계 | KServe 없이도 직접 배포 가능 | 예제에서는 vLLM 기반 런타임을 워크로드로 사용 |

KServe를 설치했다고 모델이 자동으로 빨라지거나 모든 요청을 안전하게 처리한다는 뜻은 아니다. 엔진 버전과 모델, GPU, 트래픽, 라우터 설정은 여전히 검토해야 한다. 엔진의 캐시 구조와 vLLM·SGLang 비교는 [앞선 서빙 엔진 글](/llm/k8s/k8s-low-latency-llm-serving-vllm-sglang/)에서, InferencePool과 EPP의 표준·구현 경계는 [GAIE와 llm-d 라우팅 글](/k8s/gaie-1-6-llm-d-inference-routing/)에서 자세히 다뤘다.

예를 들어 팀이 새 모델을 서빙하고 싶다고 하자. vLLM은 **그 모델을 열고 답변을 생성하는 일**을 맡는다. KServe에는 **어떤 모델을 몇 개의 GPU 파드로 띄우고 어떻게 접근시킬지**를 선언한다. KServe가 모델 엔진 자체를 대체하는 것이 아니라, 엔진을 Kubernetes에서 운영하기 위한 주변 리소스를 조정하는 것이다.

## 2. 모델 서비스 API는 두 갈래다

| 항목 | `InferenceService` | `LLMInferenceService` |
|---|---|---|
| 주 목적 | 범용 모델 서빙. 전통적인 예측 모델뿐 아니라 기본 LLM 서빙도 가능 | LLM 워크로드의 선언과 전용 구성 |
| 사용 API 예 | `serving.kserve.io/v1beta1` | 이 글의 v0.21.0 샘플은 `serving.kserve.io/v1alpha2` |
| 실행 구성 | `ServingRuntime` 등과 모델을 연결 | `LLMInferenceServiceConfig` 등으로 워크로드와 라우터 구성을 조합 |
| 배포 선택 | Standard 또는 Knative 모드 | 아래 예제는 별도 LLM 컨트롤러와 Gateway 기반 경로 사용 |
| 특징 | 단순한 단일 노드 LLM에도 사용 가능 | 멀티 노드, 프리필·디코드 분리, 추론용 라우팅 같은 패턴을 위한 API |

`LLMInferenceService`가 `InferenceService`의 이름만 바꾼 것이 아니며, 어느 한쪽이 모든 상황에서 더 좋다는 뜻도 아니다. API 버전 문자열이 알파인 이 예제는 **변경 가능성이 있는 API**로 취급하고 업그레이드 때 CRD와 릴리스별 샘플을 함께 점검한다. `InferenceService`의 `v1beta1`도 이름만으로 GA라고 부르지 않는다.[^1][^3]

아래 공식 그림은 두 API에서 **공통 설정을 가져오는 방식**을 비교한다. 왼쪽은 여러 `InferenceService`가 같은 `ServingRuntime`을 참조한다. 오른쪽은 하나의 `LLMInferenceService`가 여러 `LLMInferenceServiceConfig` 조각을 `baseRefs`로 조합한다. 실제 서비스에서는 기본 설정과 직접 적은 설정도 함께 합성된다.

![InferenceService가 하나의 ServingRuntime을 공유하는 방식과 LLMInferenceService가 여러 설정 조각을 조합하는 방식을 비교한 KServe 공식 그림](/assets/images/k8s/official-kserve-service-config-comparison.webp)

[그림 크게 보기](/assets/images/k8s/official-kserve-service-config-comparison.webp)

*출처: KServe website contributors, [LLMInferenceService Configuration Guide](https://kserve.github.io/website/docs/model-serving/generative-inference/llmisvc/llmisvc-configuration#comparison-with-inferenceservice--servingruntime) · [고정된 원본 PNG](https://github.com/kserve/website/blob/39e6784ce619a1a0a4f02bdd9b4b5a52d88c649a/docs/model-serving/generative-inference/llmisvc/imgs/comparison_Isvc_llmisvc.png) · [Apache-2.0 라이선스 전문](/assets/licenses/apache-2.0.txt) · 원본 PNG를 무손실 WebP로 변환*

**Standard와 Knative는 주로 `InferenceService` 배포 모드를 설명할 때 구분한다.** Standard는 일반 Kubernetes 워크로드 중심이고, Knative 모드는 Knative Serving과 관련 네트워킹을 사용해 서버리스 기능을 제공한다. 스케일 투 제로와 콜드 스타트 특성도 실제 모드와 설정에 따라 달라진다. 아래 `LLMInferenceService` 예제는 Knative 예제가 아니므로 Standard/Knative 설명을 여기에 그대로 대입하지 않는다.[^4]

## 3. 선언에서 모델 엔드포인트까지

공식 구조도는 모델 선언, 워크로드, 라우터가 연결되는 범위를 보여준다. 모든 상자가 아래 단일 노드 예제에서 활성화된다는 의미는 아니다.

![KServe LLMInferenceService의 모델 구성과 워크로드, 게이트웨이 및 추론 라우팅 구성요소를 보여주는 공식 고수준 아키텍처](/assets/images/k8s/official-kserve-llminferenceservice-architecture.webp)

[그림 크게 보기](/assets/images/k8s/official-kserve-llminferenceservice-architecture.webp)

*출처: KServe website contributors, [LLMInferenceService High Level Architecture Overview](https://kserve.github.io/website/docs/model-serving/generative-inference/llmisvc/llmisvc-overview#high-level-architecture-overview) · [고정된 원본 PNG](https://github.com/kserve/website/blob/39e6784ce619a1a0a4f02bdd9b4b5a52d88c649a/docs/model-serving/generative-inference/llmisvc/imgs/highlevel_arch_overview.png) · [Apache-2.0 라이선스 전문](/assets/licenses/apache-2.0.txt) · 원본 PNG를 무손실 WebP로 변환*

흐름을 나누면 다음과 같다.[^1][^5][^6]

1. 사용자가 `LLMInferenceService`에 모델의 `uri`, API에서 쓸 `name`, 복제본 수와 자원 요구량을 적는다.
2. 컨트롤러는 배포 형태에 맞는 기본 `LLMInferenceServiceConfig`와 사용자 설정을 결합한다. 예를 들어 컨테이너 이름이 `main`인 자원 설정은 기본 vLLM 컨테이너 설정과 합쳐진다. 설치한 설정과 오버라이드에 따라 최종 결과가 달라진다.
3. 이 글처럼 `worker`와 `prefill`이 없는 단일 노드 구성에서는 Deployment와 모델 파드가 만들어진다. 모델을 가져오는 저장소 초기화 과정이 끝나고 서버가 준비되어야 요청을 받을 수 있다. `worker` 또는 `prefill`을 선택하는 구성은 다른 토폴로지와 추가 의존성을 가진다.
4. `router.route`와 `router.scheduler`를 사용하는 이 예제에서는 HTTPRoute, InferencePool과 EPP 구성이 만들어진다. Gateway API는 규격이므로 실제 트래픽을 전달하는 게이트웨이 구현도 필요하다.

**요청 선택과 데이터 전달은 다르다.** 클라이언트 요청을 받은 게이트웨이는 라우트에 따라 InferencePool의 EPP에 대상 엔드포인트 선택을 요청하고, 결과에 따라 게이트웨이가 모델 파드로 요청을 전달한다. EPP가 모든 생성 토큰이 흐르는 프록시라는 뜻은 아니다. 이 릴리스의 기본 스케줄러 설정은 `failureMode: FailOpen`을 명시한다. 실제 장애 시 동작은 게이트웨이와 적용된 설정을 함께 확인해야 한다.[^6][^7]

### 3.1 요청은 누가 고르고 누가 전달할까?

아래는 Gateway API Inference Extension의 공식 요청 흐름도다. 게이트웨이는 요청을 받을 **입구**이고, Endpoint selection은 적절한 모델 파드를 고르는 **판단**이다. 선택이 끝나면 실제 요청과 응답은 게이트웨이와 모델 서버 사이에서 오간다.

![게이트웨이가 InferencePool의 엔드포인트 선택을 거쳐 모델 서버 파드로 요청을 전달하는 공식 흐름도](/assets/images/k8s/official-gaie-1-6-llm-d-inference-routing.webp)

[그림 크게 보기](/assets/images/k8s/official-gaie-1-6-llm-d-inference-routing.webp)

*출처: The Kubernetes Authors, [Inference Gateway Request Flow](https://github.com/kubernetes-sigs/gateway-api-inference-extension/blob/f6274684049e1fdda587d8adfe6d7f07032c083e/site-src/images/request-flow.png) · [Apache-2.0 라이선스 전문](/assets/licenses/apache-2.0.txt) · 원본 PNG를 WebP로 변환*

그림의 본문 기반 라우팅, 부하 판단, LoRA 어댑터는 가능한 구성의 예다. 아래 실습에서 이 기능들이 모두 활성화되거나 특정 정책으로 동작한다고 가정하지 않는다. 예를 들어 파드가 두 개이고 적절한 정책과 지표가 설정돼 있다면 EPP가 둘 중 하나를 고를 수 있지만, **실습의 파드는 하나라 선택할 다른 복제본이 없다.**

### 3.2 모델 파드는 어떤 모양으로 실행될까?

LLMInferenceService는 모델 크기와 운영 방식에 따라 워크로드 형태가 달라진다. 아래 그림의 세 형태는 **서로 이어지는 순서가 아니라 대안**이다.

![단일 노드, 여러 노드에 걸친 모델 서빙, 프리필과 디코드 분리의 세 가지 KServe 워크로드 형태](/assets/images/k8s/official-kserve-workload-types.webp)

[그림 크게 보기](/assets/images/k8s/official-kserve-workload-types.webp)

*출처: KServe website contributors, [LLMInferenceService Configuration Guide: Workload Types](https://kserve.github.io/website/docs/model-serving/generative-inference/llmisvc/llmisvc-configuration#workload-types-overview) · [고정된 원본 PNG](https://github.com/kserve/website/blob/39e6784ce619a1a0a4f02bdd9b4b5a52d88c649a/docs/model-serving/generative-inference/llmisvc/imgs/workload_types.png) · [Apache-2.0 라이선스 전문](/assets/licenses/apache-2.0.txt) · 원본 PNG를 무손실 WebP로 변환*

- **Single-Node**: 한 모델 복제본을 한 노드의 파드에서 실행한다. 아래 예제처럼 GPU 한 장을 쓸 수도 있고, 다른 설정에서는 한 노드 안의 여러 GPU를 사용할 수도 있다.
- **Multi-Node**: 한 모델 실행을 여러 노드에 분산한다. 노드 간 통신과 `LeaderWorkerSet` 등 추가 구성이 필요하다.
- **Prefill/Decode 분리**: 입력 프롬프트를 처리하는 작업과 응답 토큰을 생성하는 작업을 별도 워크로드로 나눈다. 데이터 전달과 각각의 자원·확장 설정을 함께 설계해야 한다.

---

## 4. 재현 예제: Qwen3.8 27B FP8과 단일 GPU

### 4.1 이 예제의 계약과 전제

아래 매니페스트는 [v0.21.0 공식 단일 노드 GPU 샘플](https://github.com/kserve/kserve/blob/v0.21.0/docs/samples/llmisvc/single-node-gpu/llm-inference-service-qwen2-7b-gpu.yaml)의 구조를 바탕으로 **모델, 리비전, 복제본 수, 자원과 vLLM 인자**를 바꾼 학습 예제다. 공식 샘플을 그대로 복사한 것은 아니다. 복제본은 비용을 줄이기 위해 3개 대신 1개로 두고, 최대 모델 길이는 `4096`으로 제한한다. 샘플의 고정 HTTPS liveness 설정 대신 릴리스 기본 템플릿의 TLS 설정 연동 프로브를 사용한다.[^5][^8]

- **버전과 호환성**: KServe `v0.21.0`, `serving.kserve.io/v1alpha2`, 릴리스 기본 런타임 이미지 `ghcr.io/llm-d/llm-d-cuda:v0.9.0`을 사용한다. Qwen3.8은 Qwen3.5 계열 구조를 사용하며 vLLM의 [Qwen3.8 레시피](https://recipes.vllm.ai/Qwen/Qwen3.8-27B.md?hardware=h100&variant=fp8&features=text_only,reasoning)는 `transformers` 5.8.0 이상을 안내한다. **해당 이미지의 실제 패키지 버전과 이 모델의 조합은 클러스터에서 검증하지 않았다.** 배포 전 이미지의 vLLM·`transformers` 버전을 확인하고 필요하면 호환성을 검증한 이미지를 준비한다. 태그만으로 이미지 내용이 불변이라는 뜻도 아니다.[^19]
- **클러스터**: 실습 전용 Kubernetes 1.32 이상, 작동하는 `kubectl`, `curl`, `python3` 및 Helm, 클러스터 관리 권한. 현재 KServe 퀵스타트의 최소 버전 안내를 따른다.[^4] 기존 운영 클러스터에 설치 스크립트를 그대로 실행하지 않는다.
- **GPU**: 이 예제는 NVIDIA H100 80GB처럼 FP8을 지원하고 충분한 VRAM을 가진 GPU 1개를 전제로 한다. 호환 드라이버, NVIDIA Kubernetes device plugin과 GPU 컨테이너 런타임이 미리 필요하다. `nvidia.com/gpu: 1`은 한 장을 요청할 뿐 GPU 종류나 VRAM을 보장하지 않는다. 여러 종류가 섞인 클러스터라면 노드 레이블과 affinity 등으로 적절한 GPU를 선택한다. GPU 적합성은 실제 환경에서 검증해야 한다.[^9]
- **리소스와 비용**: 모델 파드 하나가 GPU 1개, CPU 요청 4코어·상한 8코어, 메모리 요청 32Gi·상한 64Gi를 요구한다. EPP, 게이트웨이와 모델 다운로드용 저장 공간은 별도다. 노드와 로드밸런서가 남아 있으면 서비스 삭제 후에도 비용이 발생할 수 있다.
- **모델과 저장 공간**: 공개 `Qwen/Qwen3.8-27B-FP8`은 27B 파라미터의 FP8 양자화 모델이다. 고정 리비전의 `safetensors` 파일 합계는 약 **28.75 GiB의 디스크 용량**이며 다운로드와 임시 파일에도 여유가 필요하다. 이는 GPU VRAM 실측치가 아니다. KV 캐시와 런타임 메모리 등은 별도다. 원 모델은 이미지·영상도 지원하지만 이 예제는 `--language-model-only`로 **텍스트 요청만** 다룬다.[^10][^19]
- **가중치 리비전**: KServe의 `hf://` URI는 `:revision`을 지원한다. 아래는 모델 커밋 [`c3a462cc3d38cf351f3b26cbd763469eeb74ef81`](https://huggingface.co/Qwen/Qwen3.8-27B-FP8/tree/c3a462cc3d38cf351f3b26cbd763469eeb74ef81)을 명시해 기본 브랜치 변경과 무관하게 같은 리비전을 사용한다. 이미지와 클러스터 의존성까지 불변으로 고정한 것은 아니다.[^17]
- 예제의 모델은 공개 모델이다. 다른 **gated/private 모델**은 라이선스 동의와 권한 있는 토큰이 별도로 필요하다. 토큰을 YAML이나 셸 히스토리에 넣지 말고, 모델 다운로드를 수행하는 컨테이너에도 적용되는 공식 스토리지 인증 방법과 Secret 접근 권한을 확인한다. 추론 요청 인증과 모델 다운로드 인증은 별개다.[^11]

### 4.2 플랫폼 관리자가 먼저 설치

이는 **모델 배포 명령과 분리된 클러스터 수준 설치**다. 공식 퀵스타트는 실험용이며, CRD, 컨트롤러, 인증서 관리자, Gateway API, GIE, 게이트웨이 구현과 LWS 등 공유 인프라를 설치하거나 사용하는 작업이다. 기존 설치와의 충돌, 클러스터 역할 권한, 외부 노출과 비용을 먼저 검토한다.[^4][^12]

아래는 **깨끗한 실습 클러스터**에 LLMInferenceService 구성만 설치하는 공식 릴리스 스크립트다. 내려받은 파일을 읽어 검토한 뒤 실행한다. 파이프로 인터넷 스크립트를 즉시 실행하지 않는다.

```bash
INSTALL_SCRIPT=$(mktemp)
curl -fsSL -o "$INSTALL_SCRIPT" \
  https://github.com/kserve/kserve/releases/download/v0.21.0/llmisvc-full-install-with-manifests.sh
less "$INSTALL_SCRIPT"
bash "$INSTALL_SCRIPT"
rm -f "$INSTALL_SCRIPT"
```

릴리스의 의존성 설정은 Gateway API `v1.5.1`, GIE `v1.5.0`, Envoy Gateway `v1.8.1`, LWS `v0.8.0`, llm-d router `v0.10.0` 등을 고정한다.[^12] 설치 스크립트는 기존 CRD 등이 있으면 건너뛸 수 있으므로, 공유 클러스터에서 이 숫자가 이미 설치된 버전과 일치한다고 가정하면 안 된다. 게이트웨이 공급자는 GIE CRD의 설치 순서에도 영향을 받는다. 버전을 따로 최신으로 섞기보다 릴리스의 설치 흐름과 호환성을 확인한다.[^13]

한편 현재 운영 설치 문서는 cert-manager **1.18.0 이상**을 최소 요건으로 적지만, v0.21.0의 의존성 파일과 실험용 스크립트에는 **1.17.0**이 명시되어 있다. 문서와 릴리스 설정이 다르므로 운영 설치 시 호환성을 따로 확인한다.[^12][^18]

이 예제의 기본 경로는 설치된 `kserve` 네임스페이스의 `kserve-ingress-gateway`와 Envoy Gateway 구현을 전제로 한다. 로드밸런서 주소가 없는 실습 환경은 아래처럼 **로컬 포트 포워딩**을 사용한다. Gateway가 준비되었는지, 생성된 HTTPRoute가 연결되었는지 확인하지 않은 상태에서 주소만 있으면 동작한다고 판단하지 않는다.

**릴리스 설치 시 주의: 레거시 InferencePool CRD 누락.** v0.21.0의 공식 샘플은 빠른 설치가 `inferencepools.inference.networking.x-k8s.io`를 빠뜨려 스케줄러 조정이 실패할 수 있다고 경고한다. v1 CRD와 서로 다른 API 그룹이므로 v1 존재만으로 충분하다고 가정하지 않는다. [보고된 이슈](https://github.com/kserve/kserve/issues/5750)와 [관련 PR](https://github.com/kserve/kserve/pull/5751)은 종료 상태일 뿐, 이 릴리스 설치본에 수정이 포함됐다는 증거가 아니다.[^16]

먼저 두 CRD를 각각 확인한다. 새 실습 클러스터에서 **레거시 CRD가 없을 때만**, 관리자가 아래 명령으로 v0.21.0이 함께 제공하는 매니페스트에서 해당 CRD 문서 하나만 추출해 생성할 수 있다. 이 조치는 클러스터 전체에 영향을 주며, 기존 CRD가 있다면 덮어쓰지 않고 스키마·호환성을 검토한다. 권한 부족이나 API 연결 오류를 CRD 부재로 판단하지 말고, 클러스터에 적용하기 전에 원본 매니페스트를 확인한다.

```bash
kubectl get crd inferencepools.inference.networking.k8s.io
kubectl get crd inferencepools.inference.networking.x-k8s.io

# 레거시 CRD가 없을 때만 실행. Python 3 표준 라이브러리를 사용한다.
python3 - <<'PY'
import re
import subprocess
import urllib.request

url = (
    "https://raw.githubusercontent.com/kserve/kserve/v0.21.0/"
    "config/llmisvc/gateway-inference-extension.yaml"
)
with urllib.request.urlopen(url, timeout=30) as response:
    manifest = response.read().decode("utf-8")

documents = re.split(r"(?m)^---[ \t]*\r?$", manifest)
matches = [
    document for document in documents
    if re.search(
        r"(?m)^  name: inferencepools[.]inference[.]networking[.]x-k8s[.]io[ \t]*\r?$",
        document,
    )
]
if len(matches) != 1:
    raise SystemExit(f"레거시 CRD가 정확히 1개가 아닙니다: {len(matches)}개")

subprocess.run(["kubectl", "create", "-f", "-"], input=matches[0], text=True, check=True)
subprocess.run(
    ["kubectl", "wait", "--for=condition=Established",
     "crd/inferencepools.inference.networking.x-k8s.io", "--timeout=60s"],
    check=True,
)
PY
```

이 경로는 설치 매니페스트에 포함된 스키마를 사용하는 우회 방법이지, 클러스터에서 검증한 해결 결과는 아니다. 빈 출력이나 API 발견 실패가 남으면 설치를 중단하고 컨트롤러 로그와 해당 릴리스의 이슈를 확인한다.

### 4.3 모델 운영자가 선언 적용

먼저 현재 컨텍스트가 실습 클러스터인지 확인하고, 다른 워크로드와 충돌하지 않는 새 네임스페이스를 만든다. 이미 동일한 네임스페이스가 존재하면 중단하고 이름을 바꾼다.

```bash
kubectl config current-context
kubectl create namespace kserve-llm-demo
```

다음 매니페스트를 적용한다. 아래 `main`의 이미지와 프로브 등은 KServe 기본 설정과 합성된다. `replicas: 1`은 고정 복제본이며 오토스케일러를 설치하거나 활성화하는 설정이 아니다.[^5][^8]

```bash
kubectl apply -n kserve-llm-demo -f - <<'EOF'
apiVersion: serving.kserve.io/v1alpha2
kind: LLMInferenceService
metadata:
  name: qwen38-27b-fp8-single
spec:
  model:
    uri: hf://Qwen/Qwen3.8-27B-FP8:c3a462cc3d38cf351f3b26cbd763469eeb74ef81
    name: Qwen/Qwen3.8-27B-FP8
  replicas: 1
  router:
    route: {}
    scheduler: {}
  template:
    containers:
      - name: main
        image: ghcr.io/llm-d/llm-d-cuda:v0.9.0
        env:
          - name: VLLM_ADDITIONAL_ARGS
            value: "--max-model-len 4096 --language-model-only --reasoning-parser qwen3"
        resources:
          requests:
            cpu: "4"
            memory: 32Gi
            nvidia.com/gpu: "1"
          limits:
            cpu: "8"
            memory: 64Gi
            nvidia.com/gpu: "1"
EOF
```

매니페스트에서 눈여겨볼 값은 네 곳이다.

| 설정 | 의미 | 이 예제의 선택 |
|---|---|---|
| `model.uri` | 가져올 가중치와 리비전 | Qwen3.8 FP8의 특정 커밋 |
| `model.name` | API 요청에 쓸 모델 이름 | `Qwen/Qwen3.8-27B-FP8` |
| `replicas` | 실행할 모델 복제본 수 | 1개; 자동 확장 아님 |
| `resources`와 `VLLM_ADDITIONAL_ARGS` | 파드 자원과 엔진 옵션 | GPU 1개, 4096 토큰, 텍스트 전용 |

`--reasoning-parser qwen3`는 생각 과정과 응답을 구분하기 위한 vLLM 옵션이다. 모델 자체의 기본 설정은 thinking 모드지만, 아래 연결 확인 요청에서는 답변을 바로 확인하도록 요청별로 이를 끈다. `4096`은 모델의 최대 능력이 아니라 **이 실습에서 정한 입력과 출력의 합산 길이 제한**이다.[^19]

기본 템플릿은 `/health`에 startup, readiness, liveness 프로브를 둔다. startup은 긴 초기화 중 성급한 재시작을 방지하고, readiness는 요청 수신 가능 여부, liveness는 재시작 필요 여부를 판단하는 데 쓰인다. 프로브의 HTTP/HTTPS는 릴리스 템플릿의 전역 TLS 설정에 맞춰진다. 모델 다운로드나 초기화 시간이 프로브 예산을 넘으면 실패할 수 있으므로 실제 파드의 생성된 설정과 이벤트를 확인해 조정한다.[^8]

### 4.4 정확한 요청 경로

준비 상태를 기다린다. 타임아웃은 성공 보장이 아니라 기다릴 상한이며 실패하면 다음 절에서 원인을 확인한다.

```bash
kubectl wait -n kserve-llm-demo \
  --for=condition=Ready llminferenceservice/qwen38-27b-fp8-single \
  --timeout=1800s
kubectl get gateway -n kserve kserve-ingress-gateway
kubectl get httproute -n kserve-llm-demo
```

이 릴리스의 기본 HTTPRoute는 아래 경로를 매칭한 뒤 모델 서버에 전달할 때 앞의 네임스페이스와 서비스 이름을 제거한다.[^6]

```text
클라이언트 → Gateway: /kserve-llm-demo/qwen38-27b-fp8-single/v1/chat/completions
           → HTTPRoute / InferencePool → EPP에 엔드포인트 선택 요청
           → Gateway가 선택된 모델 파드로 /v1/chat/completions 전달
```

로컬 실습에서는 Envoy가 생성한 서비스가 정확히 하나일 때만 첫 번째 터미널에서 포워딩한다. 결과가 없거나 여러 개라면 목록과 게이트웨이의 네임스페이스·레이블을 확인하고 적절한 서비스를 선택한다.[^14]

```bash
ENVOY_SVC=$(kubectl get svc -n envoy-gateway-system \
  -l gateway.envoyproxy.io/owning-gateway-name=kserve-ingress-gateway -o name)
if [ "$(printf '%s\n' "$ENVOY_SVC" | grep -c '^service/')" -eq 1 ]; then
  kubectl port-forward -n envoy-gateway-system "$ENVOY_SVC" 8080:80
else
  printf '게이트웨이 서비스를 확인하세요: %s\n' "$ENVOY_SVC" >&2
fi
```

두 번째 터미널에서 요청한다. 이 주소는 로컬 포워딩용 HTTP이지 인터넷에 공개할 운영 주소가 아니다.

```bash
curl --fail-with-body --silent --show-error \
  http://127.0.0.1:8080/kserve-llm-demo/qwen38-27b-fp8-single/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{
    "model": "Qwen/Qwen3.8-27B-FP8",
    "messages": [{"role": "user", "content": "Kubernetes를 한 문장으로 설명해줘."}],
    "max_tokens": 128,
    "chat_template_kwargs": {"enable_thinking": false}
  }'
```

요청 본문의 `model`은 `spec.model.name`과 같다. `chat_template_kwargs`는 vLLM에 넘기는 추가 옵션으로, 이 한 요청의 thinking을 끄기 위해 지정했다.[^10] 성공한다면 JSON의 `choices`에서 답변을 확인한다. 경로가 다르거나 HTTPRoute가 연결되지 않았다면 파드가 준비되어도 호출은 실패할 수 있다. `curl -k`로 인증서 검증을 끄는 방법을 운영 해결책으로 쓰지 않는다.

### 4.5 확인과 정리

다음은 리소스를 삭제하지 않는 진단 명령이다. 이벤트와 로그에는 내부 주소, 모델 경로 또는 민감한 내용이 포함될 수 있으므로 외부에 공유하기 전에 검토한다.

```bash
kubectl get llminferenceservice -n kserve-llm-demo qwen38-27b-fp8-single -o yaml
kubectl get deploy,pods,svc,httproute,inferencepools.inference.networking.k8s.io -n kserve-llm-demo
kubectl describe llminferenceservice -n kserve-llm-demo qwen38-27b-fp8-single
kubectl describe gateway -n kserve kserve-ingress-gateway
kubectl describe httproute -n kserve-llm-demo
kubectl get events -n kserve-llm-demo --sort-by=.lastTimestamp
```

- **Pending**: `kubectl describe pod -n kserve-llm-demo <파드명>`에서 GPU 부족, CPU·메모리 요청, 노드 선택 조건과 quota를 확인한다. GPU가 노드에 표시되는지와 사용 가능 여부도 함께 확인한다.
- **초기화 실패**: `kubectl get pod -n kserve-llm-demo <파드명> -o yaml`에서 init container 이름과 상태를 확인하고 `kubectl logs -n kserve-llm-demo <파드명> -c <init-container명>`으로 저장소 접근, 용량, 권한 오류를 확인한다.
- **모델 서버 재시작**: `kubectl logs -n kserve-llm-demo <파드명> -c main --previous`와 파드 이벤트에서 GPU 메모리 부족, 모델 로딩, 프로브 실패를 확인한다. 생성된 파드의 startup/readiness/liveness 설정도 확인한다.
- **모델·엔진 호환성**: 파드가 실행 중이면 `kubectl exec -n kserve-llm-demo <파드명> -c main -- python -c 'from importlib.metadata import version; print("vllm", version("vllm"), "transformers", version("transformers"))'`로 실제 버전을 확인한다. 컨테이너가 시작되지 않는다면 이미지 자체를 별도 실습 환경에서 검사하고, 모델 로딩 오류와 공식 레시피의 버전 요구사항을 비교한다.
- **모델 파드는 정상인데 호출 실패**: Gateway와 HTTPRoute의 상태 및 연결·참조 조건, InferencePool과 EPP 상태, 정확한 URL과 모델 이름을 순서대로 본다. 모델 서버 직접 포워딩은 게이트웨이·EPP를 우회하므로 전체 경로의 성공 증거가 아니다.

실습이 끝나면 **이 예제의 리소스만 이름을 지정해 삭제**한다. 포트 포워딩은 첫 번째 터미널에서 `Ctrl+C`로 중지한다.

```bash
kubectl delete llminferenceservice -n kserve-llm-demo qwen38-27b-fp8-single
kubectl get llminferenceservice,pods,svc,httproute,inferencepools.inference.networking.k8s.io -n kserve-llm-demo
```

생성 리소스가 정리되고 GPU가 반환됐는지 확인한다. 네임스페이스, 공유 CRD, 컨트롤러, 게이트웨이, 로드밸런서, 노드는 이 명령으로 삭제하지 않는다. 실습 전용 인프라의 제거는 소유자와 다른 사용 여부를 확인한 뒤 별도로 수행한다.

## 5. 운영 전에 달라지는 것

- **확장과 콜드 스타트** — 복제본을 늘리면 모델 사본과 GPU 요구량도 늘어난다. 새 파드 스케줄링, 이미지·가중치 다운로드와 모델 초기화가 준비 시간을 늘릴 수 있다. WVA 등 추론 지표 기반 자동 확장은 별도 구성과 의존성이 필요하며, 이 예제에서 활성화하지 않았다.[^15]
- **라우팅** — `scheduler: {}`가 있다는 것만으로 모든 캐시 인식 정책이 원하는 대로 동작한다고 단정하지 않는다. EPP 설정과 실제 게이트웨이 구현, 모델 파드의 상태 신호 및 장애 모드를 확인한다. 단일 복제본에는 선택할 다른 모델 파드가 없다.
- **보안** — 빠른 실습용 게이트웨이 설정은 사용자 인증, 권한 부여, TLS, 테넌트 격리, 네트워크 정책, 요청 크기·속도 제한, 모델·이미지 공급망 검증을 완성하지 않는다. 모델 출력과 로그에도 민감정보가 들어갈 수 있다. 공개 전 조직의 보안 경계를 별도로 설계한다.
- **가용성과 관측** — 고정 복제본 1개는 장애 시 서비스 공백이 생길 수 있다. 재시작 횟수, GPU 메모리, 대기열, 오류율과 TTFT 등은 실제 워크로드에서 관측해야 한다. 모델 파드 준비와 게이트웨이 경로 준비는 각각 확인한다.

## 정리

- KServe는 모델 서비스를 Kubernetes에서 조정하고, vLLM은 그 안에서 추론을 수행할 수 있다.
- `InferenceService`는 범용 API이고, `LLMInferenceService`는 별도의 LLM 전용 API다. 위 예제는 v0.21.0의 알파 API와 릴리스별 기본 설정을 사용한다.
- 모델 선언은 워크로드와 경로가 준비되어야 비로소 호출 가능하다. 게이트웨이가 EPP에 선택을 묻는 경로와 게이트웨이가 모델 파드에 데이터를 전달하는 경로를 구분한다.
- 실습 명령은 공식 소스를 바탕으로 작성했지만 **클러스터에서 실행하지 않았다**. GPU 적합성, 설치 성공, 응답과 성능은 각 환경에서 별도로 검증해야 한다.

## References

[^1]: KServe, LLMInferenceService 개요 — 두 CRD의 역할과 구성요소. https://kserve.github.io/website/docs/model-serving/generative-inference/llmisvc/llmisvc-overview
[^2]: vLLM 공식 문서 — 추론 서버 및 OpenAI 호환 API. https://docs.vllm.ai/en/stable/serving/openai_compatible_server/
[^3]: KServe v0.21.0 릴리스 — LLMInferenceService 샘플의 v1alpha2 변경 사항. https://github.com/kserve/kserve/releases/tag/v0.21.0
[^4]: KServe 퀵스타트 — Kubernetes 전제조건, 실험용 설치, Standard·Knative·LLM 컨트롤러 설치 분리. https://kserve.github.io/website/docs/getting-started/quickstart-guide
[^5]: KServe v0.21.0 단일 GPU 샘플 및 가이드. https://github.com/kserve/kserve/tree/v0.21.0/docs/samples/llmisvc/single-node-gpu
[^6]: KServe v0.21.0 HTTPRoute 기본 템플릿 — 경로 매칭, 재작성, InferencePool 백엔드. https://github.com/kserve/kserve/blob/v0.21.0/config/llmisvcconfig/config-llm-router-route.yaml
[^7]: KServe v0.21.0 기본 스케줄러 — EPP와 `FailOpen` 설정. https://github.com/kserve/kserve/blob/v0.21.0/config/llmisvcconfig/config-llm-scheduler.yaml
[^8]: KServe v0.21.0 모델 워크로드 기본 템플릿 — 런타임 이미지, 프로브와 TLS 연동. https://github.com/kserve/kserve/blob/v0.21.0/config/llmisvcconfig/config-llm-template.yaml
[^9]: Kubernetes GPU 스케줄링 — 벤더별 드라이버와 device plugin, 확장 자원. https://kubernetes.io/docs/tasks/manage-gpus/scheduling-gpus/
[^10]: Qwen3.8-27B-FP8 모델 카드와 고정 리비전 — 모델 구성, 텍스트 요청과 thinking 옵션. https://huggingface.co/Qwen/Qwen3.8-27B-FP8/tree/c3a462cc3d38cf351f3b26cbd763469eeb74ef81
[^11]: KServe 스토리지 자격 증명 가이드. https://kserve.github.io/website/docs/model-serving/storage/overview
[^12]: KServe v0.21.0 의존성 버전과 실험용 설치 스크립트. https://github.com/kserve/kserve/blob/v0.21.0/kserve-deps.env 및 https://github.com/kserve/kserve/blob/v0.21.0/hack/setup/quick-install/llmisvc-full-install-with-manifests.sh
[^13]: KServe LLMInferenceService 의존성 — 게이트웨이 공급자와 GIE CRD 설치 순서. https://kserve.github.io/website/docs/model-serving/generative-inference/llmisvc/llmisvc-dependencies
[^14]: KServe v0.21.0 엔드투엔드 샘플 — Gateway 주소와 로컬 포트 포워딩. https://github.com/kserve/kserve/blob/v0.21.0/docs/samples/llmisvc/agentic-tool-calling/README.md
[^15]: KServe LLMInferenceService 오토스케일링 가이드. https://kserve.github.io/website/docs/model-serving/generative-inference/llmisvc/autoscaling/llmisvc-autoscaling
[^16]: KServe v0.21.0 샘플의 누락 CRD 주의사항과 릴리스의 CRD 원본. https://github.com/kserve/kserve/blob/v0.21.0/docs/samples/llmisvc/agentic-tool-calling/README.md 및 https://github.com/kserve/kserve/blob/v0.21.0/config/llmisvc/gateway-inference-extension.yaml
[^17]: KServe v0.21.0 스토리지 라이브러리 — Hugging Face URI의 리비전 지정. https://github.com/kserve/kserve/blob/v0.21.0/python/storage/README.md
[^18]: KServe LLMInferenceService 운영 설치 가이드 — 최소 의존성 버전. https://kserve.github.io/website/docs/admin-guide/kubernetes-deployment-llmisvc
[^19]: vLLM Qwen3.8-27B H100 FP8 레시피 — 엔진·패키지 요구사항과 텍스트 전용 옵션. https://recipes.vllm.ai/Qwen/Qwen3.8-27B.md?hardware=h100&variant=fp8&features=text_only,reasoning
