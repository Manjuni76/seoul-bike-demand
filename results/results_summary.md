# 결과 요약 (PPT용)

> `bike_demand_prediction.ipynb` 실행 결과에서 자동 생성. random_state = 42.

## 1. 데이터
- 출처: UCI Machine Learning Repository, Seoul Bike Sharing Demand (id=560, DOI 10.24432/C5F62R)
- 기간: 2017-12-01 ~ 2018-11-30 (시간 단위)
- 원본: 8,760행 × 14열 (인코딩 latin-1)
- 미운영 시간(functioning_day = No) 제거: **295행** (13일에 걸쳐 있음) → **8,465행**
- 이슬점 온도: 기온과 상관계수 r = 0.914 → 제거
- 피처: 트리 모델 16개 / 선형 모델 15개 (lag 변수 없음)

## 2. 분할 방식
- **날짜 블록 분할:** 각 월의 마지막 7일 = test (12개월 모두 포함), 나머지 = train
- train **6,497행** (271일) / test **1,968행** (82일, 전체의 23.2%)
- 튜닝: RandomizedSearchCV, scoring = neg MAE, GroupKFold(groups = 날짜, 5-fold)

## 3. 모델별 성능 (test = 각 월 마지막 7일)
| 모델 | CV MAE | Test MAE | Test RMSE | Test R² | 베이스라인 대비 MAE |
|---|---|---|---|---|---|
| 운영 규칙 베이스라인 | 410.1 | 368.7 | 488.2 | 0.372 | 기준 |
| Ridge | 333.3 | 313.7 | 428.7 | 0.516 | −14.9% |
| Random Forest | 113.7 | 124.2 | 204.5 | 0.890 | −66.3% |
| XGBoost | 104.9 | 116.8 | 182.5 | 0.912 | −68.3% |
| XGBoost (log1p) ★ | 103.6 | 114.1 | 189.8 | 0.905 | −69.0% |

- 최종 모델: **XGBoost (log1p)** (CV MAE 기준 선택)
- **베이스라인 대비 MAE 개선율: 69.0%** (368.7 → 114.1대/시간)
- test 평균 대여량 718대/시간 → 최종 MAE는 평균의 15.9%
- 타깃 변환: 원본 CV MAE 104.9 vs log1p CV MAE 103.6 → log1p 선택

## 4. 시간대별 오차 (최종 모델)
- 출퇴근 피크(7~9시, 17~19시) MAE **173.1대** (평균 수요 1035대의 16.7%)
- 그 외 시간 MAE **94.4대** (평균 수요 612대의 15.4%)
- 피크 MAE = 비피크의 **1.8배**
- 시간대별 MAE 최대: 8시 (232.4대)

## 5. 날씨 조건별 오차 (최종 모델)
| 조건 | 시간 수 | 평균 수요 | MAE | MAE / 평균 수요 |
|---|---|---|---|---|
| 비 안 옴 | 1,860 | 747 | 112.6 | 15% |
| 비 옴 | 108 | 203 | 139.7 | 69% |

## 6. 무작위 분할 vs 날짜 블록 분할 (최종 모델, 같은 하이퍼파라미터)
| 평가 | 분할 방식 | MAE | R² |
|---|---|---|---|
| Test | 무작위 80/20 | 83.6 | 0.933 |
| Test | 날짜 블록 (각 월 마지막 7일) | 114.1 | 0.905 |
| Train 5-fold CV | 무작위 KFold | 82.4 | - |
| Train 5-fold CV | GroupKFold (날짜) | 103.6 | - |

- 무작위 분할의 MAE가 날짜 블록보다 test 기준 **27%**, CV 기준 **20%** 낮음 → 실제 운영 오차를 그만큼 과소평가

## 7. 수요 요인 Top 5 (SHAP 평균 |SHAP 값|, log1p 스케일)
| 순위 | 피처 | 중요도 |
|---|---|---|
| 1 | 시간대 (hour) | 0.4077 |
| 2 | 기온 (temperature) | 0.3434 |
| 3 | 월 (month) | 0.1891 |
| 4 | 습도 (humidity) | 0.1680 |
| 5 | 강수량 (rainfall) | 0.0997 |

## 8. 그림 목록 (figures/)
| 파일 | 내용 |
|---|---|
| 01_hourly_pattern.png | 시간대별 평균 대여량 (평일 vs 주말·휴일) |
| 02_monthly_demand.png | 월별 일평균 대여량 |
| 03_temp_vs_demand.png | 기온 vs 대여량 |
| 04_rain_effect.png | 강수 유무별 대여량 |
| 05_model_comparison.png | 모델별 test MAE와 베이스라인 대비 개선율 |
| 06_pred_vs_actual.png | 예측 vs 실제 (여름 1주, 겨울 1주) |
| 07_mae_by_hour.png | 시간대별 MAE (피크 강조) |
| 08_shap.png | SHAP summary plot |
| 09_split_comparison.png | 무작위 vs 날짜 블록 분할 MAE |
