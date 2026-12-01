---
layout: single
title: "분산 시스템 8장: 장애 내성 — 합의부터 복구까지"
excerpt: "부분 장애를 가정할 때 복제, 합의, 통신, 분산 커밋과 복구가 각각 어떤 문제를 해결하는지 정리한다."
categories: [DS]
tags: [distributed-systems, fault-tolerance, consensus, recovery, 분산시스템, 장애내성]
toc: true
toc_sticky: true
sidebar_main: true
date: 2026-11-18
last_modified_at: 2026-11-30
---

가상의 주문 서비스에서 결제 요청은 처리됐는데 응답이 돌아오지 않았다고 하자. 고객이 다시 누르면 요청이 한 번도 처리되지 않았을 수도 있고, 이미 처리돼 중복 결제가 생길 수도 있다. 서버 한 대의 정상 여부만으로는 이 둘을 구별할 수 없다. 분산 시스템에서는 일부가 실패해도 나머지가 계속 움직이므로 실패의 범위와 관찰 가능한 사실을 따로 생각해야 한다.

이 글은 *Distributed Systems* 4판 버전 4.01의 8장을 기준으로 장애 내성을 공부하며 다시 구성한 정리다.[^book] 예시는 별도 설명이 없는 한 가상이다.

**30초에 파악하기**

- **한 줄 요약:** 장애 내성은 복제만이 아니라 실패 모델, 합의, 통신과 복구를 묶어 서비스의 약속을 지키는 일이다.
- **이해 목표:** 실패 유형과 중복 자원의 관계를 구분한다. 합의와 신뢰성 통신의 조건을 설명한다. 커밋과 복구에서 안전하게 기다려야 하는 이유를 이해한다.
- **대상 독자:** 복제나 RPC를 접했지만 부분 장애가 생겼을 때 무엇이 보장되는지 알고 싶은 백엔드 개발자.

| 용어 | 먼저 알아둘 뜻 |
|---|---|
| 고장 (fault) | 오류를 일으키는 원인 |
| 오류 (error) | 실패로 이어질 수 있는 잘못된 상태 |
| 실패 (failure) | 제공하기로 한 서비스를 충족하지 못한 결과 |
| 합의 (consensus) | 정상 프로세스들이 유효한 값에 같은 결정을 내리는 문제 |

이전 글: [7장 일관성과 복제](/ds/distributed-systems-7/) · 다음 글: [9장 보안](/ds/distributed-systems-9/)

## 8.1 장애 내성 소개

### 8.1.1 기본 개념

서비스의 약속을 정하지 않으면 장애도 측정하기 어렵다. **가용성**은 어느 시점에 서비스를 이용할 수 있는지, **신뢰성**은 일정 시간 동안 중단 없이 작동하는지에 초점을 둔다. 짧은 장애가 자주 발생해도 대부분의 시간에 응답할 수는 있다. 그러나 중단 없는 긴 작업에는 신뢰성이 중요하다. **안전성**은 잘못된 상황이 치명적인 결과로 이어지지 않는 성질이고, **유지보수성**은 고친 뒤 다시 운영하기 쉬운 정도다.[^basics]

원인, 상태, 결과도 구별한다. 결함 있는 네트워크 장비가 원인이라면 손상된 패킷은 오류 상태이고, 요청을 제때 처리하지 못한 것은 서비스 실패다. 고장은 잠깐 나타났다 사라지는 일시적 고장, 반복되는 간헐적 고장, 수리 전까지 지속되는 영구 고장으로 나눈다. 재시도는 일시적 손실에 유용하지만 같은 영구 결함을 없애지는 못한다.

### 8.1.2 실패 모델

| 유형 | 관찰할 수 있는 현상과 주의점 |
|---|---|
| 중단 (crash) | 정상적으로 작동하다 멈춘다. 멈춘 시점 이후 응답하지 않는다. |
| 누락 (omission) | 요청 수신이나 응답 전송이 빠진다. 후자는 서버 작업이 끝났을 수 있다. |
| 시간 (timing) | 약속한 시간 범위 밖에서 응답한다. 너무 늦거나 너무 이른 것도 조건에 따라 실패다. |
| 응답 (response) | 반환 값이 틀리거나 잘못된 상태 전이가 일어난다. |
| 임의 (arbitrary/Byzantine) | 서로 다른 상대에게 서로 다른 잘못된 응답을 보내는 등 동작을 제한할 수 없다. |

클라이언트의 타임아웃은 중단과 느린 처리, 네트워크 누락을 구별하지 못한다. 따라서 “응답 없음”을 “작업이 실행되지 않음”으로 바꾸어 해석해서는 안 된다.

### 8.1.3 중복을 통한 실패 은폐

