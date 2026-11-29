# 데이터 출처 및 소개

## 데이터 출처

- **Kaggle 데이터셋:** [Diabetes Health Indicators Dataset](https://www.kaggle.com/datasets/alexteboul/diabetes-health-indicators-dataset)
- **기반 조사:** 미국 질병통제예방센터(CDC)의 행동위험요인감시체계(Behavioral Risk Factor Surveillance System, BRFSS)
- BRFSS는 미국 성인을 대상으로 건강 위험 행동, 만성질환, 예방 서비스 이용 등에 관한 전화 설문을 매년 수집
- 데이터셋 소개 자료에 따르면 BRFSS는 1984년에 시작되었으며 매년 40만 명 이상이 설문에 참여
- Kaggle 데이터셋은 BRFSS 응답을 건강지표 분석에 사용할 수 있도록 정리해 제공

## 저장 파일

- `01_diabetes_012_health_indicators_BRFSS2015.csv`
  - 본 연구에서 사용한 2015년 당뇨 건강지표 데이터
  - 설문 응답 253,680건
  - 22개 열: 목표 변수 1개와 입력 변수 21개
  - 당뇨 상태 3개 클래스로 구성

## 데이터 구성

- **목표 변수:** `Diabetes_012`
  - `0`: 당뇨병 없음 또는 임신 중에만 당뇨병 경험
  - `1`: 당뇨병 전단계
  - `2`: 당뇨병
- **입력 변수:** 건강 및 생활습관 설문 항목 21개
  - 인구통계: 연령대, 성별, 교육 수준, 소득 수준
  - 건강 상태: BMI, 고혈압, 고콜레스테롤, 심장질환, 뇌졸중, 전반적 건강 상태
  - 생활습관·의료 이용: 흡연, 신체활동, 과일·채소 섭취, 의료보험 및 진료 관련 항목
- **클래스 분포**
  - 비당뇨(0): 213,703건 (84.24%)
  - 당뇨병 전단계(1): 4,631건 (1.83%)
  - 당뇨병(2): 35,346건 (13.93%)
- 당뇨병 전단계 클래스의 비율이 낮은 불균형 데이터

## 사용 시 참고

- 저장소의 CSV는 BRFSS 원시 설문 전체가 아니라 당뇨 상태 분류를 위해 정리된 파생 데이터
- 본 연구에서는 21개 입력 변수와 `Diabetes_012`를 사용
- 클래스 불균형을 고려해 전체 정확도와 함께 클래스별 성능 지표도 평가
- 데이터 출처와 배포 조건은 [Kaggle 데이터셋 페이지](https://www.kaggle.com/datasets/alexteboul/diabetes-health-indicators-dataset)에서 확인
