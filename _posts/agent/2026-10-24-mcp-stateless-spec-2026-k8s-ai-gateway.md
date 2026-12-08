---
layout: single
title: "MCP 무상태 전송과 Kubernetes AI 게이트웨이: 세션부터 라우팅·보안까지"
excerpt: "MCP 세션의 선택적 사용과 무상태 요청의 차이를 살펴보고, 2026-07-28 명세의 변경점과 게이트웨이에서 필요한 라우팅·캐싱·권한 검사를 예제로 설명한다."
categories: [agent]
tags: [mcp, model-context-protocol, agent, k8s, security, ai-gateway, bifrost, agentgateway, stateless, 정리, 설명]
toc: true
toc_sticky: true
sidebar_main: true
date: 2026-10-24
last_modified_at: 2026-12-09
use_math: true
---

## 이 글을 30초에 파악하기

**MCP(Model Context Protocol)**는 AI 애플리케이션이 외부 도구와 데이터에 접근할 때 사용하는 프로토콜이다.[^1] 예를 들어 에이전트가 매출을 조회하려면 MCP 클라이언트가 서버에 `tools/call` 요청을 보내고, 서버가 도구를 실행해 결과를 돌려준다.

서버를 쿠버네티스 파드 여러 개로 늘리면 어느 파드가 요청을 받을지 결정해야 한다. 파드 하나에만 세션 상태가 있다면 후속 요청도 그 파드로 보내거나 상태를 공유해야 한다. 반면 **무상태 요청**은 프로토콜 처리에 필요한 정보를 요청마다 전달하므로 이런 연결 의존성을 줄일 수 있다. 다만 인증, 업무 데이터, 진행 중인 스트림까지 없어지는 것은 아니다.

이 글은 이전 버전의 선택적 세션과 `2026-07-28` 명세의 차이, 게이트웨이 라우팅과 캐시의 보안 경계, 제품 선택 기준을 설명한다. 관련 배경은 [MCP 아키텍처](/llm/mcp/)[^2]에서도 확인할 수 있다.

> **버전 기준:** 확인 시점의 공식 문서는 `2026-07-28`을 Current로 표시한다.[^4] 아래의 변경은 이 버전의 명세를 뜻하며, 모든 클라이언트·서버·게이트웨이가 이미 구현했다는 뜻은 아니다. **SEP**는 사양 개선 제안이며, 제안 내용과 실제 채택된 버전은 구별해야 한다. 배포 전에는 사용하는 제품의 버전과 지원 범위를 확인하자.

<a id="이런-분께--쿠버네티스-환경에서-여러-대의-mcp-서버를-띄웠다가-세션-만료나-부하-쏠림을-겪은-인프라플랫폼-엔지니어-처음-읽을-때는-1장과-2장에서-스펙-변경-이유를-확인하고-4장의-게이트웨이-비교표부터-살펴보면-된다"></a>

---

<a id="1-기존-stateful-mcp가-로드밸런서와-게이트웨이의-병목이-된-이유"></a>

## 1. 세션을 쓰는 MCP 서버를 확장할 때의 고민

<a id="11-202411-및-2025-스펙의-세션-수명주기와-mcp-session-id-종속성"></a>

### 1.1 이전 버전에서 세션을 사용하는 방법

