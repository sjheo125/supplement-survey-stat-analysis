# Dietary-Supplement Survey — Exploratory Statistical Analysis Dashboard (N=155)

# 한국어 요약

경영인류학(Thick Data) 과제의 일부로, 마케팅관리 2조 건강기능식품 설문(N=155)을 분석한 대시보드 2개입니다. 편의표집 설문이므로 모든 결과는 **탐색적 경향**이며 인과나 모집단 추정이 아닙니다.

## [1. 설문 분석 대시보드 열기](https://sjheo125.github.io/supplement-survey-stat-analysis/survey.html) (한국어)

설문에서 누가 무엇을 어떻게 사고 먹는지 한눈에 보는 화면입니다. 섭취 그룹·연령대·성별·군집으로 걸러 볼 수 있습니다.

- **종합 요약**: 섭취율, 종합비타민 섭취율, 구매 채널, 전환 경험 등 주요 수치
- **코호트·채널·쇼츠 이탈**: 종합비타민과 다른 건기식 섭취자 비교, 정보원별 전환 경험, 30·40대와 60대 이상의 차이
- **제형·구독·지불 의향**: 선호 제형, 구매 형태와 구매 단위, 추가 지불 의향
- **고객 세분화**: K-평균 4개 군집의 태도·행동 비교. 통계분석에서 군집이 불안정한 것으로 나와(ARI 0.34) **참고용**이며 고객 유형으로 확정할 수 없습니다
- **말 vs 행동 괴리**: 설문 응답과 인터뷰에서 들은 이야기가 다른 지점(해석)

- 핵심(탐색적):
  - 종합비타민 섭취자의 93.3%(83/89명)가 2종 이상을 함께 먹습니다.
  - 섭취자의 구매는 온라인 계열이 73.7%, 약국이 9.5%입니다.
  - ‘효과를 못 느껴서’ 바꾼 비율은 종합비타민 섭취자 5.6%, 다른 건기식만 먹는 사람 22.9%입니다(p=0.0026).
  - 유튜브·SNS가 주 정보원인 33명의 전환 경험은 93.9%입니다. 함께 나타난 것이며 인과는 아닙니다.
  - 전문가 상담 뒤 구매 희망은 30·40대 5.3%, 60대 이상 27.8%입니다.
  - 알약·캡슐 선호가 75.5%지만 섭취자의 30.7%는 매일 먹지 않습니다.
  - 화제의 신제품을 먼저 사겠다는 응답은 9.0%, 믿는 브랜드를 다시 사겠다는 응답은 85.8%입니다.

## [2. 통계분석 대시보드 열기](https://sjheo125.github.io/supplement-survey-stat-analysis/) (한국어·영어 전환)

위 설문 결과가 통계적으로 얼마나 믿을 만한지 점검하는 화면입니다. 분석 9종마다 표본 수, 방법을 고른 이유, 채택하지 않은 대안, 결과, 한계를 함께 보여 줍니다.

- **종합·집단 비교(특성분석)**: 분석별 표본과 주요 수치, 섭취·비섭취자, 비정기·매일 섭취자, 세 연령대의 차이
- **상관·네트워크**: 문항끼리의 관계, 함께 먹는 품목과 태도의 연결망
- **요인·신뢰도**: 태도 문항이 어떤 축으로 묶이는지와 그 묶음의 일관성
- **군집·MCA·다차원 척도법**: 응답자 묶음의 안정성, 응답 범주와 품목의 위치 지도
- **로지스틱 회귀**: 비정기 섭취와 온라인몰 주구매에 함께 나타나는 요인

**핵심(탐색적):** 가장 안정적인 결과는 연령 차이입니다. 50대 이상은 다른 조건을 감안해도 비정기 섭취(오즈비 0.18)와 온라인몰 주구매(0.27)가 적었고, 비정기 섭취자는 4종 이상을 먹는 비율이 9.5%로 매일 먹는 사람(43.2%)보다 낮았습니다. 태도에서는 원료·성분, 효능 근거, 성분표 비교가 하나의 축(α=0.68)을 이뤘습니다. 반면 품목 45쌍 가운데 함께 먹는 관계가 p<0.05인 것은 4쌍, 다중검정 보정 뒤에는 1쌍뿐이어서 뚜렷한 조합은 없었습니다. 군집 4개는 다시 뽑으면 크게 흔들려(ARI 0.34) 고객 유형으로 말할 수 없고, 로지스틱 모형(AUC 0.66, 교차검증 0.58)도 개인을 예측하는 데 쓸 수 없습니다. 판별분석과 컨조인트는 진행하지 않았습니다.

## 데이터

통계분석 대시보드에는 집계 결과만 있습니다. 설문 분석 대시보드에는 필터 기능을 위해 비식별 개인 응답 155건(성별·5개 연령대 포함, 이름·연락처·직업 없음)이 들어 있습니다. 원본 엑셀과 파이썬 분석 코드는 공개하지 않습니다.

---

# English

