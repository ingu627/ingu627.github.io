---
title: "분산시스템(Distributed System)"
excerpt: "분산 시스템의 설계 목표와 실행 환경, 이름 해석, 장애 내성 및 보안을 살펴본다."
layout: archive
permalink: categories/DS
author_profile: true
sidebar_main: true
---


Maarten van Steen과 Andrew S. Tanenbaum의 *Distributed Systems* 4판 버전 4.01을 참고한 글을 중심으로, 여러 컴퓨터가 함께 서비스를 제공할 때 필요한 설계 선택을 정리했다. 자원 공유와 확장성부터 부분 장애와 보안까지 다룬다.

## 어디부터 읽을까?

- **설계의 출발점:** [1장: 분산 시스템 입문](/ds/Distributed_Systems1/)에서 분산과 탈중앙의 차이, 투명성과 확장성의 비용, 네트워크에 관한 잘못된 가정을 짚는다.
- **실행과 격리:** [3장: 스레드부터 코드 이동까지](/ds/Distributed_Systems3/)에서 공유 자원의 동시 접근과 가상 머신·컨테이너의 격리 경계를 살펴본다.
- **이름으로 자원 찾기:** [6장: Naming](/ds/distributed-systems-6/)에서 이름·식별자·주소를 구분하고 DHT와 DNS가 대상을 찾는 방식을 알아본다.
- **장애에 대비하기:** [8장: 장애 내성](/ds/distributed-systems-8/)에서 부분 장애와 복제·합의, 통신과 복구가 서비스에 미치는 영향을 살펴본다.
- **접근과 신뢰 보호:** [9장: 보안](/ds/distributed-systems-9/)에서 인증과 인가를 구분하고 키 관리, 권한 위임과 침입 탐지를 다룬다.

[저자의 책 소개](https://www.distributed-systems.net/index.php/books/ds4/)에서 제공하는 버전은 글에서 참고한 4.01과 다를 수 있다.

## 카테고리 글

{% assign posts = site.categories.DS %}
{% for post in posts %} {% include archive-single.html type=page.entries_layout %} {% endfor %}
