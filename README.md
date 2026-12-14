# 생존분석 기반 국가 R&D 과제 성공 예측

> 중소기업의 재무·기술 데이터로 R&D 과제의 기간별 성공 확률을 예측하는 생존분석(Survival Analysis) 모델.

| 기간 | 형태 | 수상 |
|---|---|---|
| 2023.09–11 | 2023 DMC 빅데이터 아이디어 오디션 | 우수상 |

## 문제

한국의 GDP 대비 R&D 투자 비중은 세계 최상위권이지만 사업화 성공률은 낮다. 어떤 기업이 과제를 성공적으로 마칠지, 시간이 지나면서 성공 확률이 어떻게 변하는지 알 수 있으면 투자 결정을 더 잘 내릴 수 있다.

## 결과

- Random Survival Forest 모델로 **C-index 0.653**.
- 과제 성공의 핵심 요인은 **R&D 수행 횟수**, **재무안정성** 순으로 나타났다.
- 성공 확률이 낮아지는 시점에 투자를 유치하면 성공 가능성을 높일 수 있다는 투자 전략을 제안했다.

## 접근 방법

1. **데이터 통합**: 기업 재무, R&D 과제, 특허 등 서로 다른 DB에 흩어진 데이터를 사업자번호(`BusinessNum`) 기준으로 합쳤다.
2. **피처 엔지니어링**: 재무제표에서 기업의 파산 가능성을 나타내는 Altman Z-Score를 계산해 핵심 변수로 썼다. OpenAI API로 기업 기술 자료에서 키워드를 뽑아 R&D 과제와의 '기술 연관성 점수'를 만들었다.
3. **모델링**: 시간에 따른 성공(event) 확률을 다루기 위해 생존분석을 택했다. Random Survival Forest와 부스팅 계열 모델을 C-index로 비교하고, 업종별 생존분석도 함께 봤다.

## 기술 스택

Python · pandas · NumPy · scikit-survival (Random Survival Forest) · OpenAI API · Jupyter

## 폴더 구조

```
├── rnd-project-survival-analysis.ipynb   # 전처리 → Altman Z-Score → 키워드 점수화 → 데이터 통합 → 생존분석
└── requirements.txt
```

## 실행 방법

```bash
pip install -r requirements.txt
jupyter notebook rnd-project-survival-analysis.ipynb
```

노트북은 `../Data/` 아래의 공모전 데이터를 읽는다. 데이터가 없으면 실행되지 않는다. 키워드 추출 셀은 시간과 비용이 많이 들어 기본으로 주석 처리되어 있다. 직접 돌리려면 주석을 풀고 본인의 OpenAI API 키를 넣는다.

## 데이터 & 라이선스

- 공모전 규정상 원본 데이터는 공개하지 않고 소스코드만 둔다.
- 노트북은 출력을 비운 상태다.
