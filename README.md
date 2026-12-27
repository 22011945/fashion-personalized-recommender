# Personalized Fashion Recommendation System

## 프로젝트 소개

고객의 구매 이력과 연령대별 상품 선호도를 활용한
패션 커머스 개인화 상품 추천 시스템입니다.

4050 고객층을 중심으로 인기도 기반 추천의 한계를
개선하기 위한 하이브리드 모델을 구현했습니다.

## 데이터셋

- H&M Personalized Fashion Recommendations
- 전체 고객: 1,371,980명
- 전체 상품: 105,542개
- 분석 구매 기록: 3,805,601건
- 최종 테스트 고객: 68,984명

## 모델

1. Popularity-based Recommendation
2. Age-based Recommendation
3. Item-based Collaborative Filtering
4. Hybrid Recommendation
5. Optimized Hybrid Recommendation

## 최적 가중치

- Collaborative Filtering: 0.6
- Age-based: 0.4
- Popularity: 0.0

## 최종 테스트 성능 개선율

| 평가 대상 | Precision@10 | Recall@10 | NDCG@10 |
| --- | ---: | ---: | ---: |
| 전체 고객 | +13.87% | +18.84% | +22.03% |
| 4050 고객 | +22.49% | +19.62% | +31.00% |
| Cold-start | +17.32% | +15.36% | +17.78% |

전체 인기도 기반 모델 대비 상대적 성능 개선율입니다.

## 성능 시각화

![Overall](results/final_all_performance.png)

![Age 40-59](results/final_4050_performance.png)

![Cold-start](results/final_coldstart_performance.png)

## 실행 방법

1. Google Colab에서 recommendation_system.ipynb 실행
2. Kaggle 데이터 이용 규칙 동의
3. Colab 보안 비밀에 KAGGLE_API_TOKEN 등록
4. 데이터 다운로드, 모델 학습 및 평가 순서대로 실행

## 기술 스택

Python, Pandas, NumPy, SciPy,
Matplotlib, Seaborn, ipywidgets, Google Colab

## 한계 및 개선 방향

- 실제 국내 패션 커머스 고객과 데이터 특성이 다를 수 있음
- 고객 성별 및 조회, 장바구니 행동 정보 부재
- 학습 기간과 평가 기간의 상품 트렌드 차이
- 실제 구매 전환율에 대한 A/B 테스트 필요

## 데이터 출처

https://www.kaggle.com/competitions/h-and-m-personalized-fashion-recommendations

원본 데이터는 저장소에 포함하지 않습니다.
