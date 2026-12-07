# 논문 원문
- 정덕재 (2026) "과업의 반복성과 AI 노출이 고용에 미치는 인지 수준별 이질적 영향: 생성형 AI 확산기를 중심으로", 노동경제논집, 제49권 제4호.

# 파일 다운로드 방법
- 데이터 및 코드
  - [https://HOME-7k2m.synology.me:5001/d/s/19yEBGUrbbWoNQ3TU4PgEsYkyeXuQno7/AkVVFe-9sw1HyRgbwiS_26gwPGPAML3A-_7tAO-9dhQ0](https://HOME-7k2m.synology.me:5001/d/s/19yEBGUrbbWoNQ3TU4PgEsYkyeXuQno7/AkVVFe-9sw1HyRgbwiS_26gwPGPAML3A-_7tAO-9dhQ0)

# STATA 코드 실행
- main.do 파일 실행
- 실행 전 main.do 7행의 global path 를 내려받은 폴더 경로로 바꿀 것
- 용량 때문에 이 저장소에 올리지 못한 원자료는 위 링크에서 받아 같은 폴더에 둘 것
- 별도 설정 파일 없이 이 저장소만으로 실행됨

# 1. 코드

- main.do
  - 자료 구축부터 추정, 그림 산출까지 한 파일에서 실행함
  - 아래 절로 나뉘며 절마다 `// #sr` 표시가 붙어 있음

| 절 | 산출물 |
|---|---|
| Data generation | O\*NET 과업 자료에 과업점수를 결합하고 직업분류를 연계하여 직업·월 패널을 만듦 |
| Transition value check | 직업 유지율 변수의 결측과 이상값을 확인함 |
| TWFE DiD 전처리 | 처치 강도를 생성하고 추정 표본을 확정함 |
| TWFE DiD 추세제거 | 1단계에서 직업별 추세를 제거하고 2단계에서 연속 처치 이중차분을 추정함. 인지 집단별 사건연구 그림을 산출함 |
| TWFE DiD 추세제거 (CASE B robustness) | 같은 추정을 wild cluster bootstrap 으로 다시 수행함 |
| Graph1 · Graph3 · Graph4 | AI 노출지수와 두 과업점수의 산점도를 산출함 |
| Table Walo | 기존 연구의 반복성 지수와 본 연구 점수의 상관을 계산함 |

- 실행 환경
  - main.do 첫머리에서 Stata 설정을 직접 지정하므로 별도 설정 파일이 필요 없음
  - 비내장 명령은 rangestat 하나만 사용함. 설치되어 있지 않으면 첫머리에서 ssc install로 받음
  - 설치 단계에서만 인터넷 연결이 필요함

## 1-2. 재심사 대응 과정에서 추가한 코드

- did_engine_ctrl.do
  - 2단계 연속 처치 이중차분 추정 엔진임. `did_run` 명령을 정의함
  - 인지 집단, 반복성 칸, 처치변수, 종속변수 척도, 추세 차수, 팬데믹 처리, 제외 대분류를 인자로 지정함
  - 본문과 부록의 사건연구 계수와 그림이 모두 이 엔진에서 나옴

- run_baseline.do
  - 위 엔진을 불러 본문 기준선(인지 집단별 이중차분)을 재현함
  - 인자를 바꾸는 방법을 주석으로 정리해 둠

- runme_ch1_desc.do
  - 추정표본의 직업군 수, 두 과업점수의 분포, 네 과업조합 구성을 산출함

- ch1_table2_regsample.do
  - 점수 분포표를 추정표본 444개 기준으로, 분위수를 한 규칙으로 다시 산출함

- redraw_reg442.do
  - 반복성 상·하위 집단의 실제 고용 추이와 추세 제거 후 추이 그림 넉 장을 산출함
  - 과업조합별 고용 추이 그림 한 장도 함께 산출함

- occ_composition_by_soc2.do
  - 추정표본 444개를 인지 집단과 반복성으로 넷으로 나눈 뒤, 각 부분이 어느 SOC 두 자리 대분류에서 오는지 산출함
  - 대분류별 직업군 수, 2022년 연평균 고용, 그 부분 안의 고용 비중을 냄
  - 결과를 occ_composition_by_soc2.csv로 내보냄
  - 표본을 만드는 순서가 결과를 바꾸므로 ch1_table2_regsample.do와 같은 순서를 씀. 인지로 먼저 가르고, 2023년 1월 행이 있는 직업만 남기고, 그 뒤에 반복성이 관측되는 직업만 남김
  - 한 직업군에 여러 대분류가 걸리면 가장 많은 대분류를 대표로 삼음. 동수이면 번호가 낮은 쪽을 씀
  - 저인지 144개와 고인지 300개가 나오지 않으면 그 자리에서 멈춤

- redraw_graph2.do
  - SOC 두 자리 대분류의 반복·인지 과업점수 산점도(본문 그림 2)를 산출함
  - 가로축은 값이 클수록 정형적인 방향으로 뒤집어 씀. main.do가 저장하는 과업 수준 파일은 뒤집기 전 값이므로 여기서 1에서 빼 맞춤
  - 네 사분면 가운데 반복과 인지가 모두 0.5 이상인 영역에 대분류가 셋 들어오지 않으면 그 자리에서 멈춤
  - 대분류 이름은 한국어로 붙이고, 이름표 스물두 개의 자리를 하나씩 지정해 겹치지 않게 함
  - Graph2_redrawn.png와 Graph2_redrawn.eps를 산출함

## 1-3. 두 과업점수를 두 모델 평균으로 바꾸면서 추가한 코드

- 자료 구축
  - build_avg_data.do
    - 두 과업점수를 GPT-4와 Claude 3 Opus의 평균으로 둔 회귀 자료(CPS_transition4_avg.dta)를 만듦
    - 만들기 전에 재구성한 값이 읽어들인 자료의 점수 열을 되살리는지 확인하고, 되살리지 못하면 그 자리에서 멈춤
  - build_w2_dataset.do
    - 핵심 과업 가중치를 5:1 대신 2:1로 둔 자료(CPS_transition4_w2.dta)를 만듦
    - 패널 전체를 다시 만들지 않고 점수 두 열만 바꿔 끼우며, 표본 경계가 달라지면 멈춤
  - build_avg_w2.do
    - 위 2:1 자료를 두 모델 평균으로 바꾼 자료(CPS_transition4_w2_avg.dta)를 만듦
  - build_noit_avg.do
    - 산업 기준으로 IT 부문을 뺀 고용 열을 붙인 자료(CPS_transition4_noit_avg.dta)를 만듦

- 추정 엔진
  - did_engine.do
    - 명세를 인자로 받는 2단계 이벤트 스터디 엔진임. 인지 집단, 반복성 칸, 처치변수, 종속변수 척도, 추세 차수, 팬데믹 처리를 인자로 지정함
    - did_engine_ctrl.do는 여기에 통제변수 인자를 더한 판임
  - did_engine_ts.do
    - 위 엔진에 사전기간 시작월 인자를 더한 판임. 처치 시점을 앞당겨 두는 위약 검정에 씀

- 기술통계
  - desc_avg_table2.do — 점수 분포표를 두 모델 평균 자료로 산출함
  - desc_avg_precision.do — 위 표의 열두 칸을 여섯 자리까지 내고, 반복과업점수 0.5 기준의 집단 고용 비중을 산출함
  - runme_soc2.do — 1장 기술통계를 SOC 두 자리 대분류 기준으로 다시 집계하고 대분류 이름을 붙임
  - appG_avg.do — 부록의 대분류 구성, 과업조합 네 칸, 기준기간이 열 달뿐인 직업군 수를 산출함

- 추정 실행
  - run_ch2_dropsoc.do — 전체 고용 7% 이상인 SOC 대분류를 하나씩 빼고 다시 추정하는 일곱 벌임
  - b500_avg_high.do, b500_avg_low.do — 두 모델 평균 자료로 인지 집단별 기준선을 500회 부트스트랩으로 추정함
  - b500_gpt_high.do, b500_gpt_low.do — 같은 500회를 GPT 단독 자료에 돌린 대조군임. 측정치 차이와 복제 횟수 차이를 구분하기 위한 것임
  - b500_gpt_ai_wild_high.do — AI 노출을 처치로 둔 wild cluster bootstrap 대조군임
  - b999_avg_high.do, b999_avg_low.do — 위 기준선을 999회로 다시 추정함
  - rerun_lowcog_999.do — 저인지 기준선을 999회로 다시 추정함
  - early_ai_low_avg.do — 저인지 집단의 AI 노출 추정치를 따로 산출함
  - noboot_avg_compare.do — 부트스트랩 없이 점추정만 여덟 벌 내어 두 자료 사이의 이동을 비교함

- 그림
  - redraw_from_csv.do — 추정을 다시 하지 않고 저장된 계수 csv만으로 그림을 다시 그림. 여러 벌의 y축 범위를 맞출 때 씀
  - fig56_avg.do — AI 노출지수와 두 과업점수의 과업 수준 산점도 두 장을 산출함
  - runme_routine_trend.do — 인지 집단 안에서 반복성으로 나눈 두 집단의 실제 고용 추이와 추세 제거 후 추이를 산출함
  - runme_trend3.do — 네 과업조합별 고용 추이를 구성 변화의 영향을 제거하고 산출함

- 경로 설정
  - 1-2와 1-3의 코드는 모두 현재 작업폴더를 자료·산출물 폴더로 사용함
  - Stata에서 내려받은 폴더로 cd 한 뒤 실행할 것

# 2. 데이터

## 2-1. 원자료

- Tasks2011.dta ~ Tasks2020.dta (10개)
  - O\*NET의 연도별 직업–과업 목록임. 연도마다 1.9만여 행
  - O\*NET-SOC 8자리 코드, 과업 식별번호, 과업 문장, 핵심·보조 구분(tt)을 담음

- occ_level.csv
  - Eloundou et al. (2024)이 산출한 직업 수준 AI 노출 평정 923행임
  - GPT-4 평정(dv_rating_\*)과 사람 평정(human_rating_\*)이 함께 들어 있음

- cenocc2010_edited.dta
  - 미국 센서스국의 OCC2010–SOC2010 연계표 533행임
  - O\*NET 계열 SOC 코드를 인구총조사 직업코드로 옮기는 데 사용함

- CPIAUCSL.csv, CPIAUCSL-BLS.dta
  - 미국 소비자물가지수 월별 계열임

- Walo Data_add.csv
  - 직업 74개에 대한 기존 연구의 반복성 지수 다섯 종과 고용비중·임금분위임
  - 지수는 Autor and Dorn, Acemoglu and Autor, Goos et al., Dengler and Matthes, Marcolin et al.의 것임

## 2-2. 본 연구 산출물

- routine_cognitive_scores_by_occ2010.csv
  - 본 연구가 산출한 반복과업점수와 인지과업점수를 OCC 2010 네 자리 직업 444개 수준으로 집계한 값임
  - 두 모델(GPT-4, Claude 3 Opus)이 매긴 과업 수준 점수를 평균한 값임
  - 과업 수준 점수를 핵심 과업에 다섯 배 가중치를 두어 평균한 뒤, 직업 수준에서 다시 평균하였음
  - 반복과업점수는 값이 클수록 정형적임
  - 444개는 두 과업점수와 AI 노출지수가 모두 관측되는 직업군임
  - 인코딩은 UTF-8(BOM 포함)이므로 Excel에서 바로 열림
  - main.do가 참조하지 않는 독립 파일임. 열람용이며 코드 실행에는 쓰이지 않음

- occ_composition_by_soc2.csv
  - 추정표본 444개의 SOC 두 자리 대분류 구성임. 51행이며 occ_composition_by_soc2.do가 만듦
  - 열은 인지 집단, 반복성 구분, 대분류 번호, 대분류 이름, 직업군 수, 2022년 연평균 고용, 그 부분 안의 고용 비중 일곱 개임
  - 네 부분은 저인지·비반복 6개, 저인지·반복 138개, 고인지·비반복 220개, 고인지·반복 80개임
  - 센서스 연계표에 대분류가 대응되지 않는 직업군 셋은 대분류 번호 99로 따로 둠
  - 열 이름과 값이 모두 영문과 숫자이므로 어느 로케일에서나 그대로 열림

## 2-3. 그 밖

- how_to_download.png — 전체 내려받기 화면 안내 그림임
- .gitattributes — 줄바꿈 자동 정규화 설정임

## 2-4. 이 저장소에 없는 자료

- CPS 원자료와 main.do가 만드는 중간 .dta 파일은 용량 때문에 올리지 못함
- 위 다운로드 링크에서 받아 같은 폴더에 두어야 main.do가 끝까지 실행됨
- 1-3의 강건성 검사용 자료는 링크에도 두지 않음. 이 저장소의 build_*.do가 CPS_transition4.dta에서 그대로 만들어 냄
  - 이름에 _avg가 붙은 것은 두 과업점수를 두 모델 평균으로 둔 자료임
  - 이름에 _w2가 붙은 것은 핵심 과업 가중치를 5:1 대신 2:1로 둔 강건성 검사용 자료임
  - 이름에 _noit가 붙은 것은 산업 기준으로 IT 부문을 뺀 자료임
- 과업 수준(23,825개) 점수와 판단 근거는 요청 시 제공함
- 추정 산출물(계수 csv, 그림 png·eps)은 올리지 않음. 위 코드를 돌리면 다시 만들어짐

# LLM을 사용한 반복성 및 인지 점수 구축을 위한 python 코드
- 별도 요청시 제공 (이메일)

# 연락처
- [https://www.jayjeo.com/](https://www.jayjeo.com/)