![MCP 아키텍처 개요: AI 애플리케이션과 데이터 소스·도구를 양방향으로 잇는 표준 프로토콜](/assets/images/agent/official-mcp-stateless-guide.webp)
*출처: [What is the Model Context Protocol (MCP)? — Model Context Protocol 공식 문서](https://modelcontextprotocol.io/docs/getting-started/intro), MIT License*

`2025-11-25`까지의 Streamable HTTP를 예로 들면, 클라이언트와 서버는 먼저 `initialize`로 버전과 지원 기능을 협상하고 클라이언트가 `notifications/initialized`를 보낸다. 서버는 초기화 응답에서 `Mcp-Session-Id`를 **선택적으로** 발급할 수 있다. 발급했다면 클라이언트는 이후 HTTP 요청에 그 값을 넣어야 한다.[^3]

예를 들어 세션을 받은 매출 분석 클라이언트는 같은 ID로 `tools/list`와 `tools/call`을 보낸다. 서버가 세션을 종료하면 해당 ID로 보낸 요청에 `404`를 반환하고, 클라이언트는 초기화부터 새 세션을 시작한다. 세션 ID를 발급하지 않는 서버도 있었으므로, 이전 버전의 모든 서버가 반드시 같은 파드에 고정되어야 했던 것은 아니다.

<a id="12-수평-확장-시-발생하는-4대-인프라-병목과-비용-수식화"></a>

### 1.2 서버를 여러 대로 늘릴 때의 선택

파드 A만 세션을 기억하는 구현이라면 로드밸런서가 후속 요청을 파드 B로 보낼 때 B는 세션을 찾지 못할 수 있다. 이를 피하는 대표적인 방법은 **세션 고정**(같은 파드로 보내기)과 **공유 저장소**(여러 파드가 상태를 읽기)다. 전자는 부하 쏠림과 파드 종료에 주의해야 하고, 후자는 저장소의 지연·가용성·동기화 비용을 고려해야 한다. 구현 방식에 따라 비용은 달라진다.

그 밖에도 게이트웨이가 도구 이름이나 인자를 기준으로 정책을 적용하려면 JSON-RPC 본문을 살펴야 할 수 있고, 서버 전송 이벤트(**SSE**, HTTP로 이벤트를 흘려보내는 방식)를 오래 유지하면 연결 자원을 사용한다. 이는 세션 발급 여부와 별개의 설계 문제다. 전체 지연은 대략 **초기화 + 상태 조회 + 요청 검사 + 네트워크·도구 실행 시간**의 조합으로 생각할 수 있지만, 각 항이 발생하는지와 크기는 실제 구현에서 측정해야 한다.

---

<a id="2-mcp-2026-07-28-stateless-코어-해부-sep-2567과-sep-2575"></a>

## 2. 2026-07-28 명세에서 달라진 점

<a id="21-sep-2575와-sep-2567-초기화-핸드셰이크-폐기와-프로토콜-세션-제거"></a>

### 2.1 요청마다 정보를 보내는 무상태 방식

공식 변경 내역에 따르면 `2026-07-28`은 프로토콜 수준의 세션과 `Mcp-Session-Id`, `initialize`/`notifications/initialized` 핸드셰이크를 제거하고 요청별 메타데이터를 사용한다.[^14] [SEP-2567](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/2567)과 [SEP-2575](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/2575)는 각각 명시적 상태 핸들과 무상태 요청을 제안했으며, 확인한 PR은 병합·final 상태다. 실제 메시지 형식은 제안의 중간 초안이 아니라 최종 버전 명세를 기준으로 살펴야 한다.

새 버전 서버는 지원 버전과 기능을 알려 주는 `server/discover`를 구현해야 하지만, 클라이언트의 호출은 선택 사항이다. 클라이언트는 바로 도구 요청을 보내고, 서버가 버전을 지원하지 않는다는 오류를 반환하면 지원 목록을 보고 다시 시도할 수 있다.[^4]

이는 **이전 버전의 핸드셰이크가 기존 배포에서 사라졌다는 의미가 아니다.** 새 버전만 지원하는 클라이언트와 이전 버전만 지원하는 서버는 바로 호환되지 않을 수 있다. 양쪽 시대를 지원하는 구현은 버전별 감지와 이전 초기화 방식으로의 대체 경로를 제공할 수 있다.[^4]

<a id="22-자기완결적self-contained-http-요청-구조와-헤더-명세"></a>

### 2.2 도구 호출 요청 예시

다음은 매출 조회 도구를 호출하는 `2026-07-28` Streamable HTTP 요청 예시다. 인증 토큰과 도구는 설명을 위한 가상 값이며, 실제 호출에는 서버에 맞는 자격증명과 도구가 필요하다.[^5]

```http
POST /mcp HTTP/1.1
Host: mcp-gateway.example.com
Content-Type: application/json
Accept: application/json, text/event-stream
Authorization: Bearer <access-token>
MCP-Protocol-Version: 2026-07-28
Mcp-Method: tools/call
Mcp-Name: execute_readonly_sql

{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/call",
  "params": {
    "name": "execute_readonly_sql",
    "arguments": {
      "database": "analytics_replica",
      "query": "SELECT region, COUNT(*) FROM orders GROUP BY region"
    },
    "_meta": {
      "io.modelcontextprotocol/protocolVersion": "2026-07-28",
      "io.modelcontextprotocol/clientCapabilities": {},
      "io.modelcontextprotocol/clientInfo": {
        "name": "enterprise-data-agent",
        "version": "2.4.0"
      }
    }
  }
}
```

본문의 `_meta`에는 요청마다 프로토콜 버전과 클라이언트 기능이 필수이고, `clientInfo`는 권장 사항이다. HTTP의 `MCP-Protocol-Version`은 본문 버전과 일치해야 한다. `Mcp-Method`는 모든 요청에, `Mcp-Name`은 `tools/call`, `resources/read`, `prompts/get`에 필요하며 각각 본문의 메서드·이름 또는 URI를 반영한다.[^5]

**본문이 실제 요청의 기준이다.** 헤더와 본문이 맞지 않으면 명세에 따라 서버가 요청을 거부한다. 헤더는 클라이언트가 제공하는 값이므로, 그 자체가 신원이나 도구 실행 권한을 증명하지도 않는다. `clientInfo`도 본인이 적은 정보일 뿐 인증 수단이 아니다.

<a id="23-핸들-패턴handle-pattern과-stateless-멀티-라운드트립-elicitationsep-2260-sep-2322"></a>

### 2.3 여러 단계의 작업과 사용자 승인

무상태 프로토콜에서도 여러 호출에 걸친 업무 상태는 필요할 수 있다. 예를 들어 `browser_open`이 브라우저 식별자 `browser_id`를 반환하면, 다음 `browser_click`의 인자로 그 값을 전달한다. 이처럼 서버가 발급한 **핸들**은 저장된 상태를 가리키는 명시적 식별자다. 이를 이해하고 접근할 수 있는 파드는 후속 요청을 처리할 수 있지만, 상태가 특정 파드에만 있다면 별도 라우팅이나 공유가 필요하다.

사용자 확인이 필요한 경우에는 **다중 왕복 요청(MRTR)**을 쓸 수 있다. 예컨대 변경 도구가 승인을 요구하면 서버가 `resultType: "input_required"`와 `inputRequests` 맵을 반환한다. 클라이언트는 입력을 받은 뒤 원래 호출을 새 JSON-RPC ID로 재시도하면서 `inputResponses`와, 서버가 제공한 경우 변경하지 않은 `requestState`를 보낸다.[^6] [SEP-2322](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/2322)의 방식이며, [SEP-2260](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/2260)은 서버 요청을 클라이언트 요청에 연결하는 선행 제안이다.

`requestState`는 선택적이고 형식도 서버가 정한다. 반드시 암호화된 토큰이거나 서버 저장소를 없애는 것은 아니다. 권한이나 작업 내용에 영향을 미친다면 변조를 막고, 사용자·요청·만료 시각을 확인해야 한다. 단발 실행이 중요한 작업에서는 이러한 검증만으로 재사용을 완전히 막지 못하므로 서버 측 단일 사용 제어도 필요하다.[^6] 서버는 클라이언트가 선언하지 않은 입력 기능을 요구해서는 안 된다.

---

<a id="3-헤더-기반-l7-라우팅-캐싱-그리고-엔터프라이즈-보안-하드닝"></a>

## 3. 게이트웨이의 라우팅·캐시·보안

<a id="31-바디-파싱-없는-l7-라우팅과-sep-2549-기반-toolslist-응답-캐싱"></a>

### 3.1 헤더 라우팅과 도구 목록 캐시

**L7 라우팅**은 HTTP 경로와 헤더 등 애플리케이션 계층 정보를 보고 요청을 보낼 곳을 고르는 것이다. 예시의 `Mcp-Method`와 `Mcp-Name`을 이용하면 게이트웨이가 본문을 열지 않고 `execute_readonly_sql` 요청을 조회용 서비스로 보내는 규칙을 만들 수 있다. 하지만 SQL 내용의 위험이나 실제 호출 권한까지 헤더만으로 확인할 수는 없다.

`tools/list`는 사용 가능한 도구 목록을 조회한다. `2026-07-28`의 캐시 가능한 정상 결과에는 `ttlMs`와 `cacheScope`가 **`result` 바로 아래**에 들어간다. `ttlMs`는 신선도 힌트이며, `cacheScope`는 `public` 또는 `private`이다.[^9] 다음은 형식만 보여 주는 예시다.

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "result": {
    "resultType": "complete",
    "tools": [],
    "ttlMs": 300000,
    "cacheScope": "private"
  }
}
```

`public`은 사용자별 내용이 없어 공유해도 되는 결과, `private`은 같은 인가 맥락에서만 재사용할 결과다. 예를 들어 사용자별 허용 도구가 다르면 단순히 `tools/list`라는 메서드명이나 사용자 제공 헤더만으로 캐시를 공유해서는 안 된다. 검증된 인가 맥락과 메서드·결과에 영향을 주는 파라미터(페이지 `cursor` 등)를 구분해야 한다. 공유 캐시가 JSON-RPC 응답을 재사용할 때도 현재 요청 ID에 맞춰 응답해야 한다. 변경 알림이나 권한 변경 시 캐시 무효화도 설계해야 한다.[^9]

도구 정의를 필요할 때만 전달하는 **점진적 발견**은 캐싱과 별개의 클라이언트 설계다. 둘을 함께 활용할 수 있지만, 캐시가 있다는 사실만으로 토큰 절감이나 권한 격리가 자동 보장되지는 않는다. 관련 내용은 [MCP 토큰 최적화](/llm/mcp-token-optimization/)[^7]와 [Skills와 MCP의 역할 분담](/llm/skills-and-mcp/)[^8]을 참고하자.

![점진적 발견 좌우 비교: 전체 도구를 업프론트로 로드할 때와 온디맨드로 탐색할 때의 토큰 소비 구조 비교](/assets/images/llm/official-mcp-token-optimization.webp)
*출처: [Model Context Protocol — Client Best Practices (Progressive Discovery)](https://modelcontextprotocol.io/docs/develop/clients/client-best-practices), MIT License*

<a id="32-엔터프라이즈-보안관측성스키마-하드닝-6대-sep"></a>

### 3.2 인증과 관측에서 챙길 점

명세 변경 내역에는 다음 사항도 포함된다.[^14] 적용 범위와 필수 조건은 각각 다르므로 번호만 보고 모든 보안 문제가 해결된다고 해석하지 않아야 한다.

- **인가 응답과 자격증명:** SEP-2468은 인가 서버가 응답에 `iss`를 포함하도록 권고하고, 클라이언트가 `iss`를 받았다면 기록된 발급자와 비교하도록 한다. SEP-837은 동적 클라이언트 등록 시 적절한 `application_type`을 요구하며, SEP-2352는 클라이언트 자격증명을 발급자별로 관리하도록 한다. 인가 응답의 `iss` 검증과 액세스 토큰 자체의 검증은 서로 다른 단계다.[^10]
- **관측성:** SEP-414는 `_meta`의 `traceparent` 등 추적 컨텍스트 관례를 설명한다. 추적 정보는 인증 정보가 아니며, 로그에 민감한 인자를 남기지 않도록 주의한다.[^12]
- **스키마와 오류:** SEP-2106은 JSON Schema 및 `$ref` 처리 요구사항을 정리한다. SEP-2164는 리소스를 찾지 못한 경우의 오류 코드를 변경한다. 이것이 모든 보안 정책 차단에 `-32602`를 쓰라는 뜻은 아니다.[^14]

실제 운영에서는 토큰의 서명·발급자·대상·유효기간 등을 검증하고 각 도구와 인자에 대한 권한을 별도로 확인해야 한다. 서버 측 최소 권한과 격리에 대해서는 [MCP 서버 보안 가이드](/llm/mcp-server-security-guide/)[^11]를 참고하자.

<a id="33-공식-확장-트랙sep-2133과-수명주기-유예-정책sep-2577"></a>

### 3.3 확장 기능과 지원 중단 구분

기능의 상태도 구분해야 한다. 공식 변경 내역에서 Tasks는 코어에서 공식 확장으로 이동했고 확장 설계에서 `tasks/list`가 제거됐다. Roots·Sampling·Logging은 **Deprecated**, 즉 사용 중단이 예고된 상태이지 곧바로 제거된 상태가 아니다. 유예 정책에는 최소 기간과 예외가 있으므로 전환 시 현재 정책을 확인한다.[^14] [MCP Apps](/llm/mcp-apps-generative-ui/)[^13] 같은 확장도 클라이언트와 서버 양쪽의 지원 여부를 확인해야 한다.

---

<a id="4-쿠버네티스-ai--mcp-게이트웨이-5종-아키텍처-심층-비교"></a>

## 4. 게이트웨이 후보 살펴보기

<a id="41-5대-게이트웨이-아키텍처-및-상태-동기화-비교"></a>

### 4.1 제품별 검토 출발점

AI 게이트웨이는 모델 요청이나 도구 요청을 받아 인증, 라우팅, 사용량 제한과 관측을 돕는다. 다음은 공식 프로젝트 설명을 바탕으로 한 **검토 출발점**이다. 제품 버전별 기능·라이선스와 MCP `2026-07-28` 호환성은 별도 확인이 필요하다.

| 후보 | 살펴볼 점 |
|---|---|
| [Bifrost](https://github.com/maximhq/bifrost)[^15] | 모델 공급자 연결과 MCP 게이트웨이, 폴백·사용량 관리 기능을 함께 검토할 때 |
| [Agent Router](https://github.com/theagentrouter/agent-router)[^19] | 구 Envoy AI Gateway. Envoy·Gateway API 기반 라우팅과 기존 쿠버네티스 운영 방식의 결합을 검토할 때 |
| [agentgateway](https://github.com/agentgateway/agentgateway)[^16] | MCP와 에이전트 간 통신(A2A), CEL 기반 정책을 함께 검토할 때. CEL은 조건을 표현하는 언어다 |
| [Kong](https://github.com/Kong/kong)[^20] | 기존 API 게이트웨이와 플러그인 운영을 AI·MCP 트래픽에 연결할 때 |
| [LiteLLM Proxy](https://docs.litellm.ai/docs/mcp)[^21] | 여러 모델 인터페이스와 MCP 서버를 한 프록시에서 다룰 때 |

<a id="42-데이터플레인-지연-시간과-클러스터-상태-동기화-메커니즘-분석"></a>

### 4.2 성능과 상태 관리를 비교할 때

**데이터플레인**은 실제 요청을 처리하는 부분이고, **컨트롤플레인**은 그 처리 규칙을 배포·관리하는 부분이다. 제품을 고를 때는 요청 처리 속도만이 아니라 인증 정책, 공유 예산 카운터의 일관성, 외부 저장소 의존성, 장애 시 동작을 함께 비교해야 한다. 분산 카운터가 비동기적으로 동기화되는 구성이라면 동시에 몰린 요청이 한도를 일시적으로 넘을 가능성도 검토해야 한다.

공급자의 벤치마크는 해당 실험 조건의 결과다. 실제 워크로드의 요청 크기, SSE 연결 수, 정책, 데이터베이스와 파드 수가 다르면 순위가 달라질 수 있다. 특히 LiteLLM의 현재 문서는 `initialize` 기반 버전 협상을 설명한다.[^21] 제품 이름에 MCP가 있다는 이유만으로 새 무상태 버전까지 지원한다고 가정하지 말자.

---

<a id="5-실전-게이트웨이-정책-구성과-typesafe-jev-기반-도구-호출-가드레일"></a>

## 5. 도구 호출을 안전하게 전달하기

<a id="51-kubernetes-gateway-api-httproute-및-agentgateway-cel-정책-매니페스트"></a>

### 5.1 HTTPRoute 라우팅 예시

아래는 `Mcp-Name`이 `execute_readonly_sql`인 요청을 조회용 서비스로 보내는 **라우팅 개념 예시**다. Gateway API를 지원하는 컨트롤러와 같은 네임스페이스의 Gateway·Service가 필요하며, 실제 환경에 적용하기 전에 각 구성과 지원 버전을 확인해야 한다.[^17][^22]

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: mcp-tool-router
  namespace: ai-gateway
spec:
  parentRefs:
    - name: enterprise-ai-gateway
  rules:
    - matches:
        - path:
            type: Exact
            value: /mcp
          headers:
            - name: Mcp-Method
              value: tools/call
            - name: Mcp-Name
              value: execute_readonly_sql
      backendRefs:
        - name: mcp-read-pool
          port: 8080
    - matches:
        - path:
            type: Exact
            value: /mcp
      backendRefs:
        - name: mcp-default-pool
          port: 8080
```

