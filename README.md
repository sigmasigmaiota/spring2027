# Research Methods in R, Spring 2027

**Course page: [sigmasigmaiota.github.io/spring2027](https://sigmasigmaiota.github.io/spring2027/)**

Three assignments that take you from a raw national survey to the three tables at the heart of most clinical papers: describing the sample, comparing groups, and modeling an outcome.

---

## Getting started

1. **Install R** from [r-project.org](https://www.r-project.org/).
2. **Install RStudio** (free desktop version) from [posit.co](https://posit.co/downloads).
3. **Make one folder for the course.** Save each assignment's `.Rmd` file and the data files below into the same folder, and unzip `brfss2024tri.zip` there.
4. **Work through the assignment.** Open the `.Rmd` file in RStudio. Keep the HTML version open in your browser as a reading copy: it shows the demonstration already run, with every output.
5. **Submit the completed `.Rmd` file to eMedley.** You don't need to knit it.

---

## Assignments

Each assignment demonstrates every step on Behavioral Risk Factor Surveillance System (BRFSS) data, then repeats it for your own dataset.

| Assignment | Methods | Due | Read | Work in and submit |
|:--|:--|:--|:--|:--|
| **1. Recoding, the analytic sample, and Table 1** | Recoding, missing data, survey weights, weighted and unweighted Table 1 | TBD | [Reading copy](https://sigmasigmaiota.github.io/spring2027/assignments/Assignment_1_Recoding_Sample_Table1.html) | [Assignment_1_Recoding_Sample_Table1.Rmd](assignments/Assignment_1_Recoding_Sample_Table1.Rmd) |
| **2. Bivariate analyses and Table 2** | Chi-square test, *t*-test, analysis of variance (ANOVA), and their survey versions | TBD | [Reading copy](https://sigmasigmaiota.github.io/spring2027/assignments/Assignment_2_Bivariate_Table2.html) | [Assignment_2_Bivariate_Table2.Rmd](assignments/Assignment_2_Bivariate_Table2.Rmd) |
| **3. Logistic regression and Table 3** | Logistic regression, odds ratios, survey-weighted models | TBD | [Reading copy](https://sigmasigmaiota.github.io/spring2027/assignments/Assignment_3_Logistic_Table3.html) | [Assignment_3_Logistic_Table3.Rmd](assignments/Assignment_3_Logistic_Table3.Rmd) |

To download an `.Rmd` file, open its link and click the **Download raw file** button (top right of the file view).

---

## Data

The demonstrations use the 2024 BRFSS for Connecticut, New Jersey, and New York: every respondent from the three states (59,792 people), with the survey weights unchanged.

| File | What it is |
|:--|:--|
| [brfss2024tri.zip](data/brfss2024tri.zip) (6.7 MB) | The data for Assignment 1. Unzip it to get `brfss2024tri.csv`. |
| [brfss_clean.rds](data/brfss_clean.rds) (1.1 MB) | The cleaned data that Assignments 2 and 3 start from. Assignment 1 creates this file; download it if you need a fresh copy. |
| [BRFSS 2024 codebook](https://sigmasigmaiota.github.io/spring2027/data/brfss2024codebook.html) | What every variable and value means. |

---

## R packages

Install these once, in the RStudio console:

```r
install.packages(c('tidyverse', 'survey', 'gtsummary', 'broom.helpers'))
```

---

## Video tutorials

1. [Introduction to R](https://vimeo.com/1220660708?fl=ip&fe=ec&share=copy)
2. [The console](https://vimeo.com/1220660709?fl=ip&fe=ec&share=copy)
3. [Vectors](https://vimeo.com/1220660711?fl=ip&fe=ec&share=copy)
4. [Help and hashes](https://vimeo.com/1220660710?fl=ip&fe=ec&share=copy)
5. [Errors](https://vimeo.com/1220660719?fl=ip&fe=ec&share=copy)
6. [Scripts](https://vimeo.com/1220660748?fl=ip&fe=ec&share=copy)
7. [Packages](https://vimeo.com/1220660753?fl=ip&fe=ec&share=copy)
8. [Working with data](https://vimeo.com/1220660760?fl=ip&fe=ec&share=copy)

## Cheat sheets

- [RStudio IDE](resources/R_rstudio-ide.pdf)
- [Data transformation (dplyr)](resources/R_data-transformation.pdf)
- [Tidying data (tidyr)](resources/R_tidyr.pdf)
- [Data visualization (ggplot2)](resources/R_data-visualization.pdf)
- [Strings (stringr)](resources/R_strings.pdf)
- More: [rstudio.github.io/cheatsheets](https://rstudio.github.io/cheatsheets/)

---

<img src="resources/QRCODEspring2027.png" alt="QR code linking to the course page" width="120">

Scan to open the course page on your phone.