시간 중복은 재시도, 정보 중복은 오류 정정 부호, 물리적 중복은 여러 서버 같은 여분의 자원을 사용한다. 여러 계산 결과의 다수결로 하나의 잘못된 값을 가릴 수도 있다. 단, 동일한 소프트웨어 결함이나 공유 전원 장애처럼 복제본이 함께 실패하면 독립적인 고장을 가정한 다수결은 기대대로 작동하지 않는다. 중복 자원뿐 아니라 판정기와 장애 영역도 설계 범위다.[^basics]

![단일 모듈 구성과 세 복제본의 다수결을 이용한 오류 마스킹 비교 (a)]({{ "/assets/images/ds/ds4-book-fig-08-03-a.webp" | relative_url }}){: width="1600" height="92" loading="lazy" decoding="async" }

![단일 모듈 구성과 세 복제본의 다수결을 이용한 오류 마스킹 비교 (b)]({{ "/assets/images/ds/ds4-book-fig-08-03-b.webp" | relative_url }}){: width="1600" height="536" loading="lazy" decoding="async" }

*그림 8.3. 단일 모듈 구성과 세 복제본의 다수결을 이용한 오류 마스킹 비교. 출처: Maarten van Steen · Andrew S. Tanenbaum, [Distributed Systems 4판](https://www.distributed-systems.net/index.php/books/ds4/), 4.01, p. 471. [저자 제공 4.03 도판](https://www.distributed-systems.net/my-data/DS4/figs-and-code.zip)을 WebP로 변환·크기 조정.* [그림 크게 보기 (a)]({{ "/assets/images/ds/ds4-book-fig-08-03-a.webp" | relative_url }}) · [그림 크게 보기 (b)]({{ "/assets/images/ds/ds4-book-fig-08-03-b.webp" | relative_url }})


## 8.2 프로세스 회복력

### 8.2.1 프로세스 그룹

복제 서버를 하나의 논리적 그룹으로 보이면 클라이언트는 구성원 각각의 위치를 알 필요가 줄어든다. 평면 그룹은 구성원이 대등하지만 공동 결정에 통신 비용이 든다. 계층형 그룹은 리더가 결정을 조정하기 쉽지만 리더가 멈추면 새 리더를 정해야 한다.

![평면 프로세스 그룹과 계층형 프로세스 그룹의 통신 구조 비교 (a)]({{ "/assets/images/ds/ds4-book-fig-08-04-a.webp" | relative_url }}){: width="958" height="1100" loading="lazy" decoding="async" }

![평면 프로세스 그룹과 계층형 프로세스 그룹의 통신 구조 비교 (b)]({{ "/assets/images/ds/ds4-book-fig-08-04-b.webp" | relative_url }}){: width="1542" height="1058" loading="lazy" decoding="async" }

*그림 8.4. 평면 프로세스 그룹과 계층형 프로세스 그룹의 통신 구조 비교. 출처: Maarten van Steen · Andrew S. Tanenbaum, [Distributed Systems 4판](https://www.distributed-systems.net/index.php/books/ds4/), 4.01, p. 473. [저자 제공 4.03 도판](https://www.distributed-systems.net/my-data/DS4/figs-and-code.zip)을 WebP로 변환·크기 조정.* [그림 크게 보기 (a)]({{ "/assets/images/ds/ds4-book-fig-08-04-a.webp" | relative_url }}) · [그림 크게 보기 (b)]({{ "/assets/images/ds/ds4-book-fig-08-04-b.webp" | relative_url }})


그룹의 가입과 탈퇴도 데이터 메시지의 순서와 맞춰야 한다. 새 복제본이 과거 상태를 모른 채 중간 메시지부터 적용하면 다른 복제본과 달라질 수 있다. 실패한 구성원은 자발적으로 탈퇴를 알리지 않기 때문에 멤버십 서비스와 실패 탐지가 필요하다.[^groups]

### 8.2.2 실패 은폐와 복제

주 서버–백업 방식은 주 서버가 쓰기를 조정하고 장애 시 백업이 승계한다. 능동 복제는 여러 복제본이 같은 명령을 같은 순서로 실행한다. 결정적 실행이 아니거나 외부 입력이 다르면 같은 명령만으로 같은 상태가 보장되지 않는다.

단순한 결과 선택 문제에서 최대 k개가 조용히 멈추는 경우 k+1개가 있으면 하나는 남는다. 최대 k개가 잘못된 값을 내고 나머지가 같은 정답을 내는 경우에는 2k+1개의 응답 중 다수결이 가능하다. 이는 **분산 합의에 필요한 노드 수와 다른 문제**다. 통신, 멤버십, 서로 다른 답변을 보내는 장애까지 포함한 비잔틴 합의에는 더 강한 조건이 필요하다.

### 8.2.3 중단 실패에서의 합의

상태 기계 복제에서는 정상 복제본이 같은 명령을 같은 순서로 실행해야 한다. 예를 들어 재고가 하나 남았을 때 주문 A와 B 중 어떤 요청이 먼저인지 서로 다르게 결정하면 판매 결과가 달라진다. 일부 메시지만 보낸 프로세스가 중단될 수도 있으므로 각 노드가 처음 받은 요청을 바로 실행해서는 안 된다.

교재의 라운드 기반 플러딩 예시는 각자가 아는 제안 목록을 교환하고 같은 규칙으로 결정한다. 한 노드가 일부에게만 제안을 보낸 뒤 멈추면 나머지는 다음 라운드에서 서로 정보를 모은다. 이 설명에는 실패를 신뢰성 있게 탐지할 수 있다는 강한 가정이 들어간다.

Raft는 리더와 복제 로그를 사용한다. 리더는 요청을 로그에 추가하고 팔로워에 복제한다. 정해진 커밋 규칙과 과반 복제를 충족하면 항목을 커밋하고 그 사실을 전파한다. 선거의 로그 최신성 조건은 이미 커밋된 항목을 새 리더가 잃지 않도록 돕는다. 응답 전에 리더가 죽으면 클라이언트는 결과를 모르므로 재요청과 중복 처리도 별도로 설계해야 한다.[^consensus]

### 8.2.4 Paxos

Paxos는 하나의 결정 위치에서 서로 다른 값이 동시에 선택되지 않도록 한다. 제안자, 수락자, 학습자는 논리적 역할이며 한 서버가 여러 역할을 맡을 수 있다. 수락자 과반이 같은 제안을 수락하면 그 값이 선택되고, 학습자는 이를 확인해 적용한다.

![Paxos의 제안자·수락자·학습자 논리 역할]({{ "/assets/images/ds/ds4-book-fig-08-07.webp" | relative_url }}){: width="1600" height="1289" loading="lazy" decoding="async" }

*그림 8.7. Paxos의 제안자·수락자·학습자 논리 역할. 출처: Maarten van Steen · Andrew S. Tanenbaum, [Distributed Systems 4판](https://www.distributed-systems.net/index.php/books/ds4/), 4.01, p. 481. [저자 제공 4.03 도판](https://www.distributed-systems.net/my-data/DS4/figs-and-code.zip)을 WebP로 변환·크기 조정.* [그림 크게 보기]({{ "/assets/images/ds/ds4-book-fig-08-07.webp" | relative_url }})


1. 제안자는 이전보다 높은 고유 제안 번호로 **prepare**를 보낸다.
2. 수락자는 더 높은 번호를 약속한 적이 없다면 낮은 번호의 제안을 수락하지 않겠다고 약속한다. 이미 수락한 값이 있으면 가장 높은 번호의 수락 내용도 알려준다.
3. 과반의 약속을 받은 제안자는 응답에 이전 수락 값이 있으면 그중 번호가 가장 높은 값을 채택한다. 없을 때만 자신의 값을 사용한다.
4. 제안자는 그 값의 **accept**를 보낸다. 과반이 수락하면 선택되고 학습자가 결과를 알아낸다.

서로 다른 두 과반은 적어도 한 수락자에서 겹친다. 높은 번호의 제안이 앞선 수락 기록을 확인하는 규칙과 이 교집합이 함께 이전에 선택된 값을 보호한다. 약속과 수락 상태는 재시작 뒤에도 안전 규칙을 지킬 수 있게 보존해야 한다. 단, 제안자들이 계속 서로 더 높은 번호로 경쟁하면 안전성을 지키면서도 진행이 지연될 수 있다. 안정적인 리더와 통신 조건은 진행성에 중요하다.[^paxos]

### 8.2.5 임의 실패에서의 합의

비잔틴 실패에서는 고장 난 노드가 두 동료에게 상반된 이야기를 할 수 있다. 단순히 받은 값 하나를 믿거나, 같은 상대가 다른 이에게도 같은 말을 했다고 가정하면 안 된다. 교재의 비잔틴 합의 모델에서는 발신자를 식별할 수 있다는 등의 가정 아래 최대 k개의 임의 실패를 견디려면 3k+1개 이상의 구성원이 필요하다. 이는 앞서 살펴본 단일 결과의 다수결과 구분해야 한다.[^byzantine]

![교재의 비잔틴 복제본 하나를 포함하는 PBFT 메시지 단계]({{ "/assets/images/ds/ds4-book-fig-08-18.webp" | relative_url }}){: width="1600" height="762" loading="lazy" decoding="async" }

*그림 8.18. 교재의 비잔틴 복제본 하나를 포함하는 PBFT 메시지 단계. 출처: Maarten van Steen · Andrew S. Tanenbaum, [Distributed Systems 4판](https://www.distributed-systems.net/index.php/books/ds4/), 4.01, p. 499. [저자 제공 4.03 도판](https://www.distributed-systems.net/my-data/DS4/figs-and-code.zip)을 WebP로 변환·크기 조정.* [그림 크게 보기]({{ "/assets/images/ds/ds4-book-fig-08-18.webp" | relative_url }})


PBFT는 알려진 구성원들의 요청 순서를 정하기 위해 주 서버의 제안과 복제본들의 준비·커밋 메시지를 교환한다. 3k+1개 구성원 중 2k+1개의 증거 집합 두 개는 최소 k+1개에서 겹친다. 그중 적어도 하나는 정상이라는 점이 서로 충돌하는 결정을 막는 데 쓰인다. 클라이언트는 k+1개의 일치 응답으로 적어도 하나의 정상 복제본이 같은 결과를 냈는지 확인한다. 메시지 인증, 뷰 변경과 로그 관리가 필요하며, 안전성과 별도로 진행하려면 통신 지연에 대한 추가 가정이 필요하다.

### 8.2.6 블록체인의 합의

블록체인에서도 참여자는 어떤 거래 블록이 어느 위치에 들어가는지 동의해야 한다. 공개 참여형에서는 경쟁하는 블록 제안이 네트워크 지연 때문에 분기할 수 있다. 체인 선택 규칙과 충분한 확인을 이용하는 방식은 곧바로 되돌릴 수 없는 확정을 보장하는 방식과 다르다. 허가형 네트워크는 알려진 참여자 사이의 PBFT 계열 합의를 선택할 수 있다. 어느 쪽도 암호화만으로 합의와 진행성을 자동으로 얻지는 않는다.[^byzantine]

### 8.2.7 장애 내성의 한계

합의는 같은 결정을 하는 **안전성**과 언젠가 결정하는 **진행성**을 함께 요구한다. 완전 비동기 환경에서 메시지 지연에 상한이 없고 한 프로세스라도 중단할 수 있으면, 결정적 합의 알고리즘은 모든 실행에서 종료를 보장할 수 없다. 느린 노드와 죽은 노드를 유한한 시간 안에 항상 구별할 수 없기 때문이다. 실무에서는 타임아웃이나 부분 동기성 같은 조건을 두고 진행한다.[^limits]

CAP의 맥락에서도 네트워크 분할 중에는 응답과 단일 최신 복사본처럼 보이는 일관성을 동시에 보장할 수 없다. 이는 평상시에 세 속성 중 둘을 고르라는 뜻이 아니다. 가상 주문에서 중복 판매를 막는 것이 우선이면 과반과 통신하지 못하는 쪽은 요청 처리를 거부하거나 기다릴 수 있다. 반대로 양쪽이 모두 쓰기를 받으면 나중에 충돌을 해결하는 정책이 필요하다.

### 8.2.8 실패 탐지

노드에 직접 질의하거나 주기적인 하트비트를 기다리는 방식은 일정 시간 응답이 없으면 실패를 **의심**한다. 혼잡이나 긴 일시 정지로 정상 노드를 잘못 의심할 수 있다. 다른 관측자에게도 접근을 시도하게 하거나 탐지 정보를 공유하면 한 경로의 장애와 노드 장애를 구분하는 데 도움이 된다. 그래도 완전한 판정이 되는 것은 아니다. 짧은 타임아웃은 신속하지만 오탐에 취약하고, 긴 타임아웃은 오탐을 줄이는 대신 실제 복구가 늦어진다.[^limits]

## 8.3 신뢰성 있는 클라이언트–서버 통신

### 8.3.1 점대점 통신

TCP는 연결이 살아 있는 동안 순서와 재전송을 통해 바이트 스트림의 전달을 돕는다. 연결 자체가 끊기거나 서버 프로세스가 중단되는 상황까지 숨기지는 않는다. 재연결이 성공해도 이전 요청을 서버가 실행했는지는 별도의 애플리케이션 문제다.[^rpc]

### 8.3.2 장애가 있을 때의 RPC 의미

RPC 실패는 서버를 찾지 못하는 경우, 요청 유실, 요청 수신 후 서버 중단, 응답 유실, 요청을 보낸 클라이언트 중단으로 나눌 수 있다. 각 경우는 클라이언트에서 비슷한 타임아웃으로 보이지만 서버 상태는 다르다.

![클라이언트 요청의 정상 실행과 서버 실행 전·후 충돌 경우 (a)]({{ "/assets/images/ds/ds4-book-fig-08-20-a.webp" | relative_url }}){: width="588" height="414" loading="lazy" decoding="async" }

![클라이언트 요청의 정상 실행과 서버 실행 전·후 충돌 경우 (b)]({{ "/assets/images/ds/ds4-book-fig-08-20-b.webp" | relative_url }}){: width="588" height="414" loading="lazy" decoding="async" }

![클라이언트 요청의 정상 실행과 서버 실행 전·후 충돌 경우 (c)]({{ "/assets/images/ds/ds4-book-fig-08-20-c.webp" | relative_url }}){: width="588" height="414" loading="lazy" decoding="async" }

*그림 8.20. 클라이언트 요청의 정상 실행과 서버 실행 전·후 충돌 경우. 출처: Maarten van Steen · Andrew S. Tanenbaum, [Distributed Systems 4판](https://www.distributed-systems.net/index.php/books/ds4/), 4.01, p. 511. [저자 제공 4.03 도판](https://www.distributed-systems.net/my-data/DS4/figs-and-code.zip)을 WebP로 변환·크기 조정.* [그림 크게 보기 (a)]({{ "/assets/images/ds/ds4-book-fig-08-20-a.webp" | relative_url }}) · [그림 크게 보기 (b)]({{ "/assets/images/ds/ds4-book-fig-08-20-b.webp" | relative_url }}) · [그림 크게 보기 (c)]({{ "/assets/images/ds/ds4-book-fig-08-20-c.webp" | relative_url }})


가상의 송금 요청에서 서버가 이체를 기록한 직후 응답이 유실됐다고 하자. 같은 요청을 무조건 다시 실행하면 이체가 중복된다. 재시도하지 않으면 애초에 요청이 유실된 경우 이체가 빠진다. 반복해도 효과가 같은 멱등 연산은 재시도하기 쉽지만, 이체처럼 본질적으로 중복 효과가 있는 연산은 요청 식별자와 결과 기록이 필요하다. 중복 기록과 실제 업무 변경을 원자적으로 저장하고, 기록 보존 기간과 외부 시스템의 중복 방지도 함께 정해야 한다. 이것이 없으면 재시도만으로 정확히 한 번의 업무 효과를 보장할 수 없다.

클라이언트가 중단된 뒤 서버에서 계속 도는 작업은 고아 계산이 된다. 세대 번호로 오래된 응답을 구별하거나 만료 시간을 둘 수 있지만, 강제 종료가 이미 발생한 외부 효과를 취소하지는 못한다. 잠금과 후속 작업을 정리하거나 복구한 클라이언트가 이전 결과를 다시 처리하도록 설계해야 한다.[^rpc]

## 8.4 신뢰성 있는 그룹 통신

### 8.4.1 도입

메시지를 네트워크 계층에서 **수신**하는 것과 애플리케이션에 **전달**하는 것은 다르다. 그룹 통신 계층은 누락된 이전 메시지를 기다리거나 멤버십 변경과 순서를 맞추기 위해 받은 메시지를 잠시 보관할 수 있다. 신뢰성은 해당 그룹의 정상 구성원에게 전달하는 것을 목표로 하므로 어느 구성원 집합을 대상으로 하는지도 명확해야 한다.[^multicast]

![네트워크에서 메시지를 수신하는 시점과 애플리케이션에 전달하는 시점]({{ "/assets/images/ds/ds4-book-fig-08-22.webp" | relative_url }}){: width="1600" height="862" loading="lazy" decoding="async" }

*그림 8.22. 네트워크에서 메시지를 수신하는 시점과 애플리케이션에 전달하는 시점. 출처: Maarten van Steen · Andrew S. Tanenbaum, [Distributed Systems 4판](https://www.distributed-systems.net/index.php/books/ds4/), 4.01, p. 516. [저자 제공 4.03 도판](https://www.distributed-systems.net/my-data/DS4/figs-and-code.zip)을 WebP로 변환·크기 조정.* [그림 크게 보기]({{ "/assets/images/ds/ds4-book-fig-08-22.webp" | relative_url }})


작은 그룹에서는 각 수신자에게 점대점으로 보내고 확인을 받을 수 있다. 또 송신자가 순번과 메시지 이력을 유지하면 수신자는 빠진 순번을 보고 재전송을 요청할 수 있다. 다만 송신자가 일부에게만 보낸 뒤 중단하면 남은 구성원이 메시지를 복구하고 전달 여부를 맞춰야 한다.

![신뢰성 멀티캐스트의 메시지 전송과 수신 피드백 (a)]({{ "/assets/images/ds/ds4-book-fig-08-24-a.webp" | relative_url }}){: width="1600" height="522" loading="lazy" decoding="async" }

![신뢰성 멀티캐스트의 메시지 전송과 수신 피드백 (b)]({{ "/assets/images/ds/ds4-book-fig-08-24-b.webp" | relative_url }}){: width="1600" height="429" loading="lazy" decoding="async" }

*그림 8.24. 신뢰성 멀티캐스트의 메시지 전송과 수신 피드백. 출처: Maarten van Steen · Andrew S. Tanenbaum, [Distributed Systems 4판](https://www.distributed-systems.net/index.php/books/ds4/), 4.01, p. 518. [저자 제공 4.03 도판](https://www.distributed-systems.net/my-data/DS4/figs-and-code.zip)을 WebP로 변환·크기 조정.* [그림 크게 보기 (a)]({{ "/assets/images/ds/ds4-book-fig-08-24-a.webp" | relative_url }}) · [그림 크게 보기 (b)]({{ "/assets/images/ds/ds4-book-fig-08-24-b.webp" | relative_url }})


### 8.4.2 신뢰성 멀티캐스트의 확장성

수신자가 많을 때 모두가 확인 응답을 보내면 송신자에게 응답이 한꺼번에 몰린다. 누락 시에만 부정 확인을 보내는 방법은 평상시 피드백을 줄이지만, 응답이 없다는 사실만으로 모두 받았다고 알 수 없다. 송신 이력을 너무 일찍 버리면 늦은 재전송 요청을 처리하지 못한다.

수신자들이 임의의 시간만큼 기다리고 다른 수신자의 재전송 요청을 들으면 자신의 요청을 억제할 수 있다. 또는 그룹을 나눠 지역 조정자가 재전송과 피드백을 처리한다. 전자는 불필요한 피드백 수신과 타이머 조정이 문제이고, 후자는 트리 구성과 조정자 장애 처리가 추가된다. 가십 기반 교환은 일부 통신이 실패해도 다른 상대를 찾을 수 있지만 전파 지연과 전달 보장이 요구사항에 맞는지 따로 살펴야 한다.[^multicast]

### 8.4.3 원자적 멀티캐스트

가상 재고 복제본에 갱신을 보내던 송신자가 중간에 멈췄다고 하자. 정상 복제본 일부만 갱신을 적용하면 서로 다른 재고를 보여준다. 가상 동기성은 메시지를 보낸 시점의 그룹 **뷰**와 그 뒤의 뷰 변경을 함께 다룬다. 송신자가 전송 도중 실패하면 이전 뷰의 생존 구성원 모두가 메시지를 전달하거나 모두 전달하지 않도록 한다. 뷰 전환 전 미완료 메시지를 전달·정리하고 새 뷰를 설치하는 방식으로 경계를 만든다.

![그룹 뷰 변화와 가상 동기 멀티캐스트]({{ "/assets/images/ds/ds4-book-fig-08-27.webp" | relative_url }}){: width="1600" height="588" loading="lazy" decoding="async" }

*그림 8.27. 그룹 뷰 변화와 가상 동기 멀티캐스트. 출처: Maarten van Steen · Andrew S. Tanenbaum, [Distributed Systems 4판](https://www.distributed-systems.net/index.php/books/ds4/), 4.01, p. 524. [저자 제공 4.03 도판](https://www.distributed-systems.net/my-data/DS4/figs-and-code.zip)을 WebP로 변환·크기 조정.* [그림 크게 보기]({{ "/assets/images/ds/ds4-book-fig-08-27.webp" | relative_url }})


전체 전달 여부와 전달 순서는 별개다. FIFO는 같은 송신자의 순서를, 인과 순서는 원인과 결과의 순서를 지킨다. 전체 순서는 모든 구성원이 공통 메시지를 같은 순서로 전달하게 한다. 교재의 원자적 멀티캐스트는 가상 동기성에 전체 순서 전달을 더한 것으로, FIFO나 인과 순서를 추가로 요구할 수도 있다. 상태 기계 복제에 필요한 것은 메시지를 모두 받는 것뿐 아니라 명령의 적용 순서가 맞는 것이다.[^atomic]

## 8.5 분산 커밋

주문 저장소와 재고 저장소가 각각 다른 트랜잭션 참여자라고 하자. 둘 다 확정하거나 둘 다 취소해야 한다. 한 단계로 조정자가 무조건 확정을 지시하면 참여자가 로컬 제약 때문에 준비할 수 없을 때 대응하기 어렵다.[^commit]

[![조정자가 준비 가능 여부를 확인하고 결정 기록 후 저장소에 알리는 가상 주문 예시](/assets/images/ds/ds4-ch08-commit.webp)](/assets/images/ds/ds4-ch08-commit.webp "원본 도식 열기")

*직접 구성한 개념도. 참고: Distributed Systems 4판 4.01, 8.5절. 그림은 메시지 전체를 생략한 가상 사례다.*

**2단계 커밋(2PC)**은 먼저 모든 참여자에게 준비 가능 여부를 묻는다. 각 참여자는 로컬 변경을 나중에 확정할 수 있도록 준비 상태를 지속 저장하고 찬성 또는 취소를 응답한다. 모두 찬성하면 조정자가 커밋을 결정해 기록하고 알린다. 하나라도 반대하거나 준비 응답이 제때 모이지 않으면 조정자는 취소를 결정한다. 참여자는 최종 결정을 받아 자신의 작업에 적용한다.

![2PC에서 조정자와 참여자의 상태 전이 (a)]({{ "/assets/images/ds/ds4-book-fig-08-32-a.webp" | relative_url }}){: width="1308" height="658" loading="lazy" decoding="async" }

![2PC에서 조정자와 참여자의 상태 전이 (b)]({{ "/assets/images/ds/ds4-book-fig-08-32-b.webp" | relative_url }}){: width="1483" height="725" loading="lazy" decoding="async" }

*그림 8.32. 2PC에서 조정자와 참여자의 상태 전이. 출처: Maarten van Steen · Andrew S. Tanenbaum, [Distributed Systems 4판](https://www.distributed-systems.net/index.php/books/ds4/), 4.01, p. 530. [저자 제공 4.03 도판](https://www.distributed-systems.net/my-data/DS4/figs-and-code.zip)을 WebP로 변환·크기 조정.* [그림 크게 보기 (a)]({{ "/assets/images/ds/ds4-book-fig-08-32-a.webp" | relative_url }}) · [그림 크게 보기 (b)]({{ "/assets/images/ds/ds4-book-fig-08-32-b.webp" | relative_url }})


문제는 찬성한 참여자가 최종 결정을 받기 전에 조정자가 중단되는 경우다. 다른 참여자가 이미 커밋했을 수 있으므로 준비 상태의 참여자는 타임아웃만으로 취소해서는 안 된다. 다른 참여자가 알고 있는 최종 결정을 확인할 수 있지만, 모두가 준비 상태이고 결정을 아는 노드에 접근할 수 없다면 조정자 복구를 기다려야 한다. 이때 잠금 등 자원이 오래 묶일 수 있다.

3단계 커밋(3PC)은 최종 커밋 전에 별도 사전 커밋 상태를 추가해 상태 간의 불확실성을 줄인다. 교재가 설명하는 비차단성은 실패 탐지와 통신에 관한 가정 아래의 결과다. 임의의 네트워크 분할과 무한 지연에서도 항상 안전하게 진행한다는 뜻은 아니다. 추가 단계는 메시지와 상태 관리 비용도 늘린다.[^commit]

![3PC에서 조정자와 참여자의 상태 전이 (a)]({{ "/assets/images/ds/ds4-book-fig-08-36-a.webp" | relative_url }}){: width="1425" height="967" loading="lazy" decoding="async" }

![3PC에서 조정자와 참여자의 상태 전이 (b)]({{ "/assets/images/ds/ds4-book-fig-08-36-b.webp" | relative_url }}){: width="1600" height="1022" loading="lazy" decoding="async" }

*그림 8.36. 3PC에서 조정자와 참여자의 상태 전이. 출처: Maarten van Steen · Andrew S. Tanenbaum, [Distributed Systems 4판](https://www.distributed-systems.net/index.php/books/ds4/), 4.01, p. 534. [저자 제공 4.03 도판](https://www.distributed-systems.net/my-data/DS4/figs-and-code.zip)을 WebP로 변환·크기 조정.* [그림 크게 보기 (a)]({{ "/assets/images/ds/ds4-book-fig-08-36-a.webp" | relative_url }}) · [그림 크게 보기 (b)]({{ "/assets/images/ds/ds4-book-fig-08-36-b.webp" | relative_url }})


## 8.6 복구

### 8.6.1 복구의 두 방향

장애를 견뎌 서비스가 계속되어도 실패한 구성원은 올바른 상태로 돌아와야 한다. **후방 복구**는 저장된 이전 상태로 되돌리고, **전방 복구**는 현재 상태의 오류를 수정해 새로운 올바른 상태로 나아간다. 손실 패킷 재전송은 앞선 동작을 다시 시도하는 예이고, 충분한 중복 부호를 이용해 빠진 조각을 재구성하는 것은 전방 복구의 예다.[^recovery]

되돌리기는 외부 세계를 자동으로 되돌리지 않는다. 이미 발송한 알림이나 실제 출고는 데이터베이스 스냅샷만 복원해도 사라지지 않는다. 외부 효과의 중복 방지나 보상 절차를 함께 설계해야 한다.

### 8.6.2 체크포인팅

프로세스마다 가장 최근의 체크포인트를 고르는 것만으로는 일관된 전체 상태가 되지 않는다. 예를 들어 수신자의 저장 상태에는 메시지 수신이 들어 있는데 송신자의 복원 상태에는 그 메시지를 보낸 기록이 없을 수 있다. 일관된 복구선은 이런 인과관계를 위반하지 않는 로컬 체크포인트의 조합이다.

![체크포인트와 복구선]({{ "/assets/images/ds/ds4-book-fig-08-37.webp" | relative_url }}){: width="1600" height="538" loading="lazy" decoding="async" }

*그림 8.37. 체크포인트와 복구선. 출처: Maarten van Steen · Andrew S. Tanenbaum, [Distributed Systems 4판](https://www.distributed-systems.net/index.php/books/ds4/), 4.01, p. 538. [저자 제공 4.03 도판](https://www.distributed-systems.net/my-data/DS4/figs-and-code.zip)을 WebP로 변환·크기 조정.* [그림 크게 보기]({{ "/assets/images/ds/ds4-book-fig-08-37.webp" | relative_url }})


조정 체크포인팅은 프로세스들이 함께 저장 시점을 맞추므로 일관된 복구선을 만들기 쉽지만 조정과 저장 중 대기 비용이 있다. 독립 체크포인팅은 각자가 저장할 수 있지만 의존성을 추적해야 한다. 한 노드의 롤백이 다른 노드의 롤백을 유발하고 다시 앞의 노드를 되돌리는 **도미노 효과**가 발생하면 아주 오래된 상태까지 돌아갈 수 있다. 필요한 로그나 전송 중 메시지의 상태도 복구 방법에 포함해야 한다.[^recovery]

![연쇄적인 롤백이 일으키는 도미노 효과]({{ "/assets/images/ds/ds4-book-fig-08-38.webp" | relative_url }}){: width="1600" height="392" loading="lazy" decoding="async" }

*그림 8.38. 연쇄적인 롤백이 일으키는 도미노 효과. 출처: Maarten van Steen · Andrew S. Tanenbaum, [Distributed Systems 4판](https://www.distributed-systems.net/index.php/books/ds4/), 4.01, p. 540. [저자 제공 4.03 도판](https://www.distributed-systems.net/my-data/DS4/figs-and-code.zip)을 WebP로 변환·크기 조정.* [그림 크게 보기]({{ "/assets/images/ds/ds4-book-fig-08-38.webp" | relative_url }})


### 8.6.3 메시지 로깅

체크포인트를 자주 찍는 대신, 이후의 메시지와 실행을 좌우한 비결정적 사건을 기록해 복구 시 재생할 수 있다. 송신 측 또는 수신 측에서 메시지를 기록할 수 있다. 같은 입력 사이의 처리가 결정적이라는 가정 아래 이전 상태와 사건 순서를 재현한다. 난수, 시각, 외부 입력이나 스레드 간 순서가 결과에 영향을 준다면 메시지만으로는 충분하지 않다.

기록되지 않은 사건에 의존한 상태를 다른 프로세스가 이미 관찰했다면, 장애 노드의 재생 후 두 상태가 어긋나는 고아 프로세스 문제가 생긴다. 로그를 언제 안정 저장할지와 외부 출력을 언제 허용할지가 중요한 이유다. 결국 체크포인트 간격, 로그 저장 비용, 복구 시간, 되돌릴 수 없는 효과는 함께 선택해야 한다.[^recovery]

## References

[^book]: Maarten van Steen and Andrew S. Tanenbaum, *Distributed Systems*, 4th ed., version 4.01, January 2023, chapter 8, 인쇄 461–544쪽. [공식 도서 소개](https://www.distributed-systems.net/index.php/books/ds4/)는 이후 버전을 안내할 수 있다.
[^basics]: 같은 책, 8.1절, 인쇄 462–471쪽.
[^groups]: 같은 책, 8.2.1–8.2.2절, 인쇄 472–475쪽.
[^consensus]: 같은 책, 8.2.3절, 인쇄 475–479쪽.
[^paxos]: 같은 책, 8.2.4절, 인쇄 479–491쪽.
[^byzantine]: 같은 책, 8.2.5–8.2.6절, 인쇄 491–503쪽.
[^limits]: 같은 책, 8.2.7–8.2.8절, 인쇄 503–508쪽.
[^rpc]: 같은 책, 8.3절, 인쇄 508–515쪽.
[^multicast]: 같은 책, 8.4.1–8.4.2절, 인쇄 515–522쪽.
[^atomic]: 같은 책, 8.4.3절, 인쇄 522–528쪽.
[^commit]: 같은 책, 8.5절, 인쇄 528–536쪽.
[^recovery]: 같은 책, 8.6절, 인쇄 536–543쪽.
