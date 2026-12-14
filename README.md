# finalproject

This project asks how much the answer to a causal question in public health
depends on the method used. The first part uses NHANES 2009-2012 to ask
whether current smoking, compared with never smoking, lowers body mass index
(BMI) among US adults aged 20 to 80. Former smokers are excluded because
quitting can itself change weight, and the analysis adjusts for age, sex,
race/ethnicity, education, income-to-poverty ratio and survey cycle. Because
age and income may relate to smoking and BMI in non-linear ways, the main
estimate comes from a regression with smooth terms for age and income, and
machine learning models (k-nearest neighbors and random forests, compared by
cross-validation) check whether a linear adjustment is enough. If time
permits, double machine learning and a causal forest will be tried as
extensions.

The second part combines the RAND State Firearm Law Database with CDC/NCHS
age-adjusted firearm death rates to ask whether adopting a permitless carry
law changed a state's firearm death rate. The data cover the 50 states and
D.C. from 2014 to 2024, and 23 states adopted such a law between 2016 and
2024. The main analysis is a regression with state and year fixed effects,
with an event study to check whether adopting and non-adopting states
followed similar trends before adoption. Because states adopted in different
years, each group of states that adopted in the same year is also compared
with states that had not yet adopted. The key limitation is that adopting
states may differ from other states in ways that change over time. See the
[project proposal](https://kaijiezhang0831.github.io/finalproject/articles/proposal.html)
for details.

<p align="center">
  <img src="man/figures/bmi_smoking_age.png" width="49%" alt="Mean BMI of current and never smokers by age group">
  <img src="man/figures/firearm_rate_by_adoption.png" width="49%" alt="Firearm death rates by permitless carry adoption">
</p>

*Left: mean BMI (with 95% confidence intervals) of current and never smokers
by age group, NHANES 2009-2012 adults, unweighted. Right: average
age-adjusted firearm death rate by year for states that adopted a permitless
carry law in 2016-2024 and states that had not adopted one by 2024; states
that adopted before 2014 are not shown.*

## Data sources

- [NHANES R package](https://cran.r-project.org/package=NHANES) and the
  [National Health and Nutrition Examination Survey](https://www.cdc.gov/nchs/nhanes/) (CDC/NCHS)
- [RAND State Firearm Law Database](https://www.rand.org/pubs/tools/TLA243-2-v4.html)
- [CDC firearm mortality by state](https://www.cdc.gov/nchs/state-stats/deaths/firearms.html)
