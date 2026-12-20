# Dietary-Supplement Survey — Exploratory Statistical Analysis Dashboard (N=155)

[Open the interactive dashboard](https://sjheo125.github.io/supplement-survey-stat-analysis/) · English / 한국어 toggle at the top right

[Open the consumer survey dashboard](https://sjheo125.github.io/supplement-survey-stat-analysis/survey.html) (Korean)

Companion dashboard to a business-anthropology ("Thick Data") course project on multivitamin purchase behaviour. It re-analyses an anonymous consumer survey of **155 respondents (137 supplement consumers, 89 multivitamin consumers)** collected by Marketing Management Team 2. The survey is a convenience sample, so every result is an **exploratory tendency** — not a population estimate or a causal claim.

## Ten dashboard views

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

- **Age differences hold up best.** Respondents aged 50+ were less likely to take supplements irregularly (OR 0.18) and to buy mainly online (OR 0.27) after adjusting for sex and other characteristics; irregular consumers took fewer types (9.5% vs 43.2% taking 4+), spent less and scored lower on label comparison.
- **Attitudes centre on ingredients and evidence.** Ingredient information, efficacy evidence and label comparison form one factor (α = 0.68) and the hub of the attitude network.
- **No clear supplement pairing.** Of 45 supplement pairs, 4 reach p < 0.05 and only 1 survives FDR correction.
- **K-means clusters are not customer types.** Separation is weak (k=4 silhouette 0.12) and unstable under resampling (ARI 0.34).
- **Logistic models explain associated factors, not individuals** (AUC 0.66; cross-validated 0.58).

## Not performed

Discriminant analysis (circular with clustering; small groups; overlaps with logistic regression) and conjoint analysis (the survey has no attribute-profile design).

## Data and interpretation

The dashboard contains aggregated results only (tables and statistics). The de-identified respondent-level data set and analysis code are not published in this repository. Survey quotation and publication were approved. Results depend on the sampling, item wording and exclusion rules described in each tab; "not significant" does not mean "no difference" for small groups (e.g. 18 non-consumers, 37 aged 50+).

## Technical note

Single-file HTML. Charts use Chart.js and network graphs use vis-network, both loaded from a CDN, so an internet connection is required.

---

# 한국어 요약

경영인류학(Thick Data) 과제의 일부로, 마케팅관리 2조 건강기능식품 설문(N=155)을 다시 분석한 **한국어·영어 전환형 인터랙티브 대시보드**입니다. 위의 "Open the interactive dashboard" 링크로 열 수 있습니다. 편의표집 설문이므로 모든 결과는 **탐색적 경향**이며 인과나 모집단 추정이 아닙니다.

- 분석 9종: 상관, 요인, 신뢰도, 군집, 로지스틱 회귀, 최적화 척도법(MCA), 다차원 척도법, 네트워크, 특성분석. 각 분석에 n·방법 선택 이유·채택하지 않은 대안·결과·한계를 표시합니다.
- 핵심: 연령 차이가 가장 안정적(50대 이상은 비정기 섭취·온라인몰 주구매가 적음), 태도는 원료·성분–효능 근거–성분표 비교 축, 뚜렷한 품목 조합 없음, 군집 4개는 고객 유형으로 말할 수 없음.
- 진행하지 않은 분석: 판별분석, 컨조인트.
- 저장소에는 집계 결과만 있으며, 개인 응답 단위 데이터와 코드는 공개하지 않습니다.
