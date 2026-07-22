# Ilia Ekhlakov

Senior Data Scientist. Causal inference, predictive modeling, production ML systems.
I build reproducible causal-inference and benchmarking projects, and write up where each method holds and where it breaks on real data.

## Selected work

### Causal inference

- [hybrid-causal-inference](https://github.com/firefly1248/hybrid-causal-inference) - effect of hybrid powertrains on fuel use from ~50k EPA vehicles. Nine estimators (AIPW, DML with CatBoost, IPW, overlap weights, within-model twins) agree on -0.85 to -0.90 gal/100mi (about -17%), and it holds under placebo, negative-control, and E-value checks.
- [causal-inference-for-llm-rollouts](https://github.com/firefly1248/causal-inference-for-llm-rollouts) - causal inference for staged and opt-in LLM rollouts. Synthetic control, difference-in-differences, propensity scores, regression discontinuity, and cluster randomization, each taken from a naive baseline to clustered standard errors, placebo tests, and sensitivity checks.
- [twfe_dml_demo_with_tuning](https://github.com/firefly1248/twfe_dml_demo_with_tuning) - TWFE plus Double Machine Learning on a synthetic 240k-row panel. Recovers the true effect (theta = 1.0) only after the quadratic basis is built before entity demeaning; Optuna tunes the nuisance models under R-loss and DR-loss.

### Benchmarks

- [SmallDataBenchmarks](https://github.com/firefly1248/SmallDataBenchmarks) - 13 models across 146 datasets, PR AUC, Optuna TPE tuning. TabICL takes rank-1 on 48% of datasets and beats the per-dataset GBM oracle on 72%; CatBoost drops from 18% to 5.6% rank-1.
- [criteo-uplift-modeling](https://github.com/firefly1248/criteo-uplift-modeling) - uplift benchmark on the Criteo dataset (~14M rows). Meta-learners (S/T/X/R/DR), causal forests, DML, and DragonNet, ranked by bootstrap Qini tiers and ERUPT policy value, with Optuna DR-loss tuning and conformal intervals for individual treatment effects.
- [DML_Auto_vs_CatBoost](https://github.com/firefly1248/DML_Auto_vs_CatBoost) - does CatBoost beat EconML's auto first stage for CATE in DML? Same CausalForestDML second stage across 13 datasets, paired Wilcoxon: auto wins PEHE on 7 of 13, tuned CatBoost wins on smooth DGPs and linear-ATE bias.

### Applied ML

- [fraud-detection_demo_with_calibration](https://github.com/firefly1248/fraud-detection_demo_with_calibration) - calibrated binary classifier for fraud. Venn-ABERS conformal prediction (IVAP and CVAP) for probability intervals with validity guarantees, LightGBM tuned with Optuna under temporal CV, and leakage-safe time-windowed target encoding.

## Stack

Python, scikit-learn, CatBoost, LightGBM, XGBoost. EconML, causalml, DoubleML, and statsmodels for causal work. Optuna for tuning; conformal prediction and Venn-ABERS for calibration; uv for environments.

## Writing and mentoring

AI/ML Engineering mentor on ADPList, listed three quarters in a row: [Top 100 in Dec 2025](https://adplist.org/community-certifications/top100-dec-2025-ai-ml-engineering-c02cbd), then [Top 50 in Mar 2026](https://adplist.org/community-certifications/top50-mar-2026-ai-ml-engineering-c02cbd) and [Top 50 in Jun 2026](https://adplist.org/community-certifications/top50-jun-2026-ai-ml-engineering-c02cbd).
Each project above ships a written analysis: the methods used, the metrics, and where the approach breaks.

## Contact

LinkedIn: https://www.linkedin.com/in/ilia-ekhlakov/
