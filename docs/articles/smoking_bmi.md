# Smoking and body mass index in NHANES

``` r

library(NHANES)
library(dplyr)
library(ggplot2)
library(splines)
library(caret)
library(knitr)
set.seed(260)
```

## Investigative objective

Among US adults aged 20 to 80, does current smoking, compared with never
smoking, lower body mass index (BMI)? Smokers are often said to weigh
less. But smokers and never smokers also differ in age, sex, race,
education and income, and each of these is related to BMI. These
variables are confounders. If we ignore them, the comparison mixes the
effect of smoking with the effect of these other differences. The main
goal is to estimate the difference in BMI between current and never
smokers after adjusting for these confounders, and to check whether a
linear adjustment is enough. A secondary question is whether the
difference is the same at all ages and in both sexes. This question is
exploratory.

The adjusted difference estimates the effect of smoking only if there
are no other important confounders. The data also come from a single
point in time. So the results are adjusted differences, not proof of
cause and effect.

## Data provenance

The data are from the National Health and Nutrition Examination Survey
(NHANES) 2009-2010 and 2011-2012, collected by the National Center for
Health Statistics (NCHS) and distributed in the `NHANES` R package. The
package has two tables. `NHANESraw` has 20,293 participants and survey
weights. `NHANES` has 10,000 rows sampled with replacement from
`NHANESraw`, so some people appear more than once. The same person could
then be in both the training set and the test set in cross-validation.
This analysis therefore uses `NHANESraw`.

``` r

adults_resampled <- NHANES |> filter(Age >= 20)
c(rows = nrow(adults_resampled), unique_ids = n_distinct(adults_resampled$ID))
```

          rows unique_ids
          7235       4654 

Among adults, the `NHANES` table has 7,235 rows but only 4,654 different
people.

## Data preparation

The population is adults aged 20 to 80, because smoking and education
are only recorded from age 20. Smoking status comes from two variables.
`Smoke100` records whether a person has smoked at least 100 cigarettes
in their life, and `SmokeNow` records whether they smoke now. Former
smokers are excluded, because quitting can itself change weight.

``` r

adults <- NHANESraw |>
  filter(Age >= 20) |>
  mutate(smoke = case_when(
    Smoke100 == "No" ~ "never",
    Smoke100 == "Yes" & SmokeNow == "Yes" ~ "current",
    Smoke100 == "Yes" & SmokeNow == "No" ~ "former"
  ))

count(adults, smoke)
```

        smoke    n
    1 current 2454
    2  former 2779
    3   never 6536
    4    <NA>    9

``` r

confounders <- c("Age", "Gender", "Race1", "Education", "Poverty", "SurveyYr")

current_never <- adults |> filter(smoke %in% c("current", "never"))
sapply(current_never[c("BMI", confounders)], function(x) sum(is.na(x)))
```

          BMI       Age    Gender     Race1 Education   Poverty  SurveyYr
          403         0         0         0        17       872         0 

``` r

dat <- current_never |>
  select(smoke, BMI, all_of(confounders)) |>
  na.omit() |>
  mutate(D = as.integer(smoke == "current"),
         agegrp = cut(Age, c(19, 39, 59, 80), labels = c("20-39", "40-59", "60-80")))
nrow(dat)
```

    [1] 7773

Of 11,778 adults, 9 have missing smoking status and 2,779 are former
smokers. This leaves 8,990 current and never smokers. Among them, BMI
and the income-to-poverty ratio are the variables with the most missing
values. Dropping everyone with a missing value removes 1,217 people, or
13.5% of them. The complete-case sample has 7,773 participants, and
2,145 of them are current smokers.

## Descriptive statistics

``` r

dat |>
  group_by(smoke) |>
  summarise(n = n(),
            mean_BMI = mean(BMI),
            mean_age = mean(Age),
            pct_male = 100 * mean(Gender == "male"),
            mean_poverty_ratio = mean(Poverty),
            pct_college_grad = 100 * mean(Education == "College Grad"),
            pct_white = 100 * mean(Race1 == "White"),
            pct_2011_12 = 100 * mean(SurveyYr == "2011_12")) |>
  kable(digits = 1)
```

| smoke | n | mean_BMI | mean_age | pct_male | mean_poverty_ratio | pct_college_grad | pct_white | pct_2011_12 |
|:---|---:|---:|---:|---:|---:|---:|---:|---:|
| current | 2145 | 28.2 | 43.9 | 57.1 | 1.8 | 8.5 | 48.8 | 45.0 |
| never | 5628 | 29.1 | 46.9 | 40.9 | 2.6 | 29.3 | 38.5 | 48.8 |

