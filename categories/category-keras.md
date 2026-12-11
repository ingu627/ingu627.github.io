---
title: "케라스 창시자에게 배우는 딥러닝"
excerpt: "케라스 창시자에게 배우는 딥러닝의 신경망 기초와 이미지·텍스트·생성 모델을 정리했다."
layout: archive
permalink: categories/keras
author_profile: true
sidebar_main: true
---


*케라스 창시자에게 배우는 딥러닝*을 공부하며 요약하고 관련 내용을 정리한 글이다. 신경망의 수학적 기초부터 모델 평가, 이미지와 텍스트를 다루는 예제까지 살펴본다.

## 어디부터 읽을까?

- **딥러닝을 처음 접한다면:** [1장: 딥러닝이란 무엇인가](/keras/keras_ch1_org/)에서 인공지능·머신러닝·딥러닝의 관계를 보고, [2장: 신경망의 수학적 구성 요소](/keras/keras_ch2_org/)에서 텐서와 역전파를 살펴본다.
- **모델 평가와 과대적합:** [4장: 머신러닝의 기본 요소](/keras/keras_ch4_org/)에서 훈련·검증·테스트 데이터 분리, 교차 검증과 규제 방법을 정리한다.
- **이미지 분류:** [5장: 컴퓨터 비전을 위한 딥러닝](/keras/keras_ch5_org/)에서 합성곱 신경망과 데이터 증식, 사전 훈련된 모델의 특성 추출과 미세 조정을 다룬다.
- **텍스트와 시퀀스:** [6장: 텍스트와 시퀀스를 위한 딥러닝](/keras/keras_ch6_org/)에서 원-핫 인코딩과 단어 임베딩을 알아보고 RNN과 LSTM으로 이어 간다.
- **새로운 결과 생성:** [8장: 생성 모델을 위한 딥러닝](/keras/keras_ch8_org_1/)에서 LSTM 텍스트 생성과 이미지 스타일 변환 예제를 살펴본다.

실습 코드는 [예제 노트북 저장소](https://github.com/ingu627/deep-learning-with-python-notebooks)에서 확인할 수 있다. 실행 전에는 예제의 케라스·텐서플로 환경과 설치된 버전을 비교한다.

## 카테고리 글

{% assign posts = site.categories.keras %}
{% for post in posts %} {% include archive-single.html type=page.entries_layout %} {% endfor %}
