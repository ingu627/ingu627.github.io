---
layout: single
title: "소프트웨어 아키텍처의 기초 8장 - 컴포넌트 기반 사고"
excerpt: "논리 컴포넌트를 식별하고 책임과 결합도를 분석해 아키텍처를 반복적으로 개선한다."
categories: [sw]
tags: [software-architecture, component, cohesion, coupling, 소프트웨어아키텍처]
toc: true
toc_sticky: true
sidebar_main: true
date: 2026-12-02T00:00:01+09:00
last_modified_at: 2026-12-02
---

주문 시스템에 매장 픽업을 추가한다고 가정하자. 주문 화면만 바꾸면 될까? 픽업 시간 예약, 재고 확인, 고객 알림까지 함께 바뀔 수 있다. 코드가 어느 책임을 중심으로 나뉘어 있는지 알아야 변경 범위를 판단할 수 있다.

이 글은 Mark Richards와 Neal Ford의 *Fundamentals of Software Architecture* 2판 8장을 공부하며 정리한 내용이다. [이전 글: 7장](/sw/fundamentals-of-software-architecture-7/) · [다음 글: 9장](/sw/fundamentals-of-software-architecture-9/)

## 이 글을 30초에 파악하기

**한 줄로:** 컴포넌트 기반 사고는 시스템을 비즈니스 책임을 가진 논리적 구성 요소와 그 상호작용으로 바라보는 방법이다.

- 주요 흐름이나 행위자 행동에서 후보를 찾고, 요구사항을 배정하며 경계를 고친다.
- 응집도와 책임의 크기, 요구되는 아키텍처 특성, 결합도를 함께 살핀다.
- 논리적인 분리와 물리적인 독립 배포는 서로 다른 결정이다.

| 용어 | 뜻 |
|---|---|
| 논리 컴포넌트 | 관련 기능을 수행하는 코드와 그 책임을 묶은 구성 요소 |
| 응집도 | 컴포넌트 내부 작업들이 서로 관련되는 정도 |
| 결합도 | 다른 컴포넌트에 의존하거나 변경 영향을 받는 정도 |

처음 설계하는 팀은 후보 식별부터 읽고, 기존 시스템을 바꾸는 팀은 책임 분석과 결합도 절부터 읽어도 된다.

## 논리 구조와 물리 구조는 다른 질문에 답한다

### 방의 용도처럼 기능을 나눈다

집의 부엌과 침실은 벽의 재료보다 그 공간이 맡은 용도로 구별된다. 책은 이 비유를 시스템에 적용한다. 재고 관리, 주문 배송, 결제 처리 같은 기능이 함께 전체 시스템을 이룬다. 아키텍트는 개별 클래스뿐 아니라 이런 기능 단위와 관계를 살핀다.[^1]

![부엌과 침실 등 용도가 다른 방으로 나뉜 집의 평면도](/assets/images/sw/software-architecture-2e-fig-8-1.webp)

*Figure 8-1. 집을 구성하는 방들. 출처: Mark Richards·Neal Ford, Fundamentals of Software Architecture, 2판, 인쇄 108쪽.*

![시스템을 구성하는 주요 업무 기능들](/assets/images/sw/software-architecture-2e-fig-8-2.webp)

*Figure 8-2. 시스템을 구성하는 주요 기능들. 출처: Mark Richards·Neal Ford, Fundamentals of Software Architecture, 2판, 인쇄 108쪽.*

책은 디렉터리나 네임스페이스의 상위 노드를 도메인, 소스 코드가 들어 있는 말단 노드를 컴포넌트로 표현하는 예를 든다. 예를 들어 `order_entry/ordering/payment`는 결제 처리에 대응한다. 다만 폴더 이름이 같다고 실제 책임과 의존성까지 올바르게 분리된 것은 아니다. 구현과 호출 관계를 함께 확인해야 한다.[^1]

![주문 시스템의 디렉터리와 말단 컴포넌트](/assets/images/sw/software-architecture-2e-fig-8-3.webp)

*Figure 8-3. 디렉터리 말단으로 표현한 시스템 컴포넌트. 출처: Mark Richards·Neal Ford, Fundamentals of Software Architecture, 2판, 인쇄 109쪽.*

### 무엇을 하는가와 어디에 배포하는가

