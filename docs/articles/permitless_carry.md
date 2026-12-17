# Permitless carry laws and firearm mortality

``` r

library(finalproject)
library(dplyr)
library(ggplot2)
library(knitr)
set.seed(260)
```

## Investigative objective

Between 2016 and 2024, 23 US states began to allow adults to carry a
concealed handgun without a permit. These laws are called permitless
carry laws. Did adopting such a law change a state’s firearm death rate?
Using yearly state data for 2014-2024, I compare the change in the
age-adjusted firearm death rate in adopting states before and after
their law with the change over the same years in states that had not
adopted yet. The answer is an average over the adopting states, given as
a percent change. States did not adopt these laws at random. So the
answer is the effect of the law only if, without the law, adopting
states would have followed the same trend as the comparison states. I
check this assumption for the years before adoption.

## Data provenance

- `gunleg` is the RAND Corporation State Firearm Law Database, available
  at <https://www.rand.org/pubs/tools/TLA243-2-v4.html>. It has one row
  per state law change, with its class, subtype, effect, type of change
  and effective date.
- `cdcfiremort` has CDC/NCHS age-adjusted firearm death rates per
  100,000 by state for 2005 and 2014-2024, available at
  <https://www.cdc.gov/nchs/state-stats/deaths/firearms.html>. The rate
  counts all firearm deaths, including suicides and homicides.

``` r

data(gunleg)
data(cdcfiremort)
dim(gunleg)
```

    [1] 1902   23

``` r

table(cdcfiremort$YEAR)
```

    2005 2014 2015 2016 2017 2018 2019 2020 2021 2022 2023 2024
      51   51   51   51   51   51   51   51   51   51   51   51 

Because 2006-2013 are missing, the analysis uses 2014-2024, which has no
missing years.

## Data preparation

Permitless carry laws are the records with the subtype “shall issue
(permit not required)”. The database codes Texas’s 2021 law as
“Restrictive”, unlike the laws of every other state. So I define the
exposure by subtype and do not use the `Effect` column. A state counts
as treated from the first full calendar year that its law is in force.

``` r

gunleg |>
  filter(Law.Class.Subtype == "shall issue (permit not required)") |>
  count(Effect)
```

           Effect  n
    1  Permissive 28
    2 Restrictive  1

``` r

adoption <- gunleg |>
  filter(Law.Class.Subtype == "shall issue (permit not required)",
         Type.of.Change %in% c("Implement", "Modify")) |>
  mutate(first_full_year = ifelse(Effective.Date.Month == 1 & Effective.Date.Day %in% c(1, NA),
                                  Effective.Date.Year, Effective.Date.Year + 1)) |>
  group_by(state = State.Postal.Abbreviation) |>
  summarise(adopt_year = min(first_full_year))
arrange(adoption, adopt_year) |> print(n = 30)
```

    # A tibble: 29 × 2
       state adopt_year
       <chr>      <dbl>
     1 VT          1904
     2 AK          2004
     3 AZ          2011
     4 WY          2012
     5 KS          2016
     6 ME          2016
     7 ID          2017
     8 MO          2017
     9 MS          2017
    10 WV          2017
    11 ND          2018
    12 NH          2018
    13 KY          2020
    14 OK          2020
    15 SD          2020
    16 AR          2022
    17 IA          2022
    18 MT          2022
    19 TN          2022
    20 TX          2022
    21 UT          2022
    22 AL          2023
    23 GA          2023
    24 IN          2023
    25 OH          2023
    26 FL          2024
    27 NE          2024
    28 LA          2025
    29 SC          2025

The function below joins the two datasets into a panel with one row per
state and year. Four states, AK, AZ, VT and WY, adopted before 2014.
They are treated in every year, so they have no years before the law to
compare with, and they are dropped. Two states, LA and SC, have their
first full year after 2024, so they count as not adopted.

``` r

make_panel <- function(mort, adoption, first_year = 2014, last_year = 2024) {
  abbrev <- c(setNames(state.abb, state.name), "District of Columbia" = "DC")
  mort |>
    filter(YEAR >= first_year, YEAR <= last_year) |>
    transmute(state = abbrev[Location], year = YEAR, rate = Death.Rate) |>
    left_join(adoption, by = "state") |>
    mutate(adopt_year = ifelse(is.na(adopt_year) | adopt_year > last_year, 0, adopt_year)) |>
    filter(!(adopt_year > 0 & adopt_year <= first_year)) |>
    mutate(treated = as.integer(adopt_year > 0 & year >= adopt_year),
           log_rate = log(rate))
}
panel <- make_panel(cdcfiremort, adoption)
c(states = n_distinct(panel$state), state_years = nrow(panel),
  adopters = n_distinct(panel$state[panel$adopt_year > 0]),
  missing_rates = sum(is.na(panel$rate)))
```

           states   state_years      adopters missing_rates
               47           517            23             0 