이 설정은 **인가 정책이 아니다.** 공격자가 조회용 헤더를 붙이고 본문에 변경 도구를 적을 수도 있다. 헤더와 본문을 권한 결정 전에 비교하거나, 두 백엔드 모두에서 실제 본문과 검증된 사용자 권한에 따라 요청을 검사·거부해야 한다. 어느 경로로 우회하더라도 변경 도구가 허용되지 않게 서비스 접근 경계도 구성한다. `agentgateway`의 CEL처럼 조건식으로 정책을 표현할 수는 있지만, 구체적인 정책 리소스와 JWT 검증 설정은 제품 버전의 문서를 따라야 한다.[^16]

<a id="52-typesafe-system-onejev을-결합한-도구-호출-인자-위험도-스냅-판정"></a>

### 5.2 도구 인자의 위험도 확인하기

도구 이름이 허용되더라도 인자가 위험할 수 있다. 가령 `k8s_scale_deployment`가 결제 워커의 복제본을 0으로 바꾸려 한다면, 도구 이름뿐 아니라 대상과 인자를 보고 승인을 요구할 수 있다. 이때 **정적 규칙**(예: 운영 환경에서 복제본 0 금지)과 사람의 확인을 우선 설계한다.

추가 신호가 필요하다면 분류 모델을 보조적으로 사용할 수 있다. TypeSafe 문서는 Jev가 상태와 `Choice`, `Score`, `Noul` 같은 질문을 받아 구조화된 답을 반환한다고 설명한다.[^18] 예를 들어 도구 인자를 상태로 주고 작업 유형과 주입 의심 여부를 각각 평가한 뒤, 애플리케이션 코드가 결과를 검토·승인 대기·차단 정책에 반영하는 방식이다. **이는 설계 예시이며 특정 SDK 코드나 MCP 표준 승인 응답을 보장하지 않는다.** 모델 판단은 틀릴 수 있으므로 독립 평가 데이터로 정확도를 측정하고, 민감 정보 전송과 모델 장애 시 처리 방식을 정해야 한다. 모델 결과만으로 실행 권한을 부여하지 않는다.