**논리 아키텍처**는 기능 경계와 컴포넌트 간 상호작용을 나타낸다. 사용자 같은 행위자나 데이터 사용을 설명하는 저장소를 함께 나타낼 수 있다. 여기의 저장소는 반드시 물리 데이터베이스를 뜻하지 않는다.

![논리 컴포넌트와 상호작용을 나타낸 아키텍처](/assets/images/sw/software-architecture-2e-fig-8-4.webp)

*Figure 8-4. 논리 아키텍처의 예. 출처: Mark Richards·Neal Ford, Fundamentals of Software Architecture, 2판, 인쇄 110쪽.*

반면 **물리 아키텍처**는 서비스, 사용자 인터페이스, 데이터베이스 같은 구체적인 배치 요소를 보여준다. 하나의 논리 설계를 단일 배포 단위로 구현할 수도 있고 여러 서비스에 배치할 수도 있다. 저자들은 물리 그림만으로 시작하면 기능이 어디에 흩어져 있는지 놓치기 쉽다고 경고한다.[^2]

![서비스와 데이터베이스 등 물리 요소를 나타낸 아키텍처](/assets/images/sw/software-architecture-2e-fig-8-5.webp)

*Figure 8-5. 물리 아키텍처의 예. 출처: Mark Richards·Neal Ford, Fundamentals of Software Architecture, 2판, 인쇄 111쪽.*

논리 경계를 그렸다고 독립 확장이나 장애 격리가 자동으로 생기지는 않는다. 실제 배포 단위와 데이터 접근, 통신 방식이 그런 성질을 지원해야 한다.

## 후보를 만들고 유스케이스로 채운다

### 식별은 한 번으로 끝나지 않는다

저자들은 핵심 컴포넌트 식별, 요구사항 배정, 책임 분석, 아키텍처 특성 분석, 구조 조정을 반복한다. 매장 픽업 요구가 들어오면 예약 책임을 새로 만들거나 기존 주문 책임을 바꿀 수 있다. 구현과 운영을 통해 알게 된 사실은 다시 설계에 반영한다.[^3]

![컴포넌트 식별부터 책임 분석과 리팩터링까지의 반복 과정](/assets/images/sw/software-architecture-2e-fig-8-6.webp)

*Figure 8-6. 컴포넌트 식별과 리팩터링의 반복 주기. 출처: Mark Richards·Neal Ford, Fundamentals of Software Architecture, 2판, 인쇄 112쪽.*

처음의 컴포넌트는 빈 양동이에 가깝다. 이름은 예상 책임을 나타내지만 실제 유스케이스를 담기 전까지는 가설이다. 처음부터 모든 경계를 확정하기보다 주요 기능에 근거한 후보를 만들고 고치는 편이 낫다.

![요구사항을 배정하기 전 빈 양동이로 표현한 초기 컴포넌트](/assets/images/sw/software-architecture-2e-fig-8-7.webp)

*Figure 8-7. 빈 양동이와 같은 초기 컴포넌트. 출처: Mark Richards·Neal Ford, Fundamentals of Software Architecture, 2판, 인쇄 113쪽.*

### 워크플로와 행위자·행동으로 시작한다

**워크플로 접근법**은 주된 정상 흐름을 따라간다. 주문 시스템에서는 상품 탐색, 주문, 결제, 준비, 배송, 추적이 후보를 제공한다. 주문 완료와 배송 완료의 이메일은 서로 다른 단계지만 같은 고객 알림 컴포넌트가 맡을 수 있다. 모든 단계에 독립 컴포넌트가 필요한 것은 아니다.[^4]

**행위자·행동 접근법**은 누가 무엇을 하는지에서 시작한다. 고객은 상품 검색과 주문 취소를, 포장 담당자는 상자 선택과 배송 준비를 수행한다. 시스템도 재고 조정이나 공급업체 발주를 수행하는 행위자다. 상자 선택과 배송 준비처럼 같은 책임에 속하는 행동은 함께 묶을 수 있다. 워크플로 접근법과 마찬가지로 초기 결과는 수정 가능한 가설이다.[^4]

### 엔터티 이름만으로 책임을 정하지 않는다

고객, 상품, 주문이라는 데이터 엔터티만 보고 Customer Manager, Item Manager, Order Manager를 만들 수도 있다. 그러나 Order Manager라는 이름만으로 검증, 배송, 이력 중 무엇을 담당하는지 알기 어렵다. 모든 주문 관련 기능을 한곳에 넣으면 변경과 테스트의 범위가 커진다.[^5]