The panel has 47 states, 23 that adopted the law and 24 comparison
states. Each state is observed for 11 years, which gives 517 state-years
in all, and no death rates are missing.

## Descriptive statistics

``` r

panel |>
  filter(adopt_year > 0) |>
  ggplot(aes(year, reorder(state, -adopt_year), fill = factor(treated))) +
  geom_tile(colour = "white") +
  scale_fill_manual(values = c("0" = "grey85", "1" = "#c0392b"),
                    labels = c("before law", "law in force"), name = NULL) +
  scale_x_continuous(breaks = 2014:2024) +
  labs(x = NULL, y = NULL, title = "Permitless carry adoption, 2014-2024") +
  theme_minimal()
```

![](permitless_carry_files/figure-html/fig-timeline-1.png)

Figure 1: Years in which each adopting state’s permitless carry law was
in force, starting from the first full calendar year.

States adopted the law in different years. Two states adopted it in
2016, and the largest group, six states, adopted it in 2022.

``` r

panel |>
  mutate(group = ifelse(adopt_year > 0, "adopted 2016-2024", "not adopted by 2024")) |>
  group_by(group) |>
  summarise(states = n_distinct(state),
            rate_2014 = mean(rate[year == 2014]),
            rate_2019 = mean(rate[year == 2019]),
            rate_2024 = mean(rate[year == 2024])) |>
  kable(digits = 1)
```

| group               | states | rate_2014 | rate_2019 | rate_2024 |
|:--------------------|-------:|----------:|----------:|----------:|
| adopted 2016-2024   |     23 |      12.9 |      15.2 |      16.5 |
| not adopted by 2024 |     24 |       9.5 |      11.2 |      12.1 |

``` r

cohort_means <- panel |>
  filter(adopt_year > 0) |>
  group_by(adopt_year, year) |>
  summarise(rate = mean(rate), n = n_distinct(state), .groups = "drop") |>
  mutate(cohort = paste0("Adopted ", adopt_year, " (n = ", n, ")"),
         group = "adopting states")
cohorts <- distinct(cohort_means, adopt_year, cohort)
not_adopted <- panel |>
  filter(adopt_year == 0) |>
  group_by(year) |>
  summarise(rate = mean(rate), .groups = "drop") |>
  cross_join(cohorts) |>
  mutate(group = "not adopted by 2024")

ggplot(bind_rows(cohort_means, not_adopted), aes(year, rate, colour = group)) +
  geom_rect(data = cohorts, aes(xmin = adopt_year - 0.5, xmax = 2024.5,
                                ymin = -Inf, ymax = Inf),
            inherit.aes = FALSE, fill = "#c0392b", alpha = 0.1) +
  geom_vline(data = cohorts, aes(xintercept = adopt_year - 0.5), linetype = "dashed") +
  geom_line() + geom_point(size = 1) +
  facet_wrap(~cohort, ncol = 4) +
  scale_colour_manual(values = c("adopting states" = "#c0392b",
                                 "not adopted by 2024" = "grey50"), name = NULL) +
  scale_x_continuous(breaks = c(2014, 2019, 2024)) +
  labs(x = NULL, y = "Firearm deaths per 100,000 (age-adjusted)",
       title = "Mean rate by adoption year, with years under the law shaded") +
  theme_minimal() +
  theme(legend.position = "bottom")
```

![](permitless_carry_files/figure-html/fig-rates-1.png)

Figure 2: Mean firearm death rate in each adoption group, in red, and in
states that had not adopted by 2024, in grey. The dashed line marks the
first full year of the law.

On average, adopting states had higher firearm death rates than
non-adopting states, even before they adopted. This comes mainly from
the groups that adopted in 2017, 2020, 2022 and 2023. Before adoption,
the 2016, 2018 and 2024 groups had rates close to those of non-adopting
states. Rates rose in every group, with a jump in 2020-2021. So the
question is not whether the rates differ, but whether the gap between
the two lines in each panel changes after the dashed line. This change
differs in size and direction across groups. For example, the gap widens
for the 2016 group and narrows for the 2018 group, and each of these
groups has only two states. The methods below estimate the average
change.

## Methods and results

