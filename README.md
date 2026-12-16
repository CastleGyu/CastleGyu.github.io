<h1 align="center">사람들은 어떤 장르의 음악을 듣고 있을까?<br><br></h1><p align="right">최성규</p>

음악에는 아주 다양한 장르가 있다. 평소에 나도 노래 듣는 것을 아주 좋아한다. 내 음악 취향을 말해보자면 사실 가리지 않고 다 듣는 편이다. 내가 중요시 여기는 것은 비트와 가수의 톤, 운율같은 것을 중요시한다. 즉, 음악을 듣는데 "아 이거 뭔가 확 온다" 이런 느낌이 든다면 그 노래가 힙합이든, 발라드든, 트로트든, J-Pop이든 상관없이 플레이리스트에 넣어 거의 질릴 때까지 반복해서 듣는다. 한마디로 노래 취향이 짬뽕이라고 할 수 있겠다. 대중교통을 타거나 거리만 걸어도 요즘에는 대부분의 사람들이 귀에 이어폰을 끼고 있는 걸 볼 수 있다. 그 많은 사람들이 다 노래를 듣고 있겠지...라는 생각을 하던 와중 사람들은 어떤 노래를 듣고 다닐까 궁금해졌다. 그래서 음악 장르 선호도에 대한 데이터를 구해서 연령별로 또는 성별에 따라 음악 취향이 어떤지, 혹은 시대에 따라 또 다를지 분석해보기로 했다.

이 프로젝트에서 연령대, 성별에 따라 혹은 시대에 따라 사람들이 어떤 음악을 많이 듣는지 한번 알아보자

---

<h3 align="center">데이터 가져오기</h3>

우선 연령대, 성별별 데이터가 필요했다. 처음에는 멜론이나 유튜브 뮤직같은 스트리밍 사이트에서 데이터를 퍼오려고 했으나 단순 곡명, 장르만 얻을 수 있을 뿐 내가 원하는 범주의 데이터는 없었다. 그래서 데이터를 찾던 중 한국콘텐츠진흥원(KOCCA)에서 데이터를 발견할 수 있었다. KOCCA에서 발간한 보고서 2010~2025 음악산업백서라는 보고서에서 직접 전 국민을 대상으로 조사한 음악 선호도 데이터를 발견할 수 있었다. 그래서 이 데이터를 이용해보도록 하겠다.

아래는 2019 음악산업백서 보고서 내용 중 즐겨 듣는 음악 장르에 대한 조사 결과를 캡처해온 이미지이다
<img width="871" height="489" alt="2019 복수" src="https://github.com/user-attachments/assets/a7cea912-5f4c-4d01-9eac-a2f1de075e62" />

출처 : KOCCA 2019 음악산업백서 내용 중

이 이미지를 AI에게 CSV 파일로 변환해 달라고 부탁하면 데이터를 만들어준다.
<img width="562" height="373" alt="캡처" src="https://github.com/user-attachments/assets/1d608341-159b-4541-b422-1dbc1cd8f770" />

이런 방식으로 2010년대와 2020년대 데이터를 대표로 5년씩 뽑아 활용해보도록 하겠다.

*2021-2024는 1,2 순위 중복 응답이고 2010-2015는 전체 중복 응답이기 때문에 2021-2025와 2010-2020을 나눠서 진행하겠음

---

<h3 align="center">사전준비 작업</h3>

```
# 그래프에 적용할 한글 폰트 다운로드
!sudo apt-get install -y fonts-nanum
!sudo fc-cache -fv
!rm ~/.cache/matplotlib -rf
```
```
from google.colab import drive
from IPython.display import display
import pandas as pd
import matplotlib.pyplot as plt
import numpy as np

# 한글 폰트 그래프에 적용
plt.rc('font', family='NanumBarunGothic') 
plt.rcParams['axes.unicode_minus'] = False

drive.mount('/content/drive')

# CSV 데이터 파일 각각 데이터프레임에 저장
df_24 = pd.read_csv('/content/drive/MyDrive/music/genre_2024.csv')
df_23 = pd.read_csv('/content/drive/MyDrive/music/genre_2023.csv')
df_22 = pd.read_csv('/content/drive/MyDrive/music/genre_2022.csv')
df_21 = pd.read_csv('/content/drive/MyDrive/music/genre_2021.csv')
df_20 = pd.read_csv('/content/drive/MyDrive/music/genre_2020.csv')
```