![주문 관련 기능이 하나의 컴포넌트에 몰린 엔터티 함정](/assets/images/sw/software-architecture-2e-fig-8-8.webp)

*Figure 8-8. 엔터티 함정으로 책임이 과도하게 집중된 컴포넌트. 출처: Mark Richards·Neal Ford, Fundamentals of Software Architecture, 2판, 인쇄 116쪽.*

엔터티 분석 자체가 불필요하다는 뜻은 아니다. 어떤 데이터를 다루는지 파악하되, 최종 책임은 사용자의 행동과 업무 규칙으로 검토한다. 저자들은 단순 CRUD 중심 시스템에서는 생성 도구나 프레임워크가 적합할 수 있다고 설명한다. `Manager` 같은 접미사는 무조건 오류가 아니라 책임이 모호하지 않은지 살펴볼 신호다.

## 책임과 아키텍처 특성으로 경계를 조정한다

### 유스케이스를 배정하며 빠진 책임을 찾는다

주문 검증은 주문 접수에, 포장 상자 크기 결정은 주문 준비에 배정할 수 있다. 고객이 주문 상태가 바뀔 때마다 이메일을 받는 요구는 여러 단계에 걸친다. 저자들의 예에서는 같은 발송 코드를 세 컴포넌트에 복제하는 대신 고객 알림을 새로 만든다. 주문 접수, 준비, 배송은 그 컴포넌트와 통신한다.[^6]

![유스케이스와 요구사항으로 채워지는 컴포넌트](/assets/images/sw/software-architecture-2e-fig-8-9.webp)

*Figure 8-9. 유스케이스와 요구사항으로 컴포넌트의 책임 채우기. 출처: Mark Richards·Neal Ford, Fundamentals of Software Architecture, 2판, 인쇄 117쪽.*

![새 고객 알림 컴포넌트가 추가된 주문 시스템](/assets/images/sw/software-architecture-2e-fig-8-10.webp)

*Figure 8-10. 새로운 유스케이스에 따라 발전한 컴포넌트. 출처: Mark Richards·Neal Ford, Fundamentals of Software Architecture, 2판, 인쇄 118쪽.*

공통 컴포넌트로 중복을 줄이면 호출자들이 그 컴포넌트에 의존한다. 따라서 알림 형식 변경의 영향과 실패 시 주문 처리에 미치는 영향도 함께 설계해야 한다. 논리적 추출만으로 알림 실패가 격리되는 것은 아니다.

### 응집도와 크기를 함께 본다

**응집도**는 한 컴포넌트의 작업들이 서로 얼마나 관련되어 있는지 나타낸다. 주문 접수의 검증, 장바구니 표시, 주소와 결제 정보 수집은 주문 접수라는 역할에 속할 수 있다. 그러나 실제 결제 적용, 재고 조정, 이메일 발송까지 모두 맡으면 관련 작업이더라도 책임이 지나치게 커질 수 있다.[^7]

책의 예에서는 결제 적용을 결제 처리로, 재고 수량 조정을 재고 관리로, 이메일 발송을 고객 알림으로 분리한다. 주문 접수에는 검증, 장바구니 표시, 주소와 결제 정보 수집, 주문 ID 생성이 남는다. 책임 설명에 ‘그리고’, ‘또한’이 계속 이어지는 것은 점검 신호다. 단어 자체가 분리 기준은 아니며 실제 변경 이유와 작업의 관계를 봐야 한다.

### 기능 외 요구사항도 분해의 근거다

두 기능이 모두 사용자 입력을 처리하더라도 동시 이용자 수나 가용성 요구가 다를 수 있다. 저자들은 확장성, 신뢰성, 가용성, 장애 허용, 탄력성, 변경 용이성 같은 특성이 컴포넌트 크기에 영향을 준다고 설명한다.[^8]

예를 들어 주문과 매장 픽업 예약의 부하가 크게 다르면 별도 책임을 검토할 수 있다. 그러나 작은 논리 컴포넌트가 곧바로 독립 확장되는 것은 아니다. 배포 방식, 공유 데이터와 실제 부하를 함께 살펴야 한다. 분리가 늘면 경계 간 조정과 통신도 설계해야 하므로 무조건 잘게 나누지 않는다.

