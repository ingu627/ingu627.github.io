---
title: "데이터 중심 애플리케이션 설계 2판"
excerpt: "DDIA 2판 14개 장을 순서대로 읽고, 초판과 달라진 장 구성과 추가 주제를 확인한다."
layout: archive
permalink: categories/diapp
author_profile: true
sidebar_main: true
---

Martin Kleppmann과 Chris Riccomini의 *Designing Data-Intensive Applications* 2판을 장별 예제로 정리했다. 초판 글 12편은 **기존 주소와 최초 게시일을 유지**했으며 아래 목록은 게시일이 아니라 **2판 장 순서**다. 각 글의 게시일과 수정일을 구분해 표시하며, 기존 글은 같은 날 2판으로 개편했으므로 수정일이 같을 수 있다.

## 초판을 읽었다면 어디부터 다시 볼까?

- [1장: 데이터 시스템 아키텍처의 트레이드오프](/diapp/ddia-architecture-trade-offs/)는 신설됐다. 운영·분석 부하에서 출발해 클라우드와 자체 호스팅, 단일 노드와 분산을 비교한다.
- [10장: 일관성과 합의](/diapp/design9/)와 [11장: 일괄 처리](/diapp/design10/)는 구성 변화가 크다. ID 생성기·논리 시계와 합의의 연결, 객체 저장소·오케스트레이션·데이터플로를 다시 읽어 볼 만하다. 2단계 커밋은 [8장: 트랜잭션](/diapp/design7/#two-phase-commit)으로 옮겨졌다. 맵리듀스는 11장에서 기초 모델로 남는다.
- 초판 마지막 장의 주제는 [13장: 스트리밍 시스템의 철학](/diapp/design12/)과 [14장: 옳은 일 하기](/diapp/ddia-doing-the-right-thing/)로 나뉘었다. GraphQL과 데이터프레임은 [3장](/diapp/design2/), 벡터 검색은 [4장](/diapp/design3/), 내구성 있는 실행은 [5장](/diapp/design4/), 로컬 우선 동기화는 [6장](/diapp/design5/), 정형 기법과 결함 검증은 [9장](/diapp/design8/)에서 다룬다.

한국어판은 1판 3부 12장·608쪽에서 2판 부 구분 없는 14장·688쪽으로 바뀌었고, Chris Riccomini가 공동 저자로 합류했다. 위키북스의 한국어 표기도 **파티셔닝 → 샤딩**, **질의 → 쿼리**, **선형성 → 선형화성**, **펜싱 토큰 → 퇴치 토큰**으로 달라졌다. 자세한 내용은 [위키북스의 1·2판 비교](https://blog.naver.com/wikibooks/224500861633), [한국어 2판 안내](https://wikibook.co.kr/ddia-rev/), [공동 저자의 2판 소개](https://martin.kleppmann.com/2026/03/24/designing-data-intensive-applications-2e.html)를 참고한다. 글에서 2판에 인용한 쪽수는 영어판 기준이며, 초판에서 가져온 기존 그림은 캡션에 판본을 따로 표시했다.

## 2판 장별 글

{% assign posts = site.categories.diapp | sort: "ddia_chapter" %}
{% for post in posts %} {% include archive-single.html type=page.entries_layout show_date_labels=true %} {% endfor %}
