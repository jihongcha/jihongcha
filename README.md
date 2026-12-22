# Ji Hong Cha

**M.S. Analytics candidate, Georgia Tech | Healthcare analytics & public health**

I'm a graduate student in computational data analytics with a background in mathematics and computer science. I'm interested in applying statistical modeling, machine learning and epidemiological methods to healthcare and public health problems, with an emphasis on reproducible analysis, careful validation and responsible use of data.

## Selected projects

### [Hospital-Onset Infection Surveillance](https://github.com/jihongcha/hospital-onset-infection-surveillance)
*Graduate research · Epidemiology · Clinical analytics · Machine learning · LLMs*

Collaborative Georgia Tech CSE 8803 EPI research (Fall 2026) with Shardul Dhande, evaluating how LLM memory strategies affect next-day hospital-onset infection surveillance. I conducted the MIMIC-IV study; my partner conducted the MIMIC-III study.

- Evaluated Llama 3.2 3B and Gemma 4 31B with five memory strategies and predictive baselines, comparing discrimination, alert consistency and computational efficiency.
- Retrospective research, not a clinically validated surveillance tool. This independent portfolio copy suppresses small-group statistics in selected result tables and preserves the original collaborative paper and poster.

[My MIMIC-IV contribution](https://github.com/jihongcha/hospital-onset-infection-surveillance/tree/main/MIMIC-IV) · [Paper](https://github.com/jihongcha/hospital-onset-infection-surveillance/blob/main/docs/paper.pdf) · [Poster](https://github.com/jihongcha/hospital-onset-infection-surveillance/blob/main/docs/poster.pdf) · [Original collaborative repository](https://github.com/sharduldhande/llm-sentinels-hoi)

### [Student Academic Performance Analysis](https://github.com/jihongcha/student-academic-performance-analysis)
*Applied statistics · Observational research · Python · Group-aware validation*

Collaborative UC San Diego research project examining associations between self-reported alcohol consumption and student grades. My original contributions included exploratory analysis, predictive modeling, research ethics and interpretation. The repository also documents a later assisted methodological review.

- The follow-up analyzes 1,044 course observations, retains zero grades and uses grouped validation with fold-local preprocessing.
- Balanced linear SVM achieved **71.3% internal cross-validated balanced accuracy** without prior grades. Observational findings are not causal.

[Research report and contribution statements](https://github.com/jihongcha/student-academic-performance-analysis/blob/main/README.md) · [Methodology audit](https://github.com/jihongcha/student-academic-performance-analysis/blob/main/docs/methodology-audit.md)

### [Healthcare Translation App](https://github.com/jihongcha/nanibot1-healthcare-translation-app)
*Digital health prototype · TypeScript · Next.js · Privacy-aware design*

A student-built multilingual communication prototype exploring human review of AI-assisted translation. The sample mode uses fictional inputs without provider credentials; the optional live demonstration includes consent and server-side safeguards. This is not a validated clinical translation tool.

[Desktop preview](https://github.com/jihongcha/nanibot1-healthcare-translation-app/blob/main/docs/previews/offline-desktop.png) · [Architecture and privacy review](https://github.com/jihongcha/nanibot1-healthcare-translation-app/blob/main/docs/architecture-and-privacy.md)

### [House Price Prediction Model](https://github.com/jihongcha/House-Price-Prediction-Model)
*Predictive modeling · Python · scikit-learn · Gradient boosting*

A tabular regression project using Ames Housing data. The maintained experiment compares six model configurations and a nested ensemble with leakage-aware validation. In the documented full internal evaluation, CatBoost achieved the lowest observed pooled out-of-fold log-RMSE (**0.1250**); this is not an external test score.

[Full evaluation metrics](https://github.com/jihongcha/House-Price-Prediction-Model/blob/main/reports/full_metrics.csv) · [Validation protocol](https://github.com/jihongcha/House-Price-Prediction-Model/blob/main/docs/validation-audit.md)

### Additional engineering work

[Discord Community Bot](https://github.com/jihongcha/discord_bot) — Python application demonstrating API integration, asynchronous programming, SQLite, permission checks, configuration management and automated offline tests.

## Education

- **Georgia Institute of Technology — M.S. in Analytics**, Computational Data Analytics track (expected December 2027)
- **University of California San Diego — B.S. in Mathematics–Computer Science** (2024)

## Technical skills

| Area | Tools & methods |
| --- | --- |
| Programming and data | Python, R, SQL, pandas, NumPy |
| Statistics and machine learning | Regression, classification, exploratory analysis, cross-validation, scikit-learn, gradient boosting |
| Scientific computing | SciPy, numerical optimization, simulation, network analysis |
| Reproducibility and engineering | Jupyter, Git, GitHub Actions, testing and documentation |

## Areas of interest

Healthcare analytics, epidemiological surveillance, public health analytics and responsible applied machine learning. I am interested in analytical work that supports informed decisions and communicates uncertainty clearly.