- [Open the consumer survey dashboard](https://sjheo125.github.io/supplement-survey-stat-analysis/survey.html) (Korean) — interactive overview of the responses with filters by intake group, age, sex and cluster: summary figures, cohort and channel comparison, product form / subscription / willingness to pay, four K-means segments (reference only, unstable), and gaps between survey answers and interview accounts.
- [Open the statistical analysis dashboard](https://sjheo125.github.io/supplement-survey-stat-analysis/) · English / 한국어 toggle at the top right

Companion dashboard to a business-anthropology ("Thick Data") course project on multivitamin purchase behaviour. It re-analyses an anonymous consumer survey of **155 respondents (137 supplement consumers, 89 multivitamin consumers)** collected by Marketing Management Team 2. The survey is a convenience sample, so every result is an **exploratory tendency** — not a population estimate or a causal claim.

## Consumer survey dashboard: five views

Filters for intake group, age, sex and cluster sit above the tabs; summary figures and charts recalculate, while some explanatory text and comparison tables are fixed.

1. **Overview** — summary cards, cross-check against the interviews, attitude ranking (5-point items) and sample profile.
2. **Cohort, channel and short-video switching** — co-consumption, multivitamin vs other-supplement consumers, switching by main information source, ages 30–49 vs 60+, purchase channels and health concerns by sex.
3. **Form, subscription and willingness to pay** — preferred product form, importance of ease of intake, purchase model and unit, willingness to pay, and attitudes to new products.
4. **Customer segments** — four K-means clusters with a positioning map, radar chart and comparison table. Reference only: the clusters are unstable (see the statistical analysis dashboard).
5. **What people say vs what they do** — four gaps between survey answers and interview accounts (interpretation, not a test).

## Statistical analysis dashboard: ten views

1. **Overview** — summary, KPI bar, and the sample behind each analysis.
2. **Correlation** (n=155) — Spearman ρ heatmap with FDR filter and |ρ| slider.
3. **Factor analysis** (n=155) — loadings by factor, scree plot with parallel analysis.
4. **Reliability** (n=155) — Cronbach's α with bootstrap intervals.
5. **Cluster analysis** (n=155) — K-means k=2–6, silhouette and bootstrap stability (ARI), cluster profiles.
6. **Logistic regression** (n=137) — odds-ratio forest plots for irregular intake and online-mall main channel.
7. **Optimal scaling / MCA** (n=137) — category map with selectable dimensions.
8. **Multidimensional scaling** (n=137) — supplement co-consumption map.
9. **Network analysis** (n=137 / 155) — co-consumption and attitude partial-correlation networks with adjustable thresholds.
10. **Characteristic (group profile) analysis** — consumers vs non-consumers, irregular vs daily, three age bands, with FDR correction.

Each analysis states its **n, why the method was chosen, alternatives not adopted, results, and limitations**. Tables can be sorted and filtered.

## Headline findings (exploratory)

### Consumer survey dashboard

- **Multivitamins are rarely taken alone.** 93.3% of multivitamin consumers (83 of 89) take two or more kinds of supplement.
- **Buying is mostly online.** Online-based channels account for 73.7% of consumers' main purchases, pharmacies for 9.5%.
- **Reasons for switching differ.** 5.6% of multivitamin consumers had switched because they felt no effect, against 22.9% of those taking only other supplements (p = 0.0026).
- **Information source goes with switching.** 93.9% of the 33 who rely mainly on YouTube/social media had switched before. This is an association, not a cause.
- **Ages differ.** A wish to buy after professional advice was reported by 5.3% of those aged 30–49 and 27.8% of those 60+.
- **Liking pills is not daily intake.** 75.5% prefer tablets or capsules, yet 30.7% of consumers do not take supplements every day.
- **Buyers are cautious.** 9.0% would try a much-talked-about new product first, while 85.8% would keep buying a brand they trust.

### Statistical analysis dashboard

- **Age differences hold up best.** Respondents aged 50+ were less likely to take supplements irregularly (OR 0.18) and to buy mainly online (OR 0.27) after adjusting for sex and other characteristics; irregular consumers took fewer types (9.5% vs 43.2% taking 4+), spent less and scored lower on label comparison.
- **Attitudes centre on ingredients and evidence.** Ingredient information, efficacy evidence and label comparison form one factor (α = 0.68) and the hub of the attitude network.
- **No clear supplement pairing.** Of 45 supplement pairs, 4 reach p < 0.05 and only 1 survives FDR correction.
- **K-means clusters are not customer types.** Separation is weak (k=4 silhouette 0.12) and unstable under resampling (ARI 0.34).
- **Logistic models explain associated factors, not individuals** (AUC 0.66; cross-validated 0.58).

## Not performed

Discriminant analysis (circular with clustering; small groups; overlaps with logistic regression) and conjoint analysis (the survey has no attribute-profile design).

## Data and interpretation

The statistical analysis dashboard contains aggregated results only. The consumer survey dashboard (`survey.html`) embeds de-identified respondent-level answers (155 rows, including sex and five age bands; no names, contacts or occupation) so that its filters work. The original spreadsheet and the Python analysis code are not published in this repository. Survey quotation and publication were approved. Results depend on the sampling, item wording and exclusion rules described in each tab; "not significant" does not mean "no difference" for small groups (e.g. 18 non-consumers, 37 aged 50+).

## Technical note

Single-file HTML. Charts use Chart.js and network graphs use vis-network, both loaded from a CDN, so an internet connection is required.
