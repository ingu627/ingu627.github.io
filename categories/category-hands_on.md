---
title: "핸즈온 머신러닝(Hands On ML)"
excerpt: "핸즈온 머신러닝 2판의 신경망, 훈련, 데이터 처리와 컴퓨터 비전 관련 글을 모았다."
layout: archive
permalink: categories/hands_on
author_profile: true
sidebar_main: true
---


*핸즈온 머신러닝* 2판에서 케라스와 텐서플로를 이용한 딥러닝 부분을 공부하며 정리했다. 퍼셉트론과 모델 구성부터 훈련, 데이터 입력, 합성곱 신경망까지 주제별로 살펴볼 수 있다.

## 어디부터 읽을까?

- **신경망의 기초와 모델 구성:** [10장: 인공 신경망 소개](/hands_on/TDL1/)에서 퍼셉트론과 역전파를 살펴보고 케라스의 시퀀셜·함수형 API로 모델을 만든다.
- **심층 신경망 훈련:** [11장: 심층 신경망 훈련하기](/hands_on/TDL2/)에서 그레이디언트 소실·폭주, 초기화, 배치 정규화와 드롭아웃을 살펴본다.
- **데이터 입력과 전처리:** [13장: 데이터 적재와 전처리](/hands_on/TDL4/)에서 텐서플로 데이터 API의 변환과 셔플링, TFRecord를 확인한다.
- **이미지와 합성곱 신경망:** [14장: 컴퓨터 비전](/hands_on/TDL5/)에서 합성곱과 풀링, ResNet 및 사전 훈련된 모델을 이용한 전이 학습을 살펴본다.

실습 코드는 [예제 저장소](https://github.com/ingu627/handson-ml2)에서 확인할 수 있다. API와 실행 결과는 라이브러리 버전에 따라 달라질 수 있으므로 예제의 환경과 설치된 버전을 함께 확인한다.

## 카테고리 글

{% assign posts = site.categories.hands_on %}
{% for post in posts %} {% include archive-single.html type=page.entries_layout %} {% endfor %}