개발자는 구현 중 예상하지 못한 예외와 데이터 의존성을 발견한다. 아키텍트와 개발자가 그 피드백을 바탕으로 합치거나 나누는 작업은 신규 시스템뿐 아니라 유지보수 중에도 계속된다.[^8]

## 결합도를 살펴 변경의 파급을 줄인다

### 직접 호출하지 않아도 의존할 수 있다

컴포넌트가 통신하거나 한쪽의 변경이 다른 쪽에 영향을 주면 결합이 존재한다. 직접 호출이 없어도 공통 데이터나 처리 순서 같은 간접 관계를 살펴야 한다. 그림은 직접 통신만 조사해서는 전체 의존성을 알 수 없다는 점을 보여준다.[^9]

![직접 통신하지 않아도 발생할 수 있는 컴포넌트 결합](/assets/images/sw/software-architecture-2e-fig-8-11.webp)

*Figure 8-11. 직접 통신하지 않아도 결합될 수 있는 컴포넌트. 출처: Mark Richards·Neal Ford, Fundamentals of Software Architecture, 2판, 인쇄 121쪽.*

책은 동기 통신하는 컴포넌트의 정적 결합을 두 방향으로 설명한다. **구심 결합(CA)**은 다른 컴포넌트가 대상을 의존하는 정도다. 그림에서 주문 접수와 주문 배송이 고객 알림에 의존하므로 고객 알림의 구심 결합은 2다. 알림의 인터페이스를 변경할 때 두 호출자를 살펴야 한다.

![주문 접수와 배송이 고객 알림에 의존하는 구심 결합](/assets/images/sw/software-architecture-2e-fig-8-12.webp)

*Figure 8-12. 다른 컴포넌트가 고객 알림에 의존하는 구심 결합. 출처: Mark Richards·Neal Ford, Fundamentals of Software Architecture, 2판, 인쇄 122쪽.*

**원심 결합(CE)**은 대상이 다른 컴포넌트에 의존하는 정도다. 책의 그림에서 주문 접수는 주문 준비에 의존하므로 원심 결합이 1이다. 숫자는 해당 그림의 방향을 세어 얻은 값이지 좋은 설계를 보장하는 점수는 아니다.

![주문 접수가 주문 준비에 의존하는 원심 결합](/assets/images/sw/software-architecture-2e-fig-8-13.webp)

*Figure 8-13. 주문 접수가 주문 준비에 의존하는 원심 결합. 출처: Mark Richards·Neal Ford, Fundamentals of Software Architecture, 2판, 인쇄 122쪽.*

### 시간 순서와 최소 지식 원칙

**시간적 결합**은 실행 시점이나 작업 순서에 따른 의존성이다. 주문 접수가 먼저 이루어져야 배송할 수 있다는 규칙이 그 예다. 직접 호출 관계만 살펴서는 발견하기 어려우므로 설계 문서, 업무 흐름, 오류 상황을 함께 살핀다. 비동기 통신을 도입해도 업무상 선후 관계가 사라지는 것은 아니다.[^9]

**디미터의 법칙**, 즉 최소 지식 원칙은 컴포넌트가 다른 구성 요소에 대해 아는 것을 제한한다. 책의 첫 설계에서 주문 접수는 재고 감소뿐 아니라 재고 부족 시 재발주와 가격 조정, 고객 알림까지 알아야 한다. 실제 작업을 직접 수행하지 않아도 어떤 작업을 지시해야 하는지 아는 만큼 결합된다.[^10]

![재고와 발주 및 가격 조정까지 알고 있는 주문 접수](/assets/images/sw/software-architecture-2e-fig-8-14.webp)

*Figure 8-14. 지나치게 많은 지식을 가진 주문 접수 컴포넌트. 출처: Mark Richards·Neal Ford, Fundamentals of Software Architecture, 2판, 인쇄 123쪽.*

재고 부족에 따른 발주와 가격 조정 지식을 재고 관리 쪽으로 옮기면 주문 접수가 알아야 할 대상은 줄어든다. 단순히 주문 접수와 재고 관리 사이에 중간 컴포넌트를 끼우는 것만으로는 주문 접수의 나가는 의존성 수가 줄지 않는다.

![재고 관련 지식을 재고 관리로 옮긴 주문 처리 구조](/assets/images/sw/software-architecture-2e-fig-8-15.webp)

