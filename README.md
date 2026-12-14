# 서울 따릉이 시간대별 대여 수요 예측

내일의 날씨 예보와 달력 정보만으로 **내일 시간대별 서울 전체 따릉이 대여 건수**를 예측하는 회귀 프로젝트입니다. 정형(tabular) 데이터에 ML을 적용했습니다.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Manjuni76/seoul-bike-demand/blob/main/bike_demand_prediction.ipynb)

## 문제 정의

- **상황:** 따릉이는 출퇴근 시간대에 대여가 몰려서 대여소마다 자전거가 부족하거나 남는 일이 반복되고, 재배치와 정비에 운영비가 많이 듭니다.
- **과제:** 날씨 예보(기온, 습도, 강수 등)와 달력 정보(시간대, 요일, 휴일)로 내일 시간대별 대여 수요를 예측합니다.
- **활용:** 피크 시간대 재배치 인력 계획, 수요가 적은 시간대의 정비 일정 계획.
- **직전 시간 대여량(lag) 변수는 쓰지 않습니다.** 예측하는 시점(전날)에는 알 수 없는 정보이기 때문입니다.
- **평가지표:** MAE(주 지표, 시간당 평균 몇 대 틀리는지), RMSE, R². 대여량이 0이거나 매우 작은 시간이 있어 MAPE는 쓰지 않습니다.
- **누수 방지:** 무작위 분할 대신 **각 월의 마지막 7일을 test**로 쓰는 날짜 블록 분할을 합니다. 하이퍼파라미터는 train 안에서 GridSearchCV(5-fold)로 튜닝합니다.

## 실행 방법

노트북은 두 개입니다.

| 노트북 | 내용 |
|---|---|
| `bike_demand_prediction.ipynb` | 프로젝트 코드: 데이터 불러오기 → 전처리 → 모델 선언 → 학습 → 평가 → 결과 저장(`results/`) |
| `make_figures.ipynb` | 발표용 그림 생성: `data/`와 `results/`를 읽어서 `figures/`에 저장 |

### Colab (권장)

**데이터는 레포의 `data/SeoulBikeData.csv`에 포함되어 있어서 따로 업로드하거나 Drive에 넣을 필요가 없습니다.**

1. 위의 **Open in Colab** 배지를 클릭합니다. (또는 Colab → 파일 → 노트북 열기 → GitHub 탭 → `Manjuni76/seoul-bike-demand` 입력 → `bike_demand_prediction.ipynb` 선택)
2. 메뉴에서 **런타임 → 모두 실행**을 누릅니다. ("Google에서 작성하지 않은 노트북" 경고가 뜨면 **무시하고 계속**을 누릅니다.)
3. 첫 번째 셀(0번)이 자동으로 다음을 처리합니다.
   - 이 레포를 `/content/seoul-bike-demand`에 `git clone`하고 그 폴더로 이동합니다.
   - Colab에 없는 패키지(`shap`)를 설치합니다.
