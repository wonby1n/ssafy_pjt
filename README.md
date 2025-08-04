# 📈 Netflix 주가 분석 프로젝트

본 프로젝트는 Pandas, Matplotlib 등의 라이브러리를 활용하여 Netflix 주가 데이터를 분석하고 시각화하는 Python 실습입니다.  
특히 월별 평균 종가를 계산하고, 특정 시점 이후의 가격 변동 및 상관관계를 분석합니다.

--- 

## 🛠 사용 라이브러리

```python
import pandas as pd
import matplotlib.pyplot as plt
import matplotlib.dates as mdates

📂 데이터 정보
데이터 파일: NFLX.csv

데이터 컬럼: Date, Open, High, Low, Close, Volume

날짜 범위: 2018년 ~ 최근

날짜는 문자열(string) 형식으로 제공되며, 분석을 위해 datetime 형식으로 변환함

✅ 주요 기능
1. 날짜 데이터 변환
python
복사
편집
df["Date"] = pd.to_datetime(df["Date"])
문자열 형태의 날짜를 datetime 타입으로 변환

이후 날짜 필터링 및 시각화를 가능하게 만듦


📌 학습한 개념 요약
read_csv()로 CSV 데이터 불러오기
to_datetime()으로 날짜 형식 변환
resample()로 시간 단위 집계
groupby()로 조건별 평균 계산
matplotlib.pyplot으로 라인 그래프 그리기
corr()로 변수 간의 상관관계 분석