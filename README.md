# SWYNEX Final Project: Titanic Passenger Survival Analysis

**End-to-end data analytics project:** problem definition, data cleaning, exploratory analysis, interactive dashboard and business insights, built with Python on the public Titanic passenger dataset.

| | |
|---|---|
| **Author** | Anshul Sonkar |
| **Program** | SWYNEX, Task 4 (Final Project) |
| **Live dashboard** | https://claude.ai/artifact/BCgJjDzeQczDxuR1XmE6Q4 |
| **Dashboard on GitHub Pages** | https://anshulsonkar.github.io/SWYNEX-Final-Project/dashboard/ *(works after enabling Pages, see section 10)* |

**Earlier task repositories:** [Task 1: Data Cleaning](https://github.com/AnshulSonkar/SWYNEX-Data-Cleaning-Preparation) · [Task 2: EDA](https://github.com/AnshulSonkar/SWYNEX-Exploratory-Data-Analysis) · [Task 3: Dashboard](https://github.com/AnshulSonkar/SWYNEX-Interactive-Dashboard)

---

## Contents
1. [Problem statement](#1-problem-statement)
2. [Dataset information](#2-dataset-information)
3. [Data cleaning process](#3-data-cleaning-process)
4. [Exploratory analysis](#4-exploratory-analysis)
5. [Interactive dashboard](#5-interactive-dashboard)
6. [Key business insights and recommendations](#6-key-business-insights-and-recommendations)
7. [Limitations](#7-limitations)
8. [Tools used](#8-tools-used)
9. [Repository structure](#9-repository-structure)
10. [How to reproduce](#10-how-to-reproduce)

---

## 1. Problem Statement
When the Titanic sank in 1912, only 38.4% of the 891 passengers in this dataset survived. This project asks:

> **Which passenger groups were most and least likely to survive, and what do those patterns tell a passenger-transport operator about safety planning and data quality?**

**Objectives**
- Clean the raw passenger data so it is reliable for analysis
- Measure how survival varied by gender, class, age, family size and port of embarkation
- Separate genuine drivers from misleading ones (for example, effects that are really class in disguise)
- Present the findings in an interactive dashboard
- Turn the findings into practical recommendations

## 2. Dataset Information
| Item | Detail |
|---|---|
| Source | [datasciencedojo/datasets: titanic.csv](https://github.com/datasciencedojo/datasets/blob/master/titanic.csv) (public) |
| Records | 891 passengers |
| Raw columns | 12 |
| Cleaned columns | 20 (8 added during cleaning) |
| Target variable | `Survived` (0 = died, 1 = survived) |

**Data dictionary (cleaned dataset)**
| Column | Description |
|---|---|
| `PassengerId` | Unique passenger ID |
| `Survived` | 1 = survived, 0 = died |
| `Pclass` | Ticket class: 1 (highest), 2, 3 |
| `Name`, `Sex`, `Age` | Passenger name, sex and age in years |
| `SibSp`, `Parch` | Siblings/spouses and parents/children aboard |
| `Ticket`, `Fare`, `Cabin` | Ticket number, fare paid, cabin ("Unknown" if not recorded) |
| `Embarked` | Port: Southampton, Cherbourg or Queenstown |
| `Survived_label` | Yes / No version of `Survived` |
| `Title` | Title extracted from the name (Mr, Mrs, Miss, Master, Other) |
| `Deck` | Deck letter from the cabin ("Unknown" if missing) |
| `Multiple_Cabins` | TRUE if the cabin field listed several cabins |
| `Family_Size` | `SibSp + Parch + 1` |
| `Age_is_estimated` | TRUE for fractional ages of 1 or over (estimates in the source) |
| `Age_was_missing`, `Fare_was_missing` | TRUE where the value was imputed during cleaning |

## 3. Data Cleaning Process
Script: [`src/01_clean_data.py`](src/01_clean_data.py) · Audit log: [`data/cleaning_log.txt`](data/cleaning_log.txt)

| Issue type | Finding | Action |
|---|---|---|
| **Missing values** | `Age` 177 (19.9%), `Cabin` 687 (77.1%), `Embarked` 2 | `Age`: median of Pclass + Sex + Title group; `Cabin`: "Unknown"; `Embarked`: most common port. Flag columns added so imputed values can be filtered out. |
| **Hidden missing values** | 15 passengers with `Fare = 0` | Treated as missing and replaced with the median fare of their class |
| **Duplicate records** | Checked exact rows, `PassengerId` and names: **0 found**. `Ticket` repeats 210 times, which is legitimate (families share tickets) | Kept all rows; dedup logic retained as a safeguard |
| **Incorrect data types** | Categorical columns stored as numbers/text; excess float precision | Categories cast to `category`, counts to `int32`, `Age` rounded to 1 dp and `Fare` to 2 dp |
| **Inconsistent values** | Stray spaces in 2 names; port codes S/C/Q; mixed titles (Mlle, Ms, Mme, Lady, Sir…); multi-cabin entries | Whitespace trimmed; ports spelled out; titles harmonised; `Deck` and `Multiple_Cabins` created |
| **Suspicious values** | 18 fractional ages (1+) that are source estimates | Kept and flagged in `Age_is_estimated` |

No rows were dropped (891 in, 891 out), and the script validates that IDs are unique and `Age`, `Fare` and `Embarked` are complete.

## 4. Exploratory Analysis
Script: [`src/02_eda.py`](src/02_eda.py) · Full statistics: [`reports/eda_summary.txt`](reports/eda_summary.txt) · Charts: [`charts/`](charts/)

Age analysis uses the **714 observed ages** only, so imputed values do not distort results.

**Key statistics:** overall survival 38.4% · age mean 29.1 (median 26) · fare mean 32.69 vs median 14.50 (skewness 4.79) · average family size 1.9, with about 60% travelling alone.

| # | Insight | Evidence |
|---|---|---|
| 1 | **Gender was the strongest factor** | Women 74.2% vs men 18.9% |
| 2 | **Class mattered, and combined with gender it was decisive** | 1st 63.0%, 2nd 47.3%, 3rd 24.2%. 1st-class women 96.8% vs 3rd-class men 13.5%. Even 3rd-class women (50.0%) beat 1st-class men (36.9%). |
| 3 | **Children had the best odds, older passengers the worst** | Ages 0 to 12: 58%. Over 60: 23% (n=22) |
| 4 | **Small groups helped; solo and very large families did not** | 2 to 4 people 57.9%, alone 30.4%, 5+ people 16.1%. All 13 passengers in families of 8 or more died. |
| 5 | **Fare mostly reflects class** | Median fare 61.98 / 15.02 / 8.05 by class; correlation with survival +0.25 vs Pclass -0.34 |
| 6 | **The port effect is largely a class-mix effect** | Cherbourg 55.4% vs Southampton 33.9%, but 50.6% of Cherbourg passengers were 1st class (Southampton 20.0%) |
| 7 | **A recorded cabin looks protective, but partly because of how data was recorded** | 66.7% vs 30.0%; cabins were mostly recorded for 1st class |

**Anomalies:** 116 fare outliers (13.0%, above the IQR fence of 66.32), including three identical top fares of 512.33; passengers with missing ages survived less (29.4% vs 40.6%), so missingness is not random.

![Survival by gender and class](charts/01_survival_by_sex_and_class.png)
![Class and gender heatmap](charts/02_class_sex_heatmap.png)
![Age analysis](charts/03_age_analysis.png)
![Port vs class](charts/06_port_vs_class.png)

## 5. Interactive Dashboard
**Live:** https://claude.ai/artifact/BCgJjDzeQczDxuR1XmE6Q4 · **File:** [`dashboard/index.html`](dashboard/index.html) (open in any browser)

- **5 filters that combine:** gender, passenger class, port, age group, travelling group, plus a reset button
- **KPIs:** survival rate (against the overall 38.4%), passengers, average age, median fare, % travelling alone
- **Charts:** survival by gender, class, age group and travelling group; an age profile split by outcome; a class and gender heat table
- **Smart summary:** compares any selection with the overall rate and warns when a group is under 30 passengers

![Dashboard overview](screenshots/dashboard_overview.png)
![Dashboard insights](screenshots/dashboard_insights.png)
![Female, 1st class](screenshots/dashboard_female_class1.png)
![Male, 3rd class](screenshots/dashboard_male_class3.png)

## 6. Key Business Insights and Recommendations
The Titanic data is historical, so these are framed as **lessons for a modern passenger-transport operator** (ferry, cruise, rail or airline) on safety planning and data practices. They follow from the patterns above and describe associations, not proven causes.

| Finding | Business implication | Recommendation |
|---|---|---|
| Survival fell from 63% (1st class) to 24% (3rd class), and 3rd-class women survived at half the rate of 1st-class women (50% vs 97%) | Outcomes depended on where and how a passenger travelled, not only on who they were | Audit evacuation access for every fare tier and deck: routes, signage, crew assignment and drill coverage must be equivalent for lower-priced areas |
| Passengers over 60 survived at 23% | Older passengers are the most exposed group | Keep a mobility-assistance register and assign crew to assisted evacuation |
| Groups of 5 or more survived at 16%, and no family of 8 or more survived; solo travellers at 30% | Large groups and solo travellers are harder to evacuate than small groups | Plan group-evacuation procedures, such as designated meeting points, and give solo travellers clear individual guidance |
| 77% of cabins and 20% of ages were missing, and passengers with missing ages fared worse | Incomplete passenger records hide who is at risk | Capture manifest data (age band, mobility needs, group size, location on board) consistently at booking and check-in |
| The port gap disappeared once class mix was considered, and fare mostly proxied class | Single variables can mislead if they stand in for another factor | Analyse safety and incident data with confounders in mind (compare like with like) before acting on a single metric |

## 7. Limitations
- Descriptive analysis only: correlation does not imply causation.
- Imputed ages and fares are estimates, flagged in the data. Age findings use known ages only.
- Several variables overlap (class, fare, port, cabin), and some groups are small (for example, 22 passengers over 60), so those percentages are unstable.
- The business recommendations are interpretations of historical data, not validated operational advice.

## 8. Tools Used
| Tool | Purpose |
|---|---|
| Python 3, pandas, NumPy | Cleaning and analysis |
| matplotlib, seaborn | Static charts |
| HTML, CSS, JavaScript, Chart.js 4.4.1 | Interactive dashboard |
| Git / GitHub | Version control and hosting |

## 9. Repository Structure
```
SWYNEX-Final-Project/
├── README.md                       Final project report (this file)
├── requirements.txt                Python libraries
├── data/
│   ├── raw/titanic_raw.csv         Original dataset, untouched
│   ├── cleaned/titanic_cleaned.csv Cleaned dataset (891 rows, 20 columns)
│   └── cleaning_log.txt            Audit output from the cleaning script
├── src/
│   ├── 01_clean_data.py            Step 1: data cleaning
│   ├── 02_eda.py                   Step 2: statistics and charts
│   └── 03_build_dashboard.py       Step 3: builds the dashboard
├── charts/                         7 analysis charts (PNG)
├── dashboard/
│   ├── index.html                  Finished interactive dashboard
│   └── template.html               Dashboard source
├── reports/eda_summary.txt         All statistics from the analysis
└── screenshots/                    Dashboard screenshots
```

## 10. How to Reproduce
Run from the repository root:
```bash
pip install -r requirements.txt
python src/01_clean_data.py
python src/02_eda.py
python src/03_build_dashboard.py
```
Then open `dashboard/index.html` in a browser (internet needed to load the chart library).

**Optional, GitHub Pages:** go to **Settings → Pages**, choose **Deploy from a branch**, `main` and `/ (root)`, then save. The dashboard is then available at the GitHub Pages link at the top of this file.
#   S W Y N E X - F i n a l - D a t a - A n a l y t i c s - P r o j e c t  
 