Current smokers have a lower mean BMI, but they are also younger, more
often male and more often White, and they have lower income and are less
often college graduates. Each of these differences can affect BMI, so
the crude difference is not a fair comparison.

``` r

dat |>
  mutate(age10 = cut(Age, c(19, 29, 39, 49, 59, 69, 80),
                     labels = c("20-29", "30-39", "40-49", "50-59", "60-69", "70-80"))) |>
  group_by(age10, smoke) |>
  summarise(mean = mean(BMI), se = sd(BMI) / sqrt(n()), .groups = "drop") |>
  ggplot(aes(age10, mean, colour = smoke, group = smoke)) +
  geom_line() + geom_point() +
  geom_errorbar(aes(ymin = mean - 1.96 * se, ymax = mean + 1.96 * se), width = 0.15) +
  labs(x = "Age group", y = expression("Mean BMI (kg/m"^2*")"), colour = "Smoking status") +
  theme_minimal()
```

![](smoking_bmi_files/figure-html/fig-age-1.png)

Figure 1: Mean BMI by age group and smoking status. Bars are 95%
confidence intervals.

Before age 40 there is almost no difference in mean BMI between the two
groups. At ages 40-49 the difference is about 0.9 kg/m², close to the
overall difference. From age 50 on it is 1.6 to 2.4 kg/m², two to three
times larger. So the difference grows with age, but not steadily. BMI
also rises and then falls with age, and a straight line in age cannot
fit this shape.

## Methods and results

### Regression adjustment

I fit three linear regressions of BMI on smoking status. `D` is 1 for
current smokers and 0 for never smokers.

1.  The crude model has smoking only. Its coefficient is the difference
    in mean BMI.
2.  The linear model adds the confounders, with age and income as linear
    terms.
3.  The spline model is the same, but lets age and income have curved
    relationships with BMI. `ns(Age, 4)` from the `splines` package fits
    a natural spline, a smooth curve made of a few connected pieces.
    This is similar to the smoothing covered in the course.

In each model, the coefficient of `D` is the estimated difference in BMI
between current and never smokers with the same values of the other
variables.

``` r

fit_crude  <- lm(BMI ~ D, data = dat)
fit_linear <- lm(BMI ~ D + Age + Gender + Race1 + Education + Poverty + SurveyYr, data = dat)
fit_spline <- lm(BMI ~ D + ns(Age, 4) + Gender + Race1 + Education + ns(Poverty, 3) + SurveyYr,
                 data = dat)

get_effect <- function(fit) coef(summary(fit))["D", 1:2]
reg_results <- rbind(crude = get_effect(fit_crude),
                     linear = get_effect(fit_linear),
                     spline = get_effect(fit_spline))
kable(reg_results, digits = 2)
```

|        | Estimate | Std. Error |
|:-------|---------:|-----------:|
| crude  |    -0.85 |       0.18 |
| linear |    -1.21 |       0.19 |
| spline |    -1.65 |       0.18 |

The crude difference is -0.85 kg/m². Adjusting for the confounders with
linear terms makes the difference larger, -1.21 kg/m². Letting age and
income have curved effects makes it larger again, -1.65 kg/m². The
spline model gives the main estimate. To see where these changes come
from, I add the confounders one at a time.

``` r

one_at_a_time <- c("Age", "ns(Age, 4)", "Gender", "Race1", "Education", "Poverty")
sapply(one_at_a_time, function(v) {
  unname(round(coef(lm(as.formula(paste("BMI ~ D +", v)), data = dat))["D"], 2))
})
```

           Age ns(Age, 4)     Gender      Race1  Education    Poverty
         -0.79      -1.05      -0.71      -1.03      -1.34      -1.06 

``` r

dat |>
  group_by(Education) |>
  summarise(mean_BMI = mean(BMI), pct_current = 100 * mean(D)) |>
  kable(digits = 1)
```

| Education      | mean_BMI | pct_current |
|:---------------|---------:|------------:|
| 8th Grade      |     29.1 |        24.5 |
| 9 - 11th Grade |     29.4 |        44.2 |
| High School    |     29.3 |        36.4 |
| Some College   |     29.2 |        27.8 |
| College Grad   |     27.4 |        10.0 |

