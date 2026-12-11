---
title: "CS231n(CNN with DL)"
excerpt: "CS231n 강의를 바탕으로 이미지 분류, 신경망 학습, 객체 검출과 시퀀스 모델을 정리했다."
layout: archive
permalink: categories/cs231n
author_profile: true
sidebar_main: true
---


스탠퍼드 대학교의 CS231n 강의를 듣고 정리한 글이다. 이미지 분류와 객체 검출 같은 컴퓨터 비전 문제뿐 아니라 PyTorch, RNN과 트랜스포머도 다룬다.

## 어디부터 읽을까?

- **이미지 분류의 출발점:** [이미지 분류와 데이터 기반 접근](/cs231n/cnn1/)에서 이미지 분류의 어려움과 kNN·선형 분류기를 살펴본다.
- **모델은 어떻게 학습할까?** [손실 함수와 최적화](/cs231n/cnn2/)에서 SVM·Softmax 손실, 정규화와 경사 하강법을 알아본다.
- **PyTorch로 계산하기:** [계산 그래프와 PyTorch](/cs231n/cnn5/)에서 텐서, 자동 미분과 신경망 모듈을 살펴본다.
- **이미지의 위치와 영역:** [객체 검출과 이미지 분할](/cs231n/cnn10/)에서 픽셀 단위 분할과 R-CNN 계열의 객체 검출을 알아본다.
- **이미지에서 문장으로:** [RNN과 이미지 캡셔닝](/cs231n/cnn8/)을 살펴본 뒤 [어텐션과 트랜스포머](/cs231n/cnn9/)에서 시퀀스 처리와 어텐션을 이어 읽을 수 있다.

## 카테고리 글

{% assign posts = site.categories.cs231n %}
{% for post in posts %} {% include archive-single.html type=page.entries_layout %} {% endfor %}
