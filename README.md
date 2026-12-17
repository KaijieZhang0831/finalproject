# finalproject

This project uses two public datasets to answer two public-health questions,
and in each checks whether the answer depends on the method used. The first part uses NHANES 2009-2012 to ask
whether current smoking, compared with never smoking, lowers body mass index
(BMI) among US adults aged 20 to 80. Former smokers are excluded because
quitting can itself change weight, and the analysis adjusts for age, sex,
race/ethnicity, education, income-to-poverty ratio and survey cycle. Because
age and income may relate to smoking and BMI in non-linear ways, the main
estimate comes from a regression with smooth terms for age and income. Linear
regression, k-nearest neighbors and random forests are then compared by
cross-validation to check whether a linear adjustment is enough. A secondary
question is whether the difference is the same at all ages and in both sexes.
Double machine learning and a causal forest are included as a short
extension.

The second part combines the RAND State Firearm Law Database with CDC/NCHS
age-adjusted firearm death rates to ask whether adopting a permitless carry
law changed a state's firearm death rate. The data cover the 50 states and
D.C. from 2014 to 2024, and 23 states adopted such a law between 2016 and
2024. The main analysis is a regression with state and year fixed effects,
with an event study to check whether adopting and non-adopting states
followed similar trends before adoption. Because states adopted in different
years, each group of states that adopted in the same year is also compared
with states that had not yet adopted. The key limitation is that adopting
states may differ from other states in ways that change over time.

See the vignettes
[Smoking and body mass index in NHANES](https://kaijiezhang0831.github.io/finalproject/articles/smoking_bmi.html)
and
[Permitless carry laws and firearm mortality](https://kaijiezhang0831.github.io/finalproject/articles/permitless_carry.html)
for the analyses and findings, and the
[project proposal](https://kaijiezhang0831.github.io/finalproject/articles/proposal.html)
for the original plan.

<p align="center">
  <img src="man/figures/bmi_smoking_age.png" width="49%" alt="Mean BMI of current and never smokers by age group">
  <img src="man/figures/firearm_rate_by_adoption.png" width="49%" alt="Firearm death rates by permitless carry adoption">
</p>

*The left figure shows the mean BMI of current and never smokers by age
group, with 95% confidence intervals, for adults in NHANES 2009-2012 without
survey weights. The right figure shows the mean age-adjusted firearm death
rate by year in each group of states that adopted a permitless carry law in
the same year, in red, and in states that had not adopted one by 2024, in
grey. Shaded years have the law in force. States that adopted before 2014
are not shown.*

## Data sources

- [NHANES R package](https://cran.r-project.org/package=NHANES) and the
  [National Health and Nutrition Examination Survey](https://www.cdc.gov/nchs/nhanes/) (CDC/NCHS)
- [RAND State Firearm Law Database](https://www.rand.org/pubs/tools/TLA243-2-v4.html)
- [CDC firearm mortality by state](https://www.cdc.gov/nchs/state-stats/deaths/firearms.html)

## AI statement

#### Proposal

Although I was not very familiar with modern machine learning methods for causal inference, I was interested in using this final project as an opportunity to practice causal inference with ML. For the drafting of the proposal, I used an AI chatbot (Claude, Sonnet 5.5) to discover potential topics and interesting ideas. I reviewed the potential choices through a two-step prompting process. I first asked about common causal inference and machine learning methods and the settings in which each method applies. I then discussed whether these methods were necessary or applicable given the characteristics of each dataset. However, considering feasibility, I opted for a relatively conservative approach. I chose to make the regression methods taught in this course the primary analyses and kept the more advanced methods that I was interested in as optional extensions.

#### Others

During the development of this project, I used an AI chatbot (Claude, Sonnet 5.5) as a learning and technical support tool, primarily in two ways.

First, when I was unfamiliar with certain concepts or their specific code implementations, I asked the AI chatbot to provide practical examples of causal inference and machine learning methods, along with sample code and explanations of how the relevant functions and parameters work. Beyond causal inference, I also consulted the AI chatbot on R syntax and the implementation of data visualizations.

Second, I used the AI chatbot to better understand how to interpret analytical results, particularly how different findings should be interpreted under different circumstances. During the project, some of my experiments did not yield statistically significant or particularly informative results, which left me uncertain about my analytical approach. Therefore, I also discussed some of my findings with the AI chatbot to better understand potential reasons behind these results and assess whether I was proceeding in an appropriate direction.
