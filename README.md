# ADA-final-project
---
Name: Ebrima Touray
title: "Association Between Household Income and Depressive Symptoms Among U.S. Adults: An Analysis of NHANES 2021–2023"
output: html_document
Date: 12/03/2025
---

```{r setup, include=FALSE}
knitr::opts_chunk$set(include = FALSE)
```

**Abstract**

Depression remains a serious public health challenge in the United States, impacting almost one in ten adults and disproportionately burdening socioeconomically disadvantaged communities. Using nationally representative data, this study explores the association between household incomes—measured through the family poverty-to-income ratio—and depressive symptoms among U.S. adults in the 2021–2023 NHANES cycle. This cross-sectional analysis included 4,590 participants aged 18 years and older with complete PHQ-9 data. Depression was characterized as a PHQ-9 score ≥10. After controlling for demographic, socioeconomic, and health-related variables, relationships between income and depression were examined using descriptive statistics, chi-square tests, and multivariable logistic regression models. Overall, 13.5% of the respondents satisfied the requirements for depressive symptoms. Females, younger adults, those with less education, never married, adults born in the United States, and those with long-term medical conditions were more likely to experience depression. Income continued to be a significant predictor in fully adjusted models: people living below the poverty line were more than twice as likely to have depression as people in the highest income group (aOR = 2.22, 95% CI: 1.79–2.77). Additional predictors of greater risks included female gender, never-married status, lesser education, and chronic illness, while older age, foreign-born status, and larger households were protective. These results underline the need for public health measures that address social factors, lessen financial hardship, and improve mental health support for vulnerable groups. They also emphasize the ongoing socioeconomic disparities in depression.

**Keywords: Depression, Family Income-to-Poverty Ratio, NHANES, Public Health, United States**

**Introduction**

Millions of adults suffer from depression every year, making it one of the most pressing public health challenges in the US and a major burden on people, families, and healthcare systems. According to the Centers for Disease Control and Prevention [CDC], 2023, recent epidemiological estimates indicate that 9% of American adults suffer from depression at any given time, which can lead to a lower quality of life, decreased productivity at work, functional impairment, and increased use of healthcare services [1]. As depression continues to climb in incidence, understanding its socioeconomic underpinnings has become an urgent scientific and policy issue.

A significant factor of mental health is socioeconomic status (SES), particularly household income. Socioeconomic disadvantage is consistently related to heightened exposure to chronic stress, housing and food instability, lower educational attainment, limited access to mental health services, and poorer physical health—all of which enhance sensitivity to depressive symptoms [2]. Low-income people are substantially more likely to suffer from depression than higher-income groups, according to numerous prior population-based studies, highlighting the ongoing mental health disparity in the US [3].

Socioeconomic and health disparities have been exacerbated by the COVID-19 pandemic. Economic shocks, job losses, rising living costs, and unpredictability in health insurance coverage disproportionately affected low-income households, intensifying financial stressors that contribute to poor mental health outcomes. Multiple studies underline this persistent socioeconomic gradient in depression. For instance, Ettman et al. in 2020 found that the prevalence of depressive symptoms was more than twice as high among U.S. persons earning less than \$20,000 annually as opposed to those earning more than \$75,000 [4]. Similarly, another study revealed that persons in the lowest socioeconomic strata had over three times the odds of serious depression compared with those in the highest SES levels, validating the social causality hypothesis [5]. Meta-analytic research further strengthens these discrepancies; Lorant et al. (2021) found that those in the lowest income categories had approximately double the probability of depressive symptoms compared with their higher-income counterparts [6]. When taken as a whole, these results show how income continues to have an impact on mental health in the post-pandemic period.

Given these patterns, it is crucial to analyze the association between income and depression symptoms using the most recent nationally representative data. After the acute stages of the pandemic, the NHANES 2021–2023 cycle offers a timely chance to evaluate how income-related disparities in mental health have changed in the US. Examining this relationship will produce updated data to guide public health initiatives and policies aimed at addressing socioeconomically disadvantaged mental health disparities.