Education changes the estimate the most. College graduates have the
lowest BMI and rarely smoke. So in the crude comparison they lower the
mean BMI of never smokers, and this hides part of the difference due to
smoking. Age as a linear term barely changes the estimate, but age as a
spline does. Most current smokers are aged 20 to 59, when BMI is near
its highest. More never smokers are over 70, about 14% compared with 6%
of current smokers, and BMI is lower at these ages. A straight line in
age cannot fit this rise and fall, so the linear adjustment is not
enough.

### Machine learning check of the adjustment

The linear regression assumes a simple form for how the confounders
relate to BMI. If this assumption is wrong, a more flexible model should
predict BMI from the confounders better. With `caret`, I compare three
models that predict BMI from the confounders only. They are linear
regression, k-nearest neighbors and a random forest. Each model is
evaluated with 5-fold cross-validation. The model is trained on four
fifths of the data and its prediction error is measured on the other
fifth, and this is repeated five times. So a model that overfits the
training data does not get a better score.

``` r

X <- dat |> select(all_of(confounders))
ctrl <- trainControl(method = "cv", number = 5)

bmi_lm  <- train(x = X, y = dat$BMI, method = "lm", trControl = ctrl)
bmi_knn <- train(BMI ~ ., data = cbind(BMI = dat$BMI, X), method = "knn",
                 preProcess = c("center", "scale"),
                 tuneGrid = data.frame(k = c(25, 50, 100, 200)), trControl = ctrl)
bmi_rf  <- train(x = X, y = dat$BMI, method = "ranger", num.trees = 300, num.threads = 2,
                 tuneGrid = expand.grid(mtry = c(2, 3), splitrule = "variance",
                                        min.node.size = c(20, 50)),
                 trControl = ctrl)

ml_check <- bind_rows(lapply(list("linear regression" = bmi_lm,
                                  "k-nearest neighbors" = bmi_knn,
                                  "random forest" = bmi_rf), getTrainPerf),
                      .id = "model") |>
  select(model, RMSE = TrainRMSE, Rsquared = TrainRsquared)
kable(ml_check, digits = 3)
```

| model               |  RMSE | Rsquared |
|:--------------------|------:|---------:|
| linear regression   | 6.821 |    0.053 |
| k-nearest neighbors | 6.788 |    0.064 |
| random forest       | 6.695 |    0.088 |

The random forest predicts BMI a little better than linear regression.
It explains 8.8% of the variation in BMI, compared with 5.3% for linear
regression. The RMSE drops only from 6.82 to 6.7. So the linear model
misses part of the relationship between the confounders and BMI. This is
a reason to use the spline model, which allows curves, for the main
estimate. But this check does not show that the spline model captures
everything the random forest finds. All three models explain less than
10% of the variation in BMI, so most of the differences in BMI between
people are not explained by these variables.

### Does the difference vary by age and sex?

This is the secondary, exploratory question. The figure above suggests
that the difference grows with age, and it could also differ between men
and women. The age pattern was first seen in these same data, so it
should be confirmed in other data. It is not a tested hypothesis. To
estimate it, I refit the spline model with an interaction between
smoking and age group, `D * agegrp`. This allows a different smoking
difference in each age group. The coefficient of `D` is then the
difference in the reference group. Refitting the model with each age
group as the reference gives the difference and its standard error in
every group. I do the same for sex.

``` r

effect_by_group <- function(var) {
  t(sapply(levels(dat[[var]]), function(g) {
    d <- dat
    d[[var]] <- relevel(d[[var]], ref = g)
    f <- as.formula(paste("BMI ~ D *", var,
                          "+ ns(Age, 4) + Gender + Race1 + Education + ns(Poverty, 3) + SurveyYr"))
    coef(summary(lm(f, data = d)))["D", 1:2]
  }))
}
by_group <- rbind(effect_by_group("agegrp"), effect_by_group("Gender"))
kable(by_group, digits = 2)
```

|        | Estimate | Std. Error |
|:-------|---------:|-----------:|
| 20-39  |    -0.69 |       0.27 |
| 40-59  |    -2.24 |       0.29 |
| 60-80  |    -2.53 |       0.39 |
| female |    -0.79 |       0.26 |
| male   |    -2.41 |       0.24 |

The difference is small among adults aged 20-39, at -0.69 kg/m². From
age 40 on it is more than three times larger, at -2.24 and -2.53 kg/m².
It is also larger in men than in women, -2.41 compared with -0.79 kg/m².
Part of the larger difference at older ages could come from weight loss
due to illness in older smokers, as discussed in Limitations.