All three analyses below use the same idea, called
difference-in-differences. They compare how much a state’s death rate
changed after its law with how much the rate changed over the same years
in states without the law. The first difference, after minus before,
removes stable differences between states. The second difference,
adopting states minus comparison states, removes changes that affect
every state at the same time, such as the 2020 jump.

All confidence intervals come from a bootstrap that resamples whole
states. I draw 47 states with replacement, and a state drawn twice
counts as two states. I then redo the analysis, repeat this 300 times,
and use the 2.5th and 97.5th percentiles of the results. I resample
whole states, not single state-years, because a state’s rates in
different years are correlated. The 11 yearly values of one state are
not 11 independent observations. This is how the analysis allows for
correlation within each state, as planned in the proposal.

``` r

resample_states <- function(panel) {
  pick <- sample(unique(panel$state), replace = TRUE)
  bind_rows(lapply(seq_along(pick), function(i) {
    panel |> filter(state == pick[i]) |> mutate(state = paste0(state, "_", i))
  }))
}
```

### Regression with state and year effects

This is a multiple regression of the log death rate on the law indicator
`treated`, which is 1 in the years a state’s law is in force. State and
year are included as categorical variables, in the same way as any
categorical variable in a multiple regression. These terms are often
called state and year fixed effects. The state terms account for stable
differences between states, since some states always have higher rates.
The year terms account for changes shared by all states. The coefficient
of `treated` then measures how much more a state’s rate changed after
its law than the rates of other states changed in the same years. On the
log scale, a coefficient of 0.05 means a rate about 5% higher.

``` r

fe_effect <- function(panel) {
  unname(coef(lm(log_rate ~ treated + factor(state) + factor(year), data = panel))["treated"])
}
fe_est <- fe_effect(panel)
fe_boot <- replicate(300, fe_effect(resample_states(panel)))
fe_ci <- unname(quantile(fe_boot, c(0.025, 0.975)))
round(c(estimate = fe_est, se = sd(fe_boot), lower = fe_ci[1], upper = fe_ci[2]), 3)
```

    estimate       se    lower    upper
       0.012    0.019   -0.021    0.053 

### Event study

The method assumes parallel trends. This means that without the law, the
rates in adopting states would have changed in the same way as in the
comparison states. This cannot be checked after adoption, but it can be
checked before. I replace the single law indicator with a set of 0/1
indicators, one for each year relative to adoption. They cover 5 or more
years before, 4, 3 and 2 years before, the first year, and 1, 2, 3 and 4
or more years after. The year before adoption is left out as the
reference, so each coefficient compares adopting states with comparison
states relative to that year. If the trends were parallel before the
law, the coefficients before adoption should be close to zero.

``` r

rel_years <- setdiff(-5:4, -1)
rel_terms <- paste0("rel_", rel_years + 5)
es_effects <- function(panel) {
  rel <- ifelse(panel$adopt_year > 0, pmin(pmax(panel$year - panel$adopt_year, -5), 4), NA)
  for (k in rel_years) {
    panel[[paste0("rel_", k + 5)]] <- as.integer(!is.na(rel) & rel == k)
  }
  fit <- lm(as.formula(paste("log_rate ~", paste(rel_terms, collapse = " + "),
                             "+ factor(state) + factor(year)")), data = panel)
  coef(fit)[rel_terms]
}
es_boot <- replicate(300, es_effects(resample_states(panel)))
es <- data.frame(rel_year = rel_years,
                 estimate = es_effects(panel),
                 lower = apply(es_boot, 1, quantile, 0.025, na.rm = TRUE),
                 upper = apply(es_boot, 1, quantile, 0.975, na.rm = TRUE)) |>
  rbind(data.frame(rel_year = -1, estimate = 0, lower = 0, upper = 0))

ggplot(es, aes(rel_year, estimate)) +
  geom_hline(yintercept = 0, colour = "grey50") +
  geom_vline(xintercept = -0.5, linetype = "dashed", colour = "grey50") +
  geom_pointrange(aes(ymin = lower, ymax = upper)) +
  scale_x_continuous(breaks = -5:4, labels = c("<=-5", -4:3, ">=4")) +
  labs(x = "Years relative to first full year of the law",
       y = "Difference in log firearm death rate") +
  theme_minimal()
```

![](permitless_carry_files/figure-html/fig-event-study-1.png)

Figure 3: Difference in log firearm death rate relative to the year
before adoption, from the event study. Bars are 95% bootstrap intervals.