4. 이후 셀은 상대 경로 `data/SeoulBikeData.csv`로 데이터를 읽고, 학습·평가 결과를 `results/`에 저장합니다.
5. 그림이 필요하면 [`make_figures.ipynb`](https://colab.research.google.com/github/Manjuni76/seoul-bike-demand/blob/main/make_figures.ipynb)도 같은 방법으로 **모두 실행**합니다. 레포에 올라간 `results/` 파일을 읽으므로 따로 실행해도 되고, 한글 폰트(`koreanize-matplotlib`)도 자동 설치됩니다.

> Google Drive 마운트, Kaggle/UCI API, 파일 업로드가 필요 없습니다. 노트북은 실행 중에 인터넷에서 데이터를 받지 않습니다(레포에 포함된 `data/` 파일만 읽음).
>
> 레포를 fork했다면 각 노트북 첫 셀의 `REPO_URL`을 본인 레포 주소로 바꿔주세요.

### 로컬

```bash
git clone https://github.com/Manjuni76/seoul-bike-demand.git
```

```bash
cd seoul-bike-demand
```

```bash
pip install -r requirements.txt
```

```bash
jupyter notebook
```

- `bike_demand_prediction.ipynb` → `make_figures.ipynb` 순서로 실행합니다.
- 노트북은 레포 최상위 폴더(`seoul-bike-demand/`)에서 열어야 합니다. 데이터는 상대 경로 `data/SeoulBikeData.csv`로 읽습니다. 로컬에서는 0번 셀이 아무 동작도 하지 않습니다.

### 예상 실행 시간

| 노트북 | CPU 2코어 제한 (Colab 무료 런타임과 같은 코어 수) | 로컬 PC (32코어) |
|---|---|---|
| `bike_demand_prediction.ipynb` | 약 75초 | 약 30초 |
| `make_figures.ipynb` | 약 10초 | 약 10초 |

Colab은 패키지 설치 시간이 더해져 **약 2~3분**으로 예상합니다. GPU는 필요 없습니다. 결과는 CPU 코어 수와 상관없이 같게 나오도록 고정했습니다(XGBoost 스레드 1개, `random_state=42`).

## 폴더 구조

```
seoul-bike-demand/
├── data/
│   └── SeoulBikeData.csv            # UCI 원본 그대로 (0.6MB, Latin-1 인코딩)
├── bike_demand_prediction.ipynb     # 프로젝트 코드 (불러오기 → 전처리 → 모델 → 평가)
├── make_figures.ipynb               # 발표용 그림 생성
├── figures/                         # 발표용 그림 (PNG, dpi 150)
│   ├── 01_hourly_pattern.png
│   ├── 02_monthly_demand.png
│   ├── 03_temp_vs_demand.png
│   ├── 04_rain_effect.png
│   ├── 05_model_comparison.png
│   ├── 06_pred_vs_actual.png
│   ├── 07_mae_by_hour.png
│   ├── 08_shap.png
│   └── 09_split_comparison.png
├── results/
│   ├── metrics.csv                  # 모델별 CV/test 성능, 베이스라인 대비 개선율
│   ├── error_by_hour.csv            # 시간대별 MAE
│   ├── split_comparison.csv         # 무작위 vs 날짜 블록 분할
│   ├── test_predictions.csv         # test 기간 실제값·예측값 (그림 06용)
│   ├── shap_values.csv              # SHAP 값 (그림 08용)
│   ├── shap_features.csv            # SHAP 계산에 쓴 피처 값 (그림 08용)
│   └── results_summary.md           # PPT용 핵심 수치 요약
├── requirements.txt
├── .gitattributes
├── .gitignore
└── README.md
```

## 데이터

- **출처:** UCI Machine Learning Repository, *Seoul Bike Sharing Demand* (id = 560)
  - 페이지: https://archive.ics.uci.edu/dataset/560/seoul+bike+sharing+demand
  - DOI: [10.24432/C5F62R](https://doi.org/10.24432/C5F62R)
  - 라이선스: CC BY 4.0
- **원 논문:** Sathishkumar V E, Jangwoo Park, Yongyun Cho (2020). "Using data mining techniques for bike sharing demand prediction in metropolitan city." *Computer Communications*, 153, 353–366. [doi:10.1016/j.comcom.2020.02.007](https://doi.org/10.1016/j.comcom.2020.02.007)
- **내용:** 2017-12-01 ~ 2018-11-30, 서울 전체 시간당 대여 건수 8,760행 × 14열 (날씨 9개 + 계절·휴일·운영 여부)
- **전처리:** 미운영 시간(`Functioning Day = No`) 295행 제거 → 8,465행. 이슬점 온도는 기온과 상관계수 0.914라서 제거.
- 원본 컬럼명의 `°`가 Latin-1로 저장되어 있어 UTF-8로 읽으면 에러가 납니다. 노트북에서는 `encoding="latin-1"`로 읽고 컬럼명을 짧은 영문(예: `Temperature(°C)` → `temperature`)으로 바꿉니다. 원본 파일은 수정하지 않았습니다.

## 주요 결과

**모델 성능** (test = 각 월 마지막 7일, 82일 · 1,968시간)

| 모델 | Test MAE (대/시간) | Test RMSE | Test R² | 베이스라인 대비 MAE |
|---|---|---|---|---|
| 운영 규칙 베이스라인 (시간대 × 평일/주말 평균) | 368.7 | 488.2 | 0.372 | 기준 |
| Ridge | 313.7 | 428.7 | 0.516 | −14.9% |
| Random Forest | 125.4 | 206.4 | 0.888 | −66.0% |
| **XGBoost ★ 최종** | **116.8** | **182.5** | **0.912** | **−68.3%** |

최종 모델은 test가 아니라 train의 5-fold CV MAE가 가장 낮은 모델로 골랐습니다.

![모델 비교](figures/05_model_comparison.png)

- **오차는 출퇴근 피크에 집중됩니다.** 피크(7~9시, 17~19시) MAE는 166대로 비피크(100대)의 1.7배입니다.
- **비 오는 시간**은 MAE 180대로, 평균 수요(203대)의 89%에 달합니다. 맑은 시간은 15%입니다.
- **수요 요인 Top 5 (SHAP):** 시간대, 기온, 일사량, 월, 습도
- **무작위 분할은 성능을 과대평가합니다.** 같은 모델을 무작위 80/20으로 평가하면 MAE 85대로, 날짜 블록 분할(117대)보다 오차가 27% 작게 나옵니다.

![무작위 vs 날짜 블록 분할](figures/09_split_comparison.png)

자세한 수치는 [`results/results_summary.md`](results/results_summary.md)에 있습니다.

## 한계점

- 서울 **전체 합계** 수요라서 대여소 단위 재배치 계획에는 바로 쓸 수 없습니다.
- **실제 관측 날씨**로 학습·평가했으므로, 일기예보를 넣는 실제 운영에서는 예보 오차만큼 성능이 떨어질 수 있습니다.
- **1년치 데이터**라서 연도별 추세(이용자 증가)를 반영하지 못합니다.
