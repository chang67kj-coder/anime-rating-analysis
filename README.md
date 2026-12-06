# 애니메이션 작품 특성과 평점의 관계 분석 및 머신러닝 기반 평점 예측

## 1. 프로젝트 소개
본 프로젝트는 애니메이션 작품의 특성과 이용자 평점 사이의 관계를 분석하고, 머신러닝 회귀 모델을 활용하여 작품의 평점을 추정하는 것을 목적으로 합니다.

## 2. 분석 데이터
- 데이터셋: [Anime Dataset 2025](https://huggingface.co/datasets/moviebrain01/anime-dataset-2025)
- 분석 대상: TV 시리즈 및 Movie
- 최종 분석 데이터: 7,182개 작품

## 3. 분석 내용
- 데이터 전처리 및 탐색적 데이터 분석(EDA)
- 작품 유형, 장르, 원작 유형, 제작사별 평점 비교
- 주요 변수 간 상관관계 분석
- Random Forest 및 Linear Regression 모델 성능 비교
- Permutation Importance를 활용한 변수 중요도 분석

## 4. 사용 기술
- Python
- Pandas, NumPy
- Matplotlib, Seaborn
- Scikit-learn
- Google Colab

## 5. 주요 분석 결과
개선 Random Forest 모델의 성능은 다음과 같습니다.

| 평가 지표 | 내부 테스트 | 별도 테스트 |
|---|---:|---:|
| MAE | 0.360 | 0.389 |
| RMSE | 0.503 | 0.513 |
| R² | 0.706 | 0.688 |

## 6. 실행 방법
1. 저장소에서 분석 노트북 파일을 다운로드합니다.
2. 데이터 파일을 압축 해제합니다.
3. Google Colab에 노트북과 CSV 데이터를 업로드합니다.
4. 노트북을 처음부터 순서대로 실행합니다.

## 7. 데이터 출처
moviebrain01, Anime Dataset 2025  
https://huggingface.co/datasets/moviebrain01/anime-dataset-2025