---

<a id="6-엔지니어링-한계와-트레이드오프"></a>

## 6. 운영 전에 확인할 한계

- **상태는 사라지지 않는다.** 핸들은 소유자·테넌트별 접근 검증, 만료 및 미사용 리소스 정리가 필요하다. 여러 파드에서 접근할 수 있는지도 확인한다.
- **재시도는 중복 실행을 일으킬 수 있다.** 네트워크 단절 뒤 결과를 받지 못했다고 해서 도구가 실행되지 않은 것은 아니다. 특히 변경 작업은 멱등성 키나 실행 상태 확인 등으로 중복을 제어해야 한다.
- **스트림은 여전히 연결을 사용한다.** `2026-07-28`은 요청별 SSE 응답과 변경 알림용 `subscriptions/listen` 스트림을 지원한다. 파드 종료나 연결 단절에 대비해 타임아웃과 재연결·재조회 전략을 마련한다. 이전 방식의 `Last-Event-ID` 재개가 새 버전에 그대로 적용되는 것은 아니다.[^5]
- **관측과 검증이 필요하다.** 구버전 호환, 캐시 격리, 사용자별 권한, 부하 분산, 롤링 업데이트, 지연과 오류율을 사용하는 제품과 실제 정책 조합에서 확인한다. 무상태라는 이름만으로 성능·보안·고가용성이 보장되지는 않는다.

