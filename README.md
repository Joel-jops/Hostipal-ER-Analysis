# Hospital Emergency Room & Patient Flow Analysis

Exploratory Data Analysis (EDA) of emergency room patient volume,
waiting times, admission outcomes, department referrals and patient
satisfaction using Python.

## Project Overview

Emergency departments manage a continuous flow of patients with
different demographic characteristics, waiting times, admission outcomes
and healthcare requirements. This project explores a hospital
emergency-room dataset to identify descriptive patterns in patient flow
and operational measures.

## Dataset at a Glance

-   **Records:** 9,216
-   **Variables:** 11
-   **Tools:** Python, Pandas, NumPy, Matplotlib, Seaborn and Google
    Colab
-   **Analysis type:** Exploratory and descriptive analysis

> **Privacy note:** The source file contains patient-level identifiers
> and name-like values. The raw CSV is intentionally not included in
> this public repository. The charts below contain aggregated counts and
> summary statistics only. Confirm the source dataset's licence and
> sharing permissions before publishing any underlying data.

## Objectives

-   Analyse emergency-room patient volume by day and hour.
-   Explore patient age and gender distributions.
-   Examine waiting-time patterns and potential outliers.
-   Compare admission and non-admission encounters.
-   Analyse department referral patterns.
-   Explore available patient satisfaction scores and their relationship
    with waiting time.
-   Summarise descriptive operational insights and data limitations.

## Tools & Technologies

-   **Python**
-   **Pandas** -- data loading, cleaning and grouping
-   **NumPy** -- numerical operations
-   **Matplotlib and Seaborn** -- data visualisation
-   **Google Colab** -- notebook environment

## Data Preparation

The analysis includes:

-   Reviewing dataset dimensions, data types and missing values.
-   Checking exact duplicate records.
-   Standardising an inconsistent gender category.
-   Retaining missing department referral values as `No Referral` for
    comparison.
-   Keeping satisfaction-specific analysis limited to records with an
    available score rather than imputing subjective ratings.
-   Combining admission date and time and deriving year, month, weekday
    and hour features.

## Sample Visualisations

The following charts are generated from aggregated data and reflect the
analyses documented in the project report.

### 1. Patient Volume by Day

![Patient volume by day](assets/patient_volume_by_day.png)

### 2. Patient Volume by Hour

![Patient volume by hour](assets/patient_volume_by_hour.png)

### 3. Waiting Time Distribution

![Waiting time distribution](assets/waiting_time_distribution.png)

### 4. Admission Status

![Admission status](assets/admission_status.png)

### 5. Department Referral Patterns

![Department referrals](assets/department_referrals.png)

## Key Findings

-   The dataset contains **9,216 patient records** and **11 variables**.
-   **Saturday** recorded the highest patient volume by day (**1,377
    visits**).
-   **23:00** recorded the highest hourly patient volume (**436
    visits**).
-   Average recorded waiting time was **35.26** (median: **35**; units
    follow the source dataset).
-   Admission and non-admission encounters were nearly evenly split
    (**4,612** and **4,604**, respectively).
-   General Practice was the most frequent named department referral
    (**1,840**), followed by Orthopedics (**995**).
-   Satisfaction scores were available for **2,517** records; their mean
    was **4.99/10**.
-   The correlation between waiting time and satisfaction in records
    with a score was approximately **-0.021**, indicating a very weak
    linear association in this subset.

## Recommendations

1.  Review staffing and resource allocation around comparatively
    high-volume days and hours.
2.  Monitor waiting-time patterns over time.
3.  Review department referral patterns to support operational planning.
4.  Monitor patient experience alongside waiting-time measures where
    scores are available.
5.  Improve completeness of referral and satisfaction data collection.

## Limitations

-   Satisfaction scores are missing for a substantial proportion of
    records; satisfaction findings use only records with available
    scores.
-   Department referral information is missing for many encounters.
-   The analysis is descriptive and does not establish causal
    relationships.
-   Findings should not be generalised to all hospitals or emergency
    departments.
-   No patient-level data is published in this repository.

## Project Report

The original PDF report is not included in this public repository yet
because its sample-record preview contains patient-level identifiers and
name-like values. A privacy-reviewed version can be added after those
details are removed and the dataset's sharing permissions are verified.

## Author

**Joeljo P S**\
B.Tech Computer Science and Engineering