*Figure 8-15. 필요한 지식을 줄여 결합을 낮춘 주문 접수 컴포넌트. 출처: Mark Richards·Neal Ford, Fundamentals of Software Architecture, 2판, 인쇄 124쪽.*

여기에는 트레이드오프가 있다. 주문 접수의 결합이 줄어든 만큼 재고 관리의 결합은 늘어난다. 저자들이 강조하듯 이 원칙은 시스템 전체의 결합을 반드시 없애지 않고 더 적절한 위치로 재배치할 수 있다.[^10]

## 경매 사례: 같은 기능도 요구 특성이 다르다

책의 Going, Going, Gone 경매 시스템에는 입찰자, 경매 진행자, 시스템이라는 행위자가 있다. 입찰자는 영상과 입찰 내역을 보고 입찰한다. 진행자는 현장 입찰을 입력하고 판매를 확정한다. 시스템은 경매 시작, 결제, 활동 추적을 수행한다.[^11]

![경매 행위자의 행동에서 도출한 초기 컴포넌트](/assets/images/sw/software-architecture-2e-fig-8-16.webp)

*Figure 8-16. Going, Going, Gone의 초기 컴포넌트. 출처: Mark Richards·Neal Ford, Fundamentals of Software Architecture, 2판, 인쇄 126쪽.*

초기 설계에서 Video Streamer와 Bid Streamer는 읽기 전용 경매 화면을 제공한다. Bid Capture는 입찰을 받고 Bid Tracker는 입찰의 기록을 관리한다. Auction Session은 경매를 시작하고 낙찰 후 결제와 후속 처리를 시작한다. Payment는 외부 신용카드 결제 처리에 해당한다.

기능만 보면 진행자와 입찰자의 입력은 모두 입찰이므로 함께 받을 수 있다. 하지만 책의 시나리오에서 입찰자는 수천 명일 수 있는 반면 진행자는 소수다. 진행자의 연결이 끊기는 상황은 경매 전체에 특히 큰 영향을 준다. 그래서 저자들은 서로 다른 확장성과 가용성 요구를 고려해 입력 컴포넌트를 분리한다.[^11]

![진행자 입찰 입력을 분리하고 입찰 정보를 통합한 경매 구조](/assets/images/sw/software-architecture-2e-fig-8-17.webp)

*Figure 8-17. 경매 진행자 입력을 분리한 수정 컴포넌트. 출처: Mark Richards·Neal Ford, Fundamentals of Software Architecture, 2판, 인쇄 128쪽.*

수정안에서 Auctioneer Capture는 진행자의 입찰을 받고 Bid Streamer와 Bid Tracker에 정보를 전달한다. Bid Tracker는 진행자의 단일 흐름과 여러 입찰자의 흐름을 모은다. 분리 후에도 기록의 일관성과 입력 순서, 연결 장애 시 처리를 실제 설계에서 다뤄야 한다. 그림만으로 이를 보장할 수는 없다.

이 역시 최종 설계는 아니다. 계정 등록과 결제 관리 같은 요구가 밝혀지면 다시 조정해야 한다. 하나의 정답을 찾기보다 요구와 제약에 비추어 각 설계의 트레이드오프를 비교하는 것이 핵심이다.

## References

- Mark Richards and Neal Ford, [*Fundamentals of Software Architecture*, 2nd Edition](https://www.oreilly.com/library/view/fundamentals-of-software/9781098175504/), O’Reilly, 2025, Chapter 8, 인쇄 107–128쪽.

[^1]: Richards와 Ford, 8장, 인쇄 107–109쪽.
[^2]: Richards와 Ford, 8장, 인쇄 110–111쪽.
[^3]: Richards와 Ford, 8장, 인쇄 112–113쪽.
[^4]: Richards와 Ford, 8장, 인쇄 113–115쪽.
[^5]: Richards와 Ford, 8장, 인쇄 115–116쪽.
[^6]: Richards와 Ford, 8장, 인쇄 117–118쪽.
[^7]: Richards와 Ford, 8장, 인쇄 118–120쪽.
[^8]: Richards와 Ford, 8장, 인쇄 120–121쪽.
[^9]: Richards와 Ford, 8장, 인쇄 121–123쪽.
[^10]: Richards와 Ford, 8장, 인쇄 123–125쪽.
[^11]: Richards와 Ford, 8장, 인쇄 125–128쪽.
