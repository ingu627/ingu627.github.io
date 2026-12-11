---
title: "운영 체제(OS)"
excerpt: "운영체제의 자원 관리와 시스템 호출부터 동기화, 입출력, 가상화 및 시스템 사례까지 정리했다."
layout: archive
permalink: categories/OS
author_profile: true
sidebar_main: true
---


*Operating System Concepts* 10판을 중심으로 운영체제의 기초와 자원 관리, 실제 시스템 사례를 정리했다. 일부 글에는 운영체제 강의 노트도 함께 담았다.

## 어디부터 읽을까?

- **기초와 요청 경로:** [1장: 운영체제와 컴퓨터 시스템의 기초](/os/os1_10th/)에서 인터럽트와 자원 관리를 살펴보고, [2장: 운영체제 구조](/os/os2_10th1/)에서 시스템 호출과 커널 서비스를 이어 읽는다.
- **공유 데이터와 진행 문제:** [6장: 동기화 도구](/os/os6_10th1/)에서 경쟁 조건과 뮤텍스·세마포어를 살펴본 뒤 [8장: 교착 상태](/os/os8_10th1/)에서 예방·회피·탐지·복구 방법을 비교한다.
- **장치와 입출력:** [12장: 입출력 시스템](/os/operating-system-concepts-ch12/)에서 파일 요청과 장치 작업, 폴링·인터럽트·DMA를 살펴본다.
- **가상화:** [18장: 가상 머신](/os/operating-system-concepts-ch18/)에서 하이퍼바이저의 자원 중재와 격리의 한계를 알아본다.
- **시스템 사례:** [20장: 리눅스 시스템](/os/operating-system-concepts-ch20/)과 [21장: Windows 10](/os/operating-system-concepts-ch21/)에서 프로세스, 파일 시스템과 접근 권한을 실제 시스템의 구조에 연결한다.

리눅스 글은 교재에 실린 Linux 4.12까지, Windows 글은 Windows 10을 기준으로 한다. 현재 제품의 설정과 구현은 별도로 확인해야 한다.

## 카테고리 글

{% assign posts = site.categories.OS %}
{% for post in posts %} {% include archive-single.html type=page.entries_layout %} {% endfor %}