### Extension: two methods beyond the course

The proposal listed double machine learning and a causal forest as
optional extensions. They are not covered in the course, so this section
is short, and the findings do not depend on them.

**Double machine learning (DML).** One random forest predicts BMI from
the confounders, and a second random forest predicts smoking from the
confounders. The residuals of each forest are the parts of BMI and of
smoking that the confounders do not explain. A regression of the BMI
residuals on the smoking residuals gives the smoking difference adjusted
for the confounders. This does not require choosing a linear or spline
form in advance. As in cross-validation, each person’s predictions come
from forests trained on the other four fifths of the data. I repeat this
with three different random splits and keep the median result.

``` r

dml <- function(y, d, X, k = 5, seed = 1) {
  set.seed(seed)
  folds <- createFolds(y, k = k)
  res_y <- res_d <- numeric(length(y))
  for (f in folds) {
    fit_y <- ranger::ranger(x = X[-f, ], y = y[-f], num.trees = 300,
                            min.node.size = 20, num.threads = 2)
    fit_d <- ranger::ranger(x = X[-f, ], y = d[-f], num.trees = 300,
                            min.node.size = 20, num.threads = 2)
    res_y[f] <- y[f] - predict(fit_y, X[f, ])$predictions
    res_d[f] <- d[f] - predict(fit_d, X[f, ])$predictions
  }
  fit <- lm(res_y ~ res_d - 1)
  setNames(coef(summary(fit))["res_d", 1:2], c("estimate", "se"))
}

dml_runs <- sapply(1:3, function(s) dml(dat$BMI, dat$D, X, seed = s))
dml_est <- apply(dml_runs, 1, median)
dml_est
```

      estimate         se
    -1.6355346  0.1873395 

**Causal forest.** A causal forest, from the `grf` package, is a random
forest designed to find groups of people for whom the smoking difference
is larger or smaller. The table below shows the average of its estimates
in each age group.

``` r

Xm <- model.matrix(~ Age + Gender + Race1 + Education + Poverty + SurveyYr, dat)[, -1]
cf <- grf::causal_forest(Xm, dat$BMI, dat$D, num.trees = 1000, num.threads = 2, seed = 260)
cf_age <- t(sapply(levels(dat$agegrp), function(g)
  grf::average_treatment_effect(cf, subset = dat$agegrp == g)))
kable(cf_age, digits = 2)
```

|       | estimate | std.err |
|:------|---------:|--------:|
| 20-39 |    -0.34 |    0.32 |
| 40-59 |    -1.97 |    0.33 |
| 60-80 |    -2.18 |    0.34 |

Both methods agree with the regressions. DML gives -1.64 kg/m² with a
standard error of 0.19, close to the spline model. The causal forest
also finds a small difference in young adults and a larger one from age
40 on.

## Findings

- After adjusting for the confounders, current smokers have a BMI 1.65
  kg/m² lower than never smokers, with a 95% confidence interval of 1.29
  to 2.01. This is consistent with smoking lowering BMI, but data from a
  single point in time cannot prove it.
- The crude difference, 0.85 kg/m², is smaller than the adjusted one.
  This is mainly because smokers are less often college graduates, who
  have the lowest BMI, and because BMI does not change linearly with
  age.
- Adjusting with linear terms gives 1.21 kg/m², less than the spline
  model. The random forest predicts BMI better than linear regression,
  which also suggests that the linear adjustment is not enough. Double
  machine learning gives 1.64 kg/m², similar to the spline model.
- The difference is small in adults aged 20-39 and about 2 to 2.5 kg/m²
  from age 40 on. It is also larger in men than in women. This was an
  exploratory question, and the age pattern may partly come from illness
  in older smokers.

## Limitations and future directions

- The data come from a single point in time, so reverse causation is
  possible. Some people smoke to control their weight, and illnesses
  such as lung disease or cancer can cause weight loss in older smokers.
  This could partly explain why the difference is largest at older ages.
- Heavy smokers who died early are not in the sample.
- Smoking is self-reported and coded as yes or no, with no information
  on how much people smoke.
- Unmeasured confounders, such as diet, may remain. The analysis also
  ignores the survey weights, so the results may not represent the US
  population.
- Future work could repeat the analysis in later NHANES cycles to check
  whether the age pattern holds, and could use logistic regression to
  study obesity, defined as a BMI of 30 or more, as a yes or no outcome.
