# finalproject

This project uses two public datasets to answer two public-health questions.
The first part uses NHANES 2009-2012 to ask whether current smoking, compared
with never smoking, lowers body mass index (BMI) among US adults aged 20 to
80. The main estimate comes from a regression that adjusts for age, sex,
race/ethnicity, education, income and survey cycle, with smooth terms for age
and income, and machine learning models check whether a linear adjustment is
enough. After adjusting for these confounders, current smokers have a BMI
about 1.65 kg/m² lower than never smokers, with a 95% confidence interval of
1.29 to 2.01.

The second part combines the RAND State Firearm Law Database with CDC firearm
death rates for 2014-2024 to ask whether adopting a permitless carry law
changed a state's firearm death rate. Twenty-three states adopted such a law
between 2016 and 2024. The analysis compares adopting states with other
states before and after adoption, using a regression with state and year
fixed effects, an event study and comparisons by adoption year. There is no
clear change in firearm mortality after adoption, with an estimate of about
+1.2% and a 95% confidence interval of -2.1% to 5.3%.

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

*The left figure shows mean BMI by age group for current and never smokers,
with 95% confidence intervals. The right figure shows the mean firearm death
rate in each group of states that adopted the law in the same year, in red,
and in states that had not adopted by 2024, in grey. Shaded years have the
law in force.*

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