Before adoption the estimates are all close to zero, so there is no sign
that adopting states already had a different trend. After adoption the
estimates also stay small. The estimate for the second year with the
law, labelled 1, is about +4%. Its interval is just above zero, and it
is the only one of the nine intervals that does not include zero. The
later estimates are close to zero again. With nine estimates, one
interval could exclude zero by chance.

### Comparisons by adoption year

When states adopt in different years, the regression above also uses
states that adopted earlier as comparisons for states that adopted
later. But the earlier states may still be changing because of their own
law, and this can bias the estimate. A simpler approach compares
adopting states only with states that have not adopted yet. For the
states that adopted in year g, I take the change in their mean log rate
from year g-1, the year before adoption, to each later year t. I then
subtract the same change in the states that had not adopted by year t.
This is a difference-in-differences computed directly for each adoption
group and each year. I average these differences, and each difference is
weighted by the number of states in its group. Groups that are observed
for more years after adoption therefore count more.

``` r

cohort_att <- function(panel) {
  out <- list()
  for (g in sort(unique(panel$adopt_year[panel$adopt_year > 0]))) {
    adopters <- panel |> filter(adopt_year == g)
    for (t in g:max(panel$year)) {
      comparison <- panel |> filter(adopt_year == 0 | adopt_year > t)
      change <- function(x) mean(x$log_rate[x$year == t]) - mean(x$log_rate[x$year == g - 1])
      out[[length(out) + 1]] <- data.frame(adopt_year = g, year = t,
                                           att = change(adopters) - change(comparison),
                                           n_states = n_distinct(adopters$state))
    }
  }
  bind_rows(out)
}
overall_att <- function(panel) {
  r <- cohort_att(panel)
  sum(r$att * r$n_states) / sum(r$n_states)
}

cohort_results <- cohort_att(panel)
cohort_results |>
  group_by(adopt_year) |>
  summarise(states = first(n_states), years_after = n(), mean_att = mean(att)) |>
  kable(digits = 3)
```

| adopt_year | states | years_after | mean_att |
|-----------:|-------:|------------:|---------:|
|       2016 |      2 |           9 |    0.093 |
|       2017 |      4 |           8 |    0.038 |
|       2018 |      2 |           7 |   -0.139 |
|       2020 |      3 |           5 |    0.005 |
|       2022 |      6 |           3 |    0.030 |
|       2023 |      4 |           2 |    0.019 |
|       2024 |      2 |           1 |    0.063 |

``` r

att <- overall_att(panel)
boot <- replicate(300, overall_att(resample_states(panel)))
att_ci <- unname(quantile(boot, c(0.025, 0.975)))
round(c(estimate = att, se = sd(boot), lower = att_ci[1], upper = att_ci[2]), 3)
```

    estimate       se    lower    upper
       0.017    0.031   -0.053    0.076 

The adoption groups differ, as expected with only two to six states in
each group, but the weighted average is close to zero. Its interval is
wider than the regression’s, partly because it uses fewer comparison
states. Both intervals include zero.

## Findings

- On average, adopting states had higher firearm death rates than other
  states, mainly because of the 2017, 2020, 2022 and 2023 groups. Rates
  rose in all states in 2020-2021.
- After accounting for stable differences between states and changes
  shared by all states, there is no clear change in firearm mortality
  after a state adopted permitless carry. The regression with state and
  year effects gives about +1.2%, with a 95% confidence interval of
  -2.1% to 5.3%. The comparison by adoption year gives about +1.7%, with
  a 95% confidence interval of -5.3% to 7.6%.
- Before adoption, adopting states had trends similar to those of the
  comparison states, which supports the parallel trends assumption.
  After adoption there is no consistent change.
- The main regression rules out average increases larger than about 5%
  and decreases larger than about 2%. The comparison by adoption year is
  less precise, from about -5% to 8%. Smaller changes in either
  direction cannot be ruled out. The result also covers only the first
  few years after adoption, because 12 of the 23 adopting states had the
  law in force for three years or less by 2024.

## Limitations and future directions

- Parallel trends cannot be proven. Adopting states differ from other
  states in politics and region, and these differences could change over
  time.
- Other laws or events in the same years could affect firearm deaths.
- The data are yearly and at the state level, so changes within the
  first year are hard to see. Most states also have only a few years of
  data after adoption.
- The outcome combines firearm suicides and homicides, and a law could
  affect them differently.
- Future work could repeat the analysis separately for firearm suicides
  and firearm homicides, and could add later years of data as they
  become available, so that the effect of the law can be followed over a
  longer period.