## References

[^1]: Model Context Protocol, [What is MCP?](https://modelcontextprotocol.io/docs/getting-started/intro).
[^2]: [MCP 아키텍처와 표준 통신 구조 정리](/llm/mcp/).
[^3]: MCP `2025-11-25`, [Streamable HTTP 및 Session Management](https://modelcontextprotocol.io/specification/2025-11-25/basic/transports#session-management).
[^4]: MCP, [Versioning](https://modelcontextprotocol.io/specification/versioning) 및 [`2026-07-28` Versioning and Compatibility](https://modelcontextprotocol.io/specification/2026-07-28/basic/versioning).
[^5]: MCP `2026-07-28`, [Streamable HTTP](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/streamable-http) 및 [요청 메타데이터](https://modelcontextprotocol.io/specification/2026-07-28/basic/index#_meta).
[^6]: MCP `2026-07-28`, [Multi Round-Trip Requests](https://modelcontextprotocol.io/specification/2026-07-28/basic/patterns/mrtr).
[^7]: [MCP 토큰 최적화](/llm/mcp-token-optimization/).
[^8]: [Skills와 MCP 역할 분담](/llm/skills-and-mcp/).
[^9]: MCP `2026-07-28`, [Caching](https://modelcontextprotocol.io/specification/2026-07-28/server/utilities/caching) 및 [Tools](https://modelcontextprotocol.io/specification/2026-07-28/server/tools).
[^10]: IETF, [RFC 9207: OAuth 2.0 Authorization Server Issuer Identification](https://datatracker.ietf.org/doc/html/rfc9207).
[^11]: [MCP 서버 보안 가이드](/llm/mcp-server-security-guide/).
[^12]: W3C, [Trace Context](https://www.w3.org/TR/trace-context/).
[^13]: [MCP Apps와 Generative UI](/llm/mcp-apps-generative-ui/).
[^14]: MCP `2026-07-28`, [Changelog](https://modelcontextprotocol.io/specification/2026-07-28/changelog) 및 [기능 수명주기 정책](https://modelcontextprotocol.io/community/feature-lifecycle).
[^15]: [Bifrost 공식 저장소](https://github.com/maximhq/bifrost).
[^16]: [agentgateway 공식 저장소](https://github.com/agentgateway/agentgateway).
[^17]: [EKS에서 Ingress를 넘어 Gateway API로](/k8s/gateway-api-migration-cilium/).
[^18]: TypeSafe AI, [Jev 소개](https://docs.typesafe.ai/introduction).
[^19]: [Agent Router 공식 저장소](https://github.com/theagentrouter/agent-router).
[^20]: [Kong 공식 저장소](https://github.com/Kong/kong).
[^21]: LiteLLM, [MCP Overview](https://docs.litellm.ai/docs/mcp).
[^22]: Kubernetes Gateway API, [HTTP routing](https://gateway-api.sigs.k8s.io/guides/http-routing/).