**Methods**

**Study design and data source**

This study employed a cross-sectional design and nationally representative data (NHANES) 2021-2023 cycle. The National Center for Health Statistics (NCHS) conducts observational research that combines interviews and physical examinations to examine health and nutrition among the non-institutionalized population in the US. Data was extracted from the 2021-2023 National Health and Nutrition Examination Survey (NHANES), which is publicly available on the Centers for Disease Control and Prevention (CDC) website [here](https://www.cdc.gov/nchs/nhanes). NHANES collects data on demographics, socioeconomic factors, health behaviors, and clinical outcomes.

**Study population**

The study population included respondents aged 18 years and above who took part in the NHANES 2021-2023 and had completed the Patient Health Questionnaire-9 (PHQ-9) depression screening module.

**Inclusion criteria**

Respondents aged 18 years and above with a complete PHQ-9 score, and who have provided completed survey weights and key demographic characteristics.

**Exclusion criteria**

Respondents below the age of 18 years and those with missing key covariates.

**Study variables**

**Dependent variable:** Depressive symptoms measured based on the nine PHQ-9 (DPQ010 – DPQ90) items. The PHQ-9 score has a total score ranging from 0 – 27 and is dichotomized into the presence of depressive symptoms (yes) ≥ 10 and absence of depressive symptoms (No) \<10.

**Independent Variable:** Family Poverty-to-Income Ratio (INDFMPIR), categorized as: \<1.0 (Below poverty line), 1.0 – 1.99 (Near poverty), 2.0 – 3.99 (Lower middle income), and ≥ 4.0 (Higher income)

**Covariates:** Age (RIDAGEYR) measured as categorical variable (18 – 29, 30 – 44, 45 – 64, & 65); Sex at birth (RIAGENDR) measured as male/female; Race/ethnicity (RIDRETH3) measured as Mexican American, Other Hispanic, Non-Hispanic White, Non-Hispanic Black, Non-Hispanic Asian, & Other Race/Multi-Racial; Education level (DMDEDUC2) measured as Less than high school, High school/General Educational Development, Some college/Associate degree, and College & other graduate education; Marital status (DMDMARTZ) measured as Married/Partner, Widowed/Divorced/Separated, & Never Married, Household size (DMDHHSIZ) measured as 1-person household, 2-person household, 3-4 medium-household, & 5+ large household, Country of birth (DMDBORN4) measured as U.S-born & foreign-born, Health insurance coverage (HIQ011) measured as uninsured & insured; and Chronic conditions composite (presence of any: diabetes, high blood pressure, high cholesterol, hepatitis B, Congestive Heart Failure, Stroke, Cancer/Malignancy, Arthritis, & Asthma) measured as chronic_condition = 1 if respondent reports any of the listed chronic conditions, else 0.

**Statistical analysis**

Data cleaning and analyses were carried out in R version 4.5.2 with relevant packages. Descriptive statistics were done to present sociodemographic and health variables based on their depression symptom level of the respondents. Categorical variables were represented as frequencies and percentages. Differences between groups (with and without depressive symptoms) will be analyzed using chi-square tests for categorical variables.

Inferential analyses were performed using a binary logistic regression model to determine the association between household income (measured as family poverty-to-income ratio, INDFMPIR) and depression symptoms (PHQ-9 ≥ 10). Three models will be fitted in sequence. Model 1 will only include the independent variable when estimating the crude association. Model 2 will control for major demographic factors (age, gender, and race/ethnicity). Model 3 will account for additional socioeconomic and health-related parameters, such as education, marital status, household size, country of birth, health insurance coverage, self-rated health, and chronic illnesses. Adjusted odds ratios (aORs) and 95% confidence intervals (CIs) will be reported.

Model diagnostics involved checking for multicollinearity with variance inflation factors (VIFs) and evaluating model fit with the Hosmer-Lemeshow goodness-of-fit test. Sensitivity analyses will be performed by modeling the PHQ-9 score as a continuous variable with linear regression or by testing different household income categorizations. All analyses require a two-sided p-value of \<0.05 to be deemed statistically significant.

**Reproducibility**

To ensure complete reproducibility, all analyses were carried out using R (version 4.4.0) in a well-organized and documented research flow. The analytical procedure is totally scripted in R Markdown (Rmd) to combine code, results, and narrative explanations into a single file. Data cleaning, variable recoding, and statistical modeling will all be annotated with detailed comments. Version control was used to handle by GitHub, to store and update all scripts, outputs, and documentation (including codebooks and analysis notes). A README file will provide information about data sources, variable definitions, and analytic techniques. The knitr and gt packages were used to export the analytical data and tables in a reproducible manner. The full research project will be shared in the GitHub repository for review.

**Results**

**Socio-demographic and Health Characteristics of Respondents**

A total of 4,590 respondents were included in the analysis, of whom 3,971 (86.5%) were classed as not depressed and 619 (13.5%) fulfilled criteria for depressive symptoms. The socio-demographic and health-related features of the participants, broken down by depression state, are shown in Table 1.

Gender and age distributions differed significantly between groups. Females represented a higher proportion of individuals with depression, while younger adults (18–29 years) showed a greater load of depressive symptoms compared with older adults. Race and ethnicity were also connected with depression, with larger proportions of Non-Hispanic Black and multi-racial people experiencing depressed symptoms. There were evident differences in educational attainment: those with a college degree were less common, while those with less education were more prevalent in the sad group.

Depression was substantially correlated with marital status and race/ethnicity. U.S.-born adults accounted for most individuals with depressive symptoms, while those who were widowed, divorced, separated, or never married comprised a disproportionately high number of the depressed group. Household size also varied, with persons living alone accounting for more than one-third of those with depressed symptoms. Health insurance coverage indicated a tiny but meaningful difference, with slightly lower coverage among depressed persons. These trends emphasize social, demographic, and structural differences that represent greater vulnerability in populations experiencing depressive symptoms.

Socioeconomic status indicators showed significant correlations with depression. Adults living below the poverty line accounted for twice the proportion of the depressed group compared with the non-depressed group, and those in near-poverty or lower-middle-income groups were similarly over represented. Chronic health issues were slightly more prevalent among persons with depressive symptoms, further showing cumulative disadvantages related to health and socioeconomic position. Collectively, these findings highlight the multidimensional interplay of demographic, economic, and health-related factors contributing to the burden of depressive symptoms among U.S. adults.

```{r Packages, message=FALSE, include=FALSE}
if(!require(pacman))install.packages("pacman")
  pacman::p_load(readr, 
                 tidyverse, 
                 readxl, 
                 dplyr, 
                 mice, 
                 naniar, 
                 VIM, 
                 gtsummary, 
                 plotly, 
                 visdat, 
                 janitor,
                 ggplot2,
                 here,
                 survey,
                 car,
                 ResourceSelection,
                 pROC,
                 rvg,
                 broom.helpers,
                 officer,
                 flextable)
```

```{r Datasets, include=FALSE}
demographic <- read_excel(here("Data/Demo.xlsx"))
blood_pressure <- read_excel(here("Data/BPQ.xlsx"))
diabetes <- read_excel(here("Data/DIQ.xlsx"))
depression <- read_excel(here("Data/DPQ.xlsx"))
hepatitis_b <- read_excel(here("Data/HEQ.xlsx"))
health_insurance <- read_excel(here("Data/HIQ.xlsx"))
medical_condition <- read_excel(here("Data/MCQ.xlsx"))
codebook <- read_excel(here("Data/Codebook.xlsx"))
```

```{r Joining datasets, include=FALSE}
merged_data <- demographic %>%
  full_join(blood_pressure, by = "SEQN") %>%
  full_join(diabetes, by = "SEQN") %>%
  full_join(depression, by = "SEQN") %>%
  full_join(hepatitis_b, by = "SEQN") %>%
  full_join(health_insurance, by = "SEQN") %>%
  full_join(medical_condition, by = "SEQN")
```

```{r Cleaning recoding, include=FALSE}
merged_data_1 <- merged_data %>%
  
  #---------------------------------------------------------------
  # 1. DEMOGRAPHICS
  #---------------------------------------------------------------
  mutate(
    RIAGENDR = factor(RIAGENDR,
                      levels = c(1,2),
                      labels = c("Male","Female")),
    
    RIDRETH3 = factor(RIDRETH3,
                      levels = c(1, 2, 3, 4, 6, 7),
                      labels = c("Mexican American", 
                                 "Other Hispanic", 
                                 "Non-Hispanic White", 
                                 "Non-Hispanic Black", 
                                 "Non-Hispanic Asian", 
                                 "Other Race/Multi-Racial")),
    
    DMDBORN4 = factor(DMDBORN4, 
                      levels = c(1,2),
                      labels = c("US born","Foreign born")),
    
    DMDMARTZ = factor(DMDMARTZ,
                      levels = c(1,2,3),
                      labels = c("Married/Partner",
                                 "Widowed/Divorced/Separated",
                                 "Never married")),
    
    HIQ011 = factor(HIQ011, 
                    levels = c(1,2),
                    labels = c("Yes","No"))
    
  ) %>%

  #---------------------------------------------------------------
  # 2. AGE GROUPS (18+ only)
  #---------------------------------------------------------------
  mutate(
    age_grp = case_when(
      RIDAGEYR >= 18 & RIDAGEYR <= 29 ~ "18–29",
      RIDAGEYR >= 30 & RIDAGEYR <= 44 ~ "30–44",
      RIDAGEYR >= 45 & RIDAGEYR <= 64 ~ "45–64",
      RIDAGEYR >= 65 ~ "65+",
      TRUE ~ NA_character_
    ),
    age_grp = factor(age_grp, levels = c("18–29", "30–44", "45–64", "65+"))
  ) %>%

  #---------------------------------------------------------------
  # 3. EDUCATION (4 GROUPS)
  #---------------------------------------------------------------
  mutate(
    educ4 = case_when(
      DMDEDUC2 %in% c(1,2) ~ "Less than HS",
      DMDEDUC2 == 3 ~ "HS/GED",
      DMDEDUC2 == 4 ~ "Some college/AA",
      DMDEDUC2 == 5 ~ "College+",
      TRUE ~ NA_character_
    ),
    educ4 = factor(educ4, ordered = TRUE)
  ) %>%

  #---------------------------------------------------------------
  # 4. HOUSEHOLD SIZE (4 GROUPS)
  #---------------------------------------------------------------
  mutate(
    hhsize4 = case_when(
      DMDHHSIZ == 1 ~ "1 person",
      DMDHHSIZ == 2 ~ "2 people",
      DMDHHSIZ >= 3 & DMDHHSIZ <= 4 ~ "3–4 people",
      DMDHHSIZ >= 5 ~ "5+ people",
      TRUE ~ NA_character_
    ),
    hhsize4 = factor(hhsize4,
                     levels = c("1 person","2 people","3–4 people","5+ people"))
  ) %>%

  #---------------------------------------------------------------
  # 5. POVERTY RATIO → 4 SOCIOECONOMIC LEVELS
  #---------------------------------------------------------------
  mutate(
    pir4 = case_when(
      INDFMPIR < 1 ~ "Below Poverty",
      INDFMPIR >= 1 & INDFMPIR < 2 ~ "Near Poverty",
      INDFMPIR >= 2 & INDFMPIR < 4 ~ "Lower Middle Income",
      INDFMPIR >= 4 ~ "Higher Income",
      TRUE ~ NA_character_
    ),
    pir4 = factor(pir4, ordered = TRUE)
  ) %>%

  #---------------------------------------------------------------
  # 6. PHQ-9 SCORE + DEPRESSION STATUS
  #---------------------------------------------------------------
  mutate(
    phq9 = DPQ010 + DPQ020 + DPQ030 + DPQ040 + DPQ050 +
           DPQ060 + DPQ070 + DPQ080 + DPQ090,
    
    depression = case_when(
      phq9 >= 10 ~ "Depressed",
      phq9 < 10  ~ "Not depressed",
      TRUE ~ NA_character_
    ),
    depression = factor(depression, levels = c("Not depressed","Depressed"))
  ) %>%

  #---------------------------------------------------------------
  # 7. CHRONIC CONDITION COMPOSITE (YES if ANY = 1)
  #---------------------------------------------------------------
  mutate(
    chronic_condition = case_when(
      DIQ010 == 1 | BPQ020 == 1 | BPQ080 == 1 | HEQ010 == 1 |
      MCQ010 == 1 | MCQ160A == 1 | MCQ160B == 1 | MCQ160F == 1 |
      MCQ220 == 1 ~ "Yes",
      DIQ010 == 2 & BPQ020 == 2 & BPQ080 == 2 & HEQ010 == 2 &
      MCQ010 == 2 & MCQ160A == 2 & MCQ160B == 2 & MCQ160F == 2 &
      MCQ220 == 2 ~ "No",
      TRUE ~ NA_character_
    ),
    chronic_condition = factor(chronic_condition, levels = c("No","Yes"))
  )
```

```{r Missing summary, include=FALSE}
summary(merged_data_1)
```

```{r Missing percentage by variable 1, include=FALSE}
naniar::miss_var_summary(merged_data_1)
```

```{r PHQ9 answered DV, include=FALSE}
merged_data_2 <- merged_data_1 %>% 
  filter(!is.na(phq9))
```

```{r Missing percentage by variable 2, include=FALSE}
naniar::miss_var_summary(merged_data_2)
```

```{r Dropping MCQ170L, include=FALSE}
merged_data_3 <- merged_data_2 %>% select(-MCQ170L)
```

```{r Filtering IV, include=FALSE}
merged_data_4 <- merged_data_3 %>% filter(!is.na(INDFMPIR))
```

```{r Missing percentage by variable 3, include=FALSE}
naniar::miss_var_summary(merged_data_4)
```

```{r complete-case analysis phq9, include=FALSE}
merged_data_final <- merged_data_4 %>% drop_na()
```

```{r Missingness visualization, include=FALSE}
naniar::gg_miss_var(merged_data_final)
```

```{r Missingness matrix, include=FALSE}
VIM::aggr(merged_data_final, col = c("lightblue", "red"), numbers = TRUE)
```

```{r Descriptive statistics, eval=TRUE}
table1 <- merged_data_final %>%
  select(
    depression,
    RIAGENDR,
    age_grp,
    RIDRETH3,
    educ4,
    DMDBORN4,
    DMDMARTZ,
    hhsize4,
    HIQ011,
    pir4,
    chronic_condition,
    ) %>%
  tbl_summary(
    by = depression,          # stratify by depression
    statistic = list(
      all_continuous() ~ "{mean} ({sd})",
      all_categorical() ~ "{n} ({p}%)"
    )
  ) %>%
  add_p() %>%                 # add p-values
  modify_header(label = "**Variable**") %>%
  bold_labels()
table1
```

```{r DV count and percentage, include=FALSE}
depr_counts <- merged_data_final %>%
  count(depression) %>%
  mutate(
    pct = n / sum(n)
  )
```

**Prevalence of depressive symptoms among respondents**

```{r Prevalence of depression, echo=FALSE}
pie_chart <- ggplot(depr_counts, aes(x = "", y = pct, fill = depression)) +
  geom_col(width = 1) +
  coord_polar(theta = "y") +
  geom_text(
    aes(label = paste0(round(pct * 100, 1), "%")),
    position = position_stack(vjust = 0.5),
    color = "white", size = 5
  ) +
  labs(
    title = "Prevalence of Depression among Respondents",
    fill = "Depression Status"
  ) +
  scale_fill_manual(
    values = c(
      "Not depressed" = "blue",
      "Depressed"     = "orange"
    )
  ) +
  theme_void() +
  theme(
    plot.title = element_text(hjust = 0.5, size = 18, face = "bold"),
    legend.title = element_text(size = 14, face = "bold"),
    legend.text  = element_text(size = 12),
    legend.position = "right"
  )
pie_chart
```

**Figure 1: Prevalence of depressive symptoms among respondents**

The overall prevalence of depressive symptoms among respondents was 13% as shown in the figure above.

```{r Assumption 1 Dv, include=FALSE}
table(merged_data_final$depression)
```

```{r DV reference category, include=FALSE}
merged_data_final$depression <- relevel(merged_data_final$depression, ref = "Not depressed")
```

```{r Ordering IV, include=FALSE}
merged_data_final$pir4 <- factor(
  merged_data_final$pir4,
  levels = c("Higher Income",
             "Lower Middle Income",
             "Near Poverty",
             "Below Poverty"),
  ordered = TRUE
)
```

```{r checking for multicolinearity, include=FALSE}
# choose numeric variables only
num_vars <- merged_data_final %>% 
  select(RIDAGEYR, DMDHHSIZ) 

cor(num_vars, use = "pairwise.complete.obs")
```

```{r fiting model and multicolinearity check, include=FALSE}
fit_temp <- glm(depression ~ pir4 + RIAGENDR + RIDRETH3 + DMDBORN4 +
                  DMDMARTZ + HIQ011 + age_grp + educ4 + hhsize4 + chronic_condition,
                data = merged_data_final, family = binomial)

vif(fit_temp)
```

```{r summary of each variable, include=FALSE}
summary(merged_data_final$RIAGENDR)
summary(merged_data_final$RIDRETH3)
summary(merged_data_final$DMDBORN4)
summary(merged_data_final$DMDMARTZ)
summary(merged_data_final$HIQ011)
summary(merged_data_final$age_grp)
summary(merged_data_final$educ4)
summary(merged_data_final$hhsize4)
summary(merged_data_final$chronic_condition)

```

```{r sample size adequacy, include=FALSE}
table(merged_data_final$depression)
```

```{r Fit the Logistic Regression (ordinary glm), echo=FALSE}
model_glm <- glm(
  depression ~ pir4 + RIAGENDR + RIDRETH3 + DMDBORN4 +
    DMDMARTZ + HIQ011 + age_grp + educ4 + hhsize4 + chronic_condition,
  data = merged_data_final,
  family = binomial
)

summary(model_glm)
```

```{r Convert coefficients into Odds Ratios, echo=FALSE}
exp(cbind(OR = coef(model_glm), confint(model_glm)))
```

**Association between Family Income-to-poverty ratio and depressive symptoms with other covariates**

In the adjusted logistic regression model, family income-to-poverty ratio continued to be a powerful and significant factor in predicting depression. Respondents in the lowest income group had more than twice the odds of reporting depression compared to those in the highest-income category (OR = 2.22, 95% CI: 1.79–2.77). The odds of depression were substantially higher in women than in males (OR = 1.40, 95% CI: 1.17–1.69). Being foreign-born was related to 35% decreased odds of depression (OR = 0.65, 95% CI: 0.46–0.89). Marital status was influential: widowed/divorced/separated individuals showed modestly greater chances (OR = 1.28), whereas those never married had significantly higher odds (OR = 1.39). Age was protective; compared to the 18–29 reference group, persons aged 45–64 and ≥65 had significantly decreased odds (OR = 0.48 and OR = 0.32, respectively). Lower education significantly increased the incidence of depression (educ4.L OR = 1.39). Larger households were protective, with households of ≥5 individuals exhibiting 41% lower risks of depression (OR = 0.59). The overall fit of the model was good (AIC = 3380.3).

**Table 2: Logistic regression predicting the association between the family income-to-poverty ratio to depression with other covariates**

```{r regression table, echo=FALSE}
# Create the table
tbl <- tbl_regression(model_glm,
                      exponentiate = FALSE) %>%
  bold_labels()

# Convert to flextable for Word
ft <- as_flex_table(tbl)

# Create a Word document
doc <- read_docx() %>%
  body_add_flextable(ft) 

# Save the Word file
print(doc, target = "regression_table.docx")
tbl
```

```{r Model diagnostics Hosmer-Lemeshow, include=FALSE}
hoslem.test(model_glm$y, fitted(model_glm))
```

```{r Influential observations, include=FALSE}
plot(model_glm, which = 4)
plot(model_glm, which = 5)
```

```{r ROC Curve AUC, include=FALSE}
roc_obj <- roc(merged_data_final$depression, fitted(model_glm))
plot(roc_obj)
auc(roc_obj)
```

**Discussion**

The findings from this regression analysis give persuasive evidence that socioeconomic status—measured through the family income-to-poverty ratio—remains a significant predictor of depressive symptoms among U.S. adults. While individuals in lower-middle and higher-income categories had decreased but non-significantly lower risks of depression, those living close to the poverty line had considerably higher odds than those below the poverty line. This pattern represents a graded, yet non-linear, socioeconomic gradient. These findings are consistent with a large body of research showing that people in lower socioeconomic strata had disproportionately greater rates of depression [5, 6]. The association between depression and near-poverty status supports the social causality theory, which holds that psychosocial stressors, economic difficulties, and instability all significantly contribute to poor mental health outcomes [7].

This study also revealed significant gender inequalities, with women having much higher odds of depression than men. This conclusion is consistent with national epidemiology statistics demonstrating that depression is roughly twice as prevalent among women [8]. Social and structural explanations—such as uneven caregiving obligations, financial discrepancies, and susceptibility to gender-based discrimination—have been given in earlier research and presumably contribute to the pattern identified here. In a similar vein, age showed a significant protective impact, with older persons—especially those 65 and older—having significantly lower risks of depression than young adults. This pattern accords with the well-documented “U-shaped” distribution of depression across the life span and with results that emotional regulation and coping capacities improve with age [9].

Other socioeconomic characteristics, such as nativity, marital status, education, and household size, all demonstrated meaningful relationships consistent with previous research. The "immigrant paradox," in which protective cultural, familial, or community networks act as a buffer against psychological distress, was echoed by the much lower odds of depression among foreign-born adults [10]. Individuals who were widowed, divorced, separated, or never married had increased odds of depression, reflecting evidence suggesting that the absence of marital support and social isolation increases mental health susceptibility [11]. Educational attainment showed a mixed pattern: high school graduates had considerably higher risks of depression, whereas persons with some college had lower odds—findings that partially agree with research establishing a strong link between educational poverty and mental health. In line with other research on family cohesion, larger households were protective, indicating that social support and shared financial resources may lessen depressed symptoms. Finally, chronic health disorders were highly related to greater odds of depression, reinforcing prior evidence that the presence of chronic disease raises psychological load due to functional limits, pain, and economic pressure.

Ultimately, the results are well aligned with the broader body of research revealing that depression is molded by linked social, economic, demographic, and health-related factors. In line with earlier research, our study emphasizes the protective function of social support, aging, and nativity while highlighting the long-lasting impact of chronic illness and socioeconomic disadvantage on mental health. The findings underline the necessity for focused mental health interventions that address upstream socioeconomic determinants, economic hardship, and concomitant chronic diseases.

**Conclusion**

This study reveals that depression is highly impacted by socioeconomic, demographic, and health-related characteristics within the U.S. adult population. The income-to-poverty ratio was found to be a significant predictor, supporting the ongoing mental health disadvantages experienced by those who are close to or below the poverty line. Gender, marital status, nativity, family size, and chronic health issues also significantly increased depression risk, underscoring the complex socioeconomic variables involved. When taken as a whole, these results are consistent with a large body of previous research demonstrating that financial difficulties, a lack of social resources, and poor physical health increase susceptibility to depression. Interventions targeted at lowering depressed symptoms should prioritize addressing upstream economic inequities, improving social support networks, and integrating mental health services into chronic illness care. Public health initiatives can more successfully reduce the burden of depression and promote mental well-being in a variety of areas by identifying and addressing these intersecting variables.

**Appendix A:** DAG: After adjusting confounders

![](images/clipboard-1432630152.jpeg){width="365"}

**References**

1. 	Brody, D. J. (2025). Depression Prevalence in Adolescents and Adults: United States, August 2021–August 2023, (527).
2. 	Marmot, M. (2017). The Health Gap: The Challenge of an Unequal World: The argument. International Journal of Epidemiology, 46(4), 1312–1318. https://doi.org/10.1093/ije/dyx163
3. 	Reiss, F. (2013). Socioeconomic inequalities and mental health problems in children and adolescents: A systematic review. Social Science & Medicine, 90, 24–31. https://doi.org/10.1016/j.socscimed.2013.04.026
4. 	Ettman, C. K., Abdalla, S. M., Cohen, G. H., Sampson, L., Vivier, P. M., & Galea, S. (2020). Prevalence of Depression Symptoms in US Adults Before and During the COVID-19 Pandemic. JAMA Network Open, 3(9), e2019686. https://doi.org/10.1001/jamanetworkopen.2020.19686
5. 	Hudson, C. G. (2005). Socioeconomic Status and Mental Illness: Tests of the Social Causation and Selection Hypotheses. American Journal of Orthopsychiatry, 75(1), 3–18. https://doi.org/10.1037/0002-9432.75.1.3
6. 	Lorant, V. (2003). Socioeconomic Inequalities in Depression: A Meta-Analysis. American Journal of Epidemiology, 157(2), 98–112. https://doi.org/10.1093/aje/kwf182
7. 	Schwartz, S., & Meyer, I. H. (2010). Mental health disparities research: The impact of within and between group analyses on tests of social stress hypotheses. Social Science & Medicine, 70(8), 1111–1118. https://doi.org/10.1016/j.socscimed.2009.11.032
8. 	Kuehner, C. (2017). Why is depression more common among women than among men? The Lancet Psychiatry, 4(2), 146–158. https://doi.org/10.1016/S2215-0366(16)30263-2
9. 	Sutin, A. R., Terracciano, A., Milaneschi, Y., An, Y., Ferrucci, L., & Zonderman, A. B. (2013). The Trajectory of Depressive Symptoms Across the Adult Life Span. JAMA Psychiatry, 70(8), 803. https://doi.org/10.1001/jamapsychiatry.2013.193
10. 	Kuper, J. L. (2023). Weaving culture with consequence: Immigrant status and child maltreatment outcomes in early adulthood. Child Abuse & Neglect, 146, 106451. https://doi.org/10.1016/j.chiabu.2023.106451
11. 	Zhang, H., Zhang, L., Li, J., Xiang, H., Liu, Y., Gao, C., & Sun, X. (2024). The influence of Life’s Essential 8 on the link between socioeconomic status and depression in adults: a mediation analysis. BMC Psychiatry, 24(1), 296. https://doi.org/10.1186/s12888-024-05738-8


