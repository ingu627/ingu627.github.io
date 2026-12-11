---
title: "소프트웨어(SW)"
excerpt: "소프트웨어 아키텍처의 개념과 모듈 경계, 구조 선택 및 팀 협업을 살펴본다."
layout: archive
permalink: categories/sw
author_profile: true
sidebar_main: true
---

Mark Richards와 Neal Ford의 *Fundamentals of Software Architecture* 2판을 공부하며 정리했다. 아키텍처의 구조와 특성부터 모듈을 나누는 기준, 스타일 선택과 개발팀의 협업까지 살펴본다.

## 어디부터 읽을까?

- **아키텍처의 범위와 판단:** [1장: 아키텍처의 정의와 아키텍트의 역할](/sw/fundamentals-of-software-architecture-1/)에서 구조·특성·컴포넌트·결정의 관계와 트레이드오프를 살펴본다.
- **모듈과 분할:** [3장: 모듈성과 결합](/sw/fundamentals-of-software-architecture-3/)에서 응집도와 결합도를 보고, [9장: 스타일과 분할의 트레이드오프](/sw/fundamentals-of-software-architecture-9/)에서 기술과 도메인 기준의 분할을 비교한다.
- **구조 선택:** [10장: 계층형](/sw/fundamentals-of-software-architecture-10/), [11장: 모듈러 모놀리스](/sw/fundamentals-of-software-architecture-11/), [14장: 서비스 기반](/sw/fundamentals-of-software-architecture-14/)을 읽으며 배포 단위와 통신·데이터 경계를 비교한다.
- **설계와 구현 사이의 협업:** [24장: 효과적인 개발팀 만들기](/sw/fundamentals-of-software-architecture-24/)에서 팀의 자율성과 아키텍트의 참여, 체크리스트와 설계 원칙을 살펴본다.

## 카테고리 글

{% assign posts = site.categories.sw %}
{% for post in posts %} {% include archive-single.html type=page.entries_layout %} {% endfor %}
